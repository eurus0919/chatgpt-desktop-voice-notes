# 01. ChatGPT 桌面端「已有 Chat 无语音入口」静态分析

> **时效性说明**：分析于 **2026-10-29**（2026 年 11 月初前后的客户端版本），基于 Windows MSIX 包 `OpenAI.Codex`（`26.1023.6123.0`）本地 `app.asar` 只读静态读取，后续版本可能已变更。  
> **边界声明**：未读取 `localStorage` / IndexedDB / 缓存（可能含凭据），未开启 DevTools、未抓包、未修改任何配置。

---

## 1. 应用身份与架构

### 1.1 客户端版本（实测）

| 项目 | 值 |
|---|---|
| 包类型 | MSIX（Windows Store 分发） |
| 包名 | `OpenAI.Codex` |
| PackageFullName | `OpenAI.Codex_26.1023.6123.0_x64__2p2nqsd0c76g0` |
| MSIX 注册版本 | `26.1023.6123.0`（AppxManifest Identity 同值） |
| 主程序版本 | `156.0.8078.48`（Chromium 内核版本号，非应用版本号） |

包内 `app\resources\owl-app.ini` 静态写入了 `AppVersion=26.1023.50603`，但 MSIX 实际注册版本为 `26.1023.6123.0`，说明 `owl-app.ini` 属于打包时写入的静态元数据，未随补丁同步更新。

### 1.2 前端架构（直接证据）

该桌面端并非纯在线网页壳，主界面由本地打包的 Vite 前端驱动：

- `app.asar` 大小约 `659,553,390` 字节，包含 `22,333` 个文件
- 主界面资源：`/webview/index.html`（15,234 B）+ `/webview/assets/*.js`（21,459 个文件）
- 主进程 `/vite/build/main-CP9z2iYn.js`（5,250,332 B）中另有 `loadURL` 跳转 `chatgpt.com` 的逻辑，仅用于登录、checkout、workspace settings 等子流程
- 内部代号 `owl`（`owl-electron-app.json`：`"runtimeName": "owl"`，构建路径含 `codex\codex-apps\electron`）

因此，语音入口的渲染条件完全位于本地前端代码之中，可静态定位；但决定条件的运行时开关值由服务端动态下发。

---

## 2. 语音按钮的渲染条件（精确位置）

### 2.1 按钮渲染总开关

文件：`/webview/assets/app-primary-8eba40dc50b2.js`，函数 `KQr`

```js
function KQr(e){
  let {isEntryPointEnabled:n, isStartButtonAllowed:r, realtimeControls:i, startsNewConversation:a} = e;
  let s = i.thread.phase;                       // 'inactive' | 'starting' | 'active' | ...
  let l = n && r && s === 'inactive' && i.isStartAvailable;
  return { isStartButtonVisible: l, label: d, toggle: p };
}
```

四个条件同时为真才渲染：`isEntryPointEnabled && isStartButtonAllowed && phase === 'inactive' && isStartAvailable`。

### 2.2 `isStartAvailable` 的判定逻辑

文件：`/webview/assets/app-initial-b0cd131b9dba.js`，函数 `_3s`（约 offset 9,990,000）

```js
let me = (o != null || N && r != null)
         && h                                    // isCapable('voice.thread' / 'voice.realtime')
         && g                                    // sourceComposerScope.supportsRealtimeVoice !== false
         && navigator.mediaDevices?.getUserMedia != null
         && typeof RTCPeerConnection < 'u';
// ...
return { isStartAvailable: me, ... };
```

其中 `o = onStartNewConversation`，`r = conversationId`。

### 2.3 `N` —— 已有会话是否允许语音

同一函数内：

```js
let N = (!(C || T) || k)
        && ( O
             || E?.existingThreadVoiceEnabled === true
                && (!C || E?.aeonVoiceEnabled === true)
                && M );
```

符号含义（静态推断，依据同文件选择器命名与上下文）：

| 符号 | 含义 | 依据 |
|---|---|---|
| `C` | `An(IK, r)` = **isAeonThread**（Work/Codex 线程） | `IK` 在 `app-initial` 中即 `isAeonThread` 选择器 |
| `T` | `An(GC, w)` = in-window voice thread | 命名与 `Wms` 分支 |
| `k` | `xr(C \|\| T ? Kb : false)`，`Kb = e(Gb).isCapable` | 直接证据 |
| `O` | `V5a(y, x)` = isVoiceThread | 字段名 `isVoiceThread: O` |
| `E` | `xr(T \|\| u === 'in-window' ? Wms : $Mt)` | 直接证据 |
| `M` | `(hostId === 本地host) \|\| Bcs(S)` = voiceModeSupported | 直接证据 |

### 2.4 `E` 与 `existing_thread_voice_enabled` 来源

`Wms` 选择器（`app-initial`，约 offset 9,017,000）：

```js
Wms = Y(Q, ({get:e}) => {
  let t = e($Mt),                      // atom，默认 null
      n = e(Yv, `2616866877`);         // Statsig gate / dynamic config ID
  if (t == null || n == null) return null;
  let { value: r } = _jt(n.value, e(eNt));
  return qMt(r, t.session.overrides);
})
```

字段解析链（`app-initial`）：

