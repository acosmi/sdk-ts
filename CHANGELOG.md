## 2.20.2

- **发布链升级与开发依赖清扫（零运行时行为变化）**：
  - 发布工作流切换至 npm OIDC Trusted Publishing（`npm publish --provenance --access public`，不再依赖静态 `NPM_TOKEN`）。
  - 随本版收口开发依赖安全更新（`vitest` / `vite` / `markdown-it` / `js-yaml` / `brace-expansion` / `esbuild` 等，详见 `76e6e62f`）；零运行时依赖与公开 API 签名均未变化。

## 2.20.1

- **令牌端点的 429 不再清空本机凭据。** 限流在授权逻辑之前就把请求拒掉，刷新令牌按构造没有被轮换；但 429 的响应体不是 OAuth 形态（网关业务形态是 `{"code":429,"message":…}`），旧版读不到 `error` 字段，于是落进「刷新结果未知」，把 `tokenSet` 清空并置 `reauth_required` —— 用户看到「登录状态已过期」，而服务端那枚刷新令牌其实完好。现在 `refresh()` 先看状态码：429 一律判「未轮换」，不解析响应体（体可以是任意形态，甚至不是 JSON）。
- **刷新被拒但未轮换时按刷新令牌退避。** 以下两种拒绝都视为「未轮换」：上面的 429，以及原有的 `temporarily_unavailable` / `server_error` + `rotationOutcome: "not_committed"`。凭据原样恢复到发起刷新前的状态，同一枚刷新令牌在本 `CredentialLifecycle` 内按 5 s → 10 s → 20 s → 40 s → 60 s 退避；服务端给了 `Retry-After`（秒数或 HTTP 日期）就取两者较大者，`Retry-After` 本身封顶 300 s。退避期内：
  - 访问令牌仍有效（只是进了提前刷新的 5 分钟窗口）且不是被服务端拒掉的那一枚 ⇒ 照常返回它；
  - 访问令牌已过期，或调用方正是因为它被拒才来要新令牌 ⇒ 直接抛 `refresh_temporarily_unavailable`，**不发 HTTP**。
  - 并发调用方共享同一次拒绝：等在 `refresh_dispatched` 上的调用方醒来后读到退避，不再各自重发刷新。
  - 刷新成功（或别的进程轮换出了新的刷新令牌）即自然解除。退避状态只在进程内存里，不跨进程、不落盘。
  2026-11-09 生产数据库故障期间，旧版的零退避让单台桌面在 137 分钟里发了 708 次刷新，其中一个 60 秒窗口 31 次，撞上令牌端点每 IP 30 次 / 分钟的限流，而那个 429 又被判成「结果未知」清掉了本机令牌。
- **恢复凭据时的存储失败不再连带清空凭据。** 旧版把「未轮换」分支的恢复写入放在总 `catch` 里，那次写入若因存储故障失败，会接着落进「结果未知」分支再写一次清空。现在只有「没有拿到答复 / 答复不可读」（网络错误、超时、成功响应缺字段）才判结果未知，服务端明确说了什么与之分开处理。
- **行为变化**：此前「未轮换」的拒绝无论访问令牌是否仍有效都会让本次 `ensure()` 失败；现在访问令牌仍有效时本次调用成功返回它。`invalid_grant`、`invalid_client` / `invalid_scope` / `unsupported_grant_type` 与其余未知答复的处理逐字不变。

## 2.20.0

- **订阅双池展示契约（追加式，方案 D-14）**：`QuotaSummary` 新增两个可选字段，`ManagedModel` 新增一个可选字段，全部**纯类型面追加**，运行时代码零改动 —— `getQuotaSummary` / `listModels` 历来原样透传网关响应体，2.19.6 的调用方式一字不改仍然成立。
  - `QuotaSummary.freePool?: QuotaSummaryFreePool` —— 付费合同随每个订阅周期自带的**精选免费池 F**：`quota` / `used` / `remaining`（**微 Credits**，÷1000 = Credits）、可选 `expiresAt`、`unit: 'MICRO_CREDIT'`、`eligibleModels: string[]`（池类 FREE ∪ 仍在限免期的 PROMO_FREE 的 model id，可以是空数组）。F 只能被这些模型先扣，用完后同一请求自动溢出扣付费池 P。**`subscriptionPool` 语义不变，恒为付费池 P。**
  - `QuotaSummary.creditUnit?: 'OFFICIAL_CNY' | 'COST_CNY'`（导出类型 `QuotaSummaryCreditUnit`）—— 本响应所有 Credit 数值的计量口径：`OFFICIAL_CNY` = 新合同（1 Credit = ¥0.000001 官方价），`COST_CNY` = 老合同（成本口径）。
  - `ManagedModel.freePoolEligible?: boolean` —— 该模型此刻是否有资格先扣 F，用于模型选择器的「精选」角标；限免到期会随时间翻转。
- **缺席语义（三个字段都适用，不可当 0 / false 读）**：`freePool` 缺席 = 老合同（没有 F）**或**老网关（不认识 F）；`creditUnit` 缺席 = 老网关，不能默认成任一取值，尤其不能默认成 `OFFICIAL_CNY` 去乘 ¥ 单价；`freePoolEligible` 缺席 = 老网关，只在 `=== true` 时画角标。把缺席画成「精选额度 0 / 已用满」是在向老合同用户断言一件不存在的事。
- **`freeTier` 保留原语义、退出展示分区职责**：`ManagedModel.freeTier` 仍是「PLAN:FREE 档 allowedModels 内」这一静态分类，字段与取值一字未动（老客户端零破坏）；文档注释改为明示「哪些模型先扣精选免费池」由 `freePoolEligible` 表达，两套集合可以不一致，新代码不要再用 `freeTier` 分区或打角标。`QuotaSummary` 的注释同步澄清：`freeTotalEtu` / `freeBuckets` 是 GENERIC 赠送桶，**不是** `freePool`，两者不可相加。
- 新增跨语言契约 fixture：`test/fixtures/quota-summary.{two-pool,legacy}.json`（`GET /api/v4/entitlements/quota-summary` 完整响应体，以网关 `buildQuotaSummary` 当前实际产出的全部字段为底）与 `test/fixtures/managed-models.{two-pool,legacy}.json`（目录条目 `freePoolEligible` 的 true / false / 缺席三态），配套 `test/quota-summary.two-pool.test.ts`。Go / Rust SDK 持有同字节的副本，Go 网关与 CrabCode 以它为准。
- 文档：README 更新历史与「当前版本」行（此前停在 2.19.5）同步到 2.20.0。

## 2.19.6

- `QuotaSummarySubscriptionPool` 追加三个可选字段 `boosterRemaining?: number` / `boosterCount?: number` / `boosterNextExpiresAt?: string`，描述订阅池里由**加油包**贡献的那一部分：网关 `quota_summary.go` 在既有那一次 alive 遍历里，对 alive 的 COMMERCIAL 桶中 `sourceType === 'booster_pack'` 的行求和（`boosterRemaining`，单位同 `unit`，即**微 Credits**，÷1000 = Credits）、计数（`boosterCount`，一行 = 一个加油包）、并在这些 alive **限期**桶里选举最早到期时刻（`boosterNextExpiresAt`，ISO-8601）。加油包是「加总额度」的产品动作，与只清 5 小时 / 7 天窗口、对额度池零交互的**重置卡**是两笔账，展示端不得互相替代。
- **三个字段的缺席语义**：缺席 = 老网关（扣费通还没在 `/api/entitlements/buckets` 上下发 `sourceType`），**或**此刻一个 alive 加油包都没有 —— 两种都**不可当 0 读**。网关一行都认不出时三个键一起不下发，绝不写 0；写 0 等于在老网关上向用户断言「你没有加油包」，而真相是客户端不知道。展示端的合同是「三个字段齐全才渲染副行」。`boosterNextExpiresAt` 另有第三种缺席可能：加油包确实存在、但全是永久桶（不参与到期选举，与 `expiresAt` 同口径），此时 `boosterRemaining` / `boosterCount` 仍在场。
- **零破坏性变更**：纯类型面追加，无运行时代码改动。`getQuotaSummary` 历来原样透传网关响应体，2.19.5 的调用方式一字不改仍然成立。

## 2.19.5

- `StreamError` 新增 `serverRetryable?: boolean` 与 `retryAfterSecs?: number`（追加字段，解析点仍只有 `parseStreamError` 一个，`/chat` 线 `event: failed` 与 `/anthropic` 线 `event: error` 同表）。`serverRetryable` 是帧上 `retryable` 的**原值**，不与 `requestDisposition` 合取：既有的 `retryable` 是两者的合取，而流内错误帧并不总下发 `requestDisposition`，于是「服务端明说可以重试」会被合取成 `false` —— 两端各自正确，合起来恒否，消费方分不出「服务端明说不可重试」（一票否决）与「服务端没说」（该回落到本地分类表）。`retryAfterSecs` 只收**有限非负数**，`null` / 负数 / NaN / Infinity / 非数字一律 `undefined`：宁可不给，绝不编造等待时间。两个字段缺席即 `undefined`，绝不补默认值；`retryable` 的合取语义一字未动。
- 新增导出 `isStreamError(err): err is StreamError` —— `name === 'StreamError'` ∧ `errorCode` 是字符串的**结构**判据。消费方在 worker / `vm` 上下文里，或 SDK 被打进第二份 bundle 时，`instanceof StreamError` 会静默为 `false`，症状与「这段分类代码压根没写」逐字相同。`HTTPError` 也带可选 `errorCode`，靠 `name` 分开。
- 新增 `ChatStreamOptions`，作为 `chatStream` / `chatMessagesStream` 的**末位**可选实参。`requestTimeoutMs` 声明这一次流的总时长安全网（从开始迭代算起，与调用方 `signal` 先到者生效，`break` 提前退出也会释放计时器）；`onResponseHeaders` 在拿到响应之后、判断 `resp.ok` **之前**交出整份响应头，用于读网关随头下发的流控提示（如 `X-Acosmi-Stream-Keepalive`，秒）—— 那个数只在头里，等流内事件时已经晚了，而最需要它的恰恰是一个事件都不来的流。与既有两个流式回调同构：旁路信号，回调抛错被吞掉且不中断流；401 刷新重试后由真正开始流的那次响应触发。
- `FileTokenStore.withLock` 不再把 Windows 的 delete-pending 当成致命错误。NT 在 `unlink` 之后、最后一个句柄关闭之前把文件置为 `STATUS_DELETE_PENDING`，这期间 `open(lockPath, 'wx')` 抛的是 `EPERM`（实测原文 `EPERM: operation not permitted, open '...tokens.json.lock'`；`EBUSY` 是同机理的第二种表现）而**不是** `EEXIST`；判据只认 `EEXIST`，于是同一把锁上的一次正常交接被 `throw e` 报成永久失败 —— 同进程 5 个并发 `withLock` 就能稳定复现，受害者是 refresh token rotation 那段临界区。现在「锁被占」的判据是 `EEXIST` ∪（`win32` 且 code ∈ {`EPERM`, `EBUSY`}），命中后者时**跳过 stale 检测**直接退避重试（delete-pending 的文件 `stat` 要么失败要么给出前一持有者的旧 mtime，两种都会把「正在消失的锁」误判成「崩溃残留」，而 `stat` 失败那条腿是 `continue`、不过 `acquireTimeoutMs` 检查，会退化成不退出的忙循环），重试仍受 `acquireTimeoutMs` 上界约束。`EACCES` **不在**这个集合里：它在 Windows 上更常见的产地是锁目录只读 / 被策略拒绝这类真配置错误，收进来等于把「立刻报 `EACCES`」拖成「30 秒后报 acquire timeout」。**非 Windows 平台控制流逐字节不变** —— POSIX 的 `EPERM` 同样是真权限错误，一律不收。
- **零破坏性变更**：前三项全部是追加式（新可选字段 / 新导出 / 末位新可选实参），2.19.4 的调用方式一字不改仍然成立。`requestTimeoutMs` 缺席或非有限正数时**不武装任何计时器**，与 2.19.4 逐字一致 —— 流式链路历来只受调用方 `signal` 约束（`CHAT_REQUEST_TIMEOUT_MS` 的注释此前误把两个流式方法也算了进去，本版同步勘误：那两条路径从来没有武装过它）。给历来无上限的流凭空补一道默认墙钟，第一个被杀的就是健康的长任务。

## 2.19.4

- Stop dropping the OpenAI-line streaming usage tail frame. With `stream_options.include_usage: true` the upstream sends content frames, then the `finish_reason` frame, then `{"choices":[],"usage":{...}}`, then `data: [DONE]`. The stream converter discarded every frame without `choices`, and it had already emitted `message_delta` (without usage) and `message_stop` on the `finish_reason` frame, so no OpenAI-line turn streamed through `chatMessagesStream` ever carried usage and consumers counted it as zero. The converter now records the usage object of any frame, with or without `choices` (later frames override earlier ones), and puts it in the `message_delta` that immediately precedes the single `message_stop`.
- Content blocks are still closed on the `finish_reason` frame, but when no usage has been seen yet, `message_delta` and `message_stop` wait for the first of: a frame carrying usage, `data: [DONE]`, or the end of the body. The new `OpenAIStreamConverter.flush()` emits that deferred close at end of stream; `chatMessagesStream` calls it when the body ends without `[DONE]`, and code that drives the converter directly should do the same. `flush()` never fabricates a close for a stream that never delivered `finish_reason`, and no path emits `message_stop` twice.
- The streaming usage mapping is exactly the non-streaming one: `prompt_tokens` to `input_tokens` and `completion_tokens` to `output_tokens`. Cached-token and reasoning-token details are neither mapped nor netted out; normalizing usage semantics belongs to the gateway. A count that is missing or not a finite number is omitted rather than written as 0. `OpenAIStreamChunk.usage` is now typed as `OpenAIStreamUsage | null`, with optional counts and the detail objects.
- Fix the `@acosmi/sdk-ts/adapters/openai` and `@acosmi/sdk-ts/adapters/anthropic` subpath entries, which threw as soon as they were loaded: `OpenAIAdapter is not a constructor` / `AnthropicAdapter is not a constructor` under Node ESM and CJS, `undefined is not a constructor` under Bun. Both adapter implementations took `ProviderFormat` from the adapters barrel, and the barrel constructs both adapters at module top level. With a subpath as the entry, the adapter module was evaluated first and pulled in the barrel, whose top-level `new` then ran before the adapter class had been defined. The root entry `@acosmi/sdk-ts` loads the barrel first and was not affected; the published 2.19.3 package fails the same way. `ProviderFormat` and `ProviderAdapter` now live in a leaf module that imports no adapter implementation, and every entry exports the same names as before. `test:pack` now also loads every `exports` subpath that declares an `import` or `require` condition, each in a fresh Node process, with `import()` and `require()` respectively; before, it only type-checked from the consumer side and never loaded any entry at runtime.
- Tolerate a stream `choice` that carries no `delta`. Some compatible implementations send `{"choices":[{"index":0}]}` to say "channel 0 is still there" on a frame with no increment; the converter read `choice.delta.reasoning_content` straight away, and the resulting `TypeError` tore through the whole `for-await` chain and failed the turn. Such a choice is now treated as an empty delta: zero events, no error, the stream keeps running, and `finish_reason` / `usage` on the same frame are still handled. `OpenAIStreamChoice.delta` is now optional, matching what the wire actually sends.
- Stop throwing on a non-streaming response that carries no `choices`. Both `parseResponse` and `parseOpenAIResponseToAnthropic` read `oai.choices.length` without a guard, so the whole response died - including the `id`, `model` and `usage` that had in fact arrived. Missing `choices` is now treated as an empty array on both paths: no content blocks, no error, `stop_reason` left empty rather than invented, and every other field converted as before. `OpenAIChatResponse.choices` is now optional. This is the fourth known site of one recurring mistake - a wire type declaring a key required that the wire genuinely omits - after `OpenAIStreamChunk.choices`, `OpenAIStreamChoice.delta` and `OpenAIChatResponse.usage`.
- Stop throwing on a non-streaming response that carries no `usage`. Both `parseResponse` and `parseOpenAIResponseToAnthropic` read `oai.usage.prompt_tokens` without a guard, so a response whose content, `finish_reason` and `tool_calls` were all perfectly usable was killed outright just because the upstream does not meter. Missing usage now counts as 0 on both paths and everything else converts as before; `OpenAIChatResponse.usage` is now optional.
- Fix block indexes when text arrives before `reasoning_content`. The thinking branch neither closed an open text block nor advanced the block index, so both `content_block_start` events landed on index 0 while the `textStarted / else if thinking` close only ever reached the text block - the thinking block was never closed. The thinking branch now mirrors the text and `tool_calls` branches and closes an open text block first, so at most one non-tool block is open at a time. This is the other half of the invariant the `thinking` then `tool_calls` fix established.
- Add `WindowLimitStatus.fiveHourSoftContinuing?: boolean`, the gateway's server-synthesized flag meaning the window is used up but the user's "continue" switch is letting requests through. New gateways always send it and older gateways omit it, so absence does not mean `false`. Type only.
- Add `WindowLimitStatus.inflightHeldCredits?: number | null`, the micro-Credits in that window currently held by in-progress requests and not yet settled. `usedCredits` counts settled usage only, while admission counts settled usage plus in-flight holds; this field is the difference. Absent or `null` means unknown (an older gateway, or the lookup failed), not 0; `0` means nothing is in flight. Type only.
- Add `QuotaSummary.subscriptionPool?: QuotaSummarySubscriptionPool` (`quota`, `used`, `remaining`, optional `expiresAt`, `unit`), derived by the gateway from alive COMMERCIAL buckets. Amounts are in micro-Credits (divide by 1000 for Credits). The field is absent on older gateways and when there is no alive paid bucket; do not read absence as 0. Type only.

