# CommLink 项目架构与开发指挥文档

> **实验三：接口实验 —— PC 与手机通过 USB / WiFi / 蓝牙实现数据通信（三通道全做）**
> 版本 v1.0（2026-12-07）｜ 本文档是本项目**唯一权威规格**（Single Source of Truth）
> 配套文档：`docs/PROTOCOL.md`（线缆协议权威定义，协议类任务必须原文粘贴）

---

## 0. 如何使用本文档（指挥 AI 的工作方式）

1. 代码**按里程碑（§8）逐步完成**，每个里程碑拆成任务卡（§10.3）派给 AI。
2. 每次派任务粘贴：**§10.1 全局约束卡（原文）+ 任务卡（原文）+ 任务卡"必须附带"的文档**（协议类任务附 `PROTOCOL.md` 全文，接口类任务附 §5 对应小节）。
3. AI 产出后按 §10.4 红旗清单初筛，再按 §8 验收标准逐条核对，**全部通过才进入下一里程碑**。
4. 实现与文档冲突时以文档为准；改规格先改文档并升版本。
5. 前置决策状态：
   - ① 手机平台 = **Android 真机**（USB 走 ADB 隧道；若只有 iPhone 见 §12 预案）—— 推荐默认，M0 设备关卡复核
   - ② 报告 = **一份综合报告**（协议层公共章节 + 三通道各一小节 + 对比总结）—— 2026-12-07 已确认

---

## 1. 项目概述

### 1.1 一句话定位

CommLink 是一个 **PC–手机数据通信平台**：手机端一个 Android 应用、PC 端一个 Python 命令行应用，二者通过**同一套自定义线缆协议**在 **WiFi(TCP)、USB(ADB 隧道)、蓝牙(BLE GATT)** 三条物理通道上实现聊天消息、文件传输、RTT 测量与统计上报，并产出三通道的定量性能对比。

### 1.2 课程要求 → 实现方式对照

| 课程要求 | 本项目实现 |
|---|---|
| PC 和手机通过 USB 接口/Type-C 实现数据通信 | M3：PC 经 `adb reverse` 隧道与手机应用通信（USB bulk 承载） |
| 通过 WiFi 实现数据通信 | M2：手机热点/局域网 TCP，手机=服务器、PC=客户端 |
| 通过蓝牙实现数据通信 | M4：手机=BLE GATT 外设，PC=bleak 中心设备 |
| 手机端和 PC 端分别编写应用 | 双端均为自研：Android(Kotlin) app + Python CLI |
| 展现通信情况 | 聊天记录、文件进度、RTT/吞吐统计、三通道对比表 |

### 1.3 创新点（"含金量"论据）

| # | 创新点 | 说明 |
|---|---|---|
| 1 | 统一线缆协议跨三种物理通道 | 9 字节帧头 + CRC16 的自定义协议，三通道共用同一套会话层代码——通道差异被隔离在适配器里（策略模式） |
| 2 | 双端跨语言镜像实现 + 金标向量 | Python ↔ Kotlin 独立实现同一协议，4 条金标向量逐字节互验，保证跨实现互操作 |
| 3 | BLE 上的流式成帧与 MTU 自适应分片 | 把 GATT 读写分片重组为字节流后复用同一 Decoder；MTU 从 23 到 517 都能工作 |
| 4 | ADB 隧道把 USB 归一到 TCP 抽象 | `adb reverse` 让 USB 通道与 WiFi 通道共享全部传输代码，仅需替换"建连"环节 |
| 5 | 三通道同负载定量对比 | 相同消息/文件负载下测吞吐与 RTT，产出对比表——报告的核心实验数据 |

### 1.4 成果清单

- `CommLink` Android 应用（三通道模式切换的聊天/文件客户端）
- PC 端 Python CLI（`--mode wifi|usb|ble`）
- `tests/`：金标向量、fuzz、跨语言向量比对、基准脚本
- 一份实验报告（word/pdf，三通道 + 对比）+ 截图素材

---

## 2. 运行环境与工具链

| 项 | 选型 | 说明 |
|---|---|---|
| PC | Windows 10/11 | 自带蓝牙适配器需支持 BLE（4.2+） |
| PC 语言 | Python 3.10+ | 仅标准库 + `bleak`（requirements.txt 锁定 `bleak>=0.22,<0.26`） |
| 手机 | Android 8.0+ 真机 ×1 | 开发者选项 → USB 调试；USB 数据线（非充电线） |
| Android IDE | Android Studio（Gradle Kotlin DSL） | minSdk 26 / targetSdk 34 / Kotlin / classic Views（不用 Compose） |
| USB 工具 | platform-tools 的 adb.exe | 放 `tools/`（见 tools/README.txt） |
| WiFi | 手机热点（推荐）或同局域网 | 热点可避开校园网 AP 隔离 |
| 蓝牙 | 系统 Bluetooth栈 + bleak | 手机做 GATT 外设广播 |

### 2.1 目录结构（最终形态）

