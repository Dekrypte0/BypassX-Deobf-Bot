# Coverage matrix

No Luraph, MoonSec, or MoonVeil sample is present in this repository. Nothing
below is claimed beyond what the listed tests prove.

| Family / version | Fixture in repo | What is proven | Status |
| --- | --- | --- | --- |
| Generic: decimal/hex/unicode escapes | `engine/tests/fixtures/escaped_hello.lua` (synthetic) | literal decode, canonical re-encode | implemented |
| Generic: `string.char` with literal args | same fixture | folding, parenthesized output | implemented |
| Luraph (any version) | none | — | **not supported** |
| MoonSec V2 / V3 | none | — | **not supported** |
| MoonVeil 1.4.5 / 2.x | none | — | **not supported** |

"Supports every version" is not claimed. Any family support needs a fixture with
recorded provenance and a semantic (trace or output) comparison.
