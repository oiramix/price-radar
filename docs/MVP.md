# Price Radar — MVP (v1)

## One-line pitch
Point your camera at a shelf label. The app reads **barcode + price** and instantly tells you: **GOOD / OK / SUS / RIPOFF**, based on *your own local history* at that store.

## Core principle
- **Local-first, by design**: everything works offline.
- **No images stored by default**: extract data → save as tiny records.
- **Barcode is required for saving** (v1): keeps identity clean.

## v1 goals (must-have)
1) **Store-aware scanning**
   - When the scan screen opens, app determines current store via location *or* lets user pick a store manually.
   - Saved prices are tied to that store.

2) **Camera scan mode**
   - Live camera view shows both: barcode detection + a “capture label” action.
   - The capture action freezes a frame and OCRs the price label.
   - UI shows parsed price for quick confirm/edit.

3) **Verdict overlay**
   - After a scan, show verdict + reasons:
     - Last price at this store
     - Best price at this store (within lookback window)
     - % change

4) **History**
   - Store dashboard: recent scans, biggest increases, best deals
   - Product detail: price timeline (by store)

5) **Export**
   - Export records to CSV (share sheet).

## Non-goals (v1)
- No cloud sync / no community server
- No automatic “nearby better price”
- No saving full photos of labels (optional “proof” can be v2)

## Target Android versions
- **minSdk 26 (Android 8.0)**
- **targetSdk 35 (Android 15)**

## Primary user flows
1) First time in a store: open scan → confirm store name → scan item → save
2) Returning: open scan → store auto-selected → scan → instant compare
3) OCR fails: user edits price in 2 taps → save anyway
4) Review: open History → see changes for staples
5) Export: Settings → Export CSV

## Monetization (v1-ready)
- Free: unlimited scans, limited stores or limited export/history window
- Pro (one-time): unlimited stores + export + longer history + alerts
