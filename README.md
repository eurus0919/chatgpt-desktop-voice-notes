# ChatGPT Desktop (Windows) 语音链路与灰度机制静态分析

> **时效性说明（2026 年 10 月底 – 11 月初）**  
> 本仓库内容整理自 **2026-10-29** 对 ChatGPT Windows 桌面端（MSIX 包 `OpenAI.Codex`，版本 `26.1023.6123.0` / `26.1023.6621.0`）本地 `app.asar` 前端产物的**只读静态分析**。  
> OpenAI 客户端架构与服务端灰度策略迭代极快，文中的开关名称、Statsig ID、接口路径与路由逻辑可能已随后续版本更新而变化，仅作为该时间节点的实现记录参考。

---

## 核心结论速览

1. **桌面端内置两套并行语音传输栈**：
   - `vp` 栈（`/realtime/vp`、`/realtime/vps`）：对应 `Advanced` / `Standard` 模式，依赖服务端 VAD（`speakingListeningTrigger = 'server'`）。
   - `wm` 栈（`/realtime/wm`）：对应 `wingman` / `GPT Live 1`，使用本地能量检测 VAD（`speakingListeningTrigger = 'energy'`），并将实时语音模型与推理模型（`backend_model`）解耦。
2. **「已有普通会话没有语音按钮」不是本机故障**：
   - 新建会话走 `onStartNewConversation != null` 快捷分支，绕过历史线程校验。
   - 已有会话必须满足 `existing_thread_voice_enabled === true`（由服务端 Statsig 动态下发，客户端默认 `false`），且底层 `resumeConversation` 会校验 `threadSource === 'realtime_voice'`；该开关同时控制本地工作区根目录权限边界。
3. **「从新 Chat 启动语音会进入 Work」与「模型路由玄学」的根源**：
   - 请求体中的 `chat_mode`（`'work'` 或 `'chat'`）由对话创建时客户端写入的 `conversationOrigin === 'tpp'` 决定，与当前侧边栏 UI 状态相互独立，导致界面显示与实际请求参数可能不一致。
   - 所谓的「土豆 / 番茄」（`getPotatoHint` / `getTomatoHint`）及 `browser-voice-mode-redirect` 均属于未接线的本地调试钩子，而非线上灰度开关。
4. **「模型降级」的客户端可见机制**：
   - 客户端在选模型阶段按订阅档位区分选择权：付费档可按 `model_lane` 选择 `auto` / `instant`，免费档直接回落到服务端下发的 `defaultModelSlug`。服务端侧的动态容量降档在客户端不可见。

---

## 文档目录

| 文档 | 内容说明 |
|---|---|
| [01. 已有 Chat 无语音入口分析](docs/01-existing-thread-voice-entry.md) | 应用架构、语音按钮渲染条件、`existing_thread_voice_enabled` 门控与权限边界 |
| [02. 双语音栈与三层灰度决策链](docs/02-voice-stacks-and-rollout.md) | `vp` / `wm` 传输栈差异、`rollout_policy` 三档机制与 Statsig ID 清单 |
| [03. 语音请求路由与 Payload 全链路](docs/03-voice-routing-and-payload.md) | 从点击按钮到 WebRTC 建连的完整链路、`chat_mode` / `backend_model` / 秒连与 PoW 规则 |
| [04. 排查路径与静态扫描备忘](docs/04-investigation-plan-and-notes.md) | 调试位辨析、待验证问题清单与 `app.asar` 静态检索方法备忘 |

---

## 分析方法与边界声明

- **全程只读静态分析**：仅读取本地安装包 `app.asar` 内的前端构建产物（`/webview/assets/*.js`）及公开进程/清单信息。
- **未执行任何侵入或状态修改操作**：未修改客户端文件或启动参数、未注入调试开关、未抓取网络流量、未读取本地 `localStorage` / `IndexedDB` / 登录凭据或缓存数据。
- **证据标注约定**：文中区分 `[实测]`（代码字面直接可见）与 `[推断]`（由多处代码上下文综合推出）。
