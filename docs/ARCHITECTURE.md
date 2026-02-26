# Architecture

## Tech choices
- Kotlin + Jetpack Compose UI
- CameraX for camera pipeline
- ML Kit: Barcode Scanning + Text Recognition
- Room for local storage
- Fused Location Provider for store selection
- Optional: Play Billing for Pro unlock

## Module layout (single app module, clean packages)
- `ui/` — Compose screens, navigation, UI state
- `ui/components/` — reusable components (chips, cards, dialogs)
- `ui/theme/` — theme, typography
- `domain/` — pure Kotlin logic (verdict engine, parsing helpers)
- `data/` — Room entities, DAOs, repositories
- `camera/` — CameraX setup, analyzers, frame capture
- `ocr/` — ML Kit text recognition + parsing pipeline
- `location/` — store matching + location provider wrapper
- `billing/` — billing wrapper + entitlement store
- `util/` — logging, time, formatting

## Data flow
- UI → ViewModel → Repository
- Repositories expose Flows (Room) and suspend functions for actions
- ViewModels hold UI state (sealed classes) and events

## Screens (Compose)
1) Home / Dashboard
2) Scan (camera)
3) Store picker / Store create
4) History (store)
5) Product detail
6) Settings (export, privacy, pro)

## Key design constraints
- Never block UI thread with OCR or database work.
- Treat OCR as “best effort”: always show confirm/edit.
- No images stored by default (only extracted data).