## 2.19.3

- Surface gateway stream failures on the OpenAI line instead of crashing on them. The gateway emits its structured error frame with `event: failed`, but the OpenAI branch of `chatMessagesStream` captured the SSE event name and never read it, so the error frame reached the OpenAI chunk converter and died on `chunk.choices.length` - replacing the real upstream cause with an unrelated TypeError. That branch now routes `failed` and `error` frames through the existing `parseStreamError`, exactly as `chatStreamWithUsage` already did.
- Guard the OpenAI stream converter against data frames that carry no `choices` (gateway error frames, usage-only tail frames from some compatible implementations), and mark `OpenAIStreamChunk.choices` optional - the type declared it required while the wire genuinely omits it, which is where the TypeError came from.
- No behavior change on the Anthropic line, and no change to request building.

## 2.19.2

- Preserve catalog-supported low, medium, xhigh, and max thinking levels through both chat adapters.
- Deliver explicit thinking-off requests to compatible OpenAI gateways.
- Keep the credential and request-ID behavior shipped in 2.19.1.

# Changelog

All notable changes to `@acosmi/sdk-ts` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.19.1] - 2026-09-08 — 认证生命周期与上游错误归属修复

- 新增显式 `credentialMode: 'versioned'`，通过调用方提供的 `VersionedCredentialStore` 原子读写凭据。SDK 统一负责登录、身份确认、刷新和本地退出；多个进程同时刷新时使用同一份持久状态，刷新结果不确定时要求重新登录。
- 新增 `credentialRequestOwner`，将请求绑定到构造时的存储实例、登录会话和已验证身份。同一身份正常刷新继续可用，已退出或被替换的客户端不能借用另一个账号的凭据。WebSocket 票据、连接与晚到事件遵守同一归属。
- 新增 `logoutCredential(signal?, expected?)` 本地提交结果与独立远端吊销结果。过期的退出操作不能清除新登录；调用方可订阅不含凭据的状态通知。
- 新增显式 `credentialMode: 'external'` 与 `accessTokenProvider`，外部凭据不进入 SDK 刷新存储。非 legacy 模式将凭据限制在配置的同一源。
- HTTP 401 只有完整错误合同明确归属用户访问凭据、且请求未被接收时，才触发一次刷新和重试。提供商拒绝、已接收请求及缺失合同的错误不再被误当成登录过期。OpenAI 流式错误作为终态保留。

默认仍为 `legacy` 模式，现有存储接口继续可用。上述 401 判据适用于所有模式；旧网关未提供完整错误合同时，调用方会收到原错误而不会自动重放。启用 versioned 模式前，上游 OAuth metadata 必须声明 `crabcode_auth_contract_version=2` 与 `gateway_error_contract_version=1`；不支持时明确拒绝登录，不能静默降级。

## [2.19.0] - 2026-09-01 — 网关消费请求 ID 透出（跨系统关联）

**客户端的失败与上游的成功之间此前没有任何共同标识符。** 2026-08-31 事故里，GUI 上每次托管 WebSearch 都失败，而同一时刻上游 6 次搜索全部成功、6 条计费行已落库；定位花掉整场审计，因为只能靠时间戳与模型名人工对齐。网关现在把 `consumeRequestID`（即 `managed_model_usage_logs.request_id`，能 join 到计费行的那个键）放进 `X-Acosmi-Request-Id` 响应头，本版把它透出给消费方。全部改动 additive，旧调用点零改动。

### Added

- **`GATEWAY_REQUEST_ID_HEADER`** —— 头名常量（`'X-Acosmi-Request-Id'`）。**不是**网关的传输层 `X-Request-ID`：那一个独立生成、从不写进任何计费表，两者永不相等，混用的后果是恒空 join（不报错，只是下次事故照样查不动）。
- **`GatewayRequestIDCallback`** 与四个方法的可选回调形参 —— `chatMessagesStream` / `chatStream` 第 5 形参、`chatMessages` / `chat` 第 4 形参。与既有 `onUpstreamActivity` 完全同构：旁路信号、至多触发一次、消费方回调抛错被吞掉且不中断主链路。
- 流式路径在**首字节之前**触发，因此覆盖「流中段中断」「上游 200 但零事件」「HTTP 错误」全部形态 —— 而流内事件在「事件根本没来」的场景里恰恰不存在，那正是最需要诊断的那一种。HTTP 错误响应上同样触发（错误体未必带这个 ID）。

### 兼容性

旧网关 + 新 SDK：回调**一次都不触发**，流照常出（fail-open）。缺失或空白的头一律按"没下发"处理，**绝不合成占位值**。

### 回归闸门

- `test/gateway-request-id.test.ts` —— 11 例。正向对照两条：网关不下发时回调零触发（防"没头就编一个"）、ID 必须在第一个事件之前到手（防退化成从流内事件取值）。另含空白头、回调抛错、HTTP 错误、不传回调时逐字兼容，以及头名与网关侧常量逐字一致、且不等于 `x-request-id` 的契约断言。

## [2.18.0] - 2026-08-29 — `ManagedModel.thinking_levels` 类型面对齐

网关 `ManagedModelPublicResponse` 新增 `thinking_levels: []string`（升序档位 id，按「admin 声明 ∩ wire 层真投递」读时派生）。`listModels` / `listModelsWithStatus` 对 `ManagedModel` 本就原样透传（唯一归一化是 `input_modalities` → `inputModalities`），所以本版**只补类型面与文档**，零运行时改动。

### Added

- **`ManagedModel.thinking_levels?: string[]`** —— 该模型可选的思考深度档位 id，取值是 `ThinkingOff` / `ThinkingHigh` / `ThinkingMax`（`'off'` / `'high'` / `'max'`）的子集。字段名保持 wire snake_case，与同结构的 `supported_formats` / `preferred_format` 同风格（见 `src/models/types.ts` 文件头命名约定）。三态语义写进 JSDoc 与 README：`[]` = 该模型没有思考档（不渲染档位选择）；`undefined` = 上游未播报（旧网关），调用方必须按"未知"处理，**严禁**回落到自己推档或按模型名 substring 猜。公开方法签名零移除、零改名，旧调用方逐字节兼容。

### 回归闸门

- `test/list-models-thinking-levels.test.ts` —— `listModels` / `listModelsWithStatus` 在 `thinking_levels: ['off','high','max']`、单档子集、`[]`、字段缺失四种 payload 下的原样可读性；含"`[]` 与 `undefined` 不可互换"的正向对照（防把空数组当缺失处理的读侧漂移），以及"不因新字段而误伤 `inputModalities` 归一化"的共存用例。

## [2.17.0] - 2026-08-15 — 桌面 loopback OAuth state 全路径闸 + 端口确定性关闭

**回环监听在整个登录期间对本机任意进程开放，state 是唯一的门。** 2.16.0 及更早版本的桌面 loopback `authorize` 不生成也不校验 OAuth `state`（`af2daa0b` 已在源码补上核心校验，但从未发版）；且校验只覆盖"带 code"的回调 —— 携带 OAuth error 的回调**绕过 state 直接把登录结算成"用户已拒绝"**，本机恶意进程不猜任何秘密就能打断/塑形一次等待中的登录；重复 `state` 参数取首值即可蒙混（`?code=攻击者的码&state=<正确值>&state=x` 在旧实现下**成功登录到攻击者会话**）。本版把 state 校验提到 `/callback` 所有形态之前，并收紧为"恰好一个"。

### Fixed

- **`/callback` 全形态 state 先行校验** —— 成功回调、OAuth error 回调、畸形回调一律先验 state 再消费 code / 结算 denied。缺失、重复（含重复的正确值）、错值均以稳定错误码 `state_mismatch` 拒绝本次登录、返回安全失败页并关闭 listener；错误信息只描述形态，不回显 code / state / token / 完整 callback query。
- **"恰好一个 state"** —— `searchParams.getAll('state').length === 1` 且严格等值；重复参数不再因 `get()` 取首值而通过。
- **端口确定性关闭** —— `finally` 里在 `server.close()` 后补 `closeIdleConnections?.()`：Node 18 上 `close()` 不关浏览器残留的 idle keep-alive 连接，端口会滞留到对端松手；现在每条终止路径（成功 / 各类 state 失败 / 用户拒绝 / 超时 / 取消 / 浏览器打开失败）都以端口完全关闭收尾。

### 回归闸门

- `test/auth/desktop-loopback-state.test.ts` —— 十路终止矩阵：成功、缺失 state、错误 state、重复 state（异值与同值）、恶意先到回调后合法回调不能复活、用户拒绝（正确 state + OAuth error → `auth_denied`）、超时、取消（pre-aborted signal）、浏览器打开失败后手动回调仍可完成；每条路径断言**只结算一次**（事件流恰一条 error / 结果不可翻转）且**新连接最终被拒**（listener teardown）。对 2.16.0 实测：4 条缺口用例全红（其中"重复 state 首值正确"在旧实现下以攻击者 code 成功 resolve），6 条保行为用例双版本皆绿。

## [2.16.0] - 2026-08-06 — chat 超时预算真正下传 + 流式活性回调

**一个预算只有在被传下去时才存在。** `chat` / `chatMessagesAnthropic` / `chatMessagesOpenAI` 三条推理链路都用 `withRequestTimeout(CHAT_REQUEST_TIMEOUT_MS)` 建了 11 分钟的外层预算，却只把 `ctl.signal` 传给 `doJSONFullRaw` —— 后者的 `timeoutMs` 形参有 **30 秒**默认值，会**另建**一个计时器并恒先于外层触发。于是 v1.6.0 那次"调整为 11min 以容纳 DeepSeek 保活窗口"的改动，**一天都没生效过**，而它上方的注释还在声称它已生效。

这不是理论缺陷。生产网关单日 **29 条** latency 落在 27 831–30 046 ms 的 499（客户端主动断开），横跨 **4 个厂商 5 个模型**；受害最重的恰是各客户端的默认主循环模型 —— 也正是唯一拿到网关 11 分钟长首字节预算的那个 provider。它拿着最宽的服务端预算，死得最惨，因为杀它的计时器在客户端。真实用户主动取消的 latency 是随机的（1 294 / 1 575 ms），与这一串高度聚集的 30 秒在同一张表里一眼可分。

### Fixed

- **`chat` / `chatMessagesAnthropic` / `chatMessagesOpenAI` / `generateVideo` 显式下传 `CHAT_REQUEST_TIMEOUT_MS`** —— 与同文件 `embeddings` / `rerank` / `generateImage` 三个一直正确的兄弟调用对齐。`generateVideo` 此前连外层预算都没有，同样被钉在 30 秒；现按其直接兄弟 `generateImage` 的形状修复（单次网络操作，不另加外层 controller）。
- **`Client.chat` 上方那条 v1.6.0 注释重写** —— 它描述的是一个从未交付的行为。注释与实测冲突时以实测为准，且必须同 PR 修掉；留着它就是给下一个读代码的人埋雷。

### Added

- **`CHAT_REQUEST_TIMEOUT_MS` 导出** —— 供回归闸门按**符号**断言，避免测试抄字面量后与真源各自漂移（抄件断言恒绿 = 零覆盖）。消费方要更短的预算传 `signal` 即可，`withRequestTimeout` 取二者先到者。
- **`UpstreamActivityCallback` + `chatStream` / `chatMessagesStream` 的第 4 个可选实参 `onUpstreamActivity`** —— 消费方的流空闲看门狗判据是"多久没收到事件"，但 SSE 上有两类**有字节、无事件**的情形对它完全失明：① 上游/网关推理前发的保活注释行被 `isSSECommentLine` 吞掉；② OpenAI 格式下 converter 对某些 data 行返回零事件。**心跳只有在抵达做判决的那一层时才叫心跳** —— 网关补心跳而 SDK 吞掉，等于没补。本回调对每一条 SSE 行触发一次（含注释行），早于任何过滤与解析；回调抛错被吞掉且不中断流（旁路信号不该有能力杀死主链路）。不传时行为逐字节不变。

### 回归闸门

- `test/chat-timeout-budget.test.ts` —— 四条链路的**行为**断言（活过 30 秒、死在 `CHAT_REQUEST_TIMEOUT_MS`），外加一条 **default-deny 结构闸门**：`doJSONFullRaw` 的每个调用点必须显式传预算，控制面端点要豁免须进具名 allowlist 并写明理由。附负向对照，防扫描器坏掉后闸门恒绿。
- `test/stream-upstream-activity.test.ts` —— 判据是"第一个事件到达前已有 ≥3 次活性"，只可能由 3 条保活注释行产生；刻意不用"活性次数 > 事件数"，那条在注释行根本没进循环时会假绿。

## [2.15.0] - 2026-08-02 — sources 四态分类与零结果契约

### Added

- **`classifySourcesEvent`** — 同时识别 SSE event name 与 JSON payload discriminator，明确返回 `not_sources`、`empty_sources`、`sources` 或 `malformed_sources`，不再把合法零来源与结构损坏混为同一个状态。
- **`SourcesEventParseResult` / `SourcesEventIssueCode`** — 为 JSON、数组、item、title、URL、snippet 和 session id 提供稳定机器码；未知额外字段保持兼容。

### Changed

- **`parseSourcesEvent` 保持逐行为向后兼容** — 保留既有宽松解析、`null` 条件和返回对象形状；新调用通过四态 API 获得严格语义，既有 `chatStreamWithUsage` consumer 零变化。

## [2.14.0] - 2026-08-02 — inputModalities 开放值域归一 (open modality domain)

