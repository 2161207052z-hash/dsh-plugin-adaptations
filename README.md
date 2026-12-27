# DSH Plugin Adaptations

我在用的 DeepSeek Harness（DSH）插件适配版本仓库：收录我自己做的第三方 DSH 插件兼容性适配。

> 非官方：这里的适配由我个人维护，原插件的版权与许可仍归原作者所有。

## 适配列表

| 插件 | 适配版本 | 适用 DSH | 状态 |
| --- | --- | --- | --- |
| [@xlennart/dsh-side-chat](plugins/dsh-side-chat/README.md) | [1.2.5](plugins/dsh-side-chat/1.2.5/) | 0.4.0-rc.1 | 已验证 |
| [@xlennart/dsh-side-chat](plugins/dsh-side-chat/README.md) | [1.2.4](plugins/dsh-side-chat/1.2.4/) | 0.3.0-rc.4 | 已验证 |

详细说明（问题、根因、改动、验证）见各插件目录下的 README。

## 目录结构

```
plugins/<plugin>/README.md       适配说明
plugins/<plugin>/CHANGELOG.md    变更记录
plugins/<plugin>/<version>/      该版本的补丁、安装包与 SHA256SUMS
versions.json                    机器可读的版本索引
```

## 版本与发布

- 每个适配版本对应一个 GitHub Release，标签格式 `<plugin>-v<version>`，例如 `dsh-side-chat-v1.2.5`；附件是可直接安装的 `.tgz`。
- 安装：下载对应 `.tgz` 后在 DSH 的插件管理里安装或更新。
