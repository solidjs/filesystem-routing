---
"filesystem-routing": patch
---

A `?pick=` module now writes an import whose remaining specifiers are all inline `type` specifiers as `import type { … }`. Under `verbatimModuleSyntax`, `import { type X } from "./m"` compiles to a bare `import "./m"`, so a module the pick had cut off, and everything it imports, was loaded anyway.
