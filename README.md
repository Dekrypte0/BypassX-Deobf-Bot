# BypassX deobfuscation engine (`bypassx-deobf`)

A static Lua/Luau deobfuscation engine written in Rust. It parses and rewrites
files; it never executes the input. The Discord bot has been removed from this
branch; the engine is being built first.

## Status

| Area | State |
| --- | --- |
| CLI: `--version`, `detect`, `deobfuscate` | implemented, tested |
| Static passes: escape decoding, `string.char` folding | implemented, unit + CLI tests |
| File safety: symlink/traversal/size/output-cap checks | implemented, tested |
| Luraph / MoonSec / MoonVeil recovery | **not implemented** — see `docs/COVERAGE.md` |

## Build

Built by GitHub Actions (`.github/workflows/build-engine.yml`) with Rust 1.85.0.
Locally, with Rust 1.85+:

```
cd engine
cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-targets
cargo build --locked --release --target x86_64-unknown-linux-gnu
```

No crates.io dependencies: the crate uses only the standard library.

## CLI

```
bypassx-deobf --version
bypassx-deobf detect <input> [--max-bytes N]
bypassx-deobf deobfuscate <input> --out <file> [--max-bytes N]
```

Exit codes: `0` ok · `2` usage or unsafe output path · `3` input rejected
(symlink, non-regular, too large) · `4` malformed input or output cap ·
`5` I/O error.

`deobfuscate` prints a JSON report to stdout. It always contains `"verified":false`.
Output is not checked for Lua syntax or semantic equivalence.

## Security boundaries

- Input is read with `symlink_metadata`; symlinks, directories, and files over
  `--max-bytes` (default 8 MiB, max 64 MiB) are refused.
- Outputs are written to a temp file and renamed. Symlink targets, `..` components,
  and input==output are refused. Output is capped at 32 MiB.
- The engine spawns no child processes and opens no network connections.
- Escapes and `string.char` arguments are bounded (argument count, value range,
  output cap), so decompression-style blowups are refused.

## Releases

Push a tag `engine-vX.Y.Z` to publish `bypassx-deobf`, `bypassx-deobf.gz`, and
`SHA256SUMS` as a GitHub Release. Verify the checksum before using a binary.

## License

MIT (see `LICENSE`). Third-party projects reviewed as candidates are listed in
`docs/SOURCES.md`; none of their code has been copied.
