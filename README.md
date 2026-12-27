<p align="center">
  <img src="website/logo.png" alt="PinPal Logo" width="84" />
</p>

<h1 align="center">PinPal</h1>

<p align="center">
  <strong>Everyone on one map.</strong><br/>
  Native Android social coordination, live trip tracking, Group Meet, QR connect, and real-time squad chat.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B-059669?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Kotlin-100%25-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Firebase-Auth_%7C_Firestore_%7C_RTDB-FFCA28?style=flat-square&logo=firebase&logoColor=0D1117" alt="Firebase" />
  <img src="https://img.shields.io/badge/Website-Responsive_APK_Hub-004AC6?style=flat-square" alt="Responsive Website" />
</p>

<p align="center">
  <img src="website/readme-banner.svg" alt="PinPal animated live route preview" width="100%" />
</p>

---

## Features

### Navigation & Design System
PinPal uses the dual-mode **Tactile Telemetry** design system (Light ceramic `#F4F6FB` / Dark obsidian `#0B0E14`) with `Alata` headlines, `Instrument Sans` UI copy, and `Red Hat Mono` tabular telemetry across a 4-tab bottom dock:

| Tab | Screen | What's Inside |
|-----|--------|---------------|
| **Home** | Home Dashboard | Destination search, Start Trip / Group Meet / Friends / Scan QR quick actions, active live-trip card, and authorized nearby friends |
| **Squads** | Squads List & Group Detail | Live/idle status, `All / Active now / Saved` filters, group creation, member avatars synced to latest profile photos, and role-based actions |
| **Chat** | Messages & Active Chat | `All / Unread / Live Trips` filters, group/personal/trip threads, quick actions (`Share ETA`, `Send Pin`, `On my way`), typing indicators, and tappable profile/group headers |
| **Profile** | Account & Settings | `My QR`, `Edit Profile`, Light/Dark/System appearance, auto-pause on arrival, connected squads count, and sign-out confirmation |

### Auth, Identity & Friends
- **Email/Password & Google Sign-In:** Firebase Authentication with Android Credential Manager, password reset, and automatic recovery if profile setup fails after account creation.
- **Unique PinPal IDs & QR Connect:** Collision-safe, immutable `PP-XXXX-XX` IDs stored atomically in `pinpalIds/{pinpalId}` (exact `get` lookup only; `list` denied). On-device QR generation (`My QR`) and scanning (`Scan PinPal QR`) with manual ID lookup.
- **Friends Lifecycle:** Real-time friend requests (`Accept` / `Decline`), dedicated Friend Profile Details screen, Quick Ping, direct personal chat, and **atomic mutual unfriend**.

### Live Trips & Group Meet
- **Start Trip (P2P / Duo):** Seater- or rider-initiated trips between accepted friends with mode-specific routing (**Two-Wheeler**, **Four-Wheeler**, **Walk**).
- **Group Meet:** Pin one shared meeting destination with live Geocoder search; each member travels with their own mode, distance, ETA, and status (`Joining`, `En Route`, `Arrived`).
- **Opt-In Sharing & Auto-Expiry:** Explicit sharing toggle synced between UI, `LocationTrackingService`, and Firestore `pausedMemberIds`. Empty active sessions automatically expire after 5 continuous minutes of zero participants (rejoining cancels the timer).
- **Fast First Fix & Retry:** Immediate location upload on start/resume (`getLastLocation` + `getCurrentLocation` fallback), `0m` GPS update distance with 12s stationary write throttling, and automatic retry on failed first uploads.
- **Map Markers:** Mappls vector maps with distinct random-colored teardrop member pins (DP in top circle, nib anchored on exact coordinates) and a clean crimson vector teardrop destination pin.

### Floating Live-Trip Island
- Persistent high-priority navigation notification (`Pause` / `Resume` / `Stop` / `Open Map`) synced with Firestore session pause state.
- Optional draggable floating pill overlay (`WindowManager`) when overlay permission is granted.

### Squads, RBAC & Chat Privacy
- **Per-Group Roles:** Regular members see `Join Live Map` and `Group Chat`; admins also get `Add Member` and `Manage Members` (enforced in both UI and Firestore rules).
- **Safe Group Deletion:** Only the group creator can delete a squad; deleting atomically archives its group chat so message history is preserved without orphan active inbox entries.
- **Participant-Scoped Typing:** Typing indicators live in Firestore `conversations/{convId}/typing/{userId}` with self-only writes, auto-expiry (`8s`), and participant-only reads. Legacy RTDB `typing` is locked down.

### Profile & Group Photos
- Client-side compression uploaded via a signed **Cloudflare Worker** (`cloudflare-cloudinary-worker/`) to **Cloudinary Free** — verifying Firebase ID token, ownership/admin role, format, size, and folder scope (`asset_folder`). No API secrets live in the APK or Git.

---

## Security Rules
- [`firestore.rules`](firestore.rules): Enforces accepted-friend trip creation, immutable `pinpalId`, exact-ID `pinpalIds` lookup, atomic friend acceptance & mutual unfriend, admin-only group membership updates, creator-only atomic group delete + chat archive, 5-minute empty-session expiry integrity, participant-only chat/messages/typing, and owner-only roster/pause mutations.
- [`database.rules.json`](database.rules.json): Scopes `groupLocations` and `groupPresence` reads/writes to RTDB session allowlist members (`groupSessions/{sessionId}/members/{uid}`) and denies legacy `typing` access.

