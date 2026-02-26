# Verdict engine

## Purpose
Classify price as GOOD / OK / SUS / RIPOFF based on local history.

## Inputs
- current: priceCents, storeId, barcode
- history (for same store + barcode):
  - lastPriceCents?
  - bestPriceCents? (within lookback, default 180 days)
  - medianPriceCents? (optional; v1 can skip)

## Lookback windows
- last price: most recent record
- best price: last 180 days (configurable)
- if no history: verdict = OK with "first time" message

## Rules (v1)
Let:
- last = lastPriceCents (if exists)
- best = bestPriceCents (if exists)

Compute:
- deltaLastPct = (price-last)/last
- deltaBestPct = (price-best)/best

Thresholds:
- GOOD: deltaBestPct <= +0.02  (within 2% of best)
- OK:   deltaLastPct between -0.05 and +0.10
- SUS:  deltaLastPct between +0.10 and +0.25
- RIPOFF: deltaLastPct > +0.25

Fallbacks:
- If last missing but best exists: compare to best.
- If only one record exists: OK unless extreme (optional).

## Output
`VerdictResult`
- verdict: enum {GOOD, OK, SUS, RIPOFF}
- title: String
- reason: String (must mention comparison numbers)
- lastPriceFormatted?
- bestPriceFormatted?

## Copy style (v1)
Keep it playful but not defamatory:
- "SUS pricing detected"
- "Above your usual price"
- "Looks good to me"
