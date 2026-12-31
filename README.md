# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of projects, tools, libraries, apps, and resources for the [Blood programming language](https://blood-lang.org).

Blood is a systems programming language from [Anomaly](https://github.com/anomalyco) that compiles to native code and WebAssembly. It is memory-safe without a garbage collector, has typed effects, `@derive` compile-time metaprogramming, refinement types, model checking, and a built-in native UI library. It is self-hosting: the compiler is written in Blood.

Blood is early pre-alpha and changes often (the current release is v0.0.26; bloodshot is at 0.1.1 and baku at 0.7.5). Every entry below is a public repository that was verified as public and non-archived, and every link returned HTTP 200 on 2026-12-29. Entries are grouped by what they are and ordered by GitHub stars within each section.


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
- [Sources & Verification](#sources--verification)
- [Contributing](#contributing)
- [License](#license)

## Official Project & Core Tooling

- [Blood](https://github.com/anomalyco/blood) — The compiler, standard library, first-party packages (native `ui`, `sql`, `http`, and more), CLI, `blood lsp`, and the self-hosting compiler that compiles to native code and WebAssembly. MIT licensed.
- [bloodshot](https://github.com/anomalyco/bloodshot) — A code-first film studio written in Blood.
- [baku](https://github.com/anomalyco/baku) — Anomaly's agent-first headless Blender: a warm daemon, CLI and MCP server that scripts the bpy API in Psychoscript instead of Python. Not written in Blood, but part of the same Anomaly toolchain.
- [psychoscript](https://github.com/anomalyco/psychoscript) — Anomaly's confined JavaScript runtime for programs that call schema-described tools; it is the scripting layer baku uses in place of Python.
- [Thorn](https://github.com/anomalyco/thorn) — A package manager and build system with JavaScript recipes, written in Blood.
- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) — Reproducible, zero-unsafe Blood benchmarks against Rust, C, C++, Go, Zig, and Rattle.
- [blood-watch](https://github.com/anomalyco/blood-watch) — Tracks public Blood repositories on GitHub; the site itself is written in Blood.
- [bpack](https://github.com/anomalyco/bpack) — Builds Linux OCI images from Dockerfiles in Blood, without Docker, BuildKit, or a daemon.
- [Casket](https://github.com/anomalyco/casket) — Native build isolation for Linux and macOS, written in Blood.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) — Tree-sitter grammar for Blood (generated parser mirror).
- [thorn-packages](https://github.com/anomalyco/thorn-packages) — The default package registry for Thorn.
- [blood-textmate](https://github.com/anomalyco/blood-textmate) — TextMate grammar (source.blood) for the Blood programming language.

## Editors, Language Servers & Tooling

- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) — Static security scanner and trust scoring for Blood projects.
- [Bandage](https://github.com/anveld-dev/bandage) — Finds dead code, unused dependencies, import cycles, repeated code, and tangled functions in Blood workspaces.
- [Aorta](https://github.com/aarushvan/Aorta) — Native code editor written in Blood for Windows and Apple silicon, with familiar VS Code shortcuts, themes, and settings.
- [blood-nix](https://github.com/grisetio/blood-nix) — Nix packages, modules, templates, and a hermetic builder for the Blood toolchain.
- [bloodbag](https://github.com/ItIsCuthNotCup/bloodbag) — A safe, open-source agent skill and plugin that reconfigures coding agents (Claude Code, Codex, Cursor, OpenCode, Antigravity) to default to Blood.
- [myaku](https://github.com/NathanFlurry/myaku) — Research preview fork of Blood with an async runtime. Experimental and not maintained.
- [blood-use-gpu](https://github.com/anusheel/blood-use-gpu) — Drop-in Metal 4 GPU kernels and zero-malloc PGO-Alloc slabs for stock Blood, with no fork needed.
- [ij-blood](https://github.com/jonnyzzz/ij-blood) — Unofficial Blood language support for IntelliJ-based IDEs.
- [vscode-blood](https://github.com/LegacyCodeHQ/vscode-blood) — VS Code extension for Anomaly's Blood programming language.
- [blood.nix](https://github.com/sakompella/blood.nix) — Nix packaging for Blood and a `buildBloodPackage` helper for Blood projects.
- [blood-zed](https://github.com/WillCraig/blood-zed) — Zed support with syntax highlighting, LSP, tasks, and runnable tests.
- [Fleam Code Editor](https://github.com/anartz/Blood-Ide) — A Blood IDE written in Blood: open a folder and edit, check, test, run, and debug a project without leaving the window (Linux, Windows, macOS; English and Spanish).
- [pyblood](https://github.com/kkollsga/pyblood) — Build, bind, and package Blood libraries for Python with a PEP 517/660 backend and ctypes and cp311-abi3 bindings.
- [hemo](https://github.com/NovusEdge/hemo) — Unofficial terminal installer for the Blood toolchain, written in Blood.
- [tree-sitter-blood (AST extractor)](https://github.com/Graphify-Labs/tree-sitter-blood) — Blood AST extractor built on Tree-sitter.
- [blood.el](https://github.com/paralin/blood.el) — Emacs mode for Blood.
- [bloodfmt](https://github.com/devalade/bloodfmt) — A source formatter for the Blood programming language, written in Blood.
- [rules_blood](https://github.com/agluszak/rules_blood) — Community-maintained Bazel 9+ rules for the Blood programming language.
- [tick](https://github.com/leviathofnoesia/tick) — CI on your own machine: checks your last commit in a clean copy, pushes it if it passes, and gives it a green tick on GitHub.
- [blood-impact](https://github.com/arsyadal/blood-impact) — Local MCP server for Blood: see direct and transitive callers and compiler-selected tests before changing a function.
- [blood-lsp](https://github.com/conikeec/blood-lsp) — Hybrid LSP 3.17 language server with VS Code and Zed extensions.
- [blood-power](https://github.com/Scottcjn/blood-power) — Independent ppc64le Linux port of the Blood compiler, bootstrapped on POWER9 and self-hosting.
- [blood.nvim](https://github.com/shime/blood.nvim) — Syntax highlighting for the Blood programming language in Neovim.
- [bloodhound](https://github.com/dylang/bloodhound) — Highlights and explains Blood code on GitHub.
- [bloodier](https://github.com/onurceri/bloodier) — Unofficial code formatter, Test Explorer, and VS Code support for the Blood language.
- [bloodywasm-optimizer](https://github.com/ilyasakin/bloodywasm-optimizer) — Pure-Blood WebAssembly binary optimizer for smaller, faster modules.
- [vein (AI code editor)](https://github.com/karamage/vein) — Fast, lightweight native macOS AI code editor for Blood, a few MB with no Electron.
- [blinter](https://github.com/alexnicita/blinter) — A tiny Rust linter written in Blood with nine checks and no Cargo required.
- [blood-bank](https://github.com/gcole14/blood-bank) — An app manager for programs written in Blood.
- [blood-esp32](https://github.com/cardotrejos/blood-esp32) — Experimental ESP32-S3 target for Blood: build native Xtensa LX7 static libraries for ESP-IDF.
- [blood-repl](https://github.com/sigmaSd/blood-repl) — A REPL for Blood in the terminal and in the browser.
- [blood-z](https://github.com/chicagobuss/blood-z) — A second Blood compiler written in Zig that bootstraps the real compiler from source.
- [Bloody Docs](https://github.com/SetupCZ/bloody-docs) — Generates searchable HTML, Markdown, and offline API docs for Blood packages from signatures and doc comments.
- [blud](https://github.com/2na3k/blud) — Standalone Blood language server, written in Blood, with VS Code, Zed, and Neovim integrations.
- [danube](https://github.com/crpier/danube) — Self-hosted CI/CD with pipelines written in Blood, running jobs on Linux workers with test reports and retries.
- [keyloom](https://github.com/WillCraig/keyloom) — Native Bloodlang keymap editor for ZMK keyboards, starting with the Kinesis Advantage360 Pro.
- [madewithblood-cli](https://github.com/Versatly/madewithblood-cli) — Native Blood CLI for the Made with Blood project directory and benchmark leaderboards.
- [setup-blood](https://github.com/marcalexiei/setup-blood) — GitHub Action that installs the Blood compiler, checked against the signed attestation of its release.

## Libraries & Frameworks

- [blood-native](https://github.com/erkamyaman/blood-native) — Build native iOS and Android apps in Blood with Expo.
- [batatui](https://github.com/orhun/batatui) — A Blood library for building terminal user interfaces, a rewrite of Ratatui.
- [vessel](https://github.com/handotdev/vessel) — A fast React framework built on Blood.
- [blood-anything](https://github.com/cmdr-chara/blood-anything) — Agent skill, CLI, and MCP server for porting software to Blood: translate Rust functions, generate FFI bindings, and compare behavior.
- [blood-oath](https://github.com/baronunread/blood-oath) — Accounts and sign-in for Blood apps.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) — A web framework for Blood: write an API once and get the server, OpenAPI, an MCP server, tools, an auth stack, and a CLI.
- [blood-oath (proofs)](https://github.com/komplexkonjugat/blood-oath) — A proof-carrying library for Blood: keep the original guarantee while optimizing the implementation beyond recognition.
- [marrow (ML)](https://github.com/codepawl/marrow) — Machine-learning training and inference framework written in Blood.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) — An agent-first Discord bot library for Blood.
- [blood-aws](https://github.com/guizmaii-opensource/blood-aws) — Unofficial AWS SDK for Blood, generated from AWS Smithy models with a client for every service.
- [bloodmagic](https://github.com/voidfab/bloodmagic) — A UI library for Blood with GPU primitives, a plugin architecture, single-source shaders, and wasm/wgpu backends.
- [bloodcn](https://github.com/dazacode/bloodcn) — shadcn/ui-style native, accessible UI components for Blood, with themes and zero-allocation rendering.
- [spatter](https://github.com/rvcas/spatter) — A Drizzle-like, type-safe SQL query builder for Blood.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) — A MongoDB client for Blood.
- [hemocharts](https://github.com/fcaravaca/hemocharts) — Data visualization library for Blood with a zero-dependency core and 35 chart types.
- [blood-anything (QromaDigital)](https://github.com/QromaDigital/blood-anything) — Port TypeScript, Python, Java, Kotlin, C, and more to Blood one piece at a time, checked against what the original does.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) — Durable, typed graph workflows for Blood that survive crashes, inspired by LangGraph.
- [blu](https://github.com/cortesi/blu) — An embeddable Luau runtime written in Blood, with a type checker, bytecode compiler, VM, and WebAssembly playground.
- [nats-blood](https://github.com/pnocera/nats-blood) — A core NATS server written in Blood.
- [vein (HTTP framework)](https://github.com/psnwd/vein) — An HTTP framework for Blood with typed binding, middleware, streaming, and SSE/WebSockets.
- [artery](https://github.com/DavideCarvalho/artery) — Artery: a batteries-included framework for the Blood programming language.
- [blood-hangul](https://github.com/1uv0cean/blood-hangul) — Korean text processing in pure Blood: search Hangul by initials and syllables, highlight matches, choose particles, and convert keyboard input.
- [bsoup](https://github.com/dallas-ng/bsoup) — Beautiful Soup for Blood: parse, search, edit, and output broken HTML, plus XML such as RSS and Atom feeds.
- [macml-blood](https://github.com/pottekkat/macml-blood) — Blood bindings for Apple's on-device Vision, Speech, Natural Language, Translation, and Foundation Models frameworks on macOS.
- [nash](https://github.com/rvcas/nash) — A programming language and data-oriented Untyped Plutus Core (UPLC) VM written in Blood.
- [biopsy](https://github.com/rvcas/biopsy) — Miette-inspired diagnostic reporting for Blood.
- [blood-arabic](https://github.com/thegamern94-art/blood-arabic) — Pure-Blood, zero-FFI Arabic and RTL utilities, plus a Windows DirectWrite BiDi/RTL patch.
- [blood-note](https://github.com/andcross-studio/blood-note) — A typesetter written in Blood: styled text and a width go in, laid-out lines come out. Early.
- [blood-rpc](https://github.com/kulterryan/blood-rpc) — Typed RPC framework for Blood inspired by Elysia, with end-to-end types, validation, and OpenAPI.
- [bloodgram](https://github.com/BlindMaster24/bloodgram) — Telegram Bot API framework for the Blood programming language.
- [bloodvh](https://github.com/lassenordahl/bloodvh) — Bounding volume hierarchy library for Blood: raycasts, mouse picking, closest points, and collision detection for triangle meshes.
- [maskstride](https://github.com/Bloodstride-Labs/maskstride) — Computer vision in Blood: segment images, label connected components, and compare masks, with Python, NumPy, and WebAssembly APIs.
- [ns-blood](https://github.com/NathanWalker/ns-blood) — Blood with NativeScript.
- [scarlit](https://github.com/RazanTandan/scarlit) — Turns a short Blood file into an interactive web app with sliders, tables, and charts, without HTML, CSS, or JavaScript.
- [type-o](https://github.com/oorestisime/type-o) — The AI SDK, in Blood. Compatible with every type.
- [vein-engine](https://github.com/khalilelghoul01/vein-engine) — A Unity-like game engine for agents and people: editor, renderer, physics, and game code, written in Blood. MIT licensed.
- [vitals](https://github.com/cabrinha/vitals) — Full-spectrum OpenTelemetry traces, metrics, and logs for Blood over OTLP/HTTP.
- [blood-wayland](https://github.com/Levi1Queda/blood-wayland) — Wayland SDK for Blood with a protocol XML code generator for typed client and server bindings.
- [bloodgql](https://github.com/bipinrajbhar/bloodgql) — A typed GraphQL client generator for Blood. Pre-alpha, not for production.
- [bloodstream](https://github.com/voidfab/bloodstream) — Real OS, network, media, and hardware connection adapters in Blood (TCP/HTTP/WS sockets, UDP DNS, ffmpeg).
- [bwl](https://github.com/ribelo/bwl) — Pure-Blood Wayland wire protocol, XML codegen, headless wl_shm/dmabuf compositor, and native Wayland client library.
- [capnp-blood](https://github.com/Hebilicious/capnp-blood) — Pure-Blood Cap'n Proto wire format, framing, and Level 1 RPC runtime.
- [discord-blood](https://github.com/ayoubboto/discord-blood) — A Discord SDK and bot CLI written entirely in Blood: REST, Gateway, slash commands, components, and modals.
- [Ferrocrit](https://github.com/ssraavi/Ferrocrit) — A web framework written in Blood with typed routes, validation, OpenAPI 3.1, and a Django-style ORM.
- [stark-blood](https://github.com/starkwm/stark-blood) — Blood libraries for macOS system services.
- [amqp.blood](https://github.com/infinitytmbots/amqp.blood) — A RabbitMQ client for Blood.
- [blood-geo](https://github.com/adonm/blood-geo) — Pure-Blood geospatial geometry: WKB/WKT/GeoJSON, STR R-Tree, CRS/PROJ transforms, H3, and MVT.
- [blood-tls](https://github.com/0xMassi/blood-tls) — Experimental TLS 1.2 and 1.3, HTTP/2 client written from scratch in Blood, benchmarked against rustls, Go, OpenSSL, and BoringSSL.
- [bloodbORM](https://github.com/pabloprx/bloodborm) — Fast SQLite schema migrations for Blood: change the struct, get the migration.
- [bloodcell](https://github.com/sureshkrishnan-ai/bloodcell) — A native app toolkit for Blood: one app on Linux, Android, the web, and the terminal.
- [discordblood](https://github.com/0x00-sys/discordblood) — A small, fast Discord library for Blood built for concurrency.
- [harmo-blood](https://github.com/windrunner21/harmo-blood) — Calm, WCAG AA native GPU desktop UI for Blood, built on Harmo's design system.
- [hnsw](https://github.com/superintelligenceco/hnsw) — SIMD-accelerated HNSW approximate nearest neighbor index for Blood.
- [kardio](https://github.com/dzmitrys-dev/kardio) — Full-stack web framework for Blood: explicit needs/fails, view without lifetimes, and an agent-first CLI. Work in progress.
- [mqtt.blood](https://github.com/infinitytmbots/mqtt.blood) — An MQTT client for Blood.
- [peakstride](https://github.com/Bloodstride-Labs/peakstride) — Exact multichannel PCM16 waveform peaks, energy, and multiresolution summaries in Blood, with C and WebAssembly APIs.
- [plasma](https://github.com/hlix-ai/plasma) — FastAPI-inspired, Blood-native web framework.
- [vasa](https://github.com/untacorp/vasa) — A lightweight Tauri-style WebView desktop app framework for Blood, powered by blood-bindgen.
- [zrowui](https://github.com/StringNick/zrowui) — Native interfaces in Blood from one codebase for macOS, Windows, Linux, iOS, Android, and the web.
- [anySim](https://github.com/lhemerly/anySim) — Batch rigid-body physics and reinforcement learning in Blood and Vulkan.
- [blood-numerics](https://github.com/gamenerds/blood-numerics) — Numerical packages for Blood: numpy-compatible random numbers, FFT, curves, marching cubes, and OpenCV-compatible helpers.
- [blood-torch](https://github.com/tribaxat/blood-torch) — Native machine learning in Blood: tensors, autograd, and GPT training on CPU or CUDA.
- [bloodTorch](https://github.com/adeerkhan/bloodTorch) — Tensors, autograd, SIMD kernels, and ML demos in pure Blood.
- [bloort](https://github.com/leomariga/bloort) — Interactive CLI prompts for Blood: confirm and select, pure Blood with zero dependencies.
- [bson.blood](https://github.com/infinitytmbots/bson.blood) — MongoDB's BSON and Extended JSON for Blood.
- [csvstride](https://github.com/Bloodstride-Labs/csvstride) — Parse quoted CSV, TSV, and pipe-delimited tables without losing embedded newlines or leading zeros.
- [mathstride](https://github.com/Bloodstride-Labs/mathstride) — Summarize numeric data, fit a line, and multiply rectangular matrices in double precision, in Blood.
- [platelix](https://github.com/kiranvm143/platelix) — A small, fast Blood UI framework designed for agents to get right the first time.
- [SaltyUI](https://github.com/KVoltNeon/SaltyUI) — A native desktop UI framework in Blood: compose controls, animate custom views, and test interactions on Windows, macOS, and Linux.
- [Blood (OLAP engine)](https://github.com/DansiDanutz/Blood) — A vectorized columnar SQL OLAP engine in pure Blood with sharded S3-FIFO object caching.
- [blood-metal](https://github.com/0xZKnw/blood-metal) — Apple Metal compute bindings for Blood with zero-unsafe typed wrappers and GEMV benchmarks.
- [blood-resp](https://github.com/euskadi31/blood-resp) — Redis protocol (RESP2 and RESP3) library for Blood: streaming decoder, encoder, and zero-copy lexer.
- [blood-scrub](https://github.com/lestercrafton/blood-scrub) — Linear-typed untrusted payload scrubber that redacts secrets and synthetic PII and neutralizes prompt injection.
- [blood-webp](https://github.com/gamenerds/blood-webp) — WebP encoder in pure Blood producing the same bytes as libwebp's cwebp, single-threaded or parallel.
- [bloodgate](https://github.com/jixkls/bloodgate) — Validation for Blood: parse untrusted JSON into typed structs or get every error at once with field paths.
- [glotte](https://github.com/elcoosp/glotte) — CLDR internationalization for Blood: 50 locales, MessageFormat 2, and UCA collation with zero runtime parsing.
- [sangue-kdl](https://github.com/dodyg/sangue-kdl) — A parser and writer for the KDL document language.
- [sangue-xml](https://github.com/dodyg/sangue-xml) — A spec-compliant XML 1.0 (Fifth Edition) and Namespaces parser and writer.
- [sanguicord](https://github.com/orkuhh/sanguicord) — A modular Discord API v10 library for Blood with typed events, native transport, and interactive offline docs.

## Applications & CLIs

- [blood-browser](https://github.com/context-dot-dev/blood-browser) — A headless browser written from scratch in Blood covering HTML, Markdown, screenshots, and Playwright, Puppeteer, Selenium, and MCP interfaces.
- [leech (disk explorer)](https://github.com/cyriltovena/leech) — A native macOS disk explorer built with Blood and Metal to find large files, review worktrees, and clear build caches.
- [napkin-canvas](https://github.com/rassul-red/napkin-canvas) — A Mac app that shows the designs a coding agent makes (slides, web pages, app screens) on one live board.
- [bloodwright (raihankhan-rk)](https://github.com/raihankhan-rk/bloodwright) — An ultra-low-resource drop-in Playwright alternative built on Blood.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) — Firecrawl Local rebuilt in Blood: scrape, crawl, map, and serve.
- [BloodDB](https://github.com/0xkernveil/BloodDB) — Git-like versioned local database and AI agent memory, with branches, three-way merge, and exact SIMD vector search.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) — A web browser built from scratch in Blood with no Chromium, WebKit, or Gecko.
- [bloodpdf](https://github.com/ilyasakin/bloodpdf) — Pure-Blood HTML5 and CSS3 to PDF 1.7 engine with a CLI, targeting Chrome-level rendering parity.
- [Vein](https://github.com/AidenGeunGeun/Vein) — A fast local transcriber for macOS: a 55-minute class in 11 seconds, written in Blood.
- [bloodwright (Thimorrow)](https://github.com/Thimorrow/bloodwright) — Experimental browser automation in Blood for AI agents and TypeScript test suites.
- [skybleed](https://github.com/ribelo/skybleed) — A pure-Blood CLI and MCP desktop reflex runner.
- [kicad-blood](https://github.com/BackplaneWorks/kicad-blood) — Experimental port of KiCad's board and schematic engine to Blood, with a desktop editor.
- [flex](https://github.com/AZGDO/flex) — A static x86-64 ELF64 and PE32+ decompiler written in Blood, benchmarked against IDA Pro and Ghidra.
- [Bloodcast](https://github.com/ChloeVPin/Bloodcast) — A small macOS launcher written in Blood with native Liquid Glass.
- [marrow (Minecraft)](https://github.com/MarrowMC/marrow) — A standalone Minecraft mod loader written in Blood with fast startup, live reload, and headless testing.
- [sap](https://github.com/rtzll/sap) — Lightweight Git worktrees for Apple Silicon Macs, written in Blood with APFS copy-on-write file sharing.
- [bloodstream](https://github.com/erik-kroon/bloodstream) — Find a film or a show, press Play, and watch it while it comes in. A native Mac app, written in Blood.
- [platelet](https://github.com/corasan/platelet) — Pixel art tool for AI agents: write a text file, get sprites with every view and Godot exports; CLI and MCP server.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) — Sends files between two computers with a short code, end-to-end encrypted, written in Blood.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) — Lets AI agents use apps on a Mac in the background; MCP server, CLI, C library, and Blood package.
- [venule](https://github.com/samar-58/venule) — Write one app in Blood and run it on iPhone and Android.
- [beichenmc](https://github.com/beichenmc/beichenmc) — A Minecraft server with native plugins, now written in Blood.
- [iceblood](https://github.com/nicosuave/iceblood) — An Iceberg-native OLAP engine compatible with the DuckDB SQL dialect, written in Blood.
- [blade](https://github.com/ryuzcorp/blade) — Blood Lang actor durable execution: a Durable Objects runtime written in Blood.
- [bpip](https://github.com/tryalan-ai/bpip) — A drop-in pip implementation written in Blood, shipping as a small native binary.
- [devour](https://github.com/fahmiirsyadk/devour) — Logs, traces, metrics, and uptime checks in one small program written in Blood.
- [bloodtorrent](https://github.com/Illyism/bloodtorrent) — Native BitTorrent client, video/audio streamer, and CastV2 TV player built in Blood.
- [Murmur](https://github.com/mattmartinez/Murmur) — Background dictation for Hyprland, built in Blood.
- [blood-mcp](https://github.com/AndreaGriffiths11/blood-mcp) — An MCP server written in Blood.
- [vein (atresnjo)](https://github.com/atresnjo/vein) — Like React Native, but for Blood: write your app in Blood and get real UIKit and AppKit views on iPhone and Mac.
- [pulse](https://github.com/SnaetWarre/pulse) — A Redis-compatible in-memory store written in Blood.
- [batuin](https://github.com/minpeter/batuin) — Clean-room Atuin-compatible shell history CLI, fuzzy TUI, and Sync v2 client written in Blood.
- [bloodborne](https://github.com/sxnzs/bloodborne) — A fast fork of Pi, written in the Blood programming language.
- [bloodcast (screen recorder)](https://github.com/alexeira/bloodcast) — A native screen recorder for macOS and Windows that moves the camera for you, written in Blood.
- [bloodtop](https://github.com/sauryagur/bloodtop) — Minimal Linux terminal system monitor written in Blood.
- [uq](https://github.com/kaumnen/uq) — An extremely fast command-line processor for YAML, JSON, XML, TOML, and more, written in Blood.
- [uv-blood](https://github.com/wired-layer-co-labs/uv-blood) — Rewrite of uv in Blood.
- [bloodwork](https://github.com/needle-tools/bloodwork) — A native Mac app that shows your projects as living cells, written in Blood.
- [leech (consolelabs)](https://github.com/consolelabs/leech) — A small AI agent that lives in a browser tab and survives a refresh mid-task, written in Blood.
- [blood-blender](https://github.com/lassejlv/blood-blender) — Your Obsidian vault in a small native Mac app, written in Blood; a Mac port of Bloodsidian.
- [muoi](https://github.com/louishuyng/muoi) — Open-source keyboard launcher for macOS. Opens your apps, and kills the one eating your CPU.
- [bloodfetch](https://github.com/mortezaom/bloodfetch) — Minimal system info tool for Windows, Linux, and macOS, written in Blood.
- [vial](https://github.com/bentsignal/vial) — An app to clip and record your games: small, native, written in Blood.
- [Bloody](https://github.com/blockgameentity/Bloody) — Experimental compatibility layer for running Xbox Series X|S games as native x86-64 code across platforms.
- [bludcord](https://github.com/binoverfl0w/bludcord) — A Discord client written in Blood.
- [koma](https://github.com/nichochar/koma) — An agent-first photo editor for Mac: crop a whole shoot with your agent, compare drafts, and keep your originals.
- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) — A minimal AI coding agent for your terminal in Blood: one small, fast binary that works with Claude, ChatGPT, and Grok.
- [oxy](https://github.com/mysbryce/oxy) — A lightweight, cross-platform desktop application framework built with Blood.
- [Vein (Finder)](https://github.com/goamaan/Vein) — A fast, native Finder replacement for macOS written in Blood: find duplicates by content, save searches, and work in two folders at once.
- [bloodhouse](https://github.com/sdairs/bloodhouse) — A for-fun port of ClickHouse in 100% pure Blood.
- [coagula](https://github.com/Siyfion/coagula) — An API workbench in a single native binary written in Blood: curl-style CLI, GUI, TUI, load, race, and diff testing, plus an MCP server.
- [argos](https://github.com/ribelo/argos) — Headless, window-centric virtual Wayland window manager and MCP server for AI agents, written in Blood on top of bwl.
- [bctx](https://github.com/saadel/bctx) — Local codebase context engine for AI coding agents, written in Blood.
- [bld](https://github.com/suwupnil/bld) — Fast, minimal macOS archiver and Metal treemap (317 KB CLI, 494 KB GUI) written in Blood.
- [cyclops](https://github.com/jimnguyendev/cyclops) — A headless browser for agents written from scratch in Blood: V8 runs the scripts, everything else is its own, with no Chromium.
- [omarchy-blood](https://github.com/klownDEV/omarchy-blood) — Native Blood CLI, Qt Quick desktop tools, and system diagnostics for Omarchy.
- [taskmgr-blood](https://github.com/Hona/taskmgr-blood) — A native Windows 11 Task Manager replica built in Blood with pkg/ui and a zero-GPU-DLL CPU renderer.
- [vein (file explorer)](https://github.com/davidsmorais/vein) — A Windows file explorer written in Blood.
- [blood-os](https://github.com/rezk2ll/blood-os) — A desktop operating system written in Blood, from the boot sector to the web browser.
- [blood-react-compiler](https://github.com/saadel/blood-react-compiler) — A TSX/JSX React Compiler written in Blood.
- [BloodLog](https://github.com/0xkernveil/BloodLog) — Local streaming log analysis with in-process VRL, indexed Sigma detection, temporal correlation, and process trees, built in Blood.
- [bloodpack](https://github.com/ananjaemin/bloodpack) — A standalone React Native bundler written in 100% pure Blood.
- [Drops](https://github.com/coslatte/Drops) — Desktop storage explorer and cache manager for Linux and Windows, built with Blood.
- [vixen](https://github.com/adonm/vixen) — A pure, zero-unsafe, capability-gated multi-process web browser built on standalone blood-* packages.
- [blood-browser-stealth](https://github.com/undetectedlabs/blood-browser-stealth) — A Blood Browser fork that presents Chrome 159-like TLS, HTTP/2, and client hints; Playwright and Puppeteer connect over CDP.
- [bloodterm](https://github.com/luiscleto/bloodterm) — A touch-first web terminal with its core written in Blood: WebGPU or page text, native scrolling, selection handles, links, and search.
- [BloodTriage](https://github.com/0xkernveil/BloodTriage) — Zero-download preflight security scanner for AI models and release binaries: inspect Hugging Face, Ollama, GGUF, Safetensors, Pickle, and ONNX files.
- [brep](https://github.com/maria-rcks/brep) — grep and find, but faster.
- [burl](https://github.com/maria-rcks/burl) — curl, but faster for everyday downloads.
- [duckblood](https://github.com/adonm/duckblood) — Vectorized columnar SQL OLAP engine in pure Blood with sharded S3-FIFO object caching, ranged Parquet/archive VFS, and SIMD execution.
- [gush](https://github.com/Grandbusta/gush) — Fast npm installs from a shared store: a drop-in npm replacement written in Blood with the same package-lock.json.
- [open-domain](https://github.com/kwkuh/open-domain) — Single-binary, zero-API-key domain, RDAP, WHOIS, DNS, email security, web recon, and MCP toolkit written in Blood.
- [Steam Auto-Profiler](https://github.com/Renaus-FI/steam-auto-profiler) — A pure-Blood Steam and Proton launch profiler for Linux with a native Vulkan GUI and TUI.
- [taarof](https://github.com/47vigen/taarof) — Lets several coding agents test and build on one Mac without choking it.
- [bfff](https://github.com/ManzoliW/bfff) — Typo-resistant fuzzy file finder and grep: the search core of fff, rewritten in Blood.
- [bh](https://github.com/maria-rcks/bh) — gh, but it starts instantly.
- [bit](https://github.com/maria-rcks/bit) — git, but faster.
- [blood-media](https://github.com/mweinbach/blood-media) — Pull and merge requests waiting on your review, in a calm native Mac app for GitLab and GitHub.
- [bloodorrent](https://github.com/DmarshalTU/bloodorrent) — A fast BitTorrent client for the terminal with magnet links, DHT, and resumable downloads.
- [bloody-teams](https://github.com/4dwaffle/bloody-teams) — A native Microsoft Teams client for Windows, written in Blood.
- [brsync](https://github.com/isturiz/brsync) — rsync written in Blood that speaks the rsync wire protocol with stock rsync.
- [sharing-is-caring](https://github.com/notes-supply/sharing-is-caring) — Short links and rich chat previews for GitHub, X, Instagram, and YouTube, written in Blood and running on Cloudflare Workers or your own server.
- [bcsx2](https://github.com/maria-rcks/bcsx2) — A PlayStation 2 emulator for Mac and Linux, written in Blood.
- [bdiff](https://github.com/maria-rcks/bdiff) — diff, but faster.
- [bleet](https://github.com/maria-rcks/bleet) — Run jobs on whichever machine has room, and see them all on one page.
- [blood-qbsp](https://github.com/gsimone/blood-qbsp) — An incremental Quake map compiler written in Blood that builds BSP29 and BSP2 maps with collision, parallel visibility, and more.
- [bloodcast](https://github.com/Noelithub77/bloodcast) — Raycast in pure Blood for Linux, macOS, and Windows.
- [bloodsearch](https://github.com/fondpeacecrazy/bloodsearch) — An in-memory BM25 search engine with typo tolerance, written in Blood.
- [just-seen](https://github.com/DE5DES/just-seen) — A minimalist, offline-first personal movie and TV watch log for Android, built with Blood.
- [kinode](https://github.com/binoverfl0w/kinode) — Watch films in sync with friends in the browser, with peer-shared slices; written in Blood.
- [BloodTray](https://github.com/PranshuBasak/BloodTray) — 103 small tools behind one icon in the Windows tray, written in Blood.
- [vein (blooddownunder)](https://github.com/blooddownunder/vein) — A fast remote display for virtual machines and desktops with its codec written in Blood.
- [birror](https://github.com/maria-rcks/birror) — A mirror in your Mac's menu bar, 140 KB small.
- [BLOODLOSS](https://github.com/LevitateOS/bloodloss) — Tools for BLOODLOSS, a Linux distribution where your own AI agent looks after the system with a way back from breaking changes.
- [bloodread](https://github.com/vinny/bloodread) — A lightweight Android reader for manga, comics, PDFs, EPUBs, and comic archives.
- [bpdf](https://github.com/aligunesv/bpdf) — A zero-dependency, single-binary PDF to Markdown converter and library written in pure Blood.
- [dialysis-blood](https://github.com/irfndi/dialysis-blood) — A fast, safe, source-available disk cleaner with a CLI and TUI, written in Blood: one native executable, no runtime, no telemetry, fail-closed path safety, and dry-run previews. PolyForm-Noncommercial-1.0.0.
- [Euphony](https://github.com/emira076/euphony) — A fast, native YouTube Music and local audio desktop client with a frameless D3D12 UI and synced lyrics.
- [FaceTidy](https://github.com/adb-lab/facetidy) — FaceTidy sorts your photos and videos by the people in them, on your own PC. Built with Blood and Rust.
- [jugular](https://github.com/dibas-np/jugular) — A fast window switcher for macOS with Dock previews, written in Blood.
- [macscope-blood](https://github.com/rbalage/macscope-blood) — A rootless macOS system monitor rewritten in Blood: nine tabs and 21 themes in a small binary.
- [sururi](https://github.com/hytfjwr/sururi) — A Japanese input method for macOS with its conversion engine written in Blood.
- [tla-blood](https://github.com/irfndi/tla-blood) — A TLA+ model checker written in Blood: reads .tla modules and TLC .cfg files, explores states with BFS, checks invariants with TLC-style traces and JSON reports, via CLI.
- [trauma](https://github.com/davidsmorais/trauma) — A meeting transcriber written in Blood with AI-generated notes and summaries.
- [undermind](https://github.com/eznix86/undermind) — Run a Procfile and cron jobs from one small binary on Linux, macOS, and in containers.
- [vein (media downloader)](https://github.com/dudumiranda3105/vein) — A native Windows media downloader for yt-dlp and FFmpeg with a pixel-art droplet UI and SQLite history.
- [WinBlood](https://github.com/titanxdevz/WinBlood) — An experimental desktop environment and native Win32 utilities for Windows 10/11 x64, written in Blood.
- [baoc](https://github.com/WillCraig/baoc) — A clean-room reimplementation of the Advent of Code CLI (aoc-cli) in Blood.
- [blood-pressure](https://github.com/fedeya/blood-pressure) — A heart monitor for your terminal: watch your Mac or a single process flatline.
- [bloodboard](https://github.com/dennist12/bloodboard) — A tiny kanban board web app written in Blood with http.App and SQLite.
- [bloodChef](https://github.com/slfg/bloodChef) — A CyberChef CLI written in Blood.
- [bloodletter](https://github.com/Vorwes/bloodletter) — A Markdown reader for the terminal, written in Blood.
- [BloodShell](https://github.com/Ameenz7/BloodShell) — A Linux shell that treats files, processes, JSON, and CSV as tables; one Blood file with fast startup.
- [bloodspill](https://github.com/Karavil/bloodspill) — A pure-Blood shell secret and PII redactor with a tiny built-in int8 neural network for coding agents.
- [BloodyWerk](https://github.com/bernajaber/BloodyWerk) — A native Blood port of n8n Werk: agent workspace, CLI, and self-hosted server.
- [doppler](https://github.com/mdrzn/doppler) — A native Windows task manager for Windows and WSL 2 that traces TCP ports to processes, coding agents, and Git worktrees, written in Blood.
- [sennctl](https://github.com/binoverfl0w/sennctl) — Control Sennheiser Momentum 5 headphones from the Linux terminal.
- [Blood-Launcher](https://github.com/vladskrypchenko/Blood-Launcher) — A tiny macOS launcher in Blood: apps, clipboard history, dictation with translation, and keep-awake with the lid closed.
- [boxcrane](https://github.com/ZNZ-systems/boxcrane) — Native Linux VMs and workspaces for Apple silicon Macs without Docker Desktop; gives each coding agent its own workspace in a shared VM.
- [gyrase](https://github.com/zaydiscold/gyrase) — Find a protein's relatives among 576,073 others in 0.03 seconds, and clean up DNA and protein files, on Mac and Linux. Written in Blood.

## Games, Graphics & Media

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) — An HTML-to-video engine written in the Blood language without a browser.
- [retina](https://github.com/BenGFly/retina) — A GPU path tracer written in Blood, built for AI agents that make films.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) — iPhone and Android apps in pure Blood, with no Swift, Java, Kotlin, or JavaScript files.
- [bbox3d](https://github.com/Joseluk/bbox3d) — A 3D physics engine written in Blood for games, with no FFI.
- [basalt](https://github.com/osfv/basalt) — A CPU-based 3D terrain engine written entirely in Blood.
- [bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) — An AI-native game engine in Blood with native and WebGPU rendering from one source.
- [systole](https://github.com/gensprite-org/systole) — A small 2D and 3D game engine in Blood, built for coding agents.
- [bediz](https://github.com/code-a-man/bediz) — A high-performance 2D graphics engine written in Blood.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) — Videos from code, written in Blood: SVG, captions, footage, sound, shaders, and 3D, light enough to keep working while it draws. Windows first.
- [fletch](https://github.com/jonathanperis/fletch) — A native 2D/3D game and graphics engine written in Blood with a zero-FFI core, seven targets, and loop-proved kernels.
- [arteria (motion graphics)](https://github.com/regueiroangel/arteria) — Motion graphics for agents: one JSON file in, one MP4 out. Written in Blood.
- [blender-blood](https://github.com/codejunkie99/blender-blood) — A Blender-inspired 3D suite in Blood: BMesh, sculpt, grease pencil, smoke and fluid, shaders, and more.
- [bloom](https://github.com/R44VC0RP/bloom) — DOOM's shareware episode rewritten in Blood: a 34 KB WebAssembly engine.
- [sculptis](https://github.com/QromaDigital/sculptis) — A fast, small 3D modelling and rendering engine for AI agents, written in Blood.
- [blood2D](https://github.com/sapatevaibhav/blood2D) — A 2D game framework for building games in Blood.
- [BOOM](https://github.com/dynodevv/BOOM) — DOOM rewritten from scratch in the Blood programming language.
- [blood-glass](https://github.com/cmdr-chara/blood-glass) — Liquid Glass drawn from scratch in Blood with a macOS-style control gallery, running on Metal.
- [blxl](https://github.com/Kyza/blxl) — JPEG XL codec in Blood: decoder, encoder, CLIs, and a WebAssembly converter.
- [pulse (game engine)](https://github.com/michidk/pulse) — An AI-native 3D game engine in Blood: Vulkan through bgpu, Rapier physics, a WebGPU build, and a CLI for headless agent testing.
- [bfps](https://github.com/ssebastianoo/bfps) — Multiplayer FPS browser games made with Blood.
- [bloodshot (screen recorder)](https://github.com/DaniGarridoNunez/bloodshot) — A native Mac screen recorder and editor written in Blood, with zooms, camera, captions, and an MCP server for agents.
- [bloodshot-fusion](https://github.com/joshp123/bloodshot-fusion) — Write a graphic in Blood and compile it to an editable DaVinci Resolve Fusion title or effect.
- [bloodshot-track](https://github.com/joshp123/bloodshot-track) — A pure-Blood 6-DoF planar AR overlay tracker, camera telemetry decoder, and every-frame QC verifier.
- [marrow (game engine)](https://github.com/Charled1/marrow) — An open-source 3D game engine in Blood for Android and Windows. Early stage.
- [bloodline](https://github.com/evalexpr/bloodline) — Replay Git history in a window, SVG, or MP4: a Gource rewrite in Blood with code survival reports.
- [claude-clot-engine](https://github.com/TeodorVecerdi/claude-clot-engine) — A pocket-sized 3D engine and scene editor written in Blood: 52 KB of WebAssembly, no GPU, zero imports.
- [clockwork](https://github.com/iarmankhan/clockwork) — Build a mechanical watch in your browser with Blood, WebAssembly, and WebGL.
- [hemogram](https://github.com/lucianfialho/hemogram) — Mermaid-syntax flowcharts to SVG, written in Blood: CLI and WebAssembly playground.
- [mandelblood](https://github.com/fbehrens/mandelblood) — A deep-zoom Mandelbrot explorer compiled to WebAssembly from Blood.
- [blood-xr](https://github.com/nearbycoder/blood-xr) — A WebXR engine written in Blood for Meta Quest 3 and Android XR.
- [sunstring](https://github.com/jlongster/sunstring) — A first-person magical archery game with a built-in 3D editor and rigging/animation studio, written in Blood.

## Ports & Rewrites

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) — llama.cpp rebuilt in Blood with Apple Metal and NVIDIA CUDA support.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) — The most atomic way to train and run inference on a GPT, in pure dependency-free Blood.
- [v8-blood](https://github.com/yvescomputer/v8-blood) — V8 rewritten in Blood: a JavaScript engine with an interpreter, an optimizing compiler, and native regexps.
- [blood-supercluster](https://github.com/y0u-0/blood-supercluster) — Supercluster rewritten in Blood: the same map clusters, with much faster loading.
- [bliggity](https://github.com/Den1zzDev/bliggity) — Unofficial Blood fork and rewrite of ziggity, with subprocess-free Git reads.
- [b3code](https://github.com/maria-rcks/b3code) — T3 Code, rewritten in Blood.
- [stlaplus](https://github.com/vjeux/stlaplus) — sTLA+: a line-by-line port of the TLA+ tools (SANY, TLC, PlusCal, TLA2TeX) from Java to Blood.
- [bloody-tsc](https://github.com/smolcars/bloody-tsc) — The TypeScript 7 compiler, ported to Blood (experimental).
- [bernel](https://github.com/maria-rcks/bernel) — A kernel that runs Linux programs, written in Blood.
- [omb](https://github.com/ericjuta/omb) — oh-my-pi, the terminal coding agent, rewritten in Blood. Work in progress.
- [slice](https://github.com/Artemis-Development-Group/slice) — A fast, low-memory reimplementation of Android's Soong build system, written in Blood.
- [qwen4-blood-spark](https://github.com/jayleaton/qwen4-blood-spark) — Native Blood and CUDA inference engine for Qwen4-35B-A3B EXL3 on an NVIDIA DGX Spark (GB10).
- [tsb](https://github.com/pc-style/tsb) — A TypeScript 7.1.2 compiler written in Blood.
- [s2replay](https://github.com/paralin/s2replay) — Modern Source 2 replay parser.
- [btree](https://github.com/ishaan-jindal/btree) — A tree(1) rewrite in pure Blood.
- [zoxblood](https://github.com/isturiz/zoxblood) — zoxide, the smarter cd command, written in Blood with the same z and zi and database.
- [lotr-blood](https://github.com/ranaroussi/lotr-blood) — The Lord of the Rings, rewritten in Blood. Zero-copy, zero unsafe, zero Eagles.
- [qwen3.blood](https://github.com/rohit746/qwen3.blood) — Qwen3-1.7B inference on Apple silicon, written from scratch in Blood with Metal kernels.
- [t3lood](https://github.com/nihar5hah/t3lood) — An unofficial rewrite of T3 Code's server in Blood: 4.7x faster start and 7.4x less memory.
- [zonda](https://github.com/nicolasLuduena/zonda) — T3 Code, rewritten in Blood.
- [biroh](https://github.com/tomharmon/biroh) — iroh written in Blood.

## Learning Resources & Examples

- [bloodlings](https://github.com/matsilva/bloodlings) — Rustlings-style exercises for the Blood programming language: 117 small exercises in 24 modules with a watch-mode runner.
- [blood-by-example](https://github.com/Auhely/blood-by-example) — Learn Blood with runnable examples, tests, and exercises in English and Spanish.
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) — Blood sample programs for TypeScript and Rust developers.
- [bloodlings (guide)](https://github.com/mcncl/bloodlings) — A guide for learning the Blood programming language.
- [blood-playground](https://github.com/davidamunga/blood-playground) — A hands-on Blood tutorial: 15 lessons with passing tests, a CLI capstone, and an HTTP server.
- [blood-skills](https://github.com/build-on-blood/blood-skills) — Open-source coding-agent skill pack for the Blood programming language.
- [blood-forge](https://github.com/mrdarthdan/blood-forge) — An interactive Blood programming course with a Blood-in-Blood interpreter, static linter, and MCP auditor.
- [blood-playground](https://github.com/sachin-ai-tech/blood-playground) — Try Blood in the browser with an editor, verified examples, and shareable code links.
- [BLOOD ML LAB](https://github.com/AmiraliFirouzi/BLOOD-ML-LAB) — From-scratch machine learning algorithms in Blood with reproducible cross-language benchmarks, tests, and plots.
- [tour-of-blood](https://github.com/fkdosilovic/tour-of-blood) — A tour of the Blood programming language, for humans.

## Community, Directories & Awesome Lists

- [awesome-blood (hashgraph)](https://github.com/hashgraph-online/awesome-blood) — A broad Awesome List for the Blood programming language with resources, tools, examples, documentation, and ecosystem links.
- [awesome-blood (neiii)](https://github.com/neiii/awesome-blood) — A curated list of apps, libraries, tools, and articles for the Blood programming language.
- [awesome-blood (ExtraBinoss)](https://github.com/ExtraBinoss/awesome-blood) — A curated list of apps built with Blood, plus libraries, developer tools, and learning resources.
- [awesome-blood (devswha)](https://github.com/devswha/awesome-blood) — A curated, star-ranked awesome list of open-source Blood projects, libraries, tools, and apps.
- [BloodKit](https://github.com/luizsdev/BloodKit) — A directory of open-source projects and native packages for Blood developers.
- [awesome-blood (TechDev009)](https://github.com/TechDev009/awesome-blood) — Curated index and interactive directory of open-source repositories built with Blood.
- [awesome-blood (Ucok23)](https://github.com/Ucok23/awesome-blood) — A curated collection of resources, libraries, tools, and projects for Blood.
- [necronomicon](https://github.com/sxnzs/necronomicon) — A live tracker of the Blood ecosystem that ranks projects by GitHub traction.
- [awesome-blood (AkashPriyadarshii)](https://github.com/AkashPriyadarshii/awesome-blood) — Every Blood project compile-tested in CI: a live compatibility matrix, badges, and open JSON data.
- [blood-contrib](https://github.com/yuseferi/blood-contrib) — Community packages for the Blood language; pull requests are welcome.
- [bloodbank (consolelabs)](https://github.com/consolelabs/bloodbank) — A directory of packages for the Blood language, each one installed and type-checked.
- [awesome-blood (ngmisl)](https://github.com/ngmisl/awesome-blood) — Curated Blood language resources.
- [awesome-blood (usamaejaz)](https://github.com/usamaejaz/awesome-blood) — A curated list of projects, rewrites, tools, and discussions around Blood.
- [bloodbank (CLI catalog)](https://github.com/pedrobrantes/bloodbank) — An open-source app catalog and CLI for software written in Blood.
- [cells](https://github.com/R3DIANCE/cells) — A package index for the Blood language.
- [awesome-blood (org)](https://github.com/awesome-blood/awesome-blood) — Awesome list for Blood, a new programming language from Anomaly.
- [awesome-blood-lang](https://github.com/dakotac1994/awesome-blood-lang) — Awesome list of the Blood ecosystem: browsers, databases, AI inference, tooling, libraries, apps, and benchmarks.
- [awesome-blood (irfndi)](https://github.com/irfndi/awasome-blood) — This awesome list: a curated directory of the Blood programming language ecosystem.
- [bloodawesome](https://github.com/eduardozf/bloodawesome) — Browse everything people are building with Blood; refreshed hourly.
- [built-with-blood](https://github.com/areai51/built-with-blood) — A directory listing of sites and alternative apps built with the Blood programming language.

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
- [Blood Watch](https://blood-watch.kit-langton.workers.dev/) — Public tracker of Blood code on GitHub: repos, lines of Blood, and star counts.
- [Made with Blood](https://madewithblood.com/) — Community directory of projects built with Blood.
- [useblood.dev projects](https://useblood.dev/projects/) — Directory of Blood programming language projects.

## Articles & Coverage

- [A deep dive into the Blood programming language](https://flaviocopes.com/blood/) — Flavio Copes' overview of the language and its design.
- [Blood Programming Language Deep Dive: Memory, Effects, and AI Agents](https://essamamdani.com/blog/blood-programming-language-deep-dive-2026) — Look at effects, memory model, and tooling.
- [Blood Ships a Language With a Skill File for Coding Agents](https://dev.to/dishant0406/blood-ships-a-language-with-a-skill-file-for-coding-agents-n9o) — DEV Community write-up of the pre-alpha release.
- [Blood, Anomaly's new systems language, explained](https://radixical.com/blood-language-self-hosted-compiler) — Overview of the self-hosted compiler and what people built with it.
- [Hacker News discussion](https://news.ycombinator.com/item?id=51013015) — Community discussion of the Blood launch.
- [Blood: a stupidly fast language for building anything (Lobsters)](https://lobste.rs/s/3llrja/blood_stupidly_fast_language_for) — Lobsters discussion of the launch.
- [Blood programming language: what its first projects show](https://graphify.com/blog/blood-ecosystem-playground) — Graphify's tour of early Blood ecosystem projects.
- [Developers ship first apps in Anomaly's pre-alpha Blood language](https://www.aidose.in/news/anomaly-blood-language-first-apps) — AI Dose coverage of early Blood apps such as Blood Browser.
- [Blood vs. Rust: I Tested OpenCode's New AI-First Language in Claude Code](https://dev.to/rumendimov/blood-vs-rust-i-tested-opencodes-new-ai-first-language-in-claude-code-tokens-speed-traps-1am9) — DEV Community hands-on comparison.

## Sources & Verification

Entries were collected from the `anomalyco` GitHub organization, GitHub repository search (description and topic queries such as `written in Blood`, `blood-lang`, and `topic:blood-lang`), GitHub code search for `.blood` files and `blood-lang.org` references, the public forks, contributors and issue scanner of `anomalyco/blood`, the Blood Watch tracker of public Blood repositories, the community directories madewithblood.com and useblood.dev/projects, release notes and issues, blood-lang.org and its changelog, the official Discord invite, and web/X coverage of Blood projects.

Every repository was confirmed public and non-archived, and every link in this file (355 unique URLs) was checked to return HTTP 200 on 2026-12-29. Toolchain state on that date: Blood v0.0.26, bloodshot v0.1.1 (2026-12-25), baku v0.7.5 (2026-12-18). Blood is a fast-moving pre-alpha, so star counts and project status change quickly.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), then open a pull request or an issue with a project that is verifiably part of the Blood language ecosystem.

## License

This list has no license file yet. A license (for example CC0-1.0, the common choice for awesome lists) will be added once the repository owner chooses one; until then, all rights are reserved.
