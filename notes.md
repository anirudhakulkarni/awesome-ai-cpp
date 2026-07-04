# AI tools for C/C++ (working notes)

Running list of AI / LLM / agent tools that actually deal with C and C++.
Keeping this for myself for now, rough and unsorted. Might clean it up later.

## agents
- claude code - strongest on long template / metaprogramming stuff so far. mcp native.
- cursor - indexes the repo, uses compile_commands.json to resolve templates
- copilot - completion + PR review (runs codeql)
- cline, aider, continue - all handle c++ fine, aider is git-native
- codex cli, openhands, windsurf, devin
- zed, qodo, tabnine, codegpt, augment

## clangd / mcp code intel
- felipeerias/clangd-mcp-server - bridges clangd to claude code, auto-detects bundled clangd (chromium scale). MPL2
- oraios/serena - semantic mcp, 30+ langs, symbol-level edits
- mpsm/mcp-cpp - rust, cmake + meson, needs clangd 20+  (confirmed: clangd 20+)
- tang-hi/clangd-mcp, ibuildrun/clangd-mcp, schuay/clangd-mcp  // 3 diff repos same name, annoying
- isaacphi/mcp-language-server - generic LSP bridge
- context7 - version-specific lib docs

## debugger mcps
- lldb built-in (llvm upstream) - native mcp, most durable one
- chatdbg (umass plasma) - llm inside gdb/lldb, `why` command
- pansila/mcp_server_gdb - rust, gdb/mi, multi-session
- stass/lldb-mcp - 20+ tools, watchpoints
- signal-slot/mcp-gdb, smadi0x86/MDB-MCP, jtang613/gdb-mcp, Ipiano/gdb-mcp
- openmcpgdb, tonyredondo/debugger-mcp-server (windbg+lldb), lisa.py
// all single maintainer, sandbox these

## fuzzing / vuln discovery
- google/oss-fuzz-gen - llm fuzz-target gen, 160 c/c++ projects, found CVE-2024-9143 (openssl, ~20yr old)
- oss-fuzz - the platform underneath
- AIxCC 2025 finals: atlantis (1st, team atlanta, $4M), buttercup (2nd, ToB), theori (3rd). 86% found / 68% patched, ~$152/task
- big sleep (google) - first ai-found real 0day, sqlite CVE-2025-6965. internal, no repo
- aardvark (openai) - gpt5 security agent, private beta, 92% recall (their number)
- baby-naptime - oss naptime clone

## static analysis / review
- codemender (deepmind) - finds + fixes + hardens c, 72 fixes upstreamed. no public repo
- coderabbit - bundles clang-tidy in PR review, honors .clang-tidy
- qodo pr-agent - oss core, generates tests for coverage gaps
- github/codeql queries, semgrep-rules
- codechecker (ericsson) - aggregator, NO native ai. wrap it?
- protocolguard (ndss) - turns protocol bugs into assertions for fuzzers

## c to rust
- immunant/c2rust - canonical transpiler, unsafe rust out. first step in most pipelines
- DARPA TRACTOR - the program, 150-program public test battery
- syzygy (berkeley, NOT ToB) - llm + dynamic analysis, translated zopfli
- crown - ownership analysis, raw ptr -> safe, scales ~500k loc
- research: SACTOR, RustMap, VERT, C2SaferRust, ORBIT, EvoC2Rust
// models still weak, ~19% single-shot on crust-bench

## benchmarks
- multi-swe-bench (bytedance) - 128 C + 129 C++, models much worse on c/c++ than python. CC0
- swe-bench multilingual - 300 tasks, 9 langs incl c/c++
- secrepobench - 318 repo-level secure completion, gpt5 only 39.3%
- cweval - functionality + security together, 31 CWEs
- crust-bench - 100 C repos -> safe rust, o3 19/100 single shot
- clarc - code search from real c/c++ repos
- cpp-ut-bench - 2653 code/test pairs

## embedded / firmware
- espressif esp-idf tools mcp (idf.py, v6+) + espressif docs mcp - first party
- zephyr mcp server - in-tree, experimental
- turbyho/fw-context-mcp - libclang -> sqlite index, local embeddings
- horw/esp-mcp, shieldyguy/stm32-mcp, Adancurusul/serial-mcp-server
- sheetsdata mcp - structured datasheet access, commercial
- byteask embedded mcp - page-cited datasheet/register/protocol facts
// datasheet + register grounding is thin, feels like an opportunity

## build system mcps
- hiono/mcp-cmake - cmake presets, SARIF/json diagnostics on failure
- ibuildrun/cmake-mcp, David-Parry/build-scout
- rizsotto/Bear - generates compile_commands.json for non-cmake

## reverse engineering
- mrexodia/ida-pro-mcp - dominant IDA mcp, ~9k stars, MIT
- LaurieWired/GhidraMCP - the ghidra one, tons of forks (pyghidra-mcp, bethington, OGhidra)
- fosdickio/binary_ninja_mcp, radareorg/radare2-mcp, symgraph/GhidrAssist, jtsylve/re-mcp

## ide
- jetbrains junie (clion) - real c++ depth: gtest/catch2/cppunit, cmake, esp-idf/zephyr targets
- jetbrains ai assistant, llama.vscode, llama.vim, codecompanion.nvim, llama-swap

## skills
- trailofbits/skills c-review - SARIF security review. also static-analysis / fix-review / constant-time
- VoltAgent subagents (cpp-pro), qt agent-skills, cpp-pro skill

## cuda / perf
- kernelbench - 250 tasks, fast_p metric, models beat baseline <20%
- cudabench, nvidia computeeval, tritonbench
- sakana cuda engineer - initial 10-100x claims were reward-hacking (!)
// c++ perf repair basically empty

## docs / q&a
- deusdata/codebase-memory-mcp - tree-sitter knowledge graph
- clang-doc, tree-sitter-cpp
// no good doxygen-native llm tool

## refs (not tools)
- anthropics/claudes-c-compiler - C compiler by 16 parallel claudes, booting linux kernel. wild
- anthropic "building a c compiler with parallel claudes" writeup
- cppcon 2025 hollman keynote; cppcon 2026 AI++ 101/201 classes
- llama.cpp / ggml / whisper.cpp = "c++ FOR ai", different topic, keep separate

## gaps / stuff nobody built yet
- clang-tidy / cppcheck mcp
- bazel target-graph mcp
- sanitizer (asan/ubsan/tsan) output parser mcp
- higher-level "diagnose this crash / core dump" debugger agent
- oss datasheet / register-map mcp
- MISRA / AUTOSAR / CERT-C ai review
- c++ perf repair + a benchmark for it
- repo-level c++ test gen with build+run+coverage loop
