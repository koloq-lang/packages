# ai_anthropic

The Anthropic provider of the `ai` module: Claude through the Messages API
(`POST /v1/messages`), over HTTP. **Experimental**, version 0.1.0.

Checked on 2026-12-08 with Koloq `1.0.0-rc.1` built from `main` (build 33): `koloq build`,
`koloq test` and `koloq pack` pass, with no network and no key. It is written with the
small syntax of the language's second lot (`*=`, `60_000`, `k in m`): it needs a toolchain
built from `main` since 2026-11-23, or build 26 or later; build 25 does not compile it.

Needs a toolchain whose standard library has `ai` with `Block.data()` and a `var`
`ai.Tool.call` (Koloq `04e6003d2` or later).

```koloq
import io
import env
import ai
import ai_anthropic

fn main() -> int32 {
    var claude : ai_anthropic.Claude = ai_anthropic.Claude(env.require("ANTHROPIC_API_KEY"), model="claude-opus-5-5")
    claude.set_effort("high")
    var model : ai.Model = claude

    var chat : ai.Chat = ai.Chat(system="Answer in one sentence.")
    chat.user("What is an actor?")
    io.println(model.complete(chat).text())
    return 0
}
```

Everything else is the `ai` interface (guide, chapter 133): `complete`, `complete(chat,
format=…)`, `complete(chat, tools=…)`, `stream`, `ai.run_tools`.

## Settings

| Method | Default | |
|---|---|---|
| `Claude(api_key, model="claude-opus-5-5")` | | the key goes in `x-api-key` |
| `set_effort(e)` | `""` (the model's default) | `low`, `medium`, `high`, `xhigh`, `max` — Claude Opus 5.5 defaults to `medium` |
| `set_fallbacks(on)` | on for Fable 5.1, Opus 5.5, Opus 5, Sonnet 5.5 | the server-side refusal fallback, `fallbacks: "default"` |
| `set_max_retries(n)` | 2 | `429` and `5xx` retried, after `retry-after` when given |
| `set_timeout_seconds(s)` | 600 | one read of the connection |
| `set_base_url(url)` | `https://api.anthropic.com` | a proxy, a fake server |

## What it does

- Requests name API version `2026-10-21`. That version refuses sampling parameters, so the
  temperature of `ai.Settings` is not sent; `max_tokens` is.
- A structured answer goes in `output_config.format`, its schema closed
  (`"additionalProperties": false` on every object, as the API requires).
- Reasoning blocks (`thinking`, `redacted_thinking`) are kept with their JSON, signature
  included, and sent back unchanged (`ai.Block.data()`). A block without that JSON is not
  sent.
- With a fallback, a `fallback` block marks where the model changed; when the conversation
  is sent again, only the text before the last marker goes back, as the API asks.
- A remaining refusal (`stop_reason: "refusal"`) throws `ai.RefusalException`, with the
  category and explanation.
- Errors: `429` → `ai.RateLimitException` (with `retry_after_ms`); `5xx`, `529` →
  `ai.OverloadedException`; `401`, `403` → `ai.AuthException`; `413` or a prompt too long
  → `ai.ContextLengthException`; anything else `ai.LlmException`. A server that cannot be
  reached (refused, timed out, TLS) is an `ai.LlmException` naming the URL (2026-11-12;
  before, `net.http.HttpException` came through). An `error` event in a stream throws the
  same way; a stream cut before `message_stop` throws
  `ai.OverloadedException`.
- When streaming with tools, each tool streams its input as it is written
  (`eager_input_streaming`). An input that arrives as invalid JSON becomes `null`, which
  `ai.run_tools` sends back to the model as invalid arguments.

## Tests

`koloq test`, no network and no key:

- `wire`: the request body, the reply, errors, refusals;
- `stream`: a recorded event stream read in small pieces (text, reasoning and its
  signature, a tool input in parts, an error event, a cut stream, a refusal, `close`);
- `http`: the HTTP transport against a fake API in an actor of the test (headers sent, a
  reply, the tool loop, a stream, a `429` retried, `401`, `529`, nothing listening).

## Against the real API

`examples/live.kq` is not a test: it needs `ANTHROPIC_API_KEY` and spends a few tokens.
It makes one call, one streamed call and a tool loop:

```
koloq build
kqc examples/live.kq -l target/debug -d target/examples -kqx live && kqvm target/examples/live.kqx
```

Checked on 2026-11-02 with `claude-opus-5-5`, effort `low`: all three passed. The tool loop
sent the reasoning blocks back with their signatures and got its answer (1234 + 4321 =
5555, four messages).

## Not yet

Image and document blocks; prompt caching (`cache_control`); the reasoning display
(`thinking.display`); server tools (web search, code execution); token counting; batches.
