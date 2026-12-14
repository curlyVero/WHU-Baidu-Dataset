# 手机重启实验 · Smartphone reboots

[下载 / Download wuhan_dataset_2025_1110reboot.tar.zst](https://github.com/curlyVero/WHU-Baidu-Dataset/releases/download/v1.1.0/wuhan_dataset_2025_1110reboot.tar.zst)

2025-11-10。四部手机提供 RINEX 3.04 观测。按相邻历元间隔超过 30 秒统计，四部手机有 14 次共同中断，Redmi 另有一次中断。大写扩展名的 `Test3140.25O` 来自 PD318 II 测地接收机，时段与手机记录错开，请单独使用。

The four RINEX 3.04 phone records share 14 gaps longer than 30 s. Redmi has one additional gap. The separate PD318 II geodetic receiver record (RINEX 3.02) covers a different time interval. The archive contains observations only.

| 文件 / File | 设备 / Device | 字节 / Bytes |
| --- | --- | ---: |
| `ChinaTelecom_TYH831T3140.25o` | China Telecom Tianyi Platinum S9 | 22,025,119 |
| `HUAWEI_ANA-AN003140.25o` | HUAWEI P40 5G | 34,417,687 |
| `Test3140.25O` | PD318 II | 4,002,275 |
| `Xiaomi_23078RKD5C3140.25o` | Redmi K60 Ultra | 36,501,499 |
| `vivo_V2133A3140.25o` | vivo X70 | 26,656,655 |

![采集现场 / Collection setup](../collection.jpg)
