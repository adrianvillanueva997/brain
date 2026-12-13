---
title: Chip 8
type: concept
status: archived
tags: [chip8, emulation]
---

The canonical machine description is now [[learning/chip8/reference/chip8-machine|CHIP-8 Machine Reference]]. This page preserves the original navigation target.

## Historical project context

The original notes explored implementing CHIP-8 in Rust, targeting WebAssembly and considering a core without the standard library. A `no_std` core is an architectural choice, not a requirement for WebAssembly; Rust supports `std` on supported Wasm targets with platform-specific limitations.

The original reading list and keyboard mapping are preserved in the canonical reference. Earlier wording about the index register and stack has been corrected there. The original notes remain available in Git history.
