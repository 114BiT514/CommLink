# CommLink 线缆协议规范（Wire Protocol）v1.0

> 三通道（WiFi / USB / BLE）共用的应用层协议，**唯一权威定义**。
> 实现 PC 端（Python `codec.py`）与手机端（Kotlin `Protocol.kt`）协议层时，本文档随任务卡**原文粘贴**。
> 任何修改必须先改本文档并升版本号。

## 1. 总则

- 承载：协议帧运行在**字节流**之上（TCP 原生字节流 / BLE 读写分片重组后的字节流）。帧解析器对承载层透明——同一套 Decoder 三通道通用。
- 字节序：**大端**（网络序）。
- 文本编码：一律 UTF-8。
- 保留字段必须写 0；接收方必须忽略未知 TYPE 与未知 FLAGS 位（向前兼容）。

## 2. 帧结构

```
偏移  长度  字段     说明
0     1    MAGIC    固定 0xC5
1     1    TYPE     帧类型（§3）
2     1    FLAGS    bit0=NEED_ACK，其余保留=0
3     2    SEQ      u16 发送序号，每帧 +1（mod 65536）；PONG 回显 PING 的 SEQ
5     2    LEN      u16 = PAYLOAD 字节数（0..65535）
7     2    CRC16    见 §2.1
9     LEN  PAYLOAD
```

帧头固定 9 字节。

### 2.1 CRC

- 算法：**CRC-16/CCITT-FALSE** —— poly 0x1021，init 0xFFFF，MSB first，无反射，xorout 0x0000。
- 计算范围：TYPE 字节起至 PAYLOAD 末字节（不含 MAGIC 与 CRC 字段本身）。
- 参考实现（两语言各自实现后必须通过 §6 金标向量）：

```python
def crc16(data: bytes) -> int:
    crc = 0xFFFF
    for b in data:
        crc ^= b << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) & 0xFFFF if crc & 0x8000 else (crc << 1) & 0xFFFF
    return crc
```

## 3. 帧类型表

| TYPE | 名称 | PAYLOAD 结构 | 说明 |
|---|---|---|---|
| 0x01 | HELLO | name_len:1 + name:UTF-8 + caps:1 | 连接后第一帧；caps bit0=支持文件传输 |
| 0x02 | HELLO_ACK | 同 HELLO | 收到对端 HELLO 后回复 |
| 0x03 | MSG | 原始 UTF-8 文本 | 聊天消息 |
| 0x04 | FILE_META | name_len:1 + name + size:u32 + chunk_size:u16 + total_chunks:u32 | 文件开始；chunk_size 为本通道数据块上限 |
| 0x05 | FILE_CHUNK | file_seq:u32 + data:≤chunk_size | flags=NEED_ACK 时须等 FILE_ACK 再发下一块（BLE） |
| 0x06 | FILE_ACK | file_seq:u32 | 确认收到该块 |
| 0x07 | PING | body:8 字节任意 | 测 RTT |
| 0x08 | PONG | 回显 PING 的 body | SEQ 同 PING |
| 0x09 | STAT | tx:u32 + rx:u32 + uptime_ms:u32 + rtt_ms:u16 + channel:u8 | 文件传输完成后由发送方发出一次；channel 0=wifi 1=usb 2=ble |
| 0x0A | BYE | 空 | 优雅断开；发送后方可关闭连接 |

## 4. 会话与流程

### 4.1 握手

```
连接建立 → 双方各发 HELLO → 收到对端 HELLO 后立即回 HELLO_ACK
会话就绪（READY）= 收到对端 HELLO_ACK；MSG/FILE 仅在 READY 后允许发送
UI/CLI 显示 "connected: <对端 name>"
```

### 4.2 文件传输

```
发送端: FILE_META
        → 循环 FILE_CHUNK
            BLE 通道: flags=NEED_ACK, 每块等 FILE_ACK, 超时 3s 重发同 SEQ（停等）
            WiFi/USB 通道: flags=0, 连续发送（TCP 自带可靠性）
        → 全部块发完后发一帧 STAT
接收端: 按 file_seq 顺序落盘（乱序到达则缓存等齐），全部收齐后校验总大小，
        提示保存路径；对 NEED_ACK=1 的块回 FILE_ACK
```

