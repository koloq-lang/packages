# ai_ollama

The Ollama provider of the `ai` module: local models through Ollama's own API
(`POST /api/chat`), over HTTP, with streaming, tools, structured answers and the reasoning
of the models that think. **Experimental**, version 0.1.0.

Checked on 2026-12-08 with Koloq `1.0.0-rc.1` built from `main` (build 33): `koloq build`,
`koloq test` and `koloq pack` pass, with no network and no key. It is written with the
small syntax of the language's second lot (`*=`, `60_000`, `k in m`): it needs a toolchain
built from `main` since 2026-11-23, or build 26 or later; build 25 does not compile it.

Ollama also speaks the Chat Completions API (`/v1`): `ai_openai` with
`set_base_url("http://localhost:11434/v1")` works too. This package uses Ollama's own API,
which gives its options (`num_predict`, `keep_alive`, `think`) and reports why it loaded
or stopped.

Needs a toolchain whose standard library has `ai` with `Block.data()` and a `var`
`ai.Tool.call` (Koloq `04e6003d2` or later).

```koloq
import io
import ai
import ai_ollama

fn main() -> int32 {
    var model : ai.Model = ai_ollama.Ollama("qwen3")      // ollama pull qwen3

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
| `Ollama(model)` | | the model's name, as `ollama list` shows it |
| `set_base_url(url)` | `http://localhost:11434` | another machine, another port |
| `set_api_key(key)` | `""` (none sent) | `Authorization: Bearer`, for Ollama's cloud or a proxy |
| `set_think(on)` | the model's default | whether a model that thinks gives its reasoning |
| `set_keep_alive(d)` | Ollama's (5 minutes) | how long the model stays loaded: `10m`, `1h`, `0` |
| `set_max_retries(n)` | 2 | `5xx` retried, 1 s, 2 s, 4 s… apart |
| `set_timeout_seconds(s)` | 600 | one read of the connection; a model that loads takes a while |

## What it does

- The conversation becomes Ollama's messages: the system prompt first; an assistant's
  text and tool calls in one message (each call's arguments as a JSON object); each tool
  result as a message of role `tool` with its tool's name (`tool_name`), found from the
  call in the conversation; an error's text prefixed with `error: `. Reasoning blocks are
  not sent.
- Ollama gives tool calls no id: the module gives them `call_0`, `call_1`… in the order of
  the reply. Arguments given as a JSON string (some models) are parsed; arguments that are
  not JSON become `null`, which `ai.run_tools` sends back as invalid arguments.
- The reasoning of a model that thinks (`message.thinking`) becomes a reasoning block, and
  `THINKING` events when streaming.
- A structured answer goes in `format`, the schema itself.
- `max_tokens` is `options.num_predict`; the temperature `options.temperature`, only when
  `ai.Settings` gives one.
- The stream is Ollama's: one JSON object a line, the last with `"done": true` and the
  counts. A tool call arrives whole: one `TOOL_CALL_START`, then all its input in one
  `TOOL_INPUT_DELTA`.
- Errors: a model that is not there (`404`) is an `ai.LlmException` that says
  `ollama pull <model>`; `5xx` → `ai.OverloadedException` (after the retries); a context
  too long → `ai.ContextLengthException`; `401`, `403` → `ai.AuthException`; Ollama not
  running is an `ai.LlmException` that says so. An error line in a stream throws the same
  way; a stream cut before its last line throws `ai.OverloadedException` once, and
  `reply()` then gives what arrived.

## Tests

`koloq test`, no network and no Ollama:

- `wire`: the request body, the reply, errors;
- `stream`: a recorded stream read in small pieces (reasoning, text, a tool call, the last
  line, an error line, a cut stream, `close`);
- `http`: the HTTP transport against a fake Ollama in an actor of the test (no key, a key,
  a reply, the tool loop, a stream, a `500` retried, a model not there, nothing listening).

## Against a real Ollama

`examples/live.kq` is not a test: it makes one call, one streamed call and a tool loop
(`OLLAMA_MODEL`, `qwen3` by default, must be pulled and able to call tools).

```
koloq build
kqc examples/live.kq -l target/debug -d target/examples -kqx live && kqvm target/examples/live.kqx
```

**Not yet run against a real Ollama** (2026-11-12): written from the API's documentation
and checked against the fake server of the tests only.

## Not yet

Images (`images`); the other endpoints (`/api/generate`, `/api/embed`, pulling a model,
listing models); `options` beyond `num_predict` and `temperature`.
