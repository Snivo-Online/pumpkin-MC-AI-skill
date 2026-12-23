---
name: pumpkin-mc
description: Use when writing or loading a Pumpkin MC plugin, porting Bukkit or Paper plugin code, or changing how the Pumpkin server loads plugins. Covers Rust, Java, Python, TypeScript, C#, Go, C, Kotlin, D, and Zig, plus the Wasm target, plugins/ entry, and host signatures.
---

# Pumpkin MC plugins

Pumpkin is a Rust Minecraft server. Its plugins are Wasm components or native Rust libraries. Read the English guides. Do not copy them into the answer.

Sources, in order:

1. [Pumpkin-Docs](https://github.com/Pumpkin-MC/Pumpkin-Docs) `docs/en_us/` only. Ignore every other language tree. The English tree used to be `docs/en/`.
2. [Pumpkin](https://github.com/Pumpkin-MC/Pumpkin) `crates/pumpkin-plugin-api` and `crates/pumpkin-plugin-wit`, only when a signature or the Wasm target is unclear. If a guide and the crate disagree, follow the crate.

## When to use

Use this for a Pumpkin plugin or for plugin loading on a Pumpkin server. A Paper, Bukkit, or Spigot plugin is a different runtime.

## Rules

- A Paper or Bukkit JAR does not load on Pumpkin. Do not put one in `plugins/`. A Pumpkin Java plugin is a `.wasm` component, not a JAR.
- An unknown signature comes from `pumpkin-plugin-api` and the WIT files, not from memory and not from a stale guide snippet.
- Do not paste guide pages, translations, or API listings. Open the page and follow it.

## Load path

The server scans `./plugins` (working directory).

| File | Loader |
| --- | --- |
| `.wasm` | Wasm component. The host accepts a metadata export whose version starts with `0.2.` (`pumpkin:plugin/metadata@0.2.*`). Any other version, including `0.1.*`, is rejected. The linker is WASI preview 3. The engine enables Wasm GC. |
| `.so` (not Windows or macOS), `.dll` (Windows), `.dylib` (macOS) | Native library. |

The Wasm host rejects a plugin whose metadata name is empty, longer than 64 bytes, or contains anything other than ASCII letters, digits, `_`, or `-`. Some guides still show names with spaces. Those names fail to load. Take the rule from the crate.

`#[plugin_impl]` still exports `PUMPKIN_API_VERSION` (`u32`, server constant `16`), `METADATA`, and `plugin`. A native WIT library loads only when its world version starts with `0.2.`. `docs/en_us/developer/plugins/loaders.md` still names `pumpkin_plugin_init`. That name is not the entry the loader calls. Native unload is refused on Windows only.

Plugin config lives in `[plugins]` in `pumpkin.toml`. Read `docs/en_us/config/plugins.md`. Do not restate the keys.

## Wasm target and Rust layout

Documented in `docs/en_us/plugin-dev/rust/creating-project.md`. The guest crate builds the same target, and the host links WASI preview 3.

- Target `wasm32-wasip3` (`rustup target add wasm32-wasip3`, `.cargo/config.toml` `[build] target = "wasm32-wasip3"`).
- Layout: `.cargo/config.toml`, `src/lib.rs`, `Cargo.toml`. `[lib] crate-type = ["cdylib"]`.
- The Rust guest crate generates bindings from `crates/pumpkin-plugin-wit/v0.2` (`package pumpkin:plugin@0.2.1`) and exports through `register_plugin!`.

## Route by language

Read the language directory. Build and entry facts below are the procedure. The pages have the rest. Some pages still import `0.1` or `pumpkin:plugin/...@0.2.0`. The host rejects `0.1`. The crate package is `pumpkin:plugin@0.2.1`. Take the signature from the crate.

| Language | Read | Entry | Build |
| --- | --- | --- | --- |
| Rust | `docs/en_us/plugin-dev/rust/` | `src/lib.rs` | `wasm32-wasip3`, `cdylib` |
| Java | `docs/en_us/plugin-dev/java/` | `src/main/java/…` class named by `pumpkin.pluginClass` | TeaVM `wasm-gc`; `./gradlew build`; `build/<name>.wasm` |
| Python | `docs/en_us/plugin-dev/python/` | `main.py` | `pumpkin-plugin-build`, output `.wasm` into `plugins/` |
| TypeScript | `docs/en_us/plugin-dev/typescript/` | `src/index.ts` | `pumpkin-plugin-build`, output `build/<name>.wasm` |
| C# | `docs/en_us/plugin-dev/csharp/` | class library | `RuntimeIdentifier` `wasi-wasm`; output under `bin/Release/net10.0/wasi-wasm/publish/` |
| Go | `docs/en_us/plugin-dev/go/` | `main.go` | `tinygo build -target=wasi` |
| C and C++ | `docs/en_us/plugin-dev/c/` | `main.c` | wasi-sdk `wasm32-wasip3-clang` with `-mexec-model=reactor` |
| Kotlin | `docs/en_us/plugin-dev/kotlin/` | `src/wasmWasiMain/kotlin/…` class named by `pumpkin.pluginClass` | `wasmWasi`; `./gradlew build`; `build/<name>.wasm` |
| D | `docs/en_us/plugin-dev/d/` | `source/app.d` | `dub build -a wasm32-wasip3` |
| Zig | `docs/en_us/plugin-dev/zig/` | `src/main.zig` | `zig build`; output `zig-out/*.wasm` |

Start at `docs/en_us/plugin-dev/introduction.md` for the binding repositories.

## Bukkit and Paper

Point at `docs/en_us/plugin-dev/migrating-from-bukkit/` (`index.md`, `commands.md`, `events.md`, `inventories.md`, `configuration.md`). Do not rewrite those guides.

Server-admin differences, including anything outside the Pumpkin plugin loader, are `docs/en_us/admin/migrating-from-bukkit.md`.

## Server plugin engine

When changing the loader itself, read `docs/en_us/developer/plugins/` (`index.md`, `loaders.md`, `wasm-signing.md`). Prefer the crate over `loaders.md` where they disagree.

## Folder map

- `docs/en_us/plugin-dev/introduction.md`
- `docs/en_us/plugin-dev/rust/` `java/` `python/` `typescript/` `csharp/` `go/` `c/` `kotlin/` `d/` `zig/`
- `docs/en_us/plugin-dev/migrating-from-bukkit/`
- `docs/en_us/developer/plugins/`
- `docs/en_us/config/plugins.md` when plugin load or config rules are in play
- `docs/en_us/admin/migrating-from-bukkit.md` for server migration only
