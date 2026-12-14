# tmp-on-disk

**中文** | [English](README.en.md)

当前版本：**v1.0.0**（更新记录见 [CHANGELOG.md](CHANGELOG.md)）

把 `/tmp` 从内存盘（tmpfs）改为本地磁盘目录：一条命令配置，一条命令撤销，重启后生效。

> 适合编译、打包、容器镜像解压等容易把 `/tmp` 撑爆的场景。
>
> **测试情况**：已在 deepin 25.3 上测试通过；其它 Linux 发行版未做验证，请自行测试（建议先在测试机或虚拟机中运行 `setup --dry-run` 与重启验证）。

## 特性

- 自动挑选合适的分区承载 `/tmp`，也可以手动指定目录；
- 有 systemd 时写入 `tmp.mount` 覆盖系统默认的 tmpfs 挂载；没有 systemd 时退化为 `/etc/fstab` 的 bind 条目；
- 修改前自动备份原有配置，`revert` 可以完整恢复；
- 写入后做语法校验，并在隔离 mount namespace 中按 unit 原参数试挂一次；
- 不做运行时热切换，避免破坏正在运行的 X11 / 桌面 / AppImage 的 socket 与 FUSE 挂载。

## 快速开始

```bash
git clone https://github.com/yaoyingkeji/tmp-on-disk.git
cd tmp-on-disk

sudo ./tmp-on-disk.sh status      # 查看现状
sudo ./tmp-on-disk.sh setup       # 自动选盘并配置
sudo reboot                       # 重启后生效
```

验证：

```bash
findmnt /tmp        # 期望 FSTYPE 为 ext4/xfs/btrfs，而不是 tmpfs
df -h /tmp          # 容量应等于承载分区，而不是内存大小
```

撤销：

```bash
sudo ./tmp-on-disk.sh revert
sudo reboot
```

安装为系统命令：

```bash
sudo ./tmp-on-disk.sh install     # → /usr/local/bin/tmp-on-disk
sudo tmp-on-disk status
```

## 命令

| 命令 | 说明 |
| --- | --- |
| `status` | 显示 `/tmp` 当前挂载、开机配置、是否已启用 |
| `setup` | 自动选盘并写入配置（`--dry-run` 只预览） |
| `setup --source DIR` | 指定承载分区或目录 |
| `setup --options 'bind,nosuid,nodev,noatime'` | 自定义挂载参数 |
| `revert` | 恢复原配置（`--force` 用于删除非本工具生成的 unit） |
| `install` | 复制自身到 `/usr/local/bin/tmp-on-disk` |
| `-V, --version` | 显示版本号 |

## 用法

```bash
sudo ./tmp-on-disk.sh status              # 查看当前状态与已有配置
sudo ./tmp-on-disk.sh setup               # 自动选盘并配置（下次开机生效）
sudo ./tmp-on-disk.sh setup --dry-run     # 只显示将要做什么，不落盘
sudo ./tmp-on-disk.sh setup --source /persistent   # 手动指定承载分区/目录
sudo ./tmp-on-disk.sh revert              # 撤销配置（下次开机恢复 tmpfs）
sudo ./tmp-on-disk.sh revert --dry-run    # 只显示将要做什么，不落盘
sudo ./tmp-on-disk.sh install             # 复制自身到 /usr/local/bin/tmp-on-disk
sudo ./tmp-on-disk.sh -V, --version       # 显示版本号
```

## 说明

- 只改“开机时”的挂载方式，不在运行时热切换（运行中的 X11/AppImage 等
  会持有 `/tmp` 下的 socket 和 FUSE 挂载，热切换容易把它们搞坏）。
- 有 systemd 时写入 `/etc/systemd/system/tmp.mount`（覆盖系统自带的 tmpfs 版本）；
  没有 systemd 时退化为在 `/etc/fstab` 里加一段带标记的 bind 挂载。
- 所有改动可用 revert 撤销；承载目录里的数据不会被删除。

## 工作原理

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
none /tmp none bind,nosuid,nodev 0 0
# <<< tmp-on-disk <<<
```

`revert` 会整段删除。

## 自动选盘

优先级：

```
/persistent → /data → /mnt/data → /srv → /var → /home → /
```

只考虑真正的挂载点，且必须是可写的本地块设备文件系统；自动排除 tmpfs、overlay、
squashfs、FUSE、NFS/CIFS、vfat/exfat/ntfs，并要求剩余空间大于 2 GiB。

选中分区 `/xxx` 时承载目录为 `/xxx/tmp`；选中 `/` 时使用 `/var/tmp`。

## 安全设计

- **需要重启**：不在运行时迁移 `/tmp`。运行中的桌面环境在 `/tmp` 下持有 socket、锁文件和
  FUSE 挂载，热切换会把它们弄断。
- 修改前备份 `/etc/systemd/system/tmp.mount` 与 `/etc/fstab` 到 `/var/lib/tmp-on-disk/backup/`。
- 拒绝在 `/tmp` 是符号链接、或承载目录仍位于 tmpfs/overlay 上时继续。
- 撤销不会删除承载目录中的数据；重启确认不再挂载后，可自行 `sudo rm -rf <承载目录>`。

## 验证与排错

重启后 `findmnt /tmp` 仍是 tmpfs 时：

```bash
systemctl is-enabled tmp.mount     # 应为 enabled
systemctl status tmp.mount
journalctl -b -u tmp.mount
```

最常见的原因是承载分区没有挂载：确认 unit 中的 `RequiresMountsFor=` 指向正确的分区挂载点。

## 卸载

```bash
sudo ./tmp-on-disk.sh revert
sudo reboot
sudo rm -rf <承载目录>
sudo rm -f /usr/local/bin/tmp-on-disk
```

## 环境要求

- Linux，bash 4+；
- systemd 系统（推荐）或支持 `/etc/fstab` bind 挂载的系统；
- `util-linux`（`findmnt`、`mount`、`unshare`）。

已在 deepin 25.3 测试通过；其它发行版请自行测试。

## 更新记录

[CHANGELOG.md](CHANGELOG.md)

## 许可证

[MIT](LICENSE)
