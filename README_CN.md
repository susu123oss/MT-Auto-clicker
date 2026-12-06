<p align="center">
  <img src="assets/icon.png" width="108" alt="MT AutoClicker Icon" />
</p>

<h1 align="center">MT AutoClicker · MT 连点器</h1>

<p align="center">
  <strong>iOS 独立悬浮视觉识别、多手势触控与设备侧自动化运行时</strong>
</p>

<p align="center">
  从无遮挡截图服务、模板找图、多点找色、界面节点拾取与本地 PP-OCRv6 找字，<br>
  到多指触控手势、动作宏录制、条件分支编排与定时计划执行，<br>
  把高频机械的屏幕操作沉淀为稳定自适应的设备侧自动化工作流。
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MT-Auto-clicker/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MT-Auto-clicker?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS 14+" src="https://img.shields.io/badge/iOS-14.0%2B-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64%20%7C%20arm64e-5E5CE6?style=flat-square">
  <img alt="Environment" src="https://img.shields.io/badge/Install-TrollStore%20%7C%20Rootless%20%7C%20RootHide%20%7C%20Rootful-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
  <img alt="与 Google Gemini 联合开发" src="https://img.shields.io/badge/Co--Built%20with-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#下载与安装">下载安装</a> ·
  <a href="#mt-连点器是什么">产品定位</a> ·
  <a href="#核心能力详解">核心能力</a> ·
  <a href="#典型自动化工作流">典型工作流</a> ·
  <a href="#本地识别引擎与多维感知">本地识别引擎</a> ·
  <a href="#独立悬浮运行时与双模输入体验">独立悬浮交互</a> ·
  <a href="#兼容性与运行边界">兼容性</a> ·
  <a href="#循序渐进使用建议">使用建议</a> ·
  <a href="#mt-家族工具生态">家族生态</a>
</p>

> [!NOTE]
> **MT AutoClicker（MT 连点器）** 是通用设备侧触控自动化与界面测试工具，仅用于个人效率辅助、UI 回归验证、无障碍交互与已获授权的技术测试场景，不针对任何特定应用。

---

## 下载与安装