模态标签的值域由**网关托管模型目录**持有，靠运营动作扩张（`video` 自 2026-06-20 起已是合法值），不靠发 SDK 新版。此前 SDK 在两处把它当成封闭集处理：`InputModality` 类型只列 `text|image`，且 `input_modalities`（snake_case）归一化分支按这份硬编码集裁剪数组——而 camelCase 分支从不裁剪。线上 wire 恒为 camelCase，所以那个过滤器从未真正执行过（死代码），但它把错误语义写进了契约。本版收敛为对称透传，并把数据字段的类型开放。

同一形态的封闭枚举在 CrabCode 客户端（Rust 侧）造成过真实事故：一行目录数据声明 `video`，整个网关模型列表在所有客户端上打空数周。**扩模态的次序是硬的：先客户端、再 SDK、最后网关白名单**。

### Changed

- **`normalizeInputModalities` 两分支对称** — snake_case 分支不再按 `{text, image}` 白名单裁剪，只做键名归一 + 剔除非字符串元素（畸形值）。camelCase 分支行为不变（本就原样透传）。**行为影响仅限**上游改发 snake_case 的假设场景；现网 camelCase 路径逐字节不变。
- **`InputModality` 加 `'video'`** — 该联合体现在的定位是「**查询用**的已知标签集」（`modelSupportsInputModality` / `findFirstModelByInputModality` 的 `modality` 参数），保留自动补全。
- **`ManagedModel.inputModalities` 类型放开为 `InputModalityTag[]`** — 数据字段照收目录里的任何标签，未知模态不再被类型谎报成不可能出现。既有消费方（`includes('image')` 族判定）零改动。

### Added

- **`InputModalityTag`（类型）** — 模态标签的**开放**值域（即 `string`；已知取值见 `InputModality`）。规则是「查询用 `InputModality`（有补全），数据用 `InputModalityTag`（照收未知标签）」。

## [2.13.0] - 2026-08-01 — 邀请奖励窗口重置券 (window-reset credits)

邀请奖励从"送 token"改为**送窗口重置次数**：被邀请人激活并达到用量门槛后给邀请人发一张重置券，每张可清空一次滚动窗口已用量（只动窗口用量原语，**月度额度池零触碰**）。SDK 加性新增总览查询与核销两个客户端方法，核销支持 `clientRequestId` 幂等键。全部加性，既有调用零改动。

### Added

- **`Client.getWindowResetSummary(signal?)`** — 查询当前用户窗口重置券总览（`GET /entitlements/window-reset/summary`）；返回 `WindowResetSummary`。`userId` 由网关从鉴权态解析，客户端永不传。用于个人中心邀请栏与 429 窗口限额弹窗展示「还剩几张券 + 最近到期时间 + 邀请进度」。
- **`Client.redeemWindowReset({ clientRequestId?, signal? })`** — 消费一张重置券清空当前滚动窗口已用量（`POST /entitlements/window-reset/redeem`），返回 `{ remaining }`（扣减后剩余张数）。**幂等键语义**：同一 `clientRequestId` 重放不二次扣券（网关按该键返回首次结果），网络重试 / 用户连点必须复用同一 ID，换 ID = 换一次真实扣券；不传则不幂等。业务错按 SDK 惯例抛 `BusinessError`（message 含机器码）：`NO_AVAILABLE_CREDIT`（无可用券）/ `NO_WINDOW_USAGE`（当前窗口无已用量，不扣券）。
- **`WindowResetSummary`（类型）** — `{ availableCount, nextExpireAt: string | null, totalGranted, totalUsed, qualifiedInvites, pendingInvites }`：可用券张数、可用券中最早到期时间（无券为 `null`）、累计发放 / 已用张数，以及邀请已达标 / 待达标数。

## [2.12.0] - 2026-07-11 — 5 小时窗口软限额 (windowOverridable + 继续开关)

后端把 5 小时窗口改为**软限额**：默认开启（到达 5h 仅提醒、自动继续消耗周配额），用户可关成严格模式（到达即等待恢复）；周窗维持硬限。429 响应体加性新增 `windowOverridable`（5h 严格模式=true，可续跑；周窗/显式禁止/灰度关=false，硬等待），额度总览加 `windowFiveHourContinueEnabled` 与 `WindowLimitStatus.overridable`，并新增设置「继续」开关的客户端方法。全部加性，向后兼容——旧字段/旧调用零改动，老网关不返回新字段时按硬等待处理。

### Added

- **`HTTPError.windowOverridable`** — 窗口限额 429 可否被用户「继续」开关豁免；`parseHTTPError` 解析顶层 `windowOverridable`。缺失（老网关）为 `undefined`，按硬等待处理。构造 options 加性扩展。
- **`isContinuableWindowLimitError(err)`** — `HTTPError` type guard：`isWindowLimitError(err) && err.windowOverridable === true`，即 5 小时软限额严格模式（可通过 `setWindowContinuePreference(true)` 后重发放行）。周窗/显式禁止/灰度关/老网关均为 false。
- **`getWindowLimitStreamDetails(err)`** — 从流式窗口限额产物（`StreamError` / `AgentRunStreamError` / 裸 payload）结构化读取 `{ windowKind, windowResetAt, windowOverridable }`；非窗口限额返回 null。
- **`AgentRunErrorPayload.windowOverridable`** — agent-run SSE error 事件可选可豁免性字段（`omitempty`，false/缺失=硬等待）。
- **`QuotaSummary.windowFiveHourContinueEnabled`（`boolean`）** — 用户 5h「继续」开关现值（true=软限额/默认；false=严格模式）；仅后端启用窗口限额时下发。
- **`WindowLimitStatus.overridable`（`boolean`）** — 该窗此刻可否被开关豁免（5h 软限=true，周窗恒 false）。
- **`Client.setWindowContinuePreference(enabled, { source?, signal? })`** — 设置当前用户 5h 软限额「继续」开关（`POST /entitlements/window-continue-pref`）；`userId` 由网关从鉴权态解析，客户端只传 `enabled` + 可选 `source`（web / crabcode-gui / crabcode-tui / dialog 审计用）。用于个人中心开关与 429 严格模式续跑。

## [2.11.0] - 2026-07-09 — 窗口限额 (WINDOW_LIMIT_EXCEEDED) 结构化承接

后端新增 5 小时 / 7 天滚动窗口 credit 限额：hold 失败返回 429 + 顶层 `errorCode:"WINDOW_LIMIT_EXCEEDED"` + `windowKind` / `windowResetAt`（`/chat` OpenAI 网关扁平形态与 `/anthropic` Anthropic 形态皆有），agent-run SSE error 事件与额度总览同步扩展。SDK 把机器码与窗口字段结构化透传，并顺带修复 `/chat` 网关错误形态 message 一直解析为空的历史缺口。

### Added

- **`HTTPError.errorCode` / `windowKind` / `windowResetAt`** — 后端业务机器码（响应体顶层 `errorCode`）与窗口限额字段（档位 `'FIVE_HOUR' | 'WEEKLY'`、预计恢复时间 ISO-8601 UTC）结构化上提；`parseHTTPError` 在任一错误形态下透传。构造 options 加性扩展，既有调用零改动。
- **`isWindowLimitError(err)` / `isWindowLimitStreamError(err)`** — 窗口限额识别：前者是 `HTTPError` type guard（结构化 `errorCode` 优先，message/body 含 `WINDOW_LIMIT_EXCEEDED` 子串防御兜底，覆盖后端部署版本错位期）；后者面向流式产物（`StreamError` / `AgentRunStreamError` / 裸 error payload，`code === 'window_limit_exceeded'` 优先 + 同样的子串兜底）。普通 429 rate limit 不误判。
- **`AgentRunErrorPayload.windowKind` / `windowResetAt`** — agent-run SSE error 事件可选窗口字段，事件解析（`normalizeError` 白名单 pick）透传，camelCase 契约主拼写 + snake_case 兼容兜底。
- **`QuotaSummary.windowLimits`（`WindowLimitStatus[]`）** — 额度总览新增滚动窗口限额状态：`{ kind: 'FIVE_HOUR' | 'WEEKLY', limitCredits, usedCredits, resetAt?: string | null }`；后端未启用窗口限额时字段整个缺失，向后兼容。

### Fixed

- **`/chat` OpenAI 网关错误形态 message 丢失** — `parseHTTPError` 此前只解析嵌套 `{error:{type,message}}` 形态；网关顶层扁平形态 `{code:429,message:"..."}` 的 message 恒为空、机器码只存活在 body 原串。现补顶层 `message` 解析（该形态无 error.type 来源，`type` 留空），非 JSON body / 空 body 行为逐字节不变。

## [2.10.0] - 2026-06-20 — 多模态向量 / 重排序 (qwen3-vl-embedding / qwen3-vl-rerank)

向量与重排序端点扩展为**多模态**（text / image / **video**），对接 DashScope `qwen3-vl-embedding`（多模态向量端点）与 `qwen3-vl-rerank`（原生 rerank 端点 + 多模态 content）。面向自建搜索引擎的图文 / 视频检索场景。计费口径不变（`total_tokens` 套 input 费率），上游模型名仍由管理员后台自填，不在 SDK / 网关硬编码。

### Added

- **`EmbeddingRequest.contents`** — 多模态向量输入：`MultimodalContent[]`（`{ text?, image?, video? }`）。与 `input`（文本线路）二选一；多模态托管模型用 `contents`。同时新增可选 `output_type` / `fps` / `enable_fusion` 参数。
- **`RerankRequest` 多态 query / documents** — `query: RerankQuery`（`string | { text?, image? }`），`documents: RerankDocument[]`（`(string | { text?, image?, video? })[]`）；新增可选 `fps`（多模态视频文档抽帧率）。文本调用完全向后兼容（仍可传 `string` / `string[]`）。
- **类型** — `MultimodalContent` / `RerankQuery` / `RerankDocument`。

### Changed

- **`EmbeddingRequest.input` 改为可选**（`input?: string | string[]`）——多模态线路改用 `contents`。文本调用方无需改动（仍可只传 `input`）。

## [2.9.0] - 2026-06-20 — 向量 (Embedding) + 重排序 (Rerank) 端点 + listModels 全集模式

托管模型网关新增向量与重排序两类模型（上游接阿里云百炼 DashScope），SDK 订阅会员可经现有会员计费体系（Hold→Settle→Release，按 `total_tokens` 套 input 费率）直接调用。具体上游模型名（`text-embedding-v4` / `gte-rerank-v2` / `qwen3-rerank` 等）由管理员在托管模型后台自填，不在 SDK / 网关硬编码。

### Added

- **`client.embeddings(modelID, req)`** — 向量（同步，`POST /managed-models/:id/embeddings`）：请求 `{ input: string | string[], dimensions?, encoding_format? }`，响应为 OpenAI `/v1/embeddings` 标准格式（`{ object, model, data: [{ embedding }], usage }`，网关直通无包装）。仅 `capabilities.supports_embedding=true` 的模型可用。
- **`client.rerank(modelID, req)`** — 重排序（同步，`POST /managed-models/:id/rerank`）：统一扁平契约 `{ query, documents[], top_n?, return_documents?, instruct? }`，响应 `{ results: [{ index, relevance_score, document? }], usage, model }`（网关已把上游原生嵌套 / OpenAI 兼容扁平两线路归一化）。仅 `capabilities.supports_rerank=true` 的模型可用。
- **类型** — `EmbeddingRequest`/`EmbeddingData`/`EmbeddingResponse`/`RerankRequest`/`RerankResult`/`RerankResponse`。
- **`listModels` / `listModelsWithStatus` 新增 `opts.includeLocked`** — `true` 时请求 `/managed-models?picker=1` 全集模式：网关把越档模型作为 `Locked=true` 补回返全集，供 C 端选择器展示「付费订阅区」+ 置灰升级引导。缺省行为不变（只返有桶模型，向后兼容）。全集模式不写 `modelCache`，避免 locked 模型混入可用模型集。

## [2.8.0] - 2026-06-16 — 登录 302 重定向承接（successRedirectURL）

> 本条目为 2026-08-02 补记（发版时 CHANGELOG 漏记；事实源 = 独立仓 v2.8.0 tag / npm 2.8.0 / 父仓同步 commit `1f91c394`）。

### Added

- **`LoginOptions.successRedirectURL`（可选）** — 登录成功后的 302 重定向目标（issue C「302 重定向发版」承接）；不传时行为与 2.7.0 完全一致。additive minor，既有调用零改动。

## [2.7.0] - 2026-06-11 — 远控管理面补齐 + BYOK 密钥客户端 + Chat Bridge CRUD（Phase 7B）

补齐远控核心交互之外的全部管理面（此前下游 CrabCode 只能裸 fetch），新增 BYO 模型密钥客户端，落地 chat-bridge integration/credential 管理面 CRUD——云端控制台与下游调用的是同一组端点同一份租户隔离数据，天然互通。全部方法逐字段对齐 nexus-v4 handler 真实 wire 形状（契约 §12/§14/§18 附录 A）。

### Added

- **`agentRuns.list(opts?)`** — 调用者自己的 run 列表（`GET /agent-runs`，Phase 5C 控制台）：`runtime`/`status` 过滤 + `page`/`pageSize` 分页，信封 `{records,total,page,pageSize}`；run view 新增 `runtime`/`runner`/`adapter` 字段（标准 run 缺省），永不含 session token/policy/messages。
- **`agentRuns.submitPermissionResult(runId, {requestId, decision, reason?})`** — 远控审批决策回写（`POST /:runId/permission-results`）；decision 仅 `approved`|`rejected`（契约 §14），409 = 会话不可用。
- **`agentRuns.submitUserMessage(runId, {content, requestId?})`** — 会话中途追加用户消息（`POST /:runId/messages`，≤64KB，role 服务端硬编码 user）；返回服务端最终幂等键。
- **`agentRuns.revealRemoteToken(runId)`** — desktop launcher 一次性 session token（`POST /:runId/remote-token`，Phase 5B；仅 runner=desktop）；响应含 `workspace`（契约 §18.3 r4）。token 永不落浏览器存储。
- **`AgentRunCreateRequest.byokCredentialRef`** — BYO 密钥引用上 wire（`byok_credential_ref`，仅远控 + cloud runner）。
- **`client.crabcodeByok`（`CrabCodeByokClient`）** — BYO 模型密钥管理面（契约 §18.2，`/crabcode/byok-credentials`，`remote_control` scope）：`list`/`create`/`rotate`/`revoke`；明文一次性提交，响应恒 masked（ref+fingerprint）。新类型 `ByokProvider`/`ByokCredential`/`ByokCreateRequest`。
- **`client.chatBridge`（`ChatBridgeClient`，Phase 7B）** — 第三方聊天平台集成/凭证管理面 CRUD：`createIntegration`/`listIntegrations`/`getIntegration`/`updateIntegrationStatus` + `storeCredential`/`listCredentials`/`rotateCredential`/`revokeCredential`。请求体 snake_case（SDK 转换）、响应 camelCase（契约 §12 平面分化）；scope 三档 `chat_bridge:read`/`:write`/`:rotate`。新类型 `CreateIntegrationRequest`/`StoreCredentialRequest`。
- **metadata 约定键常量** — `AGENT_RUN_META_TITLE`/`AGENT_RUN_META_WORKSPACE`（契约 §18.3 r4：title 列表标题 / workspace 期望项目目录）。
- **远控管理面类型** — `RemotePermissionDecision`/`RemotePermissionResultRequest`/`RemoteUserMessageRequest`/`RemoteUserMessageAck`/`RemoteSessionTokenGrant`/`AgentRunListOptions`/`AgentRunListResult`。

### Deprecated

- **`ChatIntegration.configJson`** — 服务端从不返回该字段（model `json:"-"`，防 secret 误入后整体不外发），读取恒 `undefined`；写入走 `createIntegration({ configJson })`。

## [2.6.0] - 2026-06-04 — 会员订阅查询 + 后端契约类型修正 + WS 一次性 ticket 鉴权

