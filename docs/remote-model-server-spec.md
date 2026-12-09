# AP-REMOTE-1: use a model server the writer controls (design spec)

> One opt-in connection from APODICTIC's engine to an OpenAI-compatible inference endpoint the writer runs (llama.cpp on their own box, a RunPod pod or serverless endpoint), with capability checks, visible failures, and consent before manuscript text leaves the machine. Colab is assessed as a possible notebook route.

- **Status:** Draft, design only. Fleet card AP-REMOTE-1 (stage: idea).
- **Authority:**
  - **Owner, 2026-12-09:** "Inventory what already works, then design a generic connection to user-controlled llama.cpp or RunPod, with Colab as a possible notebook route."
  - **The card:** keep ordinary local and offline use intact; investigate one shared connection path before provider-specific integrations; keep APODICTIC's generation needs separate from Voiceprint's token-scoring needs; use invented text for any demonstration.
- **Where the work lands:** the provider abstraction lives in the engine, `APODICTIC-Gemini/server/` (`docs/architecture.md` section 7). This shell owns the keychain DEK, the consent surface and the capability allowlist. This document lives here because the card targets `apodictic-tauri`; its build cards would be split between the two repos.
- **Companion:** Voiceprint's VP-COLAB-1 design (`specs/vp-colab-remote-gpu.md` in `setec-voiceprint`). Section 8 here is the shared remote-compute model, identical in both.
- **This card authorizes no build, no model run, no RunPod or Colab session, and no spend.**

## 1. Inventory: what already works

Read at `APODICTIC-Gemini` `origin/main` `bffa1ee9` and this repo at `273d1c06`.

**Providers.** `ProviderId` is a closed union (`server/core/types.ts` lines 1-8): `gemini`, `openai`, `anthropic`, `codex_cli`, `claude_cli`, `antigravity_cli`, `local_llama`. Each implements `AnalysisProvider` (`types.ts` 138-151: `analyze`, `analyzeStream`, optional `localStatus`, `listModels`). The registry is `createProviderRegistry()` (`server/providers/index.ts` 23-97). There is no Ollama, LM Studio, vLLM or generic OpenAI-compatible provider.

**The one local model.** `LocalLlamaManager` (`server/local/llama.ts`) spawns an installed `llama-server` with a fixed GGUF (`Qwen/Qwen3-4B-GGUF:Q4_K_M`) on `127.0.0.1:32123` and checks `/health`. `LocalLlamaProvider` (`server/providers/local-llama.ts`) posts to that fixed URL's `/v1/chat/completions`, without streaming or auth, with a 5-minute timeout and a 16 MB response cap. `docs/local-provider-cutover-spec.md` section 8 rules out arbitrary executables, model ids and flags for this route.

**Custom base URLs.** Only server environment variables, read once at registry build: `OPENAI_BASE_URL` (`index.ts` 47) and `ANTHROPIC_BASE_URL` (55), documented in `.env.example`. No settings UI, no stored endpoint, and no validation (no https rule, no loopback rule). Pointing `OPENAI_BASE_URL` at llama.cpp or RunPod does not work cleanly today:
- `OpenAIProvider` requires a non-empty key and always sends `Authorization: Bearer` (`openai.ts` 159-165), so a keyless local server needs a dummy key.
- `listModels` keeps only ids starting `gpt-`, `chatgpt-`, `o1`, `o3`, `o4` (`openai.ts` 411-417), so a llama.cpp or vLLM model never appears.
- On a "not a chat model" error it falls through to `/responses` and then `/completions` (`openai.ts` 270-289), which a generic server may not have.
- The key is stored under provider `openai`, so a custom endpoint would share the OpenAI key slot.

**Keys.** The server vault encrypts keys with AES-256-GCM under `CREDENTIAL_ENCRYPTION_KEY` (`server/credentials/crypto.ts`), keyed by `ProviderId`. This shell creates that key in the OS keychain and passes it to the sidecar (`src-tauri/src/lib.rs`, `get_or_create_keychain_secret`, and the sidecar environment, with `APODICTIC_RUNTIME_MODE=local`).

