# CHANGELOG

All notable changes to FerryKYC are documented here. I try to keep this up to date.

---

## [2.4.1] - 2026-05-30

- Fixed a race condition in the USCG manifest submission queue that was causing duplicate CG-4716 entries when operators confirmed boarding too fast — this was #1337 and honestly embarrassing that it made it to prod
- Watchlist screening timeout bumped from 8s to 15s to account for OFAC endpoint slowness during peak summer sailings
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Seasonal route scheduling now handles overnight gaps correctly — previously the system would throw a fit if a route had no departures between midnight and 4am, which is basically every small operator in the winter (#892)
- Added support for multi-leg passenger manifests so through-passengers don't get re-screened on every segment; this was the most requested thing since launch and I finally had a long enough weekend to do it right
- Improved CG-4716 field validation to catch the malformed date formats that USCG's portal rejects without telling you why
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched the passenger ID deduplication logic that was merging records for people with the same name and approximate DOB — this was a real compliance problem and fix was not optional (#441)
- Dashboard now shows submission status per departure instead of per route, which is how operators actually think about their day

---

## [2.2.0] - 2025-09-19

- Initial support for XML batch manifest exports in the format USCG National Vessel Documentation Center actually wants, rather than the format I assumed they wanted when I wrote the first version
- Watchlist match confidence scores are now surfaced in the operator UI instead of just logged; turns out people want to know when a hit is "John Smith, common name" vs. "exact passport number match"
- Fixed an edge case where the route importer would silently drop stops if the terminal name contained an ampersand (#798)
- Minor fixes