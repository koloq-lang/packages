# ai_openai

The OpenAI provider of the `ai` module: the Chat Completions API
(`POST /v1/chat/completions`), over HTTP. The same API is spoken by many servers, so one
class serves them all: OpenAI, and the compatible ones — vLLM, LM Studio, llama.cpp's
server, Ollama's `/v1`, gateways. **Experimental**, version 0.1.0.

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
import ai_openai

fn main() -> int32 {
    var model : ai.Model = ai_openai.OpenAI(env.require("OPENAI_API_KEY"), "gpt-5")

    var chat : ai.Chat = ai.Chat(system="Answer in one sentence.")
    chat.user("What is an actor?")
    io.println(model.complete(chat).text())
    return 0
}
```

A local server, no key:

```koloq
var local : ai_openai.OpenAI = ai_openai.OpenAI("", "qwen3-8b")
local.set_base_url("http://localhost:8000/v1")      // vLLM; LM Studio: http://localhost:1234/v1
var model : ai.Model = local
```

Everything else is the `ai` interface (guide, chapter 133): `complete`, `complete(chat,
format=…)`, `complete(chat, tools=…)`, `stream`, `ai.run_tools`.

## Settings

| Method | Default | |
|---|---|---|
| `OpenAI(api_key, model)` | | the key goes in `Authorization: Bearer`; `""` sends none |
| `set_base_url(url)` | `https://api.openai.com/v1` | with its `/v1`, without a trailing `/` |
| `set_max_tokens_field(name)` | `max_completion_tokens` for OpenAI, `max_tokens` for any other URL | what the answer's token limit is sent as |
| `set_reasoning_effort(e)` | `""` (none sent) | `reasoning_effort` of a reasoning model: `minimal`, `low`, `medium`, `high` |
| `set_stream_usage(on)` | on | `stream_options.include_usage`; off for a server that refuses it |
| `set_header(name, value)` | | a header of a gateway (`OpenAI-Organization`, `HTTP-Referer`…) |
| `set_max_retries(n)` | 2 | `429` and `5xx` retried, after `retry-after-ms` or `retry-after` when given |
| `set_timeout_seconds(s)` | 600 | one read of the connection |

## What it does

- The conversation becomes Chat Completions messages: the system prompt first; an
  assistant's text and tool calls in one message (each call's arguments as a JSON
  string); each tool result as a message of role `tool` (an error's text prefixed with
  `error: `, the API having no error flag). Reasoning blocks are not sent: the API takes
  none back.
- A reasoning text the server gives (`reasoning_content`, or `reasoning`: DeepSeek, vLLM,
  llama.cpp) becomes a reasoning block of the reply, and a `THINKING` event when streaming.
- A structured answer goes in `response_format` (`json_schema`), its schema closed
  (`"additionalProperties": false` on every object); it is `strict` when every property of
  every object is required, as OpenAI requires for strict schemas, and not strict
  otherwise.
- The temperature is sent only when `ai.Settings` gives one (it is `-1`, the provider's,
  by default).
- A refusal (`message.refusal`, or `finish_reason: "content_filter"`) throws
  `ai.RefusalException`.
- Errors: `429` → `ai.RateLimitException` (with `retry_after_ms`), but a spent quota
  (`insufficient_quota`) is an `ai.LlmException` and is not retried; `5xx` →
  `ai.OverloadedException`; `401`, `403` → `ai.AuthException`; `context_length_exceeded`
  or `413` → `ai.ContextLengthException`; anything else `ai.LlmException`. A server that
  cannot be reached (refused, timed out, TLS) is an `ai.LlmException` naming the URL. An
  error chunk in a stream throws the same way; a stream cut before its end throws
  `ai.OverloadedException` once, and `reply()` then gives what arrived.
- A tool call's arguments that arrive as invalid JSON become `null`, which `ai.run_tools`
  sends back to the model as invalid arguments. A stream that ends without `data: [DONE]`
  after its `finish_reason` (some servers) is complete.

## Tests

`koloq test`, no network and no key:

- `wire`: the request body, the reply, errors, refusals;
- `stream`: a recorded stream read in small pieces (reasoning, text, two tool calls whose
  arguments arrive in parts, the usage chunk, no `[DONE]`, an error chunk, a cut stream, a
  refusal, `close`);
- `http`: the HTTP transport against a fake API in an actor of the test (the key, none, a
  header of its own, a reply, the tool loop, a stream, a `429` retried after
  `retry-after-ms`, a spent quota not retried, `401`, `503`, nothing listening).

## Against a real server

`examples/live.kq` is not a test: it makes one call, one streamed call and a tool loop.
`OPENAI_MODEL` names the model; `OPENAI_API_KEY` the key; `OPENAI_BASE_URL` a compatible
server.

```
koloq build
kqc examples/live.kq -l target/debug -d target/examples -kqx live && kqvm target/examples/live.kqx
```

**Not yet run against a real server** (2026-11-12): written from the API's documentation
and checked against the fake server of the tests only.

## Not yet

Image and audio content; the Responses API (`/v1/responses`); `n` > 1 choices; `logprobs`;
parallel tool calls turned off (`parallel_tool_calls`); embeddings.
