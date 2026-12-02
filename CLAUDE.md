# CLAUDE.md

Guidance for Claude Code when working in this repository.

Read `README.md` first for setup and the pipeline overview. This file covers what isn't obvious from the code and what has already been tried and rejected.

---

## What this is

A news story plus its source links go in; a production-ready video brief comes out — researched dossier, narrative plan, scene-by-scene script with layered image prompts, motion direction and citations, exported as Markdown to `exports/`.

The owner's stated goal: *feed in a news item and a link to its sources, have the app research it, and produce scripts for the images (character, background, scene) and for animating those images into video.* For a long time the output stopped at **prompts and direction, not rendered video**, by decision. On 2026-09-21 the owner asked for rendering: `server/assemble.ts` now turns scene stills + narration into an MP4 (Ken Burns-style zoom, sidecar captions). On 2026-09-26 the owner asked for image-to-video too: `/api/generate-video` animates a scene still through Hugging Face Spaces (see "Images and video: Hugging Face Spaces"). Still not built: a CyberPipe stage for it, or an endpoint around the assembler — don't, unless asked.

The automated caller is **CyberPipe** (`../CyberPipe`, its own repo): a Python job orchestrator that calls `/api/research`, `/api/plan`, `/api/script` in strict mode and adds durable jobs, scheduled retries and a Telegram approval. It reimplements none of the generation, and this repo has no notion of jobs — keep it that way; see the table in `README.md` ("Who calls it"). Two more strict callers: **ContentRender** (`../ContentRender`) uses the media routes (`/api/generate-image`, `/api/generate-video`, `/api/tts`), and **`scripts/story-start.ts`** walks research → plan → script by hand (see "Starting a story by hand" below). CyberPipe was installed on 2026-10-03; the first story's script came from `story:start`, and CyberPipe runs its media as job #1 (`submit_job.py adopt`).

---

## Architecture

Single Express app (`server.ts`) that also serves the Vite/React front end in middleware mode. One process, one port. No routing library, no database — state lives in the browser, `exports/` (briefs), `.runs/` (script checkpoints and source archives) and `renders/` (MP4s + captions), all gitignored.

```
/api/research  → fetches source URLs, extracts text, builds a cited dossier
/api/plan      → narrative beats
/api/script    → five passes: production bible → narrative → art direction → sound & edit → clips (checkpointed, resumable)
/api/publish-package → titles, thumbnails, description, tags (model writes copy; the checkable parts are deterministic)
/api/tts       → narration audio
/api/generate-image → scene stills (Hugging Face Spaces in IMAGE_PROVIDER_ORDER, then an SVG placeholder for the UI only)
/api/generate-video → scene still + motionPrompt → short clip (Spaces in VIDEO_PROVIDER_ORDER), saved to renders/clips/, served at /clips/
/api/export/markdown → writes the brief to exports/, plus a readable <name>.html beside it and exports/index.html (server/briefPage.ts)
/api/chat, /api/ip-names, /api/notebooklm-* → side features
```

Where things live (`server.ts` is routes and wiring only — the logic moved out so it can be unit-tested; `server.ts` calls `startServer()` at import and cannot be imported by a test):

| File | Owns |
|---|---|
| `server/llm/chain.ts` | the provider chain — `generateJson` / `generateText`, per-provider error classification, cooldowns, the JSON repair round. **Call this, not `generateGeminiJson`, for text.** See "LLM provider chain" below |
| `server/llm/providers.ts`, `server/llm/schema.ts` | provider registry + env resolution; Gemini schema → JSON Schema and the local validator |
| `server/gemini.ts` | Gemini client, `TEXT_MODELS` chain, `generateGeminiJson` (quota-aware: cooldowns, one bounded retry pass) — now the chain's last tier |
| `server/quota.ts` | classifies Gemini errors; typed `QuotaExhaustedError` / `UpstreamUnavailableError`; `summarizeQuotaFailures` reduces failures across providers |
| `server/strict.ts` | the strict-mode contract (`X-ContentPipe-Strict`) and `orFallback` |
| `server/scriptPipeline.ts` | the first three script passes, chunk sizes, `buildGenerationSummary` |
| `server/soundPipeline.ts`, `shared/sound.ts` | the fourth pass: music plan, sound effects, silences, transitions, and the closed transition list — see "Sound & edit pass" below |
| `server/clipPipeline.ts`, `shared/clipPrompts.ts` | the fifth pass and the per-clip image-to-video prompts (≤ 10 s clips) — see "Clip pass" below |
| `server/runJournal.ts` | on-disk checkpoints in `.runs/` |
| `server/timeline.ts` | deterministic timeline, chapters, mid-roll placement, retention/compliance audit |
| `server/publishPackage.ts` | titles / thumbnails / description / tags and their linters |
| `server/sourceFetcher.ts`, `hnThread.ts`, `netGuard.ts`, `htmlText.ts` | fetching, the HN thread rung, the SSRF guard |
| `server/mediaOrder.ts`, `server/hfSpace.ts`, `server/spaceAdapters.ts` | image/video provider order and Space cooldowns; the Gradio HTTP client (upload, two-step call, event stream, error classification); how each Space is called. See "Images and video" below |
| `server/imageProviders.ts`, `server/videoProviders.ts` | the two media chains; `shared/nanoBananaPrompt.ts` builds the paste-by-hand Nano Banana Pro prompt |
| `shared/topicProfile.ts`, `shared/tone.ts` | resolve the topic domain (cybersecurity default vs. any other subject) and the documentary/infotainment tone axis — see "Conventions" below |

---

## Things that will bite you

### Model IDs are account-specific

`gemini-2.5-flash` returns **404 "no longer available to new users"** on recently created accounts, *while still appearing in ListModels*. It used to lead every fallback chain in this repo, which meant every request burned a guaranteed-failed call before doing real work. It is now absent from `TEXT_MODELS` on purpose. Don't reintroduce it.

`imagen-3.0-generate-002` is shut down entirely, and Imagen models use `generateImages`, not `generateContent` — it could never have worked in the image endpoint even when it was alive.

Verify against the live API rather than memory; these names change faster than any model's training data:

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models" \
  -H "x-goog-api-key: $GEMINI_API_KEY" | jq -r '.models[].name'
```

ListModels is necessary but not sufficient — confirm with an actual `generateContent` call.

### Large response schemas silently lose required fields

The most important thing in this repo. Given a big `responseSchema`, models return `finishReason: STOP` — no error, no truncation — with required fields simply **absent**. Confirmed on `gemini-3.6-flash`: `characterBible`, `styleGuide`, `visual` and `motion` all missing despite being in `required`. The same schema fragments work perfectly when requested on their own.

Hence separate passes in `/api/script` (five since the clip pass), each with a small schema. **Do not consolidate them to save a round trip.** If you add fields, add them to whichever pass keeps its schema smallest, or add another pass.

Related: arrays need explicit `minItems`. Without it the model returns one scene and stops.

A second, harder failure mode on the same root cause: it's not just about field *breadth*, array *length* has its own ceiling, and this one is a hard `400` rather than a silent omission. `scriptSceneItemSchema` (the narrative pass's per-scene shape, which includes `infographic` — three more nested arrays-of-objects on top of `visual`/`motion`) gets an immediate `400 INVALID_ARGUMENT` from every model in `TEXT_MODELS` the instant a wrapping array's `maxItems` reaches 4 — measured live 2026-09-19, reproducible regardless of `minItems` or whether `min === max`, confirmed even against the schema exactly as it shipped before long-form chunking existed (it was always there, just never exercised past 6 items). Removing just `infographic` let `maxItems: 6` succeed again. This is why `/api/script`'s narrative pass generates scenes 3 at a time (`NARRATIVE_SCENES_PER_CHUNK` in `server/scriptPipeline.ts`) while the art-direction pass, whose schema lacks `infographic`, stays at 6 (`VISUAL_DIRECTION_SCENES_PER_CHUNK`). Don't raise either without retesting live first.

`publishPackageSchema` (two arrays of shallow objects plus string arrays — deliberately flat) was confirmed accepted live 2026-09-19. Keep it flat; anything the model doesn't have to write (chapters, mid-rolls, sources, the recommendation) is computed in code instead of added to it.

### Grounding and structured output are mutually exclusive

`tools: [{google_search: {}}]` cannot be combined with `responseMimeType: 'application/json'` + `responseSchema`. If grounding is ever enabled it needs two calls: grounded free-form generation, then a structuring pass. Currently moot — see quota below.

### Free tier has hard zeroes, not just rate limits

| Capability | Status |
|---|---|
| Text | works (transient 503s on 3.x Flash; the chain absorbs them) |
| TTS | works |
| Gemini image generation | **`limit: 0`** — no quota exists at all |
| Google Search grounding | **429 immediately** |

A 429 saying `limit: 0` is not something to retry or work around on the Gemini side; it needs billing. Don't add backoff for it. Nano Banana Pro (`gemini-3-pro-image`) was re-probed 2026-09-26: still `limit: 0`. Images now come from Hugging Face Spaces instead (see "Images and video"); Gemini and Pollinations are opt-in entries in `IMAGE_PROVIDER_ORDER`. Grounding stays genuinely unaddressed and is not planned even with billing: fetching real URLs and disclosing exactly what was read (see the rescue ladder below) already beats grounding's opaque citations, for free.

### Reading a Gemini 429 (captured live 2026-09-19 — fixtures in `server/__fixtures__/`)

`server/quota.ts` encodes all of this; the tests use the real bodies, don't "simplify" it from memory:

- The SDK's `ApiError` has the numeric code on `.status` and the **whole JSON body, stringified, on `.message`**.
- **One 429 lists every violated quota at once** — per-minute *and* per-day `quotaId`s together — beside a `retryDelay` of only a few seconds (4s, 9s, 48s seen). A short `retryDelay` is the per-minute window, not proof that waiting helps. **Any `…PerDay…` violation wins**, and the retry time is the next midnight Pacific (Gemini's reset), not the delay.
- `limit: 0` appears only in the human-readable message text (`* Quota exceeded for metric: …, limit: 0`), not as a structured field. It means no quota exists (free-tier image models, grounding): never retried, and a strict caller gets a non-retryable 502, not a 429.
- Two of the three text models had their daily quota (`limit: 20`) spent by ordinary testing that same day; `gemini-3.1-flash-lite` carried the work. Budget live tests accordingly — `GOOGLE_GEMINI_BASE_URL` points the SDK at a stub so the quota paths can be exercised for free (see Verifying changes).
- A model known to be exhausted is skipped for its retry time (capped at 30 min so enabling billing takes effect); a chain that fails on quota/overload waits once (≤45 s per-minute delay, 8 s overload) and retries the chain once.
- **Since 2026-09-27 non-quota failures bench a Gemini model too** (`coolDown` in `server/gemini.ts`; text and chat share the cooldowns). A 503 benches it for 30 s, doubling on each consecutive 503 up to 10 min and reset by a success. A timeout benches it for 10 min and a 404 for 30 min, the same as the chain's other providers. Before this only quota was cooled, so with 3.8 and 3.7 Flash first in `LLM_MODEL_ORDER` and both answering 503 on large prompts, every script call paid two failed Gemini attempts first. The one deliberate retry pass re-tries only a model **this request** benched for a 503 (each bench records `setAt`); a bench set by an earlier request holds, and failures that were only such skips never trigger the 8 s wait. A daily-quota bench keeps the provider's real reset (`retryAt`), so a skipped model still reports midnight Pacific, not the 30-minute skip. A model that answers is un-benched at once. One gate (`gateGeminiModel`) serves the JSON path, chat and TTS: bench check, then the per-minute slot. (All from the 2026-09-27 code review; `server/gemini.test.ts` "review #...".) Every call has a deadline (`GEMINI_TIMEOUT_MS`, then `LLM_TIMEOUT_MS`, default 180 s); before, a stalled call waited for undici's 300 s header timeout. **The same 300 s wall applies to anything that calls this server with Node's global `fetch`** (see "Starting a story by hand"). The SDK signals a timeout as a plain `AbortError`, which `classifyGeminiAttempt` turns into a transient failure (`classifyGeminiError` alone would call it a request bug). The SDK retries nothing on its own unless `retryOptions` is set (checked in `@google/genai` 2.23.0), so one attempt is one request.
- **Per-minute pacing (`server/rateLimit.ts`, 2026-09-27).** A sliding 60 s window per model holds each Gemini call under the free tier's per-minute limit (AI Studio for this project: Flash 5, Flash-Lite 15, TTS 3, Gemma 30; other ids are not paced). ContentPipe used to find each limit by being refused (peaks of 6/5, 15/15 and 5/3 on the dashboard). Text waits up to 15 s for a slot, else moves to the next model and reports a `per_minute` skip; TTS waits up to 61 s, because switching engine mid-video is worse than waiting. The window sees only this process, and Google counts per **project**: another app on the same key (JobPipe, until it gets its own) still spends the same minute. `GEMINI_RPM_PACING=off` disables it (for billing); `npm test` and the e2e server set it off, and `server/rateLimit.test.ts` / the pacing tests turn it back on with their own env.

### The fetch rescue ladder, and its two live gotchas

`server/sourceFetcher.ts` doesn't give up after one failed fetch. It escalates: direct → [r.jina.ai](https://r.jina.ai) reader proxy → Wayback Machine snapshot, stopping at first success. Whichever rung wins is recorded as `via` and disclosed everywhere a source is shown (prompt, UI, exported brief) — a rescued source must never look like an ordinary live read.

There is a fourth rung ahead of the others for one URL shape: `news.ycombinator.com/item?id=N` is read through the HN Algolia API (`via: 'hn-api'`) — real comments, real handles. Every hop of every rung, including redirect targets, goes through `server/netGuard.ts` (loopback / RFC1918 / link-local-metadata / CGNAT / ULA / v4-mapped are refused; ports 80/443 only); a blocked URL fails the whole ladder up front so it is never handed to r.jina.ai or archive.org. Residual DNS-rebinding risk is documented in `netGuard.ts`.

Two things cost real debugging time building this and are worth knowing up front:

- **r.jina.ai bot-checks a browser-spoofing `User-Agent`.** The same Chrome UA this repo already uses for direct fetches (because *that* UA is needed to get past news sites) gets a Cloudflare "Just a moment…" 403 from r.jina.ai's own edge. An honest, non-browser UA (`ContentPipe-SourceFetcher/1.0`) passes with a plain 200. The two rungs need *opposite* UA strategies — don't unify them.
- **The Wayback Machine's own API (`archive.org/wayback/available`) rate-limits aggressively** — 429s were observed repeatedly in ordinary manual testing, not under load. Treat it as a last-resort rung that will often fail, never as a dependency, and never retry a 429 there.

**Rejected as a discovery source: Google News RSS.** `<link>` entries are opaque `news.google.com/rss/articles/CBMi…` tokens; the redirect target is a client-rendered Angular shell with zero publisher URLs recoverable from 598 KB of HTML (verified 2026-09-17). Don't re-attempt this path. HN Algolia and publisher RSS feeds both return direct fetchable URLs and are the better option if a discovery stage is ever built.

### Environment loading

`server.ts` imports `./server/env` at the top (it loads `.env`, then the shared `~/.config/asitminz/llm.env`; it was `dotenv/config` until 2026-10-07). Before that existed, `process.env.GEMINI_API_KEY` was always undefined locally and every request silently produced `fallbackGenerators` output — canned XZ-backdoor content that looks plausible. **`.env` is read once at startup; restart after editing.**

When output looks generic or off-topic, check `isQuotaFallback` before debugging prompts.

### zsh mangles model IDs in URLs

`"$m:generateContent"` is parsed as a history modifier and silently corrupts the name — `gemini-3.7-flash` becomes `7-flashnerateContent`, producing 404s that look like the model doesn't exist. Always `"${m}:generateContent"`. This cost a full misdiagnosis once.

---

## Conventions

**The UI palette is the persona palette, defined once in `src/index.css` (2026-09-26).** Its `@theme` block redefines the Tailwind scales the components already use — zinc → warm neutrals, orange/amber → ember (`orange-500` = `#c84b11`, so white text on a button passes AA; `orange-400` = `#e0602a` for accent text), emerald → signal, cyan/sky/blue/indigo → neutral "wire", rose/red → a warm error red. Keep writing ordinary Tailwind classes; don't add hex values or new colour families in components. **No gradients, glow orbs or coloured shadows** (the Playbook's rule, see `../Blogs/BRAND.md`); the two black image scrims over video (`VideoStudio`, `ScriptEditor`) are the only gradients left, for caption legibility. Fonts are DM Sans / DM Serif Display (stage headlines, `font-serif font-normal` — it has one weight) / JetBrains Mono.

