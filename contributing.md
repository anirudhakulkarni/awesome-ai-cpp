# Contributing

Thanks for helping keep this the best list of AI tools for C and C++.

## What belongs here

Tools that use AI/LLMs to **write, understand, test, secure, or maintain C/C++ code**. General-purpose agents are welcome only with evidence of C/C++-specific behavior (MCP integration, test-framework support, CMake/build understanding), not merely "supports all languages."

Out of scope: infrastructure written *in* C/C++ to *run* AI (llama.cpp, ggml, ONNX Runtime). A short, clearly-labeled **Related** section captures the most important of these; please don't expand it into a second awesome-cpp.

## Entry format

One line, in the section that fits best, kept roughly by signal/relevance:

```
- [Name](https://link) - One-sentence description ending with a period. License or access note.
```

- Start the description with a capital letter; end with a period.
- Say what it *does* and why it belongs (the C/C++-specific behavior), not that it is "best."
- Tag research-only tools ("Research, no public repo"), commercial tools, and experimental/single-maintainer projects honestly.
- Prefer the primary GitHub/vendor source over aggregator directories (LobeHub, Playbooks, etc.).

## Quality bar

- Working link; a public repo with a commit in the last ~6 months or a tagged release (otherwise it may be moved to an experimental note).
- No vendor "AI" claim without a repo or docs to back it.
- Fixing name confusion (e.g. duplicate clangd-mcp / GhidraMCP forks) is very welcome; collapse to a canonical entry with alternatives noted.

## Filling a gap

Built something in the [Gaps & Wanted](README.md#gaps--wanted) list? Open a PR; those are the highest-value additions.

## How to submit

Open a pull request editing `README.md`. Run `npx awesome-lint` locally first; keep the table of contents in sync with headings.
