# Verification record

All dates are 2026-12-18 (Asia/Shanghai). These checks were run during this conversation; this file records the commands and observed results. No request interception, fake Context, or manufactured provider response was used.

## Automated gates

- `node_modules/.bin/tsc --noEmit` → exit 0.
- `node_modules/.bin/eslint` → exit 0.
- `node_modules/.bin/vitest run --project unit` → 4 files, 16 tests passed (latest run; see the NearToken section).
- `node_modules/.bin/tsdown` → host `dist/index.js` and client `dist/client.cjs` built; publint reported no issues.
- `DSH_E2E_REQUIRED=1 DSH_E2E_DSH=… DSH_E2E_CHROMIUM=… node_modules/.bin/vitest run --project e2e` → 1 file, 4 tests passed (20.32 s latest). The E2E packs nothing: it links the checkout into a fresh `DSH_HOME`, starts the real DSH web server on an ephemeral port, opens it in Chromium, and drives the real settings UI. It covers search/filter, saving a test API key + enabling OpenAI, the generated `lobe-openai` profile in `cordis.patch.yml`, the official 模型 page row, and a 401 for an unauthenticated API request. It intentionally uses a fake provider key to exercise configuration only; it does not claim that key can call a provider.

## Manual checks against real DSH

- Fresh isolated DSH home: plugin loaded, locale and settings section registered, page rendered with zero console errors.
- Unauthenticated `GET /api/unified-provider/state` → HTTP 401.
- `POST providers/check` for `openai` with an invalid test key → `{"ok":false,"error":"https://api.openai.com/v1/models answered 401; check the API key"}` after about 0.5 s (real network call to OpenAI, not a fake).
- `POST models/fetch` with the same invalid key → HTTP 400 with the same upstream message.
- Existing `llm-pi-ai` profiles import (fresh home with a pre-written official `openai` profile and a custom-legacy `legacy-test` profile): `importedProfiles` retained both original route keys, mapped `openai` to provider id `openai`, kept `apiKeyEnv` references, and turned `legacy-test` into an enabled custom imported provider with a `legacy-chat` model. No secret value was copied.
- Official 模型 page: after enabling OpenAI from our API, the page shows the OpenAI row; opening its editor shows route `lobe-openai`. Editing its **API 地址** from `https://api.openai.com/v1` to `https://api.openai.com/v1/` and saving updated our state's `config.baseURL` through `settings/document-updated`; the value was restored afterwards.
- OAuth: for `chatgpt`, `githubcopilot` status reports `available:true`. `start` on ChatGPT auto-chooses device code (no login-method prompt), returns a real `auth.openai.com/codex/device` URL/code via the DSH authorization flow, and opens it in a browser window in the real UI; the attempt was cancelled and no account signed in. No real credential was created.
- Custom provider API round trip: create (`smoke-provider`, OpenAI-compatible, test base URL) → update name → delete; all 200 and the provider disappeared from state. `preview-custom` was also created through the same API earlier.
- Model reset and clear-remote endpoints returned 200. They were smoke-tested, not browser-driven.

## Not yet verified / not implemented

These gaps are recorded so the final report does not overstate coverage:

- Non-chat model connectivity checks/model listing are not implemented; the current discovery path covers DSH's configurable chat protocols.
- Special provider forms beyond OAuth (e.g. Bedrock AWS keys, Azure deployment fields, Cloudflare, Vertex, ComfyUI) are not implemented. Generic API-key/base-URL fields work for the four pi-ai-configurable protocols.
- Model batch select/toggle and drag sorting are not implemented.
- `settings.extendParams` is stored on custom/shadow model cards but is not translated into pi-ai runtime options.
- The E2E is not run on Windows in this session through the official global CLI wrapper; local execution used an environment wrapper around the Desktop CLI. CI is configured to run the same test with the npm CLI on Ubuntu/Windows/macOS.

## Reviewer follow-up (2026-12-18T15:10+08:00)

The independent trail review (same-vendor only; see below) found that the earlier OPEN row and this file under-stated the remaining gaps. Corrections:

