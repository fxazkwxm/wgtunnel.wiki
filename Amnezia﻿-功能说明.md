# AmneziaWG 支持﻿

WG Tunnel 完全支持名为AmneziaWG的 WireGuard 分支。AmneziaWG基于 WireGuard，但在 WireGuard 的数据包签名中添加了混淆功能，以防止深度数据包检测 (DPI) 系统审查 WireGuard 流量。

WireGuard 和 Amnezia 之间的主要区别之一（从用户角度来看）是 Amnezia 在标准 WireGuard 配置格式中添加了附加属性。如果不填充这些属性，Amnezia 将转而使用标准 WireGuard，并且不会应用数据包签名混淆。

需要注意的是，Amnezia 仅支持 Android 上的用户空间模式，而不支持内核模式。

如何将现有 WireGuard 配置转换为 Amnezia﻿
长按隧道并单击齿轮图标，打开隧道设置屏幕。

单击编辑隧道浮动操作按钮并选择 Amnezia 选项。

共享的 WireGuard 属性已被填充。使用以下数据填充附加空 Amnezia 属性：

垃圾数据包计数：7（可以是 1-128 之间的任意值）
垃圾数据包最小大小：50（必须小于垃圾数据包最大大小）
垃圾数据包最大大小：1000（必须小于 1280）
初始数据包垃圾大小：0
响应数据包垃圾大小：0
初始化魔术数据包标头：1
响应数据包魔术标头：2
欠载数据包魔术标头：3
传输数据包魔术标头：4

使用 Amnezia 服务器时，该值会有所不同，并且应与服务器值匹配。