# Milestones (v1)

## M1 — Foundation & compliance
**Deliverables**
- Android project created (Kotlin + Compose).
- compileSdk=35, targetSdk=35, minSdk=26.
- Navigation + base theme.
- Runtime permissions and “why we need it” pre-prompts.

**Acceptance**
- App launches and navigates.
- No permission requested until user opens Scan.
- Denying permissions does not crash; app offers manual alternatives.

---

## M2 — Local data model + CSV export
**Deliverables**
- Room entities/DAOs for Store, Product, PriceRecord.
- Repositories with basic CRUD.
- CSV export via share sheet.

**Acceptance**
- Scans persist and show in history.
- Export produces a CSV file under 1–5 MB for typical use.

---

## M3 — Store identity via location (local-only)
**Deliverables**
- On Scan open: detect location; match to nearest Store within radius.
- “Create store here” + “Pick store manually” UI.

**Acceptance**
- Returning to the same store auto-selects it reliably.
- Location denied still works (manual store pick).

---

## M4 — Camera scan screen (barcode + OCR)
**Deliverables**
- CameraX preview.
- ML Kit barcode analyzer (live).
- “Capture label” → freeze frame → ML Kit text recognition → price parser.
- Confirm/edit sheet and Save.

**Acceptance**
- Barcode scan works in <1s typical.
- OCR returns candidate price often; editing is always easy.
- Save creates PriceRecord and shows verdict.

---

## M5 — Verdict engine
**Deliverables**
- Domain rules to classify GOOD/OK/SUS/RIPOFF.
- Reason lines: % change vs last + best price.

**Acceptance**
- Verdict always computed (even with minimal history).
- Results are deterministic and explainable.

---

## M6 — History & insights
**Deliverables**
- Store dashboard, product detail, SUS feed.
- Search by name/barcode.

**Acceptance**
- User can quickly see price changes for repeat buys.

---

## M7 — Monetization scaffold
**Deliverables**
- Billing integration stubs + feature gating (Pro unlock).
- No ads on Scan screen.

**Acceptance**
- App works fully without purchase.
- Unlock toggles features cleanly.

---

## M8 — Release hardening
**Deliverables**
- Crash-proof flows and QA checklist.
- Play listing assets checklist.
- Privacy Policy + Data Safety notes.

**Acceptance**
- Ready for closed testing upload.
