# Jetson 设备树

适用模块：NVIDIA Jetson Orin Nano / Orin NX（P3767）。
适用载板：C1901、C1902、C1902 V2、C1903、C2401。

按需求选择配置目录，并严格按设备当前 JetPack / L4T 版本与模块 SKU 选择对应 DTB，**切勿跨版本或跨模块混用**。

## 目录索引

| 目录 | 适用场景 | 覆盖 JetPack 版本 |
| --- | --- | --- |
| [orin-nano-nx-usb-config](orin-nano-nx-usb-config/) | 启用载板 USB 3.2 高速端口与 Type-C 接口 | 5.1.4 / 5.1.5 Super / 6.2 / 6.2.2 / 7.2 |
| [orin-nano-nx-usb-uartb-config](orin-nano-nx-usb-uartb-config/) | **USB 3.2 + UARTB（`/dev/ttyTHS3`）合并版**（如启用 C2401 `UART1` / C1903 `UART0` 等 M.2 Key E 复用串口） | 6.2 / 7.2（Super 模式） |

> 若仅需启用 USB 3.2，或 M.2 Key E 无线网卡的蓝牙功能需占用 UARTB，请选择 `orin-nano-nx-usb-config/`；若需同时使用 USB 3.2 与板载引出的 UARTB（`/dev/ttyTHS3`），请选择 `orin-nano-nx-usb-uartb-config/`。

## 版本总表

| JetPack | L4T 版本 | USB 配置 | USB + UARTB 合并配置 |
| --- | --- | --- | --- |
| 5.1.4 | R35.6.0 | [jetpack-5.1.4](orin-nano-nx-usb-config/jetpack-5.1.4/)（已验证） | — |
| 5.1.5 Super | R35.6.1 | [jetpack-5.1.5-super](orin-nano-nx-usb-config/jetpack-5.1.5-super/)（已验证） | — |
| 6.2 | R36.4.3 | [jetpack-6.2](orin-nano-nx-usb-config/jetpack-6.2/)（已验证） | [jetpack-6.2](orin-nano-nx-usb-uartb-config/jetpack-6.2/)（校验通过） |
| 6.2.2 | R36.5 | [jetpack-6.2.2](orin-nano-nx-usb-config/jetpack-6.2.2/)（待验证） | — |
| 7.2 | R39.x | [jetpack-7.2](orin-nano-nx-usb-config/jetpack-7.2/)（已验证） | [jetpack-7.2](orin-nano-nx-usb-uartb-config/jetpack-7.2/)（Nano 8G 已实测） |

## 确认模块型号与系统版本

在 Jetson 终端执行：

```bash
cat /proc/device-tree/model; echo
head -1 /etc/nv_tegra_release
```
