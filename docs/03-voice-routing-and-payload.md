# 03. 语音请求路由、Payload 与降级机制全链路

> **时效性说明**：分析于 **2026-10-29**（2026 年 11 月初前后的客户端版本），对象为 ChatGPT Windows 桌面端（Codex 壳）`26.1023.6621.0`。  
> **方法与边界**：基于 `app.asar` 静态读取，**全程只读**，未改客户端、未置位调试开关、未抓包。  
> **证据标注**：`[实测]` = 代码直接可见；`[推断]` = 由多处证据推导。

---

## 一句话总结

一次语音通话请求本质是向 `https://chatgpt.com/realtime/{vp|vps|wm}` 发起一次 `POST` 请求，携带本地 WebRTC `SDP` 与经白名单过滤的 `session` JSON。所谓「路由不可预测」并非逻辑随机，而是 `chat_mode` 在客户端即由对话创建时的来源字段锁定，但界面上并无对应状态提示。

---

## 一、完整请求链路

```text
按下语音按钮
  ↓
sessionType$()          判定 vp / wm（四道判断，无隐藏逻辑）
  ↓
voicePath()             拼接 /realtime/vp | /realtime/vps | /realtime/wm
  ↓
$t()                    确定 base URL = https://chatgpt.com
  ↓
Oi()                    构造 session payload（按白名单字段过滤）
  ↓
ji()                    补全 backend_model / 过滤 alpha 模型
  ↓
bi()                    决定 deprecate_celsius
  ↓
startTransceiverSession()
  ↓
POST FormData{sdp, session} + Authorization: Bearer <codex token>
  ↓
服务端返回 answer SDP → WebRTC 建连完成
```

---

## 二、接口路径与 Base URL

```js
voicePath(e,t,n){
  let r = '/realtime';
  return this.sessionType(e,n)==='wm' ? `${r}/wm` : `${r}/vp${t==='standard'?'s':''}`
}
```

| 路径 | 适用模式 |
|---|---|
| `/realtime/vp` | `advanced`（旧版语音） |
| `/realtime/vps` | `standard`（旧版低配语音） |
| `/realtime/wm` | `wingman` / Live |

Base URL 恒定主站（`[实测]`，非桌面端私有端点）：

```js
function $t(e){
  return window.location.hostname.endsWith('chatgpt-staging.com')
    ? 'https://chatgpt-staging.com' : 'https://chatgpt.com'
}
```

---

## 三、URL Query 参数

```js
fn = (logCall, dcid=0, instant) => {
  let r = new URLSearchParams;
  r.set('dcid', dcid.toString());
  logCall && r.set('log_call','1');
  instant && (r.set('instant_connect','1'),
              instant.refresh && r.set('refresh','1'),
              instant.serverUfragId && r.set('ufrag', instant.serverUfragId));
  return r.toString()
}
```

| 参数 | 含义 | 触发条件 |
|---|---|---|
| `dcid` | 数据通道编号 | 总是携带（默认 `0`） |
| `log_call=1` | 通话日志开关 | 调试位 `tomato` 开启时 |
| `instant_connect=1` | 秒连预热流程 | `type === 'instant_connect'` |
| `refresh=1` | 刷新预热连接 | `prefetch` 且已有 `ufrag` |
| `ufrag=` | 服务端分配的 ICE 标识 | 存在 `serverUfragId` 时 |

`[实测]`

---

## 四、请求体与请求头

FormData 仅包含两个字段：

```js
o.append('sdp', r.sdp);
o.append('session', JSON.stringify(i));
```

请求头：

```js
Authorization: `Bearer ${accessToken}`
OAI-Location: <lat,lon,accuracy>     // 读取自 oai-ll cookie
[Be.proofToken]: <token>
[gizmo header]                        // gizmo 项目上下文
```

`[实测]`

---

## 五、Payload 字段白名单（核心）

```js
gi = {
  vp: [conversation_id, deprecate_celsius, entrypoint_id, model_slug, model_slug_advanced,
       thinking_effort, voice, language_code, voice_mode, conversation_mode,
       history_and_training_disabled, enable_message_streaming, model_speaks_first,
       voice_landing, timezone_offset_min, user_locale, jobs_mock_interview_config,
       system_prompt_type],
  wm: [conversation_id, deprecate_celsius, entrypoint_id, model_slug, backend_reasoning_effort,
       voice, language_code, voice_landing, timezone_offset_min, timezone, user_locale,
       history_and_training_disabled, conversation_mode, system_hints, bidi_prompt_overrides,
       bidi_system_prompt_override, structured_system_prompt_personality_override,
       chat_mode, backend_model, backend_thinking_effort, backend_service_tier, client_tools]
}
```