```
CommLink/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md        ← 本文档
│   └── PROTOCOL.md            ← 线缆协议权威定义
├── pc/                        ← PC 端（Python）
│   ├── main.py                ← 入口：--mode wifi|usb|ble
│   ├── comm_cli.py            ← REPL：/send /file /ping /stat /quit
│   ├── core/
│   │   ├── codec.py           ← 帧编解码 + Decoder 状态机
│   │   ├── transport.py       ← Transport 抽象基类
│   │   ├── session.py         ← 会话层：握手/MSG/FILE/PING/STAT
│   │   └── fileio.py          ← 分块读写、SHA256 校验、进度
│   └── transports/
│       ├── tcp.py             ← TCP 客户端传输（WiFi/USB 共用）
│       ├── wifi.py            ← WiFi 模式建连（输 IP）
│       ├── usb.py             ← adb reverse 封装 + 健康检查
│       └── ble.py             ← bleak 中心设备（扫描/连接/MTU/分片写）
├── android/                   ← Android Studio 工程（M0-2 生成，见 android/README.txt）
│   └── app/src/main/java/com/grouplab/commlink/
│       ├── MainActivity.kt    ← 模式选择 + 聊天 UI
│       ├── Protocol.kt        ← 帧编解码 + Decoder（与 codec.py 镜像）
│       ├── Session.kt         ← 会话层（与 session.py 镜像）
│       └── transport/
│           ├── TcpWifiTransport.kt   ← ServerSocket :9000
│           ├── TcpUsbTransport.kt    ← 同上（由 adb reverse 接入）
│           └── BleTransport.kt       ← GattServer + Advertise
├── tools/
│   ├── adb.exe（自备）
│   └── check_env.py           ← M0-3：环境自检脚本
└── tests/
    ├── golden_vectors.txt     ← 金标向量（与 PROTOCOL.md §6 一致）
    ├── gen_golden.py          ← 向量生成器（参考实现）
    ├── run_vectors.py         ← 跨语言向量比对
    ├── fuzz_decoder.py        ← 随机流 fuzz
    └── bench.py               ← 三通道吞吐/RTT 基准
```

### 2.2 Android 工程参数（M0-2 按此生成）

```
applicationName: CommLink        package: com.grouplab.commlink
language: Kotlin                 build: Gradle Kotlin DSL, single :app module
minSdk: 26    targetSdk: 34      UI: classic Views（LinearLayout + RecyclerView）
permissions: INTERNET, ACCESS_NETWORK_STATE,
             BLUETOOTH_SCAN, BLUETOOTH_ADVERTISE, BLUETOOTH_CONNECT (API31+),
             ACCESS_FINE_LOCATION (API<31)
```

### 2.3 运行方式

```
PC:  python pc/main.py --mode wifi --host <手机IP>
     python pc/main.py --mode usb
     python pc/main.py --mode ble
REPL: /send <text> | /file <path> | /ping [n] | /stat | /quit
手机: 安装 app → 选模式(WiFi/USB/BLE) → START → 状态栏显示监听/广播状态
```

---

## 3. 总体架构

### 3.1 分层图

```
┌────────────────────────────────────────────────────────────────┐
│ A 应用层   PC: comm_cli.py(REPL)     手机: MainActivity(UI)       │
├────────────────────────────────────────────────────────────────┤
│ S 会话层   PC: session.py            手机: Session.kt            │
│            （握手/MSG/FILE/PING/STAT 状态机，双端逻辑对称）         │
├────────────────────────────────────────────────────────────────┤
│ P 协议层   PC: codec.py              手机: Protocol.kt           │
│            （帧编码 + Decoder 状态机 + CRC，金标向量互验）          │
├────────────────────────────────────────────────────────────────┤
│ T 传输层   Transport 抽象 ⇊ 三套适配器                             │
│            wifi.py/TcpWifiTransport   tcp(9000)                  │
│            usb.py/TcpUsbTransport     adb reverse 隧道→tcp(9000)  │
│            ble.py/BleTransport        GATT notify/write+分片重组   │
└────────────────────────────────────────────────────────────────┘
```

**层间规则**：上层只依赖下层接口（策略模式）；S/P 层完全不知道当前通道；通道差异（建连方式、分块、流控）全部封装在 T 层适配器内。

### 3.2 一次文件发送的调用链（BLE 为例）

```
PC  CLI /file → Session.send_file(path)
  → fileio 分块 → codec.encode_frame(FILE_META / FILE_CHUNK)
  → transport.send_bytes
  → BleTransport: 按 min(mtu-3) 切片 → write_gatt_char(RX_UUID, slice, response=False)
手机 GattServer onCharacteristicWrite(RX_UUID)
  → BleTransport 汇聚字节 → onRecv → Protocol.Decoder.feed → Frame
  → Session: 落盘 file_seq 块 → 需要确认时 encode_frame(FILE_ACK)
  → BleTransport: notify(TX_UUID) → PC start_notify 回调 → Decoder → Session
```

### 3.3 模块职责表