- The model editor has no pricing fields, per-model sort control or batch selection/drag ordering. The earlier tab list omitted realtime; that is fixed in this commit and the realtime tab now appears when catalog has realtime models (5 in the current model-bank version).
- The required native-session availability of all configured models is not implemented. Of the 1,981 filtered models, 1,711 are type chat and 270 are type image/video/embedding/asr/tts/text2music/realtime/decision. Only chat models can enter the DSH chat selector. 23 of the 1,711 chat models declare imageOutput, but DSH llm-pi-ai throws UNSUPPORTED_CONTENT when replaying a structured assistant image output.
- `extendParams` is stored in model settings but is not read by the pi-ai profile builder. The E2E suite does not open the model editor, so this new write path was not exercised by E2E (tsc/lint/build and a manual page load did pass).
- The OAuth start/popup, profile-import, and official reverse-sync manual probes were run before commit 6e9d57c (Toast + model-bank migration). They were not rerun at current HEAD. The post-6e9d57c checks were the 3-test E2E, reset/clear and custom-provider API smokes.

### Why non-chat models cannot be native session models in DSH 0.3.0-rc.3

Evidence from the installed packages:

- `node_modules/@deepseek-ai/dsh-llm/lib/types/types.d.ts` defines `ModelModalityMap` with only `text` and `image` (accepted input modalities); `LlmAdapter.stream` emits text, reasoning, tool-call, and content-block chunks; the current production adapters declare text-only output.
- `node_modules/@deepseek-ai/dsh-llm-pi-ai/src/replay.ts:173` throws `pi-ai chat history cannot represent structured assistant image output` (`UNSUPPORTED_CONTENT`).
- The installed DSH package set has no image/audio/video/embedding generation service or client surface for model outputs; the session model picker is the chat `ctx.llm` adapter directory. Registering an image/audio/embedding model as a chat route would only fake selection and send the wrong payload to the wrong API.

Making all model types usable natively in sessions therefore requires a DSH core modality contract and UI (or a separate product surface such as tools), not a configuration-only plugin. We did not fake it.

## Post-review checks on current build (2026-12-18T15:17–15:20+08:00)

Run after the Toast/model-bank build (`6e9d57c`), realtime-tab fix (`f8ad404`) and review record (`d06a27e`):

- Expanded real DSH + Chromium E2E: **4 of 4 tests passed** (20.26 s). The new fourth test reloads into the real settings UI, opens an OpenAI model's editor, opens the official-menu 扩展参数 selector, selects `启用深度思考`, saves, and reads `settings.extendParams` back from `GET /api/unified-provider/state`. This verifies the editor and store path; it still does not claim the option changes pi-ai runtime behavior (it does not yet).
- OAuth (`chatgpt`) start/status/cancel was re-run against the current build: all HTTP 200 and the status carried the real `https://auth.openai.com/codex/device` URL/code; cancelled. No account signed in.
- Official 模型 page reverse sync was re-run: editing OpenAI's API 地址 to `https://api.openai.com/v1/` in the official editor changed our state `config.baseURL` to the same value while `enabled:true` and 50 overrides remained; a follow-up config call restored `https://api.openai.com/v1`. Browser console errors were empty.
- Import was re-run on current build with the import fixture's plugin state removed: both original profiles came back as `importedProfiles` (`openai` route, `legacy-test` route → `imported-legacy-test` custom provider), with their apiKeyEnv refs, base URLs, enabled states and the 50 OpenAI model overrides / 1 legacy-chat model preserved.

Remaining unchanged OPEN items: native session use of the 270 non-chat models; non-chat checks/fetch; special provider forms; batch/sort controls; extendParams runtime semantics; cross-vendor review.

## Official voice-input bundle ASR integration (2026-12-18T15:33–15:40+08:00)

