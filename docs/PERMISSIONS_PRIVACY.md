# Permissions & Privacy

## Permissions used
- CAMERA — to scan barcodes and price labels
- ACCESS_COARSE_LOCATION (optional fine) — to auto-select the current store

## Permission request UX
- Do not request on app start.
- Request when entering Scan screen.
- Show a pre-permission dialog explaining:
  - Camera is needed to read barcode/price tags.
  - Location is only used to tag which store you're in; you can disable and select store manually.

## Privacy promises (v1)
- All scan records are stored **locally on your device**.
- No images are stored by default.
- No data is uploaded anywhere (v1).

## Data Safety notes (Play Console)
- Collected: location (optional), barcode/price data (entered by user)
- Shared: none (v1)
- Processed: on-device OCR

## Files to include in repo
- `docs/PRIVACY_POLICY.md` (text version)
- `docs/DATA_SAFETY_NOTES.md`