### 4.3 RTT

PING 的 8 字节 body 填发送时刻标记（如 uptime 毫秒 u64），RTT = 收到 PONG 时刻 − 发送时刻。`/ping [n]` 连发 n 次取均值（默认 10）。

## 5. 通道参数表

| 通道 | 承载方式 | 连接参数 | FILE_CHUNK data 上限 | 流控 | 预期性能（报告基准值） |
|---|---|---|---|---|---|
| WiFi | TCP；手机=ServerSocket(0.0.0.0:9000)，PC=客户端 | PC 手输手机 IP（M5 可选 UDP 发现） | 32768 | TCP 自带 | ≥5 MB/s，RTT<10 ms |
| USB | adb reverse 隧道：PC 连 127.0.0.1:9000；手机仍监听 9000 | adb devices 必须列出手机 | 16384 | TCP 自带 | ≥1 MB/s，RTT<20 ms |
| BLE | 手机=GATT 外设（广播名 CommLink），PC=bleak 中心设备 | UUID 见 §7；MTU 目标 517 | 460（整帧 ≤ MTU−3） | 停等 ACK，3s 超时重发 | ≥5 KB/s，RTT≤100 ms |

## 6. 金标向量（跨语言一致性测试 · 权威数据）

`codec.py` 与 `Protocol.kt` 对以下 4 个输入的 **encode 结果必须逐字节等于向量**；对向量做 **decode 必须还原出对应字段**。与 `tests/golden_vectors.txt` 保持一致。

```
V1  MSG "hi"                                  seq=0 flags=0
    → 11B  C50300000000026869E827
V2  PING body=00×8                            seq=1 flags=0
    → 17B  C5070000010008000000000000000028DA
V3  FILE_META name="a.txt" size=10 chunk=8 total=2   seq=2 flags=0
    → 25B  C504000002001005612E7478740000000A0008000000020672
V4  FILE_CHUNK file_seq=0 data="01234567"(ASCII)     seq=3 flags=NEED_ACK
    → 21B  C505010003000C0000000030313233343536377807
```

## 7. BLE UUID 表

| 用途 | UUID | 属性 |
|---|---|---|
| Service | 7A230001-5475-4D67-9F4C-3E4C1AF5B3DD | — |
| RX（PC→手机写） | 7A230002-5475-4D67-9F4C-3E4C1AF5B3DD | WRITE / WRITE_NO_RESPONSE |
| TX（手机→PC 通知） | 7A230003-5475-4D67-9F4C-3E4C1AF5B3DD | NOTIFY + CCCD（00002902-0000-1000-8000-00805F9B34FB） |

广播名前缀：`CommLink`。

## 8. 失步与健壮性（Decoder 状态机）

```
SCAN_MAGIC →（读到 0xC5）→ READ_HEADER（再收 8 字节）→ CRC 校验
  ├─ 通过 → READ_PAYLOAD（收 LEN 字节）→ 交付上层 → 回 SCAN_MAGIC
  └─ 失败 → 丢弃缓冲区首字节 → 回 SCAN_MAGIC（resync_count++）
```

- CRC 错或 MAGIC 不符**不得抛异常崩溃**，按上图重同步。
- 接收缓冲上限 1MB：超限视为对端失控，记录日志并断开通道（on_down）。
- 乱序/重复帧（BLE 重发窗口）：FILE_CHUNK 按 file_seq 幂等落盘，重复块静默丢弃但仍回 ACK。

## 9. 可选扩展（M5，未启用不影响互操作）

- UDP 发现：PC 向 255.255.255.255:9999 广播 `COMMLINK_DISCOVERv1`；同网手机回 `COMMLINK_HEREv1;<name>;<port>`，PC 列出候选 IP。

## 10. 版本记录

- v1.0（2026-12-07）：帧结构/类型表/CRC/会话流程/通道参数/UUID/金标向量定稿。
