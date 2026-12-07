# CommLink —— PC–手机三通道通信平台（USB / WiFi / 蓝牙）

> 汇编语言与接口技术 · 实验三：接口实验（USB/WiFi/蓝牙三通道全做，一份综合报告）
> PC 端 Python + 手机端 Android(Kotlin) · 统一线缆协议 · 通道适配器架构 · 三通道定量对比

## 文档导航

**唯一权威规格：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**
**协议规范（随协议类任务原文粘贴）：[docs/PROTOCOL.md](docs/PROTOCOL.md)**

- §3 总体架构（分层图 + 通道适配器）
- §4 三通道规格与对比表
- §8 里程碑 M0–M6（含验收标准）
- §10 AI 协作指南（全局约束卡 + 任务卡，用于指挥其他 AI 写代码）
- §11 实验报告章节映射与截图清单

## 一句话架构

同一套 9 字节帧协议（MAGIC+TYPE+FLAGS+SEQ+LEN+CRC16），三套传输适配器：

| 通道 | 承载 | 关键技术 |
|---|---|---|
| WiFi | TCP Socket（手机=服务器） | 可靠流 + 成帧 |
| USB | ADB reverse 隧道 → 本机 TCP | USB bulk 承载 adb 协议 |
| 蓝牙 | BLE GATT（手机=外设） | MTU 自适应分片 + 停等流控 |

## 准备清单（开工前）

1. Android 8.0+ 真机 ×1，开启"开发者选项→USB 调试"，USB 数据线
2. PC：Python 3.10+（`pip install bleak`）、Android Studio、platform-tools（adb.exe 放 `tools/`）
3. WiFi：手机热点或与 PC 同一局域网