| 模块 | 端 | 职责 | 关键导出 |
|---|---|---|---|
| codec.py / Protocol.kt | 双 | 帧编解码、Decoder 状态机、CRC16 | encode_frame, Decoder.feed, resync_count |
| transport.py | PC | Transport 抽象基类（§5.1） | Transport(ABC) |
| tcp.py / wifi.py / usb.py / ble.py | PC | 三通道适配器 | WifiTransport, UsbTransport, BleTransport |
| session.py / Session.kt | 双 | 握手、消息、文件会话、RTT、STAT | send_msg, send_file, ping, on_* 回调 |
| fileio.py | PC | 分块、SHA256、进度 | iter_chunks, sha256_of |
| comm_cli.py | PC | REPL 与命令分发 | run_repl |
| MainActivity.kt | 手机 | 模式选择、聊天列表、文件选择 | — |
| TcpWifiTransport.kt / TcpUsbTransport.kt | 手机 | ServerSocket :9000，每连接一线程 | start/stop/sendBytes |
| BleTransport.kt | 手机 | GATT 服务/广播/CCC/MTU 回调 | start/stop/sendBytes |
| check_env.py | PC | 环境自检（M0-3） | main |
| bench.py / fuzz_decoder.py / gen_golden.py / run_vectors.py | PC | 测试与基准 | main |

---

## 4. 通道规格

### 4.0 三通道对比（报告核心表格的框架）

| 维度 | WiFi(TCP) | USB(ADB 隧道) | 蓝牙(BLE GATT) |
|---|---|---|---|
| 建连 | 手输手机 IP | adb 自动（devices 校验） | BLE 扫描广播名 CommLink |
| 承载 | TCP 字节流 | adb 协议 over USB bulk → 转发到本机 TCP | ATT/GATT notify + write |
| 分块上限 | 32768 | 16384 | min(MTU−3) ≥ 20 |
| 流控 | TCP 自带 | TCP 自带 | 停等 ACK（3s 超时重发） |
| 预期吞吐 | ≥5 MB/s | ≥1 MB/s | ≥5 KB/s |
| 预期 RTT | <10 ms | <20 ms | ≤100 ms |
| 部署成本 | 同一局域网 | USB 线 + USB 调试授权 | 蓝牙配对/权限 |
| 报告侧重 | 可靠流与成帧 | 隧道原理与设备管理 | GATT 模型与流控 |

### 4.1 WiFi 通道

- 手机端 `TcpWifiTransport`：`ServerSocket(0.0.0.0, 9000)`，后台线程 `accept()`；连接建立后启动收发线程；UI 状态栏显示本机 IP:9000。
- PC 端 `wifi.py`：`TcpTransport(host, 9000)` 主动连接。
- 网络选择：手机热点优先（`ip route`/设置页查看 IP），其次同路由器；PC 端连接超时 5s 报错重试。
- 每条物理连接同一时刻只允许一个会话；旧连接未 BYE 即断开时按 §8 失步清理。

### 4.2 USB 通道（ADB 隧道）

- 原理链路（报告关键算法素材）：**应用帧 → TCP(127.0.0.1:9000) → adb reverse → adbd(手机) → 手机 ServerSocket :9000 → app**；物理层为 USB bulk 端点上的 adb 协议。
- PC 端 `usb.py` 建连步骤：
  1. `adb start-server`；2. `adb devices` 解析输出，要求出现 `device` 状态（`unauthorized`/`offline` 给出中文提示并失败）；
  3. `adb reverse tcp:9000 tcp:9000`（returncode≠0 视为失败）；4. 连接 127.0.0.1:9000。
- `stop()` 执行 `adb reverse --remove tcp:9000`。
- 拔线检测：收发异常或周期性（5s）`adb devices` 校验失败 → `on_down("usb disconnected")`；重插后可重新 start。
- 反向演示（M3）：PC 端 `--listen` 模式在 PC 监听 9000，`adb forward tcp:9000 tcp:9000` 让**手机主动连接 PC**（手机 UI 加"USB(client)→PC"按钮），证明双向可控。

### 4.3 蓝牙通道（BLE GATT）

- 手机端 `BleTransport`：`BluetoothGattServer` 开 Service/RX/TX 三个特征（UUID 见 PROTOCOL.md §7）；`BluetoothLeAdvertiser` 以可连接广播启动；Android 12+ 需运行时申请 BLUETOOTH_ADVERTISE/CONNECT/SCAN。
- PC 端 `ble.py`（asyncio + bleak）：
  1. `BleakScanner` 过滤广播名前缀 `CommLink` 或服务 UUID；2. 连接；3. 打印 `client.mtu_size`（预期 517，允许回落）；4. `start_notify(TX_UUID)`。
- **字节流重组**：PC 写 RX 时按 `min(mtu−3)` 切片（response=False）；手机 notify TX 时同样按 MTU−3 切片；两端 Decoder 将分片拼回帧——协议层无感。
- MTU 取值规则：Android 端连接后 `requestMtu(517)`，以 `onMtuChanged` 回调值为准（未回调则按 20）；PC 端以 `client.mtu_size` 为准（最小按 20）。
- 文件流控：FILE_CHUNK flags=NEED_ACK，收到 FILE_ACK 才发下一块；3s 超时重发同 SEQ；重发仍超时 3 次 → on_down。
- 后台保活：传输期间用前台服务（通知栏）防杀。

---

## 5. 接口规范

### 5.1 PC 端（Python，带类型注解）

