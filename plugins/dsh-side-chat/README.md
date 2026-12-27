# @xlennart/dsh-side-chat 适配

[`@xlennart/dsh-side-chat`](https://github.com/xlennart/dsh-side-chat) 的本地适配版本：让「侧聊（Side Chat）」在新版 DeepSeek Harness 上继续工作。

| 适配版本 | 适用 DSH | 状态 |
| --- | --- | --- |
| [1.2.5](#125--dsh-040-rc1) | 0.4.0-rc.1 | 已验证 |
| [1.2.4](#124--dsh-030-rc4) | 0.3.0-rc.4 | 已验证 |

## 1.2.5 · DSH 0.4.0-rc.1

| 项目 | 内容 |
| --- | --- |
| 上游 | [xlennart/dsh-side-chat](https://github.com/xlennart/dsh-side-chat) |
| 上游最新版 | 1.2.3 |
| 本仓库适配版 | **1.2.5** |
| 适用 DSH | **0.4.0-rc.1** |
| 状态 | 已验证 |

### 问题

升级到 DSH 0.4.0-rc.1 后，侧聊入口不再出现：client 端插件没有激活。

### 根因

DSH 0.4.0-alpha.2 起把官方 timer 服务键从 `timer` 迁移到 `std:timer`，并移除 `ctx.timer`；注入旧 `timer` 服务键的插件不再激活。1.2.4 的 client 入口仍是 `inject: ['slots', 'timer', 'sessions', 'conversation']`（正式构建时再加 `connection`），因此整个侧聊 UI 不再加载。

### 改动（相对 1.2.4）

- `src/client.js`：`inject` 里的 `timer` 改为 `std:timer`；`ctx.get('timer')` 改为 `ctx.get('std:timer')`。
- `dev/build-dev.mjs`：同步两处 client marker 字符串（正式构建时会把 `connection` 加进 inject）。
- 重新构建 `dist/client.js` 与 `dist/formal-client.cjs`。
- `package.json`：版本 `1.2.5`；`engines.dsh` 从 `>=0.1.7-rc.2 <0.4.0` 放宽到 `>=0.1.7-rc.2 <0.5.0`。
- 更新对应测试断言；`npm test` 42 项通过。
- 更新 `CHANGELOG.md`、`README.md`，新增 `docs/compatibility/dsh-0.4.0-rc.1.md`。

完整 diff：[dsh-side-chat-dsh-0.4.0-rc.1.patch](1.2.5/dsh-side-chat-dsh-0.4.0-rc.1.patch)

### 安装

用 [xlennart-dsh-side-chat-1.2.5.tgz](1.2.5/xlennart-dsh-side-chat-1.2.5.tgz) 在 DSH 的插件管理里安装或更新；也可以从 [GitHub Release](https://github.com/2161207052z-hash/dsh-plugin-adaptations/releases/tag/dsh-side-chat-v1.2.5) 下载附件。

### 验证

- 在 DSH 0.4.0-rc.1 中侧聊入口恢复；打开侧聊，发送「侧聊适配测试：请回复“123”即可」，侧聊里正常显示用户消息和回复「123」。
- 验证截图：[dsh-side-chat-verification.png](1.2.5/dsh-side-chat-verification.png)
- 未复测：选文引用侧聊、Better Sidebar 集成。

### 文件

| 文件 | 说明 | SHA256 |
| --- | --- | --- |
| [xlennart-dsh-side-chat-1.2.5.tgz](1.2.5/xlennart-dsh-side-chat-1.2.5.tgz) | 可直接安装的构建包 | `4c399fac610e5ae75813bf4f314f73206baa38c2545b289eb8f9989cbdb88517` |
| [dsh-side-chat-dsh-0.4.0-rc.1.patch](1.2.5/dsh-side-chat-dsh-0.4.0-rc.1.patch) | 相对 1.2.4 的完整 diff | `ce0f1feb84d369c9fffa5a08e7f6c26ca9015d7b36dde5fd4ec772083e326dd5` |
| [dsh-side-chat-verification.png](1.2.5/dsh-side-chat-verification.png) | 验证截图 | `8529d892d3ffe68a1e3f5fb0a84989cbcb7b60d3741a7b8b92fce4510f9ed1bc` |
| [SHA256SUMS.txt](1.2.5/SHA256SUMS.txt) | 校验和 | — |

## 1.2.4 · DSH 0.3.0-rc.4

| 项目 | 内容 |
| --- | --- |
| 上游 | [xlennart/dsh-side-chat](https://github.com/xlennart/dsh-side-chat) |
| 上游最新版 | 1.2.3 |
| 本仓库适配版 | **1.2.4** |
| 适用 DSH | **0.3.0-rc.4** |
| 状态 | 已验证 |

### 问题

升级到 DSH 0.3.0-rc.4 后，侧聊面板的标题、标签、输入框都正常，但消息区是空白的（主对话正常）。

### 根因

DSH 从 0.2.2-rc.3 起要求：用 `sessions.retain()` 保留一个 Session 来渲染 Conversation 时，必须请求 `conversation` facet。插件 1.2.3 的两处 `sessions.retain()` 调用都没传，导致侧聊 Session 的 Conversation 快照始终为空。

### 改动（相对上游 1.2.3）

- `src/client.js`：两处 `sessionsService.retain(sideId, ...)` 都加上 `facets: { conversation: true }`（普通并排侧聊 + Better Sidebar 集成）。
- 重新构建 `dist/formal-client.cjs`。
- `package.json`：版本 `1.2.4`；`engines.dsh` 从 `>=0.1.7-rc.2 <0.3.0` 放宽到 `>=0.1.7-rc.2 <0.4.0`。
- 更新对应测试断言；`npm test` 42 项通过。
- 更新 `CHANGELOG.md` 和 `README.md`。

完整 diff：[dsh-side-chat-dsh-0.3.0-rc.4.patch](1.2.4/dsh-side-chat-dsh-0.3.0-rc.4.patch)

### 安装

用 [xlennart-dsh-side-chat-1.2.4.tgz](1.2.4/xlennart-dsh-side-chat-1.2.4.tgz) 在 DSH 的插件管理里安装或更新；也可以从 [GitHub Release](https://github.com/2161207052z-hash/dsh-plugin-adaptations/releases/tag/dsh-side-chat-v1.2.4) 下载附件。

### 验证

- 在 DSH 0.3.0-rc.4 中打开侧聊，发送「侧聊适配测试：请回复“123”即可」，侧聊里正常显示用户消息和回复「123」。
- 验证截图：[dsh-side-chat-verification.png](1.2.4/dsh-side-chat-verification.png)
- 未复测：选文引用侧聊、Better Sidebar 集成这两条支路。

### 文件

| 文件 | 说明 | SHA256 |
| --- | --- | --- |
| [xlennart-dsh-side-chat-1.2.4.tgz](1.2.4/xlennart-dsh-side-chat-1.2.4.tgz) | 可直接安装的构建包 | `33777760a4c3b0428ef52802b1785d39179473a57d53beae30840d2749c13db2` |
| [dsh-side-chat-dsh-0.3.0-rc.4.patch](1.2.4/dsh-side-chat-dsh-0.3.0-rc.4.patch) | 相对 1.2.3 的完整 diff | `0645b2ee4a8035fa1f4c137a5d398283b20b2c0d6fc5a97b37271e04b575f7a6` |
| [dsh-side-chat-verification.png](1.2.4/dsh-side-chat-verification.png) | 验证截图 | `3624e59a29766a3ed864c996ad7cdbed537b2aa99d900bae66f70884aac6cf9b` |
| [SHA256SUMS.txt](1.2.4/SHA256SUMS.txt) | 校验和 | — |
