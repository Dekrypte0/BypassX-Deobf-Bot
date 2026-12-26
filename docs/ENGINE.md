# Engine build & delivery (`bypassx-deobf`)

The Discord bot is a thin **Node.js** wrapper. The heavy lifting — Lua/Python/JS
deobfuscation, unpacking and devirtualization — runs in a separate **Rust** binary
called `bypassx-deobf`, which the bot downloads as a gzipped Linux executable
(`bypassx-deobf.gz`) and invokes through `src/engine.js`.

This document records the **exact contract** the binary must satisfy, the
**exact `ENGINE_URL`** Render should use, and **what source/access is required**
to produce a real binary.

---

## CLI contract (must match `src/engine.js` exactly)

| Invocation | Command line `src/engine.js` builds |
| --- | --- |
| Probe (boot + prepare) | `bypassx-deobf --version` → exit 0; first stdout line (≤ 80 chars) is the version string |
| Lua family peel | `lua deobfuscate <in> --family <fam> --out <out> --i-have-authorization --force --json --quiet --progress never` → exit 0 + `<out>` exists and > 0 bytes |
| Generic auto pipeline | `auto <in> -o <outDir> --max-depth <N> --capture-stages --json --quiet --progress never` → exit 0 + code files under `<outDir>` |
| pyArmor unpack | `pyarmor unpack <in> -o <outDir> --force --quiet` → code files under `<outDir>` |
| pyc decompile | `py decompile <in> -o <outDir> --force --quiet --progress never` → `.py` files under `<outDir>` |

Families accepted by `lua deobfuscate --family`: `luraph, moonsec-v3, moonsec-v2,
moonsec-v1, ironbrew2, aztup-brew, prometheus, hercules, boronide, dark-sec,
luaobfuscator-com, psu, wearedevs, slua`.

Every run is executed by `spawnHardened` in `src/security.js`: a scrubbed env
(all secrets stripped), `NO_NETWORK=1` / `BYPASSX_DEOBF_NO_NETWORK=1`, an isolated
`0700` temp dir, and a hard SIGKILL timeout (default 180 s, Render 240 s). The
binary must therefore **never need the network and never execute submitted samples**.

---

## Exact `ENGINE_URL` Render should use

The bot, `render.yaml`, `Dockerfile` and `.env.example` all now point at the
release asset published **by this repository's** `build-engine` workflow:

```
https://github.com/Dekrypte0/BypassX-Deobf-Bot/releases/latest/download/bypassx-deobf.gz
```

`bin/prepare-engine.js` downloads that URL (or `ENGINE_PATH` if set), gunzips it to
`var/engine/bypassx-deobf` (mode `0755`), and verifies `--version`. The
`Dockerfile` fetches it at build time into `/app/bin/bypassx-deobf` and sets
`ENGINE_PATH=/app/bin/bypassx-deobf`.

> **No release exists yet.** Until the workflow below has published the first
> `bypassx-deobf.gz` asset, all engine-dependent features will report "engine not
> prepared". This is expected — the binary has not been built (see *Status*).

---

## How to build & publish (`.github/workflows/build-engine.yml`)

The workflow builds the **real** engine from its Rust source and publishes
`bypassx-deobf.gz` as a Release asset. It does **not** execute any user sample —
it only runs `--version` and a static CLI-surface check (each subcommand invoked
with a deliberately missing input to confirm the subcommand + flags parse).

> **The historical engine repo `LegendXD221/BypassX-Deobf` is GONE** (confirmed by
> the repo owner). The workflow therefore requires you to supply a *current* source
> location via the `engine_repo` input — it fails fast with a clear message if left
> empty.

Trigger it manually from the **Actions → build-engine → Run workflow** UI with:

| Input | Default | Meaning |
| --- | --- | --- |
| `engine_repo` | *(empty — required)* | A repo that **currently** holds the Rust engine workspace (the old `LegendXD221/BypassX-Deobf` no longer exists) |
| `engine_ref` | `main` | Branch / tag / sha to build |
| `binary_name` | `bypassx-deobf` | Executable name produced in `target/<triple>/release/` |
| `build_command` | `cargo build --release --target x86_64-unknown-linux-gnu` | Override for a workspace member (e.g. `-p <crate>`) |
| `release_tag` | *(empty)* | Leave empty to derive from `--version` output |

**Runner / target:** `ubuntu-22.04`, target `x86_64-unknown-linux-gnu`
(glibc 2.35). Runs on Render's `node:22-slim` (glibc 2.36). Set the runner to
`ubuntu-20.04` if you specifically need glibc **2.31+** compatibility.

