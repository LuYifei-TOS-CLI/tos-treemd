# treemd for TerraMaster TOS

在终端运行 treemd，按标题浏览 Markdown，并从本地操作手册中提取指定章节。上游开发者为 Epistates, Inc.，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-treemd/releases)

```sh
treemd -s Restore ./nas-runbook.md
```

示例从 NAS 操作手册中提取恢复说明，便于在 SSH 会话中查看。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/Epistates/treemd/releases/tag/v0.11.0) · [对应版本源码](https://github.com/Epistates/treemd/tree/v0.11.0)
