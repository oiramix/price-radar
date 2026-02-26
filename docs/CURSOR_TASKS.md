# Cursor Tasks (build block-by-block)

> Goal: you (Cursor) implement each task fully, with clean code, tests where practical, and no scope creep.
> Repo: Android Kotlin + Compose, single module.

## Task 0 — Create project skeleton
- Create Android project with Compose.
- Set compileSdk=35, targetSdk=35, minSdk=26.
- Add packages: ui, data, domain, camera, ocr, location, billing, util.
- Add Navigation Compose.

## Task 1 — Room schema + repositories
Implement:
- Entities: StoreEntity, ProductEntity, PriceRecordEntity
- DAOs: StoreDao, ProductDao, PriceRecordDao
- Database: AppDatabase
- Repositories with Flows and suspend CRUD
Acceptance:
- Insert/store/query works in instrumentation test.

## Task 2 — Store matching service
Implement:
- Haversine distance utility
- StoreMatcher: given location + stores returns match or null
- Location wrapper that returns last known location (with permission checks)
Acceptance:
- Unit tests for distance and matching.

## Task 3 — CameraX preview + barcode analyzer
Implement:
- CameraX PreviewView in Compose (AndroidView)
- ImageAnalysis pipeline
- ML Kit Barcode Scanner analyzer returning barcode strings
Acceptance:
- On supported device/emulator camera, barcode detection callback works.

## Task 4 — Frame capture + OCR
Implement:
- When user taps "Capture label", capture a frame (Bitmap) from ImageAnalysis or ImageCapture.
- Run ML Kit Text Recognition on the bitmap.
- Return raw text blocks/lines.
Acceptance:
- OCR runs off main thread and returns text.

## Task 5 — Price parser
Implement:
- `PriceParser.parse(rawText, blocks)` returning priceCents + currency + confidence
- Heuristics from docs/OCR_PARSING.md
Acceptance:
- Unit tests for parsing "$3.99", "3,99 €", "12.50".

## Task 6 — Scan flow ViewModel + UI
Implement:
- ScanScreen with:
  - current store pill + change button
  - live barcode status
  - capture label button
  - confirm sheet (price editable)
  - save button
- Save creates Product if missing + PriceRecord
Acceptance:
- End-to-end flow saves and shows verdict.

## Task 7 — Verdict engine
Implement:
- domain VerdictEngine per docs/VERDICT_ENGINE.md
- Price formatting
- integrate into Scan result overlay + Product detail
Acceptance:
- Deterministic outputs + unit tests.

## Task 8 — History screens
Implement:
- Store dashboard list (recent)
- Product detail timeline
- SUS feed
Acceptance:
- Fast scrolling + correct ordering.

## Task 9 — Export CSV
Implement:
- ExportService that writes CSV into cache directory and shares via Intent.
Acceptance:
- CSV columns match docs/EXPORT_FORMAT.md

## Task 10 — Settings + Privacy
Implement:
- Settings screen:
  - privacy policy view
  - export button
  - data retention option placeholder
Acceptance:
- No crashes.

## Task 11 — Billing scaffold (optional for v1)
Implement:
- Entitlement store
- UI gating for export/unlimited stores
Acceptance:
- Stub works without purchase.