请从本仓库 [**GitHub Releases**](https://github.com/susu123oss/MT-Auto-clicker/releases) 下载与你当前设备环境匹配的安装包（往期版本归档与双语更新日志均在 Releases 页面维护）：

<p align="center">
  <a href="https://github.com/susu123oss/MT-Auto-clicker/releases/latest"><strong>⬇ 前往下载最新版本</strong></a>
</p>

| 环境类型 | 对应安装包 / 环境标识 | 支持系统范围 | 代表工具（按真实生态归类） | 环境特点与选包说明 |
| :--- | :--- | :--- | :--- | :--- |
| **巨魔免越狱**<br>（TrollStore） | `MT-AutoClicker-*.tipa`<br>`arm64` 独立应用 | `iOS 14.0 – 16.6.1`<br>`16.7 RC` / `17.0` | • **TrollStore** / **TrollStore 2**<br>• *含仅装 **Bootstrap / Serotonin / NathanLR** 半越狱的设备* | 利用 CoreTrust 永久签名直装，无需完整越狱；未越狱或使用各类半越狱工具的设备均优先推荐安装此包。 |
| **无根越狱**<br>（Rootless） | `MT-AutoClicker-*-rootless.deb`<br>`iphoneos-arm64`（`/var/jb`） | `iOS 15.0` 及以上 | • **Dopamine**（原版无根）<br>• **palera1n（Rootless）** / **meowbrek2**<br>• **XinaA15 v2** / **Fugu15 Max** | iOS 15+ 主流标准越狱；不改动系统密封根分区（SSV），越狱文件独立存放在 `/var/jb` 下，兼顾完整权限与系统稳定。 |
| **隐根越狱**<br>（RootHide） | `MT-AutoClicker-*-roothide.deb`<br>`iphoneos-arm64e`（`.jbroot`） | `iOS 15.0` 及以上<br>（`arm64e` 设备） | • **Dopamine (RootHide)**<br>• **Relaxin** / **Relaxin Lite** | 基于随机化 `.jbroot` 路径隔离越狱文件，原生隐藏越狱环境以规避应用检测，需安装 `iphoneos-arm64e` 专用包。 |
| **有根越狱**<br>（Rootful） | `MT-AutoClicker-*-rootful.deb`<br>传统有根路径（`/Applications`） | `iOS 14.0 – 14.8.1` 为主<br>（含 `palera1n` FakeFS 模式） | • **Taurine** / **unc0ver**<br>• **checkra1n** / **Odysseyra1n**<br>• **palera1n（Rootful / FakeFS）** | 传统有根越狱（经典包标识常为 `iphoneos-arm`），直接读写根目录或挂载 FakeFS，通过 Sileo / Cydia / Zebra 安装。 |

> [!IMPORTANT]
> - **快速选包对照**：没越狱装了巨魔（或使用 `Bootstrap` / `Serotonin` / `NathanLR` 半越狱）选 **`.tipa`**；原版无根 `Dopamine` / `palera1n` / `XinaA15 v2` 选 **`-rootless.deb`**；隐根越狱 `Dopamine (RootHide)` / `Relaxin`（包管理器显示 `iphoneos-arm64e`）选 **`-roothide.deb`**；`iOS 14` 有根越狱 `Taurine` / `unc0ver` / `checkra1n` 选 **`-rootful.deb`**。请勿跨环境混装。
> - **关于架构（系统环境）标识**：包管理器中的 `iphoneos-arm`（传统有根）、`iphoneos-arm64`（标准无根）、`iphoneos-arm64e`（隐根 RootHide）代表**越狱环境的打包规范**，用于防止不同越狱体系混装，并不代表手机物理 CPU 芯片本身的差异。

---

## MT 连点器是什么

许多连点工具只停留在固定坐标的机械定时点击。**MT 连点器**围绕完整的**「画面感知 → 条件判断 → 真实触控 → 独立常驻」**闭环构建：

| 阶段 | 核心目标 | MT 连点器提供的技术手段 |
| :--- | :--- | :--- |
| **1. 纯净采集** | 获取无遮挡的前台画面 | 内置截图服务自动排除自身悬浮球与面板图层，避免悬浮界面干扰识别结果 |
| **2. 多维识别** | 适应动态变化的界面状态 | 模板找图、多点找色、界面控件节点拾取与本地 **PP-OCRv6** 文字识别 |
| **3. 条件决策** | 处理加载延迟与弹窗分支 | 命中 / 未命中条件跳转、限定区域检测、等待重试策略与循环次数控制 |
| **4. 触控执行** | 还原自然的真机手势动作 | 单击、双击、长按、滑动、拖拽、多指协同手势与真人触控宏录制回放 |
| **5. 方案与调度** | 沉淀并按时触发流程 | 多配置方案归档管理、导入导出备份，以及按设定时间自动触发的定时任务 |
| **6. 独立运行** | 摆脱主应用前后台限制 | 独立悬浮 Runtime 与主配置应用解耦，即使从后台任务切换器划掉主应用仍可持续运行 |

从单步点击到完整流程，它相当于一套原生运行在 iPhone 上的 **设备侧视觉感知与触控自动化运行时**。

---

## 核心能力详解

### 1. 多点触控与丰富手势服务

| 维度 | 支持范围 |
| :--- | :--- |
| **手势类型** | 单击 · 双击 · 长按 · 直线与轨迹滑动 · 按住拖拽 · 多点 / 多指同步触控 |
| **节奏与参数** | 自定义点击间隔、按下时长、滑动耗时、循环轮数、超时停止条件及坐标微偏移 |
| **横竖屏与视觉反馈** | 自动适配竖屏与左右横屏坐标空间，支持按需开启实时触控落点与滑动轨迹指示器 |

### 2. 真人触控宏录制与回放

面对不便手动逐点填写坐标的复杂连续手势，可直接在屏幕开启录制，完整记录真实手指的按压节奏与移动轨迹，随后一键循环回放或并入自动化方案执行。

### 3. 纯净截图服务与模板找图

- **悬浮层自动排除**：截图服务在采样瞬间自动剔除自身悬浮控件，无需频繁隐藏闪烁悬浮球即可拿到干净的目标画面。
- **高速多尺度找图**：底层采用 C/C++ 灰度分带、积分图复用与上一命中区域快速路径，兼顾连续扫描速度与低内存占用。
- **双指缩放裁剪与放大镜**：支持在手机端直接对截图双指缩放、平移框选模板，并配合像素级放大镜精确对齐边缘。

### 4. 多点找色与区域扫描

- **单点与多点相对特征找色**：通过主颜色点与多组相对偏移颜色组合判定界面状态，大幅降低单像素重合带来的误判。
- **容差调节与矩形限域**：支持自定义颜色相似度容差并圈定有效检测区域，缩短单轮扫描耗时的同时降低长时间运行发热。

### 5. 本地 PP-OCRv6 文字识别（找字）

- **纯离线本地识别引擎**：内置 **PP-OCRv6** 轻量 ONNX 推理链路，全程无需联网上传截图，兼顾识别响应速度与屏幕隐私安全。
- **硬件自适应分流**：搭载神经网络引擎（ANE）的现代机型优先启用 **CoreML / ANE** 硬件加速；老款无 ANE 机型自动走稳定 **CPU** 推理路径，避免底层硬件不兼容导致闪退。
- **快准双档与帧级缓存**：提供快速扫描与高精度识别档位，配合同帧同区域文字缓存减少重复识别开销。

### 6. 界面控件节点拾取与匹配

除图像、颜色与文字识别外，内置可视化**节点拾取遮罩**，可直接探查前台界面的无障碍控件层级并按控件节点属性触发操作。

### 7. 结构化流程编排、方案管理与定时计划

- **识别即驱动动作**：支持将「截图 → 找图 / 找色 / 找字 / 节点判断 → 命中执行手势 / 未命中等待或跳转」串联为连续执行的自动化方案。
- **多方案归档与定时调度**：支持按应用或任务分门别类保存配置方案，并可配置**定时执行计划**在指定时刻自动启动目标方案。

### 8. 屏幕取点限域与实时识别预览

- **所见即所得调试**：提供屏幕十字准星取点、矩形区域拖拽框选、取色放大镜与**实时识别测试遮罩**，正式运行前即可直观看到命中框位置与匹配度。

---

## 典型自动化工作流

```mermaid
flowchart LR
    A["开启独立悬浮窗"] --> B["无遮挡截图采样"]
    B --> C1["模板找图 / 多点找色"]
    B --> C2["本地 PP-OCRv6 找字 / 节点匹配"]
    C1 --> D["命中条件与分支判断"]
    C2 --> D
    D --> E["执行点击 / 滑动 / 录制手势"]
    E --> F["等待 / 重试 / 进入下一节点"]
    F --> B
```

在实际日常与测试场景中，搭建一条稳健的自动化任务通常按以下步骤推进：

```text
开启独立悬浮窗并切入目标应用
  ↓  在屏幕直接拾取坐标、裁剪模板图片、取样颜色或填写识别文字
  ↓  点击「测试」通过屏幕高亮框实时验证识别准确度
  ↓  串联命中后的点击、滑动或宏回放动作，设定间隔与停止条件
  ↓  保存为独立配置方案（可选开启定时触发计划）
  ↓  通过悬浮球随时一键启动、查看状态、暂停或终止运行
```

相比只按固定秒数盲点屏幕，**先看清当前画面再决定下一步动作**，能从容应对网络加载波动与动态弹窗。

---

## 本地识别引擎与多维感知

围绕单机长时间稳定运行与发热控制做了专门打磨：

- **零自干扰截图链路**：底层截图服务与悬浮渲染分层隔离，识别到的永远是纯粹的前台目标界面。
- **原生热路径加速**：颜色扫描、容差计算、模板积分图与区域裁剪均收敛在原生 C/C++ 热路径完成，避免反复整帧复制与图层重绘。
- **内存压力自适应**：仅保留短生命周期的区域与帧文字缓存，收到系统内存告警时自动释放识别缓存，保障后台持久运行不掉线。

---

## 独立悬浮运行时与双模输入体验

让参数配置与任务执行互不打断：

- **主应用划掉仍可运行**：悬浮 Runtime 拥有独立生命周期；即使把 **MT 连点器** 主界面从后台任务卡片划掉，悬浮球、本地识别引擎与正在执行的任务依旧保持运行，直到你在悬浮面板主动关闭。
- **系统输入法 + 内置键盘双模共存**：
  - **完整系统键盘体验**：悬浮弹窗内可直接唤起 iOS 原生中文输入法与第三方输入法扩展，支持地球键切换、横竖屏完整键盘布局及免切前后台的剪贴板复制粘贴。
  - **内置拼音与数字小键盘**：自带独立拼音 / 双拼 / Emoji 输入面板与快捷数字键盘，改坐标、调毫秒间隔一触即达。
- **浅深双色实时同步与悬浮萌宠联动**：主应用与悬浮窗全面支持浅色 / 深色外观实时同步切换，并提供可选的交互式悬浮桌宠外观，支持与同机安装的 [**MT 智能体**](https://github.com/susu123oss/MT-Agent) 趣味联动。

---

## 兼容性与运行边界

| 项目 | 当前支持范围与说明 |
| :--- | :--- |
| **系统版本** | iOS 14.0+ |
| **处理器架构** | iPhoneOS `arm64`；RootHide 环境使用对应 `arm64e` 打包方案 |
| **安装方式** | TrollStore（`.tipa`）/ 越狱包管理器（`Sileo`、`Zebra` 等 `.deb`） |
| **应用界面语言** | 简体中文 |
| **悬浮运行时** | 主 App 划掉后悬浮球仍可独立驻留执行；从悬浮菜单显式关闭后完全退出 |
| **触控服务适配** | 针对 `iOS 14` 与 `iOS 15+` 分别采用适配的触控分发管线，支持竖屏与左右横屏 |
| **本地文字识别** | 内置 `PP-OCRv6` ONNX 引擎（带 ANE 机型启用 `CoreML` 加速，老设备自动走 `CPU`） |
| **外观主题** | 全面适配浅色与深色模式，运行期切换即时生效 |

> [!TIP]
> 不同 iOS 系统代数（如 `iOS 14` 与 `iOS 15+`）及不同处理器机型的触控管线和神经网络加速能力存在客观差异。MT 连点器会在启动阶段自动识别当前硬件与运行环境，匹配稳妥的触控服务与本地识别执行路径。

---

## 循序渐进使用建议

1. 下载并安装与你当前 TrollStore 或越狱环境一致的安装包，打开 **MT 连点器** 开启悬浮服务。
2. 切入目标应用，先创建一条简单的**单点或多点连点 / 滑动**任务，熟悉悬浮球的启动、暂停与停止操作。
3. 需要适应界面加载耗时时，使用悬浮取点与裁剪工具添加 **找图**、**多点找色** 或 **PP-OCRv6 找字** 规则，并用**实时识别测试**确认命中范围。
4. 遇到复杂连续手势时，使用 **触控宏录制** 直接录下手指动作轨迹。
5. 将多步识别与动作整理进命名 **配置方案**，按需设置循环上限或 **定时计划**，养成稳妥可控的自动化习惯。

---

## MT 家族工具生态

**MT AutoClicker（MT 连点器）** 属于 **MT 家族**核心成员。四款工具采用统一的工程交互标准，按系统环境与任务分工彼此互补：

| 产品 | 核心定位 | 适用安装环境 | 官方下载仓库 |
| :--- | :--- | :--- | :--- |
| [**MT 内存工具**](https://github.com/susu123oss/MemoryToolkit-Release) | iOS ARM64 动态内存分析、硬件断点调试与自动化工作台 | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 14.0+`） | [前往下载](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest) |
| [**MT 内存工具 Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) | 高系统免越狱 `arm64e` 动态内存分析与硬件断点工作台 | 全能签 / 个人证书 `.tipa / .ipa` · 免越狱 · 免巨魔（`iOS 17.0–18.7.1` · `26.0–26.0.1`） | [前往下载](https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest) |
| [**MT 智能体**](https://github.com/susu123oss/MT-Agent) | 原生 iOS / iPadOS AI 工程工作站（Codex、Runtime 工具链、Git、静态逆向与 MT MCP 联动） | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 15.0+`） | [前往下载](https://github.com/susu123oss/MT-Agent/releases/latest) |
| **MT 连点器**（当前仓库） | 独立悬浮视觉识别（`PP-OCRv6` / 找图 / 找色 / 节点）与触控自动化运行时 | **`TrollStore` · `Rootless` · `RootHide` · `Rootful`**（`iOS 14.0+`） | [**前往下载**](https://github.com/susu123oss/MT-Auto-clicker/releases/latest) |

---

## 使用边界

- 仅在您本人拥有、管理或已获得明确许可的设备、应用与测试场景中使用，并遵守法律法规与目标平台规则。
- 不得用于破坏服务公平性、绕过安全限制、干扰他人、未经授权操作第三方账户或其他不当用途。
- 自动化手势会对前台应用产生真实输入，长时间运行前请确认识别区域准确并设置合理的停止条件。

---

## 写在最后

想在一台 iPhone 上把悬浮常驻、无遮挡截图、快准兼顾的找图找色找字、横竖屏系统输入法和顺滑触控真正糅合到一起，背后是在不同系统与新老机型上一次次死磕细节的过程。

把真实使用场景里的卡点逐个理清，与 **Google Gemini** 大模型并肩打磨底层识别算法与系统级悬浮交互，再倾听每一位用户的真实反馈持续改进，才沉淀出今天的 **MT 连点器**。感谢你的信任，愿它替你省下枯燥重复的时间，把精力留给真正重要的事。

---

<p align="center">
  <strong>MT AutoClicker · MT 连点器</strong><br>
  看得清画面，认得准状态，稳得住每一次自动化触控。<br>
  <sub>与 <strong>Google Gemini</strong> 大模型共同架构与开发 · Co-engineered with Google Gemini</sub>
</p>
