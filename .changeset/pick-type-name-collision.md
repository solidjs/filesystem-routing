---
"filesystem-routing": patch
---

A `type` alias or `interface` that shares its name with a function or class in the same route file no longer keeps that declaration in a `?pick=` module. The pass read the type's own name as a use of the value, so picking `route` kept a same-named page component and everything it imports.
