# Store matching (local-only)

## Purpose
Auto-select the store based on device location, without external APIs.

## Algorithm
1) Get location (coarse then fine if allowed).
2) Load all stores from DB.
3) Compute distance (Haversine) from location to each store's lat/lon.
4) Choose nearest store if distance <= store.radiusMeters.
5) Else: prompt to create a new store at this location, or pick manually.

## Defaults
- radiusMeters default: 120
- If user reports mismatch, allow editing radius in Store settings.

## Manual override
- Always allow selecting a store from list.
- Remember "last selected store" and use it if location is unavailable.

## Distance function
Haversine on WGS84:
- input: lat1,lon1, lat2,lon2
- output: meters
