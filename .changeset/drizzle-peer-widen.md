---
'@umpire/drizzle': minor
---

Widen the drizzle-orm peer range to `>=0.45.0 <2 || >=1.0.0-rc.1 <2`, so the current stable 0.45.x line is supported alongside drizzle 1.0 (the prerelease comparator arm keeps every 1.0.0-rc.x matching). The adapter now uses `getTableColumns()` (present in both lines) instead of the 1.0-only `getColumns()`. Dev deps and integration tests target drizzle-orm 1.0.0-rc.6.