`wm` 独有字段包括：`backend_model`、`backend_thinking_effort`、`backend_service_tier`、`chat_mode`、`client_tools`、`system_hints`、三个 `bidi_*` 字段、`structured_system_prompt_personality_override` 以及 `timezone`。  
`backend_*` 前缀表明 **Live 将语音前端模型与后端推理模型（`backend_model`）在协议层彻底解耦**。`[实测]`

---

## 六、`chat_mode` 与 `conversationOrigin`

```js
// voice-session-parameters
Ci = atom(({conversationId, composerContext}, {get}) => {
  let origin = composerContext == null ? get(le, conversationId) : composerContext.conversationOrigin;
  return { isWorkConversation: origin === 'tpp', selectedModel, thinkingEffort }
})

// 构造 payload
chat_mode: isWorkConversation ? 'work' : 'chat'
```

决定 `chat_mode` 的唯一条件是对话的 `conversationOrigin` 是否为 `'tpp'`，与当前界面所在标签页或触发按钮位置无关。`[实测]`

`conversationOrigin` 默认值为 `null`（普通对话），值域包含四类：

| 值 | 含义 | 来源 |
|---|---|---|
| `null` | 普通对话 | 本地新建默认 |
| `'tpp'` | Work | **客户端主动写入** |
| `'non-tpp'` | 显式标记为非 Work | 侧边栏本地线程 |
| `'flora'` | 另一条产品线 | 与 `tpp` 同级处理 |

已知客户端显式写入 `'tpp'` 的位置：
1. 写作风格样本提交：`me(d, { conversationId: i, conversationOrigin: 'tpp', ... })`
2. 自动化 / `/scheduled` 计划任务页：`bt(e, { conversationId: li(), conversationOrigin: 'tpp', ... })`
3. 侧边栏 Work 线程标记：`Lxe({ hostId: t, conversationOrigin: 'tpp' })`

此外，界面的 `sidebarProductMode`（`work` / `chat`）与对话自身的 `conversationOrigin` 属于**两套独立状态**，不同步时就会出现界面显示为 Chat、底层却发送 `chat_mode: 'work'` 的错位感。`[推断]`

---

## 七、`backend_model` 解析规则

```js
backend_model = (isWorkConversation && workModelSlug) ? workModelSlug : selectedModel.slug
```

在 `ji()` 中进一步处理：

```js
if (chat_mode !== 'work' && backend_model === 'auto') {
  backend_model = versionOptions[0].modelSlugByLane.auto ?? backend_model
}
```

- **Chat 模式**：客户端会将 `'auto'` 翻译为具体的默认模型 slug 再发出。
- **Work 模式**：`'auto'` 原样发出，交由服务端按 Work 配置解析。`[实测]`
- `backend_service_tier` 取值为 `'fast'` / `'standard'` / `undefined`（Work + `local` 上下文时置空）。`[实测]`
- **模型列表来源**：客户端源码中不硬编码具体新型号名称，全部依赖服务端下发的 `modelConfigBySlug`、`versionOptions[].modelSlugByLane` 与 `alphaModelSlugs`。`[实测]`

---

## 八、鉴权机制

无独立的语音专用鉴权接口。基类方法 `getVoiceAccessToken()` 仅作注入点，实际 token 复用浏览器登录态：

```js
atom(get => get(authGlobal)?.accessToken)
window.addEventListener('codex-browser-auth-changed', ...)
```

一旦登录态变更，已预热的连接立即作废。`[实测代码 + 推断注入路径]`

---

## 九、秒连（Instant Connect）预热与竞速

Statsig layer `391813552` 的客户端默认参数：

```js
{
  cache_ttl_ms: 4 小时,
  enabled: false,
  microphone_permission_eligibility_enabled: false,
  new_user_eligibility_enabled: false,
  new_user_window_days: 7,
  recent_voice_window_days: 30
}
```

- 默认仅对**最近 30 天内使用过语音**的用户触发预热，否则记录 `NO_WARM_SESSION_NOT_RECENT_VOICE_USER` 并跳过。
- 预热会建立缓存连接 `pc1`，点击通话时同时建立新连接 `pc2` 进行竞速，先通者胜出。
- 缓存 key 由 `accessToken` 与 payload 白名单字段哈希构成，TTL 为 4 小时。
- `standard` 模式不支持秒连，直接返回 `UNSUPPORTED_BACKEND_MODE`。`[实测]`

---

## 十、Proof-of-Work（PoW）

```js
static getProofToken(e){
  let t = e?.proofofwork;
  if (!t || typeof t !== 'object' || !t.required) return Promise.resolve(null);
  ...
}
```