> **Note:** Legacy active Group Meet sessions created before the RTDB allowlist rules must be recreated.

---

## Product Website (`website/`)

Standalone, zero-build responsive product website and APK download hub designed to match PinPal:

| Section | Highlights |
|---------|------------|
| **Header** | Sticky translucent bar with real logo, section anchors, and direct `Download APK` pill |
| **Hero** | Headline *"Everyone on one map."*, APK download button with version/size metadata, and a **3D Hero Phone** playing [`website/pinpal-ad.mp4`](website/pinpal-ad.mp4) (`1080×1920`, autoplay muted loop + mute/unmute toggle) |
| **Pinned Features Showcase** | **Apple-style native sticky phone** (desktop & mobile) that pins while scrolling through all 6 feature screens — Live Tracking, Group Map, Transport Modes, QR Instant Connect, Group Chat, and Floating Live-Trip Island — then unpins naturally into Download |
| **Download Section** | Single-source APK download card with version, size, Android requirement, and 3-step install guide |
| **Footer** | Brand mark and quick links (`Features`, `Download APK`, `GitHub`, `Back to top`) |

### Website Animations & Interactions
- **Scroll-driven reveals:** Subtle slide-up entrances for hero copy, section headings, and download card.
- **Scroll-linked 3D phone motion:** Smooth `requestAnimationFrame`-interpolated `rotateX`/`rotateY` tilts on desktop (`>= 1025px`), automatically flattened on phones and portrait tablets to avoid edge clipping.
- **Pinned 6-screen transitions:** Progress-mapped sticky scroll track with directional card crossfades, animated SVG route drawing (replays on Live Tracking), pulsing radar rings, spring pin-drop entrances, expandable live-trip island, clickable progress dots (`01 / 06`–`06 / 06`), and interactive `2-Wheeler` / `4-Wheeler` / `Walk` mode previews.
- **Touch & accessibility:** Hover transforms run only on `@media (hover: hover) and (pointer: fine)`; `prefers-reduced-motion: reduce` disables motion and restores a normal stacked layout.
- **Responsive verified:** Fluid `clamp()` typography/spacing and `aspect-ratio` phone/video framing verified with zero horizontal overflow across `360px`, `390px`, `430px`, `768px`, `1024px`, `1440px`, and `1920px`.

### Preview, Update APK & Host
- **Local preview:** Open [`website/index.html`](website/index.html) directly in a browser (or serve `website/` with any static server).
- **Update the APK link:** Edit **only** `PINPAL_RELEASE` at the top of [`website/script.js`](website/script.js) (`version`, `fileSize`, `minAndroid`, `apkUrl`, `apkFileName`). Every button, badge, and spec line updates automatically.
- **Deploy:** Upload the `website/` folder (including `logo.png`, `pinpal-ad.mp4`, and your signed APK or external release URL) to GitHub Pages, Netlify, Cloudflare Pages, or any static host. No build step required.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Language & UI** | Kotlin, Jetpack Compose (Material 3), `Alata` / `Instrument Sans` / `Red Hat Mono` |
| **Architecture** | MVVM + Repository, Coroutines & StateFlow, WorkManager |
| **Backend & Auth** | Firebase Auth (Email + Google Credential Manager), Cloud Firestore, Realtime Database, FCM, Crashlytics, App Check |
| **Maps & Location** | Mappls Maps SDK, FusedLocationProviderClient, Android Geocoder |
| **Media & QR** | Cloudinary (signed via Cloudflare Worker), Coil Compose, UCrop, ZXing |
| **Website** | Static HTML, CSS, vanilla JS (zero build step / CDN runtime) |

---

## Project Structure

```text
app/                            Android app (com.poolride.app, minSdk 26, targetSdk 35)
cloudflare-cloudinary-worker/   Signed Cloudinary upload Worker + folder-role setup script
tests/firestore/                5 Firebase Emulator security-rule test suites (.cjs)
website/                        Responsive APK download & product showcase site
firestore.rules                 Cloud Firestore security rules
database.rules.json             Firebase Realtime Database security rules
firebase.json                   Local emulator configuration
SETUP.md                        Detailed local & cloud setup guide
```

---

## Build & Verification

See [`SETUP.md`](SETUP.md) for `local.properties` keys, Google Sign-In SHA setup, and Cloudinary Worker configuration.

```powershell
# Android unit tests & debug APK
.\gradlew.bat testDebugUnitTest assembleDebug --no-daemon

# Firestore security-rule emulator suites (requires Java 21 / Android Studio JBR on PATH)
npx firebase emulators:exec --only firestore --project demo-pinpal `
  "node tests/firestore/group-chat-rules.cjs && node tests/firestore/pinpal-security-rules.cjs && node tests/firestore/friend-requests-rules.cjs && node tests/firestore/group-delete-chat-rules.cjs && node tests/firestore/trips-and-session-expiry-rules.cjs"
```

---

## License
See [`LICENSE`](LICENSE).
