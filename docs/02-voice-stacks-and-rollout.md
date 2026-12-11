# 02. ChatGPT 桌面端双语音栈与三层灰度决策链

> **时效性说明**：分析于 **2026-10-29**（2026 年 11 月初前后的客户端版本），基于本地 `app.asar` 静态读取，未运行、未修改、未抓包。后续版本可能已迭代调整。

---

## 一、核心结论

**桌面端并不是「只有新版或只有旧版语音」，而是同时内置了两套并行的语音传输栈（`vp` 与 `wm`）**，各自拥有独立的后端接口路径、VAD（语音活动检测）实现与灰度开关，在运行时按上下文与服务端下发策略动态切换。

---

## 二、两套传输栈的物理差异（直接证据）

文件：`/webview/assets/voice-configuration-manager-28866b545f56.js`（注：文件名中的 hash 随版本构建变化）

```js
voicePath(e,t,n){
  let r = `/realtime`;
  return this.sessionType(e,n) === 'wm'
    ? `${r}/wm`
    : `${r}/vp${t === 'standard' ? 's' : ''}`;
}
```

| 维度 | `vp` 栈 | `wm` 栈 |
|---|---|---|
| 后端路径 | `/realtime/vp`、`/realtime/vps`（standard） | `/realtime/wm` |
| 产品对应 | Advanced / Standard | **GPT Live 1**（`wingman_model_name` 默认值） |
| 起停判定（VAD） | `speakingListeningTrigger` 返回 **`server`**（服务端 VAD） | 返回 **`energy`**（本地能量检测） |
| 音频采集约束 | 默认约束 | `getAudioConstraintsOverride$` 专用覆盖 |
| 模型选择能力 | 固定 | `voiceModel + modelSlug` 多档（`resolveVoiceOption$`） |

```js
speakingListeningTrigger(e){ return this.sessionType(e)==='vp' ? 'server' : 'energy' }
```

两套栈连最底层的「说话起停判定算法」都完全不同，说明它们是两套独立的语音工程管线。

---

## 三、三层灰度决策链（逐级降级）

### 第 1 层：上下文是否支持

```js
isWingmanUnsupportedContext(e,t){
  let n = t === void 0 ? D(e) : t;
  return (n != null && !this.isBidiProjectContextEnabled(e,n)) || B(e);
}
isBidiProjectContextEnabled(e,t){
  return (t===void 0 ? H(e,D(e)) : H(e,t))
      && this.readPolicyConfig(e).projects_enabled === true;
}
```

- 带有项目/工程上下文的会话，必须额外满足 `projects_enabled === true` 才允许使用 `wm`，否则直接退回 `vp`。
- 后续版本排查确认 `B(e)` 用于判断当前路由是否为 `/scheduled`（计划任务页），若是则同样判定不支持 `wm`。

### 第 2 层：Statsig 强制命中

```js
sessionType$(e,t){
  if (this.isWingmanUnsupportedContext(e,t)) return 'vp';
  let n = S(e, `2860872286`),      // Statsig gate
      r = I.getPotatoHint(e);       // 本地调试位（默认 false）
  if (n || r) return 'wm';
  let i = this.policyResolvedVoice$(e);
  return i==='standard' || i==='advanced' ? 'vp' : i==='wingman' ? 'wm' : 'vp';
}
```

### 第 3 层：Policy Config 定档

```js
policyResolvedVoice$(e, {disableNoAuthBidiExposureLog:t}={}){
  let n = this.readPolicyConfig(e), r = n.rollout_policy;
  if (e.get(g) == null) {                       // 用户未显式选择过
    return !this.isWingmanUnsupportedContext(e)
        && r === 'available_default'
        && e.get(h)?.getLayer(W,{disableExposureLog:n}).get(G,!1)
           ? 'wingman' : void 0;
  }
  if (e.get(N)) return 'wingman';
  let i = V(e), a = e.get(y).data?.voiceModePolicyVersion, o = n.rollout_version;
  return r === 'unavailable'
    ? (i === 'wingman' ? 'advanced' : this.normalizeFeatherTransportOnlyVoiceMode(e,i))
    : /* available_opt_in 分支 */;
}
```

`readPolicyConfig` 从服务端下发的 policy 对象读取配置，解析失败时兜底返回 `{}`。

---

## 四、`rollout_policy` 三档位与运营可配字段

| 值 | 含义 | 行为 |
|---|---|---|
| `available_default` | 默认开放 | Statsig layer 命中即直接启用 wingman |
| `available_opt_in` | 需主动开启 | 需在设置中手动选择 |
| `unavailable` | 未开放 | 强制回退至 `vp` |

当 `rollout_policy === 'unavailable'` 且 `unavailable_upsell_policy === 'coming_soon'` 时，`shouldShowWingmanComingSoon` 返回 `true`，设置界面会显示「即将推出」占位状态：

```js
shouldShowWingmanComingSoon(e,t){
  if (t !== 'vp') return false;
  let n = this.readPolicyConfig(e);
  return n.rollout_policy === 'unavailable'
      && n.unavailable_upsell_policy === 'coming_soon';
}
```

Policy Schema 中包含多个可远程调控字段：
- `rollout_version`（整数，与账号 `voiceModePolicyVersion` 比对）
- `projects_enabled`
- `wingman_model_name`（默认 `GPT Live 1`）
- `wingman_model_picker_default_display_name`（默认 `Live`）
- `incall_voice_model_picker_available`
- `wingman_model_picker_alternative_options`

---

## 五、设置页下拉框作为纯静态探针

```js
getBaseVoiceOptions(e){
  return this.isWmOptionAvailable(e)
    ? J.map(e => ({modelSlug:'', voiceModel:e}))
    : [{modelSlug:'', voiceModel:'advanced'}, {modelSlug:'', voiceModel:'standard'}];
}
```

其中 `isWmOptionAvailable` 判断 `rollout_policy` 是否为 `available_opt_in` 或 `available_default`。因此无需抓包即可通过设置页观察账号所处档位：
- 仅显示 `Standard` / `Advanced` → 账号处于 `unavailable` 档，`wm` 栈未开放。
- 出现 `Live` / `GPT Live 1` → 账号已进入开放档。

---

## 六、内部代号与 Statsig 数字 ID

同文件中存在多组迭代代号：`potato`、`tomato`、`feather`、`celsius`、`orbit`、`horizon`、`aeon`、`wingman`、`bidi`、`noAuthBidi`：
- `getPotatoHint` / `getTomatoHint`：本地调试标志位（非线上灰度）
- `deprecate_celsius`：旧传输层下线开关
- `normalizeFeatherTransportOnlyVoiceMode`：`feather` 传输层兼容逻辑
- `isNoAuthBidiEnabled` / `exposeNoAuthBidiExperiment`：免登录双向语音实验
- `restricted.orbit.voiceCall.start`：orbit 侧呼叫入口

已知 Statsig 数字 ID（gate / dynamic config 名，运行时取值由服务端下发）：

| ID | 用途 | 出处 |
|---|---|---|
| `2616866877` | 下发 `existing_thread_voice_enabled` / `aeon_voice_enabled` | `app-initial` `Wms` |
| `2860872286` | 强制切换至 `wm` 栈 | `voice-configuration-manager` `sessionType$` |
| `349610806` | gate（`Hms` 函数） | `app-initial` |
| `2256010998` | `crossHostHandoffEnabled` | `initialize-app-host-services` |
| `3312776353` | `runningSummaryEnabled` | 同上 |
| `1186680773` | `includeUltraReasoningEffort` | 同上 |