**`npm run dev` does not reload the server.** `tsx server.ts` has no watch mode, while Vite hot-reloads the UI, so after pulling a commit that adds a route the page can call a route the running server doesn't have and get `index.html` back (this is how "Could not load the model list … `<!doctype`" happened, 2026-09-26). Restart after server changes. Vite's HMR websocket is bound to `127.0.0.1` (`vite.config.ts`; it listened on every interface, `*:24678`, until 2026-09-26). Vite's watcher ignores `scripts/` (the ~12k-file TTS bake-off env held the idle server at 80-97 % CPU), `.runs/`, `renders/`, `exports/`, `dist/`, `e2e/`.

**The default channel brand lives in `shared/brand.ts` (`DEFAULT_CHANNEL_BRAND`, "Blast Radius").** Server prompts, the canned fallback script, and the UI's watermark / export headers all fall back to it when no `channelBrandName` is supplied — never hard-code a show name (the old fallbacks said "The Orange Thread", i.e. another site's colour, and a video's on-screen default said "HACKER NEWS BREAKDOWN"). It is imported by both `server/` and `src/`, so keep it dependency-free. The UI starts with **no** preset IP (`activeIp = null`), and the IP-brainstorming gallery, `/api/ip-names` and the chatbot now lead with the default brand instead of another publication's.

**`server/brand.test.ts` is the guard.** It renders every canned fallback surface — plan, research, IP roster, podcast, chat replies, script, and the placeholder infographic SVG — and fails on any mention of a tool name or another publication. The one allowed exception is the dossier's "No Hacker News discussion was retrieved" sentence, which names the API it did *not* get data from. Hacker News is still a first-class **source** (`server/hnThread.ts`, `via: 'hn-api'`, the sentiment panel): naming it where it labels retrieved data is provenance, naming it anywhere else is a brand leak.

**The `visualType` fill-in stays `'cyberpunk'`** in `server.ts`. `'terminal'`, `'diagram'` and `'headline'` are what the evidence-mix audit counts as real evidence, so defaulting a *missing* field to one of them would make a slideshow of AI stills score as sourced footage.

**`src/types.ts` and `server/schemas.ts` are two descriptions of the same shapes.** Change both together. The schema constrains what the model emits; the types describe what the UI reads. Drift is silent.

**New optional scene fields must stay optional in `src/types.ts`** (`visual?`, `motion?`, `citations?`). Scenes generated before a pass existed, or when a pass fails, won't have them, and every consumer must tolerate that. `visualPrompt` is the always-present fallback.

**Prompts carry an inline JSON example alongside `responseSchema`.** When they disagree the model follows the inline example — this caused `visual`/`motion` to go missing even with a correct schema. Update both, or delete the example.

**Fallback generators are load-bearing — for the UI.** Every AI endpoint degrades to `server/fallbackGenerators.ts` rather than erroring, so the browser always has something to render. Keep that property; make failures visible in the *output* (`isQuotaFallback`, `generation`, source status tables) instead of throwing. **Automated callers opt out** with `X-ContentPipe-Strict: 1` and never receive fallback content — see the next section.

**Source honesty is a product requirement.** `/api/research` used to regex-scrape a URL out of the input — or hardcode `news.ycombinator.com` — and present it as a source it had consulted. It hadn't. Never present unread URLs as sources. `retrievedSources` records what was actually fetched, failures included, and the exported brief warns when nothing was read.

That includes **people**: the research prompt used to ask for "authentic-sounding" Hacker News comments with a handle and karma while no HN data was ever fetched — every commenter was invented, shown in the UI and quoted into scripts. Community reaction now comes only from a retrieved HN thread (`hn-api`); otherwise `hnCommunitySentiment` says none was retrieved and `topHnComments` is `[]`. The HN API gives comments no points and returns them chronologically, so `karma` is optional everywhere and they are never called "top" comments. Likewise `viralityScore` was a hardcoded 96 — removed; `qualityChecks` replaces it.

Source ids: `S#` is a source's position in the **fetched** list (`sourceId()` in `sourceFetcher.ts`), used for both `retrievedSources` and the prompt. Numbering only the usable subset used to make `[S1]` point at a different document than `retrievedSources[S1]` whenever an earlier fetch had failed. Fetched text is wrapped in `<source>` tags and declared untrusted in the prompt (for a security channel the sources are often attacker-authored); the tag names inside page text are escaped so a page can't close the wrapper.

**Topic domain is a resolved profile, not a scattered `isDocumentary`-style flag (2026-09-23).** Every prompt used to hardcode "cybersecurity" as the subject regardless of what story was submitted — persona, audience, inline JSON examples, visual-cliché rules, ~30 distinct locations across `server.ts`, `server/scriptPipeline.ts` and `server/publishPackage.ts`. `shared/topicProfile.ts` (`resolveTopicProfile(topicDomain?: string)`) is now the single place that resolves this. Omitted, or the literal `DEFAULT_TOPIC_DOMAIN` ("hacking and cybersecurity news"), returns `DEFAULT_PROFILE` — every field copied byte-for-byte from what used to be inline, so Blast Radius and CyberPipe's existing calls are unaffected. **`server/topicProfile.test.ts` pins this against an independently hand-copied expected object** — that test, not a read of the source, is what catches a future edit accidentally reworking the default wording. Any other free-text value returns a generic profile templated on it (curiosity-gap hooks, audience-calibrated jargon translation, grounded-specifics discipline, a universal AI-slop visual-cliché blocklist instead of the hacker-specific one). The tone axis (documentary vs. infotainment — *how* a story is told) is orthogonal and unchanged; it now lives in `shared/tone.ts` (`isDocumentaryTone`) instead of being re-derived four times with two different comparison strategies (a regex in `/api/plan`, an exact match everywhere else — unified onto the regex, a strict superset since `planSchema.tone`'s closed enum always matches both).

Two things were deliberately left untouched rather than generalized: **`server/timeline.ts`** (its CVE/CVSS-specific `SEVERITY_RATING_RE` and the `terminal`/`diagram`/`headline` evidence-mix check are harmless no-ops on a non-cyber script, and this file is the most fragility-documented one in the repo — not worth the risk for no behavioral gain), and **`server/fallbackGenerators.ts`** (1119 lines, the canned-content path used only when every LLM provider is down — UI-only, CyberPipe's strict mode never sees it, so a non-default `topicDomain` under total provider outage still gets the cyber-flavored fallback, correctly flagged `isQuotaFallback` as always).

---

## LLM provider chain (`server/llm/`)

Text generation is no longer Gemini-only. `generateJson` / `generateText` (`server/llm/chain.ts`) walk `LLM_PROVIDER_ORDER` — default **DeepSeek → Grok (xAI) → Groq → Cerebras → OpenRouter (free) → Ollama Cloud → Hugging Face → Requesty → Mistral → Gemini** — and return the first usable answer. A provider with no API key is skipped; with none configured the chain is Gemini alone, byte-for-byte the old behaviour. Registry, default model ids and token caps: `server/llm/providers.ts`. Adding a provider is one entry there (anything OpenAI-compatible); `<ID>_BASE_URL` redirects one (proxy, self-hosted, test stub).

**Model-by-model order (`LLM_MODEL_ORDER`, 2026-09-24).** The owner's rule is *highest intelligence first*, and the smartest free models sit on different providers, so ordering whole providers cannot honour it (it would try Groq's gpt-oss-120b, score 12, before OpenRouter's GLM-5.2, score 34, whenever Groq's Qwen failed). `LLM_MODEL_ORDER=gemini:gemini-3.7-flash,groq:qwen/qwen3.8-27b,openrouter:z-ai/glm-5.2:free,…` is one ranking across providers: the provider is what precedes the **first** colon (model ids contain slashes and colons), the same provider may recur further down, and it replaces `LLM_PROVIDER_ORDER` and every `<ID>_MODELS`. Unset, nothing changes. `buildTiers` makes one tier per run of consecutive same-provider entries; `npm run llm:check` verifies exactly the ids named. **A Gemini tier that is not last fails over at once** (`retryPass: false` in `server/gemini.ts`); only a Gemini tier at the very end keeps its one 8 s wait-and-retry, because split into several tiers each would otherwise wait separately. The order in `.env` was ranked by the Artificial Analysis Intelligence Index on 2026-09-24 (free models only; paid DeepSeek/Kimi/GLM-5.3 were left out on purpose). Scores are for specific reasoning settings, not measured in this pipeline, and two of them are single-source — re-rank when models change.
- **Ollama Cloud** (`https://ollama.com/v1`, key `OLLAMA_API_KEY`; the misspelt `OLAMA_API_KEY` is also read). Its free usage covers only `nemotron-3-ultra`, `nemotron-3-super`, `gpt-oss:120b/20b`, `gemma4:31b` and `nemotron-3-nano:30b`; every DeepSeek, Kimi, GLM 5.x, Qwen 397B, MiniMax and Mistral Large 3 model answers **402 "add usage credits"**. `nemotron-3-ultra` answers a tiny request in 8 s but timed out (>120 s) on real research and plan prompts. **Since at least 2026-09-27 the free plan is monthly starter credits with 1 concurrent request** (see "Limits and quotas re-check").
- **Requesty** (`https://router.requesty.ai/v1`, key `REQUESTY_API_KEY`, added 2026-09-27). A router: its free plan is **200 requests/day** across 12 free models (terms §4.6, updated 2026-08-14; the public list at `router.requesty.ai/v1/models` carries `data_used_for_training` and `supports_output_json_object` per model, read 2026-09-27). What it adds is a second free pool for Nemotron 3 Ultra/Super, which Ollama Cloud (monthly credits) and OpenRouter (50/day) also serve. **The Nemotron models are "Training Permitted Models"**: on the free plan the model provider keeps prompts and outputs to train on, and Requesty licenses them for its routing models (§5.9, §6.2(a)); Gemma 4 31B does not train. So it sits beside Mistral, behind the providers that don't train, and must never carry résumé data. Most of its free models advertise no JSON mode, so `callChat` now retries once without `response_format` when a provider answers 400/422 about it, and remembers that provider:model for the process (`noJsonMode`, cleared by `resetLlmCooldowns`). Its 429 bodies are not captured yet, so a daily-cap 429 is read by the generic classifier. **Key set and live since at least 2026-10-03** (`llm:check`: key valid, 749 models listed; Nemotron 3 Ultra answered 503 "Service temporarily overloaded"; Gemma 4 31B answered JSON once `max_tokens` left room for its ~60 reasoning tokens — at 40 it returned `finish_reason: length` with no content; across three `llm:check` runs that day Nemotron 3 Ultra answered 503 twice and malformed JSON once, so treat Requesty as a fallback).
- **Free OpenRouter models are flaky:** rate-limited or overloaded upstream most of the time, `inkling:free` returns 403 ("only available on agentic harnesses"), `ling-3.0-flash-fin:free` rejects JSON mode. Fallbacks, not workhorses. All `:free` models share **50 requests/day per account** (20/min) until $10 of credits has been bought.
- **Groq's free tier is 8,000 tokens/minute** (`x-ratelimit-limit-tokens`; published per model: 30 RPM, 1,000 RPD, 200,000 tokens/day, checked 2026-09-27), so the ~10k-token research prompt gets a 413 while the plan and script prompts fit. `qwen/qwen3.8-27b` is also capped at **1,000 output tokens/minute** (OTPM): a ~1k-token plan just fits (2.4 s), a 1.3-2.3k-token script chunk does not, and answers 429 "try again in 3.5s" (`per_minute`). That 429's upgrade link contains the word "billing", which the `NO_BALANCE` pattern used to match, classifying a 3.5 s limit as out of credits and benching all of Groq for 30 min (fixed: only "billing details" counts). Groq's User-Agent check also blocks Python's default urllib (empty 403) — probe with curl.
- **Live result, 2026-09-24:** with the fixes above, a plan that took 144 s (Ultra timeout, Groq wrongly benched) took 3.9 s (Gemini 503 → instant fail-over → Groq Qwen). The smartest models were often unavailable, though: over a full script run Gemma 4 31B (score 19) wrote 5 of 7 calls because Gemini 3.7 Flash returned 503 every time, GLM-5.2 and Qwen (free) were rate-limited and Nemotron 3 Ultra timed out.

