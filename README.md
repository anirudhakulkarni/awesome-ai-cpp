# Awesome AI for C and C++ [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI, LLM, and autonomous-agent tools for writing, understanding, testing, securing, and maintaining **C and C++** code.

Native code is hard for general-purpose AI: template metaprogramming, macro expansion, precise memory layout, multi-tier build systems, and strict latency budgets defeat copilots trained mostly on web-language public code. Frontier models measurably struggle more on C/C++ than on Python. This list tracks the tools that close that gap: compiler-aware, build-graph-aware, and sanitizer-aware.

**Scope.** The focus is *AI for C/C++ engineering*. Tools written in C/C++ to *run* AI (llama.cpp, ggml, ONNX Runtime) are the inverse topic and live in a clearly labeled Related section at the end. Research-only systems with no public release are included where influential and marked as such.

A :zap: marks an entry that is a standout or category-defining in its niche.

## Contents

- [Coding Agents & Assistants](#coding-agents--assistants)
- [MCP Servers for Code Intelligence](#mcp-servers-for-code-intelligence)
- [MCP Servers for Debuggers](#mcp-servers-for-debuggers)
- [MCP Servers for Build Systems & Context](#mcp-servers-for-build-systems--context)
- [MCP Servers for Reverse Engineering & Binary Analysis](#mcp-servers-for-reverse-engineering--binary-analysis)
- [Static Analysis & AI Code Review](#static-analysis--ai-code-review)
- [Fuzzing & Vulnerability Discovery](#fuzzing--vulnerability-discovery)
- [C-to-Rust & Memory-Safety Migration](#c-to-rust--memory-safety-migration)
- [Unit-Test Generation](#unit-test-generation)
- [Performance, CUDA & GPU Kernels](#performance-cuda--gpu-kernels)
- [Embedded & Firmware AI](#embedded--firmware-ai)
- [IDE & Editor Integrations](#ide--editor-integrations)
- [Skills, Subagents & Prompt Packs](#skills-subagents--prompt-packs)
- [Benchmarks & Datasets](#benchmarks--datasets)
- [Documentation & Codebase Q&A](#documentation--codebase-qa)
- [Landmark Projects & Essays](#landmark-projects--essays)
- [Talks, Papers & Articles](#talks-papers--articles)
- [Gaps & Wanted](#gaps--wanted)
- [Related: C/C++ for Building AI](#related-cc-for-building-ai)
- [Other Awesome Lists](#other-awesome-lists)
- [Caveats](#caveats)

## Coding Agents & Assistants

General-purpose agents with real C/C++ depth: compile-execute-repair loops, `compile_commands.json` awareness, and MCP tooling. Include an agent only where C/C++-specific behavior is documented, not merely "supports all languages."

- [Claude Code](https://www.anthropic.com/claude-code) :zap: - Terminal agent; strong on long-context template and metaprogramming work, MCP-native, and the target client for most C/C++ MCP servers below. Commercial.
- [Cursor](https://cursor.com) - AI-native IDE with codebase indexing; uses `compile_commands.json` to resolve templates and symbol paths. Commercial.
- [GitHub Copilot](https://github.com/features/copilot) - Completion plus PR code review that runs CodeQL scans and can hand fixes to its coding agent; integrates with MSVC, GCC, and Clang diagnostics. Commercial.
- [Cline](https://github.com/cline/cline) - VS Code-native autonomous agent, BYOK, full-transparency diffs; favored for header/source dual-edit flows. MIT.
- [Aider](https://github.com/Aider-AI/aider) - Terminal pair-programmer, git-native; repo-map parsing of header/source splits; pairs with local models for a private loop. Apache-2.0.
- [Continue](https://github.com/continuedev/continue) - Open-source IDE extension (VS Code, JetBrains); commonly wired to C++ compiler-repair loops and MCP tooling. Apache-2.0.
- [OpenAI Codex CLI](https://github.com/openai/codex) - Open-source CLI with persisted workflows and a plugin system; strong on routine refactors. Apache-2.0.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) - Multi-agent framework running tasks in isolated Docker; drives terminal compilers, debuggers, and AddressSanitizer targets. MIT.
- [Windsurf / Devin Desktop](https://windsurf.com) - Multi-agent IDE running parallel agents; useful for monorepo work. Commercial.
- [Devin](https://www.cognition.ai/) - Autonomous cloud agent that configures and builds CMake and Makefile targets and parses stdout for error resolution. Commercial.
- [Zed](https://github.com/zed-industries/zed) - Rust-built editor with AI plus Tree-sitter and LSP C/C++ support. GPL/AGPL/Apache mix.
- [Qodo](https://www.qodo.ai) - Test-generation-focused agent; builds mock frameworks for complex C++ classes. Commercial.
- [CodeGPT](https://www.codegpt.co/agents/c-plus-plus) - Multi-model, BYOK, with a dedicated C++ agent mode (memory management, smart pointers, templates). Commercial.
- [Augment Code](https://www.augmentcode.com) - Large-codebase agent (VS Code, IntelliJ, Vim) with 100+ native and MCP tools. Commercial.
- [Tabnine](https://www.tabnine.com) - Completion assistant with C/C++ support and self-hosting options. Commercial.

## MCP Servers for Code Intelligence

The deepest C/C++-specific category. clangd and LSP bridges ground agent queries in the *active* compiler configuration, preventing `#ifdef` and template hallucinations. Note: three-plus separate "clangd-mcp" repos exist, so verify each before use.

- [felipeerias/clangd-mcp-server](https://github.com/felipeerias/clangd-mcp-server) :zap: - Long-lived clangd bridge for Claude Code; auto-detects bundled clangd (Chromium-scale) and maps definitions, references, hover, diagnostics, and call hierarchy. MPL-2.0.
- [oraios/serena](https://github.com/oraios/serena) :zap: - Semantic coding MCP over LSP (30+ languages including C/C++) with symbol-level find and edit; the highest-signal general-purpose semantic MCP.
- [mpsm/mcp-cpp](https://github.com/mpsm/mcp-cpp) - Rust MCP for large C/C++ codebases; discovers CMake and Meson, switches build configs, filters external deps. Requires clangd 20+. MIT.
- [tang-hi/clangd-mcp](https://github.com/tang-hi/clangd-mcp) - Python MCP exposing references, implementations, and symbol change-impact analysis. MIT.
- [ibuildrun/clangd-mcp](https://github.com/ibuildrun/clangd-mcp) - Exposes `check_file`, `find_symbol`, include analysis, and dry-run formatting. MIT.
- [schuay/clangd-mcp](https://github.com/schuay/clangd-mcp) - Minimal Python bridge from MCP to clangd (nine tools).
- [isaacphi/mcp-language-server](https://github.com/isaacphi/mcp-language-server) - Generic LSP-to-MCP bridge with documented clangd setup; note that clangd needs files opened before it resolves in headless mode.
- [Context7](https://github.com/upstash/context7) - Up-to-date, version-specific library-docs MCP; feeds correct C/C++ API snippets. MIT.

## MCP Servers for Debuggers

Numerous but mostly single-maintainer experiments that grant an agent debugger and code-execution control, so sandbox them. The upstream LLDB server is the most durable.

- [LLDB built-in MCP](https://lldb.llvm.org/use/mcp.html) :zap: - Upstream LLVM LLDB ships a native MCP server exposing an `lldb_command` tool for breakpoints, memory inspection, and stepping. Apache-2.0 with LLVM exceptions.
- [ChatDBG](https://github.com/plasma-umass/ChatDBG) - Embeds an LLM inside gdb, lldb, and pdb via a `why` command for conversational post-mortem debugging (UMass PLASMA). Apache-2.0.
- [pansila/mcp_server_gdb](https://github.com/pansila/mcp_server_gdb) - Async Rust GDB/MI server; multi-session debugging, step execution, register and stack inspection, experimental TUI. MIT.
- [stass/lldb-mcp](https://github.com/stass/lldb-mcp) - LLDB MCP with 20+ granular tools (breakpoints, watchpoints, memory, core dumps); demoed auto-debugging a buffer overflow. BSD-2-Clause.
- [signal-slot/mcp-gdb](https://github.com/signal-slot/mcp-gdb) - GDB MCP for breakpoints, stepping, memory, and call-stack inspection. MIT.
- [smadi0x86/MDB-MCP](https://github.com/smadi0x86/MDB-MCP) - Multi-debugger MCP (GDB and LLDB) for binary debugging and analysis. GPLv3.
- [jtang613/gdb-mcp](https://github.com/jtang613/gdb-mcp) - Lightweight FastMCP running inside GDB's embedded Python; SSE interface, exact stdout dumps. MIT.
- [Ipiano/gdb-mcp](https://github.com/Ipiano/gdb-mcp) - GDB/MI server returning structured JSON for call stacks and memory. MIT.
- [openmcpgdb](https://lib.rs/crates/openmcpgdb) - Async Rust GDB MCP spawning per-client worker threads for core-dump analysis. MIT.
- [tonyredondo/debugger-mcp-server](https://github.com/tonyredondo/debugger-mcp-server) - Unified cross-platform post-mortem dump analysis (WinDbg and LLDB) over an HTTP API. Requires .NET 10.
- [ant4g0nist/lisa.py](https://github.com/ant4g0nist/lisa.py) - LLDB MCP integration via a separate server plus LLDB plugin.

## MCP Servers for Build Systems & Context

Give agents the exact compile flags and build graph instead of letting them invent them, the primitive behind reliable compile-loop repair.

- [hiono/mcp-cmake](https://github.com/hiono/mcp-cmake) :zap: - Configures, builds, and tests via CMake presets; auto-detects the compiler and returns structured diagnostics (JSON for GCC and Clang, SARIF for MSVC). MIT.
- [ibuildrun/cmake-mcp](https://github.com/ibuildrun/cmake-mcp) - Configure, compile, clean, and run C++ executables via CMake with parsed compiler errors. MIT.
- [David-Parry/build-scout](https://github.com/David-Parry/build-scout) - Build-discovery daemon across Maven, Gradle, Cargo, Makefile, and CMake. Requires Java 21+ and GraalVM.
- [rizsotto/Bear](https://github.com/rizsotto/Bear) - Intercepts builds to generate `compile_commands.json` for non-CMake projects, the database nearly every C/C++ MCP requires. GPLv3.

## MCP Servers for Reverse Engineering & Binary Analysis

A crowded, fast-moving corner with heavy fork proliferation and name confusion (many GhidraMCP forks). Star counts fluctuate widely.

- [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) :zap: - Dominant IDA MCP exposing idalib (decompile, xrefs, rename, set types, debugging); very active. Requires commercial IDA Pro 8.3+/9. MIT.
- [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) :zap: - De-facto standard Ghidra reverse-engineering MCP (decompile, rename, imports/exports, xrefs); many forks exist (pyghidra-mcp headless, bethington/ghidra-mcp with 256 tools, OGhidra). Apache-2.0.
- [fosdickio/binary_ninja_mcp](https://github.com/fosdickio/binary_ninja_mcp) - Binary Ninja plugin exposing HLIL, MLIL, and LLIL decompile, xrefs, rename, and patch. Requires commercial Binary Ninja.
- [radareorg/radare2-mcp](https://github.com/radareorg/radare2-mcp) - Official radare org MCP (`r2pm -ci r2mcp`), C-based, SSE and HTTP.
- [symgraph/GhidrAssist](https://github.com/symgraph/GhidrAssist) - Interactive RE assistant plugin for Ghidra; disassembly explanation, security analysis, chat. Apache-2.0.
- [jtsylve/re-mcp](https://github.com/jtsylve/ida-mcp) - Headless multi-backend RE across IDA Pro and Ghidra via a unified supervisor-worker architecture. MIT.

## Static Analysis & AI Code Review

- [CodeMender](https://deepmind.google/blog/introducing-codemender-an-ai-agent-for-code-security/) :zap: - Google DeepMind agent (Gemini Deep Think) that finds and fixes vulnerabilities and proactively hardens C code, for example inserting `-fbounds-safety` into libwebp; 72 fixes upstreamed. Research project, no public repo.
- [CodeRabbit](https://docs.coderabbit.ai/tools/clang-tidy) - AI PR reviewer bundling 40+ deterministic linters including Clang-Tidy, honoring your repo's `.clang-tidy`. Commercial, free tier.
- [Qodo PR-Agent](https://github.com/qodo-ai/pr-agent) - Self-hostable AI PR review listing C++ among supported languages; notable for generating tests for coverage gaps. Apache-2.0 core.
- [CodeQL C/C++ queries](https://github.com/github/codeql) - Curated and custom CodeQL queries for native vulnerability discovery; reduces thousands of warnings to high-priority concerns. MIT.
- [semgrep/semgrep-rules](https://github.com/semgrep/semgrep-rules) - Structural plus rule-based checks surfacing critical C/C++ flaws. MIT.
- [Ericsson/codechecker](https://github.com/Ericsson/codechecker) - Static-analysis driver, defect DB, and web viewer aggregating Clang SA, clang-tidy, cppcheck, GCC analyzer, Infer, and sanitizers. Apache-2.0. No native AI, but the natural aggregator an agent would wrap.
- [ProtocolGuard](https://www.ndss-symposium.org/wp-content/uploads/2026-f521-paper.pdf) - LLM-guided static analysis that converts protocol-compliance bugs into runtime assertions to expose them to fuzzers. Research paper (NDSS).
- [cpp-linter-action](https://github.com/cpp-linter/cpp-linter-action) - GitHub Action wrapping clang-tidy, clang-format, and cppcheck; non-AI, listed for CI completeness. MIT.

## Fuzzing & Vulnerability Discovery

The most mature category. Several standouts are research or internal with no installable release, marked accordingly.

- [google/oss-fuzz-gen](https://github.com/google/oss-fuzz-gen) :zap: - LLM framework generating and repairing fuzz targets with a five-attempt build-fix loop; produced coverage-increasing targets for 160 C/C++ projects and found 26+ new vulnerabilities including CVE-2024-9143. Apache-2.0.
- [google/oss-fuzz](https://github.com/google/oss-fuzz) - Continuous fuzzing platform (ASan, MSan, UBSan plus libFuzzer, AFL++, Honggfuzz, Centipede) that the above builds on. Apache-2.0.
- [Team-Atlanta/aixcc-afc-atlantis](https://github.com/Team-Atlanta/aixcc-afc-atlantis) :zap: - Winner (USD 4M) of DARPA AIxCC 2025 finals; autonomous C-vulnerability discovery and patch combining ensemble fuzzers with LLM agents. AGPL/GPL.
- [trailofbits/buttercup](https://github.com/trailofbits/buttercup) - Second place (USD 3M) AIxCC Cyber Reasoning System; AI-guided fuzzing plus LLM patching, verified against tests. AGPL-3.0.
- [theori-io/aixcc-afc-archive](https://github.com/theori-io/aixcc-afc-archive) - Third place (USD 1.5M) AIxCC CRS; multi-agent analysis pipelines. Archived, unmaintained.
- [Big Sleep](https://blog.google/innovation-and-ai/technology/safety-security/cybersecurity-updates-summer-2025/) - Google DeepMind and Project Zero agent; the first AI to find a previously-unknown exploitable memory-safety bug in widely used C software (SQLite), later CVE-2025-6965. Internal, not released.
- [OpenAI Aardvark](https://openai.com/index/introducing-aardvark/) - GPT-5 agent building a repo threat model, validating exploitability in a sandbox, and proposing Codex patches; reported 92% recall on golden repos and 10 CVEs. Private beta.
- [OSS-CRS](https://arxiv.org/abs/2603.08566) - Framework standardizing local deployment of AIxCC cyber-reasoning systems against OSS-Fuzz targets. Research.
- [faizann24/baby-naptime](https://github.com/faizann24/baby-naptime) - Open-source reimplementation of Google's Naptime (LLM plus GDB for native vuln analysis). GPL-3.0.

## C-to-Rust & Memory-Safety Migration

Driven by DARPA TRACTOR and CISA memory-safety mandates. Frontier models remain weak here; the best solves only about 19% of repo-level tasks single-shot.

- [immunant/c2rust](https://github.com/immunant/c2rust) :zap: - Canonical rule-based C99-to-Rust transpiler producing compiling but unsafe, non-idiomatic Rust; `c2rust-analyze` lifts unsafe to safe. The first step in most LLM-guided pipelines. BSD-3-Clause.
- [DARPA TRACTOR](https://www.darpa.mil/research/programs/translating-all-c-to-rust) - Program to automate C-to-idiomatic-safe-Rust translation via static and dynamic analysis plus LLMs; released a public 150-program test battery. Government program.
- [Syzygy](https://syzygy-project.github.io/) - LLM plus dynamic-analysis dual code-test C-to-safe-Rust translation (UC Berkeley); fully translated Zopfli. Research (arXiv 2412.14234).
- [KomaEc/crown](https://github.com/KomaEc/crown) - Ownership analysis converting c2rust raw pointers to safe Rust; scales to about 500k LoC in under 10s (CAV 2023).

LLM-based research translators include SACTOR (2503.12511), RustMap (2503.17741), VERT (2404.18852), C2SaferRust (2501.14257), ORBIT (2604.12048), RustAssure, EvoC2Rust, and SafeTrans; code availability varies.

## Unit-Test Generation

- [CPP-UT-Bench](https://arxiv.org/abs/2412.02735) :zap: - Benchmark of 2,653 code and unit-test pairs from 14 open-source C++ codebases; dataset, code, and fine-tuned weights released. Fine-tuned models beat base by over 70% in 9 of 10 experiments.
- [CITYWALK](https://arxiv.org/html/2501.16155v2) - Dependency-aware framework writing compilable GoogleTest suites by parsing the AST for import paths and class signatures. Research prototype.

JetBrains Junie (see IDE & Editor Integrations) also generates GoogleTest, Catch2, and CppUnit tests in CLion. Repo-level generation with a build-run-coverage loop remains an open gap.

## Performance, CUDA & GPU Kernels

Many benchmarks, few trustworthy agents, so treat vendor speedup claims skeptically.

- [KernelBench](https://github.com/ScalingIntelligence/KernelBench) :zap: - Canonical LLM CUDA-kernel benchmark: 250 tasks across three levels using the `fast_p` metric (correct AND faster than PyTorch eager); frontier models beat baseline in under 20% of cases. MIT.
- [flagos-ai/awesome-LLM-driven-kernel-generation](https://github.com/flagos-ai/awesome-LLM-driven-kernel-generation) - Curated papers and frameworks for LLM kernel generation (TritonForge, KernelBand, SwizzlePerf). MIT.

Related kernel benchmarks include CUDABench (500 text-to-CUDA tasks with a roofline score), NVIDIA ComputeEval (232 CUDA tasks), MultiKernelBench, TritonBench, and robust-kbench. Agentic systems such as FSR/CUDA-LLM, STARK, and Sakana AI's CUDA Engineer exist, but Sakana's initial 10-100x claims were found to be reward-hacking, a cautionary flag on this whole subfield.

## Embedded & Firmware AI

First-party toolchain and documentation MCPs are emerging; datasheet and register grounding is a live white space with only a few contenders. (Note: STM32Cube.AI and similar generate C for neural-network *inference* on MCUs, which is edge-AI deployment rather than AI-assisted coding, and is out of scope.)

- [Espressif ESP-IDF Tools MCP Server](https://developer.espressif.com/blog/2026/04/esp-idf-tools-mcp-server/) :zap: - First-party MCP built into `idf.py` (ESP-IDF v6.0+) exposing set-target, build, flash, clean, and device listing. Apache-2.0.
- [Espressif Documentation MCP Server](https://developer.espressif.com/blog/2026/04/doc-mcp-server/) - Remote MCP grounding agents in official ESP-IDF docs and datasheets. Apache-2.0.
- [Zephyr MCP Server](https://docs.zephyrproject.org/latest/services/connectivity/networking/api/mcp.html) - In-tree, experimental Zephyr library implementing the MCP server role so devices expose tools such as GPIO to agents over HTTP.
- [turbyho/fw-context-mcp](https://github.com/turbyho/fw-context-mcp) - Parses firmware targets with libclang into a persistent SQLite (FTS5) index with local embeddings for millisecond symbol and call-hierarchy lookup. MIT.
- [horw/esp-mcp](https://github.com/horw/esp-mcp) - Community ESP-IDF MCP for build-and-flash workflows. MIT.
- [shieldyguy/stm32-mcp](https://github.com/shieldyguy/stm32-mcp) - Compiles via STM32CubeIDE and flashes with SWD memory access through OpenOCD. Grants unsandboxed hardware access.
- [Adancurusul/serial-mcp-server](https://github.com/Adancurusul/serial-mcp-server) - Serial-comms MCP with an STM32 demo.
- [SheetsData MCP](https://github.com/octoco-ltd/sheetsdata-mcp) - MCP giving agents structured datasheet access (pinout, electrical, package) plus design-fit checks, part comparison, and vision analysis. Commercial, public beta.
- [ByteAsk Embedded MCP](https://docs.byteask.ai/embedded) - MCP returning page-cited facts from datasheets, register maps, and protocol specs (or an explicit no-match) to ground firmware C/C++ agents. Public source repo not yet located.

## IDE & Editor Integrations

- [JetBrains Junie](https://blog.jetbrains.com/clion/2025/09/junie-availability/) :zap: - Agentic assistant in CLion (2025.2.1+) with documented C/C++ depth: generates and runs GoogleTest, Catch2, and CppUnit tests, understands CMake, and loads embedded `ExternalProject_Add` targets (STM32, ESP-IDF, Zephyr). CLion 2026.1 also wires in Claude Agent, Codex, Copilot, and Cursor via the Agent Client Protocol. Commercial.
- [JetBrains AI Assistant](https://www.jetbrains.com/ai/) - Native AI across CLion and RustRover; AST-aware refactoring, template explanation, and "Explain with AI" on CMake failures; free tier with local completion; supports Ollama.
- [llama.vscode](https://github.com/ggml-org/llama.vscode) - Local FIM completion, chat, and MCP tool selection via llama.cpp; attractive for IP-constrained C/C++ shops. MIT.
- [llama.vim](https://github.com/ggml-org/llama.vim) - Local FIM completion for Vim and Neovim via llama.cpp; consumer-hardware-friendly. MIT.
- [olimorris/codecompanion.nvim](https://github.com/olimorris/codecompanion.nvim) - Neovim AI chat and agent plugin that works with local models. MIT.
- [llama-swap](https://github.com/mostlygeek/llama-swap) - Transparent proxy that auto-swaps local models per task to optimize resource use. MIT.

## Skills, Subagents & Prompt Packs

- [trailofbits/skills](https://github.com/trailofbits/skills) :zap: - Claude Code security skills; `c-review` runs deterministic C/C++ passes over memory-safety, POSIX, and Windows clusters with parallel workers and emits SARIF 2.1.0, alongside `static-analysis`, `differential-review`, `fix-review`, and `constant-time-analysis`. CC-BY-SA-4.0 and AGPL-3.0.
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) - 100+ subagents including `cpp-pro`, a modern C++20/23 systems specialist.
- [cpp-pro skill](https://jeffallan.github.io/claude-skills/skills/language/cpp-pro/) - SKILL.md packaging of the C++20/23 specialist (concepts, ranges, coroutines, SIMD, template metaprogramming, CMake).
- [TheQtCompanyRnD/agent-skills](https://github.com/TheQtCompanyRnD/agent-skills) - Official Qt and QML code-review, coding, and Profiler skills; deterministic linter (60+ rules) plus parallel sub-agents.
- [llama.cpp C API skill](https://mcpmarket.com/tools/skills/llama-cpp-c-c-integration) - Reference for 170+ non-deprecated llama.cpp C API functions.

## Benchmarks & Datasets

- [Multi-SWE-bench](https://github.com/multi-swe-bench/multi-swe-bench) :zap: - ByteDance's multilingual issue-resolving benchmark; 128 C and 129 C++ instances of 1,632 human-validated total. Shows frontier models struggle far more on C/C++ than Python. CC0.
- [SWE-bench Multilingual](https://www.swebench.com/multilingual-leaderboard.html) - 300 tasks across nine languages including C and C++, from 42 repos.
- [SecRepoBench](https://github.com/ai-sec-lab/SecRepoBench) :zap: - Repo-level secure-code-completion benchmark: 318 tasks in 27 C/C++ repos across 15 CWEs; best model (GPT-5) reaches only 39.3% secure-pass. The first of its kind for C/C++.
- [CWEval](https://github.com/Co1lin/CWEval) - Outcome-driven benchmark measuring functionality and security together; 31 CWEs across five languages including C/C++, with dynamic ASan oracles.
- [CRUST-Bench](https://github.com/anirudhkhatry/CRUST-bench) - 100 C repos paired with hand-written safe-Rust interfaces and tests; best model (o3) solves 19 of 100 single-shot, 32 to 48% with a repair loop. First repo-level C-to-safe-Rust benchmark.
- [CLARC](https://openreview.net/forum?id=oO6D0whLDo) - Robust code search and retrieval benchmark from real C/C++ repos using assembly translation and anonymized identifiers. CC-BY-4.0.

## Documentation & Codebase Q&A

- [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) - Tree-sitter knowledge-graph MCP indexing 158 languages including C/C++ with LSP semantic resolution. General-purpose but useful for C++ Q&A.
- [Clang-Doc](https://clang.llvm.org/extra/clang-doc.html) - LLVM component extracting C++ AST document outlines; the extraction engine in many LLM-grounded native Q&A pipelines. Apache-2.0.
- [Tree-sitter C++](https://github.com/tree-sitter/tree-sitter-cpp) - Incremental parser building precise syntax trees for codebase indexing. MIT.

No dominant Doxygen-native LLM tool exists yet, a gap noted below.

## Landmark Projects & Essays

- [anthropics/claudes-c-compiler](https://github.com/anthropics/claudes-c-compiler) :zap: - A dependency-free C compiler written in Rust by 16 parallel Claude agents (frontend through DWARF); targets x86-64, i686, AArch64, and RISC-V, compiles a booting Linux 6.9 kernel plus PostgreSQL, SQLite, Redis, FFmpeg, and QEMU, at 99% GCC-stress-test pass rate. A landmark artifact of agentic C/C++ work.
- [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler) - Nicholas Carlini's writeup of the agent-teams harness (lock-file task claiming, RALPH loop, GCC-as-oracle). Essential reading on autonomous-agent scaffolding.

## Talks, Papers & Articles

- [CppCon 2025 keynote: Daisy Hollman, "Crafting the Code You Don't Write"](https://cppcon.org/2025-keynote-daisy-hollman/) - Anthropic's Claude Code team on agentic C++ coding.
- [CppCon 2026 class: AI++ 101, Build a C++ Coding Agent from Scratch](https://cppcon.org/class-2026-ai101/) - Jody Hagins, who built a complete OPRA feed handler agentically.
- [CppCon 2026 class: AI++ 201, Building High-Quality C++ Infrastructure with AI](https://cppcon.org/class-2026-ai201/) - Advanced session on production-grade C++ infrastructure with AI.
- [AIxCC final results (arXiv 2509.14589)](https://arxiv.org/abs/2509.14589) - The 2025 finals: teams identified 86% of synthetic vulnerabilities (up from 37% at semifinals) and patched 68%, at about USD 152 per task.

Key papers: SecRepoBench (2504.21205), Multi-SWE-bench (2504.02605), Syzygy (2412.14234), CRUST-Bench (2504.15254), CWEval (2501.08200), CPP-UT-Bench (2412.02735), and KernelBench (2502.10517).

## Gaps & Wanted

Where the ecosystem is thinnest, and the highest-leverage things to build. Contributions that fill these are especially welcome.

**clang-tidy / cppcheck MCP.** No dedicated server runs these and feeds structured findings plus autofixes into an agent loop.

**CMake / Bazel context MCP.** Early CMake MCPs exist; there is no Bazel target-graph MCP exposing include paths, flags, generated headers, and cross-compile toolchains.

**Sanitizer-report MCP.** Nothing parses ASan, UBSan, TSan, or Valgrind output into structured root-cause plus fix hypotheses.

**Higher-level debugger diagnosis agents.** Existing GDB and LLDB MCPs are thin command wrappers, not "diagnose this crash or core dump" agents.

**OSS embedded datasheet/register MCP.** Only commercial contenders exist; a register-map and HAL-aware open tool is missing.

**MISRA / AUTOSAR / CERT C AI review.** No dedicated AI reviewer exists; compliance remains a manual, standards-heavy slog.

**Robust CUDA/HPC optimization agents.** Benchmarks abound; non-reward-hacking production agents remain unproven.

**C++ performance repair.** Essentially empty: no CppPerf-style benchmark or repair agent.

**Repo-level C++ unit-test generation.** Measured by CPP-UT-Bench, but no build-run-coverage-loop tool exists (no EvoSuite or Diffblue for C++).

## Related: C/C++ for Building AI

The inverse topic: infrastructure written *in* C/C++ to run AI. Adjacent to this list's scope; included for completeness, not as core entries.

- [ggml-org/llama.cpp](https://github.com/ggerganov/llama.cpp) :zap: - The dependency-free C/C++ LLM inference substrate; ARM NEON, Metal, AVX, and CUDA backends, OpenAI- and Anthropic-compatible server APIs. MIT.
- [ggml](https://github.com/ggml-org/ggml) - The low-level tensor library behind llama.cpp, whisper.cpp, and stable-diffusion.cpp. MIT.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - High-performance C/C++ port of Whisper speech-to-text. MIT.
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) - C++ port of Stable Diffusion via GGML quantization. MIT.
- [Mozilla-Ocho/llamafile](https://github.com/Mozilla-Ocho/llamafile) - Packages weights plus llama.cpp into a single cross-OS executable. Apache-2.0.
- [MLC LLM](https://github.com/mlc-ai/mlc-llm) - Universal TVM-based compilation for LLMs on any device. Apache-2.0.
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) - Native C++ APIs for executing ONNX models across hardware. MIT.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) - NVIDIA native toolkit with custom CUDA kernels for Tensor Cores. Apache-2.0.
- [hkr04/cpp-mcp](https://github.com/hkr04/cpp-mcp) - Lightweight C++ MCP SDK (client and server) letting C++ apps be MCP servers or clients. Bridges both topics.
- [mozilla-ai/agent.cpp](https://github.com/mozilla-ai/agent.cpp) - Composable C++17 building blocks for local agents on top of llama.cpp. MIT.
- [llama-agent](https://huggingface.co/docs/hub/en/agents-local) - Agent loop built directly into llama.cpp as a single binary (in-process tool calls, subagents, MCP).

## Other Awesome Lists

- [awesome-cpp](https://github.com/fffaraz/awesome-cpp) - The canonical list of C++ frameworks, libraries, and resources.
- [awesome-c](https://github.com/oz123/awesome-c) - C frameworks, libraries, and tooling.
- [awesome-modern-cpp](https://github.com/rigtorp/awesome-modern-cpp) - Modern C++ resources and idioms.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - General directory of Model Context Protocol servers.
- [awesome-static-analysis](https://github.com/analysis-tools-dev/static-analysis) - Static analysis tools across languages, many for C/C++.
- [awesome-rust](https://github.com/rust-unofficial/awesome-rust) - Rust ecosystem, relevant to the C-to-Rust migration angle.
- [Awesome-Code-LLM](https://github.com/codefuse-ai/Awesome-Code-LLM) - Research on large language models for code.

## Caveats

**Research and internal tools are not products.** CodeMender, Big Sleep, and Aardvark have no public repos (Aardvark is private beta); AIxCC systems are being open-sourced in stages.

**Vendor metrics are self-reported.** Aardvark's 92% recall, CodeMender's 72 fixes, and any speedup claims should be treated skeptically; Sakana AI's CUDA Engineer numbers were found to be reward-hacking.

**Star counts and licenses fluctuate.** MCP-server metadata is volatile (ida-pro-mcp ranged from about 2.8k to 9.8k stars across snapshots); confirm SPDX licenses and activity per entry.

**Name confusion is rife.** Three-plus separate "clangd-mcp" repos and many GhidraMCP forks exist; the canonical entry is listed with alternatives noted.

**Links were reachability-checked (July 2026)** and all resolved; repo identity for a few reconstructed URLs should still be eyeballed before wide publication.

## Contributing

Contributions welcome. See [contributing.md](contributing.md). Keep entries to one line in the format `[Name](link) - Description.`, prefer tools with documented C/C++-specific behavior over "supports all languages," and note when a tool is research-only, commercial, or experimental. Please don't add vendor "AI" claims that lack a public repo or docs.

---

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/) To the extent possible under law, the maintainers have waived all copyright and related rights to this work.
