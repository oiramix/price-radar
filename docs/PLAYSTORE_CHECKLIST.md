# Play Store checklist (v1)

## Target API
- compileSdk 35
- targetSdk 35
- minSdk 26
Google Play requires recent target API for new apps/updates. (See Android target API policy.) 

## Permissions
- Camera: declare and justify
- Location: optional; no background location

## Privacy policy
- Must have a privacy policy URL in Play Console.
- Must describe camera + location usage and local-only storage.

## Data Safety
- Declare what data is collected (if any), processed, shared.
- For v1 local-only: "No data shared".

## UX requirements
- Feature still works with location denied (manual store selection).
- Feature still works if OCR fails (manual price entry).

## Testing matrix
- Android 8, 9, 10, 11, 12, 13, 14, 15
- Various screen sizes