新增会员订阅查询能力 + chat_bridge scope，并修正一批此前与后端不符（运行时即为 `undefined`）的计费/订单/钱包/余额/通知类型形状。**破坏性 = 类型修正**：被修正的类型字段名 / 类型发生变化，但它们此前本就拿不到正确运行时值，对真正生效的调用代码无功能回退。

### Fixed

- **`BalanceDetail` 形状对齐网关 `InternalBalanceResponse`** — 改为 `userId` / `tokenRemaining` / `tokenTotal` / `callRemaining` / `callTotal` / `entitlements[]`，与网关真实下发结构逐字段对齐（此前字段名与后端不符，`getBalanceDetail` 读出 `undefined`）。
- **`getOrderStatus` / `waitForPayment` 改用 `BuyResponse.paymentStatus`（修死循环）** — 旧实现读不存在的状态字段，`waitForPayment` 永远拿不到终态导致轮询死循环；改读 `BuyResponse.paymentStatus`。
- **`PayPayload.payMethod` → `paymentMethod`** — 字段名对齐后端，并补齐枚举值 `WECHAT_NATIVE` / `ALIPAY_PRECREATE` / `BANK_TRANSFER` 与 `deviceId` / `clientRequestId` 字段。
- **`TokenPackage` 对齐 `toProductView`** — 字段形状与网关 `toProductView` 输出一致。
- **`Order` 拆为 `BuyResponse` / `OrderListItem`** — 下单返回与订单列表项是两套不同形状，不再用单一 `Order` 混淆。
- **`WalletStats` / `Transaction` `amount` 由 `string` 改 `number`** — 与后端实际下发类型对齐（此前 string 假设导致消费方误用）。
- **consume-records 分页修正** — 网关已修为 `records` / `total` / `page` / `pageSize`，SDK 类型与解析同步对齐。
- **`EntitlementItem.createdAt` 改为可选 + 新增 `activatedAt`** — 与后端 optional 语义对齐。
- **`ConsumeRecord` 补缓存字段** — 补齐网关下发的缓存相关字段。
- **notifications WebSocket 改用一次性 `stream-ticket` 取代 URL `?token=` JWT** — 杜绝长效 JWT 经 query string 进入 nginx access log / 代理日志 / 浏览器历史的泄露面，同时修复 WS 鉴权链路。

### Added

- **`subscription.getMembership()` / `getSubscriptionTier()` / `subscriptionPrecheck()`** — C 端会员订阅查询：当前会员视图 / 订阅档位 / 升级前置校验。
- **auth `ScopeChatBridge`（+ `:read` / `:write` / `:rotate` 三子项）+ `chatBridgeScopes()`** — chat_bridge 第三方聊天平台桥接 scope（Phase 7B 后端落地配套）。
- **`ManagedModel` 档位门控字段** — `locked` / `freeTier` / `minPlanTier` / `chatRuntimeSupported` / `defaultToolIds`，供 C 端聊天模型选择器按会员档位加锁 / 分区。

### Deprecated

- **`subscription.listUserSubscriptions`** — 改用 `getMembership()`。
- **`ModelCoefficient` / `listCoefficients`** — 系数退役，端点恒返回空。
- **`ManagedModel.pricePerMTok` / `isDefault`** — 公开端点不返回这两个字段。
- **notifications `registerDevice` / `unregisterDevice` / `list` + `updateNotificationPreference`** — 标 `@experimental`（网关当前无对应端点）。

### Breaking（类型修正）

- 上述被修正的类型形状（`BalanceDetail` / `Order` → `BuyResponse`·`OrderListItem` / `OrderStatus` / `TokenPackage` / `PayPayload` / `WalletStats` / `Transaction`）此前与后端不符——运行时即为 `undefined` 或错配。修正后字段名 / 类型发生变化（故标 minor 内的破坏性类型修正）；按新形状重新读取即可，对此前依赖错误字段的代码本就无有效运行时数据。

### Docs（文档准确性修正）

- **额度单位双体系文档化** — 计费/订阅域所有 `token*` 字段（`tokenQuota`/`tokenRemaining`/`tokenUsed`/`tokenTotal`）单位取决于权益是否付费：**免费档 = 原始 Token（TK 体系）**，**付费会员（`type ∈ {TOKEN_PACKAGE, SUBSCRIPTION}`）= 微 Credits（÷1000 = Credits 代币）**。在 `EntitlementBalance` / `EntitlementItem` / `BalanceDetail` / `Membership` / `SubscriptionPlan` 类型注释与 README「钱包 + 余额」一节补充该语义，明确**两者单位不同、绝不可跨单位求和**，判据为权益 `type`。档位标准额度 BASIC 0.6 亿 / PRO 3 亿 / PRO_MAX 9 亿 / ULTRA 24 亿 Credits。
- **README 钱包示例修正** — `getWalletStats` 输出由 string 改为 number（对齐本版 `WalletStats` float64）并补 `transactionCount`；`buyTokenPackage` 示例由错误的 `{ payMethod: 'wechat' }` 改为 `{ paymentMethod: 'WECHAT_NATIVE' }`；`waitForPayment` 由不存在的 `order.id` 改为 `String(order.orderId)`（`BuyResponse` 用 `orderId`/`orderNo`，无 `id`）。

## [2.5.1] - 2026-05-31 — 模型 adapter 格式一致性护栏（行为加固 patch，向后兼容）

`getAdapterForModel` 路由加固：`preferred_format` 现仅在**确被 `supported_formats` 收录**时才采信（或 `supported_formats` 未声明时维持原样）。防止上游元数据漂移（如 `preferred_format=anthropic` 但 `supported_formats=[openai]`）把 SDK 路由到模型并不支持的格式端点，撞 `/anthropic`「未绑定 Anthropic」4xx。这是网关侧「同 model_id 双 profile 选行」根因修复在 SDK 侧的同构护栏。

### Changed

- **`getAdapterForModel`**：决策顺序第 1 步由「`preferred_format` 非空即采信」收紧为「`preferred_format` 非空**且**该格式在 `supported_formats` 内（或 `supported_formats` 未声明）才采信」。`supported_formats` 为空/未知（旧上游）时行为逐字节不变（仍采信 `preferred_format`，再回落 provider 名硬编码）。新增 3 条 `test/adapters/routing.test.ts` 用例钉死矛盾场景。
- 升级无需 review：仅当上游同时返回 `preferred_format` 与一个**不含该格式**的 `supported_formats` 时路由结果才改变（此前是错误路由，现纠正）。

## [2.5.0] - 2026-05-31 — 源码健康度审计根因修复（additive minor，公开 API 零移除/零改名）

逐文件源码 + 文档深度审计后的根因修复。主索引：`docs/audit/TS版SDK源码健康度与文档审计报告.md`（含 §0.5 前置核实修订与 live 生产实证）。**公开类型与方法签名零移除、零改名**；新增导出 `normalizeOverrideBaseURL` / `DEFAULT_API_TIMEOUT_MS` / `OpenAIStreamConverter`。

### 重要澄清（推翻原审计 P1-1 误报）

- **casehall / finance / enterprise 业务域路径未改，且经生产实证确认正确。** 它们带 `/api/...` 前缀、经 `apiURL()` 拼成 `/api/v4/api/...`（双 `/api`）是「同源代理直连 tk-dist」链路的**有意契约**（nginx `location /api/v4/api/casehall/` → tk-dist `:48080/api/casehall/*`），与后端控制器 `@RequestMapping` 逐字一致。`sign.zhonglvbao.com/api/v4/api/casehall/lawyer-credentials/my` 实测 401 可达；若按表面"去 /api"会落 404 破坏在产 casehall。新增 `test/business-domain-url.test.ts` 钉死全部业务域 URL 契约，防回归。
- casehall 的 `listLawyers` 等 9 个 `/casehall/app|me/...` 方法对应**后端 consumer 端点尚未实现**，已加 `@experimental` JSDoc 诚实标注（调用会 404）。

### Fixed

- **`agentRuns.downloadArtifact()` 超限静默截断 → 抛错**：读 `maxDownloadSize + 1` 探测，超限抛 `download artifact: response exceeds NMB limit`（对齐 `downloadSkill`），不再把损坏的截断数据交给调用方。
- **本地工具回调无硬超时 → `Promise.race` 硬超时**：`invokeLocalTool` 即使 handler 完全忽略 `ctx.signal` 也不会永挂，超时返回稳定失败结果；保留 `ctx.signal` 协作式取消。
- **OpenAI 流式 `reasoning_content` 后直接 `tool_calls`（无 text）时 block index 错乱 → 修正**：新增 `thinkingBlockIndex` 记录 thinking 占用索引；tool_calls 新建 block 前镜像 text 分支先关 thinking 再递增；finish 按真实索引关闭。修 thinking/tool 撞 index 0 与错配 stop。
- **非法 `expires_at` 被当未过期 → 视为过期**：`tokenSetIsExpired` 加 `Number.isFinite` 闸；`FileTokenStore`/`LocalStorageTokenStore` 的 `load()` 加 `isValidTokenSet` 形状校验（坏数据返回 `null` 而非带坏 token 继续）。
- **OAuth 链路绕过注入 `fetchImpl` → 统一走注入 fetch**：`auth.ts` 的 discover/register/exchange/refresh/revoke helper 末位加可选 `fetchImpl`（默认全局 fetch，向后兼容），`Client` 全链路传 `this.fetchImpl`。自定义 fetch/代理/测试 mock/受限运行时现可覆盖全链路。
- **空成功响应（204/空 body）抛 JSON parse error → 返回 `undefined`**：核心 `doJSONFullInternal` 与 `agentRuns.requestAPI` 对齐 compliance，空响应不再 `JSON.parse('')`。
- **`apiBaseURL` / `complianceBaseURL` 缺校验 → 与 gateway base 同级校验**：新增 `normalizeOverrideBaseURL` 拒 ws/wss、空 host、query、hash。
- **部分非流式请求无默认超时 → 套默认超时**：新增 `DEFAULT_API_TIMEOUT_MS`（60s）+ `Client.withRequestTimeout`；`agentRuns.requestAPI` 与 `compliance.executeJson` 在调用方未传 signal 时套组合超时（超时 + 用户 signal 任一 abort）。流式/下载路径保留长连接语义。
- **WebSocket 重复 `connect` 泄漏旧连接 → 先关旧再建新**：`connect()` 开头若已有连接先 `disconnect()`，杜绝多个后台重连 loop / FD 泄漏。
- **`FileTokenStore.save()` 注释承诺 fsync 但未实现 → 真 fsync**：`open → writeFile → fh.sync()（文件 fsync）→ close → rename → 目录 fsync（best-effort，跨平台不支持时吞错）`，兑现 durability 承诺，保留 atomic rename。
- **chat 请求对象被原地 mutate → 内部浅 clone**：`chat`/`chatMessages*`/`chatStream*` 5 处入口浅 clone（`{...req, stream}`），sanitizer 改 clone 的 `rawMessages`，调用方传入的 `req` 零改动。
- **Anthropic `extraBody` 能覆盖 SDK 管理字段 → denylist**：`thinking`/`effort`/`max_tokens`/`temperature`/`betas` 强制跳过并告警，保留透传非管理字段。
- **`CompliancePollError` 不携带最后状态 → 填充 `lastInfo`**：`poll()` 各抛错点装入最后一次状态视图，便于排障。

### Changed（文档）

- README / 开发手册：版本归一到 2.5.0；`Invoice.taxNumber` → `taxId`（README + 手册）；finance 金额叙述改「`amountFen` 分单位整数 number」（钱包/展示类仍 json.Number string）；多端章节补浏览器 `localStorage` token + WebSocket query token 风险说明；开发手册 P0 红线改为「任何 namespace 新增/变更方法必须有 URL 组装测试」并新增「两条传输约定」专章 + provider 双状态枚举（大写 `ComplianceProviderRequestStatus` vs 小写 `ComplianceProviderStatus`）澄清。

## [2.4.0] - 2026-05-30 — `SkillStoreItem.skillMd?` 透出（additive minor，零回归）

Additive minor，纯类型，无方法签名 / 运行时改动。修复**下游经 SDK 拿不到技能 SKILL.md 正文**：网关 `SkillStoreResponse` 早已返回 `skillMd`（`json:"skillMd,omitempty"`，`ToStoreResponse()` 已 map），但 SDK 的 `SkillStoreItem` 类型未声明该字段，导致 `getSkillDetail` / `resolveSkill` / `browseSkills` 的消费方（CrabCode）在类型层访问不到正文。

### Changed

- **`SkillStoreItem` 新增可选 `skillMd?: string`** — Anthropic SKILL.md 正文。声明为可选以匹配网关 `omitempty`（空时字段缺省）。仅全量响应（Detail / resolve / 非 minimal browse）携带；`SkillStoreListItem`（`fields=minimal`）**不含**正文，刻意保持 90% 瘦身不变。
- **`SkillStoreItem.readme` 改为可选 `readme?: string`** — 修正旧的轻微契约不符：网关该字段为 `json:"readme,omitempty"`，空时缺省。

未触碰 `SkillStoreListItem`（minimal 刻意剥正文）。从 2.3.x 升级无需 review；消费 `skillMd` 时按可选处理（空表示该技能未提供 SKILL.md 正文，可回退 `readme`）。

> 下游 CrabCode 生效需重锁 `@acosmi/sdk-ts@2.4.0` + `bun install --force`。SKILL.md 为用户发布的不可信内容，GUI 渲染须 sanitize（禁原始 HTML 注入）并同屏展示 `securityLevel` / `securityScore` / `certificationStatus`。

## [2.3.0] - 2026-05-30 — `apiBaseURL` 可配置网关 base（additive，零回归）

Additive minor。新增一个可选 client 配置项，让浏览器侧 `/api/v4` 网关调用（managed-model / agent-run / **casehall**）可经**同源代理**转发，规避非网关同源域名（如 `sign.zhonglvbao.com`）下 acosmi.com 对带 `Origin` 跨域浏览器请求的 403。

### Added

- **`ClientConfig.apiBaseURL?: string`** — `/api/v4` 网关调用的 base 覆盖。未配置时 `apiURL()` 仍用 `serverURL`（**既有行为逐字节不变**，全部既有消费方 tk-dist-web / acosmi-web / CrabCode / 桌面不受影响）。与 `complianceBaseURL` 同构（compliance 走 `/admin-api`，本字段走 `/api/v4`），尾随 `/` 自动 trim，`apiURL()` 仍按需追加 `/api/v4` 不重复。

### 用法（浏览器经同源代理接 casehall，规避跨域 403）

1. 部署域名 nginx 加 `location /api/v4/ { proxy_pass https://acosmi.com/api/v4/; proxy_set_header Host acosmi.com; proxy_set_header Origin ""; proxy_set_header Authorization $http_authorization; }`（**仅 `/api/v4/`，不要用 `/api/`**——否则会劫持应用自身的 `/api/*` Route Handler）。
2. **浏览器端** client 配 `apiBaseURL: window.location.origin`。同源 GET 无 `Origin` 头 → nginx 服务端转发 acosmi.com → 不触跨域 403。
3. **服务端**（Route Handler）client **不设**本字段，直连 `serverURL`（服务端到 acosmi.com 无跨域）。

从 v2.2.x 升级无需任何 review：不传 `apiBaseURL` 即维持原状。

## [2.2.1] - 2026-05-29 — README 字段名修正（docs-only patch）

纯文档修正，无源码 / 类型 / 方法签名改动。修复 v2.2.0 README「图片/视频生成」示例中把能力字段误写为 camelCase（`supportsImageGeneration`）的问题——`ModelCapabilities` 是 wire snake_case 对象，正确字段为 `capabilities.supports_image_generation` / `supports_video_generation`（`listModels` 对 `capabilities` 对象原样透传，不归一化）。补充说明：这两个字段随 catalog 下发、为可选（缺省按 false）、且**无专用 catalog helper**（需直接读字段筛模型）。从 v2.2.0 升级无需任何 review。

