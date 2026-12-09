# Orin Nano/NX USB 配置

安装对应 DTB 后，载板上的 USB 3.2 高速端口可正常使用；Type-C 需启用 Device 模式。

> 如需在启用 USB 3.2 的同时开启 UARTB（`/dev/ttyTHS3`，如 C2401 `UART1` / C1903 `UART0`），请使用 [USB3.2 + UARTB 合并配置](../orin-nano-nx-usb-uartb-config/)。

## 安装设备树

按系统版本进入对应目录，选择模块文件并安装：

- [JetPack 5.1.4 (R35.6.0)](jetpack-5.1.4/)
- [JetPack 5.1.5 Super (R35.6.1)](jetpack-5.1.5-super/)
- [JetPack 6.2 (R36.4.3)](jetpack-6.2/)
- [JetPack 6.2.2 (R36.5)](jetpack-6.2.2/)
- [JetPack 7.2 (R39.x)](jetpack-7.2/)

## 启用 Type-C

临时启用 Device 模式，重启后失效：

```bash
sudo bash -c 'echo device > /sys/class/usb_role/usb2-0-role-switch/role'
```

连接 PC 后可使用串口和虚拟网卡，设备默认 IP 为 `192.168.55.1`。

开机自动启用：备份并编辑 `/opt/nvidia/l4t-usb-device-mode/nv-l4t-usb-device-mode-start.sh`，
在正常结束的 `exit 0` 前添加一次：

```bash
echo device > /sys/class/usb_role/usb2-0-role-switch/role
```

## 检查 USB

```bash
lsusb -t
cat /sys/class/usb_role/usb2-0-role-switch/role
sudo dmesg | grep -i -e xusb -e tegra-xudc
```
