# tmp-on-disk

把 `/tmp` 从内存盘（tmpfs）改为本地磁盘目录：一条命令配置，一条命令撤销，重启后生效。

Turn `/tmp` from a RAM disk (tmpfs) into a directory on local disk. One command to set up,
one command to roll back, effective after reboot.

> 适合编译、打包、容器镜像解压等容易把 `/tmp` 撑爆的场景。
> Useful when builds, packaging or image extraction keep filling up `/tmp`.

## 特性 / Features

- 自动挑选合适的分区承载 `/tmp`，也可以手动指定目录；
- 有 systemd 时写入 `tmp.mount` 覆盖系统默认的 tmpfs 挂载；没有 systemd 时退化为 `/etc/fstab` 的 bind 条目；
- 修改前自动备份原有配置，`revert` 可以完整恢复；
- 写入后做语法校验，并在隔离 mount namespace 中按 unit 原参数试挂一次；
- 不做运行时热切换，避免破坏正在运行的 X11 / 桌面 / AppImage 的 socket 与 FUSE 挂载。

- Picks a suitable local disk automatically, or use an explicit directory;
- Uses a `tmp.mount` override on systemd systems, falls back to an `/etc/fstab` bind entry otherwise;
- Backs up the previous configuration before changing anything and restores it on `revert`;
- Validates the unit and performs a dry bind-mount in an isolated mount namespace;
- Never hot-switches a live `/tmp`, so running X11 / desktop / AppImage sockets and FUSE mounts stay intact.

## 快速开始 / Quick Start

```bash
git clone https://github.com/yaoyingkeji/tmp-on-disk.git
cd tmp-on-disk

sudo ./tmp-on-disk.sh status      # 查看现状 / show current state
sudo ./tmp-on-disk.sh setup       # 自动选盘并配置 / configure automatically
sudo reboot                       # 重启后生效 / takes effect after reboot
```

验证 / Verify:

```bash
findmnt /tmp        # 期望 FSTYPE 为 ext4/xfs/btrfs，而不是 tmpfs
df -h /tmp          # 容量应等于承载分区，而不是内存大小
```

撤销 / Roll back:

```bash
sudo ./tmp-on-disk.sh revert
sudo reboot
```

安装为系统命令 / Install as a system command:

```bash
sudo ./tmp-on-disk.sh install     # → /usr/local/bin/tmp-on-disk
sudo tmp-on-disk status
```

## 命令 / Commands

| 命令 | 说明 |
| --- | --- |
| `status` | 显示 `/tmp` 当前挂载、开机配置、是否已启用 |
| `setup` | 自动选盘并写入配置（`--dry-run` 只预览） |
| `setup --source DIR` | 指定承载分区或目录 |
| `setup --options 'bind,nosuid,nodev,noatime'` | 自定义挂载参数 |
| `revert` | 恢复原配置（`--force` 用于删除非本工具生成的 unit） |
| `install` | 复制自身到 `/usr/local/bin/tmp-on-disk` |

## 工作原理 / How it works

systemd 系统会写入 `/etc/systemd/system/tmp.mount`，覆盖发行版自带的 tmpfs 版本：

```ini
[Unit]
Description=Temporary Directory /tmp (local disk backed)
ConditionPathIsSymbolicLink=!/tmp
DefaultDependencies=no
Conflicts=umount.target
Before=local-fs.target umount.target
After=swap.target
RequiresMountsFor=/persistent/tmp

[Mount]
What=/persistent/tmp
Where=/tmp
Type=none
Options=bind,nosuid,nodev

[Install]
WantedBy=local-fs.target
```

`RequiresMountsFor=` 保证承载分区先挂载，再挂 `/tmp`。
`ConditionPathIsSymbolicLink=!/tmp` 与工具自身的检查一起避免在 `/tmp` 是符号链接时误操作。

非 systemd 系统会在 `/etc/fstab` 追加一段带标记的 bind 挂载：

```
# >>> tmp-on-disk >>>
none /tmp none bind,bind,nosuid,nodev 0 0
# <<< tmp-on-disk <<<
```

（实际写入为 `none /tmp none bind,nosuid,nodev 0 0`，`revert` 会整段删除。）

## 自动选盘 / Automatic disk selection

优先级 / priority:

```
/persistent → /data → /mnt/data → /srv → /var → /home → /
```

只考虑真正的挂载点，且必须是可写的本地块设备文件系统；自动排除 tmpfs、overlay、
squashfs、FUSE、NFS/CIFS、vfat/exfat/ntfs，并要求剩余空间大于 2 GiB。

选中分区 `/xxx` 时承载目录为 `/xxx/tmp`；选中 `/` 时使用 `/var/tmp`。

Only real mount points on writable local block-device filesystems are considered
(tmpfs, overlay, squashfs, FUSE, NFS/CIFS, vfat/exfat/ntfs are skipped), with at least
2 GiB free. The backing directory is `/xxx/tmp` for a chosen `/xxx`, or `/var/tmp` for `/`.

## 安全设计 / Safety

- **需要重启**：不在运行时迁移 `/tmp`。运行中的桌面环境在 `/tmp` 下持有 socket、锁文件和
  FUSE 挂载，热切换会把它们弄断。
- 修改前备份 `/etc/systemd/system/tmp.mount` 与 `/etc/fstab` 到 `/var/lib/tmp-on-disk/backup/`。
- 拒绝在 `/tmp` 是符号链接、或承载目录仍位于 tmpfs/overlay 上时继续。
- 撤销不会删除承载目录中的数据；重启确认不再挂载后，可自行 `sudo rm -rf <承载目录>`。

- **Reboot required**: a live `/tmp` is never migrated. Running desktop sessions hold
  sockets, lock files and FUSE mounts under `/tmp`, which a hot switch would break.
- Existing configuration is backed up to `/var/lib/tmp-on-disk/backup/`.
- The tool refuses to run when `/tmp` is a symlink or the backing directory is on tmpfs/overlay.
- `revert` never deletes data in the backing directory.

## 验证与排错 / Verify & Troubleshooting

重启后 `findmnt /tmp` 仍是 tmpfs 时：

```bash
systemctl is-enabled tmp.mount     # 应为 enabled
systemctl status tmp.mount
journalctl -b -u tmp.mount
```

最常见的原因是承载分区没有挂载：确认 unit 中的 `RequiresMountsFor=` 指向正确的分区挂载点。

If `/tmp` is still tmpfs after reboot, check `systemctl is-enabled tmp.mount`,
`systemctl status tmp.mount` and `journalctl -b -u tmp.mount`. The usual cause is that the
backing partition was not mounted, so verify `RequiresMountsFor=` in the unit.

## 卸载 / Uninstall

```bash
sudo ./tmp-on-disk.sh revert
sudo reboot
sudo rm -rf <承载目录>
sudo rm -f /usr/local/bin/tmp-on-disk
```

## 环境 / Requirements

- Linux，bash 4+；
- systemd 系统（推荐）或支持 `/etc/fstab` bind 挂载的系统；
- `util-linux`（`findmnt`、`mount`、`unshare`）。

## License

[MIT](LICENSE)
