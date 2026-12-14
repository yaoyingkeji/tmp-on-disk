# 更新记录 / Changelog

所有版本的重要变更记录在此。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

## [1.0.0] - 2025-12-14

### 新增 / Added
- 首个发布版本：把 `/tmp` 从 tmpfs 改为本地磁盘目录的工具。
- 提供 `status`、`setup`、`revert`、`install` 四个子命令。
- 自动挑选承载分区（排除 tmpfs/overlay/squashfs/FUSE/网络盘/vfat/ntfs，剩余 >2 GiB），或用 `--source` 手动指定。
- systemd 系统写入 `/etc/systemd/system/tmp.mount` 覆盖默认 tmpfs 挂载，`RequiresMountsFor=` 保证依赖顺序；非 systemd 系统退化为 `/etc/fstab` bind 条目。
- 修改前备份原配置到 `/var/lib/tmp-on-disk/backup/`，`revert` 完整恢复。
- 写入后执行 `systemd-analyze verify`，并在隔离 mount namespace 中按 unit 原参数试挂一次。
- 不做运行时热切换，避免破坏 X11/桌面/AppImage 的 socket 与 FUSE 挂载。
- 中英双语 README（中文为主），MIT 许可证。

### 已测试 / Tested
- deepin 25.3（通过）；其它发行版请自行测试。

### 文档 / Documentation
- 新增独立英文 README（README.en.md）。
- README 顶部注明测试情况与建议先在测试机/虚拟机验证。

## [未发布 / Unreleased]

### 计划 / Planned
- GitHub Actions 语法检查（shellcheck / bash -n）。
- 更多发行版的测试矩阵与 CI。

---

All notable changes are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.0.0] - 2025-12-14

### Added
- First release: tool to move `/tmp` from tmpfs to a local disk directory.
- Commands: `status`, `setup`, `revert`, `install`.
- Automatic backing partition selection (skipping tmpfs/overlay/squashfs/FUSE/network/vfat/ntfs, requiring >2 GiB free), or explicit `--source`.
- On systemd systems, writes `/etc/systemd/system/tmp.mount` overriding the default tmpfs mount with `RequiresMountsFor=`; falls back to a marked `/etc/fstab` bind entry otherwise.
- Backs up existing configuration to `/var/lib/tmp-on-disk/backup/`; `revert` restores it fully.
- Runs `systemd-analyze verify` and a test bind-mount in an isolated mount namespace.
- No live hot-switch, preserving X11/desktop/AppImage sockets and FUSE mounts under `/tmp`.
- Bilingual README (Chinese first) and MIT license.

### Tested
- deepin 25.3 (verified); other distributions must be tested by the user.

### Documentation
- Standalone English README (README.en.md).
- README notes test status and recommends a dry-run on a test machine/VM first.

## [Unreleased]

### Planned
- GitHub Actions with shellcheck / bash -n.
- CI test matrix across more distributions.
