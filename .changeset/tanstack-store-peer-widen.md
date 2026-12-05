---
'@umpire/tanstack-store': patch
---

Widen the `@tanstack/store` peer range from `^0.9.3` to `>=0.9.3 <1`, so the current 0.11.x line resolves. The caret on a 0.x version excluded every release after 0.9. The adapter relies only on the structural `state`/`subscribe` contract, which the suite now verifies against both 0.9.3 and 0.11.3. Dev deps target `^0.11.3`.
