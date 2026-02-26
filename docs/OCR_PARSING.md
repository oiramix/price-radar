# OCR parsing: shelf label → price

## Inputs
ML Kit Text Recognition returns blocks → lines → elements with bounding boxes and text.

## Output model
`ParsedLabel`
- `priceCents: Int?`
- `currency: String?` ("USD"/"EUR")
- `unitPriceCents: Int?`
- `unit: String?` ("kg","lb","oz","L")
- `name: String?`
- `confidence: Int` (0–100)
- `rawText: String` (debug)

## Goals (v1)
1) Extract **main price** reliably.
2) Make correction frictionless (edit in 2 taps).

## Price detection heuristics (v1)
1) Normalize text:
   - replace comma decimal with dot (e.g. "1,99" → "1.99")
   - remove spaces between digits
2) Find candidates via regex:
   - `(?<!\d)(\d{1,4})([.]\d{2})(?!\d)`  → "3.99"
   - currency-aware:
     - `$?\s*\d{1,4}[.]\d{2}`
     - `\d{1,4}[.]\d{2}\s*\$`
     - `€\s*\d{1,4}[.]\d{2}` etc.
3) Prefer candidate:
   - with currency symbol near it, else
   - with largest font / largest bounding box area (if available), else
   - closest to lower-right region (optional in v1; include later)
4) Convert to cents integer.

## Unit price detection (v1.1)
- Look for patterns like:
  - `\d+[.]\d{2}\s*/\s*(lb|oz|kg|L)`
  - `\d+[.]\d{2}\s*(USD|EUR)?\s*(per|/)\s*(lb|oz|kg|L)`
- If found, store unit price and unit.

## Name extraction (optional)
- Take the longest non-numeric line.
- Let user edit once; store as `canonicalName` for that barcode.

## UX requirement
- OCR never auto-saves.
- Always show a confirm/edit bottom sheet:
  - Price (big)
  - Store
  - Barcode
  - Optional name
  - Save / Cancel
