# bypassx-deobf (Rust engine)

Static Lua/Luau deobfuscation engine. Crate `bypassx-engine` (version `0.1.0`),
binary `bypassx-deobf`, MIT license.

**Status: generic rewriter only.** It decodes escape sequences and folds literal
`string.char(...)` calls. It does **not** recover Luraph, MoonSec, or MoonVeil
(or any other protected family) and does not verify its output. See
`docs/COVERAGE.md` in the repository for the per-sample evidence.

## Safety model

- The input is never executed. Everything is a byte-level static pass.
- Input must be a regular file. Symbolic links and non-regular files are
  rejected (exit 3). Input size is capped (see limits).
- Output paths containing `..` are refused, as are existing symbolic links,
  directories, and an output path equal to the input path (exit 2).
- Output is written to a temporary file in the same directory, synced, then
  renamed into place.
- Malformed input (unterminated long comment, long string, or string literal)
  is rejected with exit 4 and no output file is written.

## Command-line interface

```
bypassx-deobf --version | -V
bypassx-deobf --help    | -h
bypassx-deobf detect <input> [--max-bytes N]
bypassx-deobf deobfuscate <input> --out <file> [--max-bytes N]
```

- `--version` prints `bypassx-deobf <version>` on stdout and exits 0.
- `detect` prints one JSON object on stdout. It only reads the input.
- `deobfuscate` writes the rewritten source to `--out` and prints one JSON
  report on stdout.
- `--out`/`-o` is required for `deobfuscate`.
- `--max-bytes N`: integer, 1 to 67108864. Default 8388608.
- Exactly one input file is accepted. Unknown options or a second input are
  usage errors.

### Exit codes

| Code | Meaning |
| --- | --- |
| 0 | success |
| 2 | usage error, or an unsafe output path |
| 3 | input rejected (symlink, not a regular file, too large) |
| 4 | malformed input, or output above the 32 MiB cap |
| 5 | I/O error |

Errors are printed to stderr as `bypassx-deobf: error: ...`.

### `detect` output

```json
{"primary":"moonsec","confidence":"hint","hits":[{"family":"moonsec","markers":["moonsec"]}]}
```

- `primary` is `null` when nothing matched.
- `confidence` is always `"hint"`. Detection is a text-marker match on the
  input, not proof of a family.
- Families checked: luraph, moonsec, moonveil, ironbrew, prometheus, ironveil,
  77fuscator, psu. A generic `generic-escaped-payload` hit (marker
  `backslash-density>=25%`) is reported for inputs of at least 1024 bytes in
  which at least a quarter of the bytes are backslashes.

### `deobfuscate` output

One line, with these fields:

- `engine` (always `"bypassx-deobf"`), `version`, `mode` (always `"static"`).
- `input_bytes`, `output_bytes`.
- `detection`: same shape as `detect`.
- `passes`: `decoded_literals`, `char_folds`, `unparsed_literals`,
  `long_brackets_untouched`.
- `verified`: always `false`.
- `note`: states that the rewrite was static and nothing was executed.

`verified:false` means the output's syntax and semantics were not checked.

## Limits

| Limit | Value |
| --- | --- |
| Default input cap | 8 MiB (8388608 bytes) |
| Maximum `--max-bytes` | 64 MiB |
| Output cap | 32 MiB |

## Build and test

Toolchain used by CI: Rust `1.85.0` (`engine/Cargo.toml` sets `rust-version = "1.85"`).
The lockfile is committed; always use `--locked`.

```
cd engine
cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-targets
cargo build --locked --release
```

The release profile uses LTO, one codegen unit, `panic = "abort"`, and strips
symbols. The crate has no dependencies.

Test sources: `tests/cli.rs` (CLI behavior, exit codes, path and size guards)
and `tests/corpus.rs` (fixtures under `tests/corpus/`, with pinned hashes in
`manifest.json`). Sample provenance is listed in `docs/SOURCES.md`.

## Platform and release assets

- Target: `x86_64-unknown-linux-gnu`. Built on `ubuntu-22.04`, so the binary
  requires glibc 2.35 or newer. The workflow checks the highest required
  `GLIBC_*` symbol.
- CI artifact: `bypassx-deobf-x86_64-unknown-linux-gnu`, containing
  `bypassx-deobf`, `bypassx-deobf.gz`, and `SHA256SUMS`.
- Release assets, once published from a tag `engine-v*`: `bypassx-deobf`,
  `bypassx-deobf.gz`, and `SHA256SUMS`.

**Release status: pending.** No `engine-v*` tag has been pushed, and no GitHub
release has been published. Until one is, there is no published checksum to
verify against.

Checksums: use the `SHA256SUMS` file that the build produced, and verify the
binary (`bypassx-deobf`) and the gzip (`bypassx-deobf.gz`) against it. The
GitHub Actions artifact digest identifies the downloaded artifact ZIP, not the
binary inside it. Do not use the artifact digest as the binary checksum.

## Compatibility

This CLI does not implement the older bridge contract (`lua deobfuscate
--family`, `auto`, `pyarmor`, or `py decompile`). A consumer built against
that contract needs an adapter that uses `detect` and `deobfuscate --out`.