```python
# core/transport.py
class Transport(ABC):
    name: str                                    # "wifi" | "usb" | "ble"
    on_recv: Callable[[bytes], None] | None      # 下行字节流交付（Decoder 在上层）
    on_down: Callable[[str], None] | None        # 断线原因
    def start(self) -> None: ...                 # 阻塞至"字节流可用"（不含协议握手）
    def stop(self) -> None: ...                  # 幂等；清理 socket/gatt/adb reverse
    def send_bytes(self, data: bytes) -> None: ...
    def is_up(self) -> bool: ...

# core/codec.py
@dataclass
class Frame: type: int; flags: int; seq: int; payload: bytes
def encode_frame(f: Frame) -> bytes            # 与 PROTOCOL.md §6 金标向量逐字节一致
class Decoder:
    resync_count: int
    def feed(self, data: bytes) -> list[Frame]  # 状态机见 PROTOCOL.md §8；永不抛异常

# core/session.py
class Session:
    def __init__(self, transport: Transport, my_name: str): ...
    on_ready: Callable[[str, int], None]        # (对端name, caps)
    on_msg: Callable[[str], None]
    on_file_done: Callable[[str, str], None]    # (方向, 路径)
    on_down: Callable[[str], None]
    def start(self) / stop(self)
    def send_msg(self, text: str) / send_file(self, path: str) / ping(self, n: int = 10) -> float
    def stats(self) -> dict                     # tx/rx/uptime/rtt/channel
```

约定：`Session` 拥有发送序号（每帧 +1）；PONG 不占新序号（回显 PING SEQ）；`send_bytes` 可从任意线程调用（Transport 内部保证串行化）。

### 5.2 手机端（Kotlin，签名与 PC 对称）

```kotlin
interface Transport {
    val name: String                       // "wifi" | "usb" | "ble"
    var onRecv: ((ByteArray) -> Unit)?
    var onDown: ((String) -> Unit)?
    fun start(onReady: () -> Unit)
    fun stop()
    fun sendBytes(data: ByteArray)
}
class TcpWifiTransport(port: Int = 9000) : Transport   // ServerSocket；每连接两线程(读/写)
class TcpUsbTransport(port: Int = 9000) : Transport    // 与 Wifi 同构，仅 UI 文案与保活不同
class BleTransport(context: Context) : Transport       // GattServer + Advertise + requestMtu

object Protocol {                                       // 与 codec.py 镜像
    data class Frame(val type: Int, val flags: Int, val seq: Int, val payload: ByteArray)
    fun encode(f: Frame): ByteArray
    class Decoder { var resyncCount: Int; fun feed(b: ByteArray): List<Frame> }
}
class Session(transport: Transport, myName: String)     // 状态机同 session.py
```

约定：一切网络/IO 在工作线程；UI 更新经 `runOnUiThread`/Handler；`stop()` 必须可从 UI 线程安全调用且幂等。

---

## 6. 线缆协议（速览）

完整权威定义见 **`docs/PROTOCOL.md`**（协议类任务必须原文粘贴）。速览：

```
[MAGIC 0xC5:1][TYPE:1][FLAGS:1][SEQ:2][LEN:2][CRC16:2][PAYLOAD:LEN]   帧头 9B
TYPE: 01 HELLO · 02 HELLO_ACK · 03 MSG · 04 FILE_META · 05 FILE_CHUNK
      06 FILE_ACK · 07 PING · 08 PONG · 09 STAT · 0A BYE
CRC16 = CRC-16/CCITT-FALSE(poly 0x1021, init 0xFFFF)，覆盖 TYPE..PAYLOAD
```

---

## 7. 编码规范与全局不变量

1. **协议一致性**：所有编解码行为以 `docs/PROTOCOL.md` v1.0 为准；大端字节序；金标向量（§6）逐字节通过。
2. **PC 端**：Python 3.10+；类型注解（公共函数必标）；PEP8；依赖仅标准库 + bleak；`requirements.txt` 锁版本。
3. **手机端**：Kotlin；minSdk 26 / targetSdk 34；classic Views；**禁止主线程网络/IO**；单 Activity + 后台线程模型。
4. **线程模型**：双端 Reader 线程 + 线程安全的发送串行化；一切 IO 可取消（stop 幂等）；退出前尽力发 BYE。
5. **错误处理**：禁止裸 `except: pass`；断线必须触发 `on_down(reason)` 传导到 UI/CLI；Decoder 永不抛异常。
6. **注释**：中文或英文均可（UTF-8），标识符一律英文；每个文件头注明模块与所属任务。
7. **交付格式**：AI 输出**完整文件全文**，无省略、无伪代码占位。

---

## 8. 里程碑计划（M0–M6，含验收标准）

> 时间 2026-12-08 → 2027-01-10（与实验二并行推进时按人错峰）。每个里程碑通过全部验收才进入下一个。

