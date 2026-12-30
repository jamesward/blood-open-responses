# blood-open-responses

[Open Responses](https://www.openresponses.org/) for [Blood](https://github.com/anomalyco/blood): a client for any
server that speaks it, [Amazon Bedrock's Mantle endpoint](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-mantle.html)
included, and a server for your own model or agent, over HTTP, event streams and WebSockets.

The server passes all 17 tests of the official compliance kit. So does a proxy made of the server and the client, which
puts the client through them too. The client is also tested against OpenAI's API and Bedrock's Mantle endpoint.

## Install

In `package.blood`:

```blood
deps: [
    Dep {
        name: "openresponses",
        source: .Git { url: "https://github.com/jamesward/blood-open-responses", branch: "main" },
        caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio],
    }
    Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    // For `https:`, Bedrock included.
    Dep { name: "http.tls", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    Dep { name: "tls", source: .Blood, caps: [.Fs] }
]
grants: [
    Grant { source: .Blood, via: ["http", "schedule"], caps: [.Clock] }
    Grant { source: .Blood, via: ["http", "tls.io"], caps: [.Fs, .Net] }
]
```

Then `blood pkg lock`.

## Client

### Ask a model

```blood
fn haiku(client: openresponses.Client, model: str) -> str needs { openresponses.ClientIo } fails { openresponses.ClientError } {
    let response = client.create(openresponses.Request.new(model, "Write a haiku about blood oranges."))?
    response.text_output()
}
```

A client is `openresponses.Client { base_url: "https://…/v1", api_key: .Some(openresponses.Secret.new(key)) }`. Provide
`http.DnsLookup`, and `http.tls.Live` for `https:` or `http.TlsNone` for `http:` only. `http.tls.Live` needs a `tls.Tls`
layer, such as `tls.Unaudited`: provide it once, in `main` or a test. An API key goes over `http:` only
to this machine (`localhost`, `127.0.0.1`, `[::1]`).

A request has every field of the specification. To go on from a response, set `previous_response_id`, or with
`store: .Some(false)` append `response.to_input()` to the input and send it all again.

`ClientError` says whether the server `Refused` (and which `kind` of refusal), the connection failed (`Transport`) or
the answer made no sense (`Protocol`). `e.transient()` says whether trying again may help. The client itself never
tries again.

### OpenAI

```blood
fn from_openai() -> str needs { std.sys.Env, openresponses.ClientIo } fails { openresponses.OpenAiConfigError, openresponses.ClientError } {
    haiku(openresponses.OpenAiConfig.from_env()?.client(), "gpt-5.4-nano")?
}
```

`from_env` reads the key in `OPENAI_API_KEY`, and `OPENAI_BASE_URL` in place of `https://api.openai.com/v1` if it's
set. Or fill in an `OpenAiConfig` yourself.

### Amazon Bedrock

```blood
fn from_bedrock() -> str needs { std.sys.Env, openresponses.ClientIo } fails { openresponses.MantleConfigError, openresponses.ClientError } {
    let config = openresponses.MantleConfig.from_env()?
    haiku(config.client(), openresponses.mantle_model_from_env()?)?
}
```

| Variable | |
|---|---|
| `AWS_BEARER_TOKEN_BEDROCK` | a Bedrock API key; required |
| `BEDROCK_MODEL_ID` | such as `openai.gpt-oss-120b`; required by `mantle_model_from_env` |
| `AWS_REGION` | `us-east-1` without; a region that has no Mantle endpoint is an error |

Or fill in a `MantleConfig` yourself. Mantle serves some models, such as OpenAI's GPT-6.3 Astra, under `/openai/v1`: set
`api: .OpenAi` for those. The model's card in the Bedrock user guide says which. `endpoint` replaces the region's
address, for a proxy or a VPC endpoint. Keys print as `<redacted>`.

### Stream

```blood
fn stream_text(client: openresponses.Client, req: openresponses.Request) needs { openresponses.ClientIo, std.sys.Stdio } fails { openresponses.ClientError, std.sys.IoError } {
    let stream = client.stream(req)?
    defer openresponses.ResponseStream.close(move stream)
    while stream.next()? is .Some(event) {
        if event is .TextDelta(e) { std.sys.Stdio.write_out(e.delta)? }
    }
}
```

`next` fails if the stream stops before the response has ended, so a loop that finishes has seen all of it. Events this
library doesn't know come as `Event.Other`.

### Let it call functions

```blood
@derive(std.Json)
struct WeatherArgs { city: str }

layer Forecast: openresponses.Functions {
    fn call(name: str, arguments: str) -> str fails { openresponses.FunctionFailed } {
        if name != "weather" { fail openresponses.FunctionFailed { message: "there is no ${name}" } }
        let args = std.json.decode<WeatherArgs>(arguments) catch { e => fail openresponses.FunctionFailed { message: e.format() } }
        "It is sunny in ${args.city}."
    }
}

fn weather_request(model: str) -> openresponses.Request fails { std.json.Bad } {
    openresponses.Request {
        tools: .Some([openresponses.Tool.Function(openresponses.FunctionTool {
            name: "weather",
            description: .Some("The weather in a city"),
            parameters: .Some(std.json.Value.parse(r#"{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}"#)?),
        })]),
        ..openresponses.Request.new(model, "How is the weather in Turin?")
    }
}

fn weather(client: openresponses.Client, model: str) -> str needs { openresponses.ClientIo } fails { std.json.Bad, openresponses.ClientError, openresponses.TooManyTurns } {
    provide { openresponses.Api.Http(client), Forecast } {
        openresponses.run(weather_request(model)?)?.response.text_output()
    }
}
```

`run` stops after ten responses, and makes at most 16 calls for one response, unless told otherwise. Its result also has the whole transcript. The model is told of a
`FunctionFailed` and may try again.

### Test without a model

Code that needs `openresponses.Api` instead of a `Client` doesn't know where its model is. `Api.Http(client)` is a real
one, `run` uses the same service, and a test can provide a stand-in:

```blood
/// The text of an answer, which `on_text` gets piece by piece.
fn tell(model: str, question: str, on_text: str -> ()) -> str needs { openresponses.Api } fails { openresponses.ClientError } {
    let response = openresponses.Api.stream(openresponses.Request.new(model, question)) { e =>
        if e is .TextDelta(d) { on_text(d.delta) }
    }?
    response.text_output()
}

/// A model that always says the same.
layer Oracle: openresponses.Api {
    fn create(req: openresponses.Request) -> openresponses.Response fails { openresponses.ClientError } {
        let text = openresponses.Part.OutputText(openresponses.OutputText { text: "Ask again later." })
        openresponses.Response { id: "resp_1", status: .Completed, model: req.model.clone() ?? "", output: [.Message(openresponses.Message { id: "msg_1", content: [text] })] }
    }
    fn compact(_req: openresponses.CompactRequest) -> openresponses.CompactedResponse fails { openresponses.ClientError } {
        fail openresponses.ClientError.Protocol { detail: "not supported" }
    }
}
```

`stream` returns the finished response and calls its closure with every event on the way. A stand-in may write it too, to
give an answer in pieces; without, there is one event, with the finished response.

## Server

### Serve a model

```blood
layer Parrot: openresponses.Responder {
    fn respond(turn: openresponses.Turn, mut w: openresponses.ResponseWriter) -> openresponses.Finish fails { openresponses.ApiError, openresponses.Disconnected } {
        w.text("There are ")?
        w.text("${turn.input.len()} items so far.")?
        .Completed { usage: .None }
    }
}

fn serve_parrot(listener: std.os.Fd) needs { std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Random, std.tasks.Tasks } fails { openresponses.ServeError } {
    let keys: Vec<(str, openresponses.Secret)> = [("ann", openresponses.Secret.new("ann-key"))]
    provide { Parrot, openresponses.Store.Memory(10_000), openresponses.Access.Keys(keys) } {
        openresponses.serve(openresponses.ServeConfig {}, listener)?
    }
}
```

A `Responder` writes its answer once, and the client gets it as JSON, as an event stream or on a WebSocket, as it asked.
`ResponseWriter` has `text`, `message`, `reasoning`, `function_call`, `item` and `event`. The server does the rest:

- `turn.input` is the whole conversation, with `previous_response_id` and item references looked up. `Store.Memory` keeps
  the last so many conversations, up to 512 MiB of them and 128 MiB of one owner's (`Store.MemoryLimited` takes other
  `StoreLimits`); write a `Store` layer to keep them elsewhere.
- A call that `tool_choice` or `allowed_tools` rules out fails the response.
- When the client goes away, the next write fails with `Disconnected`, with streaming or without.
- `Access` names who sent a request, and nobody can go on from somebody else's response. `Access.Open` lets anyone in.
- Requests from web pages are refused unless their origin is in `ServeConfig.allowed_origins`.
- A request may refer to an item only once. At most `ServeConfig.max_sockets` WebSockets are open at once, 256 of one owner's (`owner_sockets`), and one without a message for `socket_idle_ms` (10 minutes) is closed.
- A request or WebSocket message is at most `max_body` (16 MiB). Request bodies, WebSocket messages and output waiting for a client share `ServeConfig.max_memory` (2 GiB), and one owner may take 512 MiB of it (`owner_memory`). A request that doesn't fit is refused with `503`.
- One owner may have 256 responses over HTTP waiting or being written at once (`owner_responses`); past that, a request is refused with `429`. An owner is whoever `Access` names, so under `Access.Open` these are limits on everybody together.
- Streams and WebSockets take turns by who asked, as `Access` names them, so one client's many requests don't keep the others waiting. Requests without streaming go to `workers` in the order they come.
- `Access.check` is asked before a request's body is read, and again to answer it.
- `/responses/compact` works once `Responder.compact` is written.

Not supported: `background` responses, and TLS, which is for a proxy in front.

### Put a server in front of Bedrock

```blood
layer Bedrock(config: openresponses.MantleConfig): openresponses.Responder needs { std.sys.Dns, std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Random, std.sys.TlsRoots, tls.Tls } {
    fn respond(turn: openresponses.Turn, mut w: openresponses.ResponseWriter) -> openresponses.Finish fails { openresponses.ApiError, openresponses.Disconnected } {
        provide { http.tls.Live, http.DnsLookup } { openresponses.relay(config.client(), turn, mut w)? }
    }
}
```

`relay` passes the other server's events on as they come. It asks that server to store nothing and sends it the whole
conversation, so `previous_response_id` works here whatever happens there. For a model that reasons, have requests `include`
`.ReasoningEncryptedContent`, or its earlier reasoning is left out.

## Develop

`blood check`, `blood lint` and `blood test`. The compliance kit runs in Docker; without a daemon its tests are skipped.
To test against OpenAI, set `OPENAI_API_KEY`, and `OPENAI_MODEL` for another model than `gpt-5.4-nano`. To test against
Bedrock, set the variables above, and `BEDROCK_MANTLE_API=openai` for a model under `/openai/v1`.
