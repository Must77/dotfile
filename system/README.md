# system/

按 `/etc` 相对路径镜像系统级配置，部署：`sudo rsync -av --chown=root:root system/etc/ /etc/`

- `etc/modprobe.d/hid_apple.conf`：`hid_apple` 固定 `fnmode=2`（fkeysfirst），F1–F12 直接生效、Fn+F1 等为媒体键。本机接收器冒用 `05ac:024f`，auto(3) 会落到 1（fkeyslast），故显式固定；部署后 `echo 2 | sudo tee /sys/module/hid_apple/parameters/fnmode` 立即生效（无需重载），配置变更后执行 `sudo update-initramfs -u`。