```js
function qMt(e,t){ ... return {
  aeonVoiceEnabled: TAt(e),                 // -> bo().catch(!1).parse(e.aeon_voice_enabled)
  existingThreadVoiceEnabled: pMt(e),       // -> bo().catch(!1).parse(e['existing_thread_voice_enabled'])
  ... } }
const PMt = `existing_thread_voice_enabled`;   // offset ≈ 2,232,292
```

两个布尔开关默认值均为 `false`（`bo().catch(!1)`）。host 服务侧（`/webview/assets/initialize-app-host-services-9d4c4a1496a3.js`）同样以 `false` 兜底：

```js
function mA({ ..., existingThreadVoiceEnabled: f = !1, ... })
// 以及
let o = i?.existingThreadVoiceEnabled === !0;
```

### 2.5 已有会话侧的入参

文件：`/webview/assets/composer-content-a151cc8dbbb3.js`，组件 `AI`

```js
let Rt = !ye && !P && !be && !$e && !b && (!M || Ke) && !Je;   // isStartButtonAllowed
let zt = ze == null;                                            // startsNewConversation
Bt = { isEntryPointEnabled: h, isStartButtonAllowed: Rt,
       realtimeControls: pt, startsNewConversation: zt };
```

`h` 来自 props 的 `interactionsEnabled`，在已有普通会话里通常为 `true`，因此真正的卡点在于 `isStartAvailable`。

---

## 3. 根因解析

### 3.1 新建 Chat 与已有 Chat 的分支差异（高置信度静态推断）

- **新建 Chat（Home composer）**：`o = onStartNewConversation` 存在 → `(o != null)` 直接为 `true` → 只要媒体设备支持且 `isCapable('voice.realtime')` 为真，`isStartAvailable = true`，按钮正常显示，**完全绕开** `existing_thread_voice_enabled`。
- **已有 Chat**：`o` 为 `undefined`，`r = conversationId` 非空 → 必须满足 `N === true`。普通 Chat 的 `C`、`T`、`O` 均为 `false`，最终只剩 `existingThreadVoiceEnabled === true && M`。当账号未命中 Statsig `2616866877` 灰度开启该开关时，`N = false`，按钮不显示。

这与外部观察到的两类现象完全吻合：
1. **「新 Chat 发一条文字后语音按钮消失」**：首条消息发出后生成 `conversationId`，`onStartNewConversation` 失效，分支跌入 `N` 校验，按钮随之隐藏。
2. **「从新 Chat 启动语音会进入 Work」**：语音会话在桌面端默认以 `realtime_voice` 类型的线程管理，在产品分类上归入 Codex/Work 侧。

### 3.2 更底层的线程类型与权限限制（直接证据）

在 `app-initial` 的语音启动流程（`resume` 已有会话之后）：

```js
let { threadSource: a } = i;
if (!t.existingThreadVoiceEnabled && a !== 'realtime_voice')
  throw Error(`This thread is not a voice chat`);
```

同时，该开关还控制本地执行工作区的权限继承：

```js
resumeConversation({
  conversationId: n, model: null, reasoningEffort: null,
  workspaceRoots: t.existingThreadVoiceEnabled ? t.workspaceRootsForLocalExecution : ['/'],
  useAppServerPermissionDefault: !1,
  preserveServerConfiguration: r === ec,
  showThreadGoalResumeConfirmation: !1
}, ...)
```

**核心差异（桌面端 vs 网页/移动端）**：
- **网页端 / 移动端**：语音作为独立会话运行，当前文本对话仅作为上下文参考，不接管原线程本身。
- **桌面端（Codex 架构）**：语音必须绑定并接管一个 thread（`resumeConversation`），涉及本地工作区根目录权限边界。因此当 `existing_thread_voice_enabled` 关闭时，普通文本会话不仅前端不渲染入口，底层也会拒绝接管。

### 3.3 Work 会话的独立入口

当 `C`（`isAeonThread`）为 `true` 时，走 `aeon_voice_enabled` 独立开关。此外代码库中还存在其他 Work/Codex 语音入口（与 composer 麦克风按钮不同源）：
- `codex.commandDescription.notchVoice`（「Start voice in Mini or show the ongoing call」）
- `avatarOverlay.quickChatBar.startVoice`
- `codex-micro-bridge` / `codex-micro-settings` / `horizon-voice-orb-controller`

---

## 4. 其它候选原因与未验证项

- **`$Mt` atom 写入点未定位**：普通线程读取 `$Mt` 而非 `Wms`；若 `$Mt` 未被初始化，则 `E` 恒为 `null`。
- **前后端版本差**：桌面端 webview 资源静态打包在 MSIX 内，而网页端滚动发布，若两端对 `existingThreadVoiceEnabled` 的默认策略不同，也会产生客户端表现差异。
- **通话中切换模型按钮**：`voice-configuration-manager` 的 policy schema 中存在 `voice_model_picker_available`、`incall_voice_model_picker_available` 等字段及 `isInCallVoiceModelPickerAvailable` 方法，但静态全库检索未发现实际调用点，是否控制桌面端 UI 尚未验证。

---

## 5. 小结

已有普通 Chat 在桌面端缺少语音按钮，是**客户端架构约束（线程接管与工作区安全边界）**与**服务端灰度开关（Statsig `2616866877` 下发的 `existing_thread_voice_enabled`）**共同作用的结果，并非本地缓存损坏或安装异常。
