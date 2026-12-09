# Orin Nano/NX USB3.2 + UARTB 合并配置

基于 [orin-nano-nx-usb-config](../orin-nano-nx-usb-config/) 已验证的 **JetPack 6.2** 与 **JetPack 7.2** USB 配置设备树（Super 模式），合入 **UARTB**（`serial@3110000` → `/dev/ttyTHS3`）与显式 `uartb` pinmux（`uart2_tx_px4` / `rx_px5` / `rts_px6` / `cts_px7`）。

适用于需要同时启用载板 USB 3.2 高速端口与 M.2 Key E 复用串口（如 C2401 `UART1`、C1903 `UART0`）的场景：

- **免额外 `OVERLAYS`**：不改动 `pa4~pa7`，不占用 `pinmux@2430000` 全局 `pinctrl-0`，与 `jetson-io` / `hdr40.dtbo` 兼容。
- **保留完整 `__symbols__`**：仍可继续叠加 CSI 相机等其他 `.dtbo`。
- 若 M.2 Key E 无线网卡的蓝牙功能需占用 UARTB，请改用纯 USB 版 [orin-nano-nx-usb-config](../orin-nano-nx-usb-config/)。

## 文件清单

| JetPack | L4T | 模块（Super 模式） | SKU | 文件路径 | SHA256 | 验证状态 |
| --- | --- | --- | --- | --- | --- | --- |
| [6.2](jetpack-6.2/) | R36.4.3 | Orin Nano 8G | `p3767-0003` | `jetpack-6.2/orin_nano_8g_usb_uartb.dtb` | `aa23259e0f2b5888271414a66dff5dd8daf63185da2004a66f974f6bfffe7959` | 编译 + diff + overlay 校验通过 |
| [6.2](jetpack-6.2/) | R36.4.3 | Orin NX 16G | `p3767-0000` | `jetpack-6.2/orin_nx_16g_usb_uartb.dtb` | `9ecb9eebdb5cb2a175a9148ebeb8c731fe1f70a7192290e80c34ab42aa48ba18` | 编译 + diff + overlay 校验通过 |
| [7.2](jetpack-7.2/) | R39.x | Orin Nano 8G | `p3767-0003` | `jetpack-7.2/orin_nano_8g_jp7_usb_uartb.dtb` | `1a0b881d0cb4fd07d94be6bfd3f9cbf5fb76b2cec8a85dd267065a8967c024f8` | 已上机实测（USB3.2 + `/dev/ttyTHS1`↔`/dev/ttyTHS3` 双向收发通过） |
| [7.2](jetpack-7.2/) | R39.x | Orin NX 16G | `p3767-0000` | `jetpack-7.2/orin_nx_16g_jp7_usb_uartb.dtb` | `3150257b54e0ce4a8f1e2f071cedaf1d08619020d9b5846a6668fd4ba4b81715` | 编译 + diff + overlay 校验通过 |

## 合并内容（相对 `orin-nano-nx-usb-config` 对应 DTB）

1. `pinmux@2430000` 下新增 `uartb_pinmux` 子节点（JP 6.2 `phandle = <0x501>`，JP 7.2 `phandle = <0x2c0>`），显式将 `uart2_tx_px4`、`uart2_rx_px5`、`uart2_rts_px6`、`uart2_cts_px7` 配置为 `function = "uartb"`。
2. `serial@3110000` 改为 `compatible = "nvidia,tegra194-hsuart"`、`reset-names = "serial"`、`status = "okay"`，并通过 `pinctrl-names = "default"` / `pinctrl-0` 绑定 `uartb_pinmux`。
3. `aliases` 新增 `serial3 = "/bus@0/serial@3110000";`。
4. `__symbols__` 新增 `uartb_pinmux = "/bus@0/pinmux@2430000/uartb_pinmux";`。

## 安装与验证

按系统版本进入对应子目录查看完整安装与回退命令：

- [JetPack 6.2 (R36.4.3)](jetpack-6.2/)
- [JetPack 7.2 (R39.x)](jetpack-7.2/)

重启后统一检查命令：

```bash
ls -l /dev/ttyTHS*
sudo grep -E "UART2_" /sys/kernel/debug/pinctrl/2430000.pinmux/pinmux-pins
lsusb -t
```

Type-C Device 模式启用方法见 [USB 配置说明](../orin-nano-nx-usb-config/README.md#启用-type-c)。
