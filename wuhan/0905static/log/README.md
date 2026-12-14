# 温控箱实验 · Temperature chamber

按设备下载 / Download by device

[Pixel 8 Pro](https://github.com/curlyVero/WHU-Baidu-Dataset/releases/download/v1.1.0/wuhan_dataset_2026_0905static_google.tar.zst) · [vivo X70](https://github.com/curlyVero/WHU-Baidu-Dataset/releases/download/v1.1.0/wuhan_dataset_2026_0905static_vivo.tar.zst) · [Redmi K60 Ultra](https://github.com/curlyVero/WHU-Baidu-Dataset/releases/download/v1.1.0/wuhan_dataset_2026_0905static_redmi.tar.zst) · [Galaxy Watch7](https://github.com/curlyVero/WHU-Baidu-Dataset/releases/download/v1.1.0/wuhan_dataset_2026_0905static_samsung.tar.zst) · [Xiaomi Watch 2 Pro](https://github.com/curlyVero/WHU-Baidu-Dataset/releases/download/v1.1.0/wuhan_dataset_2026_0905static_xiaomi.tar.zst) · [OPPO Watch X3](https://github.com/curlyVero/WHU-Baidu-Dataset/releases/download/v1.1.0/wuhan_dataset_2026_0905static_oppo.tar.zst)

2026-09-05。三部手机、三块手表共 8 份原始日志。Samsung 和 Xiaomi 手表各分两段，另附两份合并版。每台设备只选一种版本，按连续时段分析。请跳过 `sam1` 末尾残缺的 Gyro 行及合并版对应行。Android 校准数据使用 `Accel`、`Gyro`。

Eight original logs cover three phones and three watches. For each Samsung and Xiaomi watch, use segments 1 and 2 or the merged file. Keep recording gaps separate. Skip the truncated final Gyro row of `sam1` and its counterpart in the merged file. Use `Accel` and `Gyro` for Android-calibrated outputs.

### 标称温度程序 · Nominal chamber schedule

| 阶段起点 / Start (min) | 0 | 30 | 60 | 80 | 100 | 120 | 140 | 160 | 180 | 200 | 220 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 设定值 / Setpoint (°C) | 0 | 10 | 20 | 30 | 40 | 50 | 40 | 30 | 20 | 10 | 0 |

程序在第 240 分钟结束。按各设备首个有效 IMU 样本起算，使用 `elapsedRealtimeNanos`。Samsung 和 Xiaomi 第二段分别从 UTC 毫秒 1788598140000、1788603720000 起取首个有效样本，对齐第 140、220 分钟。Xiaomi 第一段只用前 220 分钟。

The cycle ends at 240 min. Measure elapsed time from each device’s first valid IMU sample using `elapsedRealtimeNanos`. For Samsung and Xiaomi segment 2, align the first valid sample at or after UTC milliseconds 1788598140000 and 1788603720000 to minutes 140 and 220, respectively. Limit Xiaomi segment 1 to the first 220 min.

| 文件 / File | 设备 / Device | 字节 / Bytes |
| --- | --- | ---: |
| `gnss_log_2026_09_05_14_22_07_goo.txt` | Google Pixel 8 Pro | 609,661,072 |
| `gnss_log_2026_09_05_14_23_53_vivo.txt` | vivo X70 | 1,056,697,015 |
| `gnss_log_2026_09_05_14_23_54_sam1.txt` | Galaxy Watch7 | 209,733,889 |
| `gnss_log_2026_09_05_14_23_54_xiao1.txt` | Xiaomi Watch 2 Pro | 453,566,905 |
| `gnss_log_2026_09_05_14_23_55_oppo.txt` | OPPO Watch X3 | 1,060,823,139 |
| `gnss_log_2026_09_05_14_23_57_redmi.txt` | Redmi K60 Ultra | 547,768,962 |
| `gnss_log_2026_09_05_16_48_23_sam2.txt` | Galaxy Watch7 | 174,073,443 |
| `gnss_log_2026_09_05_18_21_24_xiao2.txt` | Xiaomi Watch 2 Pro | 33,364,166 |
| `gnss_log_2026_09_05_samsung_merged.txt` | Galaxy Watch7 | 383,804,285 |
| `gnss_log_2026_09_05_xiaomi_merged.txt` | Xiaomi Watch 2 Pro | 486,928,008 |

![采集现场 / Collection setup](../collection.jpg)
