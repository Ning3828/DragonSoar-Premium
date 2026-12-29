# DragonSoar-Premium

**七大协议嵌入式通信调试（含免驱 USB-HID）· 跨协议数据转发 · JustFloat / FFT-CZT / Z域极点图 / 李萨如图 · 分布拟合 · PIDF 整定 · 滤波器设计 · 卡尔曼滤波 · 串口 ISP 烧录**

![Platform](https://img.shields.io/badge/Platform-Windows%2032--bit-0078D4?style=flat-square&logo=windows) ![Architecture](https://img.shields.io/badge/Core-Native%20C%2B%2B%20%2F%20Qt-3EB575?style=flat-square&logo=qt) ![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External%20Tools-6C5CE7?style=flat-square) ![DPI](https://img.shields.io/badge/UI-High%20DPI%20Adaptive-F39C12?style=flat-square)

[官方主页](https://ning3828.github.io/DragonSoar-Premium/) · [在线用户手册](https://ning3828.github.io/DragonSoar-Premium/manual.html) · [历史版本 (Gitee)](https://gitee.com/dark_zheng_xuan_huang/serial-tools-pro)

---

**DragonSoar-Premium** 是一款面向嵌入式研发、硬件测试、传感器标定与工业协议联调的轻量级桌面综合调试套件。软件基于原生 C++ / Qt 构建，免安装、零外部命令行工具依赖，原生兼容 Windows 10 / 11（32 位与 64 位）及高分屏 DPI 自适应。

## 核心功能

| 模块 | 功能说明 |
| :--- | :--- |
| **七大协议通信** | **Serial**（独立子线程、热插拔自动扫描、自定义波特率、RTS/DTR 控制、可选换行断帧、Hex 自动旁路与 500 ms 首包最大等待保护）· **MQTT**（原生支持 3.1/3.1.1/5.0、QoS 0/1/2、保活与断线重连自动恢复订阅）· **NETWORK**（TCP/UDP Client & Server，多客户端定向发送与一键群发）· **Modbus**（RTU/TCP 自动组包解析 + 独立客户端/服务端工具，`Ctrl+M` 切换，支持 0~8191 地址空间）· **HTTP / HTTPS**（GET/POST/PUT/HEAD/DELETE，内置 32 位 TLS）· **CAN / CAN FD**（29 位扩展帧、BRS、ID 过滤，无硬件支持 `virtualcan` 环回）· **USB-HID**（原生 Win32 免驱双线程异步 I/O，支持 `VID:PID` 筛选、只读回退、Interrupt/Control/Feature 及 Report ID 自动处理） |
| **跨协议数据转发与同屏监控** | 在七大通道间可视化建立单向、一对多广播或双向配对路由（独立非模态窗口后台运行，重启默认关闭总开关防误发硬件）；支持文本/Hex 过滤、Raw/Hex 文本转换、自定义帧头帧尾、**CAN 8B/64B 自动分片**、**Modbus RTU ↔ TCP 互转**、速率限流与 350 ms 闭环回声抑制；所有已打开通道收包实时同屏显示（后台通道青绿标题并标注 `[模块名]`），左下角累计全通道字节并支持悬停查看各通道独立明细 |
| **波形、频谱与极点分析** | 兼容 `FireWater`、`RawData` 与 **JustFloat（64 路）** 高速浮点流（单曲线缓存 `100,000` 点），支持 **时域 PLOT/STEM**、**6 窗 FFT（至 `65536` 点）**、**CZT 窄带细化**、**Z域 AR(p) 极点图**及 **X-Y 李萨如图**（`dr -lissajous` 解锁，支持余辉渐隐与同频相位差估算）；支持本地 `CSV / TXT` 导入（`200,000` 点，自动反推采样率 `Fs`）及 PNG / CSV 导出 |
| **统计分布拟合** | 内置正态、对数正态、威布尔、伽马、指数、瑞利、均匀、GPD、KDE 平滑等 9 种概率模型与 6 种统计视图（PDF / CDF / 分位数 / 概率图 / 生存函数 / 累计风险），支持后台实时采集、上下限野值剔除重拟合与定点数值评估 |
| **PIDF 仿真与整定** | 内置位置式 PIDF（积分抗饱和 + 一阶低通不完全微分 `Tf`）与 FOPDT 对象仿真，提供 4 种闭式一键参考整定（IMC-PID / IMC-PI / Cohen-Coon / Z-N）、负载阶跃扰动与固定种子白噪声抑噪对比、6 项响应指标、5 种协议在线下发与图像/CSV 导出 |
| **数字滤波器设计** | 对标 MATLAB Filter Designer，支持 14 种响应类型、IIR（Butterworth / Chebyshev I & II / Elliptic + 峰值/陷波，SOS 级联）与 FIR（等波纹 / 最小二乘 / 7 种窗函数），提供 9 种分析视图（含双 Y 轴幅相、解析群延迟、零极点与 FFT 滤波前后双子图对比）、标准 C / STM32 CMSIS-DSP 代码生成及 4 种格式下发 |
| **卡尔曼助手** | 支持 1D 标量与 2D 位置-速度（CV）双模型仿真、5 套典型工况预设、对数刻度 Q/R 滑块、3σ 野值门控、文本 / **JustFloat（64 路）** 实时流在线调参（`2,000` 点即时重算）、6 项指标卡、零依赖 C99 代码生成、4 种格式下发及内置公式指南 |
| **多芯片串口 ISP 烧录** | 零外部下载器依赖，原生内置 **STM32 (AN3155) / 8051 / NXP** 串口烧录协议，支持 `.hex / .bin` 固件解析、芯片信息探测与 DTR/RTS 自动复位握手 |
| **效率与硬件扩展工具** | 5 栏主菜单结构 · 数据显示区正则搜索（`Ctrl+F`）· 支持 `Tab` 补全的 `dr -` 命令解析器 · 贴片丝印/色环电阻计算器、位移线性度校验、精密电阻组合、二维码高清重绘（独立顶层窗口并行运行）· `100` 条快捷发送队列 · 最大 `20 MB` 管道流控文件传输 · 规则化模拟设备应答 · 酷黑/炫白/浅蓝三套主题、工业日志高亮与点击水滴特效 |

---

## 快速上手与目录说明

- **绿色免安装**：下载压缩包解压至任意目录即可运行，内置单实例防多开机制，再次双击自动唤起已有主窗口。
- **统一 `data/` 数据目录**：程序配置（`data/DragonSoar-Premium.ini`）、模拟设备规则（`data/ImitateDevice.json`）、转发规则（`data/BridgeRules.json`）、授权文件（`data/license.lic`）与工具日志（`data/logs/`）均统一存放在程序同级 `data/` 目录下（规则与日志按需生成，兼容自动迁移旧版根目录文件）。
- **常用快捷键**：`Ctrl+Enter` 发送、`Alt+Enter` 执行内置命令、`Tab` 命令补全、`Ctrl+F` 日志查找、`Ctrl+S` 保存日志、`Ctrl+O` 打开文件、`Ctrl+L` 加载固件、`T` 窗口置顶、`Shift+W / B / L` 切换主题、`Shift+M` 打开手册、`Ctrl+M` 切换独立 Modbus 主/从机。

---

## 本地授权与状态说明

本软件采用纯本地离线机器码授权（无需联网），支持 **V3 按功能模块化授权**，并保留过渡期旧版 **V2 兼容**：

| 标题栏状态胶囊 | 颜色 | 状态说明 |
| :--- | :--- | :--- |
| `★ 超级管理员 · 永久`（或 `· 至 YYYY-MM-DD`） | 紫色 | V3 超级管理员授权有效，支持永久有效；已开通的命令扩展工具（线性度校验 / 精密电阻组合 / 二维码重绘 / X-Y 李萨如图）免敲 `dr -` 命令直接开放 |
| `已授权 · 至 YYYY-MM-DD` | 绿色 | 正式 V3 或旧版 V2 授权有效且剩余超过 7 天 |
| `已授权 · 至 YYYY-MM-DD` | 琥珀色 | 正式授权有效但剩余 ≤ 7 天（临期提醒） |
| `试用中 · 剩余 Xs` | 琥珀色 | 未检测到正式授权，处于 **3 分钟（180 秒）** 试用倒计时（开放常规功能，命令扩展需 `dr -` 解锁） |
| `未授权 · 已锁定` | 红色 | 未授权、试用结束、已到期、旧版 V2 已过停用日或授权无效，业务面板置灰锁定 |

- **按功能动态显隐**：持有有效 V3 正式授权时，软件按已开通功能（通信通道 / 通信增强 / 分析工作台 / 硬件工具）动态展示对应页签、按钮、转发通道、工具菜单与命令，未开通项自动隐藏；可在【授权管理】中查看当前已开通功能清单，导入新授权后无需重启即时生效。
- **旧版 V2 兼容与停用**：新版软件在 **`2027-01-31`** 及之前兼容有效旧版 V2 授权，自 **`2027-02-01`** 起自动停用并提示换取新版 V3 授权；旧版软件无法识别 V3 授权文件，未升级设备请暂继续使用 V2 授权。
- **激活方式**：点击顶部标题栏授权状态胶囊（或菜单【帮助(Y) → 授权管理】）复制机器码，加群获取 `license.lic` 后点击【导入授权】即可（默认保存至 `data/license.lic`，兼容放置于程序同级目录或 `data/` 内两级子目录；误导入无效文件会自动保留原有有效授权）。

> [!TIP]
> **编码与会话提示**：默认文本编码为 **GBK**，若下位机输出中文乱码，在左侧「功能选项」中一键切换为 `UTF-8` 即可。普通授权模式下 `dr -lissajous` 解锁的李萨如图仅当次会话有效，重启后自动恢复隐藏；【数据转发】与【定时发送】总开关每次启动默认关闭以防误发硬件。

> [!IMPORTANT]
> **试用与锁定说明**：首次运行未检测到 `license.lic` 时自动进入 **3 分钟（180 秒）试用**，超时及再次打开后将锁定业务操作区，仅保留【数据显示】区可读以及【授权管理】、【用户手册】、【检查更新】、【关于】与【退出】可用。

---

<details>
<summary><b>交流群与文档链接（点击展开）</b></summary>
<br>

- **QQ 交流群**：`453705020`
- **官方主页**：[DragonSoar-Premium](https://ning3828.github.io/DragonSoar-Premium/)
- **在线手册**：[DragonSoar-Premium 用户手册](https://ning3828.github.io/DragonSoar-Premium/manual.html)

</details>
