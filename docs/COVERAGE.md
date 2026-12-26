# Coverage matrix

Each row lists the test that proves it. "Recovered" means the output has been
checked for semantic equivalence by running it (differential), not only that it
parses. Nothing is claimed beyond these rows.

## Samples in `engine/tests/corpus/` (see `manifest.json`)

| Sample | Role | Detection | Engine run | Semantic check | Status |
| --- | --- | --- | --- | --- | --- |
| synthetic-escapes.lua | synthetic (this repo) | none | exit 0 | differential PASS (CI) | escape decode + string.char fold verified |
| synthetic-algorithms.lua | synthetic (this repo) | none | exit 0 | differential PASS (local; CI on next run) | string.char in expression/method positions, escape forms, \z continuation |
| 77f-hello-src.lua | ground truth (77fuscator repo) | 77fuscator (text match) | identity | differential PASS (CI) | rewriter does not break plain source |
| 77f-bench-src.lua | ground truth | 77fuscator (text match) | identity | differential PASS (CI) | same |
| 77f-hello-obf.lua | obfuscated, 77fuscator 0.6.1 | 77fuscator | exit 0, escapes decoded | not runnable in sandbox | **partial at most**; flattened VM not recovered |
| 77f-bench-obf.lua | obfuscated, 77fuscator | 77fuscator | exit 0 | not runnable in sandbox | **not recovered** |
| ironveil-obf.lua | obfuscated, Ironveil v1 | ironveil | exit 0 | not runnable in sandbox | **not recovered** (table-driven VM) |
| ironveil-deobf-reference.lua | another tool's output | none | n/a | n/a | reference only, not ground truth |

Why the obfuscated samples are not runnable: they depend on the host environment
(bit32/getfenv in the 77fuscator build, debug/getfenv/rawget and a Roblox-style
environment in Ironveil). The sandbox provides base, string, table, math and
coroutine plus shims for bit32, getfenv/setfenv and os.clock/os.time. Without a
differential run, the rewritten output of an obfuscated sample is not proven
equivalent to the original.

## Families

| Family / version | Proof | Status |
| --- | --- | --- |
| Generic escapes and string.char | synthetic-escapes differential | implemented |
| 77fuscator 0.6.1 | detection + robustness only | not recovered |
| Ironveil v1 | detection + robustness only | not recovered |
| Luraph (any version) | none | **not supported** |
| MoonSec V2 / V3 | none | **not supported** |
| MoonVeil 1.4.5 / 2.x | none | **not supported** |

"Supports every version" is not claimed.

## Known detector limitation

Marker detection matches plain text. `77f-hello-src.lua` and `77f-bench-src.lua`
contain the word `77fuscator`, so they are reported as 77fuscator. Treat detection
as a hint only.
