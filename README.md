# TavernKeeper

**Multi-Platform Tabletop RPG Campaign Manager, Audited Pix Billing Ledger & Real-Time TV Scene Director**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.13-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%7C%20RLS%20%7C%20Realtime-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Riverpod](https://img.shields.io/badge/State-Riverpod%203-00A8E8)](https://riverpod.dev)
[![Firebase Hosting](https://img.shields.io/badge/Hosting-Firebase-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Release](https://img.shields.io/github/v/release/BryanSemann/tavernkeeper-releases?label=Latest%20Release)](https://github.com/BryanSemann/tavernkeeper-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-Web%20%7C%20Android%20%7C%20iOS-6E40C9)](#download--installation)

> **Note for Recruiters & Reviewers:** The TavernKeeper source code is maintained in a private repository. This public repository serves as the **official technical showcase** and **automated release distribution hub** (Android `.apk` & iOS `.ipa` built via GitHub Actions).

---

## Product Overview

**TavernKeeper** is a production-grade, cross-platform application built for tabletop RPG Game Masters (GMs) and players. It unifies two core workflows into a single responsive experience across **Web, Android, and iOS**:

1. **Campaign, Attendance & Financial Management:** Organize campaigns, track session quorum/attendance, manage player character sheets, and run an audited Pix-based session credit ledger.
2. **Scene Director (Live Tabletop TV Projection):** A private GM control panel that projects maps, ambient visuals, fog of war, turn trackers, and audio to a shared tabletop TV — supporting both **zero-backend local projection** and **cross-device remote TV pairing**.

---

## Screenshots Gallery

### Desktop Command Center & Live Scene Director

| Desktop Dashboard | Live Scene Director |
| :---: | :---: |
| ![TavernKeeper Desktop Dashboard](assets/desktop-dashboard.png) | ![TavernKeeper Scene Director](assets/scene-director.png) |
| *Responsive desktop navigation & campaign overview* | *GM live control panel with monitor, scenes, fog & audio* |

### Mobile Experience (GM & Player Views)

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/master-mobile-dashboard.png" width="210" alt="GM Mobile Dashboard" /><br />
      <sub><b>GM Mobile Dashboard</b><br />Quick shortcuts & live table status</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/financial-pix-management.png" width="210" alt="Financial & Pix Queue" /><br />
      <sub><b>Audited Pix Queue</b><br />Approve, reject, or void transactions</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/player-mobile-portal.png" width="210" alt="Player Portal" /><br />
      <sub><b>Player Portal</b><br />Session credits, RSVP & campaigns</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/character-editor.png" width="210" alt="Character Editor" /><br />
      <sub><b>Character Editor</b><br />Persistent character profiles</sub>
    </td>
  </tr>
</table>

---

## Key Features

### 1. Campaign, Session & Player Portal
- **Role-Based Access Control (RBAC):** Distinct experiences and permissions for `ADMIN`, `MASTER` (GM), and `PLAYER` roles.
- **Invite-Code Onboarding & Quorum Tracking:** Players join campaigns via invite codes, confirm session attendance, and manage character profiles.
- **Flicker-Free Silent Refresh:** Background data synchronization (`silent: true`) preserves scroll position and open forms without full-screen loading spinners.

### 2. Audited Financial & Pix Billing Engine
- **Session Credit Ledger:** Tracks per-player session credits, retroactive payments, and Pix checkout flows.
- **Immutable Audit Trail (`financial_audit_log`):** Physical `DELETE` operations on financial records are blocked at the database level.
- **Atomic PostgreSQL RPCs:** `void_transaction(id, reason)` atomically reverses credits and attendance while preserving history as `VOIDED`; `adjust_member_credits(id, delta, reason)` enforces role-aware auditing.

### 3. Scene Director (Live Tabletop TV Projection)
- **Local Mode (Zero-Backend):** Instant second-screen projection (`/mesa`) using `BroadcastChannel` + `localStorage` + browser **IndexedDB** (`tavernkeeper_media`, supporting local media assets up to 50 MB).
- **Remote TV Mode:** Cross-device pairing via a 6-character code and QR Code over **Supabase Realtime** (`tv-<CODE>` broadcast channel) with auto-renewing temporary signed Storage URLs.
- **Strict Privacy Boundary:** The public TV view receives only `PublicDisplayState` — private GM notes, scene titles, hidden combatants, and private trackers never leave the GM panel.
- **Interactive Tabletop Tools:**
  - **Fog of War:** Brush and rectangle reveal/cover tools with normalized coordinates that stay aligned under pan, zoom, and 90° rotation.
  - **Framing & Media:** Live-synced pan/zoom/rotate, ambient soundtracks, layered SFX, and support for images, `.mp4`/`.webm`, and embedded YouTube.
  - **System-Agnostic Combat & Trackers:** Turn Order (Initiative & Freeform Spotlight modes), Tension/Fear meters, and Progress/Consequence Countdown timers.

---

## Tech Stack & Architecture

| Layer | Technologies |
| :--- | :--- |
| **Client** | Flutter (Web, Android, iOS), Dart 3, Riverpod 3, `go_router` |
| **Local / Offline** | `BroadcastChannel`, `IndexedDB`, `shared_preferences` |
| **Backend (BaaS)** | Supabase (Auth, PostgreSQL, RLS, RPCs, Storage, Realtime, Deno Edge Functions) |
| **Hosting & CI/CD** | Firebase Hosting (Preview & Production), GitHub Actions (Ubuntu & macOS runners) |

```mermaid
flowchart LR
  GM["GM Client (Flutter Web / Mobile)"]
  TVLocal["Local TV Window (BroadcastChannel + IndexedDB)"]
  TVRemote["Remote TV / Projector (QR Code + /mesa)"]
  SBAuth["Supabase Auth & PostgreSQL (RLS + RPCs)"]
  SBReal["Supabase Realtime & Storage"]
  SBEdge["Supabase Edge Functions (Deno)"]
  FB["Firebase Hosting (Web CDN)"]

  GM -->|"Same-Origin Sync"| TVLocal
  GM -->|"Auth & Audited Ledger"| SBAuth
  GM -->|"tv-CODE Broadcast & Signed URLs"| SBReal
  SBReal -->|"PublicDisplayState Only"| TVRemote
  GM -->|"Image Proxy & AI Improv"| SBEdge
  FB -->|"Serves Release Web Build"| GM
```

---

## Engineering Highlights & Quality Metrics

- **84 Automated Test Files:** Unit, widget, and integration tests (`flutter analyze` + `flutter test`), complemented by automated Chrome E2E verification across `360×800`, `390×844` (mobile), and `1440×1000` (desktop) viewports.
- **20 SQL Migrations & Dedicated DB Security CI:** Every Pull Request spins up an ephemeral local Supabase PostgreSQL stack and executes `db-security` tests validating Row-Level Security (RLS) policies and RPC authorization.
- **3 Supabase Edge Functions:**
  - `delete-account`: Secure account deletion workflow.
  - `image-search`: CORS-safe authenticated proxy with strict MIME type and 50 MB size validation before media ingestion.
  - `improv-suggest`: AI-assisted GM improvisation support.
- **Multi-Platform CI/CD Pipeline:** Automated PR quality & DB security gates → Firebase Hosting PR preview channels → Production Web deployment → Automated Android `.apk` and macOS-built iOS `.ipa` release publishing mirrored to this repository.
- **AI-Native Engineering (AI-DLC):** Structured Architect-Worker orchestration (`AGENTS.md`), strict branch/PR enforcement via `.githooks/pre-push`, and mandatory sandbox-before-production rollout.

---

## Download & Installation

Grab the latest pre-built binaries from the [**Releases Page**](https://github.com/BryanSemann/tavernkeeper-releases/releases/latest) (current: **`v1.1.0`**):

- **Android:** [`tavernkeeper.apk`](https://github.com/BryanSemann/tavernkeeper-releases/releases/download/v1.1.0/tavernkeeper.apk)
  1. Download the `.apk` file on your Android device.
  2. Enable *Install unknown apps* for your browser/file manager if prompted, then tap to install.
- **iOS (Unsigned `.ipa`):** [`tavernkeeper-ios.ipa`](https://github.com/BryanSemann/tavernkeeper-releases/releases/download/v1.1.0/tavernkeeper-ios.ipa)
  1. Download the unsigned `.ipa` package.
  2. Sideload/sign using **AltStore**, **Sideloadly**, or **Xcode** with your Apple Developer certificate.

---

## Author

**Bryan Augusto Semann**
- GitHub: [@BryanSemann](https://github.com/BryanSemann)
- LinkedIn: [linkedin.com/in/bryan-semann](https://linkedin.com/in/bryan-semann)
