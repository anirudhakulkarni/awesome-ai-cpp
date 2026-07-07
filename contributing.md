# Contributing

## What belongs here

Tools that use AI/LLMs to write, understand, test, secure, or migrate C/C++ code. A general-purpose agent qualifies only if it has documented C/C++-specific behavior (MCP integration, CMake understanding, test-framework support), not just "supports every language."

C/C++ code written to *run* AI (llama.cpp and friends) is the reverse topic. It gets one short section, not a second awesome-cpp.

## Format

```
- [Name](https://link) - What it does and why it's here, one sentence.
```

Say what it does, not that it's the best. If it's research-only, commercial-only, or single-maintainer, say so in the sentence rather than a separate tag.

## Before opening a PR

- Link works, and the project has a commit or release in the last ~6 months.
- If you're adding to a category that already has 4+ similar entries, consider whether it's genuinely distinct or should be folded into an existing line ("a few similar tools also exist: X, Y").
- Run `npx awesome-lint` and fix what it flags.

## Best PRs

Anything that closes an item in [Gaps](README.md#gaps), or that catches something wrong or outdated in an existing entry.
