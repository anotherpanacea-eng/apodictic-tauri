# AP-REMOTE-1: use a model server the writer controls (design spec)

> One opt-in connection from APODICTIC's engine to an OpenAI-compatible inference endpoint the writer runs (llama.cpp on their own box, a RunPod pod or serverless endpoint), with capability checks, visible failures, and consent before manuscript text leaves the machine. Colab is assessed as a possible notebook route.

- **Status:** Design accepted 2026-12-09 (owner took all six recommendations in "Decisions for the owner"); nothing built. Fleet card AP-REMOTE-1.
- **Authority:**
  - **Owner, 2026-12-09:** "Inventory what already works, then design a generic connection to user-controlled llama.cpp or RunPod, with Colab as a possible notebook route."
  - **The card:** keep ordinary local and offline use intact; investigate one shared connection path before provider-specific integrations; keep APODICTIC's generation needs separate from Voiceprint's token-scoring needs; use invented text for any demonstration.
- **Where the work lands:** the provider abstraction lives in the engine, `APODICTIC-Gemini/server/` (`docs/architecture.md` section 7). This shell owns the keychain DEK, the consent surface and the capability allowlist. This document lives here because the card targets `apodictic-tauri`; its build cards would be split between the two repos.
- **Companion:** Voiceprint's VP-COLAB-1 design (`specs/vp-colab-remote-gpu.md` in `setec-voiceprint`). Section 8 here is the shared remote-compute model, identical in both.
- **This card authorizes no build, no model run, no RunPod or Colab session, and no spend.**

## 1. Inventory: what already works

Read at `APODICTIC-Gemini` `origin/main` `bffa1ee9` and this repo at `273d1c06`.

**Providers.** `ProviderId` is a closed union (`server/core/types.ts` lines 1-8): `gemini`, `openai`, `anthropic`, `codex_cli`, `claude_cli`, `antigravity_cli`, `local_llama`. Each implements `AnalysisProvider` (`types.ts` 138-151: `analyze`, `analyzeStream`, optional `localStatus`, `listModels`). The registry is `createProviderRegistry()` (`server/providers/index.ts` 23-97). There is no Ollama, LM Studio, vLLM or generic OpenAI-compatible provider. Analysis is reachable over HTTP (`server/routes/analyze.ts`) and over the MCP server (`server/mcp/index.ts`, tools `analyze` and `analyze_stream`).

**The one local model.** `LocalLlamaManager` (`server/local/llama.ts`) spawns an installed `llama-server` with a fixed GGUF (`Qwen/Qwen3-4B-GGUF:Q4_K_M`) on `127.0.0.1:32123` and checks `/health`. `LocalLlamaProvider` (`server/providers/local-llama.ts`) posts a non-streamed request to that fixed URL's `/v1/chat/completions` without auth, with a 5-minute timeout and a 16 MB response cap; its `analyzeStream` yields the completed result once. `docs/local-provider-cutover-spec.md` section 8 rules out arbitrary executables, model ids and flags for this route.

**Base-URL overrides.** Server environment variables only, read once at registry build: `OPENAI_BASE_URL` (`index.ts` 47) and `ANTHROPIC_BASE_URL` (55), documented in `.env.example`. No settings UI, no stored endpoint, no validation (no https rule, no loopback rule). Gemini builds its SDK client with only an API key (`server/providers/gemini.ts` 39-45) and lists models from a fixed Google URL (about line 154); whether the pinned SDK honors its own base-URL environment variables is unverified here. Separately, `VITE_API_BASE_URL` points the UI at the app's own API (`src/services/analysisClient.ts` line 1); it is not a model endpoint.

