# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of projects, tools, libraries, apps, and resources for the [Blood programming language](https://blood-lang.org).

Blood is a systems programming language from [Anomaly](https://github.com/anomalyco) that compiles to native code and WebAssembly. It is memory-safe without a garbage collector, has typed effects, `@derive` compile-time metaprogramming, refinement types, model checking, and a built-in native UI library. It is self-hosting: the compiler is written in Blood.

Blood is early pre-alpha and changes often. Every entry below is a public repository that was verified with the GitHub API, and every link returned HTTP 200 on 2026-12-27. Entries are grouped by what they are and ordered by GitHub stars within each section.

## Contents

- [Official Project & Core Tooling](#official-project--core-tooling)
- [Editors, Language Servers & Tooling](#editors-language-servers--tooling)
- [Libraries & Frameworks](#libraries--frameworks)
- [Applications & CLIs](#applications--clis)
- [Games, Graphics & Media](#games-graphics--media)
- [Ports & Rewrites](#ports--rewrites)
- [Learning Resources & Examples](#learning-resources--examples)
- [Community, Directories & Awesome Lists](#community-directories--awesome-lists)
- [Official Links & Accounts](#official-links--accounts)
- [Articles & Coverage](#articles--coverage)
- [Contributing](#contributing)
- [License](#license)

## Official Project & Core Tooling

- [Blood](https://github.com/anomalyco/blood) — The compiler, standard library, first-party packages (native `ui`, `sql`, `http`, and more), CLI, `blood lsp`, and the self-hosting compiler that compiles to native code and WebAssembly. MIT licensed.
- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) — Reproducible, zero-unsafe Blood benchmarks against Rust, C, C++, Go, Zig, and Rattle.
- [bloodshot](https://github.com/anomalyco/bloodshot) — A code-first film studio written in Blood.
- [blood-watch](https://github.com/anomalyco/blood-watch) — Tracks public Blood repositories on GitHub; the site itself is written in Blood.
- [Thorn](https://github.com/anomalyco/thorn) — A package manager and build system with JavaScript recipes, written in Blood.
- [thorn-packages](https://github.com/anomalyco/thorn-packages) — The default package registry for Thorn.
- [Casket](https://github.com/anomalyco/casket) — Native build isolation for Linux and macOS, written in Blood.
- [bpack](https://github.com/anomalyco/bpack) — Builds Linux OCI images from Dockerfiles in Blood, without Docker, BuildKit, or a daemon.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) — Tree-sitter grammar for Blood (generated parser mirror).
- [blood-textmate](https://github.com/anomalyco/blood-textmate) — TextMate grammar (source.blood) for the Blood programming language.

## Editors, Language Servers & Tooling

- [Bandage](https://github.com/anveld-dev/bandage) — Finds dead code, unused dependencies, import cycles, repeated code, and tangled functions in Blood workspaces.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) — Static security scanner and trust scoring for Blood projects.
- [blood-nix](https://github.com/grisetio/blood-nix) — Nix packages, modules, templates, and a hermetic builder for the Blood toolchain.
- [ij-blood](https://github.com/jonnyzzz/ij-blood) — Unofficial Blood language support for IntelliJ-based IDEs.
- [vscode-blood](https://github.com/LegacyCodeHQ/vscode-blood) — VS Code extension for Anomaly's Blood programming language.
- [blood-zed](https://github.com/WillCraig/blood-zed) — Zed support with syntax highlighting, LSP, tasks, and runnable tests.
- [blood.el](https://github.com/paralin/blood.el) — Emacs mode for Blood.
- [bloodfmt](https://github.com/devalade/bloodfmt) — A source formatter for the Blood programming language, written in Blood.
- [hemo](https://github.com/NovusEdge/hemo) — Unofficial terminal installer for the Blood toolchain, written in Blood.
- [blood.nvim](https://github.com/shime/blood.nvim) — Syntax highlighting for the Blood programming language in Neovim.
- [blud](https://github.com/2na3k/blud) — Standalone Blood language server, written in Blood, with VS Code, Zed, and Neovim integrations.
- [blood-lsp](https://github.com/conikeec/blood-lsp) — Hybrid LSP 3.17 language server with VS Code and Zed extensions.
- [blood-repl](https://github.com/sigmaSd/blood-repl) — A REPL for Blood in the terminal and in the browser.
- [setup-blood](https://github.com/marcalexiei/setup-blood) — GitHub Action that installs the Blood compiler, checked against the signed attestation of its release.
- [blood-z](https://github.com/chicagobuss/blood-z) — A second Blood compiler written in Zig that bootstraps the real compiler from source.

## Libraries & Frameworks

- [batatui](https://github.com/orhun/batatui) — A Blood library for building terminal user interfaces, a rewrite of Ratatui.
- [blood-oath](https://github.com/baronunread/blood-oath) — Accounts and sign-in for Blood apps.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) — A web framework for Blood: write an API once and get the server, OpenAPI, an MCP server, tools, an auth stack, and a CLI.
- [spatter](https://github.com/rvcas/spatter) — A Drizzle-like, type-safe SQL query builder for Blood.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) — An agent-first Discord bot library for Blood.
- [marrow](https://github.com/codepawl/marrow) — ML training and inference framework written in Blood.
- [blood-aws](https://github.com/guizmaii-opensource/blood-aws) — Unofficial AWS SDK for Blood, generated from AWS Smithy models with a client for every service.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) — A MongoDB client for Blood.
- [bloodmagic](https://github.com/voidfab/bloodmagic) — A UI library for Blood with GPU primitives, a plugin architecture, single-source shaders, and wasm/wgpu backends.
- [bloodcn](https://github.com/dazacode/bloodcn) — shadcn/ui-style native, accessible UI components for Blood, with themes and zero-allocation rendering.
- [blu](https://github.com/cortesi/blu) — An embeddable Luau runtime written in Blood, with a type checker, bytecode compiler, VM, and WebAssembly playground.
- [nats-blood](https://github.com/pnocera/nats-blood) — A core NATS server written in Blood.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) — Durable, typed graph workflows for Blood that survive crashes, inspired by LangGraph.
- [hemocharts](https://github.com/fcaravaca/hemocharts) — Data visualization library for Blood with a zero-dependency core and 35 chart types.
- [vein](https://github.com/psnwd/vein) — An HTTP framework for Blood with typed binding, middleware, streaming, and SSE/WebSockets.
- [blood-rpc](https://github.com/kulterryan/blood-rpc) — Typed RPC framework for Blood inspired by Elysia, with end-to-end types, validation, and OpenAPI.
- [Ferrocrit](https://github.com/ssraavi/Ferrocrit) — A web framework written in Blood with typed routes, validation, OpenAPI 3.1, and a Django-style ORM.
- [nash](https://github.com/rvcas/nash) — A programming language and data-oriented Untyped Plutus Core (UPLC) VM written in Blood.
- [bloodbORM](https://github.com/pabloprx/bloodborm) — Fast SQLite schema migrations for Blood: change the struct, get the migration.
- [bloodgate](https://github.com/jixkls/bloodgate) — Validation for Blood: parse untrusted JSON into typed structs or get every error at once with field paths.

## Applications & CLIs

- [blood-browser](https://github.com/context-dot-dev/blood-browser) — A headless browser written from scratch in Blood covering HTML, Markdown, screenshots, and Playwright, Puppeteer, Selenium, and MCP interfaces.
- [leech](https://github.com/cyriltovena/leech) — A native macOS disk explorer built with Blood and Metal to find large files, review worktrees, and clear build caches.
- [napkin-canvas](https://github.com/rassul-red/napkin-canvas) — A Mac app that shows the designs a coding agent makes (slides, web pages, app screens) on one live board.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) — Firecrawl Local rebuilt in Blood: scrape, crawl, map, and serve.
- [BloodDB](https://github.com/0xkernveil/BloodDB) — Git-like versioned local database and AI agent memory, with branches, three-way merge, and exact SIMD vector search.
- [Bloodcast](https://github.com/ChloeVPin/Bloodcast) — A small macOS launcher written in Blood with native Liquid Glass.
- [marrow (Minecraft)](https://github.com/MarrowMC/marrow) — A standalone Minecraft mod loader written in Blood with fast startup, live reload, and headless testing.
- [sap](https://github.com/rtzll/sap) — Lightweight Git worktrees for Apple Silicon Macs, written in Blood with APFS copy-on-write file sharing.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) — A web browser built from scratch in Blood with no Chromium, WebKit, or Gecko.
- [skybleed](https://github.com/ribelo/skybleed) — A pure-Blood CLI and MCP desktop reflex runner.
- [flex](https://github.com/AZGDO/flex) — A static x86-64 ELF64 and PE32+ decompiler written in Blood, benchmarked against IDA Pro and Ghidra.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) — Sends files between two computers with a short code, end-to-end encrypted, written in Blood.
- [platelet](https://github.com/corasan/platelet) — Pixel art tool for AI agents: write a text file, get sprites with every view and Godot exports; CLI and MCP server.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) — Lets AI agents use apps on a Mac in the background; MCP server, CLI, C library, and Blood package.
- [beichenmc](https://github.com/beichenmc/beichenmc) — A Minecraft server with native plugins, now written in Blood.
- [venule](https://github.com/samar-58/venule) — Write one app in Blood and run it on iPhone and Android.
- [iceblood](https://github.com/nicosuave/iceblood) — An Iceberg-native OLAP engine compatible with the DuckDB SQL dialect, written in Blood.
- [bpip](https://github.com/tryalan-ai/bpip) — A drop-in pip implementation written in Blood, shipping as a small native binary.
- [bloodwright](https://github.com/Thimorrow/bloodwright) — Experimental browser automation in Blood for AI agents and TypeScript test suites.
- [Vein](https://github.com/AidenGeunGeun/Vein) — A fast local transcriber for macOS: a 55-minute class in 11 seconds, written in Blood.
- [blade](https://github.com/ryuzcorp/blade) — Blood Lang actor durable execution: a Durable Objects runtime written in Blood.
- [blood-mcp](https://github.com/AndreaGriffiths11/blood-mcp) — An MCP server written in Blood.
- [pulse](https://github.com/SnaetWarre/pulse) — A Redis-compatible in-memory store written in Blood.
- [uv-blood](https://github.com/wired-layer-co-labs/uv-blood) — Rewrite of uv in Blood.
- [uq](https://github.com/kaumnen/uq) — An extremely fast command-line processor for YAML, JSON, XML, TOML, and more, written in Blood.
- [batuin](https://github.com/minpeter/batuin) — Clean-room Atuin-compatible shell history CLI, fuzzy TUI, and Sync v2 client written in Blood.
- [bloodtop](https://github.com/sauryagur/bloodtop) — Minimal Linux terminal system monitor written in Blood.
- [bloodwork](https://github.com/needle-tools/bloodwork) — A native Mac app that shows your projects as living cells, written in Blood.
- [leech (browser agent)](https://github.com/consolelabs/leech) — A small AI agent that lives in a browser tab and survives a refresh mid-task, written in Blood.
- [bloodtorrent](https://github.com/Illyism/bloodtorrent) — Native BitTorrent client, video/audio streamer, and CastV2 TV player built in Blood.

## Games, Graphics & Media

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) — An HTML-to-video engine written in the Blood language without a browser.
- [retina](https://github.com/BenGFly/retina) — A GPU path tracer written in Blood, built for AI agents that make films.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) — iPhone and Android apps in pure Blood, with no Swift, Java, Kotlin, or JavaScript files.
- [basalt](https://github.com/osfv/basalt) — A CPU-based 3D terrain engine written entirely in Blood.
- [bbox3d](https://github.com/Joseluk/bbox3d) — A 3D physics engine written in Blood for games, with no FFI.
- [systole](https://github.com/gensprite-org/systole) — A small 2D and 3D game engine in Blood, built for coding agents.
- [bediz](https://github.com/code-a-man/bediz) — A high-performance 2D graphics engine written in Blood.
- [bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) — An AI-native game engine in Blood with native and WebGPU rendering from one source.
- [blender-blood](https://github.com/codejunkie99/blender-blood) — A Blender-inspired 3D suite in Blood: BMesh, sculpt, grease pencil, smoke and fluid, shaders, and more.
- [blxl](https://github.com/Kyza/blxl) — JPEG XL codec in Blood: decoder, encoder, CLIs, and a WebAssembly converter.
- [BOOM](https://github.com/dynodevv/BOOM) — DOOM rewritten from scratch in the Blood programming language.
- [blood-glass](https://github.com/cmdr-chara/blood-glass) — Liquid Glass drawn from scratch in Blood with a macOS-style control gallery, running on Metal.

## Ports & Rewrites

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) — llama.cpp rebuilt in Blood with Apple Metal and NVIDIA CUDA support.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) — The most atomic way to train and run inference on a GPT, in pure dependency-free Blood.
- [v8-blood](https://github.com/yvescomputer/v8-blood) — V8 rewritten in Blood: a JavaScript engine with an interpreter, an optimizing compiler, and native regexps.
- [bliggity](https://github.com/Den1zzDev/bliggity) — Unofficial Blood fork and rewrite of ziggity, with subprocess-free Git reads.
- [slice](https://github.com/Artemis-Development-Group/slice) — A fast, low-memory reimplementation of Android's Soong build system, written in Blood.
- [b3code](https://github.com/maria-rcks/b3code) — T3 Code, rewritten in Blood.
- [tsb](https://github.com/pc-style/tsb) — A TypeScript 7.1.2 compiler written in Blood.

## Learning Resources & Examples

- [bloodlings](https://github.com/matsilva/bloodlings) — Rustlings-style exercises for the Blood programming language: 117 small exercises in 24 modules with a watch-mode runner.
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) — Blood sample programs for TypeScript and Rust developers.
- [bloodlings (guide)](https://github.com/mcncl/bloodlings) — A guide for learning the Blood programming language.
- [blood-by-example](https://github.com/Auhely/blood-by-example) — Learn Blood with runnable examples, tests, and exercises in English and Spanish.
- [blood-playground](https://github.com/davidamunga/blood-playground) — A hands-on Blood tutorial: 15 lessons with passing tests, a CLI capstone, and an HTTP server.
- [blood-skills](https://github.com/build-on-blood/blood-skills) — Open-source coding-agent skill pack for the Blood programming language.
- [tour-of-blood](https://github.com/fkdosilovic/tour-of-blood) — A tour of the Blood programming language, for humans.

## Community, Directories & Awesome Lists

- [awesome-blood (hashgraph)](https://github.com/hashgraph-online/awesome-blood) — A broad Awesome List for the Blood programming language with resources, tools, examples, documentation, and ecosystem links.
- [awesome-blood (neiii)](https://github.com/neiii/awesome-blood) — A curated list of apps, libraries, tools, and articles for the Blood programming language.
- [awesome-blood (ExtraBinoss)](https://github.com/ExtraBinoss/awesome-blood) — A curated list of apps built with Blood, plus libraries, developer tools, and learning resources.
- [awesome-blood (Ucok23)](https://github.com/Ucok23/awesome-blood) — A curated collection of resources, libraries, tools, and projects for Blood.
- [awesome-blood (TechDev009)](https://github.com/TechDev009/awesome-blood) — Curated index and interactive directory of open-source repositories built with Blood.
- [bloodbank](https://github.com/consolelabs/bloodbank) — A directory of packages for the Blood language, each one installed and type-checked.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) — Community packages for the Blood language; pull requests are welcome.
- [necronomicon](https://github.com/sxnzs/necronomicon) — A live tracker of the Blood ecosystem that ranks projects by GitHub traction.

## Official Links & Accounts

- [blood-lang.org](https://blood-lang.org) — Official website with feature demos and install instructions.
- [Language guide](https://github.com/anomalyco/blood/tree/HEAD/docs/guide) — The official guide inside the Blood repository.
- [Examples](https://github.com/anomalyco/blood/tree/HEAD/examples) — Official small programs in the Blood repository.
- [Editor setup](https://github.com/anomalyco/blood/blob/HEAD/editors/README.md) — Official VS Code, Zed, Neovim, and Sublime Text setup.
- [Coding-agent skill](https://github.com/anomalyco/blood/blob/HEAD/skills/blood/SKILL.md) — Official instructions that teach coding agents to write Blood.
- [Changelog](https://blood-lang.org/changelog) — Release notes for the compiler and standard library.
- [Discord](https://discord.gg/blood-lang) — Official Blood community server.
- [X: @blood_lang](https://x.com/blood_lang) — Official Blood account on X.
- [X: @kitlangton launch announcement](https://x.com/kitlangton/status/2135472599459320165) — Kit Langton's public announcement of Blood.

## Articles & Coverage

- [A deep dive into the Blood programming language](https://flaviocopes.com/blood/) — Flavio Copes' overview of the language and its design.
- [Blood Programming Language Deep Dive: Memory, Effects, and AI Agents](https://essamamdani.com/blog/blood-programming-language-deep-dive-2026) — Look at effects, memory model, and tooling.
- [Blood Ships a Language With a Skill File for Coding Agents](https://dev.to/dishant0406/blood-ships-a-language-with-a-skill-file-for-coding-agents-n9o) — DEV Community write-up of the pre-alpha release.
- [Blood, Anomaly's new systems language, explained](https://radixical.com/blood-language-self-hosted-compiler) — Overview of the self-hosted compiler and what people built with it.
- [Hacker News discussion](https://news.ycombinator.com/item?id=51013015) — Community discussion of the Blood launch.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), then open a pull request or an issue with a project that is verifiably part of the Blood language ecosystem.

## License

This list has no license file yet. A license (for example CC0-1.0, the common choice for awesome lists) will be added once the repository owner chooses one; until then, all rights are reserved.