- Installed `@deepseek-ai/dsh-experimental-voice-input-bundle@0.3.0-rc.3` next to our plugin in a new isolated `DSH_HOME` (`G:/Projects/_unified-refs/voice-home`) and started real DSH on port 3212.
- Configured an invalid OpenAI test key and enabled the OpenAI provider through our authenticated H3 API. The host registered the two enabled ASR models via `ctx.speechToText.register`.
- Opened DSH → 插件 → 语音输入 in Chromium. The official bundle's 识别服务 list now contains **OpenAI · Whisper 云端识别** and **OpenAI · GPT-4o Mini Transcribe 云端识别**, each reporting “云端语音识别已就绪”. Screenshot: `docs/assets/voice-input-providers.png`.
- This verifies registration, language/provider metadata and the official UI catalog. It does **not** verify a successful recognition: the key is a test value and no audio was sent. The actual transcription code posts WAV bytes as multipart to `<baseURL>/audio/transcriptions` and maps failures to `SpeechTranscriptionError` codes.
- Implementation: `src/service/speech.ts` and the `speechToText` registration hook in `src/service/providers.ts`; speech providers are registered only for enabled providers/models with configured credentials, updated/withdrawn when state changes or the speech service appears later.

## NearToken and the rejected media adapter (2026-12-18T16:20–16:31+08:00)

- The chat-type media adapter layer was removed on the user's explicit instruction: source, tests, route, generated API and build no longer contain it. Image/video/music remain configuration-only.
- NearToken was added as an ordinary enabled provider in the normal enabled-provider grid (no “首要” section or highlight), using the supplied 256px PNG logo (sha256 08c9ee1e…698a5).
- Isolated real DSH run for the missing NearToken state: card appears under 已启用服务商; detail shows only an install button in the login position (no command or instructional card). Clicking it used the DSH plugin-manager install path and added `dsh-neartoken` to that isolated profile; the panel then showed the login button. An earlier isolated probe clicked login and produced a real pending device code and neartoken.cc device link; cancel returned to idle. The final probe after removing the instructional card confirmed the missing state shows only the install button, and after clicking install dsh-neartoken hot-loaded and the detail changed to the login button. Two expected 404 responses are logged by the browser before dsh-neartoken is installed (status/models probing); no page errors were logged. The probe used temp DSH_HOME, not the user's real profile.
- A NearToken signed-in account/models path with a real credential was not exercised by this session.
- Cleanup note: the subagent's first isolated probe used the desktop `dsh` shim, which ignored its DSH_HOME and accidentally added `dsh-neartoken`, `dsh-taiwind` and `dsh-unified-provider` to the real web profile at 16:07. We removed all three with the official plugin remove and confirmed the manifest again lists only the two built-in bundles. No login was clicked there. Existing NearToken account files and all other profile settings were left intact.

- Review follow-up: the reviewer flagged that the NearToken switch only changed local state. It is now wired to `remote.pluginManager.setBundleEnabled('dsh-neartoken', …)` (and enable reuses the install/enable path). Typecheck, lint, build, unit tests and the installed-state login/cancel probe pass after that change; the switch action itself was not separately driven in the probe.
- Final verification after the last NearToken UI tweak: ESLint clean, tsc clean, unit tests 4 files / 16 passed, real isolated DSH E2E 4 tests passed (20.32 s). The fresh missing-state probe is recorded in temp/near-final-missing.log; its screenshot shows the install button replaced by the login button after hot install.

## Default URL full-range audit and UI fixes (2026-12-18T17:17–17:23+08:00)

