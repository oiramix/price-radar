# Test plan (v1)

## Devices/Android versions
- API 26 (Android 8)
- API 28 (Android 9)
- API 29 (Android 10)
- API 30 (Android 11)
- API 31 (Android 12)
- API 33 (Android 13)
- API 34 (Android 14)
- API 35 (Android 15)

## Test scenarios
### Permissions
- Deny camera → app must show explanation + retry; scanning disabled.
- Deny location → manual store selection required; app must still scan and save.
- Grant all → auto store selection works.

### Scan
- Barcode detected quickly, product created if missing.
- Capture label OCR returns price; confirm sheet shows.
- OCR fails → user enters price manually; save works.

### Store
- Create store at location; revisit → auto-match.
- Manual override store; save record uses selected store.

### History
- Store dashboard loads quickly with 1000+ records.
- Product timeline shows sorted results.

### Export
- CSV export produces correct columns and is shareable.

### Stability
- Rotate screen; background app; return; no crashes.
- Low memory conditions: camera restarts cleanly.