**Secrets required:**
- `ENGINE_REPO_TOKEN` — a token (with `repo` scope if the engine repo is private)
  that can check out `engine_repo`. Omit it only if the engine repo is public
  (the default `GITHUB_TOKEN` is then used).
- `GITHUB_TOKEN` is provided automatically and is used to create the Release.

The workflow strips the binary, gzips it to `bypassx-deobf.gz`, and creates a
release `engine-<version>` (idempotent — re-running replaces the asset).

---

## Status — can a real binary be built right now?

**No.** As of this writing the BypassX Rust engine source is **not available** from
this environment:

- This repository (`Dekrypte0/BypassX-Deobf-Bot`) contains **no** Rust engine
  source. The only Rust code present is `research/jte-lua-decompiler/` — an
  unrelated third-party Lua *bytecode* decompiler with a **different CLI**
  (`lua-decompiler <in> <out> [--disassemble|…]`). It must **not** be shipped as
  `bypassx-deobf`; doing so would violate the CLI contract above.
- The engine repo referenced by the README (`LegendXD221/BypassX-Deobf`) is
  **gone** (the owner confirmed it no longer exists). The URLs hardcoded in the
  code (`…/LegendXD221/BypassX-Deobf-Bot/releases/latest/download/bypassx-deobf.gz`
  and the `raw.githubusercontent.com/LegendXD221/BypassX-Deobf/…` fallback) are
  **not reachable** (GitHub returns 404 / "could not resolve to a Repository").
  No Release asset is retrievable.
- No `bypassx-deobf` binary, `Cargo.toml`, or `Cargo.lock` for the engine exists
  anywhere in the workspace, and no prebuilt `.gz` is present.

Consequently **no binary was built, no `.gz` was produced, and the workflow has not
been run** (it would fail at the "locate the engine binary" step without the
source). Nothing in this repo was modified to fake a binary.

### What is needed to actually build it

The original `LegendXD221/BypassX-Deobf` repo is gone, so the prior "grant access
to that repo" path is no longer possible. Provide **one** of the following to this
environment:

1. **A current engine source repo** — the (re)created/relocated Rust workspace
   (full `Cargo.toml`/`Cargo.lock` + the 64 crates + the `bypassx-deobf` CLI
   crate) at a repo this environment can clone. If private, supply a
   `GITHUB_TOKEN` with `repo` scope as the `ENGINE_REPO_TOKEN` secret, and pass the
   repo as the `engine_repo` workflow input.
2. **A source tarball/zip** of the engine workspace — I can vendor it into
   `engine-src/` and point the workflow's checkout at it.
3. **A new public URL** (if the engine was renamed/moved to a different owner) plus,
   if private, the token from (1).

Also confirm, so the build and `ENGINE_URL` can be finalized:
- **Target triple:** `x86_64-unknown-linux-gnu` (glibc 2.31+) vs. musl static —
  this repo currently assumes the glibc build.
- **Version string** for `--version` (README says `0.12.0`); the workflow derives
  the release tag from it.
- Which repo hosts the Release asset (this bot repo vs. the engine repo). The
  workflow/docs above assume **this bot repo** (`Dekrypte0/BypassX-Deobf-Bot`).

---

## Test results (this environment)

`npm test` (24 offline suites). **I made zero changes to source**, so failures are
pre-existing, not caused by this work:

- **Passed:** `static-peel`, `harvest-chunks`, `confirm-gate`, `owner-guard`,
  `dashboard`, `v2-smoke`, `links`, `env-sanity`, `setprefix`, `antitamper`,
  `luau-shim`, `vm-lift`, `prometheus-deep`, `luraph-ext`, `layers`,
  `final-scan-fixes`, `jte-lift`, `service-commands`, `thirdparty-samples`,
  `luraph14-wire`, `xfuscator`.
- **Failed (3, all pre-existing & unrelated to engine building):**
  - `chunk-paste.js` — Pastefy network round-trip rejected (needs live Pastefy).
  - `luraph14.js` — requires the `bypassx-deobf` binary (not built; the blocker
    above). Confirms the pipeline correctly degrades when the engine is absent.
  - `deobf-ack.js` — assertion on an exact single-header-line delivery policy.

The two engine-dependent paths (`luraph14.js`, and the engine-spawning warnings in
`harvest-chunks`/`layers`) fail **only because the binary is missing** — which is
exactly the open issue this document addresses. Once a real `bypassx-deobf.gz`
exists at the `ENGINE_URL` above, those suites will run against it.
