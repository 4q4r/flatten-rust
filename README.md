<div align="center">

<h1>🦀 flatten-rust</h1>

**Concatenate a project tree into one Markdown dump**

`flatten-rust` walks one or more directories, renders their folder structure, and appends every selected text file inside explicit `BEGIN` / `END` markers into a single output file. It is a packaging tool, not a refactoring tool: paths, module declarations, and symbols are written exactly as found.

[![Rust](https://img.shields.io/badge/Rust-edition%202024-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![CLI](https://img.shields.io/badge/interface-CLI-4B8BBE?style=for-the-badge&logo=gnubash&logoColor=white)](https://github.com/4q4r/flatten-rust)
[![Output](https://img.shields.io/badge/output-single%20Markdown-083FA1?style=for-the-badge&logo=markdown&logoColor=white)](#-output-format)
[![License](https://img.shields.io/badge/license-MIT-2EA44F?style=for-the-badge)](https://github.com/4q4r/flatten-rust/blob/main/LICENSE)
[![Network](https://img.shields.io/badge/network-template%20fetch-E05D44?style=for-the-badge)](https://github.com/4q4r/flatten-rust/blob/main/src/config.rs)
[![Platforms](https://img.shields.io/badge/platforms-linux%20%7C%20macOS%20%7C%20Windows-6F42C1?style=for-the-badge)](#-project-layout)

[What flattening means](#-what-flattening-means) · [Quick start](#-quick-start) · [CLI](#-cli-surface) · [How a run works](#-how-a-run-works) · [Output format](#-output-format) · [Sharp edges](#-sharp-edges) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [What flattening means](#-what-flattening-means)
- [Quick start](#-quick-start)
- [CLI surface](#-cli-surface)
- [How a run works](#-how-a-run-works)
- [Exclusions and auto-detection](#-exclusions-and-auto-detection)
- [Output format](#-output-format)
- [Benchmarks and claims](#-benchmarks-and-claims)
- [Project layout](#-project-layout)
- [Sharp edges](#-sharp-edges)
- [License](#-license)

---

## 🧭 What Flattening Means

The word "flatten" here has one narrow meaning: **many files in, one Markdown file out**. Nothing is inlined, renamed, or resolved. A Rust `mod` declaration still points at the original relative path; a `use` statement is untouched; no dependency graph is built. The only transformation is packaging: each source file gets a path-labelled block, and each base folder gets a structure tree.

For every base folder, the output contains two sections:

1. `### DIRECTORY <path> FOLDER STRUCTURE ###` — an indented tree of directories and files, one entry per line.
2. `### DIRECTORY <path> FLATTENED CONTENT ###` — one `### <path> BEGIN ###` / `### <path> END ###` block per selected file, separated by the raw file body.

Multiple `-f` folders are processed sequentially and each keeps its own pair of sections. The output path defaults to `codebase.md` in the current directory and is truncated when the run starts.

What is excluded:

- Hidden entries (names starting with `.`), unless `--include-hidden` is passed.
- Directories whose **exact basename** is in the skip set (`-s`, plus template-derived names).
- Files whose **exact extension** is in the extension skip set (`-x`, plus template-derived `*.ext` patterns).
- Files larger than `-m` (default 100 MiB), replaced by a `[File too large: N bytes]` marker — the file is not read.
- Symlinks: the walk does not follow them.

What is not excluded: the repository's own `.gitignore`. Exclusion data comes from fetched gitignore templates and the flags on the command line, not from the tree being flattened.

## 🚀 Quick Start

**Prerequisite:** Rust 1.88 or newer. The crate uses edition 2024 and `let`-chains; both require a current toolchain. CI builds on stable, beta, and nightly.

### 1. Install

```bash
cargo install flatten-rust
```

Or build the checkout:

```bash
cargo build --release
./target/release/flatten-rust --help
```

### 2. Flatten a crate

```bash
flatten-rust -f ./src -o context.md
```

`-f` accepts one or more folders; `-o` names the output. Without `-o`, the file is `codebase.md`.

### 3. Include tests and ask for stats

```bash
flatten-rust -f ./src ./tests -S -o context.md
```

### 4. Let the tool pick templates

```bash
flatten-rust -f . -a -o context.md
```

`-a` checks each base folder's root for indicator files (`Cargo.toml`, `package.json`, …) and enables the matching exclusion templates before the walk.

### 5. Preview without writing

```bash
flatten-rust -f ./src -d -m 3
```

`-d` prints the paths and byte counts instead of creating the output file. `-m 3` turns every file larger than 3 bytes into a size marker, which is a quick way to inspect coverage.

> **First-run network:** template data is fetched from `www.toptal.com` when the local cache is empty or older than 24 hours. A first run with no network and no cache exits with an error before any file is read. Cached runs work offline.

## 🛠 CLI Surface

```text
flatten-rust -f <folder> [folder ...] [options]
```

| Option | Short | Default | Meaning |
| :-- | :-- | :-- | :-- |
| `--folders <PATH...>` | `-f` | required | Base folders to process. Also required for a run; template-only commands such as `-l` may omit it. |
| `--output <PATH>` | `-o` | `codebase.md` | Output file. Created and truncated before folder validation. |
| `--skip-folders <NAME...>` | `-s` | `.git node_modules target dist build` | Exact directory basenames to skip. Supplying `-s` replaces the default list. |
| `--skip-extensions <EXT...>` | `-x` | `exe dll so dylib bin jar apk ipa msi class pyc` | Exact file extensions to skip. Case-sensitive. |
| `--auto-detect` | `-a` | off | Enable templates from indicator files in each base folder. |
| `--threads <N>` | `-t` | `0` | Rayon worker threads; `0` uses the Rayon default, which also honours `RAYON_NUM_THREADS`. |
| `--max-file-size <BYTES>` | `-m` | `104857600` | Files above this size get a placeholder; `0` means no limit. Values are bytes, not `50MB` strings. |
| `--max-depth <N>` | — | `0` | Walk depth; `0` means unlimited. |
| `--include-hidden` | — | off | Include dot-files and dot-directories. |
| `--show-skipped` | `-k` | off | Show skipped directories in the structure tree. |
| `--stats` | `-S` | off | Print total files, total bytes, and average size. |
| `--dry-run` | `-d` | off | List what would be processed; write no output file. |
| `--list-templates` | `-l` | off | List templates known to the local cache and exit. |
| `--show-enabled` | — | off | List enabled templates and exit. |
| `--enable-template <KEY...>` | `-e` | — | Enable template keys, e.g. `-e rust -e node`. |
| `--disable-template <KEY...>` | `-D` | — | Disable template keys enabled by `-e` or `-a`. |
| `--force-update` | `-u` | off | Re-fetch the template list from the API even if the 24-hour TTL has not expired. |

There are no other flags. The old README listed `-n/--check-internet` and `-i/--system_instructions`; neither exists in the current `Args` parser, and passing them is a clap error. See [Sharp edges](#-sharp-edges).

## ⚙️ How A Run Works

```mermaid
flowchart TD
    A["argv"] --> B["clap Args"]
    B --> C["FlattenConfig"]
    C --> D["TemplateManager"]
    D -->|"cache fresh"| E["skip sets"]
    D -->|"cache empty or 24 h old"| F["HTTPS GET toptal gitignore list"]
    F --> E
    B -->|"-a"| G["indicator files at folder root"]
    G --> E
    E --> H["WalkDir collect"]
    H --> I["rayon parallel read + memmap2"]
    I --> J["serial write of output blocks"]
```

1. **Parse.** `clap` validates argv into `Args`. A run with no `-f` and no template-management flag exits with `Error: --folders argument is required`.
2. **Load templates.** `TemplateManager` reads `~/.flatten/manager_config.json` and `~/.flatten/templates_cache.json`. If the cache is empty or older than `cache_duration` (86,400 s), it issues one `GET` to `https://www.toptal.com/developers/gitignore/api/list?format=json` with a 15-second timeout.
3. **Degrade or fail.** A failed fetch with a non-empty cache is silent — the stale cache is used. A failed fetch with an empty cache is fatal. `-u` forces the fetch and reports failure.
4. **Build the skip sets.** Enabled templates contribute patterns. Folder patterns are reduced to bare basenames (trailing `/` stripped; patterns containing `*` or `.` are dropped), and `*.ext` patterns are reduced to extensions. General gitignore syntax — negation, `**`, anchoring, character classes — is not evaluated.
5. **Collect.** For each existing base folder, `WalkDir` runs with `follow_links(false)` and `max_depth` when non-zero. Hidden entries and skip-set basenames prune whole subtrees; skip-set extensions prune files.
6. **Read in parallel.** Rayon maps over the file list; each file is memory-mapped and decoded as UTF-8, with lossy replacement for invalid byte sequences. Results are collected in walk order and written serially, so output order is traversal order, not alphabetical order.
7. **Write.** A non-dry run writes the structure tree, the content section, and a closing content header for every base folder.

A note on `-t`: setting it builds a **global** Rayon pool. The process can do this once; a library caller that already initialised Rayon cannot reconfigure it.

## 🚫 Exclusions and Auto-Detection

`-a` checks only the **root** of each base folder for the indicator files below. It does not scan recursively, and it does not read lockfiles or language-specific manifest contents.

| Template key | Indicator at folder root |
| :-- | :-- |
| `rust` | `Cargo.toml` |
| `node` | `package.json` |
| `python` | `requirements.txt` or `pyproject.toml` |
| `java` | `pom.xml` or `build.gradle` |
| `go` | `go.mod` |
| `ruby` | `Gemfile` |
| `php` | `composer.json` |

The detection map is exactly these seven entries. C#, Angular, and C/C++ are not auto-detected even though their templates may exist in the fetched catalog; enable those by key with `-e` if present. `-l` prints the keys currently cached, and `-u` refreshes them.

Enabling a template does not guarantee it exists in the cache: the key is inserted into the enabled set, but only keys with cached contents contribute patterns. Use `-l` to verify.

## 📄 Output Format

A run over `./src` with `main.rs` and `utils/mod.rs` produces this shape:

```text
### DIRECTORY ./src FOLDER STRUCTURE ###
📁 src/
    📄 main.rs
    📁 utils/
        📄 mod.rs
### DIRECTORY ./src FOLDER STRUCTURE ###

### DIRECTORY ./src FLATTENED CONTENT ###
### src/main.rs BEGIN ###
fn main() {}
### src/main.rs END ###

### src/utils/mod.rs BEGIN ###
pub mod parse;
### src/utils/mod.rs END ###
### DIRECTORY ./src FLATTENED CONTENT ###
```

Properties worth relying on:

- Paths in the markers are the paths as walked (`./src/main.rs`), not canonicalised absolute paths.
- The structure tree uses the literal emoji `📁`, `📄`, and `⏭️` (or their ASCII fallbacks `DIR`, `FILE`, `SKIP` when the terminal does not support emoji).
- A skipped directory appears in the tree only with `--show-skipped`, as `<name>/ (skipped)`.
- A skipped binary extension still gets a `BEGIN`/`END` block, containing `[Binary file skipped: <path>]`.
- An oversized file still gets a block, containing `[File too large: N bytes]`.
- File bodies are written byte-for-byte after UTF-8 decoding; there is no escaping, so a source file that itself contains a line matching `### <path> END ###` can break naive parsers.

This format is designed for grep and for pasting into a model context. It is not a serialisation format with escaping or a schema.

## 📊 Benchmarks and Claims

The repository contains one Criterion benchmark, `benches/performance.rs`. It:

- generates **100** files in a temporary `src/` directory, each containing the 33-byte string `fn main() { /* some content */ }`;
- calls the full `run()` entry point, including template loading, tree rendering, reading, and output writing;
- registers one benchmark, `flatten_100_files`.

No benchmark result, plot, or baseline is committed. CI runs `cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`, and `cargo test --doc`; it does not run `cargo bench`. The earlier README claimed a 10–50× speedup over a Python version and a 10,000-file / 2 GB comparison; `USAGE.md` instead records a 2× figure for 5,000 files. Neither table is reproducible from tracked files, and the two disagree. Treat every performance number outside a locally run `cargo bench` as unverified.

What can be said from the code: file reads are parallelised with Rayon, files are memory-mapped with `memmap2`, and `Cargo.toml` sets `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true`, and `opt-level = "z"` for release builds. Those are build settings and a design, not measured throughput.

## 📁 Project Layout

```text
flatten-rust/
├── src/
│   ├── main.rs                 binary entry: parse Args, call run()
│   ├── lib.rs                  Args, FlattenConfig, walk, parallel read, writer, unit tests
│   ├── config.rs               toptal template fetch, cache, TTL, JSON persistence
│   └── exclusions.rs           enabled templates -> folder/extension skip sets
├── benches/performance.rs      Criterion bench over 100 generated files
├── tests/integration_tests.rs  CLI-level tests: basic run, skip, show-skipped, errors
├── examples/config.toml        illustrative TOML — NOT read by the binary (no config parser)
├── USAGE.md                    long-form usage notes, partly stale (see Sharp edges)
├── CONTRIBUTING.md             contribution workflow
├── Makefile                    build, test, lint, bench, size, docs targets
├── scripts/                    build_and_test.sh, cross_build.sh
├── .github/workflows/          CI (test matrix), CodeQL, release builds
├── Cargo.toml                  crate metadata; repository points at An0nX/flatten-rust
├── Cargo.lock                  locked dependency graph, including all-features dev/test deps
└── LICENSE                     MIT
```

Runtime artefacts live outside the tree: `~/.flatten/manager_config.json` and `~/.flatten/templates_cache.json`.

## ⚠️ Sharp Edges

- **Documented flags that do not exist.** `--check-internet` / `-n` and `--system_instructions` / `-i` are described in the old README but absent from `Args`. Clap rejects them. There is no flag that disables the template HTTP request.
- **`-s` is not glob-aware.** Despite help text that says glob patterns are supported, matching is `HashSet::contains` on the directory basename. `target/*`, `**/build`, and `./node_modules` do not match; `node_modules` does, at any depth.
- **`-s` replaces defaults.** Passing `-s node_modules` drops `.git`, `target`, `dist`, and `build` from the skip list. Repeat the defaults you still want.
- **Output is truncated before folder validation.** The output file is opened with `truncate(true)` before the loop that checks whether `-f` paths exist. A typo in `-f` can still empty an existing `-o` file, and the process then exits 0 with only a stderr warning.
- **Missing folders are not an error exit.** If no supplied folder exists, the run returns success and prints nothing beyond `Warning: Folder ... does not exist, skipping`.
- **`-m` does not reduce output deterministically.** Oversized files contribute a short marker but are still counted in the reported byte total, which is the file size, not the bytes written.
- **UTF-8 is lossy.** Invalid sequences are replaced; the output is text, not a byte-exact archive.
- **The `.gitignore` in the target repository is not read.** Exclusions come from flags and the toptal template cache only. A pattern you rely on locally may not apply.
- **`examples/config.toml` is dead documentation.** There is no TOML deserialiser and no `--config` flag; the file describes options that do not exist, including regex filters, include-extensions, and project profiles.
- **Package metadata points upstream.** `Cargo.toml` declares `repository`, `homepage`, and `documentation` as `An0nX/flatten-rust` and `docs.rs`; links from the crate do not resolve to this repository.
- **The LICENSE holder differs from the crate author.** `LICENSE` says `Copyright (c) 2025 Koda CLI`, while `Cargo.toml` names `An0nX`. Both state MIT, but the copyright line and the package author are not the same string.
- **No authentication or sandboxing.** The tool reads everything it is pointed at and writes everything into one file. Point it at a directory containing secrets and the dump contains those secrets; use `--include-hidden` deliberately, not by habit.

## 📜 License

MIT. See [LICENSE](https://github.com/4q4r/flatten-rust/blob/main/LICENSE) for the full text. The license file names the copyright holder as Koda CLI. The crate metadata in `Cargo.toml` also declares `license = "MIT"`.
