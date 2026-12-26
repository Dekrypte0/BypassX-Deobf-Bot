# Candidate sources reviewed

Licenses were read from the GitHub API on the date of review. Code is not copied
from any project below; this list only records what was checked.

| Project | License (GitHub) | Usable for code reuse? | Notes |
| --- | --- | --- | --- |
| neosnappp/moonsec-v2-deobfuscator | none | no | reference reading only |
| prostone4/Prometheus-Deobfuscator | MIT | yes, with notice | not yet reviewed |
| prostone55/Ironveil-Deobfuscator-V1 | MIT | yes, with notice | not yet reviewed |
| nestedexpression/lua-deobfuscators | MIT | yes, with notice | library collection, not reviewed |
| Bytecoded1337/77fuscatorDeobfuscator | MIT | yes, with notice | not yet reviewed |
| nestedexpression/PSU-Deobfuscator | none | no | reference reading only |
| prostone4/Moonveil-1.4.5-Deobfuscator | MIT | yes, with notice | C#; not yet reviewed |
| IronBrew 3 | — | — | source not in workspace; user must supply it through the repository |

Any future port must keep the upstream copyright and license notice and must not
execute samples outside the engine's no-execution design.

## Added from web search (2026-12-26)

Capability claims below come from search snippets and a third-party index
(luau.site). They have not been verified by running any tool. Licenses were read
from the GitHub API.

| Project | Claimed target (unverified) | License (GitHub) | Usable for code reuse? |
| --- | --- | --- | --- |
| binxgtl/luau-vmp-deobf | Luraph v14.7, MoonVeil v1.4.5 | MIT | yes, with notice |
| Junoeh/luau-vmp-deobf (fork of binxgtl) | same | MIT | yes, with notice (prefer upstream) |
| KryptIT/luraph-v15-v14.x-deobfuscator (also at larpcorrupt/...) | Luraph v14.7–v15 | none | no; reference reading only |
| axomtools/ironbrew2-deobfuscator | IronBrew 2.7.x | none | no; reference reading only |
| 0x251/Prometheus-DeobfuscatorV2 | Prometheus | none | no; reference reading only |
| tupsutumppu MoonSec V3 devirtualizer | MoonSec v3 | GPL-3.0 (per index) | no for an MIT repo; reference only |
| caomod2077 Luraph v15 pipeline (per index) | Luraph v15 | MIT (per index) | not yet checked |

Licensing note: GPL-3.0 code cannot be copied into this MIT repository. Items marked
"none" grant no reuse rights, so they are for analysis only.

## Reviewed and not used

| Project | Decision | Reason |
| --- | --- | --- |
| binxgtl/luau-vmp-deobf (MIT) | not ported | Strict-mode run failed on the Luraph v14.7 fixture ("dispatcher loop not found"). Default flow runs bootstrap in a lexical sandbox and uploads derived bytecode to lua.expert. MoonVeil appears only as a profile and docs, with no implementation or tests. |
| terrorlua/obfuscator-samples (public, no license file, GitHub license: null) | not used | Public visibility is not a license. It contains Luraph, MoonSec, MoonVeil, IronBrew and other families, but no grant of rights to copy or test with them. Sample files were not copied into the repo or the workspace. |
| Xyraniz/Obfuscator-Samples (GitHub license: null, no LICENSE file; README says what users do with samples is up to them) | local testing only, not committed | The user authorized use for their own purposes. Samples live outside the repo in `/tmp/xyr` and are not committed, vendored, or run in CI. The README is not a formal license, so redistribution would need one. Triage (Python detector, outside Rust engine): 15 Luraph v15.0 + 1 v15.1 + 1 v14.4.2 + 1 v14.6 + 6 v14.7 files; 21 MoonSec V3; 9 MoonVeil 2.0.21/2.0.23 (no MoonVeil 1.4.5 and no MoonSec V2 present). No expected outputs are provided, so these are not regression fixtures. The Rust engine cannot run here (no cargo in this sandbox). |
