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
- mpsm/mcp-cpp - rust, cmake + meson, needs clangd 20+  // verify version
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
