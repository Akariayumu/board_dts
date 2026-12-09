# Orin Nano/NX USB3.2 + UARTB 合并配置 — JetPack 7.2

适用于 **JetPack 7.2（L4T R39.x，Super 模式）**，在已验证 USB 配置基础上合入 UARTB（`/dev/ttyTHS3`）及显式 `uartb_pinmux`。

## 文件选择

| 模块（Super 模式） | SKU | DTB | SHA256 | 验证状态 |
| --- | --- | --- | --- | --- |
| Orin Nano 8G | `p3767-0003` | `orin_nano_8g_jp7_usb_uartb.dtb` | `1a0b881d0cb4fd07d94be6bfd3f9cbf5fb76b2cec8a85dd267065a8967c024f8` | 已上机实测（USB3.2 + `/dev/ttyTHS1`↔`/dev/ttyTHS3` 双向收发通过） |
| Orin NX 16G | `p3767-0000` | `orin_nx_16g_jp7_usb_uartb.dtb` | `3150257b54e0ce4a8f1e2f071cedaf1d08619020d9b5846a6668fd4ba4b81715` | 编译 + diff + overlay 校验通过 |

## 安装与回退

以下以 **Orin Nano 8G** 为例（Orin NX 16G 请将文件名替换为 `orin_nx_16g_jp7_usb_uartb.dtb`）：

```bash
sudo cp -a /boot/extlinux/extlinux.conf /boot/extlinux/extlinux.conf.bak
sudo install -D -o root -g root -m 644 orin_nano_8g_jp7_usb_uartb.dtb /boot/dtb/orin_nano_8g_jp7_usb_uartb.dtb
sudo nano /boot/extlinux/extlinux.conf
```

建议保留原有启动项作为 `LABEL backup` 回退项（**`APPEND` 必须保持本机原有参数不变，切勿复制其他设备的 `PARTUUID`**；每个启动项仅保留一行 `FDT`）：

```text
TIMEOUT 30
DEFAULT primary

MENU TITLE L4T boot options

LABEL primary
      MENU LABEL primary kernel (USB3.2 + UARTB)
      LINUX /boot/Image
      FDT /boot/dtb/orin_nano_8g_jp7_usb_uartb.dtb
      INITRD /boot/initrd
      APPEND ${cbootargs} <保留本机原参数>

LABEL backup
      MENU LABEL original kernel (fallback)
      LINUX /boot/Image
      INITRD /boot/initrd
      APPEND ${cbootargs} <保留本机原参数>
```

保存后执行 `sudo reboot`。如遇启动异常，可在引导菜单选择 `backup` 回退并恢复 `/boot/extlinux/extlinux.conf.bak`。

## 重启后检查

```bash
ls -l /dev/ttyTHS*
sudo grep -E "UART2_" /sys/kernel/debug/pinctrl/2430000.pinmux/pinmux-pins
lsusb -t
```

Type-C 启用方法见 [USB 配置说明](../../orin-nano-nx-usb-config/README.md#启用-type-c)。