- Before the fix, `defaultBaseURL` read only the first inline `baseURL` literal in each provider runtime module. 23 of 90 providers had no resolved default; this included OpenCode Go/OpenCode Zen/Kimi Coding Plan and providers whose runtime default is a variable or protocol-specific. The resolver now uses explicit overrides for `opencodecodingplan` (`https://opencode.ai/zen/go/v1`), `opencodezen` (`https://opencode.ai/zen/v1`), `kimicodingplan` (`https://api.kimi.com/coding`), `minimax` (`https://api.minimaxi.com/v1`), `moonshot` (`https://api.moonshot.cn/v1`), `aihubmix` (`https://aihubmix.com/v1`), `zenmux` (`https://zenmux.ai/api/v1`) and `ollama` (`http://127.0.0.1:11434/v1`); then runtime map; then a validated real URL from the provider card's `settings.proxyUrl.placeholder` (template/`your.` placeholders rejected). Google keeps the runtime `/v1beta` endpoint; Mistral keeps `/v1`.
- The catalog response now carries the resolved `defaultBaseURL`; the provider config form prefills it when no configured base URL exists. `baseURLDirty` compares against that effective URL, so a prefilled default does not need a separate save before checking. The generic `必须包含 http(s)://` hint was removed from the normal provider detail form (field-level validation on the custom-provider creation form was kept).
- Remaining 11 providers without a literal default are intentional: ChatGPT/GitHub Copilot (OAuth-native), Bedrock, Vertex AI, Azure/Azure AI, Cloudflare (deployment/gateway fields), Fal, ComfyUI, New API (must be supplied by the user) and Black Forest Labs. `vertexai` is used as the no-default endpoint projection test.
- Live DSH + Chromium check: OpenCode Go detail shows `API 代理地址 = https://opencode.ai/zen/go/v1`; the `必须包含 http(s)://` hint is absent; no console errors.
- Model-list “获取模型列表” button now keeps its label and width while fetching (only the icon becomes a spinner); measured bounding box before/after clicked: `{x:852,y:630,width:114,height:28}` both times.
- NearToken account card's `断开连接` button moved from below the balance to the right side of the top account row, per user screenshot.
- Gates after these last fixes: tsc clean; ESLint clean; unit tests 4 files / 17 passed; real-DSH Chromium E2E 4/4 passed in 20.69 s; isolated bundle rebuilt with publint clean.

## Correction (2026-12-18T17:42+08:00): default URL is a placeholder, not a saved value

The form shows the default URL as an input **placeholder**, not as a prefilled value. The provider config form now keeps the input value equal to `config.baseURL` only (empty when unconfigured), while `provider.defaultBaseURL` is rendered as its placeholder and still used as the effective endpoint by the host when no config baseURL exists. `baseURLDirty` compares against `config.baseURL`, so an untouched unconfigured field is not dirty and does not require saving. Live check on a cleared OpenCode Go provider: input value `""`, placeholder `"https://opencode.ai/zen/go/v1"`, no `必须包含 http(s)://` hint, fetch button unchanged; no console errors. The previous paragraphs in this file that say 'prefill' describe the rejected intermediate approach and are superseded by this correction.

## UI hiding for unsupported capabilities (2026-12-18T18:03+08:00)

The user asked that every DSH-unsupported feature be hidden by a documented constant in `src/config/constants.ts`, prefer frontend hiding and keep the page figures/logic. Implemented:

- `SHOW_MEDIA_MODEL_TYPES=false` → `isModelTypeVisible()` / `ProviderDetail` filter the model list to `chat` and `asr`. ASR stays visible because it is connected to the official `speechToText` voice-input service; image/video/embedding/TTS/text2music/realtime/decision are hidden from tabs, counts, search and rows (state and backend endpoints untouched).
- `SHOW_MEDIA_ONLY_PROVIDERS=false` → `ProviderGrid` hides catalog providers whose catalog/custom models contain only hidden types (e.g. ElevenLabs, Fal, ComfyUI, BFL). Providers with chat models remain. NearToken remains because it is an external chat provider.
- `SHOW_MODEL_TYPE_SELECTOR=false`, `SHOW_MODEL_CONTEXT_WINDOW_FIELD=false`, `SHOW_MODEL_MAX_OUTPUT_FIELD=false`, `SHOW_EXTEND_PARAMS=false` → `ModelEditor` hides the selector, both capacity inputs and the extend-params selector/chips. The state fields and save/projection logic remain.
- `NearTokenPanel` no longer renders the chat-model whitelist list, its heading/hint, model switches, model refresh state or calls to `/neartoken/models`; account/device-login/install/disconnect remain. Existing client helper/backend code for later use is not in the UI.
- Extension params remain stored but not wired into pi-ai; the editor hides preview-only controls.

