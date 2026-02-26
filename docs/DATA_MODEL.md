# Data model (Room)

## Entities

### Store
- `storeId: String` (UUID)
- `name: String`
- `lat: Double`
- `lon: Double`
- `radiusMeters: Int` (default 120)
- `createdAt: Long`
- `lastSeenAt: Long`

### Product
- `barcode: String` (primary key; UPC/EAN/GTIN)
- `canonicalName: String?`
- `createdAt: Long`

### PriceRecord
- `id: String` (UUID)
- `barcode: String` (FK to Product)
- `storeId: String` (FK to Store)
- `timestamp: Long`
- `priceCents: Int`
- `currency: String` (e.g., "USD", "EUR")
- `unitPriceCents: Int?` (optional)
- `unit: String?` (e.g., "lb", "oz", "kg", "L")
- `nameSeen: String?` (OCR or user edit)
- `confidence: Int` (0–100)
- `source: String` (e.g., "ocr", "manual")

## Indexes
- PriceRecord: index on `(storeId, barcode, timestamp DESC)`
- PriceRecord: index on `(barcode, timestamp DESC)`
- Store: index on `(lat, lon)` (optional; use simple scan for small N)

## Retention
v1: no auto deletion.
v1.1: optional retention toggle:
- keep last N months (default 24)
- or cap records per store+barcode (e.g., 200)

## Migrations
Start at schema v1.
- Any future changes must increment Room version and add migrations.