**`OPENAI_BASE_URL` against llama.cpp or RunPod today.** It can partly work: when `OPENAI_ALLOWED_MODELS` is unset the registry accepts an explicit model id, and a saved OpenAI key is sent along. The catches:
- `OpenAIProvider` requires a non-empty key and always sends `Authorization: Bearer` (`openai.ts` 159-165, 192-198, 299-305). A keyless local server needs a dummy key, and **the writer's real OpenAI key goes to whatever host the variable names**.
- `listModels` keeps only ids starting `gpt-`, `chatgpt-`, `o1`, `o3`, `o4` (`openai.ts` 411-417), so model discovery hides llama.cpp and vLLM models.
- On a "not a chat model" error the non-stream path falls through to `/responses` and then `/completions` (`openai.ts` 270-289), and the stream path may resend without temperature or switch to non-streaming (around 299-379).
- The SSE parser ignores malformed events and treats end of stream as success (`openai.ts` 317-355), so a cut-off response can look complete.

**Keys.** The server vault encrypts keys with AES-256-GCM under `CREDENTIAL_ENCRYPTION_KEY` (`server/credentials/crypto.ts`). Rows are per user and credential id, with a per-provider default (`server/credentials/store.ts` 79-104; resolution in `server/credentials/service.ts`). This shell creates the key in the OS keychain and passes it to the sidecar (`src-tauri/src/lib.rs` `get_or_create_keychain_secret`, about line 123; environment including `APODICTIC_RUNTIME_MODE=local`, about line 145).

**Consent.** No per-send confirmation for manuscript text exists in code. `docs/architecture.md` section 8 requires one ("manuscript text only leaves the machine on explicit per-send action ... enforced at the model-API boundary in the engine, surfaced in the Tauri UI"). The UI shows a status line ("Running locally with ..." or "Running with your {provider} key", `src/App.tsx` 296-298). The `LOCAL_PROVIDERS` group (`src/lib/providers.ts` 25-27) includes `codex_cli`, `claude_cli` and `antigravity_cli`, which run locally but send text to their vendors' services. Existing protections that matter here: in local mode every request is the single local user, and a Host allowlist plus CSRF checks keep other origins out (`server/auth/middleware.ts` 49-127).

**Timeouts, retries, fallback.** `withRetry` (`server/core/retry.ts`) allows three retries after the first attempt, on 429, 503 or an `UNAVAILABLE` message; in the OpenAI stream path, HTTP status handling sits outside it. The HTTP providers set no fetch timeout (the local adapter has its 5 minutes). The UI's stream reader gives up after 240 s without data (`VITE_STREAM_CHUNK_TIMEOUT_MS`, `analysisClient.ts` 185-201). No provider falls back to another provider: `resolveProviderAndModel` (`server/core/analysis.ts` 100-118) throws `unsupported_provider` or `missing_model`, though an absent provider falls through to the session or registry default.

