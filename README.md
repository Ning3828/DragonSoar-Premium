# DragonSoar-Premium

**嵌入式多协议通信与信号分析综合调试套件**

*七大原生通信通道（含免驱 USB-HID） · 跨协议数据转发 · JustFloat / FFT-CZT / Z域极点图 / 李萨如图 · 分布拟合 · PIDF 整定 · 数字滤波器设计 · 卡尔曼滤波 · 串口 ISP 烧录*

![Platform](https://img.shields.io/badge/Platform-Windows%2032--bit%20%2F%2064--bit-0078D4?style=flat-square&logo=windows) ![Core](https://img.shields.io/badge/Core-Native%20C%2B%2B%20%2F%20Qt%205.14-3EB575?style=flat-square&logo=qt) ![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External%20Tools-6C5CE7?style=flat-square) ![UI](https://img.shields.io/badge/UI-High%20DPI%20Adaptive-F39C12?style=flat-square)

[官方主页](https://ning3828.github.io/DragonSoar-Premium/) · [在线用户手册](https://ning3828.github.io/DragonSoar-Premium/manual.html) · [下载最新版](https://github.com/Ning3828/DragonSoar-Premium/releases/latest) · [历史版本 (Gitee)](https://gitee.com/dark_zheng_xuan_huang/serial-tools-pro)

---

## 项目简介

**DragonSoar-Premium** 是一款面向嵌入式研发、硬件测试、传感器标定与工业协议联调的桌面级综合调试套件。软件基于原生 **C++ / Qt（MinGW 32-bit）** 构建，采用模块化 `.pri` 架构与无边框高分屏自适应界面，零外部命令行工具依赖，解压即可运行。

在一个轻量级客户端内，集成七大独立通信通道、跨协议数据转发引擎、五大专业信号分析与算法设计工作台、多芯片串口 ISP 烧录以及多款硬件辅助工程工具，满足从底层报文收发到上层算法建模与参数下发的全链路调试需求。

## 核心功能

### 1. 七大原生通信通道与跨协议数据转发

| 模块 | 核心特性 |
| :--- | :--- |
| **串行端口 (Serial)** | 独立后台线程收发、热插拔自动枚举、自定义波特率、RTS/DTR 控制、可选换行优先断帧（Hex 接收自动旁路）、`0 ~ 5000 ms` 超时断帧与 `500 ms` 首包最大等待保护 |
| **MQTT** | 原生内置协议栈，支持 `MQTT 3.1 / 3.1.1 / 5.0`、`QoS 0/1/2` 握手、KeepAlive 心跳、断线重连自动恢复订阅及 `RETAIN` 保留消息 |
| **NETWORK (TCP/UDP)** | 支持 `TCP/UDP Client & Server` 四种模式，自动枚举本机 IPv4 网卡，服务端支持多客户端定向发送与一键群发 |
| **Modbus & Modbus Tools** | 主界面支持 RTU/TCP 自动组包、CRC-16 校验与 `[Modbus解析]` 摘要；独立 `Modbus Tools` 窗口支持 `Ctrl+M` 主/从机快速切换及 `0 ~ 8191` 地址空间模拟 |
| **HTTP / HTTPS** | 支持 `GET / POST / PUT / HEAD / DELETE`，自动推导 JSON/表单 `Content-Type`，内置 32 位 OpenSSL TLS 支持与耗时统计 |
| **CAN / CAN FD** | 支持 11/29 位帧 ID、CAN FD 速率切换（BRS）、ID 过滤与合法 DLC 校验；无硬件时支持 `virtualcan` 本地环回自测 |
| **USB-HID（免驱）** | 基于 Windows 原生 `hid.lib` / `setupapi.lib` 双线程异步 I/O，零第三方驱动依赖；支持 `VID:PID` 筛选、隐藏系统键鼠、纯输入只读回退、`Interrupt / Control / Feature` 传输与 `Report ID` 自动处理 |
| **跨协议数据转发 (Bridge)** | 七大通道任意路由（单向 / 广播 / 双向配对），独立非模态窗口后台静默运行；支持文本/Hex 过滤、Raw/Hex 文本转换、CAN 8B/64B 自动分片、Modbus RTU↔TCP 互转、速率限流与 `350 ms` 闭环回声抑制；支持全通道同屏实时显示与左下角悬停分通道统计 |

### 2. 五大信号分析与算法设计工作台

* **曲线显示与频谱 / 极点分析**：兼容 `FireWater`、`RawData` 与 `JustFloat`（64 路高速二进制浮点流，单通道缓存 `100,000` 点），支持 `200,000` 点 CSV/TXT 导入（自动反推采样率 `Fs`）；内置时域 `PLOT/STEM`、6 窗 FFT（最高 `65536` 点）、**CZT 窄带细化**、**Z域 AR(p) 极点图**及按需命令解锁的 **X-Y 李萨如图**（`dr -lissajous`，含余辉渐隐与同频相位差 Δφ 估算）。
* **统计分布拟合器**：内置正态、对数正态、威布尔、伽马、指数、瑞利、均匀、广义帕累托（GPD）与平滑 KDE 共 9 种概率分布模型及 6 种统计视图（PDF / CDF / 分位数 / 概率图 / 生存函数 / 累计风险），支持上下限异常值剔除重拟合与定点概率评估。
* **PIDF 仿真与一键整定**：内置位置式 PIDF（带积分抗饱和与一阶低通不完全微分 `Tf`）与 FOPDT 被控对象仿真；提供 `IMC-PID / IMC-PI / Cohen-Coon / Z-N` 四种闭式一键参考整定、负载阶跃扰动与固定种子白噪声验证、6 项响应指标计算及 5 种协议在线下发。
* **FIR / IIR 数字滤波器设计**：对标 MATLAB Filter Designer，支持 14 种响应类型、IIR（Butterworth / Chebyshev I & II / Elliptic + 峰值/陷波，SOS 二阶节级联）与 FIR（等波纹 Remez / 最小二乘 firls / 7 种窗函数），提供 9 种专业分析视图（含双 Y 轴幅相、解析群延迟、零极点图及 FFT 滤波前后对比）、标准 C / STM32 CMSIS-DSP 代码生成与系数下发。
* **卡尔曼助手**：支持 `1D 标量 KF` 与 `2D 位置-速度 (CV)`（Joseph 数值稳定更新）双模型、5 套工况预设、对数刻度 Q/R 滑块、`3σ` 野值门控、文本与 `JustFloat` 64 路实时流在线调参（`2,000` 点）、零依赖 C99 代码生成、4 种格式下发及内置公式实战指南。

### 3. 串口 ISP 烧录与工程效率工具

* **内置多芯片串口 ISP**：无外部工具依赖，原生支持 **STM32 (AN3155) / 8051 / NXP** 串口烧录，支持 `.hex / .bin` 解析、芯片信息探测与 DTR/RTS 自动复位握手。
* **高效收发与日志检索**：5 栏主菜单结构（`系统 / 视图 / 调试 / 工具 / 帮助`）、数据显示区正则搜索（`Ctrl+F`）、工业日志语法高亮、100 条快捷队列发送（支持单发/顺序/循环）、最大 `20 MB` 管道流控文件传输及 `data/ImitateDevice.json` 规则化自动应答。
* **独立硬件工程小工具**：内置贴片丝印/色环电阻计算器，以及通过 `dr -` 命令（支持 `Tab` 补全）按需解锁的位移传感器线性度校验、0.1% 精密电阻组合计算器与 1200 DPI Data Matrix 二维码高清重绘工具。

## 目录结构与数据管理

为保持程序根目录整洁，软件所有运行时配置文件、规则与工具日志均统一归拢至程序同级 `data/` 目录（首次升级启动时自动迁移旧版根目录配置文件，规则与日志按需生成）：

```text
DragonSoar-Premium/
├── DragonSoar-Premium.exe       # 主程序
├── data/                        # 运行数据统一目录（自动创建）
│   ├── DragonSoar-Premium.ini   # 主界面、主题与各通信模块配置
│   ├── ImitateDevice.json       # 模拟设备应答规则（首次保存时创建）
│   ├── BridgeRules.json         # 跨协议数据转发规则（首次保存时创建）
│   ├── license.lic              # 正式授权文件默认保存位置
│   └── logs/                    # 扩展工具自动保存日志（按需创建）
│       ├── sensor_log.txt       # 位移传感器线性度校验日志
│       └── resistor_log.json    # 精密电阻组合计算记录
└── (*.dll / Qt 运行库)
```

## 快速上手与本地授权

1. **下载运行**：前往 [GitHub Releases](https://github.com/Ning3828/DragonSoar-Premium/releases/latest) 下载最新压缩包，解压至任意目录即可直接运行（免安装，默认编码为 `GBK`，可在左侧「功能选项」中随时切换 `UTF-8`）。
2. **试用与激活**：
   * 首次运行未检测到 `license.lic` 时进入一次性 **60 秒试用模式**；试用到期后将锁定业务菜单、分析页签与通信面板，保留数据显示区可读及授权管理/用户手册/关于可用。
   * 点击标题栏右侧**授权状态胶囊**（或菜单 `帮助(Y) → 授权管理`）复制 32 位本机机器码，加入下方交流群联系获取正式 `license.lic` 并导入即可解锁。
   * 授权文件默认保存于 `data/license.lic`，校验时自动兼容查找 `data/license.lic`、程序同级目录以及 `data/` 内两级子目录。
3. **查阅完整文档**：详细操作流程、公式说明与常见问题排查请阅读 [在线用户手册](https://ning3828.github.io/DragonSoar-Premium/manual.html)，或在软件内按 `Shift + M` 打开内置手册。

## 常用快捷键与内置命令

| 快捷键 / 命令 | 功能说明 |
| :--- | :--- |
| `Ctrl + Enter` | 发送 / 发布 / 请求数据编辑区内容 |
| `Alt + Enter` | 执行 `dr -指令` 内置命令，或编辑区含 `clear` 时清空收发数据与缓存 |
| `Tab` | 在数据编辑区输入命令前缀时触发自动补全与多候选循环切换 |
| `Ctrl + F` | 呼出或聚焦数据显示区搜索栏（支持区分大小写与正则表达式） |
| `Ctrl + S` / `Ctrl + O` / `Ctrl + L` | 保存日志 / 打开文件 / 加载固件（`.hex / .bin`） |
| `T` / `Shift + W / B / L` | 窗口置顶切换 / 切换炫白、酷黑、浅蓝三套主题 |
| `Shift + M` / `Shift + U` / `Shift + A` | 打开内置用户手册 / 检查更新 / 查看版本与编译信息 |
| `Ctrl + M` | 在独立 `Modbus Tools` 窗口内快速切换客户端 / 服务端 |
| `dr -help` | 查看全部可用公开命令（含 `dr -web`、`dr -lissajous`、`dr -linearity`、`dr -resistor`、`dr -dmqr`） |

## 技术栈与架构

* **开发框架**：C++14 / Qt 5.14.2（MinGW 32-bit，原生兼容 Windows 10 / 11 32 位与 64 位）
* **模块划分**：采用零侵入 `.pri` 分层架构，解耦核心抽象（`core/`）、通用控件（`widgets/`）、应用基础（`framework/`：无边框、主题缓存、授权、更新器）、七大通信协议与桥接（`protocols/`）、五大信号工作台与工程小工具（`tools/`）及主窗口（`mainwindow/`）。

## 交流反馈与声明

* **QQ 交流群**：`453705020`（问题反馈、功能建议、授权获取与版本更新通知）
* **使用声明**：本软件为免费学习交流与研发自用调试工具，严禁用于非法用途、商业售卖或收费再分发。本地离线授权机制仅用于防滥用与风险管控而非收费。涉及串口 ISP 擦写、设备总线控制及参数在线下发前，请做好数据备份与安全隔离。
* **致谢**：感谢 **@Yu** 在早期 Demo 方案上的建议，以及 **@星辰大海** 在架构设计与体系结构方面的指导与帮助。
