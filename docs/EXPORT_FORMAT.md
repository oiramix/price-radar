# Export format (CSV)

## Files produced
1) `stores.csv`
2) `price_records.csv`
3) `products.csv` (optional)

## stores.csv columns
- schema_version
- store_id
- name
- lat
- lon
- radius_meters
- created_at
- last_seen_at

## price_records.csv columns
- schema_version
- record_id
- barcode
- store_id
- timestamp
- price_cents
- currency
- unit_price_cents
- unit
- name_seen
- confidence
- source

## products.csv columns (optional)
- schema_version
- barcode
- canonical_name
- created_at

## Requirements
- Use UTF-8
- Always include header row
- Use share sheet to export
- No photos exported in v1
