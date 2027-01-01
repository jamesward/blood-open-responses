This is a Blood package (`package.blood` + `.blood` files): a client and a server for
[Open Responses](https://www.openresponses.org/), with Amazon Bedrock Mantle support.

The repository is a workspace: the `openresponses` package at the root, and `conformance/`, a server program to point the compliance kit at by hand. It's a package of its own because only a project's own root may wire `std.tasks.PoolTasks`, and `openresponses` is fetched by other projects. Grants and the toolchain pin live in `workspace.blood`.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. Read the relevant ones before working.

## MCP servers

`.mcp.json` and `.kiro/settings/mcp.json` name two: `skills` (the Skills above) and `blood-skill` (the `blood` Skill at the toolchain's version, so change its URL with the pin). Their tools and resources may be deferred: load them first.

## Commands

- `blood check` and `blood lint`: both must stay clean before a commit.
- `blood test`: everything. `TESTCONTAINERS_REQUIRED=1 blood test` fails instead of passing when no Docker daemon answers.
- `blood build conformance.server.main -o /tmp/or-server`: the test model as a server on `$PORT`, or with `UPSTREAM=<base URL>` a proxy for another server.

## Spec compliance

- The specification is the 2026-04-24 revision in github.com/openresponses/openresponses (`src/specifications/`). A MUST is never optional. If the compliance kit disagrees with it, follow the specification and say so where the kit is run.
- The kit's commit is `KIT_COMMIT` in `compliance_tests.blood`, and its image is built on first use. After raising it, correct the number of tests that `assert_all_pass` expects.
- What other implementations add (unknown items, events, fields, enumeration values) is passed through, never refused.
- Every README code example is in `readme_tests.blood`.

## OpenAI and Bedrock

- `openai_tests.blood` calls OpenAI's API. It passes without running unless `OPENAI_API_KEY` is set; `OPENAI_MODEL` overrides its model, `gpt-5.4-nano`. CI doesn't set it.
- `bedrock_tests.blood` calls the real Mantle endpoint. It passes without running unless `AWS_BEARER_TOKEN_BEDROCK` and `BEDROCK_MODEL_ID` are set (`openai.gpt-oss-120b` works under `/v1`; `google.gemma-4-31b` under `/openai/v1`, with `BEDROCK_MANTLE_API=openai`). CI doesn't set them.
- Mantle writes `created_at` as a float (`1798302892.0`) and a function call's `id` as `item_id`. `Timestamp` and an alias on `FunctionCall.id` read them.
- Which base path serves a model (`MantleApi`) is only in the model's card in the Bedrock user guide, so it is the program's to say.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.

## Exceptions

`blood-lint.json` allows `unwired_export` (the conformance program makes lint treat this library as a binary, and its public API is the product) and `sleep_in_test` (the tests that sleep wait for real connections to close, which a test clock would skip).

Kept over what Blood 0.0.29 has (checked against `std.sig` and `pkg.sig`):

- `Secret`: `std.Redacted<str>` has no `Eq` (`Client` and the configs derive it) and shows as `<REDACTED>`; `std.crypto.Secret` is linear, so a `Client` couldn't be cloned.
- `codes.blood`'s open enumerations and `tagged.blood`'s tagged unions: `@derive(std.Json)` has no variant that takes an unknown value as sent, which "passed through, never refused" needs.
- `SseLines`: `http.SseParser` refuses a line over 1 MiB, and a response may be up to `max_body`.
- `Metadata`'s list: see "Hostile input". `std.Json` reads a `std.BTreeMap<str, T>` and a `std.OrderedMap<str, T>` since 0.0.29, but a `BTreeMap` doesn't keep the pairs in the order they came, and an `OrderedMap` hashes without a seed.
- `socket.blood`'s WebSocket server and `upgrade_head`: `http` has a WebSocket client (`WsConn`) and frame codecs, but no server-side socket that takes turns among owners and counts towards `max_memory`; `http.write_websocket_upgrade` writes raw bytes, where `upgrade_head` answers through `http.Exchange`.
- `admit`'s origin check: `http.CorsConfig` answers preflights and adds CORS headers, but doesn't refuse a request from an origin that isn't allowed. `answer_post`'s `Content-Type` check has no `http` helper.

## Hostile input

The server takes requests from anyone, and the client and `relay` take whatever another server says. `hostile_tests.blood` holds these; keep them true:

- Nothing from the network is sliced or added to without a check: a `trap` ends the whole process.
- A request is let in (`admit`) in `check_head`, before its body is read.
- An item reference is used once per request.
- Keys from the network go in a `std.SecureMap` (`id_map`), never a `Map` or `Set`, whose hash is unseeded. A type that `std.json` reads can't draw a seed, so it hashes no keys: `Metadata` keeps a list and sorts to find repeats.
- `pull` hands `http` at most `MAX_PULL` bytes: it closes a stream with more than 256 KiB queued.
- A client that has gone is noticed only when it resets its connection or a write to it fails. A clean close (FIN) is noticed at the next write that fails, never at once: since Blood 0.0.26 (anomalyco/blood#7369, the fix for #7256) a `BodyPlan.Worker` route stays open after a client's FIN so that one that only closed its sending side still gets its answer, and TCP can't tell the two apart without writing. `http` has no public switch for it (`PeerRead` is private); an opt-in upstream (treat FIN as gone on a route) would bring back noticing a clean close at once. So `on_close`, and with it `Output.Watch`, `conn_open` and `check_head`'s `open_conn`, see a reset at once but a clean close only after a failed write. A stream stops soon after the next event it writes; one that writes nothing (a proxy whose upstream sends only events that `ResponseWriter.event` drops) runs until its upstream ends or `total_ms`. A response without streaming writes nothing until it is done, so after a clean close it runs the model to the end: a client can make the server pay for answers it doesn't wait for. `owner_responses` still bounds how many at once.
- `Outboxes.conns` is keyed by connection slot, because `http` doesn't report a connection lost mid-body.
- What `relay` tells its client of a refusal goes through `upstream_refusal`, and of a failed response only that it failed. `relay_events` checks for its client before each event, since the events that `ResponseWriter.event` drops don't, and so finds a reset even when it passes nothing on.
- `run` calls nothing that `tool_choice` rules out.
- Every wait has an end: a WebSocket closes after `socket_idle_ms` without a message, and a `Client` gives up on a response after `total_ms`.
- Everything a client can make the server hold counts towards `max_memory`, and towards its owner's `owner_memory`: `Outboxes.held` and `owners` (bodies set aside by `open_conn`, and the boxes, through `add_held` and `sub_held`) and `socket_held` and `socket_owned` (`socket_size`). A new buffer that a client fills is added there.
- Streams and WebSockets wait in `Outboxes.queue`, and `next_job` takes turns among owners. Requests without streaming go to `http`'s workers in arrival order, and watch their connection (`Output.Watch`), which finds a reset. An owner has at most `owner_responses` HTTP responses (`begin_response`) and `owner_sockets` WebSockets.
- `Store` keys are only this server's own ids (`new_id`), and owners are `Access`'s names, so `Store.Memory` may use a `Map`. It counts conversations as JSON, which is how it keeps them, and one owner's can't push out another's.
- A `Client` sends its API key over `http:` only to this machine, and reads an event stream's lines itself, up to `max_body`: `http.SseParser` refuses a line over 1 MiB.
- Already safe: JSON nesting stops at 128 levels, `HttpStream` follows no redirects, `retrieve` ids and Mantle regions are allow-listed, `Secret` shows as `<redacted>`.