Verification: tsc clean, ESLint clean, unit tests 5 files / 19 passed. Updated real isolated DSH+Chromium E2E 4/4 passed (19.93 s): checks that ElevenLabs card is absent and that the model editor dialog has no 扩展参数 / 模型类型 / 最大上下文窗口 / 最大输出 Token labels. The developer-visible probe for this change is not a signed-in NearToken probe; that path remains untested with a real credential.

## DeepSeek uses the official DSH provider (2026-12-18T18:08+08:00)

- User reported the official 模型 page contained both `DeepSeek API` (official, unconfigured) and a separate custom DeepSeek row created by our old `lobe-deepseek` `llm-pi-ai` profile. Fixed by routing our DeepSeek catalogue card onto DSH's own `deepseek-official` route and `DEEPSEEK_API_KEY` credential.
- `providerRouteKey('deepseek', …)` now targets `deepseek-official`; `syncChatProfile` and `buildChatProfile` never create an `llm-pi-ai` profile for it; `chatDirectoryEntries` no longer declares a second DeepSeek configurable provider. Startup migration removes the old `lobe-deepseek` profile, copies an existing legacy key (if any) to `DEEPSEEK_API_KEY` when that official ref is unconfigured, and stores `routeKey: deepseek-official`, `apiKeyRef: DEEPSEEK_API_KEY` in plugin state.
- Live preview verification: after restart the preview state had `routeKey=deepseek-official`, `apiKeyRef=DEEPSEEK_API_KEY`; the official 模型 page showed only the official `DeepSeek API` row and no custom DeepSeek row. Setting a test key via `POST /api/unified-provider/providers/api-key` for `deepseek` flipped that official row from `未配置 API 密钥` to configured; clearing the test credential with `null` restored `未配置 API 密钥`.
- Gates: tsc/lint clean, unit tests 5 files / 20 passed, real isolated DSH E2E 4/4 passed in 19.99 s, build/publint clean.

## DSH 0.4.0-rc.1 compatibility (2026-12-28)

