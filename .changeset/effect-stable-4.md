---
'@umpire/effect': patch
---

Fix error normalization to work against Effect 4 stable (tested against 4.2.0). Stable leaf issues carry no message, so render them through SchemaIssue's default formatter; recurse through Encoding nodes; unwrap nested SchemaError wrappers. Both decode paths now store the raw issue tree consistently.
