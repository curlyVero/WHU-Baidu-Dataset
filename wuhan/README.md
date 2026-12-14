# Wuhan Dataset

武汉地区 2025–2026 年采集的智能手机和智能手表 GNSS/IMU 数据，涵盖静态、操场步行、车载、手机重启、温控箱和无线连接状态切换实验。数据按采集批次组织，2025 年重启实验提供 RINEX 观测，2026 年各批次提供 Android 原始日志。

## 目录结构

```text
wuhan/
├── 0720static/
│   ├── log/
│   └── collection.jpg
├── 0804walk/
│   ├── log/
│   └── collection.jpg
├── 0813walk/
│   ├── log/
│   └── collection.png
├── 0827vehicle/
│   ├── log/
│   └── collection.jpg
├── 0905static/
│   ├── log/
│   └── collection.jpg
├── 0907vehicle/
│   ├── log/
│   └── collection.jpg
├── 0915static/
│   ├── log/
│   └── collection.png
├── 1110reboot/
│   ├── rinex/
│   └── collection.jpg
└── tools/
    ├── apk/
    └── log2data/
```

仓库中的 `log/README.md` 列出 Android GNSS 原始日志及其 Release 下载链接，采集现场照片直接放在对应批次目录下。下载后的日志可以使用 `tools/log2data/` 转换为 RINEX 观测、IMU 和其他辅助输出。

## 采集场景

- [1110reboot](1110reboot/rinex/) 手机重启实验，含 4 部手机和 1 台测地接收机的 RINEX 观测。
- `0720static`：多设备静态采集。
- `0804walk`、`0813walk`：操场步行采集。
- `0827vehicle`、`0907vehicle`：车载采集。
- [0905static](0905static/log/) 温控箱静态实验，含 8 份原始日志和 2 份手表合并日志。
- `0915static`：用于分析 Wi-Fi 和蓝牙连接对智能手机、智能手表 GNSS 观测的影响。设备包括三部智能手机（vivo、Redmi、Google）和两块智能手表（Xiaomi、Samsung）。实验按北京时间分为四个连续阶段：开始记录至约 20:36，Wi-Fi 和蓝牙均未连接；约 20:36 至 20:56，仅连接 Wi-Fi；约 20:56 至 21:10，同时连接 Wi-Fi 和蓝牙；约 21:10 至记录结束，断开 Wi-Fi、保留蓝牙连接。

| 批次 | 日期 | 场景 | 数据文件数 |
| --- | --- | --- | ---: |
| `1110reboot` | 2025-11-10 | 手机重启 | 5 |
| `0720static` | 2026-07-20 | 静态 | 4 |
| `0804walk` | 2026-08-04 | 操场步行 | 3 |
| `0813walk` | 2026-08-13 | 操场步行 | 4 |
| `0827vehicle` | 2026-08-27 | 车载 | 4 |
| `0905static` | 2026-09-05 | 温控箱静态实验 | 10 |
| `0907vehicle` | 2026-09-07 | 车载 | 5 |
| `0915static` | 2026-09-15 | 静态无线连接实验 | 5 |

## 采集现场照片

| `0720static` | `0804walk` |
| --- | --- |
| ![0720static 采集现场](0720static/collection.jpg) | ![0804walk 采集现场](0804walk/collection.jpg) |
| `0813walk` | `0827vehicle` |
| ![0813walk 采集现场](0813walk/collection.png) | ![0827vehicle 采集现场](0827vehicle/collection.jpg) |
| `0907vehicle` | `0915static` |
| ![0907vehicle 采集现场](0907vehicle/collection.jpg) | ![0915static 采集现场](0915static/collection.png) |
| `0905static` | `1110reboot` |
| ![0905static 采集现场](0905static/collection.jpg) | ![1110reboot 采集现场](1110reboot/collection.jpg) |

## 日志采集与转换

- `tools/apk/gnsslogger_fu_phone.apk`：手机采集 APK。
- `tools/apk/gnsslogger_fu_wear.apk`：手表采集 APK。
- `tools/log2data/linux/`：Linux 日志转换工具。
- `tools/log2data/win/`：Windows 日志转换工具。

Linux 和 Windows 的运行方法、输入要求、输出命名规则及格式说明，分别见对应目录下的 `README_linux.md` 和 `README_win.md`。