## [2.2.0] - 2026-05-29 — 托管模型图片/视频生成

Additive minor。公开类型 / 方法签名零移除、零改名。图片/视频生成与文本模型同属托管模型网关（同 `Client`、同 `models:chat` 鉴权面），仅 `capabilities.supports_image_generation` / `supports_video_generation` 的模型可用。计费结算在营销系统，SDK / 网关只负责调用与用量上报。

### Added

- **`Client.generateImage(modelID, req, signal?)`** — 同步图片生成，`POST /managed-models/:id/images/generations`，返回 `ImageGenerationResponse`（`url` / `b64_json` / `revised_prompt`）。内部超时与 chat 同级（11min）容纳上游耗时。
- **`Client.generateVideo(modelID, req, signal?)`** — 创建异步视频任务，`POST /managed-models/:id/videos/generations`，返回 `VideoTaskResponse`（含 `taskId`）。
- **`Client.pollVideoTask(modelID, taskID, durationSeconds?, signal?)`** — 轮询视频任务，`GET /managed-models/:id/videos/tasks/:taskId`；`durationSeconds` 透传给网关在 `completed` 时上报真物理量（视频秒数）。
- 新类型：`ImageGenerationRequest` / `ImageGenerationResponse` / `VideoGenerationRequest` / `VideoTaskResponse`。
- `ModelCapabilities` 新增可选 `supports_image_generation?` / `supports_video_generation?`（上游未声明时为 `undefined`，调用方不得用模型名 substring 推断）。
- `doJSONFullRaw(method, path, body, signal?, timeoutMs?)` 新增可选 `timeoutMs`（默认 30s，向后兼容），图片生成传 chat 同级超时。

### 网关侧适配范围

- OpenAI 兼容图片端点 + 火山引擎（即梦/豆包）视频任务 + **DashScope 通义万相（wanx）原生异步任务 API（图片 + 视频）**。DashScope 万相图片在网关内部建任务并轮询到终态后同步返回 URL（对 SDK 仍是一次 `generateImage`），视频走 `generateVideo` + `pollVideoTask`。

## [2.1.0] - 2026-05-28 — 远程控制 CrabCode 多接入面

Additive minor。公开类型 / 方法签名零移除、零改名。契约见 `docs/audit/sdk-remote-control-contract-2026-05-27.md`。

### Added

- **Acosmi Gateway URL 公共契约**：`serverURL` / `baseURL` / `baseUrl` 三别名 + `normalizeGatewayBaseURL()`（仅接受 `http`/`https`，拒绝 `ws`/`wss` 及空 host，规整尾斜杠）。详见 README §"Acosmi Gateway URL 公共契约"。
- **远程控制（CrabCode remote-control）**，`agentRuns` 命名空间下、事件协议独立于旧 `stream`：
  - `agentRuns.createRemoteRun(req, signal?)` — `req.runtime` 固定 `'crabcode_remote'`，`runner` + `adapter` 必填。
  - `agentRuns.streamRemoteControl(runId, signal?)` — 无 options 参数；`error` 恒非终结、`done`/`settle` 终结、从不抛异常。
  - 11 事件 `RemoteControlEvent` union + helper `parseRemoteControlEvent(raw)`（wire→强类型，未知 type 返回 `null`）/ `isTerminalRemoteEvent(ev)`。
  - 枚举：`AdapterKind`（6）/ `RunnerKind`（3）/ `PermissionPolicy` / `WorkspacePolicy`。
  - 专用 scope `remote_control`（+ 3 子 scope）：`remoteControlScopes()` / `ScopeRemoteControl`，**不进 `allScopes()`**，绝不复用 `models:chat` / `ai`。
  - wire 约定按平面分（契约 §12）：远控平面 = snake_case + 时长整数毫秒（`approval_timeout_ms`）；唯一序列化出口 `RemoteSessionEvent.ToWire()`，跨语言金标 fixtures 护栏（`test/remote-control-wire-golden.test.ts` ⇄ 后端 `wire_golden.json`）。
- **`chatbridge` 第三方聊天平台桥接类型骨架**（types-only，无 `client.chatBridge.*` 方法，Phase 7B 后端落地）：导出类型 + 守卫 `isPlatform` / `isRegion` / `isIntegrationStatus` / `isChannelInboundEvent` / `asCredentialRef`。资源视图平面 = camelCase；secret 只入上游 vault，公共面仅见 `CredentialRef` + fingerprint + 脱敏 metadata（契约 §16）。
- `subscription.getPlanByCode(planCode, signal?)` — 按 `planCode` 精确取单个可售订阅计划（复用 `listPlans` 客户端过滤，未命中返回 `null`；deep-review §12.3）。

## [2.0.1] - 2026-05-25 — Packaging fix

### Fixed

- `package.json` `files` 字段白名单遗漏 — v2.0.0 publish 后发现 `docs/pii-role-matrix.md` (新建) 与 `docs/开发与发布手册.md` (修订) 未进 npm 包. 集成方 `npm install @acosmi/sdk-ts` 后 `node_modules/@acosmi/sdk-ts/docs/` 缺这两份关键文档. 修白名单加显式三份 `docs/*.md` (排除 `docs/api/` 1.7MB TypeDoc 输出避免包膨胀).

## [2.0.0] - 2026-05-25 — BREAKING (Phase 3 复核 + 全量根治)

商品化 P1-P7 Phase 3 深度复核审计 (主仓 9 commit, HEAD `e510f68a`) + SDK 全量同步.
**用户裁决: major bump** (角色 fail-OPEN 别名废除 + admin 错误码契约变更 + PII 真加密 = breaking).

### Added (Phase C — 主仓 user-facing 端点同步)

- `casehall.getMyLawyerCredentialStatus()` — 律师自查执业证审核状态. 端点 `GET /api/casehall/lawyer-credentials/my` (主仓 `LawyerCredentialConsumerController`). 普通用户调返 `[]` 不抛.
- `enterprise.getMyEnterpriseKycStatus()` — 企业 OWNER 自查 KYC 状态. 端点 `GET /api/distribution/enterprise/kyc/my` (主仓 `EnterpriseKycConsumerController`). 非 OWNER 调返 `{enterpriseId:undefined}` 空 view, 不抛.
- 新增类型 `LawyerCredentialMyView` (`src/casehall/types.ts`) + `EnterpriseKycMyStatusView` (`src/enterprise/types.ts`), 与主仓 VO 字段对齐, 显式白名单剔除 `fields_json` / `rawJson` 等 PII L3 字段.

### Changed (BREAKING — Phase 3 复核引入的契约变更)

- **admin 写端点响应改 HTTP 状态码语义**: csign / compliance-billing admin POST 端点
  (`/api/admin/csign/seals` / `/api/distribution/compliance-billing/commit|cancel|refund` 等)
  跨租户/不存在改返 HTTP `403`/`404` (之前 `200` + `{ok:false}`); 印章/能力未配置返 HTTP `501`
  (之前 `200` + `{code:NOT_CONFIGURED}`). 集成方需用 `try-catch` 拦 `HTTPError.statusCode`,
  不再读 `CommonResult.ok` 字段. 详见 `src/compliance/errors.ts` 头部注释段.
- **角色严格化**: `ROLE_ADMIN` / `ROLE_USER` / `INTERNAL` 三个旧别名失效 (主仓
  `SensitiveSerializer.normalizeAuthority` 不再自动升级到 `platform_admin` / `consumer` / `s2s`
  视角). yudao 后台通用 admin token 调用 PII 端点会拿到 guest 脱敏视图. 集成方需用正式
  `ROLE_PLATFORM_ADMIN` / `ROLE_S2S` / `ROLE_LAWYER` / `ROLE_CONSUMER` 之一. 详见
  `docs/pii-role-matrix.md`.

### Docs

- 新建 `docs/pii-role-matrix.md` — 4 角色 × 3 PII 级矩阵 + 旧别名 breaking 说明 + 脱敏算法
  引用 + 集成方测试 mock 示例.
- `src/finance/types.ts` `Invoice` JSDoc 升级 P2-016 注释 — 补充 v1.9.0+ 真落盘加密
  (V51 + V63 + V64), keyVersion v1/v2 payload 协议, 角色严格化 4 正式角色枚举.
- `src/compliance/errors.ts` 头部注释新增"v1.9.0+ admin 写端点行为变更"段 — 解释 403/404/501
  HTTP 状态码契约改造与集成方应对.
- `README.md` 状态行版本号 1.6.0 → 1.9.0, 概要补 v1.7/v1.8/v1.9 highlight.
- `docs/开发与发布手册.md` 最后更新 2026-05-22 → 2026-05-25, 当前版本 1.5.0 → 1.9.0,
  §4 目录结构补 6 个 namespace (casehall / enterprise / finance / pricing / products /
  subscription).

## [1.9.0] - 2026-05-25

### Added — 商品化总规划 P7: 财务 finance namespace (发票/退款/对公转账)

钉死决策 (§13.7):
- 决策 14 对公转账: 支付页弹窗 + 企业微信对接销售/财务 + 财务系统手工 mark, **零银行 API**.
- 决策 15 退款规则: 订阅不退 / Token 包 7 天未用全额 / 服务交付后不退, 按 dist_refund_policy 表配置, 不硬编码.
- R12   价格快照: 订单创建时同步落 dist_order_price_snapshot, 支付回调按快照算 entitlement, 防 in-flight 改价错配.

- 新 namespace `finance/`:
  - 类型 (`finance/types`):
    - `Invoice` (普票/增普/增专) + `RequestInvoiceInput`
    - `RefundPolicy` (5 条 seed: SUBSCRIPTION_NO_REFUND / TOKEN_PACK_7DAY_UNUSED / TOKEN_PACK_PRORATA_USED / COMPLIANCE_NO_REFUND_AFTER_DELIVERY / LEGAL_NO_REFUND_AFTER_DELIVERY)
    - `RefundRecord` + `RequestRefundInput` (productFamily 派生 policyCode)
    - `CorporateTransfer` + `InitiateCorporateTransferInput` + `InitiateCorporateTransferResult` (qrUrl/salesWechatId/financeEmail 弹窗数据)
  - 方法 (与 tk-dist `/api/distribution/finance/**` 对齐):
    - `client.requestRefund(req)` / `client.listMyRefunds()`
    - `client.requestInvoice(req)` / `client.listMyInvoices()`
    - `client.initiateCorporateTransfer(req)` / `client.uploadCorporateTransferProof(id, url)` / `client.listMyCorporateTransfers()`

### Notes

- admin 板块 (审批 / 财务工作台 / 月度对账 / dashboard) 由 admin UI 直连 `/api/admin/finance/**`, 不在 SDK 边界.
- DistPricingConfigService 新增 3 key 支撑决策 14 弹窗: `corporate_transfer_qr_url` / `corporate_transfer_sales_wechat_id` / `corporate_transfer_finance_email` (ops 热更).
- V51 SQL: 7 CREATE TABLE (`dist_invoice` / `dist_contract` / `dist_corporate_transfer` / `dist_refund_policy` / `dist_refund_record` / `dist_order_price_snapshot` / `dist_reconciliation`) + 5 INSERT seed policy + 3 INSERT seed pricing config.
- R12 实施: `OrderPaymentService.createPurchase` 在 `orderMapper.insert(order)` 后同步调 `OrderPriceSnapshotService.captureSnapshot(orderId, productId)`.
- 月度对账作业 `MonthlyReconciliationJob` 每月 1 号 02:30 跑上月对账, 差异 > 1% → log.error 告警.

## [1.8.1] - 2026-05-25

### Added — 商品化总规划 P6a: 企业席位 enterprise namespace

钉死决策 (§-1.4 H10 + §-1.2.D): tk-dist 新建 `dist_enterprise_*` 独立表族, 与 `dist_org_node` 分销代理体系
完全分离 (实测分销 dist_org_node 1 条 + dist_org_member 24 条均为代理身份, 不复用). §-1.2.D 钉死 4 项:
销售对接 ≥200 席 / 月度变更 3 次/订阅 / per_seat_cap = pool/seats×1.5 / pool = seats × Pro Max × 0.8.

- 新 namespace `enterprise/`:
  - 类型 (`enterprise/types`):
    - `EnterpriseSummary` (企业组织, contactPhone/Email 仅 OWNER/ADMIN 可见)
    - `EnterpriseMember` (OWNER / ADMIN / MEMBER 角色, 不参与佣金)
    - `OrgSubscription` (订阅 + §-1.2.D 4 项派生计算字段)
    - `OrgSeat` (席位, seat_no 1..N, per_seat_monthly_cap_tk override)
    - `InviteMemberRequest` / `AssignSeatRequest` / `OrgConsumeReport`
  - 方法 (与 tk-dist `/api/admin/enterprises/**` + `/me/enterprises` 端点对齐):
    - `client.listMyEnterprises()` / `client.getEnterprise(id)`
    - `client.inviteMember(req)` / `client.listEnterpriseMembers(enterpriseId)`
    - `client.listOrgSubscriptions(enterpriseId)`
    - `client.listSeats(orgSubscriptionId)` / `client.assignSeat(req)` / `client.revokeSeat(seatId, note?)`
    - `client.getOrgConsumeReport(enterpriseId)`

### Notes

- 不升 major (与 P5 1.8.0 兼容); admin 9 controllers (Enterprise / Member / Subscription / Seat /
  SeatAssignment / Settlement / Sales / Billing / RiskControl) 由 admin UI 直连, 不在 SDK 边界.
- 后端 EntitlementService.hold() 入口已加 P6a enterprise pool fast-path (用户被分配席位 → 走简化
  SHARED 池扣减; 池满 / 超 per_seat_cap → fallback 个人桶 + Free 兜底, 现有逻辑零侵入).
- web /org/console 路由占位 skeleton (订阅概览 / 成员管理 / 席位分配 / 用量统计), SDK 接入留 P6b.
- P6b (变更规则 + console UI 接入) + P6c (AI 初审外包对接) 后续 wave 实施.

## [1.8.0] - 2026-05-25

### Added — 商品化总规划 P5 (方案 B): 法律案件咨询 casehall namespace

钉死决策: Java tk-dist `yudao-module-casehall` 子模块, 与 `yudao-module-compliance` 并列体系
(不另起架构分裂). Go 网关侧 `legal_* 10 表` 保留供 `legal-wf-*` 工作流运行时使用,
与本商业化数据流松耦合。

- 新 namespace `casehall/`:
  - 类型 (`casehall/types`):
    - `LawyerSummary` (公开 L1 视图, licenseNo 等 PII L3 已脱敏剥离)
    - `SubmitCaseLeadRequest` / `CaseLead` / `CaseMatter`
    - `LegalConsultation` / `BookConsultationRequest`
    - `LegalServiceOrder` / `LegalServiceSku`
    - `LegalSkuCode` literal union (5 SKU)
  - 方法 (与 tk-dist `/casehall/app/**` C 端公开 + `/casehall/me/**` 登录态对齐):
    - `client.listLawyers({ practiceArea?, location?, pageNo?, pageSize? })`
    - `client.getLawyer(id)`
    - `client.submitCaseLead(req)` / `client.listMyCaseLeads()` / `client.getMyCases()`
    - `client.bookConsultation(req)` / `client.listMyConsultations()`
    - `client.listMyLegalOrders()` / `client.listLegalSKUs(region?)`
- 5 Legal SKU (复用 `dist_compliance_sku.benefit_type='LEGAL_SERVICE'`, V49 注入):
  - `LEGAL_CONSULTATION_ONCE` 19900 分
  - `LEGAL_CONSULTATION_60MIN` 35900 分
  - `LEGAL_DOC_REVIEW_HUMAN` 49900 分
  - `LEGAL_CASE_LEAD_CLAIM` 9900 分
  - `LEGAL_LAWYER_SERVICE_PKG` 199900 分

