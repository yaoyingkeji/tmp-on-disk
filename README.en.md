# tmp-on-disk

[中文](README.md) | **English**

Current version: **v1.0.0** — see [CHANGELOG.md](CHANGELOG.md) for the change history.

Turn `/tmp` from a RAM disk (tmpfs) into a directory on local disk. One command to set up,
one command to roll back, effective after reboot.

> Useful when builds, packaging or container image extraction keep filling up `/tmp`.
>
> **Tested on**: deepin 25.3. Other Linux distributions have not been verified — please test
> on your own system (running `setup --dry-run` on a test machine or VM first is recommended).

## Features

- Picks a suitable local disk for `/tmp` automatically, or use an explicit directory;
- On systemd systems, writes a `tmp.mount` override that replaces the default tmpfs mount;
  without systemd it falls back to a marked bind entry in `/etc/fstab`;
- Backs up the previous configuration before changing anything, and `revert` restores it;
- Validates the generated unit and performs a test bind mount in an isolated mount namespace;
- Never hot-switches a live `/tmp`, so running X11 / desktop / AppImage sockets and FUSE
  mounts keep working.

## Quick start

```bash
git clone https://github.com/yaoyingkeji/tmp-on-disk.git
cd tmp-on-disk

sudo ./tmp-on-disk.sh status      # show current state
sudo ./tmp-on-disk.sh setup       # pick a disk and configure
sudo reboot                       # takes effect after reboot
```

Verify:

```bash
findmnt /tmp        # FSTYPE should be ext4/xfs/btrfs, not tmpfs
df -h /tmp          # size should match the backing partition, not RAM
```

Roll back:

```bash
sudo ./tmp-on-disk.sh revert
sudo reboot
```

Install as a system command:

```bash
sudo ./tmp-on-disk.sh install     # -> /usr/local/bin/tmp-on-disk
sudo tmp-on-disk status
```

## Commands

| Command | Description |
| --- | --- |
| `status` | Show the current `/tmp` mount, the boot-time configuration and whether it is enabled |
| `setup` | Pick a disk and write the configuration (`--dry-run` only previews) |
| `setup --source DIR` | Use a specific partition or directory |
| `setup --options 'bind,nosuid,nodev,noatime'` | Use custom mount options |
| `revert` | Restore the previous configuration (`--force` removes a unit not created by this tool) |
| `install` | Copy the script to `/usr/local/bin/tmp-on-disk` |
| `-V, --version` | Print the version |

## Usage

```bash
sudo ./tmp-on-disk.sh status              # show current state and existing configuration
sudo ./tmp-on-disk.sh setup               # pick a disk and configure (effective on next boot)
sudo ./tmp-on-disk.sh setup --dry-run     # preview only, no changes written
sudo ./tmp-on-disk.sh setup --source /persistent   # specify backing partition/directory manually
sudo ./tmp-on-disk.sh revert              # roll back configuration (restores tmpfs on next boot)
sudo ./tmp-on-disk.sh revert --dry-run    # preview only, no changes written
sudo ./tmp-on-disk.sh install             # copy to /usr/local/bin/tmp-on-disk
sudo ./tmp-on-disk.sh -V, --version       # print version
```

## Notes

- Only the **boot-time** mount is changed; no live hot-switch is performed. Running X11/AppImage
  sessions hold sockets and FUSE mounts under `/tmp`, which a hot migration would break.
- On systemd systems, writes `/etc/systemd/system/tmp.mount` (overriding the distribution's
  tmpfs unit); without systemd, falls back to a marked bind entry in `/etc/fstab`.
- All changes can be reverted with `revert`; data in the backing directory is never deleted.

## How it works

On systemd systems the tool writes `/etc/systemd/system/tmp.mount`, overriding the tmpfs unit
shipped by the distribution:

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

`RequiresMountsFor=` ensures the backing partition is mounted before `/tmp`.
`ConditionPathIsSymbolicLink=!/tmp`, together with the tool's own checks, avoids touching a
system where `/tmp` is a symlink.

On systems without systemd the tool appends a marked bind entry to `/etc/fstab`:

```
# >>> tmp-on-disk >>>
none /tmp none bind,nosuid,nodev 0 0
# <<< tmp-on-disk <<<
```

`revert` removes the whole block.

## Automatic disk selection

Priority:

```
/persistent → /data → /mnt/data → /srv → /var → /home → /
```

Only real mount points on writable local block-device filesystems are considered. tmpfs,
overlay, squashfs, FUSE, NFS/CIFS and vfat/exfat/ntfs are skipped, and at least 2 GiB of free
space is required.

For a chosen partition `/xxx` the backing directory is `/xxx/tmp`; for `/` it is `/var/tmp`.

## Safety

- **Reboot required**: a live `/tmp` is never migrated. A running desktop session holds
  sockets, lock files and FUSE mounts under `/tmp`, and a hot switch would break them.
- `/etc/systemd/system/tmp.mount` and `/etc/fstab` are backed up to
  `/var/lib/tmp-on-disk/backup/` before any change.
- The tool refuses to run when `/tmp` is a symlink or when the backing directory is still on
  tmpfs/overlay.
- `revert` never deletes data in the backing directory. After rebooting and confirming it is no
  longer mounted, remove it yourself with `sudo rm -rf <backing dir>`.

## Verify and troubleshoot

If `findmnt /tmp` still shows tmpfs after a reboot:

```bash
systemctl is-enabled tmp.mount     # should be enabled
systemctl status tmp.mount
journalctl -b -u tmp.mount
```

The most common cause is that the backing partition was not mounted. Check that
`RequiresMountsFor=` in the unit points to the correct partition mount point.

## Uninstall

```bash
sudo ./tmp-on-disk.sh revert
sudo reboot
sudo rm -rf <backing dir>
sudo rm -f /usr/local/bin/tmp-on-disk
```

## Requirements

- Linux with bash 4+;
- A systemd system (recommended), or any system that supports bind mounts via `/etc/fstab`;
- `util-linux` (`findmnt`, `mount`, `unshare`).

Verified on deepin 25.3; other distributions must be tested by the user.

## Changelog

[CHANGELOG.md](CHANGELOG.md)

## License

[MIT](LICENSE)