采集 APK 和日志格式基于 Google 开源的 [GnssLogger](https://github.com/google/gps-measurement-tools) 项目。本数据集使用经过修改和修复的版本，包含针对采集流程和日志转换的改动。感谢 Google 及 GnssLogger 开源项目的贡献。

## English Version

# Wuhan Dataset

GNSS/IMU data collected from smartphones and smartwatches in Wuhan in 2025 and 2026. The dataset covers static, playground walking, vehicle-mounted, smartphone reboot, temperature chamber, and wireless-connectivity transition experiments. The 2025 reboot batch provides RINEX observations. The 2026 batches provide raw Android logs.

## Directory Structure

```text
wuhan/
├── 0720static/
│   ├── log/
│   └── collection.jpg
├── 0804walk/
│   ├── log/
│   └── collection.jpg
├── 0813walk/
│   ├── log/
│   └── collection.png
├── 0827vehicle/
│   ├── log/
│   └── collection.jpg
├── 0905static/
│   ├── log/
│   └── collection.jpg
├── 0907vehicle/
│   ├── log/
│   └── collection.jpg
├── 0915static/
│   ├── log/
│   └── collection.png
├── 1110reboot/
│   ├── rinex/
│   └── collection.jpg
└── tools/
    ├── apk/
    └── log2data/
```

In the repository mirror, `log/README.md` lists the raw Android GNSS logs and their Release download links, while each collection photograph is placed directly in its batch directory. Downloaded logs can be processed with `tools/log2data/` to generate RINEX observations, IMU files, and other auxiliary outputs.

## Collection Scenarios

- [1110reboot](1110reboot/rinex/) includes RINEX observations from four phones and one geodetic receiver.
- `0720static`: multi-device static collection.
- `0804walk` and `0813walk`: walking collections on a playground.
- `0827vehicle` and `0907vehicle`: vehicle-mounted collections.
- [0905static](0905static/log/) contains eight original chamber logs and two merged watch logs.
- `0915static`: a controlled experiment designed to analyze how Wi-Fi and Bluetooth connectivity affects GNSS observations from three smartphones (vivo, Redmi, and Google) and two smartwatches (Xiaomi and Samsung). The experiment has four consecutive stages in Beijing Time: from the start of logging to approximately 20:36, neither Wi-Fi nor Bluetooth was connected; from approximately 20:36 to 20:56, only Wi-Fi was connected; from approximately 20:56 to 21:10, both Wi-Fi and Bluetooth were connected; from approximately 21:10 to the end, Wi-Fi was disconnected while Bluetooth remained connected.

| Batch | Date | Scenario | Data files |
| --- | --- | --- | ---: |
| `1110reboot` | 2025-11-10 | Smartphone reboots | 5 |
| `0720static` | 2026-07-20 | Static | 4 |
| `0804walk` | 2026-08-04 | Playground walking | 3 |
| `0813walk` | 2026-08-13 | Playground walking | 4 |
| `0827vehicle` | 2026-08-27 | Vehicle-mounted | 4 |
| `0905static` | 2026-09-05 | Temperature chamber | 10 |
| `0907vehicle` | 2026-09-07 | Vehicle-mounted | 5 |
| `0915static` | 2026-09-15 | Static wireless-connectivity experiment | 5 |

## Collection Photos

| `0720static` | `0804walk` |
| --- | --- |
| ![0720static collection scene](0720static/collection.jpg) | ![0804walk collection scene](0804walk/collection.jpg) |
| `0813walk` | `0827vehicle` |
| ![0813walk collection scene](0813walk/collection.png) | ![0827vehicle collection scene](0827vehicle/collection.jpg) |
| `0907vehicle` | `0915static` |
| ![0907vehicle collection scene](0907vehicle/collection.jpg) | ![0915static collection scene](0915static/collection.png) |
| `0905static` | `1110reboot` |
| ![0905static collection scene](0905static/collection.jpg) | ![1110reboot collection scene](1110reboot/collection.jpg) |

## Log Collection and Conversion

- `tools/apk/gnsslogger_fu_phone.apk`: phone collection APK.
- `tools/apk/gnsslogger_fu_wear.apk`: watch collection APK.
- `tools/log2data/linux/`: Linux log-conversion tools.
- `tools/log2data/win/`: Windows log-conversion tools.

See `README_linux.md` and `README_win.md` in the corresponding platform directories for execution instructions, input requirements, output naming rules, and format details.

The collection APKs and log format are based on Google's open-source [GnssLogger](https://github.com/google/gps-measurement-tools) project. This dataset uses a modified and fixed version with changes for the collection workflow and log conversion. We acknowledge and thank Google and the GnssLogger open-source project.