**Consent.** No per-send consent gate exists in code. `docs/architecture.md` section 8 requires one ("manuscript text only leaves the machine on explicit per-send action ... enforced at the model-API boundary in the engine, surfaced in the Tauri UI"). The UI shows a status line ("Running locally with ..." or "Running with your {provider} key", `src/App.tsx` about 296-298). The `LOCAL_PROVIDERS` group (`src/lib/providers.ts` 25-27) includes `codex_cli` and `claude_cli`, which run locally but send text to their vendors' services.

**Timeouts, retries, fallback.** `withRetry` (`server/core/retry.ts`) retries 429 and 503 three times with backoff. The HTTP providers set no fetch timeout. No provider falls back to another provider: `resolveProviderAndModel` (`server/core/analysis.ts` 100-115) throws `unsupported_provider` or `missing_model`.

**Egress.** The webview reaches only the sidecar (`capabilities/default.json` remote URL `http://127.0.0.1:3001/*`; the sidecar page's CSP `connect-src` is self and IPC). All model traffic leaves from the Node sidecar, whose outbound fetch has no allowlist.

**Docs already pointing this way.** `docs/architecture.md` section 7: "Local LLM - OpenAI-compatible endpoint first (one adapter covers Ollama / LM Studio / llama.cpp)", with a provider capability descriptor (`max_context_tokens`, `privacy_mode`). `docs/hugging-face-native-install-boundary-spec.md`: user-managed OpenAI-compatible endpoints "remain sidecar provider adapters". Nothing mentions RunPod, Colab or self-hosting.

## 2. What APODICTIC needs from a server (and what it does not)

APODICTIC runs editorial passes: a system instruction, history and long manuscript context in, generated text out, ideally streamed. It needs chat generation with a known context length. It does not need token log-probabilities.

Voiceprint needs the reverse: per-token log-probabilities over the user's own text with a pinned tokenizer. llama.cpp's server returns `n_probs` only for generated tokens and rejects `echo` on `/v1/completions` ("Only no echo is supported", `tools/server/server-common.cpp`, `master` `3a4d304`), so it cannot score prompt tokens in one request. The two products therefore share the rules in section 8 and keep separate connections. This design serves generation only.

## 3. Routes compared

| Route | Shape | Who runs it | Fit |
|---|---|---|---|
| **A. Generic OpenAI-compatible endpoint** | One new engine provider, `openai_compatible`, configured with a base URL, an optional key and a model id from the server's `/v1/models` | The writer: llama.cpp `llama-server` on their own box or LAN; a RunPod pod running llama.cpp or vLLM behind RunPod's HTTPS proxy; a RunPod serverless vLLM endpoint (`https://api.runpod.ai/v2/<endpoint>/openai/v1`); Ollama or LM Studio's `/v1` | **Recommended.** One path covers every named host. |
| **B. Provider-specific adapters** (RunPod API, Ollama native `/api/chat`) | Separate code per host | Same | Later, only if route A leaves a real gap |
| **C. Colab notebook session** | The writer runs `llama-server` inside a Colab notebook and exposes it to the desktop app | The writer's Google account | **Not supported as an endpoint host.** See below. |

**Colab.** An endpoint needs the notebook VM to serve HTTP to the desktop app, which means a tunnel (cloudflared, ngrok) or a proxy. Colab's FAQ disallows on managed runtimes "file hosting, media serving, or other web service offerings not related to interactive compute with Colab", and lists "connecting to remote proxies" among disallowed activities. Serving an editor's model calls from a notebook sits close to both lines. Colab also times out idle runtimes, guarantees no GPU, and ends free sessions within 12 hours. APODICTIC's passes are interactive and long-lived, so the batch notebook route that suits Voiceprint (upload a bundle, download results) fits poorly here. Recommendation: no Colab endpoint in v1. A writer who wants a short-lived cloud GPU uses a RunPod pod (route A). If the owner wants a Colab route anyway, the least risky shape is a batch notebook that runs one exported pass on invented or consented text and returns a file for import, designed as its own card (decision 4). The fleet has served ComfyUI from Colab through a cloudflared tunnel for its own use; that experience does not settle the policy question for a product feature.

## 4. The connection (route A)

**Endpoint record**, stored by the engine beside credentials:
- `endpoint_id` (random), `label`, `base_url` (ends in `/v1`), `model_id`, `key_ref` (a vault entry keyed by `endpoint_id`, not by provider), `scope` (computed, below), `created_utc`, and the last capability check result (section 5).
- Several records may exist. One is selected per project or per run. None exists by default.

**Scope**, computed from the URL, shown everywhere the endpoint appears:
- `loopback`: host is `127.0.0.1`, `::1` or `localhost` (resolved to loopback). Treated as on this machine.
- `remote`: anything else, including LAN addresses. A writer's NAS or second PC is still another machine.

**URL rules.** `https` required for `remote`; `http` allowed only for `loopback`. No credentials in the URL. Redirects to another host are refused. No proxy environment variables apply to `loopback` (as `lib.rs` already does for its own health probe).

**Provider.** `openai_compatible` joins the `ProviderId` union. It reuses `OpenAIProvider`'s SSE parsing and request building, minus the three catches in section 1: the key is optional for `loopback` and required for `remote`; `listModels` returns every id the server lists; there is no fall-through to `/responses` or `/completions`. It speaks only `GET /v1/models` and `POST /v1/chat/completions` (streamed), plus the optional probes below.

**Authentication.** A bearer key, stored in the existing vault under the endpoint's id. llama.cpp takes it with `--api-key` or `--api-key-file`; RunPod serverless takes the RunPod API key; a RunPod pod's HTTPS proxy is public to anyone with the URL (RunPod's docs: "Your service becomes publicly accessible"), so a `remote` endpoint without a key is refused. The UI shows the key masked, as it does today.

**Timeouts** (defaults, editable per endpoint; all use `AbortController`):
- connect and response headers: 30 s for `loopback`, 120 s for `remote` (RunPod serverless can cold-start);
- gap between streamed chunks: 120 s;
- whole request: 20 minutes.
- RunPod's pod proxy closes any connection that sends nothing for 100 seconds (Cloudflare, HTTP 524), so `remote` requests always stream. A server that cannot stream is reported as such for `remote` endpoints.

**Retries.** The existing `withRetry` for 429 and 503 may retry the same endpoint, with the same request. Nothing else retries.

## 5. Capability checks

Run on save, on "Test connection", and before each analysis if the last check is older than the app session. All probes use invented text.

1. `GET /v1/models` with the key. Fails visibly on 401/403 (auth), on no models, or when `model_id` is not listed.
2. If the server answers `GET /health` and `GET /props` (llama.cpp does; `/health` is public and returns 503 while loading), read the context size and model path from `/props`. Otherwise ask the writer to enter the context length and mark it "declared, not checked".
3. One small streamed `POST /v1/chat/completions`: system "Reply with the word ready.", user "Is the lamp lit in the lighthouse of Varn?", `max_tokens` 8. Checks the chat template and streaming.
4. Record `{reachable, auth_ok, model_listed, streams, context_tokens, context_source, server_kind_hint, checked_utc}` on the endpoint record and show it.

**Before each request**, the engine compares the request's estimated tokens with `context_tokens` and refuses an over-length request with a plain message. It never truncates manuscript text to fit.

These feed the architecture doc's provider capability descriptor (`max_context_tokens`, `privacy_mode`), and the existing validators judge the output as they do for any provider.

## 6. Data destinations and consent

**What leaves:** the pass's system instruction, the history, and the manuscript text or excerpt the pass uses, to `base_url` only. Nothing else is uploaded: no project files, no keys other than the endpoint's own.

**Where it can end up:** the server the writer runs, its logs, and for hosted routes the host's infrastructure (RunPod's API carries serverless request bodies; the pod proxy runs through Cloudflare). APODICTIC cannot see or delete remote copies, and says so.

**Consent:**
- **First use of a `remote` endpoint:** a dialog in the shell names the host, the scope, what is sent, what APODICTIC cannot control, and that no other destination will be tried. The writer confirms. The engine records `{endpoint_id, host, confirmed_utc}`.
- **Each send to a `remote` endpoint:** a confirmation showing the host and the size of the text (words) for that pass. A per-project "don't ask again for this endpoint" may be offered (decision 3).
- **`loopback`:** no extra consent; the status line still names the endpoint.
- **Enforcement in the engine.** The server refuses a send to a `remote` endpoint unless the request carries a consent token the shell obtained for that send (or the project's standing consent), so a UI bug cannot skip the gate. Today's hosted providers are outside this card, but the same gate is the natural place to cover them later. The `codex_cli` and `claude_cli` "local" label is misleading for the same reason (they send text to their vendors), and is flagged for a separate card.

## 7. Failures, visibly, without fallback

Every failure stops the pass and shows one category with the endpoint label and host: `unreachable`, `tls_error`, `auth_failed`, `model_missing`, `context_exceeded`, `timeout_connect`, `timeout_stream`, `server_error` (with status), `not_streaming`, `consent_missing`. The pass is not re-run on `local_llama`, a hosted provider, another endpoint or another model. The writer may retry or pick something else.

**Local and offline stay intact.** With no endpoint configured, the app makes no new network call: no probes, no discovery, no LAN scanning. `local_llama` and its fixed-model route are unchanged. The `OPENAI_BASE_URL` and `ANTHROPIC_BASE_URL` environment overrides stay as they are; the build card should document that the new provider is the supported route and decide whether to keep them (decision 5).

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
| M1 | `openai_compatible` provider, endpoint records, URL rules, capability checks, timeouts, failure categories; tests against a fake OpenAI-compatible server in-process (no model) | APODICTIC-Gemini |
| M2 | Consent dialog and per-send confirmation in the shell; engine-side consent token check | apodictic-tauri + APODICTIC-Gemini |
| M3 | Demonstration: llama.cpp `llama-server` on loopback, then on a second machine over https with `--api-key`, running one pass on an invented two-page story. RunPod only with the owner's spend go. | Both |

**Demonstration text.** An invented story written for the demo (for example, a lighthouse keeper on an invented island who finds a letter in an unfamiliar hand). No manuscript, no owner prose, no corpus text.

**M1 test contract (proposed):** a `remote` http URL is refused; a `remote` endpoint without a key is refused; `listModels` returns non-OpenAI ids; a 401 maps to `auth_failed`; an over-context request is refused before any network call; a stalled stream times out as `timeout_stream`; a failure never calls another provider (spy on the registry); with no endpoint configured, starting the server makes no outbound request.

## Decisions for the owner

| # | Decision | Recommendation |
|---|---|---|
| 1 | Add one generic `openai_compatible` provider (route A) before any host-specific adapter | Yes |
| 2 | Treat LAN addresses as `remote` (https, key, consent) | Yes |
| 3 | Per-send confirmation for `remote` endpoints, with an optional per-project standing consent | Confirm every send in v1; add standing consent only if it proves tiresome |
| 4 | Colab | No Colab endpoint. A batch-notebook route only as its own later card, if wanted. |
| 5 | Keep the `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` overrides | Keep for developers, undocumented for writers |
| 6 | Relax the cutover spec's "no arbitrary model id" rule for this provider only (the id comes from the writer's own server's list) | Yes, scoped to `openai_compatible` |

## Sources (read 2026-12-09)

- llama.cpp server at `master` `3a4d304`: `tools/server/README.md` (`--api-key`, `--api-key-file`, public `/health`, `/props`, `n_probs` for generated tokens, `--timeout` default 3600 s) and `tools/server/server-common.cpp` (`oaicompat_completion_params_parse` rejects `echo`): https://github.com/ggml-org/llama.cpp/tree/master/tools/server
- RunPod serverless vLLM OpenAI compatibility: https://docs.runpod.io/serverless/vllm/openai-compatibility
- RunPod pod ports and HTTP proxy (public URL, 100-second Cloudflare limit): https://docs.runpod.io/pods/configuration/expose-ports
- Colab FAQ: https://research.google.com/colaboratory/faq.html
- Code: `APODICTIC-Gemini` `bffa1ee9` files named in section 1; this repo's `src-tauri/src/lib.rs`, `src-tauri/capabilities/default.json`, `docs/architecture.md`.