| 里程碑 | 内容 | 涉及文件 | 验收标准 |
|---|---|---|---|
| **M0** 12/08–12/11<br>环境与骨架 | 双端环境、Android 空壳工程、环境自检脚本、**设备关卡** | requirements.txt, tools/check_env.py, android/ | ① `adb devices` 显示 device（unauthorized 需先解决）② 空壳 app 装机运行显示 CommLink v0.1 ③ `check_env.py` 全绿：python/bleak/adb/USB/WiFi 连通 ④ 设备关卡确认：Android 真机 + USB 数据线 + 同网可达（否则按 §12 预案改道） |
| **M1** 12/12–12/14<br>协议层 | codec.py + Protocol.kt + 金标/fuzz 工具 | core/codec.py, Protocol.kt, tests/* | ① encode V1–V4 与 PROTOCOL.md §6 逐字节一致（双端）② decode 向量还原字段正确（双端）③ `fuzz_decoder.py`：10⁶ 随机字节 + "垃圾+好帧"拼接用例不崩溃、resync 合理、尾部好帧可解出 ④ 全类型帧编码→解码往返一致（双端各自） |
| **M2** 12/15–12/19<br>WiFi 通道 | 手机 TCP 服务端+Session+UI；PC wifi/session/CLI；联调 | transports/tcp.py wifi.py, session.py, comm_cli.py, TcpWifiTransport.kt, Session.kt | ① 握手 <1s，双端显示对端名 ② 互发 20 条 MSG 无丢失/乱序 ③ 双向各传 1MB 文件 SHA256 一致 ④ `/ping 10` 打印 RTT 均值 ⑤ 一端退出另一端触发 on_down ⑥ 截图：双端聊天+文件完成 |
| **M3** 12/20–12/23<br>USB 通道 | usb.py（adb 自动化+健康检查）；拔插重连；adb forward 反向演示 | transports/usb.py, TcpUsbTransport.kt | ① 建连自动完成 adb reverse 并校验 devices ② 1MB 双向 SHA256 一致（同 M2 指标）③ 拔线→on_down("usb disconnected")，重插→重新 start 成功 ④ adb forward 反向：手机主动连 PC 成功并互发消息 ⑤ 截图 |
| **M4** 12/24–12/28<br>蓝牙通道 | 手机 GATT 外设+权限+前台服务；PC bleak 中心；MTU 分片；停等流控 | transports/ble.py, BleTransport.kt | ① 手机广播 CommLink，bleak 扫描可见 ② 连接打印 MTU（预期 517）③ MSG 双向成功 ④ 10KB 文件 SHA256 一致，停等 ACK 日志可见 ⑤ 关蓝牙→on_down；重开→可重连 ⑥ 截图 |
| **M5** 12/29–1/03<br>集成与基准 | 三模式热切换、bench、异常矩阵、（可选 UDP 发现） | bench.py, MainActivity.kt, comm_cli.py | ① 不重启 app 切换三模式均可用 ② bench：WiFi 1MB×3 / USB 1MB×3 / BLE 100KB×3 吞吐均值 + 各 50 次 RTT 均值 → 对比表填数 ③ 异常矩阵执行：传输中拔线/断 WiFi/关蓝牙均安全回收 ④ （可选）UDP 发现可用 ⑤ 报告数据就位 |
| **M6** 1/04–1/10<br>报告与打包 | demo 剧本、截图清单、实验报告、zip | docs/、reports/ | ① demo 全流程按脚本跑通 ② §11.3 截图全部完成 ③ 一份实验报告 word/pdf + 课程命名规范 zip（组长提交）④ 回归 T1–T4 通过 |

裁剪预案：若时间不足，优先保 M1/M2/M4（WiFi+BLE 两份报告 + 协议）；USB(M3) 可降级为"手动 adb 命令 + 截图"，M5 可选功能全部砍掉。

---

## 9. 测试计划

| 组 | 内容 | 方法 |
|---|---|---|
| T1 金标向量 | V1–V4 双端 encode 逐字节一致 + decode 还原 | run_vectors.py / Kotlin JUnit |
| T2 fuzz | 随机流、垃圾+好帧拼接、截断帧、LEN 谎报 | fuzz_decoder.py（不崩溃 + 重同步 + 尾部帧可解） |
| T3 握手 | 正常/重复 HELLO/未握手先发 MSG（应拒收） | 联调脚本 + 人工用例 |
| T4 文件完整性 | 0B、1B、恰=chunk、chunk+1、1MB、跨通道 | SHA256 双端比对 |
| T5 RTT/吞吐 | `/ping 50`、bench.py ×3 取均值 | bench.py |
| T6 异常矩阵 | 传输中拔 USB/断 WiFi/关蓝牙/杀 app | 人工执行 + on_down 日志核查 |
| T7 回归 | 每里程碑完成重跑 T1–T4 | 脚本 |

---

## 10. AI 协作指南

### 10.1 全局约束卡（每次派任务原样粘贴）

```
[GLOBAL CONSTRAINTS - read first, applies to this and all tasks]
1. PC side: Python 3.10+, stdlib only + bleak for BLE (requirements.txt pins
   bleak>=0.22,<0.26). Type hints on public functions, PEP8, English identifiers.
2. Android side: Kotlin only, minSdk 26, targetSdk 34, classic Views (no
   Compose), single :app module. NEVER do network/IO on the main thread;
   update UI via runOnUiThread/Handler only.
3. The wire protocol authority is docs/PROTOCOL.md v1.0 - paste it in FULL
   with every protocol-related task. Big-endian everywhere. The 4 golden
   vectors in PROTOCOL.md section 6 must match byte-for-byte.
4. No third-party dependencies beyond stdlib + bleak without updating this
   doc first and bumping its version.
5. Every transport must implement an idempotent stop(): close sockets,
   stop GATT server/advertising, remove adb reverse, cancel threads. Best
   effort BYE before teardown.
6. Never swallow errors silently. Transport loss must fire on_down(reason).
   The frame Decoder must NEVER raise - resync per PROTOCOL.md section 8.
7. Comments: Chinese or English (UTF-8). Deliverables: COMPLETE file contents
   (no diffs, no elisions), module name and task id in the header comment.
```

### 10.2 任务卡模板

```
[TASK M<x>-<n>] <任务名>
Goal: <一句话>
Files: <允许创建/修改的文件>
Spec to follow: <本文档章节 / PROTOCOL.md 全文 / §5.x 签名>
Given interfaces: <可调用的既有符号>
Must deliver: <PUBLIC 符号 / 行为>
Acceptance: <引用 §8 对应行>
Deliverable: 完整文件全文 + 自测说明
```

### 10.3 已填好的里程碑任务卡

**M0-1 PC 环境与骨架**
```
[TASK M0-1] PC skeleton + requirements
Goal: pc/ package layout (core/, transports/ with __init__.py), requirements.txt
(bleak>=0.22,<0.26), pc/main.py with argparse: --mode wifi|usb|ble --host --port
--adb, prints "CommLink PC v0.1 mode=<m>" and exits (transports wired as TODO).
Files: pc/**, requirements.txt    Spec: §2.1, §2.3
Acceptance: §8 M0 ①③ 的 PC 部分
```

**M0-2 Android 空壳工程**
```
[TASK M0-2] Android Studio project shell
Goal: Gradle Kotlin project per §2.2 parameters; MainActivity renders mode
radio group (WiFi/USB/BLE, disabled) + text "CommLink v0.1"; manifest with all
permissions of §2.2; empty Transport/Protocol/Session files as stubs.
Files: android/**    Spec: §2.2, android/README.txt
Acceptance: §8 M0 ②；手机安装运行无崩溃
```

**M0-3 环境自检**
```
[TASK M0-3] tools/check_env.py
Goal: checks python>=3.10, bleak import, adb.exe at tools/adb.exe, `adb devices`
state (device/unauthorized/offline/none with Chinese hints), WiFi reachability
(ping --host arg), USB reverse dry-run (adb reverse --list). Exit code = #failures.
Files: tools/check_env.py    Spec: §2, §4.2
Acceptance: §8 M0 ③；输出全部 PASS（设备就绪时）
```

**M1-1 PC 协议层**
```
[TASK M1-1] core/codec.py + tests/gen_golden.py + tests/golden_vectors.txt
Goal: implement encode_frame/Decoder per PROTOCOL.md (pasted in full). Decoder
state machine per §8 of the protocol, never raises. gen_golden.py prints the 4
vectors; golden_vectors.txt contains them (must equal PROTOCOL.md §6).
Files: pc/core/codec.py, tests/gen_golden.py, tests/golden_vectors.txt
Spec: PROTOCOL.md 全文, §5.1 codec 部分
Acceptance: §8 M1 ①④
```

**M1-2 手机协议层**
```
[TASK M1-2] android Protocol.kt + JUnit tests
Goal: mirror codec.py in Kotlin (big-endian via ByteBuffer or manual). Unit
test asserts encode of the 4 golden inputs equals the PROTOCOL.md §6 hex
strings, and decode restores fields.
Files: android/app/src/main/java/com/grouplab/commlink/Protocol.kt + test/
Spec: PROTOCOL.md 全文, §5.2 Protocol 部分
Acceptance: §8 M1 ①②（Kotlin 侧）
```

**M1-3 fuzz 与跨语言比对**
```
[TASK M1-3] tests/fuzz_decoder.py + tests/run_vectors.py
Goal: fuzz feeds 1e6 random bytes, garbage+valid-frame concatenations,
truncated frames, lying LEN - Decoder must not raise, resync_count sane, and
a trailing valid frame must still decode. run_vectors.py compares pc codec
output against golden_vectors.txt.
Files: tests/fuzz_decoder.py, tests/run_vectors.py
Spec: PROTOCOL.md §8, §9(测试计划 T2)
Acceptance: §8 M1 ③
```

**M2-1 手机端 WiFi 全功能**
```
[TASK M2-1] TcpWifiTransport.kt + Session.kt + MainActivity UI
Goal: ServerSocket :9000 worker threads; Session per §5.2 (HELLO/MSG/FILE/
PING/STAT/BYE); UI: mode radio (WiFi enabled), START/STOP, status line with
local IP:9000, RecyclerView chat log, text input + SEND, FILE button (SAF),
received files saved to getExternalFilesDir(null)/received/.
Files: android/** (transport/TcpWifiTransport.kt, Session.kt, MainActivity.kt)
Spec: §4.1, §5.2, PROTOCOL.md 全文, §2.3(手机侧行为)
Acceptance: §8 M2 ①②③⑤⑥ 的手机侧行为
```

**M2-2 PC 端 WiFi 全功能**
```
[TASK M2-2] core/transport.py + core/session.py + core/fileio.py +
transports/tcp.py + transports/wifi.py + pc/comm_cli.py
Goal: implement §5.1 exactly. wifi.start(): connect host:9000 (timeout 5s).
CLI REPL commands per §2.3. Session drives HELLO handshake on start, BYE on
/quit; fileio streams chunks per PROTOCOL.md §4.2 with SHA256 verify.
Files: pc/core/**, pc/transports/tcp.py, pc/transports/wifi.py, pc/comm_cli.py
Spec: §4.1, §5.1, PROTOCOL.md 全文
Acceptance: §8 M2 ①-⑤ 的 PC 侧 + 双端联调
```

**M2-3 WiFi 联调验收**
```
[TASK M2-3] Integration test run (human executes, AI prepares checklist)
Goal: execute T3/T4/T5 over WiFi: 20 MSG both ways, 1MB file both ways,
/ping 10; record results and screenshots into docs/wifi_testlog.md.
Acceptance: §8 M2 全部勾选
```

**M3-1 / M3-2 USB**
```
[TASK M3-1] transports/usb.py
Goal: build connection per §4.2 (start-server, devices parse with status
check, reverse, connect 127.0.0.1:9000; reverse --remove on stop; 5s
health-check thread firing on_down).  --listen variant: PC binds 9000 and
prints "adb forward tcp:9000 tcp:9000" for the phone to dial in.
Files: pc/transports/usb.py    Spec: §4.2, §5.1
Acceptance: §8 M3 ①③④
[TASK M3-2] USB integration run: full M2 workload over USB + unplug/replug
cycle + reverse-direction demo; log to docs/usb_testlog.md.
Acceptance: §8 M3 全部
```

**M4-1 / M4-2 / M4-3 蓝牙**
```
[TASK M4-1] android transport/BleTransport.kt
Goal: GattServer with Service/RX/TX chars (UUIDs per PROTOCOL.md §7), RX
PROPERTY_WRITE|WRITE_NO_RESPONSE, TX PROPERTY_NOTIFY + 2902 CCCD; connectable
advertising name "CommLink"; requestMtu(517) via connected central, track
onMtuChanged; slice outgoing bytes to mtu-3; foreground service keepalive.
Runtime permission flow for API31+ (BLUETOOTH_ADVERTISE/CONNECT/SCAN).
Files: android/**/transport/BleTransport.kt (+ manifest/service tweaks)
Spec: §4.3, §5.2, PROTOCOL.md §7
Acceptance: §8 M4 ①⑥ 手机侧
[TASK M4-2] pc/transports/ble.py
Goal: asyncio+bleak: scan by name prefix/service UUID, connect, log
client.mtu_size, start_notify(TX) -> on_recv, send_bytes sliced to mtu-3
(write_gatt_char response=False), clean disconnect on stop.
Files: pc/transports/ble.py    Spec: §4.3, §5.1, PROTOCOL.md §7
Acceptance: §8 M4 ②③④⑤ PC 侧
[TASK M4-3] BLE integration run: MSG both ways, 10KB file SHA256, stop-and-
wait ACK log, bluetooth off/on cycle; log to docs/ble_testlog.md.
Acceptance: §8 M4 全部
```

**M5-1 / M5-2 集成与基准**
```
[TASK M5-1] tests/bench.py
Goal: per channel (wifi/usb/ble via subprocess-free CLI driving): throughput
on 1MB(wifi/usb)/100KB(ble) x3 runs -> MB/s mean; RTT 50 pings -> mean/median;
emit markdown comparison table to docs/bench_report.md (frame: §4.0).
Files: tests/bench.py    Spec: §4.0, §9 T5
Acceptance: §8 M5 ②⑤
[TASK M5-2] mode hot-switch + exception matrix
Goal: PC CLI /mode switch (teardown old transport, start new, re-handshake);
phone UI switching without restart; execute T6 matrix, record outcomes in
docs/exception_matrix.md. Optional: UDP discovery per PROTOCOL.md §9.
Acceptance: §8 M5 ①③④
```

**M6-1 报告素材与打包**
```
[TASK M6-1] demo script + report material + packaging
Goal: scripted demo runbook (order of commands per channel); complete
§11.3 screenshot list; draft the single combined report per §11.2 (shared
protocol chapter + three channel subsections + comparison chapter);
zip naming per course rules (组长提交).
Acceptance: §8 M6 全部
```

### 10.4 红旗清单（审阅 AI 产出时逐条检查）

- [ ] Android 主线程做网络/IO（NetworkOnMainThreadException 隐患）
- [ ] 把一次 `recv()/read()` 的返回当"一帧"解析（**黏包**）——必须经 Decoder 缓冲
- [ ] CRC 多项式/初值/覆盖范围/字节序与 PROTOCOL.md 不符
- [ ] `struct.pack('<H')` 小端打包（应为大端 `>H`）
- [ ] bleak 调用漏 async/await，或跨线程直接碰 event loop
- [ ] BLE 忘记按 MTU−3 分片（MTU=23 时帧发不出去）
- [ ] adb reverse/devices 返回码未检查；stop 未 `--remove`
- [ ] 0 字节文件 / 最后一块 / file_seq 乱序与重复未处理
- [ ] Android 12+ 运行时权限漏申请导致广播静默失败
- [ ] 裸 `except: pass`；Decoder 抛异常
- [ ] 输出含省略号/伪代码而非完整文件

### 10.5 验收流程

1. 代码可编译/可运行（PC: 冒烟命令；Android: Studio 构建装机）。
2. 执行该里程碑 transcript/脚本（§8、§9）。
3. 验收断言逐条打勾；任何一条不符 → 回炉，不带病进入下一里程碑。
4. 通过后快照存档（手动复制 `snapshots/m<x>_ok/`）。

---

## 11. 分工建议与实验报告映射

### 11.1 三人分工（组长 = 提交人，可兼任一个角色）

| 组员 | 开发范围 | 报告分工（一份综合报告内） |
|---|---|---|
| A | PC 端全部（core + 3 transports + CLI + bench） | "关键算法—WiFi 小节" + 对比章实测数据 |
| B | Android 端全部（三 transport + UI + Session） | "关键算法—蓝牙 BLE 小节" |
| C | 协议工具链、测试、环境脚本、文档 | "关键算法—USB 小节" + 全文统稿 |
| 组长 | 集成验收、打包提交 | 封面信息、摘要、定稿 |

### 11.2 报告章节 → 内容映射（一份综合报告）

| 报告章节 | 内容来源 |
|---|---|
| 封面 | 姓名、行政班级、学号、主要贡献、组长联系方式（课程要求） |
| 需求分析 | §1.2 对照表 + 三通道场景（WiFi=移动办公 / USB=无网环境 / BLE=低功耗近场） |
| 设计流程 | §8 里程碑 M0–M6 |
| 整体框架 | §3 分层图 + 通道适配器模式 + §2.1 目录结构 |
| 关键算法和代码 — 协议层（公共） | PROTOCOL.md：成帧 + CRC + 失步重同步 + 金标向量互验 |
| 关键算法和代码 — WiFi 小节 | §4.1 + TCP C/S 与吞吐实测 |
| 关键算法和代码 — USB 小节 | §4.2 + ADB 隧道原理链路与设备管理 |
| 关键算法和代码 — 蓝牙小节 | §4.3 + GATT 模型 + MTU 分片 + 停等流控 |
| 测试与对比 | §9 测试计划 + 三通道对比表（§4.0 填入 bench 实测数） |
| 总结优缺点 | 三通道对比结论 + 各通道坑点实录 + §12 已知限制 |
| 截图 | §11.3 |
| 参考文献 | §13（在正文对应位置引用） |

### 11.3 截图清单（M6 产出，报告直接引用）

1. WiFi：双端聊天界面 + 1MB 文件完成 + `/ping` RTT 输出
2. USB：`adb devices`/`adb reverse` 输出 + 双端聊天 + 1MB 传输完成 + 反向（forward）演示
3. BLE：app 广播界面 + bleak 扫描列表 + MTU 日志 + 10KB 文件完成 + 停等 ACK 日志
4. 三通道 bench 对比表输出（docs/bench_report.md）
5. 手机与 PC 同屏"合影"（证明双端为自研应用）

---

## 12. 风险与预案

| 风险 | 预案 |
|---|---|
| 组内无 Android 真机（只有 iPhone） | WiFi：PC/手机端换 Swift/iOS 实现；USB：改 pymobiledevice3(usbmuxd)；BLE：CoreBluetooth 外设。工期 +1 周，需改版本文档 |
| 校园网 AP 隔离导致 WiFi 不通 | 一律用手机热点 |
| PC 蓝牙栈与 bleak 兼容差 | 优先 Windows 自带适配器；备选 USB 蓝牙 dongle（BT 5.0+） |
| Android 后台被杀断链 | 前台服务 + 通知（M4 预置），传输中锁屏演示前先充电模式 |
| adb unauthorized | check_env 给中文指引：手机端"允许 USB 调试" |
| MTU 协商回落到 23 | 分片规则已兼容（min(MTU−3)≥20），吞吐下降属预期，报告如实记录 |
| 时间不足 | 见 §8 裁剪预案 |

---

## 13. 参考文献（报告用）

1. Bluetooth SIG. *Core Specification v5.3*（ATT/GATT/MTU/广播机制）
2. Google. *Android Developers: Bluetooth LE / BluetoothGattServer / Runtime Permissions*. developer.android.com
3. Google. *Android Developers: Android Debug Bridge (adb)*. developer.android.com（reverse/forward/协议背景）
4. Henrik Blidh. *bleak documentation*（BLE client library）
5. W. Richard Stevens. *TCP/IP 详解 卷 1*（TCP 可靠字节流与成帧背景）
6. 郭霖. *第一行代码 Android*. 人民邮电出版社（Android 基础）
7. USB Implementers Forum. *Universal Serial Bus 2.0 Specification*（bulk 传输背景）

---

## 附：当前状态

- [x] 架构设计与本文档 v1.0（含 PROTOCOL.md v1.0 + 金标向量）
- [ ] M0 环境与骨架（含设备关卡确认）
- [ ] M1 协议层（金标向量互验）
- [ ] M2 WiFi 通道 → 报告"WiFi 小节"素材
- [ ] M3 USB 通道 → 报告"USB 小节"素材
- [ ] M4 BLE 通道 → 报告"蓝牙小节"素材
- [ ] M5 集成与三通道基准
- [ ] M6 实验报告与打包