### Notes

- admin 板块 9 模块 (`/casehall/admin/**`) 不在 SDK 边界, 仅 admin UI 直连。
- 路由实际生效由后续窗口在 nexus-v4 网关层路由白名单中开放。

## [1.7.0] - 2026-05-25

### Added — 商品化总规划 P4: csign 电子认证 SKU (扩展 pricing namespace)

- 新类型 (`pricing/types`): `ComplianceSku` / `ComplianceQuoteResponse` / `ComplianceBenefitType`
- 新方法 (匿名可调用):
  - `client.listComplianceSkus(region?)` → `ComplianceSku[]`
  - `client.quoteCompliance(skuCode, quantity?, region?)` → `ComplianceQuoteResponse`
- 端点 (Go 网关反代到 tk-dist `/api/distribution/public/compliance/**`, @PermitAll 匿名):
  - `/distribution/public/compliance/skus?region=CN|OS|GLOBAL`
  - `/distribution/public/compliance/quote?skuCode=...&quantity=...&region=...`
- 字段白名单: 公开端点不暴露 `upstreamCostFen` / `status` / 内部 id

### Added — 商品化总规划 P1: 订阅档位 + 公开业务参数 namespace

- 新 namespace `subscription/`:
  - 类型: `SubscriptionPlan` / `UserSubscription` / `SubscriptionAudience` / `RolloverPolicy`
  - 方法: `client.listPlans(audience?)` / `client.listUserSubscriptions()`
- 新 namespace `pricing/`:
  - 类型: `PricingConfig` (Record<string,string>) / `PublicModelSummary`
  - 方法: `client.getPricingConfig(key?)` / `client.listPublicModels()`
- 端点 (Go 网关反代到 tk-dist `/api/distribution/public/pricing/**`, 网关代理路由 P3 商品中心补):
  - `/distribution/public/pricing/plans?audience=PERSONAL|ENTERPRISE`
  - `/distribution/public/pricing/config?key=...`
  - `/distribution/public/pricing/models`
  - `/distribution/user/subscriptions`

### Added — 商品化总规划 P3: 商品中心 namespace (同 minor 升级, version 仍 1.7.0)

- 新 namespace `products/`:
  - 类型: `Product` / `ProductFamily` / `Audience` / `BillingMode` / `RegionScope`
  - 枚举常量: `ProductFamilyEnum` / `AudienceEnum` / `BillingModeEnum` / `RegionScopeEnum`
  - 方法: `client.listProductsByFamily(family?, audience?, region?)` / `client.getProductBySlug(slug, region?)`
- 端点 (Go 网关反代到 tk-dist `/api/distribution/public/products/**`):
  - `/distribution/public/products/by-family?family=MODEL_MEMBERSHIP&audience=PERSONAL&region=GLOBAL`
  - `/distribution/public/products/by-slug/{slug}`
- 字段白名单严格 (与后端 `DistProductMappingService#toPublicResponse` 同源):
  仅暴露 `id / publicSlug / displayName / productFamily / audience / billingMode / regionScope / basePriceFen / tokenQuota / displayMetadataJson`.
  `featureGateJson` (H5 能力开关) / `retiredAt` / `salesChannelJson` / `priceSnapshotPolicy` 禁止外泄.
- 后端 V47 DDL: `dist_product_mapping` 加 9 字段 (`product_family / audience / billing_mode / feature_gate_json / region_scope / sales_channel_json / price_snapshot_policy / display_metadata_json / retired_at`).

### Compatibility — 100% 后向

- 新增三个 barrel namespace (subscription/pricing/products), 现有所有 import 路径不变.
- 新增方法走 declaration merging 注入 `Client.prototype`, 不破坏既有签名.
- 缺省 wire 字段策略与 v1.6.x 一致 (snake_case → camelCase 不做映射, 直接吃 Java 返回结构).

---

## [1.6.0] - 2026-05-24

### Added — 业务侧终端用户 id (endUserId) + 请求保活

- `ChatRequest.endUserId?: string` — 业务侧终端用户 id, 跨 provider 通用语义。
  序列化规则:
  - OpenAI wire: 顶层 `body["user_id"]`
  - Anthropic wire: 合并到 `body["metadata"]["user_id"]`; caller `metadata` 显式键优先
- 约束: 长度 ≤ 512, 字符集 `[a-zA-Z0-9_-]+`, **禁止包含用户隐私信息** (邮箱/手机/真名等).
- 公开 helper `validateEndUserId(s)`, `isSSECommentLine(line)`, 常量 `maxEndUserIdLength`.
- Chat / ChatMessages / ChatStream / ChatMessagesStream 的 per-request timeout 5min → **11min**,
  覆盖 DeepSeek 上游 "开始推理前最大 10min 保活" 窗口。
- SSE 外层循环显式跳过 `: comment` 注释行 (": keep-alive"), 防止未来添加 else-branch 误抛 JSON parse error。
- 网关 sanitizer step 4.4 做最终校验 + 派生 + 注入; caller 显式覆盖需 `scope=endusr.set`,
  无授权时 endUserId 被丢弃, 上游收到的是网关 HMAC 派生值 (32 字符稳定 id)。

### Security — devDep upgrade（消除 4 项 moderate Dependabot alerts）

- `vitest` `^1.0.0` → `^4.1.7`（跨 3 major），传递性把 `vite` `5.4.21` → `8.0.14`
  / `esbuild` 路径升到 fixed 区间，消除：
  - **GHSA-67mh-4wv8-2f99** — esbuild dev server CORS bypass（fix: 0.25.0）
  - **GHSA-4w7w-66w2-5vf9** — vite path traversal in optimized deps `.map` handling（fix: 6.4.2）
- **Consumer 零影响**：vitest/vite/esbuild 全在 devDependencies，dist tarball 与
  package.json `engines.node >=18` 不变；不需要打 tag / 发新版。
- 验证：`npm audit` 0 vulnerabilities / `vitest 4.1.7` 17 文件 214 case
  全绿 / typecheck / lint / build / test:pack consumer 视角 PASS / docs 重生
  无新增 errors。

---

## [1.5.1] — 2026-05-23

> **Docs / examples patch — 无 API 变化**。对 README、`docs/compliance.md`、`docs/开发与发布手册.md`、`examples/`、源码注释做全量复核与修订，消除发现的 8 项漂移与遗漏。无 runtime 行为变更、无新增/移除导出符号、无 wire-format 变化；`typecheck` / `lint` / `vitest`(214) / `build` / `test:pack` 全绿。

### Changed — README.md

- 补全 API 总览表 25+ 漏列方法：`chatMessages` / `chatMessagesStream` / `buildChatRequest` / `loginWithHandler` / `isAuthorized` / `getTokenSet` / 浏览器 Web OAuth 4 原语 / `discoverWithProfile` / `register` / `revokeToken` / `generateState` / `ensureModelCached` / `browseSkillStore` / `getSkillSummary` / `certifySkill` / `getCertificationStatus` / `markAllNotificationsRead` / `deleteNotification` / `unregisterDevice` / `updateNotificationPreference` / WS `connect`/`disconnect`/`isConnected` / `listConsumeRecords` / `invalidateCoefficientCache` / `getTokenPackageDetail` / `listMyOrders` / `Client.create`。
- 修复 §"双格式红线" 把 `preferredFormat` / `supportedFormats` 错写为 camelCase 的描述——`ManagedModel` 上这两个字段是 snake_case wire 字段；同步说明 `modelId` / `isEnabled` / `inputModalities` 等顶层走 camelCase。
- 修复 Quick Start / 流式 / Web Search 三个示例的 `ChatRequest` 字段：`maxTokens` → `max_tokens`（与 `src/models/types.ts:ChatRequest.max_tokens` 对齐）。
- 重写 §"手动 OAuth" 段：`register/authorize/exchangeCode` 全部按 `src/auth/auth.ts` 真实签名重写——`register` 不接 scopes / `authorize` 需 `reg.client_id`+`handler:` 而非 `onEvent:`、返回 `{ result, verifier }` / `exchangeCode` 需 5 个位置参数含 `result.redirectURI` + `verifier`；指向 `examples/auth-oauth-flow.ts` 完整示例；加浏览器 Web OAuth 替代品指引。
- §错误处理表补 `ModelNotFoundError`（`chat` / `ensureModelCached` listModels 自动刷新后仍未命中）；为既有 `NetworkError` / `StreamError` / `CompliancePollError` 补字段细节。
- §Agent Runs 段补 `AgentRunStreamEvent` 完整 13 类事件表（`run_started` / `status` / `text_delta` / `reasoning_delta` / `tool_call` / `tool_result` / `local_tool_request` / `artifact` / `sources` / `usage` / `settle` / `error` / `done`）。
- 新增 §`sanitize` 命名空间小节：列 `client.setDefensiveSanitize` / `setAutoStripEphemeralHistory` / `applyRequestSanitizers` 三个 mixin 方法 + `sanitize.sanitize` / `dropBlocks` / `stripEphemeral` + 17 个 `Block*` 常量 + `MinimalSanitizeConfig` 字段（`maxMessagesTurns` / `permanentDenyBlocks` / `maxImageBytes` / `maxVideoBytes` / `maxPDFBytes`）+ thinking 块硬豁免红线。
- §历史表 1.5.0 行补"compliance gateway S1-S6 全量 rollup + scope 总数 15"说明。

### Changed — docs/compliance.md

- 6 处版本号漂移修订：`Since v1.6.0 / 1.7.0 / 1.8.0 / 1.9.0 / 1.10.0` + `Contract-template scopes (added in v1.10.0)` → 统一为 `v1.5.0 (originally planned as v1.X.0 — see CHANGELOG §"SN：..."`，避免消费者误以为这些方法在未来版本才有。

### Changed — docs/开发与发布手册.md

- §7 必测清单：`test/compliance-scopes.test.ts — 12 个` → `15 个`，附 12 → 13（v1.3.2）→ 15（v1.5.0 S5）演进注解。
- §7 新增"Compliance gateway S1-S6 rollup（v1.5.0）"小节，逐 S 列出新增 25+ SDK 方法、对应后端 G1-G6、新增 scope 与 fail-closed 红线。

### Changed — examples/

- `examples/compliance-evidence-timestamp.ts` 补 `ScopeComplianceReportsWrite`（`createReport` 自 v1.3.2 起改用独立 write scope；过去用 `ScopeComplianceReportsRead` 在生产会 401）。
- `examples/auth-oauth-flow.ts` 顶部注释指向 v1.4.0+ Web OAuth 原语（`discoverWebOAuthMetadata` / `registerWebOAuthClient` / `createWebAuthorizationRequest` / `completeWebAuthorizationRequest`）+ `Config.browserRefreshMode` / `refreshProxyURL` (v1.4.1+) CORS 规避方案。
- `examples/core-chat.ts` 顶部注释把 `preferredFormat` / `supportedFormats` 改回 snake_case；补 `ChatRequest` snake_case wire / `ManagedModel` 顶层 camelCase 字段命名说明。

### Changed — 源码注释（无 runtime 影响）

- `src/index.ts` 顶部注释从"端口源 acosmi-sdk-go v0.19.0 (一字不差对齐)"改为"自 2026-05-22 起 TS 是主实现 / 事实标准"，与 README §状态 + 手册 §1 / §10 一致。
- `src/browser.ts` 顶部注释加 v1.4.0+ Web OAuth 替代品 + v1.4.1+ `browserRefreshMode` 指引。
- `src/auth/auth.ts` 顶部 + `authorize()` doc：从"浏览器侧应自行实现 popup window"改为指向同文件内 Web OAuth 原语。
- `docs/api/`（TypeDoc 生成）已同步重生成。

### Verified

- `typecheck`：0 errors
- `vitest`：17 files / **214 tests passed**
- `npm pack --dry-run`：tarball 内容无变化
- 跨语言契约印记（snake_case wire / 双 adapter 等地位 / bug-for-bug 行为）零回归

---

## [1.5.0] — 2026-05-23

> 众律宝 SaaS 工作台 SDK / 后端能力缺口总账（`docs/audit/saas-sdk-backend-capability-gap-register-2026-05-22`）
> **compliance gateway S1–S6 全量 + Phase 0.3/0.5 共享 DTO**：在 `client.compliance.*`
> 上新增 22 个方法、2 个新 scope，沉淀 `src/shared/` 跨域共享原语，对接已合并的
> 后端 **G1–G6** 契约。**纯增量、向后兼容**——不改任何既有导出符号的签名或行为；
> `tenant` / `iam` / `apiClients` / `operations` / `audit` / `gateway` / `mcp` /
> `certification` 8 个占位命名空间继续维持 `export {}`；`typecheck` / `lint` /
> `vitest`(168) / `build` / `test:pack` / `docs` 全绿。
>
> 历史注记：本仓库内部 1.5.0/1.6.0/1.7.0/1.8.0/1.9.0/1.10.0/1.11.0 七个内部版本
> 已合并为单一 1.5.0 发布（1.11.0 已 npm unpublish，留作历史尘埃）。

### Added — Phase 0.3 / 0.5：跨域共享 DTO（原 1.5.0 / 缺口总账 §9.4 / §9.5）

- **`src/shared/` 跨域共享 DTO**——为平台控制面 / `compliance.list*` 等命名空间提供
  统一原语，按关注点分文件：
  - `shared/pagination.ts` — `PageRequest`、`SortDirection`，以及 **`PageResult<T>`**
    （刻意做成既有 `YudaoPageResult<T>` 的别名，不引入第二套 `{list,total}` 结构）。
  - `shared/operation.ts` — `OperationId` / `OperationSource` / `OperationStatus` /
    `VerifyStatus` / `IdempotencyKey` 类型与 `IdempotencyKeyHeader` 常量
    （`'Idempotency-Key'`，写接口幂等键 header 单一真相源）；`ProviderRequestStatus`
    **复用**既有 `ComplianceProviderRequestStatus`，不另造同名近似类型。
  - `shared/retry-advice.ts` — `RetryAdvice` 统一失败补救模型 + `RetryAdviceReason`
    （11 项）+ `retryReasonForComplianceKey()` / `retryReasonForOAuthError()`
    映射函数 + `complianceErrorToRetryAdvice()` 叠加投影。**叠加层**——独立类型，
    不修改也不替换 `core/retry.ts` `RetryPolicy` 与 `compliance/errors.ts`
    `ComplianceErrorInfo`。
  - `shared/principal.ts` — `PrincipalRef` / `TenantRef` / `ApiClientRef` 轻量引用。
  - `shared/gate.ts` — `FeatureGateStatus` / `FeatureGateState` / `StepUpStatus` /
    `GateQuota` / `BillingPreflightResult`（gate / capability / step-up / preflight
    查询形态）。
- `test/shared.test.ts` — 17 个契约测试，覆盖别名等价 / 幂等键常量 / reason 映射 /
  叠加投影只读性 / `classifyComplianceError` 零回归红线。

### Added — S1：6 个分页列表（原 1.6.0 / U-1 / 后端 G1）

- **`client.compliance.list*` 6 个分页列表读方法**——对接后端 G1 的 6 个 `GET .../page`
  端点，均返回 yudao `PageResult<T>`：
  - `listEvidenceAssets(req?, signal?)` — `GET /compliance/evidence/assets/page`，
    过滤项 `assetType` / `status` / `createTimeStart` / `createTimeEnd`。
  - `listTimestamps(req?, signal?)` — `GET /compliance/timestamps/page`，过滤项
    `provider` / `verificationStatus` / `createTimeStart` / `createTimeEnd`。
  - `listEvidencePackages(req?, signal?)` — `GET /compliance/evidence/packages/page`。
  - `listReports(req?, signal?)` — `GET /compliance/reports/page`。
  - `listSigningEnvelopes(req?, signal?)` — `GET /compliance/signing-envelopes/page`。
  - `listSealApprovals(req?, signal?)` — `GET /compliance/seal-approvals/page`。
