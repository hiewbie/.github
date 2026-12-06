<h1 align="center">Hiewbie</h1>

<p align="center">
  <strong>For people who love HIEW.</strong><br>
  An open-source, cross-platform terminal hex editor, disassembler and binary patcher.
</p>

<p align="center">
  <a href="https://hiewbie.com">Website</a> ·
  <a href="https://github.com/stokaro/hiewbie">Source code</a> ·
  <a href="https://github.com/stokaro/hiewbie#build-and-run">Get started</a> ·
  <a href="https://github.com/stokaro/hiewbie/issues">Issues & ideas</a>
</p>

Hiewbie brings familiar HIEW commands and workflows to **macOS, Windows, Linux and
FreeBSD**. Switch between Text, Hex and Code, follow addresses and branches, and
edit bytes or instructions from your terminal.

It is an independent implementation, written in **Rust** and released under the
[**MIT license**](https://github.com/stokaro/hiewbie/blob/main/LICENSE).

<p align="center">
  <img src="https://raw.githubusercontent.com/stokaro/hiewbie/main/docs/assets/hiewbie-demo.gif" alt="Hiewbie disassembling macOS ARM64 and FreeBSD x86-64 binaries, inspecting executable layouts, searching bytes and strings, and patching a temporary copy.">
</p>

### Explore, inspect, patch

- **Navigate binaries:** Text, Hex and Code views, address and branch navigation,
  byte search and string collection.
- **Inspect executables:** headers, regions, imports, exports and symbols, with
  support for PE, ELF, Mach-O and other formats.
- **Edit with control:** byte and instruction patches, undo/redo, pending patch
  review and reproducible patch export.

See the [current capabilities](https://github.com/stokaro/hiewbie/blob/main/docs/capabilities.md)
and [compatibility status](https://github.com/stokaro/hiewbie/blob/main/docs/compatibility-status.md)
for supported operations and remaining gaps.

### The goal: everything HIEW can do, and more

Full HIEW feature parity is the first milestone. Beyond that, the project aims
to extend the familiar workflow with new analysis capabilities and extensibility:

- **Windows HEM binary compatibility:** run existing HIEW External Modules
  without recompilation.
- **HEM source/API compatibility:** allow modules to be rebuilt for other
  platforms, with platform-specific adaptations where needed.
- **Hiewbie's own cross-platform plugin system:** new commands, analysis, views
  and file formats.

Full parity, HEM loading and a general-purpose plugin runtime remain
[development goals](https://github.com/stokaro/hiewbie#compatibility-and-extensibility-roadmap).

### Get involved

[Build from source](https://github.com/stokaro/hiewbie#build-and-run),
[report a bug or suggest a feature](https://github.com/stokaro/hiewbie/issues),
or contribute code, tests and documentation.
