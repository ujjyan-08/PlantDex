# PlantDex — Pocket AI Botanist & Living Plant Journal

> **LightHouse x Serverpod Hackathon — Challenge 02: Superpowers in Your Pocket**  
> Built on **Serverpod 4.2.0**, **PostgreSQL**, **Riverpod**, and **Flutter 3.44.4** inside **Serverpod App Studio**.

> [!TIP]
> **MVP Built & Verified.** Phases 1–3 are implemented end-to-end across `plantdex_server`, `plantdex_client`, and `plantdex_flutter`. See [AGENTS.md](AGENTS.md) for ongoing developer guidelines and open the project in **Serverpod App Studio** to preview live or publish to Serverpod Cloud.

---

## Table of Contents

1. [Problem Statement & Target Users](#1-problem-statement--target-users)
2. [Current Workspace Snapshot](#2-current-workspace-snapshot)
3. [MVP Scope (4 Core Features & 3-Minute Demo Flow)](#3-mvp-scope-4-core-features--3-minute-demo-flow)
4. [System Architecture & AI Image Enhancement Pipeline](#4-system-architecture--ai-image-enhancement-pipeline)
5. [Database Schema & `.spy.yaml` Data Models](#5-database-schema--spyyaml-data-models)
6. [Serverpod Endpoints, Security & Auth Rules](#6-serverpod-endpoints-security--auth-rules)
7. [Flutter Screens, Riverpod State & Animation Plan](#7-flutter-screens-riverpod-state--animation-plan)
8. [Planned Minimal Dependencies (Phase 3)](#8-planned-minimal-dependencies-phase-3)
9. [Running Locally & Deploying to Serverpod Cloud](#9-running-locally--deploying-to-serverpod-cloud)
10. [Security, Privacy & Quality Checklist](#10-security-privacy--quality-checklist)
11. [Phase Gate & Next Steps](#11-phase-gate--next-steps)

---

## 1. Problem Statement & Target Users

### The Problem
Most people snap photos of plants outdoors or in dim apartments, but everyday phone photos are often **blurry, backlit, underexposed, or hazy**. Standard plant-ID apps fail silently or misidentify species when given poor lighting and motion blur—and then lose the user's observation inside a cluttered photo roll with no care guidance, history, or community context.

### The PlantDex Solution ("Superpowers in Your Pocket")
PlantDex turns any phone camera into an **AI-assisted pocket botanist**:
1. **Fixes bad photos before thinking** — automatically inspects sharpness, brightness, and contrast, enhances unclear photos on the server, and lets you drag a live **Before / After** slider to see the exact measurable recovery.
2. **Identifies with confidence & actionable care** — runs Vision AI on the *enhanced* image to return species, scientific name, confidence score, alternative candidates, and clear watering/sunlight/soil care instructions.
3. **Remembers every plant** — saves scans into a personal, PostgreSQL-backed Plant Journal with custom notes, nicknames, timestamps, and optional GPS/location context.
4. **Turns solo curiosity into shared discovery** — broadcasts published finds in real time to the Community Discovery Gallery via Serverpod WebSocket Streams and `session.messages`.

### Target Users
- **Everyday plant owners & beginners** trying to rescue mystery houseplants and get fast watering/light guidance.
- **Urban explorers, hikers & students** logging wild flora in forests, parks, and dim trails where lighting is imperfect.
- **Hobbyist botanists & gardeners** sharing rare or seasonal sightings with a real-time community feed.

---

## 2. Current Workspace Snapshot

Inspected directly inside `d:\PlantDex\plantdex` (Dart Pub Workspace, **Serverpod 4.2.0**, **Dart `^3.12.2`**, **Flutter `^3.44.4`**):

| Package | Role | Current State |
| :--- | :--- | :--- |
| `plantdex_server/` | Endpoints, `.spy.yaml` models, migrations, auth, cloud storage | Starter `GreetingEndpoint`, auth (`JwtConfigFromPasswords`, `ServerpodCloudEmailIdpConfig`), `ServerpodCloudProvider` (`private`/`public`) with `DatabaseCloudStorage` fallback, embedded PostgreSQL (`config/development.yaml`), baseline migration `20261224173419712`. |
| `plantdex_client/` | Generated type-safe RPC client | **Never hand-edit.** Auto-regenerated from `plantdex_server`. |
| `plantdex_flutter/` | Flutter frontend (`lib/driver.dart` preview target, `web-server` in Serverpod App Studio) | Starter `GreetingsScreen` & `SignInScreen`, `google_fonts: ^8.1.0`, `serverpod_auth_idp_flutter: 4.2.0`, `serverpod_flutter: 4.2.0`, `dependency_overrides: flutter_secure_storage: ^10.0.0`. |

**Observed Environment Notes:**
- `serverpod version` is `4.2.0`, matching `plantdex_server/pubspec.yaml` (no upgrade needed).
- `plantdex_server/config/passwords.yaml` is already ignored by `plantdex_server/.gitignore`.
- `config/development.yaml` uses `maxRequestSize: 524288` (512 KB), so images **must** use Serverpod's signed file-upload flow rather than raw RPC bytes.
- Serverpod runner is currently stopped (last exit code `0`) and `.appstudio/preview.json` is not currently active until the project is opened in Serverpod App Studio.
- Because Serverpod App Studio previews the app via Flutter `web-server`, both **camera** and **GPS** flows are designed to work smoothly on mobile *and* degrade gracefully on web/desktop (file-picker fallback when no webcam is available; optional location permission).
- `git` is not yet initialized inside `d:\PlantDex\plantdex`.
- Note: `.agents/plugins/serverpod-local/mcp_config.json` configures the `serverpod` MCP server alongside `dart-mcp-server`; in Phase 3 we will use the `serverpod` MCP when attached (and only fall back to CLI `serverpod generate` / `serverpod create-migration` if the MCP bridge is unavailable).

---

## 3. MVP Scope (4 Core Features & 3-Minute Demo Flow)

Strictly capped at **4 cohesive, end-to-end features** (zero dead placeholders, zero scope creep):

| # | Feature | User Value | Backend Backing |
| :-: | :--- | :--- | :--- |
| **1** | **Camera Capture + AI Image Enhancement** | Live `camera` viewfinder (+ file-picker fallback on web/no-cam) with **Auto-Enhance** switch, real quality audit (blur/dark/low contrast), automatic server-side clarity recovery, and interactive **Before / After** slider. | Signed upload via `session.storage` (`DatabaseCloudStorage` local / `ServerpodCloudProvider` cloud) + pure-Dart `ImageEnhancerService` + `plant_scan` table. |
| **2** | **AI Plant Identification Engine** | Identifies species from the **enhanced** image with common/scientific name, family, confidence ring, alternative candidates, and care guide (watering, sunlight, soil, humidity, toxicity). | `PlantIdentifierService` calling Vision AI (server-side secret only, pluggable adapter) and persisting structured results on `plant_scan`. |
| **3** | **Personal Plant Journal** | Saves identified plants with photo, date, nickname, custom notes, and optional GPS/location context (`geolocator`), plus search, stats, edit, and delete. | Authenticated CRUD in `JournalEndpoint` backed by `plant_journal_entry` in PostgreSQL with strict owner authorization. |
| **4** | **Community Discovery Gallery** | Live shared gallery synced across users in real time with new-discovery arrivals, rounded/city-level location labels (no raw GPS exposed), and transactional like toggling. | `CommunityEndpoint` (public read + WebSocket `Stream<CommunityEvent>` via `session.messages`) & `CommunityActionsEndpoint` (`requireLogin => true`), backed by `community_discovery` and `discovery_like`. |

### 3-Minute Hackathon Demo Storyboard
- **0:00 – 0:25 | Opening Hook**: Animated splash screen with botanical mascot → lands on vibrant **Explore** gallery already synced live with PostgreSQL.
- **0:25 – 1:05 | Feature 1 — Bad Photo → AI Enhance**: Tap center **Scan** button → snap a slightly dim/blurry leaf photo with **Auto-Enhance** ON → watch animated scanner beam + pulsing leaf mascot step through *Upload → Audit → Enhance → Identify* → drag the **Before / After** slider showing real measured sharpness/brightness/contrast gains.
- **1:05 – 1:40 | Feature 2 — AI Identification**: Reveal animated confidence arc, species name, scientific name, alternative matches, and tap through crisp Watering / Sunlight / Soil care cards.
- **1:40 – 2:15 | Feature 3 — Save to Personal Journal**: Add a nickname, quick note, toggle optional GPS location badge, tap **Save to Journal** → Hero transition into `PlantDetailScreen` and verify persistence in the **Journal** tab (with updated species stats).
- **2:15 – 2:50 | Feature 4 — Real-Time Community Sync**: Toggle **Share to Community** → watch the discovery appear live in the **Explore** tab on a second browser/preview window via WebSocket stream, then tap Like for the animated burst and live counter sync.
- **2:50 – 3:00 | Architecture Close**: Highlight zero secrets in client, Serverpod 4.2.0 type-safe RPC + PostgreSQL + WebSocket Streams, and one-click Serverpod Cloud publishing.

---

## 4. System Architecture & AI Image Enhancement Pipeline

### High-Level Architecture

```mermaid
flowchart LR
  subgraph Flutter["plantdex_flutter (Riverpod + Animations)"]
    Cam["Camera / File Picker"]
    UI["Explore / Scanner / Journal / Detail"]
    Geo["Optional Geolocator"]
  end

  subgraph Client["plantdex_client (Generated)"]
    RPC["Type-safe RPC & WebSocket Stubs"]
  end

  subgraph Server["plantdex_server (Serverpod 4.2.0)"]
    Auth["Auth IDP (Email + JWT)"]
    Upload["session.storage Signed Uploads"]
    Enhance["Stage 1: Quality Audit + Enhancer"]
    Identify["Stage 2: Vision AI Identifier"]
    Endpoints["Scan / Journal / Community Endpoints"]
    Events["session.messages (community_discoveries)"]
  end

  subgraph Data["Persistence & External AI"]
    PG[("PostgreSQL (4 App Tables + Auth)")]
    Store[("Cloud Storage (DB local / SP Cloud)")]
    AI["Gemini Vision API (Secret in Server)"]
  end

  Cam --> UI
  Geo --> UI
  UI --> RPC
  RPC <--> Endpoints
  RPC <--> Auth
  UI -- "Direct Upload" --> Upload
  Upload --> Store
  Endpoints --> Enhance
  Enhance --> Store
  Enhance --> Identify
  Identify --> AI
  Endpoints <--> PG
  Endpoints --> Events
  Events -. "WebSocket Stream" .-> RPC
```

### Two-Stage AI Image Enhancement & Identification Pipeline

```mermaid
sequenceDiagram
  actor User
  participant App as Flutter App
  participant Scan as ScanEndpoint
  participant Store as Cloud Storage
  participant Enh as ImageEnhancerService
  participant AI as PlantIdentifierService
  participant DB as PostgreSQL

  User->>App: Capture photo (or pick file)
  App->>Scan: requestScanUpload(fileName, contentType, byteLength)
  Scan->>DB: Insert plant_scan (status: pendingUpload)
  Scan-->>App: UploadTicket (scanId, uploadDescription, storagePath)
  App->>Store: FileUploader.upload(rawBytes)
  App->>Scan: processScan(scanId, autoEnhance: true)
  Scan->>Store: verifyUpload() & retrieve raw bytes
  Scan->>Enh: Audit (Laplacian blur, mean luminance, contrast std-dev)
  alt autoEnhance && (blurry OR dark OR lowContrast)
    Enh->>Enh: Adaptive gamma lift -> percentile contrast stretch -> unsharp mask -> vibrance balance
    Scan->>Store: Save enhanced JPEG (public/scans/userId/scanId/enhanced.jpg)
    Scan->>DB: Save before/after metrics, appliedSteps, wasEnhanced=true
  else Photo already clear (or autoEnhance=false)
    Scan->>Store: Copy normalized JPEG to enhanced path
    Scan->>DB: Save quality metrics, wasEnhanced=false
  end
  Scan->>AI: Identify using ENHANCED image bytes (key from server passwords/env)
  AI-->>Scan: Species, scientificName, family, confidence, careGuide, alternatives
  Scan->>DB: Update plant_scan (status: completed)
  Scan-->>App: PlantScanView (URLs + real deltas + identification + care guide)
  App-->>User: Interactive Before/After slider + animated result reveal
```

#### Stage 1 Details — Quality Audit & Adaptive Enhancement
1. **Validation**: Restrict uploads to `image/jpeg`, `image/png`, `image/webp` and cap file size (e.g., `<= 8 MB`). Downscale oversized inputs safely on the server (e.g., max edge `1600 px`) to stay memory- and latency-friendly during the demo.
2. **Deterministic Image Quality Inspector** (pure Dart `package:image`):
   - **Sharpness (`0–100`)**: Normalized Laplacian variance across grayscale luminance (flags `blurry` when below threshold).
   - **Brightness (`0–100`)**: Mean relative luminance (flags `dark` or `overexposed`).
   - **Contrast (`0–100`)**: Luminance standard deviation (flags `lowContrast` / hazy frames).
   - **Overall Quality Score (`0–100`)**: Weighted composite of sharpness, exposure balance, and contrast.
3. **Adaptive Enhancement Steps** (only triggered for flagged issues, recorded in `appliedSteps`):
   - `exposureLift`: Non-linear gamma & shadow recovery for dark/underexposed foliage.
   - `contrastStretch`: Percentile histogram clipping/stretching for flat/hazy photos (improves leaf margin visibility).
   - `unsharpMask`: Edge-aware sharpening kernel scaled to the blur deficit (restores leaf veins and serration).
   - `whiteBalance`: Gentle gray-world / saturation vibrance nudge so chlorophyll greens and petal hues stay natural.
   - `noiseSmooth`: Optional mild bilateral/denoise pass when aggressive exposure lift boosts dark-room grain.
4. **Honesty & Observability**: Returns both `rawImageUrl` and `enhancedImageUrl`, `processingMs`, exact `before*`/`after*` numbers, and `appliedSteps` so the Before/After UI reflects **real computed changes**, never fake sliders.
5. **Cloud AI Upgrade Path**: The `ImageEnhancerService` interface is cleanly decoupled so an optional server-side generative restoration API can be swapped in via Serverpod Cloud secret without touching the Flutter client.

#### Stage 2 Details — Pluggable AI Plant Identification Engine
- Abstract `PlantIdProvider` interface on the server:
  - **Primary Provider — Gemini Vision API** (called server-side via `http` using `session.passwords['geminiApiKey']` / `GEMINI_API_KEY` env var — **never in client code or Git**). Prompts for strict JSON schema containing `commonName`, `scientificName`, `family`, `confidence` (`0.0–1.0`), `watering`, `sunlight`, `soil`, `humidity`, `toxicityNote`, `funFact`, `careTips`, and top 2–3 `alternativeMatches`.
  - **Optional Secondary Adapter — PlantNet** (`plantNetApiKey`) for botanical cross-verification if desired later.
  - **Unconfigured Key Handling**: If no AI key is configured, the server throws a typed, user-friendly `PlantDexException(code: 'ai_provider_unconfigured', retryable: false)` telling the operator which server secret to add—no silently faked species names in production. *(A clearly labeled `demoMode` flag will NOT be enabled by default; if desired for offline UI testing during development, it requires an explicit server-side config opt-in and renders a visible "Demo Data" badge.)*

---

## 5. Database Schema & `.spy.yaml` Data Models

All app tables use **`UuidValue?, defaultPersist=random_v7`** primary keys (matching `serverpod_auth_core_user` style and preventing sequential ID enumeration). Internal storage paths stay `scope=serverOnly` so clients cannot forge or manipulate object paths.

### Entity-Relationship Diagram

```mermaid
erDiagram
  serverpod_auth_core_user ||--o{ plant_scan : owns
  serverpod_auth_core_user ||--o{ plant_journal_entry : owns
  serverpod_auth_core_user ||--o{ discovery_like : likes
  plant_scan |o--o| plant_journal_entry : "saved from (SetNull)"
  plant_journal_entry ||--o| community_discovery : "published as (Cascade)"
  community_discovery ||--o{ discovery_like : receives

  plant_scan {
    uuid id PK
    uuid authUserId FK
    text status
    bool autoEnhanceRequested
    bool wasEnhanced
    double beforeSharpness
    double afterSharpness
    double beforeBrightness
    double afterBrightness
    double beforeContrast
    double afterContrast
    text commonName
    text scientificName
    double confidence
    timestamptz createdAt
  }

  plant_journal_entry {
    uuid id PK
    uuid authUserId FK
    uuid scanId FK "nullable, unique"
    text commonName
    text scientificName
    text nickname
    text notes
    double latitude "private"
    double longitude "private"
    text locationLabel
    bool isSharedToCommunity
    timestamptz observedAt
  }

  community_discovery {
    uuid id PK
    uuid journalEntryId FK "unique"
    uuid authUserId FK
    text authorDisplayName
    text commonName
    text scientificName
    text locationLabel "city/region only"
    int likeCount
    timestamptz publishedAt
  }

  discovery_like {
    uuid id PK
    uuid discoveryId FK
    uuid authUserId FK "unique with discoveryId"
    timestamptz createdAt
  }
```

### Planned `.spy.yaml` File Layout (under `plantdex_server/lib/src/`)

#### A. Shared Error Model
`shared/plantdex_exception.spy.yaml`
```yaml
exception: PlantDexException
fields:
  code: String
  message: String
  retryable: bool, default=false
```

#### B. Scan & Enhancement Models (`scans/`)
`scans/scan_status.spy.yaml`
```yaml
enum: ScanStatus
values:
  - pendingUpload
  - uploaded
  - enhancing
  - identifying
  - completed
  - failed
```

`scans/enhancement_step.spy.yaml`
```yaml
enum: EnhancementStep
values:
  - downscaled
  - exposureLift
  - contrastStretch
  - unsharpMask
  - whiteBalance
  - noiseSmooth
```

`scans/image_quality_metrics.spy.yaml` *(DTO)*
```yaml
class: ImageQualityMetrics
fields:
  overallBefore: double
  overallAfter: double
  sharpnessBefore: double
  sharpnessAfter: double
  brightnessBefore: double
  brightnessAfter: double
  contrastBefore: double
  contrastAfter: double
  qualityFlags: List<String>
  appliedSteps: List<EnhancementStep>
  wasEnhanced: bool
  processingMs: int
```

`scans/care_guide.spy.yaml` *(DTO)*
```yaml
class: CareGuide
fields:
  watering: String
  sunlight: String
  soil: String
  humidity: String
  toxicityNote: String
  funFact: String
  careTips: List<String>
```

`scans/plant_candidate.spy.yaml` *(DTO)*
```yaml
class: PlantCandidate
fields:
  commonName: String
  scientificName: String
  confidence: double
```

`scans/upload_ticket.spy.yaml` *(DTO)*
```yaml
class: UploadTicket
fields:
  scanId: UuidValue
  uploadDescription: String
  expiresAt: DateTime
```

`scans/plant_scan.spy.yaml` *(Database table: `plant_scan`)*
```yaml
class: PlantScan
table: plant_scan
fields:
  id: UuidValue?, defaultPersist=random_v7
  authUser: module:serverpod_auth_core:AuthUser?, relation(onDelete=Cascade)
  status: ScanStatus, default=pendingUpload
  autoEnhanceRequested: bool, default=true
  rawStoragePath: String, scope=serverOnly
  enhancedStoragePath: String?, scope=serverOnly
  mimeType: String
  byteLength: int
  widthPx: int?
  heightPx: int?
  wasEnhanced: bool, default=false
  overallBefore: double?
  overallAfter: double?
  sharpnessBefore: double?
  sharpnessAfter: double?
  brightnessBefore: double?
  brightnessAfter: double?
  contrastBefore: double?
  contrastAfter: double?
  qualityFlags: List<String>?
  appliedSteps: List<String>?
  processingMs: int?
  commonName: String?
  scientificName: String?
  family: String?
  confidence: double?
  watering: String?
  sunlight: String?
  soil: String?
  humidity: String?
  toxicityNote: String?
  funFact: String?
  careTips: List<String>?
  alternativesJson: String?, scope=serverOnly
  errorMessage: String?
  createdAt: DateTime, default=now
  updatedAt: DateTime, default=now
indexes:
  plant_scan_user_created_idx:
    fields: authUserId, createdAt
```

> **Note:** Quality metrics and care fields are stored as **flat SQL columns** on `plant_scan` for clean indexing/querying/migrations, while endpoints map them into rich nested `PlantScanView` DTOs (`ImageQualityMetrics`, `CareGuide`, `List<PlantCandidate>`, plus fresh download URLs).

`scans/plant_scan_view.spy.yaml` *(DTO)*
```yaml
class: PlantScanView
fields:
  id: UuidValue
  status: ScanStatus
  rawImageUrl: String
  enhancedImageUrl: String?
  quality: ImageQualityMetrics?
  commonName: String?
  scientificName: String?
  family: String?
  confidence: double?
  careGuide: CareGuide?
  alternatives: List<PlantCandidate>
  errorMessage: String?
  createdAt: DateTime
```

#### C. Personal Plant Journal Models (`journal/`)
`journal/plant_journal_entry.spy.yaml` *(Database table: `plant_journal_entry`)*
```yaml
class: PlantJournalEntry
table: plant_journal_entry
fields:
  id: UuidValue?, defaultPersist=random_v7
  authUser: module:serverpod_auth_core:AuthUser?, relation(onDelete=Cascade)
  scan: PlantScan?, relation(onDelete=SetNull)
  rawStoragePath: String?, scope=serverOnly
  imageStoragePath: String, scope=serverOnly
  commonName: String
  scientificName: String
  family: String?
  confidence: double
  wasEnhanced: bool, default=false
  sharpnessDelta: double?
  brightnessDelta: double?
  contrastDelta: double?
  watering: String
  sunlight: String
  soil: String
  humidity: String
  toxicityNote: String
  funFact: String
  careTips: List<String>
  nickname: String?
  notes: String, default=''
  latitude: double?
  longitude: double?
  locationLabel: String?
  isSharedToCommunity: bool, default=false
  observedAt: DateTime, default=now
  createdAt: DateTime, default=now
  updatedAt: DateTime, default=now
indexes:
  journal_user_observed_idx:
    fields: authUserId, observedAt
  journal_scan_unique_idx:
    fields: scanId
    unique: true
```

`journal/create_journal_request.spy.yaml` *(DTO)*
```yaml
class: CreateJournalRequest
fields:
  scanId: UuidValue
  nickname: String?
  notes: String?
  latitude: double?
  longitude: double?
  locationLabel: String?
  shareToCommunity: bool, default=false
  observedAt: DateTime?
```

`journal/update_journal_request.spy.yaml` *(DTO)*
```yaml
class: UpdateJournalRequest
fields:
  entryId: UuidValue
  nickname: String?
  notes: String?
  locationLabel: String?
  isSharedToCommunity: bool?
  observedAt: DateTime?
```

`journal/journal_entry_view.spy.yaml` *(DTO)*
```yaml
class: JournalEntryView
fields:
  id: UuidValue
  imageUrl: String
  rawImageUrl: String?
  commonName: String
  scientificName: String
  family: String?
  confidence: double
  wasEnhanced: bool
  sharpnessDelta: double?
  brightnessDelta: double?
  contrastDelta: double?
  careGuide: CareGuide
  nickname: String?
  notes: String
  latitude: double?
  longitude: double?
  locationLabel: String?
  isSharedToCommunity: bool
  communityDiscoveryId: UuidValue?
  observedAt: DateTime
  createdAt: DateTime
  updatedAt: DateTime
```

`journal/journal_stats.spy.yaml` *(DTO)*
```yaml
class: JournalStats
fields:
  totalEntries: int
  uniqueSpecies: int
  sharedCount: int
  enhancedCount: int
```

#### D. Community Discovery Gallery Models (`community/`)
`community/community_discovery.spy.yaml` *(Database table: `community_discovery`)*
```yaml
class: CommunityDiscovery
table: community_discovery
fields:
  id: UuidValue?, defaultPersist=random_v7
  journalEntry: PlantJournalEntry?, relation(onDelete=Cascade)
  authUser: module:serverpod_auth_core:AuthUser?, relation(onDelete=Cascade)
  authorDisplayName: String
  imageStoragePath: String, scope=serverOnly
  commonName: String
  scientificName: String
  family: String?
  confidence: double
  wasEnhanced: bool, default=false
  watering: String
  sunlight: String
  soil: String
  humidity: String
  toxicityNote: String
  funFact: String
  careTips: List<String>
  caption: String, default=''
  locationLabel: String?
  likeCount: int, default=0
  publishedAt: DateTime, default=now
indexes:
  community_journal_unique_idx:
    fields: journalEntryId
    unique: true
  community_published_idx:
    fields: publishedAt
  community_species_idx:
    fields: commonName
```

`community/discovery_like.spy.yaml` *(Database table: `discovery_like`)*
```yaml
class: DiscoveryLike
table: discovery_like
fields:
  id: UuidValue?, defaultPersist=random_v7
  discovery: CommunityDiscovery?, relation(onDelete=Cascade)
  authUser: module:serverpod_auth_core:AuthUser?, relation(onDelete=Cascade)
  createdAt: DateTime, default=now
indexes:
  discovery_like_unique_idx:
    fields: discoveryId, authUserId
    unique: true
```

`community/community_discovery_view.spy.yaml` *(Sanitized Public DTO — NO email, NO raw GPS coordinates)*
```yaml
class: CommunityDiscoveryView
fields:
  id: UuidValue
  authorDisplayName: String
  isMine: bool
  imageUrl: String
  commonName: String
  scientificName: String
  family: String?
  confidence: double
  wasEnhanced: bool
  careGuide: CareGuide
  caption: String
  locationLabel: String?
  likeCount: int
  isLikedByMe: bool
  publishedAt: DateTime
```

`community/community_feed_page.spy.yaml` *(DTO)*
```yaml
class: CommunityFeedPage
fields:
  items: List<CommunityDiscoveryView>
  nextCursor: DateTime?
  hasMore: bool
```

`community/community_event_type.spy.yaml`
```yaml
enum: CommunityEventType
values:
  - added
  - updated
  - removed
  - likeChanged
```

`community/community_event.spy.yaml` *(Real-time WebSocket payload)*
```yaml
class: CommunityEvent
fields:
  type: CommunityEventType
  discoveryId: UuidValue
  discovery: CommunityDiscoveryView?
  likeCount: int?
  occurredAt: DateTime
```

---

## 6. Serverpod Endpoints, Security & Auth Rules

Separating **public read/stream** from **authenticated mutation** endpoints guarantees class-level `requireLogin => true` on every single write operation.

| Endpoint (Client Accessor) | Auth Policy | Methods | Validation & Behavior |
| :--- | :--- | :--- | :--- |
| `ScanEndpoint` (`client.scan`) | `requireLogin => true` | `requestScanUpload(fileName, mimeType, byteLength, autoEnhance)` → `UploadTicket`<br>`processScan(scanId, autoEnhance)` → `PlantScanView`<br>`getScan(scanId)` → `PlantScanView`<br>`retryIdentify(scanId)` → `PlantScanView` | Validates MIME type & size (`<= 8 MB`); derives user-scoped storage path `scans/<authUserId>/<scanId>/raw.<ext>` (never trusts client paths); verifies upload via `session.storage.verifyUpload`; verifies row ownership on every call; updates `ScanStatus`; returns fresh URLs + real enhancement metrics. |
| `JournalEndpoint` (`client.journal`) | `requireLogin => true` | `createEntry(CreateJournalRequest)` → `JournalEntryView`<br>`listEntries({query, limit, offset})` → `List<JournalEntryView>`<br>`getEntry(entryId)` → `JournalEntryView`<br>`updateEntry(UpdateJournalRequest)` → `JournalEntryView`<br>`deleteEntry(entryId)` → `bool`<br>`getStats()` → `JournalStats` | Verifies scan belongs to caller & is `completed`; validates string lengths & lat/lng bounds (`[-90, 90]`, `[-180, 180]`); snapshots image/care data into `plant_journal_entry`; syncing `isSharedToCommunity` runs inside `session.db.transaction` and emits a `CommunityEvent`; deletion cascades community post & likes and removes orphaned storage objects. |
| `CommunityEndpoint` (`client.community`) | `requireLogin => false` *(read-only, sanitized DTOs)* | `listDiscoveries({query, filterMode, cursor, limit})` → `CommunityFeedPage`<br>`getDiscovery(discoveryId)` → `CommunityDiscoveryView`<br>`watchFeed()` → `Stream<CommunityEvent>` | Read-only public feed. Never returns emails, internal storage paths, or exact raw lat/lng (only optional general `locationLabel`). Optionally reads `session.authenticated?.authUserId` only to compute `isLikedByMe` and `isMine`. Streams live events from `session.messages.createStream<CommunityEvent>('community_discoveries')`. |
| `CommunityActionsEndpoint` (`client.communityActions`) | `requireLogin => true` | `toggleLike(discoveryId)` → `CommunityDiscoveryView`<br>`setShared(entryId, share, {caption, locationLabel})` → `JournalEntryView` | Runs inside `session.db.transaction`: inserts or deletes `discovery_like` atomically, recalculates/updates `likeCount`, and posts `CommunityEvent` (`MessageScope.auto` — works locally without Redis and scales globally with Redis). |
| `UserProfileEditEndpoint` | Built-in (`serverpod_auth_idp_server`) | Standard profile edit methods (`UserProfileEditBaseEndpoint`) | Optional lightweight override allowing users to customize their botanist display name shown on community posts. |
| `EmailIdpEndpoint` & `JwtRefreshEndpoint` | Already wired in `lib/server.dart` | Pre-built Serverpod Auth IDP flows | Email verification codes log to server console in dev; sent via Serverpod Cloud email service in staging/production. |

> **Storage Note:** Raw photos are uploaded to `private` storage (visible only to their owner via time-limited signed URLs) and **enhanced photos** saved for journal/community sharing are written to `public` storage under server-generated UUID paths (`enhanced/<scanId>.jpg` / `community/<discoveryId>.jpg`) so public community cards load cleanly without leaking private unshared captures.

---

## 7. Flutter Screens, Riverpod State & Animation Plan

### Screen Map (Focused 3-Tab Shell + Seamless Modal/Push Flows)

```mermaid
flowchart TD
  Splash["SplashScreen (Animated Mascot Intro)"] --> Check{"Signed In?"}
  Check -- "Browse Gallery" --> Shell
  Check -- "Sign In / Scan / Journal" --> Auth["AuthScreen (Branded SignInWidget)"]
  Auth --> Shell

  subgraph Shell["AppShell (Floating 3-Tab Bar)"]
    Explore["Explore Tab: CommunityGalleryScreen"]
    ScanBtn["Center Hero CTA: Scan"]
    Journal["Journal Tab: JournalScreen"]
  end

  ScanBtn --> Scanner["ScannerScreen (Live Camera + File Picker Fallback)"]
  Scanner --> Enhance["EnhanceAndIdentifyScreen (Scanner Beam + Before/After Slider)"]
  Enhance --> Detail["PlantDetailScreen (Hero Photo + Care Guide + Notes + Share)"]
  Explore -- "Hero Tap" --> Detail
  Journal -- "Hero Tap" --> Detail
  Shell --> Profile["ProfileSheet (Display Name, Stats, Sign Out)"]
```

1. **`SplashScreen`**: Animated botanical opening featuring an animated mascot / leaf-bloom motion, smooth brand wordmark reveal, and cross-fade transition into the app.
2. **`AuthScreen`**: Bespoke botanical wrapper over Serverpod's `SignInWidget` (email sign-in / registration / password reset). Users can freely browse the public **Explore** gallery; tapping **Scan**, **Journal**, or **Like** prompts sign-in cleanly.
3. **`AppShell`**: Persistent, high-craft floating bottom bar with **Explore**, elevated center **Scan** hero button, and **Journal**, plus a subtle top-right avatar opening **`ProfileSheet`** (stats + display name edit + sign out).
4. **`ScannerScreen`**: Live `camera` preview with animated corner reticle, subtle level grid, **Auto-Enhance** toggle pill, flash/camera switch buttons, and a sleek **Upload Photo** button (`image_picker`) so desktop/web previews without a webcam work seamlessly.
5. **`EnhanceAndIdentifyScreen`**: Choreographed processing canvas showing the captured photo under an animated glowing scanner beam, pulsing botanical mascot, and live 4-step status rail (*Uploading → Checking quality → Enhancing clarity → Identifying species*). Upon completion, seamlessly reveals:
   - Interactive **Before / After** split-handle comparison slider (drag left/right across raw vs. enhanced photo).
   - Real metric delta pills (Sharpness, Brightness, Contrast) + applied enhancement tags.
   - Animated radial **Confidence Arc**, species name, scientific name, family, alternative candidates, and care guide summary.
   - One-tap **Save to Journal** sheet (nickname, custom notes, optional GPS toggle via `geolocator`, optional **Share to Community** toggle).
6. **`JournalScreen`**: Personal collection dashboard with animated stat chips (`Total`, `Species`, `Enhanced`, `Shared`), search bar, filter chips, staggered animated plant cards with Hero tags, subtle GPS pill indicators, and polished empty/error/retry states.
7. **`CommunityGalleryScreen`**: Real-time shared gallery synced via Serverpod WebSocket Stream. Features a live `"New discovery just landed"` floating pill when another user publishes, staggered masonry/editorial card reveals, filter pills (`Recent`, `Most Liked`, `Enhanced`), and animated like-burst micro-interactions.
8. **`PlantDetailScreen`**: Shared **Hero** target with full-bleed parallax photo (plus owner-only Before/After toggle if enhanced), animated confidence arc, Care Guide cards (Watering, Sunlight, Soil, Humidity, Toxicity, Fun Fact), editable personal notes, optional GPS badge, **Share to Community** morphing toggle, Like counter, and delete confirmation dialog.

### Riverpod State Architecture

Every async provider conforms to a strict **4-state contract** (`loading` / `empty` / `success` / `error`) rendered through a shared `AsyncStateView<T>` widget with animated botanical skeleton loaders, friendly illustrated empty states, and actionable error + retry views:

| Provider | Type | Responsibility & States |
| :--- | :--- | :--- |
| `serverpodClientProvider` | `Provider<Client>` | Exposes initialized Serverpod `Client` (overridable in tests). |
| `authStateProvider` | `Notifier<AuthViewState>` | Listens to `client.auth.authInfoListenable`; cleanly disposes listener. |
| `userProfileProvider` | `FutureProvider<UserProfileInfo?>` | Loads authenticated user's display name/profile for header & profile sheet. |
| `cameraSessionProvider` | `AsyncNotifier<CameraSessionState>` | Manages live `camera` init, torch/flip, permission-denied & web no-camera fallback states. |
| `locationCaptureProvider` | `AsyncNotifier<LocationContext?>` | Optional `geolocator` capture with graceful fallback if denied/unsupported. |
| `activeScanProvider` | `AsyncNotifier<ScanFlowState>` | Orchestrates pick/capture → signed upload → `processScan` → retry → reset. Exposes exact stage (`uploading`, `enhancing`, `identifying`, `ready`, `error`). |
| `journalListProvider` | `AsyncNotifier<List<JournalEntryView>>` | Search/filter, optimistic create/edit/delete with rollback on error, explicit empty state. |
| `journalStatsProvider` | `FutureProvider<JournalStats>` | Drives Journal header counters; refreshes cleanly on mutations. |
| `journalDetailProvider` | `FutureProvider.family<JournalEntryView, UuidValue>` | Fetches & caches single journal entry with loading/error/not-found handling. |
| `communityFeedProvider` | `AsyncNotifier<CommunityFeedState>` | Loads paginated feed via `listDiscoveries`, subscribes to `watchFeed` WebSocket stream (auto-reconnect/backoff), handles optimistic like toggle + server reconciliation, surfaces live arrival banner. |
| `navTabProvider` | `Notifier<AppTab>` | Tracks active tab (`explore` / `journal`) with smooth switcher transitions. |

### Motion & Animation Plan
*(Exact visual theme, color mood, layout composition, and mascot style will be selected from image mockups in **Phase 2**.)*

| Moment | Animation Spec |
| :--- | :--- |
| **Splash Opening** | Custom animated botanical mascot bloom/breathing + staggered wordmark fade (`~1.4 s`), seamless cross-fade to shell. |
| **Page & Modal Transitions** | Custom botanical fade-slide / shared-axis transitions (`280–360 ms`, `Curves.easeOutCubic`). |
| **Hero Flights** | Shared-element `Hero` on plant photo from Scanner result / Journal card / Community card → `PlantDetailScreen`. |
| **Processing Canvas** | Continuous glowing scanner beam sweeping vertically across photo + pulsing mascot idle loop + animated step-pill progress indicators. |
| **Before / After Slider** | Smooth drag divider with spring snap-hint on entry and real-time label fade (`RAW` vs. `ENHANCED`). |
| **Lists & Grids** | Staggered card entrance reveals (`45 ms` stagger, slide + fade + micro-scale). |
| **Micro-Interactions** | Springy press scale on buttons, radial confidence arc sweep (`800 ms`), morphing **Share to Community** pill, animated heart/leaf particle burst on Like, floating `"New discovery"` slide-down toast. |
| **Accessibility** | Respects `MediaQuery.disableAnimationsOf(context)` to tone down continuous motion when reduced motion is enabled. |

---

## 8. Planned Minimal Dependencies (Phase 3)

No dependencies have been installed yet. Planned additions during Phase 3:

- **`plantdex_server/pubspec.yaml`**:
  - `image` — Pure-Dart decoding, Laplacian sharpness/luminance/contrast analysis, adaptive exposure/contrast/unsharp-mask enhancement, JPEG encoding.
  - `http` — Server-side calls to Gemini Vision API (no secret ever sent to Flutter).
- **`plantdex_flutter/pubspec.yaml`**:
  - `flutter_riverpod` — State management (`AsyncNotifier`, `FutureProvider`, `ProviderScope`).
  - `camera` — Live sensor preview & photo capture (+ web support via `camera_web`).
  - `image_picker` — Graceful upload fallback on web/desktop previews without a webcam.
  - `geolocator` — Optional GPS/location tagging for Journal entries.
  - `flutter_animate` — Clean, declarative staggered reveals, shimmers, and micro-interactions.
  - *(Already installed: `google_fonts: ^8.1.0`, `serverpod_flutter: 4.2.0`, `serverpod_auth_idp_flutter: 4.2.0`.)*

*(Platform permissions to add in Phase 3: `CAMERA` + `ACCESS_COARSE_LOCATION` / `ACCESS_FINE_LOCATION` in `AndroidManifest.xml`, and `NSCameraUsageDescription` / `NSLocationWhenInUseUsageDescription` in `ios/Runner/Info.plist`.)*

---

## 9. Running Locally & Deploying to Serverpod Cloud

### A. Running Locally (Serverpod App Studio)
1. Open the project folder `d:\PlantDex\plantdex` in **Serverpod App Studio**.
   - App Studio automatically starts the embedded PostgreSQL database, Serverpod runner (`plantdex_server`), and Flutter live preview (`plantdex_flutter` via `lib/driver.dart`).
   - Keep the app inside Serverpod App Studio — no need to launch separate `flutter run` or browser processes manually.
2. **Database Migrations** *(after Phase 3 model changes)*:
   - Use **Server menu (`Ctrl+M` on Windows / `⌘M` on Mac)** in Serverpod App Studio (or the `serverpod` MCP `create_migration` / `apply_migrations` tools).
3. **AI Provider Secret (Local Dev — Never Commit)**:
   - Add your API key in `plantdex_server/config/passwords.yaml` (already gitignored!) under `development:` (e.g., `geminiApiKey: "<your-key>"`).
   - Alternatively, supply `SERVERPOD_PASSWORD_geminiApiKey` via environment variable.
   - *Email verification codes during local registration appear in **Logs → Show Logs** in Serverpod App Studio.*
4. **Hot Restart & Verification**:
   - Use the **Hot Restart (⚡ / `Ctrl+R`)** button in App Studio after structural changes.
   - Run `dart analyze`, `dart format`, and server integration tests (`dart test` inside `plantdex_server/`).

### B. Deploying to Serverpod Cloud
1. **No extra storage or email wiring required** — `plantdex_server/lib/server.dart` already uses `ServerpodCloudProvider.private` / `.public` (falling back to PostgreSQL only in local dev) and `ServerpodCloudEmailIdpConfig`.
2. **Add Production Secrets** in Serverpod Cloud (never in code or Git):
   - Configure `geminiApiKey` (and optional `plantNetApiKey`) as Serverpod Cloud secrets so `session.passwords['geminiApiKey']` resolves securely in staging/production.
3. **Publish**:
   - Click **Publish to Cloud** in **Serverpod App Studio's** side panel. First run guides creating a Serverpod Cloud project; subsequent clicks update the live deployment, run database migrations, and display your public HTTPS API & Web URLs.
4. *(Optional scaling)*: Enable Redis in `config/production.yaml` when running multiple server instances — `session.messages` already uses `MessageScope.auto`, so live Community Gallery events automatically fan out across the cluster.

---

## 10. Security, Privacy & Quality Checklist

- [ ] **Zero secrets** in Dart source, `.spy.yaml`, prompts, or Git (`config/passwords.yaml` stays gitignored).
- [ ] **Zero hand-edits** to generated code (`plantdex_server/lib/src/generated/` or `plantdex_client/lib/src/protocol/`).
- [ ] **Class-level `requireLogin => true`** on `ScanEndpoint`, `JournalEndpoint`, and `CommunityActionsEndpoint`.
- [ ] **Ownership checks** on every read/update/delete of `plant_scan` and `plant_journal_entry` rows.
- [ ] **Server-derived storage paths** scoped to authenticated `authUserId`; `verifyUpload()` enforced before processing.
- [ ] **Privacy by default**: Community Gallery DTOs omit user email, private raw image URLs, and exact GPS coordinates (sharing only an optional general `locationLabel`).
- [ ] **All Riverpod providers** handle `loading`, `empty`, `success`, and `error` states uniformly via `AsyncStateView<T>`.
- [ ] **Clean verification after each Phase 3 feature**: `dart analyze`, `dart format`, migration + client regen, server tests, and live preview / server log check.

---

## 11. Phase Gate & Next Steps

- [x] **Phase 1 — README / Architecture Plan** *(this document — awaiting your approval)*
- [ ] **Phase 2 — Visual UI / Layout Selection** *(visual image mockups for interface, layout, color mood, and mascot style — no code yet)*
- [ ] **Phase 3 — Build & Verify** *(feature-by-feature: `.spy.yaml` + endpoint → migration + client regen → Riverpod provider → animated Flutter UI → full verification)*

Please review this architecture plan and let me know if you **approve** it (or want any adjustments to models, endpoints, AI pipeline, or demo scope) so we can move to **Phase 2 — Visual UI / Layout Mockups**.
