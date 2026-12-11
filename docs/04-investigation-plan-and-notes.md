# 04. 排查路径、调试位辨析与静态扫描备忘

> **时效性说明**：记录于 **2026-10-29**（2026 年 11 月初前后的客户端版本），涵盖从 `26.1023.6123.0` 到 `26.1023.6621.0` 的静态排查方法论与遗留待测项。

---

## 一、版本迭代导致的静态分析注意点

在 `26.1023.6123.0` → `26.1023.6621.0` 更新后，`/webview/assets/` 下所有构建产物的**文件名 hash 全部变化**（例如 `voice-configuration-manager-28866b545f56.js` 变为 `-1fb242d372db.js`）。因此静态检索脚本必须使用文件名通配/正则匹配，不能硬编码 hash。

---

## 二、调试位辨析（排除干扰项）

在 `voice-configuration-manager-*.js` 中容易被误认为灰度开关的三组符号，经静态全库检索已证实均为**本地调试位**：

| 符号 | 实际行为 | 证据 |
|---|---|---|
| `getTomatoHint` | 布尔 atom，默认 `false`，接入 `tcLoggingEnabled` 控制通话日志开关 | `voice-configuration-manager-*.js` |
| `getPotatoHint` | 布尔 atom，默认 `false`，在 `sessionType$` 中强制切 `wm`，在 `normalizeFeatherTransportOnlyVoiceMode` 中将 `standard` 提升为 `advanced` | 同上 |
| `setPotatoHint` / `setTomatoHint` | **全库无调用点**，属于未接线的内部调试钩子 | 全局 grep 仅命中定义处 |
| `browser-voice-mode-redirect-*.js` | `26.1023.6621.0` 新增文件，同样属于常量 `false` 调试位 | 静态读取确认 |

---

## 三、待运行时验证的遗留问题

以下问题无法仅靠本地静态产物回答，需要实际网络响应或运行时环境数据（当时未抓包）：

| 待验证项 | 所需条件 | 说明 |
|---|---|---|
| 特定账号实际 `rollout_policy` 取值 | 查看 `/settings/voices` 或运行时配置响应 | 客户端静态仅见解析逻辑 |
| 默认模型具体 slug | 查看服务端下发的 `modelConfigBySlug` 响应 | 客户端不硬编码新型号名 |
| `disabled_tools` 是否包含 `advanced_voice` | 查看服务端会话配置响应 | 决定是否已开始下线旧版高级语音 |
| `tpp` 缩写的完整含义 | 更多客户端代码或官方文档 | 代码中仅出现字符串字面量 |
| 新版 `26.1023.6621.0` 是否放开旧 Chat 语音入口 | 客户端实际点击测试 | 仅受服务端下发 `existing_thread_voice_enabled` 影响 |

---

## 四、asar 静态扫描工具备忘

在对大型 `app.asar`（约 660 MB，2 万余个 JS/资源文件）做只读检索时，总结的几条实用过滤经验：

1. **Git Bash 路径转换坑**：传入 `/webview/...` 虚拟路径参数时，需加 `MSYS_NO_PATHCONV=1`，防止被 MSYS 自动转成 Windows 盘符路径。
2. **排除多语言包干扰**：`assets/` 下存在大量 i18n 语言包 chunk，全文检索时应通过路径正则排除 `/[a-z]{2,3}(-[A-Za-z]+)?-[0-9a-f]{12}\.js$`，否则匹配结果会被翻译文本淹没。
3. **单文件大小保护**：跳过超大单文件（如 `> 12 MB`）以避免正则回溯卡死。
4. **Barrel 导出重名问题**：`app-shared` / `app-initial` 属于聚合打包入口，压缩后的同名短符号可能在不同作用域重复出现，定位定义后需核对对应的导出表。