服务端在 `voice status` 响应中按需下发 `{ required, seed, difficulty }`，未要求时不计算；另有一个常规 `proofToken` 请求头随每次请求发送，与 PoW 计算无关。`[实测]`

---

## 十一、代号与 Statsig ID 汇总

| 代号 | 含义 | 证据强度 |
|---|---|---|
| `vp` / `vps` | 旧版语音 `sessionType`（`vps` 为 `standard`） | 实测 |
| `wm` | `wingman` / Live `sessionType` | 实测 |
| `wingman` / `advanced` / `standard` | 三个 `voiceModel` 取值 | 实测 |
| `celsius` | 旧传输层代号（`deprecate_celsius` 控制下线） | 实测（行为）+ 推断（命名） |
| `feather` | 另一代传输层代号 | 推断 |
| `bidi` | 双向流（bidirectional） | 推断 |
| `no_auth_bidi` | 免鉴权双向流（layer `2438435464`） | 实测 |
| `tpp` | Work 对话的 `conversationOrigin` | 实测（判定）+ 推断（缩写） |

| Statsig ID | 作用 | 证据强度 |
|---|---|---|
| `2860872286` | gate：命中强制 `sessionType = wm` | 实测 |
| `2616866877` | 下发 `existing_thread_voice_enabled` | 实测（旧版） |
| `2688454279` | voice policy config 的 key | 实测 |
| `2438435464` | layer：`no_auth_bidi_enabled` / `no_auth_bidi_composer_enabled` | 实测 |
| `227870931` | layer：`deprecate_celsius` | 实测 |
| `391813552` | layer：`instant_connect` 全量参数 | 实测 |
| `3563322242` | gate：Chat 模式「语音内继续对话」 | 实测 |
| `3012464398` / `3387372448` | 组合判断（`Ti`），具体用途未完全确认 | 实测存在 |

---

## 十二、客户端可见的模型降级逻辑

### 12.1 排除：`degraded` 状态仅指网络质量

```js
connectionState = 'degraded'   // degradedDurationMs / degradedIndicatorCount / degradedIndicatorDurationMs
```

属于网络质量 UI 指示，与模型降级无关。`[实测]`

### 12.2 模型选择权按套餐区分

```js
function ANr(e, t, n, r){
  let i = e(mv),
      s = ('plan' in i && i.plan !== FREE && i.plan !== GO && i.plan !== FREE_WORKSPACE) || false,
      u = s ? l?.slugs.find(e => $ne(c,e)?.model_lane === (o ? 'auto' : 'instant')) : void 0,
      d = u != null && ... ? u : r.defaultModelSlug;
  return { slug: d, thinkingEffort: null, ... }
}
```

- **付费档**（非 `FREE` / `GO` / `FREE_WORKSPACE`）：可按 `model_lane` 从 `versionOptions` 选择 `auto` / `instant`。
- **免费档**：`u` 为 `undefined`，直接落入服务端指定的 `r.defaultModelSlug`。`[实测]`
- **工作区策略覆盖**：当 `workspaceModelPolicy?.newThreadPrecedence === 'prefer_policy'` 时，新对话模型强制采用管理员策略而非用户上次选择。`[实测]`
- **Work 与 Chat 独立存储选型**：`TNr(e, t, n){ t === 'tpp' ? hNr(...) : e.set(DNr, n) }`，两边模型选择互不继承。`[实测]`
- **语音侧服务档位**：`backend_service_tier` 仅支持 `'fast'` / `'standard'`；`backend_reasoning_effort` 默认 `'instant'`。`[实测]`

> **边界声明**：服务端在收到请求后是否基于算力容量进行动态降档，无法从客户端静态代码证明或否定。

---

## 十三、五项核心判断

1. **调试位而非灰度**：`potato`、`tomato` 与 `browser-voice-mode-redirect` 的 atom 全部硬编码为 `false`，且 `set*` 无调用点，属于本地未接线调试钩子。`[实测]`
2. **演进方向是「语音主入口化」**：嗓音/推理模型解耦 + `chat_mode` 跨产品线路由 + `home_takeover_enabled` / `incall_banner_enabled` + 秒连预热 + 下线 `celsius`。`[推断，多证据一致]`
3. **收拢至 Live 的退出开关已预留**：唯一可关闭 `advanced` 的机制是在服务端 `disabled_tools` 中加入 `advanced_voice`（关闭后回落至 `standard`）；目前没有任何开关可关闭 `standard`。`[实测]`
4. **「路由混乱感」源于状态不可见**：`chat_mode` 由隐藏的 `conversationOrigin` 决定，UI 上无任何标识。`[实测 + 推断]`
5. **降级在客户端体现为选择权分层**：免费档无 `model_lane` 挑选权；服务端容量降档在客户端不可见。`[实测 + 边界声明]`