- **Cost:** DeepSeek and Grok are pay-per-token; Groq / Cerebras / OpenRouter `:free` / Mistral have free tiers. Mistral's free tier trains on prompts, so it sits behind the ones that don't.
- **Not covered:** TTS stays on Gemini (`/api/tts`); images come from `IMAGE_PROVIDER_ORDER` (Cloudflare FLUX on the owner's Mac, Hugging Face Spaces by default; Gemini and Pollinations are opt-in) — none of the chat providers do either. `notebooklmService.ts` still calls Gemini directly.
- **Gemini's schema-constrained decoding does not exist elsewhere.** The other providers get `response_format: json_object` plus the schema (converted by `server/llm/schema.ts`) written into the system prompt, and the answer is validated locally — required keys, types, enums, `minItems`/`maxItems`. A violation gets ONE repair round (the rejection is fed back), then the next provider. `finish_reason: length` counts as a failure, never a result. The small-schema passes in `/api/script` stay as they are: they exist for Gemini's schema limits, but small schemas also make the validator's job and the repair round cheap.
- **Errors keep the strict contract.** Each provider's failure is classified (`classifyProviderError`: 402 / "insufficient balance" → `zero`, 429 + `Retry-After` or "try again in 7m12s" → per-minute / per-day, 5xx + timeouts → transient, 401/400 → `other`) and the chain reduces them exactly like a Gemini chain: quota dominates and reports the **earliest** retry across providers, so one provider recovering in 20 s beats Gemini's daily reset. Strict callers therefore still see 429 / 503 / 502 + `Retry-After`.
- **Cooldowns are in-process.** A provider that answered 402/401/403 is skipped for 30 min (restart the server after fixing a key); a **model** whose 429 carries an `x-ratelimit-limit-*` header of `0` (Mistral's free key on Small/Medium/Magistral) is `zero` with cause `model_blocked` and skipped for 30 min, that model only, so the provider's other models still run; a missing model (404, or 400/422 matching `MODEL_MISSING`) for 30 min; a 413 for 10 min, **but only for requests at least as large as the one that got it** (the entry keeps that size; a smaller request is still tried, and a smaller 413 lowers the bar — Groq's 413 on the research prompt used to bench its Qwen for the plan prompt that fits); a 429 for its `Retry-After`, capped at 30 min — but the entry keeps the provider's real `retryAt`, so a request that finds it cooling reports the real reset, not the shorter skip; a **timeout for 10 min** (the model is slow for our prompts, not down — it used to earn only the 30 s of a 5xx and cost 120 s per request); a 5xx for 30 s. When every model is skipped for a non-retryable reason, the thrown error carries the original failure ("skipped while cooling down after: ...").
- **A per-day 429 with no reset hint waits until 00:00 UTC, floor 1 h** (`classifyProviderError`, fixed 2026-09-21). It used to default to 60 s, so when every provider was out, strict mode answered `Retry-After: 60` for a spent daily quota and CyberPipe re-polled (and paged Telegram) every minute. Explicit hints still win: `Retry-After`, "try again in 7m12s", OpenRouter's `X-RateLimit-Reset` in the body.
- **Tests and e2e pin the chain to Gemini** (`LLM_PROVIDER_ORDER=gemini` **and an empty `LLM_MODEL_ORDER`** in `npm test` and in the e2e spawn env) so a real key in `.env` or the shell can never make a "no network" suite spend money. The second half matters: `LLM_MODEL_ORDER` replaces `LLM_PROVIDER_ORDER`, and the e2e server loads `.env`, so a ranked list there once silently un-pinned the suite (4 e2e failures, one 137 s, calls to real providers). dotenv does not override a variable that is already set, even to the empty string.
- **Model ids drift and the defaults are best guesses** — `npm run llm:check` lists each provider's live `/models`, flags any configured id that isn't there, and makes one tiny JSON call per provider. Run it after adding a key and before trusting the chain.
- **Privacy:** every prompt now goes to whichever provider answers. DeepSeek's API is hosted in China. Fine for public-news scripts; `JobPipe` is not on this chain: since 2026-09-27 it has its own Python one (`src/jobpipe/llm.py`, `generate_json_chain`) for tailoring and screening, restricted to providers that do not train on prompts (Groq, Ollama Cloud) plus its existing Gemini.

## Shared catalog and keys (`LLM_CATALOG`, 2026-10-07)

Owner's call: one provider list for every project, each project keeping its own chain code and ranking. `LLM_CATALOG` points at `providers.json` in the **LLM-Catalog** repo (`My Persona/LLM-Catalog/`), which JobPipe also reads. `providerSpecs()` (`server/llm/providers.ts`) overlays it on the built-in list: same id replaces, new ids are appended; `server/llm/catalog.ts` validates it and **throws on a set-but-broken path** (no quiet fallback to an older list). The built-in list stays as the fallback for CI and fresh clones and is not extended with new providers. Keys can live in `~/.config/asitminz/llm.env` (`server/env.ts`, imported first by `server.ts`, `llm-check.ts`, `add-clip-prompts.ts`): shell, then `.env`, then the shared file, never overriding. `npm test` and the e2e server set `LLM_CATALOG=` and `LLM_SHARED_ENV=off`.
- **Added providers, live state 2026-10-07:** `zai` (GLM-4.7-Flash ~15, GLM-4.5-Flash unscored; free; content not stored per its DPA; its `/models` omits the free ids, so `llm:check` now probes a configured model even when unlisted) and `pollinations` (`sk_` key, pollen; GLM-5.3-Flash **42, first in `.env`, reserved for `script`** next to Gemini 3.8 Flash; Ling 3.1 Flash zero-priced, estimated just below Qwen3.8 27B). **Unusable at $0, owner keeps everything free:** `sambanova` (every model 402 "payment method required", Gemma included, by the evening) and `vercel` (AI Gateway's $5/month needs a card: 403 `customer_verification_required`). The owner's Claude subscription is not an API and is not wired in.
- **OmniRoute** (`omniroute`, `http://127.0.0.1:20128/v1`, `OMNIROUTE_API_KEY`; installed 2026-10-07, `~/.omniroute/start.sh`, key locked to Z.AI's Flash models, tested up and down through this chain): started by hand; a refused connection is a transient failure, so a stopped gateway is cooled and skipped. Not in the default order and no default models: only `omniroute:<provider>/<model>` entries in `LLM_MODEL_ORDER` reach it. Owner rule: official free API tiers under our own keys only, never `auto/*` or `best-free` (they can reach keyless community pools). Its `/v1` answers keyless and its dashboard password is `CHANGEME` out of the box.
- **Left out on purpose (2026-10-07):** NVIDIA NIM (free use is prototyping only), GitHub Models (8k in / 4k out per request), Cloudflare Workers AI text (shares the FLUX stills' 10k Neurons/day), Cohere trial keys (non-commercial). Reasons and sources: the catalog's README.

## Rerank on Intelligence Index v5 (2026-12-02)

Artificial Analysis retired its old data API (410 since 2026-11-04) and rescaled the Intelligence Index to **v5**. This
Mac's `LLM_MODEL_ORDER` (in `.env`, not tracked) was re-ranked on v5 the same day; the table with every score is
`../../LLM-Catalog/README.md` and `ranked.json` (`indexVersion: 5`). Rule: scored models by v5 score; a model v5 does
not score (Gemini 3.7/3.6/3.5 Flash, GLM-4.7-Flash, Nemotron 3 Super, GLM-4.5-Flash, Ministral) keeps its place just
above the scored model that followed it before. Same 25 entries; what moved: Gemini 3.8 Flash (30.7) above MiniMax M3.1
Flash (29.1) and GLM-5.3-Flash (27.7); Gemma 4 31B (4.4) below GLM-4.7-Flash, Nemotron 3 Super and Nemotron 3.5
Lightning. Earlier that day four ids no longer listed by their provider were removed (OpenRouter MiniMax M3.1 Flash and
Nemotron 3 Super `:free`, Requesty Ling 3.1 Flash and Nemotron 3 Super); Ling 3.1 Flash is now in no chain.
`LLM_RESERVED_FOR` is unchanged (DeepSeek V4.1 Flash, Gemini 3.8 Flash, GLM-5.3-Flash for `/api/script`). The agent was
restarted onto the new order. The scores in the 2026-09-27 sections below are pre-v5.

**Gemini 4 Hydrogen added first (2026-12-02, later).** `gemini:gemini-4-hydrogen` heads `LLM_MODEL_ORDER` and is
reserved for `/api/script` in `LLM_RESERVED_FOR`, beside Gemini 3.8 Flash. v5 54.1 at xhigh (51.0 at high, the API
default); free on the Gemini API per Google's pricing page (Argon, Carbon and Neon are paid-only). Google reported
"high demand" (503) for free calls for about an hour that morning; then a call through `@google/genai` with a response
schema and system instruction, the way `server/gemini.ts` calls, returned 3 valid scenes in 20 s. Hydrogen replaced
3.8 Flash in the Gemini app and Search; 3.8 Flash's API retirement date is unannounced.

## Model availability and ranking snapshot (2026-09-27)

A point-in-time check, not a standing fact: free-tier limits and rankings move daily. Method: `npm run llm:check` plus one tiny JSON call to **every** model in the chain
(`llm:check` itself only tries the first per provider), live catalog listings, and Artificial Analysis's leaderboard page (fetched through a summarising tool, so
treat the numbers as approximate). Nothing here is a registry ranking — `ContentRender`'s registry still refuses ranks without a source it read itself.

| Model (provider) | Artificial Analysis Intelligence Index | Right now |
|---|---|---|
| `gemini-3.8-flash` (Gemini) — **first in the chain since 2026-09-27** | 41 (high) — the highest of the free-tier models | **available** (4 s) |
| `gemini-3.7-flash` (Gemini) — second in the chain | not on the current table (superseded) | **503 overloaded** — not a quota message |
| `gemini-3.6-flash`, `gemini-3.1-flash-lite` (Gemini) | not on the current table | available |
| `qwen/qwen3.8-27b` (Groq) | 34 (xhigh) / 28 (medium) | available (0.1 s) |
| `qwen/qwen3.8-27b:free` (OpenRouter) | same model | 429 per-minute (upstream ModelRun), retry ~60 s |
| `nemotron-3-ultra`, `gemma4:31b`, `nemotron-3-super` (Ollama Cloud) | 23 / 19 / 13 | available |
| `nvidia/nemotron-3.5-lightning:free` (OpenRouter) | — | available (11 s) |
| `openai/gpt-oss-120b` (Groq) | 12 (high) | available |
| `mistral-small-latest`, `mistral-medium-latest` (Mistral) | Small 4: 11 | 429 — **misread as per-minute here; the limits re-check below shows a 0 requests/min limit on this key** |
| `z-ai/glm-5.2:free` (OpenRouter) — **in the default chain** | GLM-5.2 no longer listed (GLM-5.3 is 45) | **id not live** — dead entry in `server/llm/providers.ts:99`, README and `.env.example`; the chain cools and skips it |
| `glm-5.3` (45), `kimi-k3` (44), `glm-5.3-flash` (42), `deepseek-v4.1-flash` (39), `deepseek-v4-pro:0813` (36), `minimax-m3` (29), `mistral-large-3:675b` (Ollama Cloud) | as shown | **HTTP 402 "not included in your free usage"** — paid credits only; the free Ollama plan covers only the models above |
| DeepSeek, Grok (4.6: 44, 4.7: 46) | — | no key. **Cerebras** (added later the same day): key present, models listed (`gpt-oss-120b`, `qwen-3.8-27b`), but every call returns **HTTP 402 "Payment required"** — unusable until billing is sorted. DeepSeek V4 is reachable via the new `huggingface` provider (Hugging Face-routed, paid per token after $0.10 free credit a month; needs `HF_INFERENCE_TOKEN`) |

Reading it: **no model was daily-quota-exhausted at the time**; what looked "exhausted" was one overloaded top model (503) and two per-minute limits. A single call cannot show how much of a
~20-requests/day free Gemini quota is left — it only shows the next call is not refused. The chain's *order* is not intelligence order any more: `gemini-3.8-flash` (41) is available and
above everything the free tiers otherwise offer, and is not in it. **Suggested `LLM_MODEL_ORDER`:** `gemini:gemini-3.8-flash`, `groq:qwen/qwen3.8-27b`, `gemini:gemini-3.6-flash`,
`ollama:nemotron-3-ultra`, then the rest; drop `z-ai/glm-5.2:free`. **Partly applied 2026-09-27 (owner):** this Mac's `.env` now puts `gemini:gemini-3.8-flash` first, ahead of `gemini-3.7-flash`; the rest of the order is unchanged (the order lives in each machine's `.env`).

### Rerank by intelligence (2026-09-27, evening)

Owner's instruction: highest intelligence first. Scores are the Artificial Analysis Intelligence Index read live in a browser that day
(its table still matched the 2026-09-24 scale: 3.8 Flash 41, Qwen3.8 27B 34, Nemotron 3 Ultra 23); Gemini 3.7 / 3.6 / 3.5 Flash and 3.1
Flash-Lite have left the board, so their 2026-09-24 figures (39 / 34 / 33 / 16) are used. Every candidate got one tiny JSON-mode call.
`LLM_MODEL_ORDER` in `.env` is now 22 entries, strictly by score; **a tie goes to the provider that does not train on prompts, then to the
faster one**, and a model on several providers appears once per provider (separate quotas). Left out on evidence: `gemini-3.5-flash-lite`
(22; failed the real script pipeline 2026-09-24, runaway JSON), Gemma 4 26B via the Gemini API (ignores JSON mode, answers in prose), Gemma
4 31B via the Gemini API (503 after 33-40 s on both keys), Ollama GLM-5.3-Flash and DeepSeek V4.1 Flash (402), Cerebras (402), OpenRouter
`inkling-small:free` (403, agentic harnesses only). Flaky at probe time but kept: `gemini-3.5-flash` and `gemini-3.7-flash` (503 on one key
each), OpenRouter `qwen3.8-27b:free` (upstream 429), OpenRouter Nemotron 3 Ultra (malformed JSON). `gemini-flash-latest` now resolves to
**gemini-3.8-flash** (`modelVersion` of a live reply). Qwen3.8 27B scores 34 only at its highest reasoning setting (26-28 lower); which one
Groq serves by default is not established. `shared/modelCatalog.ts` carries the scores and notes.

### Limits and quotas re-check (2026-09-27, ~03:30 IST)

One tiny call per chain model (`LLM_MODEL_ORDER` as in `.env`, with 3.8 Flash first), the rate-limit headers each answer carried, OpenRouter's `/api/v1/key`, and each provider's own pricing/limits page.

| Provider | Live on this key | Published limit (the provider's page, 2026-09-27) | Drift from what this repo said |
|---|---|---|---|
| Gemini | 3.8 Flash 200 (**16.6 s** for a tiny call), 3.7 200 (3.9 s), 3.6 200, 3.1 Flash-Lite 200. No rate-limit headers | The rate-limits page no longer lists free-tier numbers: "can be viewed in Google AI Studio" (per project). RPD resets at midnight Pacific | None seen. "~20/day per model" still rests on the captured 429 bodies (`limit: 20`); only AI Studio or a spent quota can re-confirm it |
| Groq | `qwen/qwen3.8-27b`, `openai/gpt-oss-120b` 200; headers `limit-requests=1000`, `limit-tokens=8000` | Per model: **30 RPM, 1,000 RPD, 8,000 TPM, 200,000 TPD** | New: the **200k tokens/day** cap. A 9-minute script (~25 calls at several k tokens each) can hit it on one model. The 1,000 output-tokens/min on Qwen is observed, not published |
| OpenRouter `:free` | `qwen3.8-27b:free` 429 "rate-limited upstream" (again); `nemotron-3.5-lightning:free` 200 but **57 s** | **20 RPM; 50 requests/day** with under $10 of credits ever bought, 1,000 with $10+. `/key`: `free_model_daily_requests` used 2 of 50, `is_free_tier: true` | New: the **50/day account-wide** cap across all `:free` models |
| Ollama Cloud | `nemotron-3-ultra` 200 (4.7 s), `gemma4:31b` 200, `nemotron-3-super` 200 | Free plan: "starter usage credits" that reset monthly, "starter models" only, **1 concurrent request** | The plan is now **monthly credits**, not open-ended free usage, and one request at a time (the UI and CyberPipe can collide). Remaining credit is not visible over the API |
| Mistral | `mistral-small-latest`, `mistral-medium-latest`, `magistral-*`, `mistral-vibe-cli-latest`: **429 with `x-ratelimit-limit-req-minute=0`**. Working: `ministral-14b-latest` (30 RPM, 937.5k TPM), `ministral-8b-latest` (188 RPM), `ministral-3b-latest` (750 RPM), `codestral-latest`, `open-mistral-nemo` | Docs page moved (404); the headers are the evidence | **Drift, fixed the same day (owner's go-ahead).** The chain's last model, `mistral-small-latest`, could never answer on this key, and `classifyProviderError` read the 429 as per-minute, so it was retried every minute. Now: `.env` ends with `mistral:ministral-14b-latest` (JSON mode checked live, 4 s; **2026-10-03 `llm:check` reported "unexpected reply"; investigated the same day: both Ministral models return valid JSON but wrap it (`{"response": {"data": {"ok": true}}}`), so the probe now looks for `ok` at any depth and says "wraps its answer"**; real calls carry the schema and a repair round), and a 429 carrying an `x-ratelimit-limit-*: 0` header is `zero` / `model_blocked`, benched 30 min **for that model only**. The code default (`server/llm/providers.ts`, used when `LLM_MODEL_ORDER` is unset) is now `ministral-14b-latest`, `ministral-8b-latest`; it was `mistral-large-latest` (not listed for this key) and `mistral-small-latest` |
| Cerebras | 402 "Payment required" | — | Unchanged; still out of the order |
| Hugging Face (routed) | no `HF_INFERENCE_TOKEN`, not tried | **$0.10 a month** "subject to change"; more needs bought credits | Unchanged |
| Hugging Face ZeroGPU | see "The daily video burn" | **2 min** unauthenticated, **5 min** free, 40 min PRO; resets "exactly 24 hours after your first GPU usage"; `xlarge` costs 2x | Unchanged |
| Cloudflare Workers AI | not called | **10,000 Neurons/day**, Free plan cannot exceed it; klein-4b 26.05 Neurons per output 512x512 tile (+5.37 per input tile), schnell 4.80 per tile + 9.60 per step | Unchanged (~75 stills/day at 1536x864 still holds by area) |

**Scale caveat.** Artificial Analysis re-scales its index between versions: the same week an article put Gemini 3.8 Flash at 59 and the leaderboard table at 41. Compare rows only within one
source and date. **Voices:** in the Artificial Analysis Speech Arena (via a 2026-05-30 article) Gemini 3.1 Flash TTS was #1; Kokoro-82M (Apache-2.0) ~1058 ELO; the top open-weight model,
Fish Audio S2 Pro (~1123), has a research licence that needs a paid one for commercial use. ElevenLabs' own help centre: the free plan has **no commercial use** and requires attribution; paid plans carry a commercial licence.

## Reserved models (`LLM_RESERVED_FOR`, 2026-09-27)

Owner's call: Gemini 3.8 Flash, the smartest free model (41) with ~20 requests a day, is for **script writing**.
`LLM_RESERVED_FOR=gemini:gemini-3.8-flash=script` (in `.env`) makes the chain skip it for every request whose purpose is
not `script`. The purpose is the `/api` route's name, set once in the `/api` middleware (`purposeForPath` in
`server/llm/usage.ts`; Express strips the `/api` mount, so `req.path` is `/script`) and carried through
`withModelTask`. Calls outside a request (the retired video burn, scripts, tests) have no purpose and never use a reserved model.
A skipped reserved model shows in the provenance panel as `skipped: reserved for other requests ... this one is research`.
Tests: `server/reserved.test.ts`. A 9-minute script is ~30 calls, so 3.8 Flash covers roughly the first 20 of one script
a day; the rest fall to 3.7 Flash, Groq Qwen, and so on down `LLM_MODEL_ORDER`.

## Model usage log (2026-09-27)

`noteModelAttempt` (`server/llm/usage.ts`) also appends every attempt that reached a provider (not `skipped` ones) to
`.runs/model-usage.jsonl`: `t, app: "contentpipe", provider, model, outcome, ms, detail, task, kind`. It runs outside a
request too, so scripts (and the video burn, when it ran) are counted. `MODEL_USAGE_LOG=off` disables it (`npm test` sets that; e2e
writes into its temp `CONTENTPIPE_RUNS_DIR`), any other value is a path. `pruneOldRuns` deletes only `.json`, so the file
survives it. Past 5 MB it rotates to `model-usage.jsonl.1` (one old file kept; JobPipe reads both). JobPipe's review dashboard reads it for its "AI models used · last 48 h" panel (JobPipe
`CLAUDE.md` §6b). The hidden-error hint in `server/hfSpace.ts` no longer says "with no HF_TOKEN", which it printed for calls
that did send the token.

## Model provenance: which model wrote what (2026-09-25)

Every page of the UI has an **"AI models on this page"** panel (`src/components/ModelsPanel.tsx`) with two parts: the models the page is configured to try, in order (`GET /api/models`, built by `server/modelLineup.ts` from the same `buildTiers` the chain uses, so it can't drift), and the model that actually produced each part of what's on screen.

- **Recording.** `server/llm/usage.ts` uses AsyncLocalStorage. Middleware in `server.ts` opens a recording per `/api` request; `trackModelCall` wraps each `generateJson` / `generateText` / TTS / image call; `noteModelAttempt` logs every model tried: the winner, and every failed or skipped one with the reason and tokens. `withModelTask` labels calls ("Narrative, scenes 4-6 (chunk 2/4)"). Research, plan, script, publish-package, tts, generate-image, chat and both NotebookLM routes return it as `modelUsage` (shape: `shared/modelUsage.ts`).
- **Never in a prompt.** Research and plan bodies echo back into later requests, and the plan and script prompts `JSON.stringify` them. The middleware strips a top-level `modelUsage` from every body field, except on `/api/export/markdown`, so prompts and `/api/script` resume hashes are unchanged.
- **Resume.** The run journal persists the calls with each checkpoint. A resumed run reports its earlier calls first, marked `fromCheckpoint` (e2e "CRASH" asserts this).
- **Details** (maker, intelligence score, cost, live notes) live in `shared/modelCatalog.ts`. They are dated evidence; update them when you re-rank `LLM_MODEL_ORDER`. A model missing from it still shows up, just without details.
- Per-scene TTS/image calls are kept in memory per page (`src/utils/modelUsageLog.ts`), and the scene stores `imageModel` / `audioModel`.
- Fixed along the way: chat's `via` always credited the first Gemini model in its list; its canned reply claimed a model (`gemini-local-strategist`); and the footer named Gemini 3.1 Pro and Pro Image, which this free key cannot call.

## Images off Hugging Face: Cloudflare FLUX and by-hand prompts (2026-09-27)

Why: HF ZeroGPU is ~5 GPU-min a day and images and video share it; video gets it. `IMAGE_PROVIDER_ORDER` now accepts `cloudflare:flux-2-klein-4b` and `cloudflare:flux-1-schnell` (`server/cloudflareImage.ts`, wired in `server/imageProviders.ts`).
- **Free tier:** 10,000 Neurons/day, hard stop on the Free plan (Cloudflare pricing page, 2026-09-27). Listed prices work out to roughly 45 stills/day at 1920x1088 or 75 at 1536x864 with klein-4b. **Derived, not measured.**
- **Allowed models are a code allowlist,** not an env value: klein-9b (~1,360 Neurons an image, non-commercial weights) and flux-2-dev (non-commercial) are excluded. klein-4b is Apache 2.0 per BFL, but **Cloudflare's page states no licence**, so confirm the hosted terms before monetised use. BFL's own site terms forbid commercial exploitation of the *site*; third-party hosting is governed by Cloudflare's terms, which I could not read.
- **schnell is square only** on Workers AI, so it refuses 16:9 and 9:16 (the chain moves on). klein takes 256-1920 px in multiples of 16; the default long edge is 1536 (`CLOUDFLARE_IMAGE_LONG_EDGE`).
- **Errors** feed the same cooldowns as Spaces: the daily-allocation error cools until 00:00 UTC, 429 for a minute, 401/403 for 30 min with a hint about the token permission. The token goes only to `api.cloudflare.com`; redirects are refused.
- **Wire test 2026-09-27 (dummy token, no account):** requests to both models reached `api.cloudflare.com` and came back HTTP 401 `{"result":null,"success":false,"errors":[{"code":10000,"message":"Authentication error"}]}` in ~70-170 ms — so the URL, the `result` envelope and the 401 handling are right. No image has been generated yet.
- **Live test 2026-09-27 (owner's account, `flux-2-klein-4b`, 16:9, through `generateSceneImage` with `IMAGE_PROVIDER_ORDER=cloudflare:flux-2-klein-4b`):** one image, first try, no fallback. Real size **1536x864** (so multiple-of-16 sizes are accepted), JPEG, 881 KB, **48 s** wall clock (one sample; may include a cold start). Quality: clear focal subject, the character anchor followed, the cracked monitor and red code drawn, cinematic grade; small on-screen text is gibberish (keep on-screen text out of prompts) and the shadows are dark and slightly grainy. The `result.image` envelope works.
- **Still unmeasured:** the real Neuron cost per image (check the Cloudflare dashboard's Workers AI usage after a known number of images), and whether an animation from this still is clean. Try one image-to-video clip before committing a whole script to it.
- **By-hand prompts:** every scene exports Nano Banana Pro and **FLUX** prompts (`shared/imagePrompts.ts`; script-editor buttons; markdown export), and `recommendImageTool` marks which to use: Nano Banana Pro for lettering in the picture (quoted labels, "labeled", "reads", signs, headlines; `headline`/`terminal`/`diagram` visual types) or 2+ characters in frame, FLUX otherwise (owner, 2026-10-01: FLUX is accurate but garbles in-image text). It is a keyword heuristic and says what it matched. FLUX adds a clarity clause before the style anchor (smooth gradients, even light, one clear subject) because the still becomes a video's first frame; grain and busy micro-texture flicker once animated. Nano Banana's prompt is unchanged. **Midjourney was removed 2026-10-01 (owner); don't add it back.**

## Kaggle notebooks for video: ruled out for Blast Radius (2026-09-27)

Read in a browser (the pages are JavaScript-rendered, so `WebFetch`/`curl` see only the title): Kaggle Terms of Use (version June 22, 2025), the Acceptable Use Policy (same date) and the Notebooks documentation.
- **Terms of Use:** "You will only use the Services for your own internal, personal, non-commercial use, and not on behalf of or for the benefit of any third party." Also one active account per person, and termination "without notice" for a breach.
- **Acceptable Use Policy:** you may not "abuse resources offered as part of the Services", including "activity unrelated to ML data science".
- **Reading:** clips generated on Kaggle for a monetised YouTube channel run by a company are commercial use and are not ML data science, so they breach both. **Do not build the Kaggle video flow for Blast Radius.** (Personal, non-commercial experiments are a different matter and are not what this is for.) This is my reading of the text, not legal advice.
- **Facts for the record:** free P100 (16 GB) or 2x T4, sessions up to 12 h, 20 GB output, and "in busy times, you might be placed in a queue". The weekly GPU-hour cap (widely quoted as 30 h) is not on the docs pages I read. A P100 has no bf16 or fp8, so Wan 2.2 14B would be slow or need heavy offloading; untested.

## The daily video burn and `WAN_STEPS` (2026-09-27; retired the same evening)

**Retired.** The LaunchAgent was unloaded on 2026-09-27 and its installed plist removed on 2026-09-29, because it spent the GPU allowance the story cycle's clips need. Its plist was deleted from `deploy/` on 2026-10-01 (owner); it is in git history if ever needed. Everything below describes how it worked, in the tense it was written.

`scripts/video-burn.ts` + `server/videoBurn.ts` (+ the LaunchAgent `com.asitminz.videoburn`, hourly, `RunAtLoad`, plist now deleted; it replaced the Wan-only `wanmeasure` job the same day). **Owner's decisions:** the "Balanced" profile, and the staff Spaces in the anonymous pool.
- **Two pools, two quotas.** *account* (owner's `HF_TOKEN`; free 5 GPU-min/day): `MiniMaxAI/MiniMax-H3-Turbo-Lora` (capped at 1 clip a window; reserves ~146 s for 4 s), then `Lightricks/LTX-2-3` (reserves a **fixed 75 s** whatever the length; clips up to 10 s, 1536x1024, has audio; run at 5 s until the logs show the wall time), then `zerogpu-aoti/wan2-2-fp8da-aoti-faster` at 4 steps (39 s for 4 s). *anonymous* (no token, 2 GPU-min/day per IP): `multimodalart/wan2-1-fast` and `linoyts/wan2-2-i2v-rCM`, third parties' code, so the token is blanked and never sent. `multimodalart/minimax-h3` (28 default steps on an xlarge GPU) and `cbensimon/wan2-2-fp8da-aoti-preview2` (xlarge) were left out: they would not fit 120 s.
- **How a tick works.** Per pool, try every entry in order; a success opens the window (ZeroGPU "resets exactly 24 hours after your first GPU usage", each call must fit its *reservation* into what is left, and it is billed for time used); a refused call costs no quota; once every entry is refused or capped and the window has clips the pool sleeps 3 h (never past the reset); a fresh window starts after the reset. "Pool is at capacity ... wait a minute" is retried once after 70 s (in-process cooldowns are cleared first).
- **Shots:** `renders/video-burn/shots.json` (`[{id, still, prompt, aspectRatio?}]`, stills relative to that folder), round-robin. It holds one shot today (the klein-4b server-room still), so every model animates the same picture. Output, `state.json`, `summary.md`, `log.jsonl` in `renders/video-burn/` (gitignored). `--status` prints the summary.
- **Adapters:** `Lightricks/LTX-2-3` has its own (`server/spaceAdapters.ts`: `[image, prompt, duration 1-10, enhance off, seed, randomize, height, width]`); the two anonymous Spaces go through `genericAdapter` (dry-run against their live APIs 2026-09-27: it fills them correctly). `WAN_STEPS` (4-8, default 6) is read from the **process** environment by `wanSteps()`, so the runner sets it per entry.
- **Footage per quota-second (reservation maths from each Space's `app.py`, 2026-09-27):** LTX-2.3 up to 10 s / 75 s = 0.13; Wan 2.2 at 4 steps 4 s / 39 s = 0.10, at 6 steps 0.075; MiniMax-H3 4 s / 146 s = 0.03. Upper bounds if billed = reserved; real billing is at most that. Reserved sizes: `ltx-video-distilled` runs on `xlarge` (2x quota, 60-75 s reserve), left out for that reason.
- **Licences (record, not legal advice):** Wan 2.1 / 2.2 Apache 2.0; MiniMax-H3 Community: commercial use under $20M/yr, credit "MiniMax H3"; **LTX-2 Community License ("other"): the commercial terms are NOT yet read**, so LTX-2.3 clips are not cleared for the monetised channel until they are. The anonymous Spaces are third parties' code (they see the still and prompt).
- **First results (2026-09-27, ~02:39 IST):** anonymous pool opened by `linoyts/wan2-2-i2v-rCM`: one clip, 832x480, 16 fps, 4.06 s, 58.1 s wall, picture stable (same quality as Wan 2.2 aoti); its second call and `multimodalart/wan2-1-fast` were refused ("failed without saying why"). Account pool: **all three refused**, MiniMax with "shared ZeroGPU pool is at capacity ... wait a minute" (capacity, not quota), LTX and Wan with the hidden error. The account's window most likely opened with the 2026-09-26 21:44 IST MiniMax test (`renders/clips/2026-09-26T16-14-48...mp4`), so the next account clean window should open at or before ~21:44 IST on 2026-09-27.
- **Final results (job unloaded 2026-09-27 ~21:07 IST; checked 2026-09-28).** Last tick 2026-09-27T15:37Z, 19 hourly ticks before it (the Mac stayed awake). **The account reset was never measured**: the job was unloaded ~37 min before the expected ~21:44 IST window, and nothing has called the account since. Account pool: **0 clips, 57 refusals**, 19 MiniMax "pool at capacity" and 38 hidden errors (LTX-2.3, Wan 2.2); **no** quota message with a "try again in" time ever came back. Anonymous pool: **3 clips, 12.2 s** (all `linoyts/wan2-2-i2v-rCM`, 4.06 s, 832x480, 16 fps, ~59 s wall), 14 hidden-error refusals; window 1 ran 2026-09-26T21:09Z → 2026-09-27T21:09Z. Two of its clips came at 21:06-21:07 IST, **inside the same window, after 12+ hours of hidden-error refusals**, so the hidden error is **not** reliable evidence of a spent GPU allowance (it can be transient or capacity). Read the account pool's hidden errors the same way: they do not prove its window was still open. Measure the reset from the story cycle's first account clip instead of re-running the burn, which would spend the same quota.
- **Earlier one-off (run 1, 02:14 IST):** Wan 2.2 via the account, one clip, 832x480, 16 fps, 65 frames, 4.06 s, 46.6 s wall; sample and the klein still in `renders/wan-measure/samples/`. `renders/wan-measure/` is the old, retired Wan-only measurement's folder.

## Images and video: Hugging Face Spaces (2026-09-26)

The owner's call: images and image-to-video from Hugging Face, Nano Banana Pro by hand (its API has no free quota on this key). The order is `.env` config, not code, because Spaces change and "switch to the next model" should be one line:

```
IMAGE_PROVIDER_ORDER=hf:Qwen/Qwen-Image-2512,hf:HiDream-ai/HiDream-O1-Image          (the default)
VIDEO_PROVIDER_ORDER=hf:MiniMaxAI/MiniMax-H3-Turbo-Lora,hf:zerogpu-aoti/wan2-2-fp8da-aoti-faster
```

**This Mac's `.env` (owner, 2026-10-03):** `IMAGE_PROVIDER_ORDER=cloudflare:flux-2-klein-4b` with `CLOUDFLARE_IMAGE_LONG_EDGE=1920`, and `VIDEO_PROVIDER_ORDER` = the default two, then `hf:linoyts/wan2-2-i2v-rCM,hf:multimodalart/wan2-1-fast` (token-less third-party Spaces: no token is sent; in the retired video burn they made all 3 clips while the account pool made 0 in 57 tries).

- **How the defaults were chosen: best first on the Artificial Analysis arenas, commercial licences only** (Blast Radius is meant to be monetised). Images: Qwen-Image-2.1 (#1 open weights), Ideogram 4 and FLUX.2 [dev] rank higher but are **non-commercial**, so Qwen-Image-2512 (Apache 2.0), then HiDream-O1-Image (MIT). Video: MiniMax-H3 (image-to-video Elo 1357 without audio / 1181 with) far above Wan 2.2 (off the current board; Wan 2.6 is 889). The Space runs MiniMax-H3 with a 6-step turbo LoRA, so it is weaker than the arena score. **MiniMax H3 Community License: commercial use under $20M/yr, and "MiniMax H3" must be credited** (video description).
- **Official Spaces only.** The two Spaces in the owner's screenshot were copies: `observantdistressed/wan2-2-i2v-v3` ships dozens of explicit-content LoRAs with `auto_lora_enabled: true` by default (it adds them based on the prompt), and `Pepe104/MiniMax-H3-Turbo-Lora-UNCENSORED` is an uncensored fork. Never put either in the order.
- **The token only goes to trusted owners** (`tokenAllowedFor`, `DEFAULT_TOKEN_SPACE_OWNERS` in `server/mediaOrder.ts`: Qwen, HiDream-ai, MiniMaxAI, zerogpu-aoti, Wan-AI, black-forest-labs, Lightricks, Tongyi-MAI; `HF_TOKEN_SPACE_OWNERS` overrides). A Space is someone else's code and could read the header. Other Spaces are still called, anonymously. Space ids matching nsfw/uncensored/porn/etc. are refused from the order outright. Each Space's `agents.md` (e.g. `huggingface.co/spaces/<id>/agents.md`) is Hugging Face's generated API note and says "Auth: Bearer $HF_TOKEN" for every Space, trusted or not — don't follow it for third-party Spaces.
- **Nothing outside the list is tried.** Gemini image models (`gemini:gemini-3-pro-image`, once billing is on) and `pollinations` are opt-in entries; video takes `hf:` only. There is no fallback clip at all. The SVG placeholder still reaches the UI when every image entry fails, flagged, and never a strict caller.
- **Protocol** (`server/hfSpace.ts`, no `@gradio/client`): `POST /gradio_api/upload` for the still, `POST /gradio_api/call/<endpoint>` → `event_id`, then `GET` the event stream until `complete` or `error`; output files are downloaded **only from the Space's own origin**. The token goes in `x-hf-authorization`, as gradio_client sends it, so ZeroGPU bills it to the account. Host from `https://huggingface.co/api/spaces/<id>/host`; `HF_SPACE_BASE_URL` replaces it (the e2e stub).
- **Errors** are classified like providers': "exceeded your ZeroGPU quota … Try again in 23:59:09" → quota with that wait (≥1 h is `per_day`); asleep/busy/no GPU/5xx → transient; a missing endpoint (the Space's API changed), a content-filter refusal, a bad id → other. Newer Gradio wraps the message as `{"error": "'…'", "visible": true}` (captured live, fixture in `server/hfSpace.test.ts`). A **null** error (the Space hides messages) is explicitly transient — an earlier wording of that message contained "GPU limit" and got classified as a daily quota by our own regex. A failed Space is skipped in-process: quota until its reset (≤30 min), transient 2 min, other 30 min.
- **Adapters** (`server/spaceAdapters.ts`) hold each Space's positional inputs, read from its `/gradio_api/info` and `app.py` on 2026-09-26. Prompt rewriting is **off** on every Space (Qwen `prompt_enhance`, HiDream refine, MiniMax `upsample`): a rewrite would drift from the enforced character and style anchors. Duration is clamped to each Space (MiniMax 2-14 s, Wan 1-5 s) and the response reports the clamped value. A Space with no adapter goes through `genericAdapter`, which reads its API and fills parameters by name, and refuses (rather than guesses) a parameter with no default it can't name. **Since 2026-10-03 `genericAdapter` clamps a duration too**, to the range the parameter's description states ("numeric value between 0.5 and 5.0"): ContentRender asks for 3-6 s, the token-less `linoyts/wan2-2-i2v-rCM` takes 0.5-5.0 s and `multimodalart/wan2-1-fast` 0.3-3.4 s, and a refused call cools a Space for 30 min.
- **GPU budget** (HF docs, checked 2026-09-26): unauthenticated 2 min/day, free account 5, PRO 40 (resets 24 h after first use). MiniMax runs on the `xlarge` size (2× quota): one 4 s clip **reserved 146 s**, so ~2 clips/day on a free token. HiDream's Space runs on CPU and forwards to HiDream's own GPUs, so it spends no quota (its hosted-service terms are not checked; the weights are MIT).
- **Live, 2026-09-26.** Without a token: HiDream 60 s → 2560×1440 PNG; Wan 2.2 49 s → 4.06 s 832×480 16 fps clip; Qwen hidden error; MiniMax quota refusal. **With the token (fine-grained, `repo.content.read` only), through the real endpoints:** Qwen-Image-2512 52 s → 1664×928 **WebP** (so `imageSize` reads PNG, WebP and JPEG headers), prompt followed element by element; MiniMax-H3 63 s → 4.46 s 1152×640 24 fps H.264 + AAC soundtrack (mean −22.9 dB), subject and room stable. **Owner's verdict: picture good, audio not good** — clip audio is to be muted in the edit (the sound pass's cue sheet is the soundtrack); don't build anything on MiniMax's audio. The Space re-fit the canvas to the still's shape (asked 960×544).
- **Security (audited 2026-09-26 with gitleaks, redacted):** history and tree clean (hits are the decorative `eyJhbGciOiJS…` fragment in `fallbackGenerators.ts` and the public, restricted Firebase web key in git-ignored files). Every token-bearing request uses `redirect: 'manual'` and refuses 3xx: fetch strips only `Authorization` on a cross-site redirect, so `x-hf-authorization` would have followed one.
- **UI:** each scene has "Nano Banana Pro prompt" (copies `nanoBananaProPrompt`: character anchor first, style anchor last, no negatives and no "no text" — Nano Banana has no negative field and "no X" tends to add X) and, once it has a real still, "Animate clip" (sends `motion.motionPrompt` and `motion.durationSec`). Clips are written to `renders/clips/` and served from `/clips/`, because GPU minutes are the scarce thing. The exported brief carries the Nano Banana Pro prompt per scene.
- **Tests:** `server/hfSpace.test.ts` (protocol against a local server, classification with the live bodies, cooldowns, adapters, generic adapter, sniffing, the Nano Banana prompt); e2e "IMAGE via a Hugging Face Space" and two "VIDEO" tests against a stub Space that answers ok / quota / asleep.

## Failure contract for API clients (strict mode)

Send `X-ContentPipe-Strict: 1` on `/api/research`, `/api/plan`, `/api/script`, `/api/publish-package`, `/api/tts`, `/api/generate-image` and `/api/generate-video`. Without it you get the UI contract (always 200, fallback content flagged `isQuotaFallback`). CyberPipe sends it. With it there is **never** fallback content:

| Status | Meaning | Body |
|---|---|---|
| `429` + `Retry-After` | quota exhausted (`per_minute` \| `per_day`); retry at the given time | `{error, kind, retryable: true, retryAfterSec, runId?, progress?}` |
| `503` + `Retry-After: 30` | upstream overloaded on every tier, after one bounded wait | same shape, `kind: 'upstream_unavailable'` |
| `502` | not retryable: no quota exists (`zero_quota`, needs billing), bad key, rejected request | `{error, kind, retryable: false}` |
| `409` | an identical `/api/script` run is already in flight | `{kind: 'in_progress', runId}` |

Strict mode rethrows *retryable* failures instead of absorbing them into a shorter or flatter script; non-retryable ones (a rejected schema, unparseable output) still degrade — and say so in `generation.degraded`. Every `/api/script` response carries `generation` (`complete`, requested vs produced scenes/duration, `degraded[]`), so a partial script is self-describing in both modes.

**Media endpoints under strict.** `/api/tts` degrades to a synthesized tone and `/api/generate-image` to an SVG placeholder for the UI; a render would publish either as if it were real, so strict callers never get them. TTS classifies every model's error together (`reduceClassifiedFailures` in `server/quota.ts`, the same reduction `generateGeminiJson` applies to text: a daily quota is not masked by the other model's 404) and answers 429/503/502. **Since 2026-09-27 TTS lives in `server/tts.ts`** and shares the text path's cooldowns (a spent engine is skipped, not re-asked per scene — 3.1 Flash TTS peaked at 20 requests against its 10/day), is paced to 3/min, and has one deadline for the **whole** request (`TTS_TOTAL_BUDGET_MS`, 170 s, under ContentRender's 180 s client timeout): pacing waits and each model's call share it, each call is cut to the time left (`TTS_TIMEOUT_MS`, 90 s, at most), and no model is started with under 15 s left. Per-step limits alone added up to ~300 s for an unpinned call. An optional `model` pins one engine (validated as a Gemini TTS id, 400 otherwise): its spent quota is a 429 to wait out, never a switch to another engine. Unpinned, the order is `TTS_MODELS` as before. The key can also call `gemini-3.8-flash-tts` and `gemini-3.8-flash-lite-tts` (10/day each, checked with models.get 2026-09-27); they are not in `TTS_MODELS` because their voice quality is untested against the bake-off winner. Images: every listed provider's image is real and returned, labelled (`provider`, `model`); only the placeholder is refused, as 429 (every entry out of quota) or 503 (busy/asleep), with each provider's error in the message. Video has no fallback in either mode: the UI gets a 502 with the reasons. `POLLINATIONS_BASE_URL` overrides the host so the e2e test needs no network.

## Run journal (`.runs/`, gitignored)

A 9-minute script is ~25 sequential LLM calls; on Gemini alone that is against ~20 requests/day per model, so restarting from zero after a quota hit at call 22 never converges (the provider chain eases this once keys exist; the journal still matters). Each finished chunk is written to `.runs/<key>.json` (atomic temp+rename). **A run resumes iff its journal exists, its input hash matches, and it has not been delivered.** The key is `runId` from the body if given, else a hash of plan + research + brand — so an interrupted strict run resumes on the identical re-POST with no client cooperation, while "regenerate" after a delivered script starts fresh. A run that finished while its client was gone is served from the journal without regenerating. `fresh: true` discards. One in-flight run per key (409). Journals older than 7 days are pruned at startup. `CONTENTPIPE_RUNS_DIR` relocates it (the e2e test uses this).

## What the retrieval layer promises about its own sources

Everything here exists because the previous failure mode was not a crash — it was a dossier that
looked fine and was not.

**Binary is never text.** `res.text()` decodes a PDF into mojibake that has no tags, survives
`htmlToText`, clears the 120-character floor, and is then reported as `ok: true, via: 'direct'` — a
clean read. `unreadableAs()` (`server/sourceFetcher.ts`) refuses it by magic bytes, by content-type,
and by the density of replacement/control characters in the decoded text, in that order, because
content-type is often wrong or missing. A refused PDF is **not lost**: the direct rung fails, and
r.jina.ai extracts PDF text properly on the next rung.

**Two different dates, never merged.** `published` is what the page states about itself and is the
only basis for "when"; `retrieved` is just when this tool read the page. A page that states no date
gets `published="not stated by the page"` and the prompt forbids inferring one. A bare
`<time datetime>` is deliberately not read — on an article page it is as likely to be a comment.

**Truncation is disclosed, not silent.** The cap is 40k characters per source (raised from 12k,
which cut most long-form write-ups off mid-article) and is applied in exactly one place,
`fetchSource`, so every rung is capped alike. Whatever still overflows sets `truncated` and says so
in the prompt and the exported brief: the model must not report an absence in a document it only
half read.

**The source text is kept.** `server/sourceArchive.ts` writes the exact text the model saw to
`.runs/sources-<id>.json`, so the question "is this line in the script actually supported?" is
answerable after the fact. It is on disk rather than in the response because six sources at the cap
is ~240 KB that would otherwise ride in every research response, every CyberPipe job row, and every
plan and script body that echoes the dossier back. Same 7-day `pruneOldRuns` sweep as the journals.

**Depth is asked for in the prompt and measured in code.** `keyFacts` has a schema floor of 3 — only
enough to catch a degenerate one-fact response. The real target (`KEY_FACT_TARGET_WITH_SOURCES`, 8)
lives in the prompt, scaled by `targetDurationSec` when the caller supplies one, because a hard
`minItems` on a thin story does not produce research, it produces invention. The prompt's honest way
out is `researchGaps`: name what the script still needs and what would answer it. `measureCoverage`
(`server/researchCoverage.ts`) then counts what is actually cited, server-side, so thin research is
visible in `researchCoverage` rather than silently accepted — a model's own account of its sourcing
would itself need checking.

## Video assembly (`server/assemble.ts`)

Scene stills + narration → one MP4, by spawning the local `ffmpeg` (argument array, no shell). It is a module and a script, **not yet an endpoint or a CyberPipe stage** — nothing calls it with real assets yet.

```bash
npm run render:fixture                 # stub stills + sine-tone "narration" -> renders/fixture-stub-<ts>.mp4, no quota, no network
npm run render:fixture -- --720 | --vertical
```

- **Refuse, don't degrade.** `validateScenes` checks every scene before any encoding and reports *all* problems: a placeholder image, an SVG or non-image body labelled `image/png` (bytes are sniffed, not the label), the synthesized quota-fallback tone (`audioIsFallback`), audio under 0.5 s, non-16-bit-mono WAV, mixed sample rates. One bad scene fails the render with `AssemblyInputError.problems`.
- **Audio is joined once, in Node.** Each scene's PCM is padded with silence to a whole number of frames, everything is concatenated, and muxed with a single AAC encode (`loudnorm` to -14 LUFS) against stream-copied video segments. Per-scene AAC + concat adds encoder delay at every join and drifts. Verified on the 56.5 s fixture: audio and video are both exactly 56.500 s and each scene's silence starts within ~2 ms of the timeline's prediction.
- **The result's `scenes[]` (`startSec`, `audioSec`, `durationSec`, `frames`) is the real timeline.** Feed it to `retimeFromAudio` (`server/timeline.ts`) to replace the model's `durationEst` guesses and recompute chapters, mid-rolls and the audit; it refuses timings that don't match the scenes one-to-one by `id`, and drops `script.publish` (its description embeds the old chapter times — rebuild via `/api/publish-package`).
- **Captions** (`server/captions.ts`): pass each scene's spoken text as `captionText` (all scenes or none — a track with holes is refused) and the render also writes `<name>.en.srt`. Text is captioned verbatim (whitespace and `[S#]` markers cleaned, no word ever dropped — tested), split at sentence/clause boundaries into ≤ 2 lines of ≤ 42 chars, and spread across each scene's real speech window in proportion to how long each cue takes to say. Scene starts are exact; inside a scene it is an estimate with **no forced alignment**. Measured against macOS `say` speech (2026-09-21, 9 inner cue starts): median 0.29 s, worst 0.76 s, every error *early* (a caption appears just before the words, the safe direction). Re-check on real Gemini narration before trusting the constants in `speechWeight`.
- Input shapes are what the endpoints return: `imageUrl` is a `data:` URL, `audioBase64` is raw s16le mono PCM at 24 kHz (the WAV header is parsed if present). Output goes to `renders/` (gitignored; `CONTENTPIPE_RENDERS_DIR` overrides), written under a temp name and copied in only after `ffprobe` confirms one video + one audio stream, the frame size and the duration.
- Cost: 1080p stills with a 6 % push-in/pull-out took **0.29× the video's length** on this Mac (a 9-minute video ≈ 2.6 min). The zoom oversamples 2× to avoid jitter; `zoomOversample: 1` or `zoom: false` is faster.

**Known gaps, all deliberate for now:**
- **Captions are a sidecar SRT, not burned in; `onScreenText` and infographics are not rendered.** This Homebrew ffmpeg has no `drawtext` or `subtitles` filter (no libfreetype/libass — check with `ffmpeg -filters`). Burn-in means `brew install ffmpeg-full` (keg-only, so it does not replace this ffmpeg; pass its path as `ffmpegPath`; 47 dependencies) or a pre-rendered PNG overlay path — a decision, not a bug. Upload the `.en.srt` to YouTube as an English caption track.
- **Nothing generates the per-scene assets.** One `/api/tts` call per scene is ~51 calls for a 585 s script; the free-tier TTS quota has not been measured, and the text tier is ~20/day/model. Assets need to be checkpointed to disk (like `.runs/` does for scripts) so a quota hit resumes instead of restarting.
- `/api/tts` still uses one stock voice and a hardcoded "punchy infotainment" prompt (Tier 4).

## Two voices (`speaker`)

Every scene carries an optional `speaker`: `narrator` or `analyst`. ContentRender (`../ContentRender`) reads the video with two voices — the narrator tells the story, the analyst is a short reaction between narrator sections. Absent means narrator, so older scripts are unaffected.

- **Placed by code, not asked of the model.** `shared/speakers.ts`: every `ANALYST_EVERY`-th scene (6) except the last, so the analyst never opens or closes the video, never speaks twice in a row, and a script of 6 scenes or fewer has none. `generateSceneChunks` assigns it; each narrative chunk's prompt has a `VOICES` block naming the analyst scene numbers *in that chunk* and how to write one. `ANALYST_EVERY` is a starting guess (about one reaction a minute), to be tuned by ear.
- **Why it is not in `server/schemas.ts`:** the narrative pass writes 3 scenes per call and sees only the last 3, so it cannot judge how often the analyst has spoken; the chain's providers differ in how well they'd keep such a rule; and a new schema field runs into the size failure modes above. `speaker` is therefore deliberately absent from the schema (`src/types.ts` says so) and cannot be silently omitted.
- **`server.ts` rebuilds every scene from a fixed field list** after generation. A new scene field that is not added there vanishes from the HTTP response with no error. `e2e/contract.e2e.test.ts` ("TWO VOICES") guards this; it fails if the line is removed.
- **An analyst scene inherits the previous scene's `actPhase`.** Chapters are built from consecutive equal labels, so a label of its own would split the chapter it interrupts.
- **Audit:** `analyst-scene-too-long` warns above 30 words (the prompt asks for 12-25). Invented figures in a reaction are already caught by the dossier check, which covers every scene's narration whoever speaks it.
- **Live check, 2026-09-21** (17 scenes, two analyst scenes, every chunk written by `gemini-3.1-flash-lite` because nothing stronger was reachable): the mechanics work. The prompt's first version produced alarm words ("terrifying", "chilling") and a claim bigger than the dossier; the revised wording produced one measured, practical reaction, and one that read like narration (33 words) beside a narrator scene that spoke as the analyst. That is a sample of two on the weakest model — the voice quality is **not** established. Re-check with a stronger provider, and treat a run's analyst scenes as something to read, not trust.
- **Not done:** the canned fallback script has no analyst (the renderer refuses canned content anyway); the UI does not show `speaker`; `/api/tts` reads with one fixed prompt unless the caller sends `direction` (2026-09-26: an Audio Profile / Scene / Director's Notes block, `server/ttsPrompt.ts`, capped at 4000 chars) — ContentRender sends the analyst's directed prompt that way.

## Visual consistency: what's enforced, what isn't

The owner's stated bar (2026-09-22) is that character, background, cut and style consistency across a script is **non-negotiable**. A code review that day found the mechanism real but partial — only `styleAnchor` was enforced in code, three more were only requested in a prompt and could silently drift. As of 2026-09-24 all four are enforced in code, using the same pattern throughout: **ask the model for something, then verify or force it in code inside `applyVisualDirection`** — never trust prose compliance alone.

**Enforced in code, not just asked for:**
- `styleAnchor`. Takes the first non-empty `styleAnchor` produced by *any* art-direction chunk (in scene-number order) and force-overwrites every scene's `styleAnchor` with it (`canonicalAnchor`) — byte-identical across the whole script regardless of what an individual chunk's call returned.
- The flat `visualPrompt` field — the one field every non-layered consumer reads, and what `README.md` calls "the always-present fallback" — is built from `character + background + scene + styleAnchor` (`negative` stays out — separate field, an image API's negative-prompt parameter, never the positive prompt). A `NO_CHARACTERS_SENTINEL` constant keeps the model's "No characters in frame." placeholder out of that concatenation.
- **`promptAnchor` reuse.** `buildVisualDirectionSchema` (`server/schemas.ts`) asks each scene for a new `charactersInFrame: string[]` field (bible character ids actually in frame) alongside `visual`/`motion`/`citations` — deliberately a sibling field there, not added inside the shared `sceneVisualSchema`, which is also embedded in the narrative pass's fragile schema (see "Large response schemas..." above) and would have risked that ceiling for a field the narrative pass doesn't use. `enforcePromptAnchors` (`server/scriptPipeline.ts`) then checks, for every listed character id, whether the bible's `promptAnchor` is present in `visual.character`; if not, it's prepended. "Present" is compared through `normalizeForAnchorMatch` (NFKC, every dash and quote variant folded to ASCII, whitespace collapsed, case ignored): models write non-breaking hyphens (U+2011) and curly apostrophes into the bible and plain ones when they copy it, and an exact substring test called that a miss and put the description into the prompt twice (live run, 2026-09-24, scene 6). The anchor is guaranteed present regardless of what the model actually wrote.
- **Recurring backgrounds.** The same schema addition includes `locationId: string`, a slug the model invents per scene and is told to reuse when a story returns to a place. `applyVisualDirection` walks scenes in order and treats the *first* occurrence of a `locationId` as canonical: every later scene claiming that id gets its `visual.background` force-overwritten to match, the same override shape as `styleAnchor`.
- **Cut/shot rhythm and location continuity across chunks.** `buildPriorVisualContext` (`server/scriptPipeline.ts`) gives every art-direction chunk after the first a compact summary of everything generated so far: the running `visualType` tally (with an explicit nudge toward the documentary "at least half terminal/diagram/headline" target when short), every location established with its canonical background text, and the last 6 scenes' shot type/camera move — mirroring the narrative pass's existing `priorScenesContext` pattern. The prompt asks the model to vary `shotType`/`cameraMove` against that history and reuse a known `locationId` verbatim. This is generation-time steering, not a replacement for `timeline.ts`'s `no-pattern-interrupt`/evidence-mix audits, which still run unchanged after the script is finished.

**Place variety (2026-09-24).** The three mechanisms above made a place *consistent* but nothing made the video *varied*: a live script put one "split-screen terminal | void" canvas behind 7 of 10 scenes (3 distinct backgrounds), because the prompt called `background` "the environment" without saying a diagram is not a place, put no limit on reuse, and later chunks were not told how often a place had been used. Now: `background` may not contain composition, panel splits, overlays or on-screen text (those belong in `scene`); `locationId` must be a *place* (a diagram is set in a briefing-room whiteboard, a wall display, a desk — never a generic void), used for at most 2 scenes in a row and about a quarter of all scenes; `buildPriorVisualContext` shows each place with how often it has been used and lists any used 3+ times as spent (`PLACE_USED_UP_AT`); and `timeline.ts` raises `background-monotony` (**warn**) when one place fills more than 40% of the scenes (at least 4). Measured live on the same 10 narrative scenes, 3 runs: most-used place **2 of 10** every time (was 7), 5-6 distinct backgrounds (was 3), audit clear. One story, three runs, so re-check on other stories.

**Live-verified 2026-09-24** (forced through the real Gemini API, `LLM_PROVIDER_ORDER=gemini`, 12 synthetic scenes across 2 art-direction chunks on `gemini-3.1-flash-lite`, the other two `TEXT_MODELS` momentarily 503): no schema error at `maxItems:6` with the two new fields. The model genuinely reused all 3 established `locationId`s in chunk 2 without needing the code-level override to correct anything, shot types/camera moves showed real variety scene to scene, and every `charactersInFrame` claim already carried its anchor before enforcement ran. One live sample on the weakest model — a size worth re-checking on a stronger provider before leaning on it, same caveat as "Two voices" above.

Tests: `server/scriptPipeline.test.ts` — recurring-background force-match across 3 chunks, anchor force-splice (and no duplication when already present), an unknown `charactersInFrame` id skipped without throwing, `priorVisualContext` empty on chunk 1 and populated from chunk 2 on, the documentary shot-tally hint gated on tone, a journaled chunk still informing the next chunk's context after resume, and canonical values resolving by scene number rather than response order.

## Sound & edit pass (2026-09-26)

A fourth pass after art direction (`server/soundPipeline.ts`, wired in `/api/script`) writes what a sound designer and an editor decide: the music plan, sound effects, silences and transitions. It's **direction for a person editing in DaVinci Resolve with free library audio. Nothing renders sound**, and `server/assemble.ts` is unchanged (owner's decision: cue sheet, not auto-mix).

Why: the narrative pass used to write one `soundEffect` per scene as item 10 of 12. A live 10-scene run (2026-09-26, baseline in the commit) stacked 2-3 effects on **every** scene ("record scratch + glass shattering + sub-bass"). The art pass's free-text `transitionOut` produced nine names in ten scenes ("glitch-cut", "Shatter transition"...), with no reason behind any of them. There was no music at all.

- **Music plan: one call per script** (`generateScorePlan`, flat `buildScorePlanSchema`). The model gets acts, scene gists, mid-rolls and tone, and returns `musicCues[]` (scene range, role, mood, BPM, instruments, intensity 1-3, entry/exit, library search terms).
  - `normalizeScorePlan` clamps and sorts the ranges and trims overlaps. **Uncovered scenes are deliberate silence and are never filled.** A cue that spans a mid-roll is split there with a fade-out.
  - Cues hold scene numbers, not times: the brief derives times from `script.timeline`, so `retimeFromAudio` keeps them right.
- **Per-scene sound & edit, in chunks of `SOUND_SCENES_PER_CHUNK` (10)** (`buildSoundDirectionSchema`, flat). Fields: `sfxCue`, `sfxOnWord`, `sfxSearchTerms`, `ambience`, `silenceBeforeSec`, `transitionIn` (enum from `shared/sound.ts`), `transitionReason` and `audioBridge` (none | j-cut | l-cut).
  - The prompt explains every transition's meaning, and that most scenes get no effect (about 1 in 4, with the running count passed forward).
  - It avoids AI-video sound clichés, and names both libraries (YouTube Audio Library, Pixabay).
  - Chunk size 10 is a starting value: **re-verify live before raising it.**
- **Enforced in code (`applySoundDirection` / `toSceneSound`), not just asked:**
  - Stacked effects are cut to one (`cleanSfxCue`), and `sfxOnWord` is dropped if the word isn't in the narration.
  - Transitions are mapped onto the closed list (`normalizeTransition`: "Hard Cut" → `cut`). `whip` becomes `cut` in documentary tone.
  - Scene 1 is forced to `cut`, and the scene after a mid-roll is forced to `fade-to-black`.
  - **`motion.transitionOut` is set from the next scene's `transitionIn`** (one source of truth), and the last scene fades out.
  - The legacy `soundEffect` becomes the single cue or `""`. Its default in `server.ts` is now `""`, not "Subtle electronic pulse".
- **The narrative pass no longer writes `soundEffect`** (removed from the prompt and from `scriptSceneItemSchema`, which makes that fragile schema smaller). Older scripts still carry it.
- **Audits** (`timeline.ts` `auditSound`, run from `analyzeScript` because it needs the mid-roll markers):
  - `sfx-overused`: more than 35 % of scenes have an effect, or any effect is stacked.
  - `music-wall-to-wall`: music under more than 90 % of the runtime.
  - `transition-showy`: more than 25 % non-cut, not counting the forced ones.
  - `midroll-without-fade`: only once a music plan exists.
- **Journal:** `scorePlan` and `soundChunks` are checkpointed, and the progress object gains `soundChunksDone`. A failed chunk degrades as `generation.degraded`; strict mode rethrows retryable failures, like the other passes.
- **Brief:** a "Sound & edit" section with the music cue sheet, the effects/ambience/silence table, the non-cut transitions with reasons and J/L-cuts, mix levels and a licence log. Each scene's table shows its music, effect and cut.
- **Cost:** 1 + ceil(scenes/10) calls, so about 6 more on a 9-minute script.

**Writing fixes shipped with it:**
- `signatureIntro` is `''` for every tone. It used to be "Welcome back to Blast Radius..." for non-documentary scripts, while `intro-line-present` warned about that exact line.
- A `plainWords` rule in `shared/topicProfile.ts` now goes into the narrative prompt: technical terms get explained, and the word "CVE" is never used. A live script said "No patch. No CVE." in 14 scenes.
- The bare word is audited as `cve-jargon`, separately from real ids and scores (`severity-rating-shown`).

## Clip pass (2026-10-01)

The owner makes most of each video's picture by hand (image-to-video, 5 or 10 s clips; Kling until 2026-10-03, **Google Flow/Veo since** — Kling's free tier is too small and its free output can't be monetised) and adds narration, music and effects in DaVinci Resolve. One `motionPrompt` sentence per 12-15 s scene could not direct that, so a fifth `/api/script` pass cuts every scene into clips and writes each one's direction.

- **Timing is code's, always recomputed.** `clipTimings` (`shared/clipPrompts.ts`) splits `durationEst` into `ceil(d/10)` equal clips rounded to 0.5 s (12 s → 6 + 6, never 10 + 2: a 2 s clip shows nothing and costs a full generation). `sceneClips(scene)` recomputes timing and the narration over each clip (`narrationBeats`: whole sentences by their middle word, else an even word split) from the scene's *current* duration on every read, keeping only the stored creative fields. So a retimed scene still splits right, and after `scrubCveIds` `server.ts` re-runs `sceneClips` so no clip carries a pre-scrub CVE id (e2e "CVE SCRUB" asserts it).
- **The model writes only what needs judgment** (`server/clipPipeline.ts`, `buildClipDirectionSchema`, 6 scenes a chunk): per clip `action` (tied to that clip's narration), `camera` (exactly one move), `environment` (ambient motion), `endFrame` (the next clip starts from it). It sees the scene's visual layers, planned motion and the clip split. Clips come back by `clipNumber`; extra clips are dropped and a clip without action or camera falls back. Checkpointed as `clipChunks` (`clipChunksDone` in progress). A failed chunk degrades to clips built from `motion` (`source: 'derived'`, said in the brief and UI); strict rethrows retryable failures.
- **The prompt is assembled in code** (`clipPrompt`): labelled lines — start (clip 1 animates the still; clip 2+ continues from the last frame of the one before), Subject (the character layer, locked anchor included), Action, Camera (shot type + the move + easing), Setting (background), Atmosphere, a fixed motion-quality line ("Silent clip"), Look (the style anchor), Ends on. The narration is **never** in the prompt (a video model draws words). `clipNegative` = shared video failures (`CLIP_NEGATIVES`: morphing, flicker, garbled lettering, talking, lip movement...) + the scene's image negative. `klingLength` says make 5 or 10 s and what to trim to.
- **Where it shows:** a "Video clips (N)" subsection per scene in the export (header, narration over the clip, prompt, negative); copy buttons per clip in the script editor. The old one-line "Motion prompt" block left the export (the motion table stays); `motion.motionPrompt` is still what the in-app "Animate clip" button sends to a Hugging Face Space.
- **Backfill:** `npm run clips:add -- .runs/story-<slug>` runs the pass in-process on an existing story (no server needed; strict, journaled as `.runs/clips-<folder>.json`), rewrites `brief.json`/`script.json` (originals kept once as `*.before-clips.json`) and writes a fresh export. `--derived` makes no model calls. Calls outside a request have no purpose, so the reserved Gemini 3.8 Flash is not used.
- **No character names in picture prompts (2026-10-01).** Gemini refused an OnePlus clip ("That request looks like it goes against our terms"): the bible had named the researcher character after the real researcher ("Rasmus"), and the art and clip passes wrote that name into the image and video prompts next to a photorealistic, invented face. `scrubCharacterNames` (`server/characterNames.ts`) replaces each bible name with "the man" / "the woman" / "the person" (from the character's own description) in every picture field — `visual.*`, `visualPrompt`, `cinematography`, `motion.*`, the clips' creative fields — after art direction and again after the clip pass. Narration, on-screen text, infographics and `narrationBeat` keep the name: naming people there is reporting. Role labels ("The Representative") and one-letter names are skipped. Both prompts also tell the model not to use names. `npm run clips:add -- <story> --names-only` applies it to an existing story with no model calls.
- **Cost:** ceil(scenes/6) text calls (9 for 51 scenes). **Not live-verified on a whole new script yet**; first live use was the OnePlus backfill (2026-10-01).

## Picture prompts: clean plates, overlays, and what filters refuse (2026-10-01)

Gemini refused two OnePlus clips with "That request looks like it goes against our terms": scene 5 (a real person's name, see the clip pass section) and scene 46 (a still and prompt saying "LOCAL ATTACK VECTOR ONLY" and "threat"). **Google's Generative AI Prohibited Use Policy (updated 2024-12-17) forbids "circumventing safety filters"**, and Kling's terms say the same in substance, so nothing here disguises a request: it removes what a picture does not need. Everything lives in `shared/promptSafety.ts` and is applied where prompts are built, never to the stored brief.

- **Owner's call: text goes on in the edit, not into the AI picture.** Quoted lettering in the visual layers ('ROOT', 'LOCAL ATTACK VECTOR ONLY', dates) is lifted out (`stripLettering`) and listed per scene as "On-screen text (add in the edit)" with where it goes (`sceneOverlays`); the scene's `onScreenText` headline cards are also written as `exports/<brief>.overlays.srt` for Resolve's subtitle import. Image prompts become clean plates (+ `PLAIN_SURFACES`, worded positively). Why: AI stills garble letters (FLUX drew "LISER"), video models make them crawl, a baked-in typo can't be fixed, and the words are what a filter reads. Each lettered scene also gets `CLEAN_PLATE_EDIT_PROMPT` to wipe the words from a still already made.
- **Brand names → what a camera sees** (`genericBrands`, case-sensitive: "a OnePlus 15 device" → "a smartphone", Android → phone). Third-party marks are a known filter trigger.
- **Story meaning out of clip directions** (`dropStoryMeaning`): a sentence with a harm word (`HARM_WORDS`: attack, threat, malicious, exploit, vulnerable…) or about on-screen text is dropped; empty → the scene's `subjectMotion`, then a generic line. Image layers are trimmed more gently (`trimHarm`: a parenthesis, a trailing ", indicating …" clause, one half of a ";" sentence, then the sentence) so the picture survives.
- **Video negative = motion faults only** (`CLIP_NEGATIVES`): the style guide's "hooded hackers, skulls, villains" list belonged to the still and put those words in every clip request.
- **Fallbacks:** `clipPromptShort` (motion + camera only) beside every clip; the brief's guardrail note gives the ladder: short prompt → clean the still → other tool / free in-app "Animate clip" → still + zoom in Resolve. Never respell words or resubmit one refused prompt repeatedly.
- **Every caller gets it:** `/api/generate-image` and `/api/generate-video` run `safeImagePrompt` / `safeVideoPrompt` on whatever arrives, so ContentRender (which sends the flat `visualPrompt` and `motionPrompt`) gets clean plates without a change there. The clip pass prompt also asks for picture-only, text-free, brand-free directions.
- **Evidence shots keep their words** (`textIsSubject`): when quoted lettering sits in a sentence that frames it as the subject (focus, close-up, macro, centred, focal...), lifting it out would leave a close-up of blank paper and change what the shot shows (a version number, "LEGAL ACTION", a date). Those scenes keep their lettering in the image prompts (`evidenceText`: brands and harm notes still go, the quoted words stay) and get Nano Banana Pro; their labels are marked "in the picture"; the export tells the editor to try a slow-move clip, or, when the words themselves name harm (`letteringNamesHarm`: OnePlus 13, 14, 46), to use a zoom in Resolve and skip the AI clip. The image endpoint applies the same test to a flat prompt.
- **Meaning audit (owner asked, 2026-10-01):** the first version dropped any sentence with a harm word or about text. Diffing every prompt showed it cut scene 35's split screen in half (one "malicious") and emptied 33 clip lines, ten of them evidence close-ups. Now harm adjectives go word by word (`dropHarmAdjectives`), clip lines are trimmed clause by clause like image layers (`trimHarm`, which ignores words inside quoted lettering), and text-mention sentences stay. Result on OnePlus: 1 clip line emptied (pure meaning, nothing visual), 0 risky clip prompts, 20 evidence scenes.
- **Image tool pick follows the clean plate:** an evidence shot or lettering still asked for in words (a list of models, a document, a calendar) or 2+ characters → Nano Banana Pro; a clean plate → FLUX; the `headline/terminal/diagram` rule is gone (screen texture is fine from FLUX). OnePlus: 23 FLUX, 28 Nano Banana Pro.
- **Measured on OnePlus:** 0 of 94 clip prompts and 0 of 94 short prompts carry lettering, a brand or a harm word (was 16 with a brand, every one with the cliché negative). The narration, onScreenText and the stored brief are never changed by any of this. Not proven: that this clears every refusal; Gemini gives no reason. Tests: `server/promptSafety.test.ts` (live sentences as cases).

## Retention audit and publish package

`server/timeline.ts` is pure and deterministic — no model call, no quota. `/api/script` adds `timeline`, `chapters`, `midrollMarkers` and `qualityChecks` to the script: mid-rolls at ~2:30 and ~6:00 snapped to real scene boundaries (a semantic bonus for "after the problem is set up" / "before the fix"), **none and a warning if the runtime is under 8:00**, chapters grouped by `actPhase` (≥3, ≥10 s each, ≤12), and checks for missing hook, 30 s+ runs with no pattern interrupt, duration shortfall, narration that can't fit its scene, an AI-slideshow-risk evidence mix, a CVE id or CVSS score spoken or shown (`severity-rating-shown`), and **specifics in the narration or on-screen text (CVE ids, %, $, large numbers, versions) that are not in the research dossier**. The matcher compares whole canonical tokens (`specificKey`: `pct:83.5`, `usd:1500000000`, `ver:5.6.1`, `num:5:gb`), never substrings — an earlier `includes()` over a squashed blob let `45%` pass on `2045`, `CVE-2024-3094` on `CVE-2024-30945` and `5.6.1` on `5.6.10`. Kind and named unit are part of the claim (`%` ≠ `$`, GB ≠ TB), spellings of one claim are equal (`83 percent` = `83%`, `$1.5B` = `$1.5 billion`, `1,200,000` = `1.2 million`), and the dossier is tokenised field by field. On-screen coverage is `onScreenText` plus infographic title/badge/summary/steps/metrics; code snippets are excluded on purpose (terminal lines look like versions). Bare numbers, years and CVSS scores like `9.8` are still not specifics — only the patterns in `SPECIFIC_RE` are checked. The shortfall error fires below **0.92** of the requested runtime (it was 0.85; 0.85 × the old 540 s default was 459 s, under the 480 s mid-roll floor) and the default target is now 585 s. Durations are the model's `durationEst` until `retimeFromAudio` replaces them with the rendered video's (`script.timingSource: 'audio'`). Thresholds are named constants at the top of the file; they encode the spec's targets, not measured truths, and the 8:00 rule should be re-verified against YouTube's current policy.

**Tone is structure; the look is a separate axis (2026-09-28).** Every Blast Radius video is a Deep Dive Documentary with a cyberpunk-noir look. `isDocumentaryTone` gates the plan persona and example, the mid-roll hint, the bible's show line, the writer persona and the score register; the look is `CHANNEL_VISUAL_STYLE` in `shared/brand.ts`, applied to every video whatever the tone, with an explicit "never synthwave poster art" clause. Do not set `targetTone` to "Cyberpunk Drama" to get the look: that takes the infotainment half of all of those and changes nothing about the picture. `server/topicProfile.test.ts` pins the wording by hand, so changing the channel look must fail that test on purpose.

Documentary tone (`Deep Dive Documentary`) now actually changes the output: no `signatureIntro` (cold open), a calm outro, and tone-conditional plan / bible / scene prompts. The plan prompt's inline example used to be infotainment-shaped regardless of tone, and the inline example wins over instructions.

**`hookStrategy` is asked to name a deliberate mechanism (2026-09-24), not generic boilerplate** — a short taxonomy (curiosity-gap/open loop, in-medias-res cold open, contrast/reversal, ticking-clock) added to the `/api/plan` prompt, with all four inline examples' `hookStrategy` values tightened to instantiate one each. No schema change; unenforced prose, like `hookStrategy` always was. **Live-checked 2026-09-24** (one real `/api/plan` call): the model consistently returns a concrete, story-specific hook instead of boilerplate, but did not always literally name which mechanism it used the way the inline example models — a sample of one, on whichever provider answered, not proof either way. Nothing downstream parses this field, so it is a prose-quality nudge, not a guarantee.

`/api/publish-package` is a fourth small-schema pass. The model writes titles, thumbnail concepts, description copy and tags; code does the rest: title lint (≤70 chars, no ≥6-letter ALL-CAPS words, no emoji, banned clickbait phrases, no brackets, **no CVE id or CVSS score** (an error — see "No severity ratings on screen"), **figures must be in the dossier**), thumbnail lint, one feedback retry when fewer than 3 titles pass, a linter-chosen recommendation, chapters and mid-roll times from the timeline, and a description whose only URLs are retrieved sources — contact links are literal `{{PLACEHOLDER}}`s listed in `todos`, never invented.

### No severity ratings on screen (2026-09-22)

Blast Radius's audience is anyone curious about a hacking story, including people who know no tech, so the owner's rule is that **a video shows how serious a flaw was instead of rating it**. CVE ids, CVSS scores and "critical severity" labels stay out of the narration, `onScreenText`, infographics, titles, thumbnails and description copy. Severity comes through consequences instead: what an attacker could do, who and how many were exposed, how long it went unnoticed, how close it came. Where each part of the rule lives:
- **Script prompt:** a "SHOW THE DAMAGE, DON'T RATE IT" block in `generateSceneChunk`'s narrative prompt. The infographic example used to suggest "CVSS scorecards" with a `CVSS 9.8` badge and a `9.8 / Critical` metric. It now asks for an impact scorecard, and its example values are descriptions, not figures, so a model copying the example can't invent a score.
- **Enforcement:** `SEVERITY_RATING_RE` in `server/timeline.ts` matches the word CVE or CVEs, a CVE id, or CVSS. The audit raises `severity-rating-shown` as a **warn**, and `lintTitle` and `lintThumbnail` treat it as an **error**, so the publish package's one retry kicks in.
- **CVE ids are replaced in code (2026-09-24).** A live run still put "CVE-2014-0160 RESOLVED" in a badge and the id in an infographic summary, and a warning does not take it off the screen. `scrubCveIds` (`server/severityScrub.ts`), called in `/api/script` before the audit and before the journal keeps the script, replaces an id in narration, `onScreenText` and infographic title/badge/summary/steps/metrics with "the flaw" (case-aware; a bracketed id goes with its brackets). It discloses what it did as a **warn** check, `cve-ids-replaced` (CyberPipe's review shows only warn and error, and the wording around a replaced id can read oddly), and runs in linear time (an earlier version sliced the whole prefix per match: 800 KB of ids took 1.7 s). Code snippets and image/motion prompts are left alone, as the audit leaves them. `e2e/contract.e2e.test.ts` ("CVE SCRUB") guards the wiring.
- **Severity labels are flagged, not replaced.** `SEVERITY_LABEL_RE` (`server/timeline.ts`) catches a rating in words — "CRITICAL RISK", "high severity", "severity: critical", a bare "CRITICAL" badge, "9.8/10" — as `severity-label-shown` (**warn**). A live run put a "CRITICAL RISK" badge on screen and the id-only check said nothing. It is deliberately label-shaped ("critical infrastructure" and "8 out of 10 servers" pass) and has no clean stand-in, so a person rewords it. The title and thumbnail linters still use the id-only `SEVERITY_RATING_RE`.
- **Still allowed:** the research dossier keeps CVE ids, because they are facts and the specifics matcher still uses them. Tags may carry the id too, since some people search for it.
- The canned fallback's `CVSS 9.8` badge, metric and SVG text, which were invented numbers, are gone.

## Hook score and title/thumbnail pairing (2026-10-08)

Taken from the MIT-licensed [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) (commit `a2feb21`), owner's call: use its useful parts from the next video on. How to use them across a video's life (hook rewrite, Shorts, niche outliers, retention, comments) is the project skill `.claude/skills/blast-radius-youtube/`.
- **`server/hookScore.ts`** is a port of the pack's `hookscore.py` with `server/hooks.json` (its 21 formulas, copied unchanged); `server/hookScore.test.ts` pins it to the Python's numbers on 19 hooks. Five properties (specificity, address, stakes, curiosity, brevity), a verdict of 60 % mean + 40 % weakest, bands WEAK < 55 ≤ WORKABLE < 72 ≤ STRONG. **A heuristic:** its author found it separates bad hooks from real ones but barely separates a creator's hits from misses. JS regexes are ASCII where Python's are Unicode (noted in the file). It loads `hooks.json` by static import, because `npm run build` bundles to CommonJS, where `import.meta.url` is empty.
- **The audit scores scene 1** (`auditScript`): `hook-weak` (warn, with the weakest property and its fix) or `hook-score` (info). Not scored when `weak-opening` already fired. The OnePlus opening scores 29, WEAK, weakest stakes.
- **The script prompt's opening chunk** (`openingHookBrief` in `server/scriptPipeline.ts`) gives scene 1 three jobs: deliver on the title in the first sentence, tell the viewer as "you" what it means for someone like them (kept to what was possible or exposed, per CLAIMS THE DOSSIER CANNOT BACK), and leave one question open. It used to say only "write the hook first". Not live-verified yet: the next story is the first.
- **`npm run hook:score -- "<line>" | hooks.txt | .runs/story-<slug>/brief.json`** scores candidates by hand.
- **Publish package:** `lintPairing` warns `thumbnail-repeats-title` on a title whose `bestThumbnail` overlay shares a content word with it (plurals fold), and the prompt asks for overlays that add to their titles. A warning, so it only affects the linter's recommendation (fewer warnings win).

## Starting a story by hand (`scripts/story-start.ts`, 2026-09-29)

The story cycle starts **only when the owner starts it**; nothing is scheduled (the 08:00 `com.asitminz.storycycle` LaunchAgent was removed before it ever fired).

- **`npm run story:start`** reads `stories/next-story.json` (story text, source links, tone, target length, `storySlug`), calls `/api/research` → `/api/plan` → `/api/script` exactly as CyberPipe's `pipeline.py` does (strict header, same forwarding rules), then writes `.runs/story-<storySlug>/brief.json` (what ContentRender reads) and an export. It stops at the script: images, narration, clips and the bundle have human gates. Flags: `--dry-run` (config and server check, spends nothing), `--story <file>`, `--force` (ignore the cache). Env: `CONTENTPIPE_BASE_URL`, `STORY_DEADLINE_SEC` (21600), `STORY_HEALTH_WAIT_SEC` (180).
- **Every stage is cached** under `.runs/story-<storySlug>/`, so a re-run resumes and a finished story exits at once. A new story needs a new `storySlug`.
- **`npm run story:check`** runs the same script against `scripts/story-start.stub.mjs` on port 3199 with `scripts/story-check-fixture.json` (slug `stub-check`). Until `a1ee930` it used the real story file, so its stub output landed in the real story's cache and a real run then reported the story "already finished" with fake scenes. Keep the fixture's slug different from any real story's.
- **Do not use Node's global `fetch` for these routes.** It is undici underneath, whose default `headersTimeout` / `bodyTimeout` is 300 s; no route here streams, and `/api/script` runs far longer under quota pressure. Twice the server finished the script (journal `complete`) while the client reported `fetch failed` five times. A custom undici `Agent` passed as `dispatcher` does not work either: Node's internal undici rejects the npm package's (`invalid onRequestStart method`). `post()` therefore uses `node:http` / `node:https`, and only the per-route `AbortController` (`TIMEOUT_SEC`: research 900, plan 900, script 5400) limits a call (`a425e23`). ContentRender's `ContentPipeClient` got the same fix (`1053bc0`).
- **The server agent.** `deploy/com.asitminz.contentpipe.plist` (KeepAlive) is installed on the owner's Mac as `com.asitminz.contentpipe` and holds port 3000. It runs the code as it was at start: restart it after a server change (the owner does this; launchd changes are refused from an auto-mode session).
- **First real story (2026-09-30):** *How a Zero-Permission App Could Control Your OnePlus*, 51 scenes, ~610 s against a 585 s target, `generation.complete: true`, nothing degraded. The successful `/api/script` request was held open ~27 minutes. Brief: `.runs/story-oneplus-root-2026-09/brief.json`.

---

## Verifying changes

```bash
npm run lint       # tsc --noEmit — the baseline is zero errors (tests are type-checked too)
npm test           # unit tests (server/*.test.ts, node:test via tsx) — fast, no network, no quota
npm run test:e2e   # the real server against a stub Gemini, Pollinations and Hugging Face Space: 429/503/kill -9/resume/409/SSRF, strict TTS + image + video (~1 min)
npm run llm:check  # LIVE: every configured provider's key, model ids and one tiny JSON call (spends a fraction of a cent)
npm run story:check # scripts/story-start.ts against a local stub on :3199: the whole by-hand story flow, zero quota
```

`npm test` and the e2e spawn env both set `LLM_PROVIDER_ORDER=gemini` and an empty `LLM_MODEL_ORDER`, so a real provider key in `.env` or the shell can never be reached by a "no network" suite. Keep that when adding a test runner. To exercise the chain end to end without spending anything, point one provider at a local stub with `<ID>_BASE_URL` (e.g. `DEEPSEEK_API_KEY=x DEEPSEEK_BASE_URL=http://127.0.0.1:4599`) — it speaks plain OpenAI `/chat/completions`.

The SDK honours `GOOGLE_GEMINI_BASE_URL`, which is how `test:e2e` (and any ad-hoc check) exercises quota paths without spending quota: run the server with it pointed at a stub. Unit tests build fakes from **real captured bodies** in `server/__fixtures__/`; add a fixture when a new failure shape shows up live.

Then, against the live API:

```bash
PORT=3100 npm run dev

curl -s -X POST localhost:3100/api/research -H 'Content-Type: application/json' \
  -d '{"messageText":"...","sourceUrls":["https://..."]}' > /tmp/r.json

# then /api/plan with {researchData, targetDurationSec}, /api/script with {videoPlan, researchData}
# targetDurationSec defaults to 60 if omitted (short-form) — pass e.g. 585 (the documentary default) to exercise the
# chunked long-form path in /api/script instead of the single-chunk short-form one.
```

Check the server log for coverage lines — `[Production Bible] N character(s) defined`, `[Script Agent] generated N/M scenes across K chunk(s)`, and `[Art Director] visual direction applied to N/M scenes across K chunk(s)`. Partial coverage means a pass (or one chunk of it) is degrading — and the response says so itself: `generation.complete` / `generation.degraded[]`, plus `qualityChecks` for everything the audit found.

Then confirm structure holds:

```bash
python3 -c "
import json; d=json.load(open('/tmp/s.json')); sc=d['scenes']
print('visual:', sum(1 for x in sc if x.get('visual')), '/', len(sc))
print('anchors identical:', len({(x.get('visual') or {}).get('styleAnchor') for x in sc})==1)
by_loc = {}
for x in sc:
    loc = x.get('locationId')
    if loc: by_loc.setdefault(loc, set()).add((x.get('visual') or {}).get('background'))
print('each reused location has exactly one background:', all(len(v) == 1 for v in by_loc.values()))
bible = {c['id']: c['promptAnchor'] for c in d.get('characterBible', [])}
bad = [x['sceneNumber'] for x in sc if any(bible.get(cid) and bible[cid] not in (x.get('visual') or {}).get('character','') for cid in x.get('charactersInFrame', []))]
print('scenes missing a listed character anchor (should be empty):', bad)
"
```

---

## Security

The server binds **`127.0.0.1` by default** (`HOST` env to change it): the endpoints are unauthenticated and spend provider quota and money, and `/api/research` fetches arbitrary URLs. Set `HOST=0.0.0.0` only behind something that authenticates callers (Cloud Run / AI Studio). Source fetches pass the SSRF guard on every hop (see the rescue ladder above); `runId` becomes a filename, so it is validated against `^[A-Za-z0-9_-]{1,64}$`.

`.env`, `exports/`, `.runs/`, `renders/` and `firebase-applet-config.json` are gitignored. The repo is **public** — nothing with a real credential in it may be committed.

Firebase web config values are public by design (they ship in the browser bundle) but are kept out of the repo anyway; they load from `VITE_FIREBASE_*`. A Firebase API key was committed once and force-pushed out of history — treat that key as burned, and remember GitHub still serves orphaned commits by SHA after a force-push, so rotation matters more than history rewriting.
