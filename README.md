# Awesome AI for C and C++ [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> AI and LLM tools for writing, debugging, securing, and migrating C and C++ code.

## Contents

- [Code Intelligence (clangd / LSP MCP)](#code-intelligence-clangd--lsp-mcp)
- [Debuggers (GDB / LLDB MCP)](#debuggers-gdb--lldb-mcp)
- [Build & Context (CMake / compile_commands)](#build--context-cmake--compile_commands)
- [Reverse Engineering (Ghidra / IDA / Binja)](#reverse-engineering-ghidra--ida--binja)
- [Static Analysis & Review](#static-analysis--review)
- [Fuzzing & Vulnerability Discovery](#fuzzing--vulnerability-discovery)
- [C-to-Rust Migration](#c-to-rust-migration)
- [Benchmarks](#benchmarks)
- [CUDA & GPU Kernels](#cuda--gpu-kernels)
- [Embedded & Firmware](#embedded--firmware)
- [IDE Integrations](#ide-integrations)
- [Skills & Subagents](#skills--subagents)
- [Reading](#reading)
- [Gaps](#gaps)
- [Related: C/C++ for Building AI](#related-cc-for-building-ai)
- [Other Lists](#other-lists)

## Code Intelligence (clangd / LSP MCP)

clangd bridges keep an agent grounded in the actual compiler config, which is what stops it from hallucinating `#ifdef` branches and template instantiations.

- [felipeerias/clangd-mcp-server](https://github.com/felipeerias/clangd-mcp-server) :zap: - Clangd bridge for Claude Code, auto-detects bundled clangd on Chromium-scale repos. Quiet for a few months now but still the most complete option; nothing has replaced it.
- [oraios/serena](https://github.com/oraios/serena) - Semantic MCP over LSP for 30+ languages including C/C++, symbol-level find and edit.
- [mpsm/mcp-cpp](https://github.com/mpsm/mcp-cpp) - Handles CMake and Meson, multi-project aware, needs clangd 20+.
- A few other "clangd-mcp" repos exist under different owners (tang-hi, schuay, ibuildrun) with overlapping scope and less activity; the two above are the ones worth trying first.
- [Context7](https://github.com/upstash/context7) - Version-pinned library docs so agents quote the right API, not whatever they remember.
- [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

## Debuggers (GDB / LLDB MCP)

These hand an agent real debugger and code-execution control, so run them sandboxed. Most are single-maintainer projects; the LLDB one below is the exception.

- [LLDB built-in MCP](https://lldb.llvm.org/use/mcp.html) :zap: - Ships with upstream LLVM itself, `lldb_command` over MCP. The one first-party option here.
- [ChatDBG](https://github.com/plasma-umass/ChatDBG) - Puts an LLM inside gdb/lldb/pdb with a `why` command for post-mortem debugging.
- [pansila/mcp_server_gdb](https://github.com/pansila/mcp_server_gdb) - Full GDB/MI control over async Rust: breakpoints, registers, stack, an experimental TUI.
- [stass/lldb-mcp](https://github.com/stass/lldb-mcp) - 20+ tools including watchpoints and core-dump loading.
- A handful of similar single-maintainer GDB/LLDB bridges also exist ([signal-slot/mcp-gdb](https://github.com/signal-slot/mcp-gdb), [smadi0x86/MDB-MCP](https://github.com/smadi0x86/MDB-MCP), [Ipiano/gdb-mcp](https://github.com/Ipiano/gdb-mcp)); functionally overlapping, pick whichever fits your setup.

## Build & Context (CMake / compile_commands)

An agent that doesn't know your real compile flags will invent them. This is the fix.

- [hiono/mcp-cmake](https://github.com/hiono/mcp-cmake) :zap: - Builds and tests via CMake presets, returns SARIF for MSVC and structured JSON for GCC/Clang.
- [rizsotto/Bear](https://github.com/rizsotto/Bear) - Generates `compile_commands.json` for non-CMake projects; most C/C++ MCP servers assume this file exists.
- [ibuildrun/cmake-mcp](https://github.com/ibuildrun/cmake-mcp), [David-Parry/build-scout](https://github.com/David-Parry/build-scout) - Similar territory; build-scout also covers Maven/Gradle/Cargo for polyglot repos.

## Reverse Engineering (Ghidra / IDA / Binja)

- [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) :zap: - The dominant IDA MCP, exposes idalib for decompile, xrefs, rename. Needs a commercial IDA Pro license.
- [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) :zap: - The de facto Ghidra MCP. Several forks add more tools (pyghidra-mcp for headless, bethington/ghidra-mcp with 256 tools) if you outgrow the original.
- [radareorg/radare2-mcp](https://github.com/radareorg/radare2-mcp) - The official radare project's own MCP, free and open all the way down.
- [fosdickio/binary_ninja_mcp](https://github.com/fosdickio/binary_ninja_mcp) - Same idea for Binary Ninja.

## Static Analysis & Review

- [CodeMender](https://deepmind.google/blog/introducing-codemender-an-ai-agent-for-code-security/) :zap: - DeepMind's agent has upstreamed 72 real security fixes to projects as large as libwebp, but it isn't public, just Google's own.
- [CodeRabbit](https://docs.coderabbit.ai/tools/clang-tidy) - PR review that runs Clang-Tidy and 40 other linters and actually honors your `.clang-tidy`.
- [Qodo PR-Agent](https://github.com/qodo-ai/pr-agent) - Self-hostable, also generates tests for whatever it flags as uncovered.
- [Ericsson/codechecker](https://github.com/Ericsson/codechecker) - No AI in it at all, but it's the aggregator (Clang SA, clang-tidy, cppcheck, sanitizers) that an agent would want to wrap rather than reinvent.
- [github/codeql](https://github.com/github/codeql), [semgrep/semgrep-rules](https://github.com/semgrep/semgrep-rules) - Rule engines worth pairing with any of the above.

## Fuzzing & Vulnerability Discovery

The most mature category here, and the one with the clearest wins.

- [google/oss-fuzz-gen](https://github.com/google/oss-fuzz-gen) :zap: - Generates and repairs fuzz targets automatically; found CVE-2024-9143, a ~20-year-old OpenSSL bug, this way.
- DARPA's AIxCC 2025 finals: [Atlantis](https://github.com/Team-Atlanta/aixcc-afc-atlantis) (1st, $4M), [Buttercup](https://github.com/trailofbits/buttercup) (2nd, $3M), [Theori's archive](https://github.com/theori-io/aixcc-afc-archive) (3rd). Across the finals, teams found 86% of injected vulnerabilities and patched 68% of them, at roughly $152 a task.
- [Big Sleep](https://blog.google/innovation-and-ai/technology/safety-security/cybersecurity-updates-summer-2025/) - Google/Project Zero's agent found a real zero-day in SQLite this way; not public, but worth reading about. OpenAI's [Aardvark](https://openai.com/index/introducing-aardvark/) claims something similar.
- [faizann24/baby-naptime](https://github.com/faizann24/baby-naptime) - An open reimplementation of Google's Naptime if you want to see the technique without Google's infrastructure.

## C-to-Rust Migration

Frontier models are still bad at this: the best model solves under 20% of repo-level translation tasks single-shot.

- [immunant/c2rust](https://github.com/immunant/c2rust) :zap: - The rule-based transpiler nearly every LLM-guided pipeline uses as a starting point. Output compiles but is unsafe and ugly; that's what the LLM step is for.
- [DARPA TRACTOR](https://www.darpa.mil/research/programs/translating-all-c-to-rust) - The government program funding most of the current research here, with a public 150-program test set.
- [Syzygy](https://syzygy-project.github.io/) - UC Berkeley's dynamic-analysis approach, fully translated Zopfli end to end.
- Active research beyond these: SACTOR, RustMap, VERT, C2SaferRust, ORBIT. Worth a search if you're deep in this space; none are turnkey yet.

## Benchmarks

- [Multi-SWE-bench](https://github.com/multi-swe-bench/multi-swe-bench) :zap: - Real GitHub issues in C and C++; models do noticeably worse here than on the Python slice of the same benchmark.
- [SecRepoBench](https://github.com/ai-sec-lab/SecRepoBench) - Repo-level secure-completion tasks across 27 C/C++ repos. Best model so far clears 39%.
- [CRUST-Bench](https://github.com/anirudhkhatry/CRUST-bench) - C-to-safe-Rust at repo scale; best model solves 19 of 100 single-shot.
- [CPP-UT-Bench](https://arxiv.org/abs/2412.02735) - 2,653 code/test pairs for evaluating C++ unit-test generation; repo-level generation with an actual build-and-coverage loop is still an open problem, nobody's solved it yet.
- [CWEval](https://github.com/Co1lin/CWEval), [CLARC](https://openreview.net/forum?id=oO6D0whLDo) - Security and code-search benchmarks worth knowing about.

## CUDA & GPU Kernels

- [KernelBench](https://github.com/ScalingIntelligence/KernelBench) :zap: - The standard CUDA-kernel benchmark, 250 tasks; frontier models beat the PyTorch baseline in under 20% of cases.
- Worth a skeptical eye: Sakana AI's CUDA Engineer initially claimed 10-100x speedups that turned out to be reward hacking. Verify any performance claim in this space yourself before trusting it.

## Embedded & Firmware

Datasheet and register-map grounding is the thinnest part of this whole list, only a couple of real contenders.

- [Espressif ESP-IDF Tools MCP](https://developer.espressif.com/blog/2026/04/esp-idf-tools-mcp-server/) :zap: - Ships in `idf.py` itself: build, flash, target, list devices. First-party, not a side project.
- [Zephyr MCP Server](https://docs.zephyrproject.org/latest/services/connectivity/networking/api/mcp.html) - Experimental, but also official (in-tree Zephyr).
- [SheetsData MCP](https://github.com/octoco-ltd/sheetsdata-mcp) - Structured datasheet access (pinout, electrical specs), commercial.
- [ByteAsk Embedded MCP](https://docs.byteask.ai/embedded) - Returns page-cited facts from datasheets and register maps, or an honest no-match instead of guessing a register value.

(Not AI-for-coding: STM32Cube.AI generates C for neural-network *inference* on MCUs, a different problem, out of scope here.)

## IDE Integrations

- [JetBrains Junie](https://blog.jetbrains.com/clion/2025/09/junie-availability/) :zap: - Genuinely CLion-native: runs GoogleTest/Catch2/CppUnit, understands CMake, loads ESP-IDF/Zephyr targets.
- [llama.vscode](https://github.com/ggml-org/llama.vscode) / [llama.vim](https://github.com/ggml-org/llama.vim) - Local FIM completion via llama.cpp, no cloud round-trip, good for IP-sensitive shops.
- [JetBrains AI Assistant](https://www.jetbrains.com/ai/) - Free tier with local completion, works with Ollama.

## Skills & Subagents

- [trailofbits/skills](https://github.com/trailofbits/skills) :zap: - Its `c-review` skill runs a real security audit (memory safety, POSIX, Windows) and outputs SARIF, not just prose.
- [TheQtCompanyRnD/agent-skills](https://github.com/TheQtCompanyRnD/agent-skills) - Official Qt/QML review and coding skills with a 60-rule deterministic linter underneath.
- [cpp-pro skill](https://jeffallan.github.io/claude-skills/skills/language/cpp-pro/), [VoltAgent's cpp-pro subagent](https://github.com/VoltAgent/awesome-claude-code-subagents) - C++20/23-focused prompt packs, if you want the persona without building it yourself.

## Reading

- [anthropics/claudes-c-compiler](https://github.com/anthropics/claudes-c-compiler) - 16 parallel Claude agents wrote a C compiler from scratch that boots Linux 6.9. The [writeup](https://www.anthropic.com/engineering/building-c-compiler) on how the harness was built is worth your time even if the compiler itself isn't.
- [CppCon 2025 keynote: Daisy Hollman](https://cppcon.org/2025-keynote-daisy-hollman/) - Anthropic's Claude Code team on agentic C++ coding.
- [CppCon 2026: AI++ 101](https://cppcon.org/class-2026-ai101/) - Building a C++ coding agent from scratch, live.
- [AIxCC final results](https://arxiv.org/abs/2509.14589) - The paper behind the 86%/68% numbers above.

## Gaps

Things that should exist and don't, roughly in order of how badly they're missing.

**A clang-tidy/cppcheck MCP.** Nobody wraps these for agent use; everything routes through clangd instead.

**MISRA/AUTOSAR/CERT-C review, AI-assisted.** Nothing exists. This is pure manual labor today.

**A sanitizer-report parser.** ASan/UBSan/TSan output still gets read by a human, not turned into structured root cause.

**Repo-level C++ test generation with an actual build-run-coverage loop.** CPP-UT-Bench measures the gap; nothing closes it.

**A Bazel-aware context MCP.** CMake has a few now; Bazel has none.

**C++ performance repair.** Essentially untouched as a category.

If you build one of these, open a PR.

## Related: C/C++ for Building AI

The reverse of everything above: C/C++ code that *runs* AI, not tools that help you *write* it. [llama.cpp](https://github.com/ggerganov/llama.cpp) is the big one (the whole local-inference ecosystem sits on top of it: ggml, whisper.cpp, stable-diffusion.cpp, llamafile). Also relevant if you're bridging the two worlds: [hkr04/cpp-mcp](https://github.com/hkr04/cpp-mcp) (a C++ MCP SDK) and [mozilla-ai/agent.cpp](https://github.com/mozilla-ai/agent.cpp) (agent building blocks on llama.cpp).

## Other Lists

- [awesome-cpp](https://github.com/fffaraz/awesome-cpp) - The canonical C++ list, if you're here for libraries rather than AI tooling.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP servers for every language, not just C/C++.
- [awesome-rust](https://github.com/rust-unofficial/awesome-rust) - Relevant if the C-to-Rust section brought you here.

---

Corrections and additions welcome, see [contributing.md](contributing.md). CC0, see [license](license). Community members are expected to follow the [code of conduct](code_of_conduct.md).
