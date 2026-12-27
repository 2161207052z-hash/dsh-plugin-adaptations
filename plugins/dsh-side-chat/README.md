# @xlennart/dsh-side-chat — DSH 0.3 适配

让「侧聊（Side Chat）」在 **DeepSeek Harness 0.3.0-rc.4** 上恢复显示对话记录的本地适配。

| 项目 | 内容 |
| --- | --- |
| 上游 | [xlennart/dsh-side-chat](https://github.com/xlennart/dsh-side-chat) |
| 上游最新版 | 1.2.3 |
| 本仓库适配版 | **1.2.4** |
| 适用 DSH | **0.3.0-rc.4** |
| 状态 | 已验证 |

## 问题

升级到 DSH 0.3.0-rc.4 后，侧聊面板的标题、标签、输入框都正常，但消息区是空白的（主对话正常）。

## 根因

DSH 从 0.2.2-rc.3 起要求：用 `sessions.retain()` 保留一个 Session 来渲染 Conversation 时，必须请求 `conversation` facet。插件 1.2.3 的两处 `sessions.retain()` 调用都没传，导致侧聊 Session 的 Conversation 快照始终为空。

## 改动（相对上游 1.2.3）

- `src/client.js`：两处 `sessionsService.retain(sideId, ...)` 都加上 `facets: { conversation: true }`（普通并排侧聊 + Better Sidebar 集成）。
- 重新构建 `dist/formal-client.cjs`。
- `package.json`：版本 `1.2.4`；`engines.dsh` 从 `>=0.1.7-rc.2 <0.3.0` 放宽到 `>=0.1.7-rc.2 <0.4.0`。
- 更新对应测试断言；`npm test` 42 项通过。
- 更新 `CHANGELOG.md` 和 `README.md`。

完整 diff：[dsh-side-chat-dsh-0.3.0-rc.4.patch](1.2.4/dsh-side-chat-dsh-0.3.0-rc.4.patch)

## 安装

用 [xlennart-dsh-side-chat-1.2.4.tgz](1.2.4/xlennart-dsh-side-chat-1.2.4.tgz) 在 DSH 的插件管理里安装或更新；也可以从 [GitHub Release](https://github.com/2161207052z-hash/dsh-plugin-adaptations/releases/tag/dsh-side-chat-v1.2.4) 下载附件。

## 验证

- 在 DSH 0.3.0-rc.4 中打开侧聊，发送「侧聊适配测试：请回复“123”即可」，侧聊里正常显示用户消息和回复「123」。
- 验证截图：[dsh-side-chat-verification.png](1.2.4/dsh-side-chat-verification.png)
- 未复测：选文引用侧聊、Better Sidebar 集成这两条支路。

## 文件

| 文件 | 说明 | SHA256 |
| --- | --- | --- |
| [xlennart-dsh-side-chat-1.2.4.tgz](1.2.4/xlennart-dsh-side-chat-1.2.4.tgz) | 可直接安装的构建包 | `33777760a4c3b0428ef52802b1785d39179473a57d53beae30840d2749c13db2` |
| [dsh-side-chat-dsh-0.3.0-rc.4.patch](1.2.4/dsh-side-chat-dsh-0.3.0-rc.4.patch) | 相对 1.2.3 的完整 diff | `0645b2ee4a8035fa1f4c137a5d398283b20b2c0d6fc5a97b37271e04b575f7a6` |
| [SHA256SUMS.txt](1.2.4/SHA256SUMS.txt) | 校验和 | — |
