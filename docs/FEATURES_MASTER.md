# Master Feature Specification: Benchmark Parity & Core Differentiators

This document defines the complete functional scope of the platform across iOS, Android, Web, and Backend services. 
- **Part A (Parity):** Core photo/video management, backup, and intelligence capabilities benchmarked against Immich (v3.x).
- **Part B (Differentiators):** Architectural enhancements that solve multi-server isolation, WAF-friendly chunked sync, frictionless guest sharing, and group media curation.

---

## Part A: Baseline Feature Parity (Immich Benchmark)

### 1. Mobile App (iOS & Android)
- **Automated Background Backup:** Selective device album backup with background task scheduling (`BGProcessingTask` / `WorkManager`).
- **"Free Up Space" Utility:** Safely delete local device media after verifying server-side checksums.
- **Offline Gallery Caching:** Local thumbnail and preview caching for smooth scrolling without connectivity.
- **Live & Motion Photos:** Native playback for Apple Live Photos and Android Motion Photos.
- **Mobile Basic Editor:** Non-destructive crop, rotate, and mirror tools.
- **Slideshow & Casting:** Full-screen mobile slideshow mode and Chromecast/AirPlay casting to TVs.
- **Mobile OCR Overlay:** Detect and copy text directly from images on mobile.

### 2. Core Library, Timeline & Organization
- **Virtualized Chronological Timeline:** Smooth high-speed scrubbing grouped by date and location, plus a "Recently Added" view.
- **Albums & Collaborative Editing:** Shared albums where editors can add assets and update album titles/descriptions.
- **Hierarchical Tags & Favorites:** Multi-level tagging system and quick-access favorites.
- **Stacks & Auto-Stacking:** Group burst shots, RAW+JPEG pairs, and mobile app edits into collapsible stacks.
- **Archive & Locked Folder:** Hide non-essential screenshots/receipts from the main timeline (Archive) and PIN/biometric-protect sensitive media (Locked Folder).
- **Trash & Retention Policies:** Soft-delete bin with configurable auto-purge intervals.
- **Folder View:** Browse assets using their underlying storage directory hierarchy.

### 3. Media Format Support & Processing Pipeline
- **Broad Format Support:** Full support for standard images, RAW camera files, panoramas, and 360° interactive photos.
- **Hardware-Accelerated Video Transcoding:** FFmpeg integration (NVENC, VAAPI, QuickSync) generating web-ready streams and HTTP Live Streaming (HLS) adaptive bitrates.
- **Metadata & Sidecars:** Full EXIF/IPTC/XMP extraction and bidirectional XMP sidecar sync.
- **Storage Templates:** Customizable disk directory structures (e.g., `YYYY/MM/DD/filename`) and read-only External Library mounts.

### 4. Search & On-Premise Machine Learning
- **Facial Recognition & People Clustering:** Automated face detection, merging, and person naming, including cross-user people sharing within trusted groups.
- **CLIP Semantic Search:** Natural language image/video search (e.g., *"sunset at the beach"* or *"red car in snow"*).
- **Map View & Reverse Geocoding:** Interactive world map clustering assets by GPS coordinates, searchable by city, state, country, and points of interest.
- **Memories & Birthdays:** Automated *"On This Day"* highlights and person-specific birthday memories.
- **Automated Workflows:** Rule-based triggers for auto-tagging, archiving, or organizing incoming uploads.

### 5. Multi-User Administration, Security & Ops
- **Multi-User & OAuth/OIDC:** Isolated user accounts with local auth or external SSO (Authentik, Keycloak, Authelia).
- **Partner Sharing:** Optional library-level sharing between trusted household partners.
- **Activity, Comments & Notifications:** Per-asset comments, likes, and email/push notifications for album updates.
- **Integrity Reports & DB Backups:** Automated database backup/restore UI and storage checksum audits to flag missing or corrupted files.
- **CLI, REST API & Monitoring:** OpenAPI-documented REST endpoints, scoped API keys, bulk CLI importer, and Prometheus health metrics.

---

## Part B: Core Differentiators (Closing the Missing Gaps)

### 6. WAF-Safe, Resumable Chunked Ingestion (Web & Mobile)
- **Universal Chunked Protocol:** All uploads (iOS, Android, Web, CLI) split files into small, configurable chunks (default `<= 5MB–8MB`, `tus`-compatible) so large 4K/60fps videos never trigger `413 Payload Too Large` errors or timeouts behind Cloudflare Tunnels, NPM, Pangolin, or strict WAFs.
- **Byte-Offset Resumability:** Per-chunk SHA-256 verification and `HEAD` offset checks allow interrupted uploads to resume seamlessly across cellular/Wi-Fi handoffs.
- **Pre-Flight Hash Deduplication:** Clients compute full-file SHA-256 hashes prior to transfer; the server skips uploading bytes if the exact file already exists in the target space.

### 7. Isolated "Shared Spaces" vs. "Private Vaults"
- **First-Class Namespace Separation:** Eliminate the need to run two separate server instances. Every asset belongs either to a user's **Private Vault** or a dedicated **Shared Space** (e.g., for a trip, wedding, or friend group).
- **Clean Timeline Isolation:** Media inside a Shared Space stays in that communal pool and never pollutes members' personal camera roll timelines.
- **Mobile "Event Mode" Toggle:** Mobile app users can temporarily switch their auto-backup target from their `Private Vault` to an active `Shared Space` for the duration of an event.
- **One-Click Promotion:** Users can selectively copy/promote favorite shots from a `Shared Space` into their `Private Vault` with full metadata and contributor attribution intact.

### 8. Zero-Friction Guest Web Portals (No App, No Account)
- **Mobile-First Progressive Web App (PWA):** Friends without the app open a single canonical link (`photos.domain.com/s/<event-slug>`) in Safari/Chrome—no app install or account registration required.
- **Full-Resolution Bulk Web Uploads:** Guests select 200+ original photos/videos from their phone gallery and upload them reliably in the background via the chunked ingestion pipeline.
- **Streaming ZIP Downloads:** Guests can select individual items or download entire event albums as a single, zero-memory-overhead streaming ZIP archive.
- **Granular Link Controls:** Configure links as *View-Only*, *Upload-Only (Dropzone)*, or *Full Collaborative*, with optional passphrases and expiration dates.

### 9. Server-to-Server Federation & Single-URL Sync
- **Cross-Instance Album Linking:** Two independent self-hosted servers can peer via signed API keys/webhooks to mirror a `Shared Space` or album under a single canonical URL.
- **Cross-Server Deduplication:** Sync daemons exchange SHA-256 manifests before transferring media so identical files shared across servers are never duplicated or re-downloaded.
- **Bidirectional Metadata Sync:** Comments, favorites, and new uploads propagate automatically between paired instances.

### 10. Media Provenance, Tracking & Post-Event Curation
- **Contributor Attribution & Receipts:** Every asset records who uploaded it (authenticated user, federated peer, or guest display name), upload timestamp, and download/view history.
- **Perceptual Near-Duplicate Detection (pHash):** Automatically flags compressed messaging-app copies (WhatsApp/iMessage) alongside original camera files so the highest-resolution version is retained.
- **Collaborative Triage / Swipe Curation:** A fast, group-friendly voting interface where event participants swipe/vote on top picks and collapse burst duplicates before archiving the final album.