**Egress.** The webview reaches only the sidecar (`capabilities/default.json` remote URL `http://127.0.0.1:3001/*`; the sidecar page's CSP `connect-src` is self and IPC). All model traffic leaves from the Node sidecar, whose outbound fetch has no allowlist and no explicit redirect policy. The `no_proxy()` in `lib.rs` (about line 64) applies only to the shell's own health probe.

**Docs already pointing this way.** `docs/architecture.md` section 7: "Local LLM - OpenAI-compatible endpoint first (one adapter covers Ollama / LM Studio / llama.cpp)", with a provider capability descriptor (`max_context_tokens`, `privacy_mode`). `docs/hugging-face-native-install-boundary-spec.md`: user-managed OpenAI-compatible endpoints "remain sidecar provider adapters". Nothing mentions RunPod, Colab or self-hosting.

## 2. What APODICTIC needs from a server (and what it does not)

APODICTIC runs editorial passes: a system instruction, history and long manuscript context in, generated text out, ideally streamed. It needs chat generation with a known context length. It does not need token log-probabilities.

Voiceprint needs the reverse: per-token log-probabilities over the user's own text with a pinned tokenizer. llama.cpp's server returns `n_probs` only for generated tokens and rejects `echo` on `/v1/completions` ("Only no echo is supported", `tools/server/server-common.cpp`, `master` `3a4d304`), so it cannot score prompt tokens in one request. The two products therefore share the rules in section 8 and keep separate connections. This design serves generation only.

## 3. Routes compared

| Route | Shape | Who runs it | Fit |
|---|---|---|---|
| **A. Generic OpenAI-compatible endpoint** | One new engine provider, `openai_compatible`, configured with a base URL, an optional key and a model id from the server's `/v1/models` | The writer: llama.cpp `llama-server` on their own box or LAN; a RunPod serverless vLLM endpoint (`https://api.runpod.ai/v2/<endpoint>/openai/v1`); a RunPod pod running llama.cpp or vLLM behind RunPod's HTTPS proxy (with the limits in section 4); Ollama or LM Studio's `/v1` | **Recommended.** One path covers every named host. |
| **B. Provider-specific adapters** (RunPod API, Ollama native `/api/chat`) | Separate code per host | Same | Later, only if route A leaves a real gap |
| **C1. Colab notebook, one pass per session** | The writer opens a maintained notebook, signs in, starts a GPU runtime, picks a model, uploads one approved, exported pass (prompt plus scoped text) and runs it; the notebook writes the generated result for the writer to download and import into APODICTIC | The writer's Google account | **Possible, not recommended for v1.** See below. |
| **C2. Colab as an endpoint** | `llama-server` in a notebook, exposed to the desktop app through a tunnel | The writer's Google account | **Not supported.** See below. |

**C1, the notebook route.** It stays within interactive notebook use. Its destinations are Google's runtime (the VM and whatever the notebook writes there), the notebook's saved outputs if the writer saves the notebook, and any storage the writer adds (Drive), each to be named in the consent. The writer sees GPU unavailability when the runtime will not start, runtime expiry or idle timeouts as a stopped cell, and an interrupted job as a missing result file; recovery is re-running the pass. Against route A it costs: a manual export, upload, download and import per pass; no streaming in the app; model download on every new runtime; no guaranteed GPU; and up to 12-hour sessions on the free tier. APODICTIC's passes are interactive, so this suits occasional heavy single passes at best. It also needs an export/import format for one pass, which nothing in APODICTIC has today. Recommendation: not in v1; a separate card if the owner wants it (decision 4).

**C2, Colab as an endpoint.** Serving the desktop app needs a tunnel (cloudflared, ngrok) from the notebook VM. Colab's FAQ disallows on all managed runtimes "file hosting, media serving, or other web service offerings not related to interactive compute with Colab", and lists "connecting to remote proxies" among disallowed activities (some items are free-tier-only, but the web-service line covers all managed runtimes). An editor's model server on a tunnel sits close to both. The fleet has tunneled ComfyUI out of Colab for its own use; that does not settle the policy question for a product feature.

## 4. The connection (route A)

**Endpoint records are created only in Settings.** An analysis request selects a saved endpoint by `endpoint_id`; it never carries a URL. Fields: `endpoint_id` (random), `revision` (increments on any change to URL, key, model or LAN flag), `label`, `base_url` (canonical form, below), `model_id`, `scope`, `lan` (the writer's explicit statement that this endpoint is on their private network), `context_tokens` (declared by the writer), the key's vault entry, `created_utc`, and the last test result. None exists by default. If the selected endpoint is missing or deleted, the request fails with `endpoint_missing`; it never falls through to a session or registry default provider.

**URL rules**, applied when saving and again for every connection:
- Scheme `https`, or `http` only for loopback. No userinfo, query string or fragment. The base URL is stored canonically: lower-case scheme and host, explicit port, path ending `/v1`.
- **Loopback** means a numeric loopback address: `127.0.0.1` or `::1`. A typed `localhost` is stored as `127.0.0.1`. No DNS lookup decides loopback.
- **Remote** is everything else, LAN addresses included. A remote host name is resolved at connection time; the address is classified (IPv4-mapped IPv6 normalized to IPv4 first); and the connection dials that checked address while verifying TLS against the configured host name. Tests check the actual peer address.
- **Refused destinations:** link-local (including `169.254.169.254` metadata), multicast, unspecified and other special-purpose ranges, always. Private ranges (and loopback reached through a host name) are allowed only when the endpoint has `lan` set; a public-looking host name that resolves to a private address without it fails as `address_refused`.
- **No redirects at all**, for probes and generation. A redirect is reported as `unexpected_redirect`.
- **No proxies in v1.** Every connection is direct; proxy environment variables are ignored for this provider, so the checked address is the one dialed.

**Provider.** `openai_compatible` joins the `ProviderId` union with its own small transport. It shares nothing with `OpenAIProvider`'s fall-through logic. It speaks only `GET /v1/models` and streamed `POST /v1/chat/completions`. `listModels` returns every id the server lists.

**Streaming contract.** The response must be `text/event-stream` with `data:` lines carrying `choices[0].delta`, ending with `data: [DONE]`. Success requires the terminal event, a final `finish_reason` of `stop`, and non-empty visible text. A non-SSE 200 or a malformed event fails as `bad_response`; end of stream before `[DONE]` as `stream_incomplete`; `finish_reason: length` as `output_truncated`; no visible text as `empty_output`. In every failure, partial text is shown as partial and is not handed to the validators as a result.

**Authentication.** A bearer key in the existing vault, looked up through the endpoint record only. No provider-default lookup and no caller-supplied credential id on this path. A key is bound to the endpoint's canonical base URL: changing the URL clears the association and asks for the key again, so a key is never sent to a host the writer did not enter it for. Keys are optional for loopback and required for remote. llama.cpp takes one with `--api-key` or `--api-key-file`; RunPod serverless uses the RunPod API key. A RunPod pod's proxy URL is public ("Your service becomes publicly accessible"), so the pod's server must itself check the key; the settings page says so, since a successful request proves only that the request succeeded. Error messages show a category and status, never the upstream body or the key.

**Timeouts** (fixed in v1, not editable; all through `AbortController`, each mapped to one visible category):
- response headers: 30 s loopback, 110 s remote (`timeout_headers`). The remote value sits just above RunPod's 100-second proxy limit, so on a pod proxy the proxy's HTTP 524 arrives first and is reported as `upstream_timeout`;
- gap between stream events: 110 s (`timeout_stream`);
- whole request: 20 minutes (`timeout_total`);
- the UI's 240 s timer measures inactivity, not total time. The two inactivity deadlines above (110 s) fire before it, so for a stalled connection the sidecar's category reaches the writer first. The 20-minute total cap is a different kind of limit: a stream that keeps sending tokens never trips the UI timer and ends at 20 minutes with `timeout_total`;
- the writer's Cancel, or the UI disconnecting, aborts the outbound request (`cancelled`). Today the HTTP route only sets a flag on disconnect (`server/routes/analyze.ts` about line 68); M1 propagates it to the outbound fetch.
- **RunPod is provisional.** Cloudflare closes a pod-proxy connection that has not responded within 100 seconds, and a long manuscript's prompt processing can exceed that before the first token. RunPod serverless can cold-start for longer than the header deadline. Until the M3 demonstration shows otherwise, Settings marks RunPod endpoints "long inputs and cold starts may time out".

**Retries.** One attempt per send in v1. After a failure the writer sees the category and a Retry button, which is a new send (and, for remote endpoints, a new confirmation).

## 5. Capability checks

Run only on an explicit Settings action, after the destination (the full canonical URL) is shown. Results are stored on the endpoint record and shown on demand. All probes use invented text.

1. **List models.** The writer enters the URL and key and clicks **Fetch models**: `GET /v1/models`. Fails visibly on 401/403 (`auth_failed`) or an empty list. The writer picks a model from the list.
2. **Declare context.** The writer enters the context length their server is configured for (llama.cpp's `--ctx-size`, for example). v1 does not probe for it.
3. **Test.** **Save and test** sends one streamed `POST /v1/chat/completions` in the production request shape: system "Reply with the word ready.", user "Is the lamp lit in the lighthouse of Varn?", output budget 256 tokens. It passes under the streaming contract above. If the budget runs out with no visible text, the result is `probe_budget_exhausted`, with a note that reasoning models may need a larger output reservation; the writer can still save the endpoint.

**Before each send**, the engine estimates the request's tokens (a bounded, advisory estimate), adds the pass's output reservation and a margin for the chat template, and refuses with `context_exceeded` if that passes the declared `context_tokens`. It never truncates manuscript text to fit. A server-side context error still arrives as `server_error`.

## 6. Data destinations and consent

**What leaves:** the pass's system instruction, the history, and the manuscript text or excerpt the pass uses, to the endpoint's canonical base URL only. Nothing else: no project files, no other keys.

**Where it can end up:** the server the writer runs, its logs, and for hosted routes the host's infrastructure (RunPod's API carries serverless request bodies; the pod proxy runs through Cloudflare). APODICTIC cannot see or delete remote copies, and says so.

**Consent, v1:**
- **Setting up a remote endpoint:** before the first key-bearing request, Settings shows the full canonical URL, the scope, what will be sent on each analysis, what APODICTIC cannot control, and that no other destination will be tried.
- **Every send to a remote endpoint is confirmed.** The desktop sidecar prepares the request, freezes it in memory as a pending send, and returns a summary: endpoint label, full canonical URL (host, port and path; RunPod serverless endpoints share one host), model and word count. The shell shows it; the writer confirms or cancels. Confirmation atomically consumes that one pending send, bound to the frozen request and the endpoint's current revision; a second use, a changed payload, or a changed endpoint revision or model is refused. A pending send expires when confirmed, cancelled, or after 10 minutes. The check sits immediately before egress in the transport. No standing consent in v1.
- **Loopback endpoints:** no confirmation; the status line names the endpoint.
- **Where the provider exists at all.** In v1 the `openai_compatible` provider is registered only in the desktop sidecar (`APODICTIC_RUNTIME_MODE=local`, launched by this shell). The MCP server is a separate process with its own registry and no access to the sidecar's pending sends, so it refuses this provider with `consent_missing`. Any analysis call naming this provider is refused at the engine boundary unless the pending-send check is present (so M1 cannot be used to send text before M2).
- Today's hosted providers and the vendor-network CLI providers are outside this card. The same pre-egress check is the natural place to cover them later, and the "local" label on `codex_cli`, `claude_cli` and `antigravity_cli` deserves a separate card.

## 7. Failures, visibly, without fallback

Every failure stops the pass and shows one category with the endpoint label and host: `endpoint_missing`, `unreachable`, `tls_error`, `address_refused`, `unexpected_redirect`, `auth_failed`, `model_missing`, `context_exceeded`, `timeout_headers`, `timeout_stream`, `timeout_total`, `upstream_timeout`, `server_error` (with status), `bad_response`, `stream_incomplete`, `output_truncated`, `empty_output`, `consent_missing`, `cancelled`. The pass is not re-run on `local_llama`, a hosted provider, another endpoint or another model, and the endpoint is not retried automatically.

**Local and offline stay intact.** With no endpoint configured, the app makes no new network call: no probes, no discovery, no LAN scanning. `local_llama` and its fixed-model route are unchanged. The `OPENAI_BASE_URL` and `ANTHROPIC_BASE_URL` overrides stay for developers; their documentation should say plainly that they send the saved OpenAI or Anthropic key to the named host (decision 5).

## 8. Shared remote-compute model (Voiceprint and APODICTIC)

This section appears in both VP-COLAB-1 and AP-REMOTE-1. The two products have different needs and keep separate code; they share these rules so a user sees one consistent model.

1. **Local is the default and stays complete.** No remote path is required for any offline feature, and no local failure falls back to a remote host.
2. **Remote is opt-in per destination and visible per job.** A user names a destination (a Colab notebook session, an endpoint URL). The product shows where text will go before it goes.
3. **Consent names the destination, the content and the retention.** It is recorded with the job or request. Text to the user's own machine (loopback) needs no extra consent.
4. **No silent fallback.** A remote failure is reported with its category. Nothing switches to another host, provider, model or precision.
5. **Credentials stay in the user's tools.** Google sign-in stays in the browser; endpoint keys stay in the product's existing secret store; nothing goes into bundles, URLs, logs or envelopes.
6. **Results are labeled with where they ran.**
7. **Demonstrations use invented or public-domain text.**

## 9. Milestones and demonstration

| M | Scope | Repo |
|---|---|---|
| M0 | This spec, reviewed | apodictic-tauri |
| M1 | `openai_compatible` transport, endpoint records, URL and address rules, streaming contract, Settings checks, timeouts and cancellation, failure categories; tests against a fake in-process server with invented text. The engine refuses analysis with this provider until M2's check is present. | APODICTIC-Gemini |
| M2 | The pending-send confirmation in the engine and the shell's dialog; then the provider becomes selectable. M1 and M2 ship together to writers. | APODICTIC-Gemini + apodictic-tauri |
| M3 | Demonstration: llama.cpp `llama-server` on loopback, then on a second machine over https with `--api-key`, running one pass on invented text. RunPod only with the owner's spend go. | Both |

**Demonstration and probe text are invented**, for example a two-page story about a lighthouse keeper on an invented island who finds a letter in an unfamiliar hand. No manuscript, no owner prose, no corpus text, no public-domain excerpts.

**M1 and M2 test contract (proposed):** a remote `http` URL, userinfo, a query string and a link-local address are refused; `localhost` is stored as `127.0.0.1`; a host name resolving to a private address is refused without `lan` and allowed with it; IPv4-mapped IPv6 is classified as IPv4; proxy variables are ignored; the fake server sees the expected peer address; any redirect fails as `unexpected_redirect`; a remote endpoint without a key is refused; editing the URL detaches the key; `listModels` returns non-OpenAI ids; a 401 maps to `auth_failed`; an over-context request is refused before any network call; a stream ending without `[DONE]` fails as `stream_incomplete`; `finish_reason: length` fails as `output_truncated`; a client disconnect aborts the outbound request; a stalled stream fails as `timeout_stream`; a failure never calls another provider or retries (spy on the registry and the transport); a remote send without confirmation never reaches the fake server; the MCP server refuses the provider; a confirmation used twice, or after the payload or endpoint revision changed, is refused; with no endpoint configured, starting the server makes no outbound request.

## Decisions for the owner

| # | Decision | Recommendation |
|---|---|---|
| 1 | Add one generic `openai_compatible` provider (route A) before any host-specific adapter | Yes |
| 2 | Treat LAN addresses as remote (https, key, per-send confirmation) | Yes |
| 3 | Per-send confirmation for every remote send in v1, no standing consent | Yes; revisit standing consent only if it proves tiresome |
| 4 | Colab | No Colab endpoint (C2). The one-pass notebook (C1) only as its own later card, if wanted. |
| 5 | Keep the `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` overrides | Keep for developers, with a plain note that they send the saved key to the named host |
| 6 | Relax the cutover spec's "no arbitrary model id" rule for this provider only (the id comes from the writer's own server's list) | Yes, scoped to `openai_compatible` |

## Sources (read 2026-12-09)

- llama.cpp server at `master` `3a4d304`: `tools/server/README.md` (`--api-key`, `--api-key-file`, public `/health`, `/props`, `n_probs` for generated tokens, `--timeout` default 3600 s) and `tools/server/server-common.cpp` (`oaicompat_completion_params_parse` rejects `echo`): https://github.com/ggml-org/llama.cpp/tree/master/tools/server
- RunPod serverless vLLM OpenAI compatibility: https://docs.runpod.io/serverless/vllm/openai-compatibility
- RunPod pod ports and HTTP proxy (public URL, 100-second Cloudflare limit): https://docs.runpod.io/pods/configuration/expose-ports
- Colab FAQ: https://research.google.com/colaboratory/faq.html
- Code: `APODICTIC-Gemini` `bffa1ee9` files named in section 1; this repo's `src-tauri/src/lib.rs`, `src-tauri/capabilities/default.json`, `docs/architecture.md`.
