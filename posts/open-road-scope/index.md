---
title: "OpenRoadScope — 开源的跨平台行车数据可视化软件"
date: "2026-08-20T03:20:00+08:00"
draft: false
tags: ["OBD", "ELM327", "Electron", "Vue", "Python", "开源项目", "车载诊断"]
categories: ["技术笔记"]
summary: "OpenRoadScope 是一个基于 OBD-II（ELM327）的开源跨平台行车数据可视化软件，包含 Python sidecar 采集、Electron 主进程托管和 Vue 3 自定义仪表盘，支持故障诊断、中英文、深浅主题与多平台发行。"
---

[OpenRoadScope](https://github.com/K-Blaaaack/open-road-scope)（GPL-2.0）是我写的一个开源跨平台行车数据可视化软件，走 OBD-II（ELM327）实时读车上的传感器数据，用卡片拼成自定义仪表盘显示，顺带也能做故障诊断。

写这东西纯属闲着没事、心血来潮。有阵子想看看自己车子的真实工况数据，翻了一圈市面上的 OBD 软件，要么得花钱买，要么界面丑得看不下去，干脆自己动手搓一个。一开始真以为写个串口小工具就完事了，结果越写越上头，慢慢加上了桌面端、安卓端、多平台打包和自动化发布，长成了现在这一整套工程。

## OBD-II 与 ELM327 背景

OBD-II（On-Board Diagnostics II）是从 1996 年起在汽车上强制装配的车载诊断标准，车上留一个统一的诊断座，车辆状态都能从这儿读出来。外面卖的 USB、蓝牙、RJ45 诊断适配器大多用 ELM327 芯片，这芯片把 OBD 协议栈包成了一堆简单的 ASCII 命令，比如发 `010C` 就能读转速，随便什么设备接上串口都能跟它通信。门槛低到这份上，我才能自己动手写行车数据软件。

数据采集这块我直接建立在 [python-OBD](https://github.com/brendan-w/python-OBD) 之上，单独拆出来跑一个独立的 Python sidecar 进程。

## 功能一览

| 功能 | 说明 |
|---|---|
| 实时数据 | 车速、转速、水温、油耗等 16 种 PID（OBD 模式 01），500ms 订阅推送 |
| 自定义仪表盘 | 卡片化布局（折线图 / 柱状图 / 数值），编辑模式下随便拖拽、缩放，支持预设与导入导出 |
| 故障诊断 | 读 / 清故障码（DTC）、读 VIN（清故障码是个实验性开关，点了还要二次确认） |
| 连接方式 | USB 串口 / 蓝牙串口 / 网络（RJ45 OBD 串口） |
| 多语言 | 简体中文 / English，文案全量走 vue-i18n |
| 主题 | 深色 / 浅色切换（图标跟着一起变） |
| 模拟模式 | 没实车的时候用内置驾驶仿真，照样能开发和演示 |
| 安全引导 | 第一次用有引导加行车安全警告（可以勾选不再显示） |
| 开发者模式 | 连续点图标开启，解锁模拟模式入口和开发者菜单 |
| 自动更新 | 用 electron-updater，支持各平台发布渠道 |
| Android | Capacitor WebView 加原生 OBD 桥，支持蓝牙 / USB / TCP 连真车 |

## 系统架构

```
ELM327（USB / 蓝牙 / RJ45）
      ↓
Python sidecar（python-OBD 采集，stdio JSON-RPC）
      ↓
Electron 主进程（进程管理 / IPC）
      ↓
渲染进程（Vue 3 + Pinia + 自定义仪表盘）
```

这几层各管一摊，中间靠一份共享契约衔接。

- **主进程（`electron/`）**，管 sidecar 子进程的生命周期和 IPC 路由，不碰任何 OBD 协议细节
- **预加载（preload contextBridge）**，只通过 `window.obd` 把最小够用的 API 暴露给渲染进程
- **渲染进程（`src/`）**，Vue 3 + Pinia 写的纯界面层，只认 `window.obd` 和共享契约
- **共享契约（`shared/`）**，放主进程和渲染进程共同引用的 TypeScript 类型与 zod schema。PID 定义、RPC 消息格式、事件负载全收在这里，两边不用各写一份再互相对齐

数据采集这层当初特意拆成独立 sidecar，没塞进主进程里。原因很实际，OBD 串口读写是阻塞操作，跟 UI 进程放一起界面必卡；python-OBD 生态又已经很成熟，犯不着在 Node 侧重新造一遍。两边通信用 JSON Lines over stdio，很轻量，只有 `subscribe / unsubscribe / query / status / ping / list_ports` 这六种方法、`data / status / error / log` 这四类事件，不引任何第三方依赖，协议定义直接看 `sidecar/obd_sidecar/protocol.py`。

## 关键设计

### 1. Sidecar 进程托管（`electron/main/sidecar/manager.ts`）

sidecar 进程的起停和死活都归主进程的 `SidecarManager` 管，主要管下面几件事。

- **开发 / 生产双路径**，开发时直接跑 `sidecar/.venv/bin/python -m obd_sidecar.main` 源码（模拟模式零依赖）；打包之后改成运行 electron-builder `extraResources` 里内置的 PyInstaller 独立可执行文件（Windows 下自动找 `.exe`）
- **崩溃自动重启**，退避时间从 1s 指数涨到 15s，退出码为 0 算正常退出，不会重启
- **心跳保活**，每 10s 发一次 `ping`，连着 2 次失败就判定假死，直接杀掉重启

### 2. 订阅调度器（`sidecar/obd_sidecar/scheduler.py`）

订阅的 PID 一多，一条一条发消息就太慢了。这里按间隔分组（最小 50ms），每 50ms 跑一次 tick，把到期的 PID 读取合并成一帧推出去。断线重连单独交给一个连接监控线程，连不上就按指数退避重试，状态一变马上用 `status` 事件抛出来。

### 3. 模拟设备（`sidecar/obd_sidecar/sim.py`）

做模拟设备就是为了没车也能照常开工。`SimDevice` 会按一条虚拟驾驶循环（加速 0-40s → 巡航 40-80s → 减速 80-120s）合成物理上合理的波形，仪表盘上的曲线真的会跟着动。另外支持 `--fault` 随机注入帧错误、`--drop N` 每 N 秒模拟断连，专门用来测前端的重连和错误处理路径。

### 4. 仪表盘 Store（`src/stores/dashboard.ts`）

布局本身不复杂，就是一份 12 列网格。卡片分折线、柱状、数值三种，都能拖拽、缩放（数值卡片还能调字号），量程可以自己改，另外内置了预设布局和 JSON 导入导出。

- 导入布局走 `normalizeLayout` 做全量校验规整，坐标、尺寸、类型、字号全部 clamp 到合法范围，脏数据进不来
- 布局存到 localforage（IndexedDB）里持久化，连续编辑时按 250ms 防抖合并落盘
- 布局改了之后按当前卡片的 PID 集合自动重订阅数据流，删掉卡片就立刻退订，不白耗带宽和电量

### 5. ELM327 协议引擎与 Android 桥（`src/obd/`）

Android 端没法照搬桌面那套，得走另一条路。桌面端走 Electron preload，Android 端我把 python-OBD 的核心协议逻辑移植成了 TypeScript 版的 `Elm327Session`（ISO 15765-4 CAN 11bit 自动协议），跑在 WebView 里；字节流读写交给原生桥 `window.androidObd`（蓝牙 / USB / TCP 自动识别端口格式）。轮询放在主线程分批调度，每次空闲只查 1 个 PID，免得同步串口读把界面卡住。

### 6. 历史缓冲

折线图得能回看最近 60s 的数据，就在渲染进程自己写了个环形缓冲（`src/core/ring-buffer.ts`），内存占用一直是固定的。

## 界面

- **仪表盘**，卡片网格，支持编辑模式和窗口适配（行高跟着窗口伸缩，窗口太小就自动出滚动条，不硬裁切）
- **连接页**，选模式（实车 / 模拟）、连接方式分类、串口枚举（自动认出 USB 和蓝牙串口类型）、网络串口地址（默认 35000）
- **诊断页**，读 / 清故障码（带醒目的二次确认）、读 VIN
- **设置页**，中英文切换、深浅主题、界面适配选项
- **开发者页 / 关于页**，开发者模式入口、版本信息和联网检查更新

## 多平台构建与 CI

打包产物覆盖了主流平台，Windows 出 NSIS、便携版、MSI，macOS 出 DMG、ZIP，Linux 出 AppImage、deb、rpm、snap、tar.gz，Android 出 APK。GitHub Actions 的 Release 工作流按三平台矩阵加一个 Android 任务自动构建，流程大致分三步。

1. 各平台分别建 sidecar venv、装依赖、跑 `pnpm build` 和 `pnpm build:sidecar`（PyInstaller 产物跟平台绑定，必须在目标平台上构建）
2. 用 electron-builder 打出对应格式，统一产物命名（`OpenRoadScope-<版本>-<平台>-<架构>`）
3. 上传构建产物，自动发布 Release

## 版本管理

版本号遵循语义化版本（vX.Y.Z），由 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/) 自动推导，`feat:` 对应 minor，`fix:` 对应 patch，`feat!:` 对应 major。跑一下 `pnpm release` 就能一步做完版本号更新、生成 CHANGELOG、打 tag，再跑 `pnpm release:push` 推上去就会触发 CI 自动发布。当前最新版本是 v0.1.6。

## 开发与测试

```bash
pnpm install
cd sidecar && python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"
pnpm dev        # 启动开发（默认模拟模式，零硬件可跑）
```

每一层都写了测试，Vitest 测渲染进程，tsx 测主进程与共享契约，pytest 测 sidecar。跑一条 `pnpm test:all` 全部一起测，另外还有 `pnpm typecheck` 和 `pnpm lint` 兜底。

说到底这就是我自己给自己攒的一个玩具，本来只想把车上的数据读出来瞧瞧，哪想到一路写到了自动发版。Python 管硬件，Node 管进程，Vue 管界面，各层之间只依赖 `shared/` 里的类型契约，实车和模拟、桌面和安卓共用同一套前端。

你要是也有一台车，再加一个几十块钱的 ELM327 适配器，欢迎拿它当参考，或者直接提 Issue 一起玩。

项目现在还在快速迭代中（0.1.x 阶段，几乎每天都有提交），也欢迎 Star 和参与开发。

- 源码地址 <https://github.com/K-Blaaaack/open-road-scope>
- 许可证 GPL-2.0