- Reproduced the baseline refusal: with the released manifest (`engines.dsh: ^0.3.0-rc.1`), `dsh plugin --profile web add --ignore-scripts link:…` on `@deepseek-ai/dsh@0.4.0-rc.1` failed with `incompatible-version` (`requirements {"engines.dsh":"^0.3.0-rc.1"}`); no version exemption was used.
- Reviewed the upgrade guides shipped in `@deepseek-ai/dsh@0.4.0-rc.1` from `v0.3.0-rc.3` through `v0.4.0-alpha.3`. The plugin uses two changed surfaces: Cordis 4.3 associated service keys (`connection.authentication` → `connection:authentication`, `remote.pluginManager` → `remote:pluginManager`) and the pi-ai 1.11/1.12 model catalog. Other guide items (agent loop/factory, auxiliary models, forge services, workspace/files, session search/history, PTC, client commands, transcript width, LLM type-map declarations, workflow/Ralph removal) do not touch this plugin. The `pi-ai` 1.11 removal list does not intersect the OAuth-provider entries this plugin writes; regular providers use explicit route-level `api`/`baseURL` and model entries, so catalog removals do not block their resolution. Pre-existing differences between model-bank's GitHub Copilot model IDs and pi-ai's installed catalog (also present under DSH 0.3) were left unchanged as out of scope.
- `dsh-taiwind@0.4.2`, inserted by the plugin bundle patch, failed to activate on Cordis 4.3 with `TypeError: Cannot read properties of undefined (reading 'isolate')` because its own `inject` still used the dotted key. Upgraded to `dsh-taiwind@^0.5.0` (upstream releases the Cordis 4.3 fix, and its `engines.dsh` requires `>=0.4.0-rc.1 <0.5.0`). Development/E2E profile installs and `scripts/dsh.ts` now request `dsh-taiwind@^0.5.0`.
- Because `dsh-taiwind@0.5.0` and the migrated Cordis service keys require DSH 0.4, the plugin now declares DSH `^0.4.0-rc.1` only and drops DSH 0.3 support in `engines.dsh` and peer dependencies; README badges and architecture documentation were updated. All `@deepseek-ai/dsh*` development dependencies target `0.4.0-rc.1`, `@deepseek-ai/cordis` `~4.3.0`, `@deepseek-ai/schemastery` `~3.21.0`, `dsh-h3` `^0.5.0`, and `setup:dsh` installs `@deepseek-ai/dsh@0.4.0-rc.1`.
- Dependency correction (2026-12-28, post-review): an earlier revision of this branch kept `dsh-h3 ^0.4.0`; `dsh-h3@0.4.0` declares `engines.dsh >=0.3.0-alpha.1 <0.4.0` and does not support DSH 0.4. `package.json` now requires `dsh-h3 ^0.5.0`, `pnpm-lock.yaml` resolves exactly `dsh-h3@0.5.0` (integrity `sha512-ZAAtXqX2QUurR0Pr30ih6UsnTC6t66edSfOwW7PCOyvbUz100LydLQHew08eTgrXXZc6DTnE15f3sXWuB+OoVg==`; `engines.dsh >=0.3.0-alpha.1 <0.5.0`; peer `@deepseek-ai/dsh-host-webserver ^0.3.0-alpha.1 || ^0.4.0-rc.1`), and `pnpm-workspace.yaml` exempts `dsh-h3@0.5.0` from the minimum-release-age policy. T-130 published `dsh-h3@0.5.0`; no earlier `dsh-h3@0.4.0` validation result is relied on below—all gates and the isolated host run were repeated on the corrected lockfile.
- Automated gates on 2026-12-28 after the `dsh-h3@0.5.0` correction: `pnpm install --frozen-lockfile --offline` exit 0; `pnpm run lint --fix` exit 0; `pnpm run typecheck` exit 0; `pnpm run test -- --run` 8 files / 35 tests passed (unit 27/27, real isolated DSH 0.4.0-rc.1 + Chromium E2E 8/8, 34.5 s), with build/publint clean. E2E runs with `dsh-taiwind@0.5.0` and `@deepseek-ai/dsh-experimental-voice-input-bundle@0.4.0-rc.1`. The new E2E case creates a custom OpenAI-compatible gateway, saves and enables a chat model, updates its name, verifies `lobe-custom-e2e-gateway`, `e2e-chat` and the updated display name in `cordis.patch.yml`, then deletes it and confirms state and profile entry are gone.
- Manual fresh isolated DSH 0.4.0-rc.1 run after the `dsh-h3@0.5.0` correction (with `dsh-taiwind@0.5.0` and voice bundle `0.4.0-rc.1`): no activation warnings; unauthenticated `GET /api/unified-provider/state` returned 401; the 服务商 settings page rendered with the compiled Tailwind stylesheet (`style[data-plugin="dsh-taiwind"]` present, card computed `display:flex`). Screenshot evidence was captured in the workspace outside the repository.
- Real-host discovery probe repeated after the `dsh-h3@0.5.0` correction: created a custom provider at `https://api.deepseek.com/v1` with an invalid test key; `POST providers/check` returned 200 `{"ok":false,"error":"https://api.deepseek.com/v1/models answered 401; check the API key"}` and `POST models/fetch` returned 400 with the same upstream message, then the provider was deleted. `api.openai.com` was unreachable from this environment, so a successful remote model listing was not exercised; the path reaches the real upstream and maps its 401.
- NearToken probe: the migrated client remote was invoked through the real DSH 0.4.0 Plugin Manager (it returned a structured management error rather than `plugin-manager-unavailable`). In this isolated run pnpm resolved `dsh-neartoken@0.32.1` (while the registry dist-tag latest is `0.33.0`), and DSH rejected that version with `incompatible-version` (`engines.dsh: ^0.3.0-alpha.1`), which the UI displayed. No NearToken sign-in was performed; retry install with `0.33.0` or after the release-age window.
- Not verified in this environment: model inference with a real provider credential, successful audio transcription, and a completed OAuth sign-in; these require credentials/audio absent from the isolated tests.