- **6 个 `*PageItem` + 6 个 `List*Request` 类型**——按子域归位；所有 `List*Request`
  继承共享 `PageRequest`。`*PageItem` 是详情视图的 SDK-safe 子集 + `createTime`，
  不含 provider raw / 证书 / storage / 合同原文。

### Added — S2：capabilities + operations 投影（原 1.7.0 / U-5/U-6 / 后端 G2）

- **`client.compliance.getCapabilities(signal?)`** — `GET /compliance/capabilities`，
  返回 `ComplianceCapability[]`。后端 G2 为每个高风险 / 收费动作返回闸门视图：
  `executable` / `state` / `requiredScopes` / `requiredStepUp` / `reason`。
  调用方在高风险动作执行【前】查询做门控，拿不到能力时必须 fail-closed。
- **`client.compliance.getFeatureGate(action, signal?)`** — 便捷方法（每次调用一次
  网络请求，多个动作请改用 `getCapabilities` 一次取回本地查表）。
- **`client.compliance.listOperations(req?, signal?)`** — `GET /compliance/operations/page`，
  返回 `PageResult<OperationPageItem>`。
- **`client.compliance.getOperation(id, signal?)`** — `GET /compliance/operations/{id}`
  （数值行主键，非 `operationId` 幂等键），返回 `OperationDetail`。
- **新增 `compliance/operation/` 子域类型**：`ComplianceCapability` / `OperationPageItem` /
  `OperationDetail` / `ListOperationsRequest`。

### Added — S3：TSA readonly 视图（原 1.8.0 / U-7 / 后端 G3）

- **`client.compliance.listTsaProviders(signal?)`** — `GET /compliance/timestamps/providers`，
  返回 `TsaProvider[]`，每个 provider：`name` / `environment` / `available`。
- **`client.compliance.getTsaStats(signal?)`** — `GET /compliance/timestamps/stats`，
  返回 `TsaStats`：总数 + 按校验状态分桶计数。
- **新增 `compliance/timestamp/` 子域类型**：`TsaProvider` / `TsaStats`。

### Added — S4：envelope 收尾 + void（原 1.9.0 / U-10/U-12 子集 / 后端 G4）

- **`client.compliance.listEnvelopeContracts(envelopeId, signal?)`** — `GET
  /compliance/signing-envelopes/{id}/contracts`，返回 `EnvelopeContractItem[]`。
- **`client.compliance.listEnvelopeProviderRequests(envelopeId, signal?)`** — `GET
  /compliance/signing-envelopes/{id}/provider-requests`，返回 `OperationPageItem[]`
  （**复用**操作投影类型）。
- **`client.compliance.voidEnvelope(envelopeId, req, options?)`** — `POST
  /compliance/signing-envelopes/{id}/void`，**写方法**：`Idempotency-Key`、不重试、
  `401` 不刷新重放。`VoidEnvelopeRequest = { reason: string }`。
- **新增 `compliance/signing/` 子域类型**：`EnvelopeContractItem` / `VoidEnvelopeRequest`。

### Added — S5：合同模板（原 1.10.0 / U-2 / 后端 G5）

- **9 个合同模板方法**：
  - `createContractTemplate` (POST，DRAFT 初始)
  - `updateContractTemplate` (POST，仅 DRAFT)
  - `deleteContractTemplate` (POST，仅 DRAFT)
  - `getContractTemplate` (GET)
  - `listContractTemplates` (GET 分页)
  - `uploadContractTemplatePdf` (POST `{ pdfBase64 }`)
  - `publishContractTemplate` (POST，DRAFT → PUBLISHED，版本快照固化)
  - `archiveContractTemplate` (POST，PUBLISHED → ARCHIVED)
  - `listContractTemplateVersions` (GET，普通数组)
- **新增 `compliance/template/` 子域类型**：`ContractTemplateField` /
  `ContractTemplateFieldType` / `ContractTemplateResp` / `ContractTemplatePageItem` /
  `ContractTemplateStatus` / `ContractTemplateVersion` / `CreateContractTemplateRequest` /
  `UpdateContractTemplateRequest` / `UploadContractTemplatePdfRequest` /
  `ListContractTemplatesRequest`。
- **新增 2 个 scope 常量**：`ScopeComplianceContractTemplateRead`
  (`compliance:contract_template:read`) / `ScopeComplianceContractTemplateWrite`
  (`compliance:contract_template:write`)。`ComplianceScope` 联合与 `complianceScopes()`
  总数 13 → 15。读方法要求 `:read`、写方法要求 `:write`；不要求 step-up。

### Added — S6：用印执行记录（原 1.11.0 / U-4 / 后端 G6）

- **`client.compliance.listSealUses(req?, signal?)`** — `GET /compliance/seal-uses/page`，
  返回 `PageResult<SealUsePageItem>`，过滤支持 `sealId` / `envelopeId` /
  `usageStatus` / `createTimeStart` / `createTimeEnd`。一次 seal use 描述
  envelope / contract / seal / 审批联动后【真正调用 provider 落章】的那一笔记录，
  与 envelope 领域状态正交。SDK-safe——不含 provider raw payload / 证书 / storage key。
- **新增 2 个 compliance 领域类型**（`src/compliance/seal-approval/types.ts`）：
  `SealUsePageItem` / `ListSealUsesRequest`。
- **Scope 复用**：复用既有 `ScopeComplianceContractSigningRead`
  (`compliance:contract_signing:read`) ——后端 G6 端点声明同一 read scope，不新增 scope。

### Unchanged

- **印章授权 / 印章 CRUD（U-3 / U-11）**：仍为后端推迟项（CFCA 私有 jar / W3 闸门），
  本版本不引入 SDK 方法。
- **envelope send / remind / authorize / download / token** 等动作：后端 G4 范围之外
  暂缓，本版本不暴露对应 SDK 方法。

> Method Status：本次新增 22 个方法均为 `production-ready`（compliance gateway
> S1–S6 / G1–G6 契约、端点、DTO、SDK 测试、文档全部闭环）。无 `gated` 方法。

---

## [1.4.2] — 2026-05-22

> `src/` 目录按业务域重组（实施计划 `docs/audit/sdk-ts-directory-restructure-plan-2026-05-22`）。
> **纯内部重组 + 开发工具 + 文档**——公共导出符号集合（295 个标识符）、`package.json`
> `exports`、`dist/` 产物路径全部一字未变；`typecheck` / `lint` / `vitest`(140) / `build` /
> `test:pack`（消费者视角 packed 产物）全绿。下游 `crabcode` / `crabclaw` / `csign` 零感知。

### Changed

- `src/` 从扁平 36 文件重组为按业务域分文件夹结构（`core/`、`shared/`、`auth/`、
  `models/`、`billing/`、`skills/`、`notifications/`、`agent-runs/`、`compliance/`、
  `support/`）；每域一个 barrel `index.ts`，根 `index.ts` 改为只从各域 barrel re-export。
  `types.ts`（1341 行）、`scopes.ts`、`compliance-*.ts` 按域拆分。为后续平台控制面能力
  预留 `apiClients/`、`tenant/`、`iam/`、`audit/`、`operations/`、`mcp/`、`gateway/`、
  `certification/` 占位目录。

### Added

- TypeDoc API 参考文档：`npm run docs` 生成 `docs/api/`（Markdown）；接入 `release.yml`。
- `examples/` 补 core / auth / agent-runs 三个示例（此前仅 compliance 三例）。

### Removed

- 死入口 `src/node.ts`——它既非 `tsup` 构建 entry 也不在 `package.json` `exports`，
  从未被打包发布，删除对所有外部消费者零可观测影响。

---

## [1.4.1] — 2026-05-22

### Added

- **`Config.browserRefreshMode?: 'direct' | 'server-proxy' | 'none'`** 与
  `refreshProxyURL` — 浏览器 Web OAuth token 刷新策略。默认 `direct` 保持既有行为；
  `server-proxy` 可把刷新收口到同源 Route Handler，规避 OAuth issuer CORS 403；
  `none` 用于产品自行处理过期登录态。新增错误码常量
  `ErrOAuthCORSBlocked`、`ErrRefreshProxyFailed`、`ErrTokenExpired`。

---

## [1.4.0] — 2026-05-21

> csign `/login` Web OAuth 接入复核审计（`docs/audit/csign-login-oauth-audit-result-2026-05-21`）
> Phase A：在 SDK 增补浏览器 Web OAuth 原语。本版本为**纯增量、向后兼容**——
> 不改任何既有导出符号的签名或行为，桌面 loopback `login()` 流程完全不受影响。

### Added

- **`discoverWebOAuthMetadata(serverURL, signal?)`** — 发现 Web OAuth 服务元数据，
  请求 `/.well-known/oauth-authorization-server/web`。与既有 `discover()`
  （`/desktop`）共用内部 `discoverWithProfile(serverURL, profile, signal?)`，URL 解析、
  fetch、错误处理与字段校验完全一致。`discoverWithProfile` 与
  `OAuthMetadataProfile`（`'web' | 'desktop'`）一并导出。
- **`registerWebOAuthClient(meta, opts, signal?)`** — 动态注册浏览器 Web OAuth
  客户端。与 `register()`（桌面 loopback，硬编码 `redirect_uri=127.0.0.1`）的区别在于
  允许传入任意 Web `redirectURIs`；`opts = { clientName, redirectURIs, scopes? }`，
  注册体 `token_endpoint_auth_method: 'none'`、
  `grant_types: ['authorization_code','refresh_token']`、`response_types: ['code']`，
  接受 HTTP 200/201。
- **`createWebAuthorizationRequest(meta, opts)`** — 构造 Web OAuth 授权请求：生成
  PKCE verifier + S256 challenge + CSRF `state`，按 OAuth 2.1 拼装 authUrl
  （`response_type=code`、`code_challenge_method=S256`、`state`、空格连接的 `scope`、
  可选 `login_hint`）。返回 `WebAuthorizationRequest`
  （`{ authUrl, state, verifier, clientID, redirectURI, serverURL, createdAt }`），
  发起方应整体持久化为 pending 状态。
- **`completeWebAuthorizationRequest(pending, params, signal?)`** — 完成 Web OAuth：
  校验 `params.state === pending.state`（CSRF 防护，不匹配抛 `ErrStateMismatch`），
  依次 `discoverWebOAuthMetadata` → `exchangeCode` → `newTokenSet`，返回可持久化的
  `TokenSet`。
- **`generateState()`** — 生成 32 字节加密随机 `state`（base64url 无填充），与
  `generateCodeVerifier` 共用随机源。
- **`ErrStateMismatch`（`'state_mismatch'`）** — Web OAuth callback `state` 不匹配
  错误码，加入 `LoginErrCode` 联合类型。
- **`Config.oauthMetadataProfile?: 'web' | 'desktop'`** — 新增客户端配置项，决定
  **所有 token 生命周期的 metadata 发现**走哪个 well-known 端点，覆盖
  `ensureToken()` 刷新、`forceRefresh()`（401 强制刷新）以及 `logout()` 吊销
  （revoke）三条路径——不止 `ensureToken`。默认 `'desktop'`，未设置时对既有调用方
  零影响；浏览器 Web OAuth 签发的 token 其 refresh / revoke 必须走 Web token /
  revocation 端点，否则会打到桌面 loopback 端点导致刷新失败或吊销无效，故 csign 等
  Web 应用应显式配 `'web'`。`login()` 桌面 loopback 授权路径仍固定走 `'desktop'`
  发现，不受此配置影响。

---

## [1.3.2] — 2026-05-20

> 生产闭环实施计划（`Acosmi-Compliance-SDK-Csign-PC-CrabCode-生产闭环实施计划-2026-05-20`）
> Phase 1 / Phase 5 / Phase 7 的 SDK 侧收口版本。

### Added

- **`ScopeComplianceReportsWrite`（`compliance:reports:write`）** — 新增第 13 个
  细粒度 compliance scope，专用于创建出证报告。`complianceScopes()` 已包含该 scope，
  字面量与 Go `DesktopOAuthScopes` / `ScopesSupported`、Java `ComplianceScopes`
  三端一致。
- **Compliance 方法状态分级** — `docs/compliance.md` 新增「Method Status」一节，
  把每个 `client.compliance.*` 方法标注为 `production-ready` / `gated` /
  `draft contract` / `internal-only` 四档；`gated`（`publishReport` / `signEnvelope` /
  `createH5SigningUrl` / `approveSealApproval`）在服务端 step-up / 闸门未闭合前会
  一致 fail-closed，SDK 不重试、不伪成功。`internal-only`（distribution billing /
  provider raw / callback / CFCA 材料）不在 SDK 调用面。

### Changed

- **创建出证报告需要新 scope** — `client.compliance.createReport` 对应的服务端
  scope 从 `compliance:reports:read` 切换到独立的写 scope
  `compliance:reports:write`。调用 `createReport` 的应用必须在 `login()` 时申请
  `ScopeComplianceReportsWrite`；在该 scope 发布前签发的旧 token 不含此 scope，
  存量用户需重新走一次 OAuth 授权流程才能继续创建报告。`getReport` /
  `downloadReport` 继续用 `compliance:reports:read`，`publishReport` 继续用
  `compliance:reports:publish` + step-up（发布闸门不变）。
- **`verifyEvidencePublic` 可匿名调用** — 公开验真不再要求先 `login()`：未持有
  token 时 SDK 直接发匿名请求，不再抛 `not authorized, call login() first`；已持有
  token 时附带 `Authorization` 以保留审计上下文。public 端点收到 `401` 不触发
  `forceRefresh`、不做 refresh replay。

### Safety

- 公开验真匿名链路与认证写链路边界保持不变：写方法仍不自动 retry、401 不刷新重放；
  匿名 public verify 不复用 `/api/v4`，走 `client.complianceURL(path)`。

---

## [1.3.1] — 2026-05-20

### Changed

- 修订 npm 包短介绍和搜索关键词，明确 SDK 同时覆盖模型网关、
  Agent Run Gateway 与 Compliance（电子证据、时间章、报告、签署 envelope）
  统一客户端能力。

---

## [1.3.0] — 2026-05-20

### Added

- **Compliance SDK client** — 新增 `client.compliance` 子客户端，覆盖电子证据、
  时间章、证据包、报告、签署 envelope、用印审批和 provider request 脱敏状态轮询。
- **`Config.complianceBaseURL` / `Client.complianceURL(path)`** — compliance API 使用
  独立 base URL，未配置时默认 `${serverURL}/admin-api`，不复用既有 `/api/v4`
  模型网关路径。
- **Compliance public types** — 新增 `src/compliance-types.ts`，只暴露 Acosmi 公共领域
  DTO；不包含 provider product/user/transaction/project/seal-provider 字段，不包含证书、
  私钥、keystore、provider raw payload、storage key、subject snapshot 或 billing commit 内部字段。
- **Compliance error classification** — 新增 `src/compliance-errors.ts`，把 Java 数值业务错误码
  映射到 SDK symbolic key，并提供 `classifyComplianceError` / `isComplianceBusinessError`。
- **Compliance status helpers** — 新增稳定状态与错误码辅助函数，供前端区分 step-up、
  gate closed、provider not configured、local verify failed、billing not committable 等状态。
- **Compliance scopes** — 新增 12 个细粒度 compliance scope 常量和 `complianceScopes()`。
- **Examples and docs** — 新增 `docs/compliance.md` 以及 3 个示例：
  `examples/compliance-read.ts`、`examples/compliance-evidence-timestamp.ts`、
  `examples/compliance-envelope.ts`。
