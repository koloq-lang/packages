# Koloq packages

Koloq packages that are **not part of the standard library**, kept here until their final
home is decided (the official package index, or a repository of their own). Each one is
an ordinary `koloq` package; this repository only groups them.

## Layout

One directory per kind of package, then one directory per package:

```
ai/                    providers of the `ai` module of the standard library
  ai_anthropic/        Claude, through the Anthropic Messages API
  ai_agent_cli/        Claude Code and Antigravity (agy) driven as stream-json sessions: no API key
  ai_openai/           the Chat Completions API: OpenAI, and every compatible server (vLLM, LM Studio, llama.cpp, gateways)
  ai_ollama/           local models through Ollama's own API
```

A package's directory holds its `koloq.toml`, `src/`, `tests/` and a `README.md`.

## Using a package

A package is a git dependency, with the package's directory as `subdir`:

```toml
[dependencies]
ai_anthropic = { git = "https://github.com/koloq-lang/packages.git", subdir = "ai/ai_anthropic", branch = "main" }
```

Once a package is tagged, pin the tag instead of the branch. Tags are prefixed by the
package's directory (`ai/ai_anthropic/v0.1.0`), so each package has its own versions.

## Names

A package's module has its own name: a package cannot add a sub-module to a module of the
standard library (`import ai.anthropic` is refused by `kqc`, KQC-E302). The providers of
`ai` are therefore `ai_anthropic`, `ai_openai`, `ai_ollama`; they import `ai` and subclass
`ai.Model`.

## Rules

- Every package passes `koloq test` with no network and no key: a provider is tested
  against recorded answers and a fake server.
- A package names the toolchain it needs (the `ai` module is experimental and may change).
- Status: everything here is **experimental**.

## License

Each package is licensed under either of the MIT license (`LICENSE-MIT`) or the Apache
License, version 2.0 (`LICENSE-APACHE`), at your option: `license = "MIT OR Apache-2.0"` in its
`koloq.toml`, the two texts at the root of this repository and of each package.