- **Tests** — 新增 compliance client 与 compliance scopes 单元测试，覆盖 URL 拼接、
  `Authorization`、`Idempotency-Key`、GET 401 refresh retry、write no-retry/no-401-replay、
  CommonResult 解包、数值错误码分类、隐私边界和 polling 终态。

### Changed

- `README.md` 增加 compliance 快速开始、scope 申请、base URL 配置、evidence +
  timestamp/report 示例、provider request polling、step-up/gate closed 错误处理、
  idempotency key 持久化和安全禁止项说明。
- Packed tarball smoke test 覆盖 `client.compliance`，确保 consumer 视角能解析新增
  declaration merging 和导出的 compliance 类型。
- `package.json.files` 现在包含 `docs/compliance.md` 和 `examples/`，npm 包随附用户文档
  与可运行示例；开发手册仍保留在仓库中，不随包发布。

### Safety

- Compliance write methods do not auto retry and do not refresh/replay on 401.
  GET read methods still allow one safe 401 refresh retry.
- All compliance write methods accept `Idempotency-Key` through `ComplianceWriteOptions`；
  callers should persist keys and reuse the same key when resuming the same business action.
- SDK code, docs, tests, examples, and package files do not include provider materials,
  credentials, real provider endpoints, signing containers, archives, jars, passwords,
  or raw provider payloads.

---

## [1.2.0] — 2026-05-18

### Added

- **`ManagedModel.inputModalities`** — 新增可选字段, 类型 `Array<'text' | 'image'>`, 描述模型可接收的用户输入模态; 'image' 表示模型可直接接收 screenshot/image 输入. listModels / listModelsWithStatus 在写缓存与返回前会归一化上游 snake_case 字段名 `input_modalities` → camelCase `inputModalities` (兼容老网关), camelCase 与 snake_case 同时存在时 camelCase 胜.

- **`ModelCapabilities.supports_desktop_visual_understanding`** — 新增可选字段, 标识模型适合作为桌面截图解析 sidecar (输入 screenshot, 输出结构化 UI 描述, 供非多模态主模型消费). 与 `inputModalities=['image']` 是正交两件事: 前者描述"模型能不能吃图", 后者描述"运营是否把该模型标为桌面 UI 解析专用 sidecar". `zeroModelCapabilities()` 显式置 `false`, 避免 `undefined` 导致调用方误判.

- **`InputModality`** 类型导出 — `'text' | 'image'`.

- **Model catalog helpers (4 个)** — CrabCode desktop automation / computer-use 选模型用, 严格按 SDK 字段, 禁止模型名 substring 推断:
  - `modelSupportsInputModality(model, modality): boolean`
  - `modelSupportsImageInput(model): boolean`
  - `findFirstModelByInputModality(models, modality): ManagedModel | null` — 按 catalog 顺序, 跳过 `isEnabled === false`
  - `findDesktopVisualUnderstandingModel(models): ManagedModel | null` — 选择规则: isEnabled !== false + capabilities.supports_desktop_visual_understanding === true + inputModalities 含 'image' + isDefault 优先 / 否则 catalog 顺序第一个

### Notes

- 上游 `ManagedModel` 缺失 `inputModalities` 时, SDK 保留 `undefined` 不自动补 `['text']` — 调用方必须保守按 text-only / unknown 处理, 严禁默认假设支持 image.
- 客户端不应硬编码模型名, 应完全依赖 SDK catalog 能力字段做模型选择.
- 23 新单测全绿 (8 listModels 归一化 + 15 helpers); 全量 79/79 passed, typecheck/lint/build clean.

---

## [1.1.0] — 2026-05-06

### Added

- **Agent Runs SDK Gateway** — 新增 `client.agentRuns` namespace，作为 CrabDesign、CrabCode、CrabClaw 等下游产品接入 Acosmi 云端智能体循环的正式 SDK 协议边界：
  - `create(req, signal?)`
  - `stream(runId, opts?, signal?)`
  - `run(req, opts?, signal?)`
  - `cancel(runId, signal?)`
  - `get(runId, signal?)`
  - `listArtifacts(runId, signal?)`
  - `downloadArtifact(runId, artifactId, signal?)`
  - `submitLocalToolResult(runId, result, signal?)`
  - `runWithLocalTools(req, handlers, opts?, signal?)`

- **Agent Run protocol types** — 新增 `AgentRunCreateRequest`、`AgentRunStreamEvent` discriminated union、`AgentRunArtifact`、`AgentRunStreamError` 等公开类型。SDK public API 使用 camelCase，HTTP wire-format 使用 snake_case。

- **Local tool bridge protocol** — SDK 不内置产品专属本地文件读取逻辑；`local_tool_request` 由下游处理，并通过 `submitLocalToolResult({ requestId, ok, content | error })` 返回。便捷封装 `runWithLocalTools` 支持 handler 超时、拒绝和取消。

- **Durable Agent Run Gateway contract** — Nexus Agent Run Gateway 使用租户隔离的 durable run store 持久化 run 状态、SSE event、artifact 和 local tool result；stream 支持断线后的 durable event replay，并将 local tool request 真正桥接到 ADK function call 等待点。

- **Exact usage settlement** — Agent Runs 结算只接受 provider/ADK 透传的 `exact: true` usage，并通过 tk-dist `SettlePrecise(input/output/cacheRead/cacheCreate)` 精算；若 provider 未返回精确 usage，服务端会释放 hold 并返回 `usage_missing_released`，不会用字符数或 token 估算扣费。

### Changed

- **401 retry policy for Agent Runs** — Agent Runs 客户端只对 GET/stream/download 等安全查询做单次 401 refresh retry；`create`、`submitLocalToolResult` 等可能产生副作用的 POST 不自动重放，避免重复创建 run 或重复计费。

### Tests

- 新增 `test/agent-runs.test.ts`，覆盖 create 字段序列化、完整流事件解析、401 refresh 策略、error 事件结构化抛出、local tool result payload、artifact 下载文件名/content-type 解析。
- `scripts/smoke-pack.mjs` 增加 consumer 视角的 `client.agentRuns` 类型调用验证。

## [1.0.2] — 2026-05-06

### Fixed

- **多进程共享 `~/.acosmi/tokens.json` 撞 `HTTP 400: refresh token not found` 根治** —
  `Client.ensureToken` / `Client.forceRefresh` 在 `withMu` 临界区内从不 reload 磁盘,
  导致 P1 完成 refresh token rotation 写盘后, P2 内存仍持旧 R0,下一次 refresh 必然
  撞网关 400 invalid_grant。CrabCode TUI 多窗口 / `crabclawskill` 并发等典型场景命中。

  双层修复:

  - **Layer 1 — reload-before-refresh** (`src/client.ts`):新增 `Client.syncFromDisk()`
    在 `ensureToken` / `forceRefresh` 进入临界区后立刻 `store.load()`,若磁盘
    `refresh_token` 与内存不同则采纳磁盘新版,重判过期 — 未过期直接 fast-return
    (跳过本进程多余 refresh, 同时避免拿已 invalidated 的 R0 撞网关)。
  - **Layer 2 — 跨进程临界区** (`src/store.ts`):`TokenStore` 加可选
    `withLock?<T>(fn): Promise<T>` 方法(向后兼容,自定义 store 不实现自动回退到 L1
    窄窗口);`FileTokenStore` 实现 sidecar `<path>.lock` + `O_EXCL` 创建语义 + 60s
    旧锁回收 + 30s 获取超时 + 30+jitter ms backoff,真正消除残余 TOCTOU。
    `Client.storeWithLock(fn)` helper 把整段 `load → check → refresh → save` 包进
    跨进程临界区。

- **`FileTokenStore.save` 改 atomic rename** (`src/store.ts`) — 写到
  `<path>.tmp.<pid>.<ts>.<rand>` 后 `fs.rename` 到正式路径,POSIX 上 `rename(2)`
  同分区原子, Windows 上 `ReplaceFile`。读端永远看到完整旧/新 JSON,不会读到截断半
  文件(`Client.create.store.load` 在另一进程写入中间触发也不会 JSON parse 失败)。

### Added

- **`fileLockDefaults` 公开常量** (`src/store.ts`) — 暴露 `acquireTimeoutMs` (30s) /
  `staleMs` (60s) / `retryBaseMs` (30) / `retryJitterMs` (70),便于测试与诊断。

- **回归测试 7 项**:
  - `test/auth/multi-process-refresh.test.ts` (4 项):双 Client 共享 FileTokenStore
    的 rotation 竞态核心回归 / P2 磁盘新 RT 也过期需 refresh / forceRefresh 也走
    syncFromDisk / 无 rotation 时 0 影响 v1.0.1 行为。
  - `test/store/file-token-store.test.ts` (3 项 + 4 子):atomic save 终态完整 /
    并发 save 不混合 / 双 store 实例临界区互斥 / 旧锁自动 break / 错误路径释放锁 /
    in-process 串行化。

### Compatibility

- **无破坏性变更**:`TokenStore.withLock` 是可选方法,1.0.x 自定义 store 实现 0 改动。
- **API 兼容**:`Client.ensureToken` / `forceRefresh` 签名不变,`FileTokenStore` 构造器
  不变。
- **行为兼容**:单进程场景与 v1.0.1 完全一致(磁盘 RT 与内存一致时 syncFromDisk 早返,
  flock 单进程零竞争 ~1ms 开销)。

### Notes

- **Go SDK 镜像修复待发**:`acosmi-sdk-go` 同根因(`client.go:316-383` `ensureToken` +
  `:2143-2168` `forceRefresh` + `store.go` `FileTokenStore` 缺 flock),将在 v0.19.1
  对齐修复。
- **NFS / 跨机共享警告**:`O_EXCL` 在 NFS 上不保证原子。FileTokenStore 设计目标是本地
  文件系统(用户家目录)。真要跨机共享 token, 应实现自定义 Keychain / 数据库 store。

## [1.0.1] — 2026-05-01

> **Released**: sdk 仓 commit `0d8c0a9` + tag `v1.0.1` → release.yml CI 全自动 npm publish。已通过 audit Part 2 实拉验证 (`npm i @acosmi/sdk-ts@1.0.1` consumer 视角 smoke `tsc --noEmit` 全绿,9 处 declare module 在 dist/node/index.d.ts 行 548/571/592/601/645/654/677/720/761 全包名)。

### Fixed

- **Layer 1 — packaging**:`tsup.config.ts` 三 entry 显式声明 `outExtension: ({ format }) => ({ js: format === 'esm' ? '.mjs' : '.cjs' })`,让产物与 `package.json.exports` 8 处 `.mjs` 引用对账。修复 1.0.0 在 bun / Node ESM 下 `Cannot find module '@acosmi/sdk-ts'`。
- **Layer 2 — d.ts augmentation**:9 处 `declare module` 由相对路径(`'../client'` / `'./client'`)改为包名 `'@acosmi/sdk-ts'`:
  - `src/client/{wallet,entitlements,packages,notifications,tools,skills}.ts`(6 处)
  - `src/{ws,sanitize-bridge,bug-report}.ts`(3 处)

  修复后 augmentation 在 consumer 视角合并到 inline `declare class Client`,50+ 方法(`getBalance` / `submitBugReport` / `browseSkills` / `getWalletStats` / `listNotifications` / `chat` 等)在 user 项目可正常 typecheck。
- **tsconfig.json**:附带加 `baseUrl` + `paths "@acosmi/sdk-ts": ["./src/client.ts"]`,让源码 typecheck 阶段 self-reference 也能合并到 class Client。

### Added

- **`scripts/smoke-pack.mjs`** + `prepublishOnly` 末尾追加 `&& npm run test:pack`:跨平台 Node 脚本(Windows + Linux/macOS),在 `npm publish` 前从 packed tarball 装临时 consumer 项目跑 `tsc --noEmit`,验证 9 处 augmentation 在 consumer 视角合并成功。拦截"源码 typecheck 过 / packed 产物 broken"模式(1.0.0 翻车的根因机制)。

## [1.0.0] — 2026-05-01 [DEPRECATED]

> **⚠ DEPRECATED**:双层 broken packaging。请升级到 1.0.1+:`npm install @acosmi/sdk-ts@latest`。
>
> 已通过 `npm deprecate @acosmi/sdk-ts@1.0.0 'broken packaging, use 1.0.1+'` 标记,安装时会显示 deprecation warning。

### 已知问题(已在 1.0.1 修复)

- `package.json.exports` 8 处 `.mjs` 引用指向不存在的文件(tsup 实际输出 `.js + .cjs`)— bun/Node ESM resolver 报 `Cannot find module`,仅 CJS `require()` 可用。
- 9 处 d.ts augmentation 用相对路径,packed 产物中路径不可解析 — `getBalance` / `submitBugReport` 等 50+ 方法在 consumer typecheck 时 TS2339(`Property X does not exist on type 'Client'`)。

### 端口源

- `acosmi-sdk-go` v1.0.0 全量端口
- 36/36 vitest 全绿,源码 typecheck/lint/build 0 错误
- 翻车机制:`prepublishOnly` 仅跑源码 typecheck/vitest/build,不验证 packed product 在 consumer 视角能否解析

[2.15.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.15.0
[2.14.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.14.0
[2.13.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.13.0
[2.12.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.12.0
[2.11.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.11.0
[2.10.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.10.0
[2.9.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.9.0
[2.8.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.8.0
[2.7.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.7.0
[2.6.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.6.0
[2.5.1]: https://github.com/acosmi/sdk-ts/releases/tag/v2.5.1
[2.4.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.4.0
[2.3.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.3.0
[2.2.1]: https://github.com/acosmi/sdk-ts/releases/tag/v2.2.1
[2.2.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.2.0
[2.1.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.1.0
[2.0.1]: https://github.com/acosmi/sdk-ts/releases/tag/v2.0.1
[2.0.0]: https://github.com/acosmi/sdk-ts/releases/tag/v2.0.0
[1.9.0]: https://github.com/acosmi/sdk-ts/releases/tag/v1.9.0
[1.6.0]: https://github.com/acosmi/sdk-ts/releases/tag/v1.6.0
[1.5.1]: https://github.com/acosmi/sdk-ts/releases/tag/v1.5.1
[1.5.0]: https://github.com/acosmi/sdk-ts/releases/tag/v1.5.0
[1.4.2]: https://github.com/acosmi/sdk-ts/releases/tag/v1.4.2
[1.4.1]: https://github.com/acosmi/sdk-ts/releases/tag/v1.4.1
[1.4.0]: https://github.com/acosmi/sdk-ts/releases/tag/v1.4.0
[1.3.2]: https://github.com/acosmi/sdk-ts/releases/tag/v1.3.2
[1.3.1]: https://github.com/acosmi/sdk-ts/releases/tag/v1.3.1
[1.3.0]: https://github.com/acosmi/sdk-ts/releases/tag/v1.3.0
[1.2.0]: https://github.com/acosmi/sdk-ts/releases/tag/v1.2.0
[1.1.0]: https://github.com/acosmi/sdk-ts/releases/tag/v1.1.0
[1.0.2]: https://github.com/acosmi/sdk-ts/releases/tag/v1.0.2
[1.0.1]: https://github.com/acosmi/sdk-ts/releases/tag/v1.0.1
[1.0.0]: https://www.npmjs.com/package/@acosmi/sdk-ts/v/1.0.0

<!-- 1.7.0 / 1.8.0 / 1.8.1 / 2.5.0 为未单独发版的内部迭代（无 git tag、无 npm 版本，内容并入下一个发布），故无链接定义。
     2026-08-02 实证：git ls-remote --tags（v1.6.0 直跳 v1.9.0、v2.4.0 直跳 v2.5.1）+ npm view @acosmi/sdk-ts versions 同形。 -->
