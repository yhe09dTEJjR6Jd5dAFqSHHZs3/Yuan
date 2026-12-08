<div align="center">
  <h1>YUAN</h1>
  <p><strong>让智能体看见游戏、听懂游戏，并亲自玩游戏。</strong></p>
  <p>OBSERVE → UNDERSTAND → SIMULATE → ACT → LEARN</p>
  <p>
    <img src="https://img.shields.io/badge/PLATFORM-Windows_11_x64-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 11 x64" />
    <img src="https://img.shields.io/badge/AGENT-General_Game_Agent-172554?style=for-the-badge" alt="General Game Agent" />
    <img src="https://img.shields.io/badge/MODEL-Yuan_Native-0F766E?style=for-the-badge" alt="Yuan native model" />
    <img src="https://img.shields.io/badge/INFERENCE-Local-2563EB?style=for-the-badge" alt="Local inference" />
    <img src="https://img.shields.io/badge/BLACKBOX-%E2%89%A40.01_GiB-C2410C?style=for-the-badge" alt="Blackbox at most 0.01 GiB" />
  </p>
  <p><strong>通用游戏智能体 · 自有模型体系 · 本机推理 · 低延迟键鼠闭环</strong></p>
</div>

---

## 不只是看懂画面，而是理解并参与游戏

**Yuan** 是面向 **Windows 11 x64** 的通用游戏智能体。

它在学习阶段观察所选游戏窗口的画面与声音，同时学习用户真实的键盘、鼠标操作；在准备就绪后，可以切换为自主游戏，或使用本地学习数据升级 Yuan 模型。

Yuan 的目标，是把视觉、听觉、时序、目标、动作与结果纳入同一条反馈闭环：

> **看见 → 听见 → 理解 → 抽象 → 模拟 → 操作 → 学习**

模型与策略逻辑由仓库内的 Yuan 自有代码实现，推理在本机执行，不依赖第三方大模型 API 提供游戏决策。

## 核心闭环

```mermaid
flowchart LR
    subgraph INPUT["感知输入"]
        V["游戏画面"]
        A["游戏声音"]
        U["用户键盘 / 鼠标示范"]
    end

    V --> O["多模态观测流"]
    A --> O
    U --> O
    O --> M["Yuan 理解 / 抽象 / 模拟"]
    M --> D["策略与动作决策"]
    D --> I["键盘 / 鼠标操作"]
    I --> G["游戏反馈"]
    G --> O

    classDef input fill:#10243A,stroke:#38BDF8,color:#E0F2FE,stroke-width:1.5px;
    classDef brain fill:#172554,stroke:#818CF8,color:#EEF2FF,stroke-width:1.5px;
    classDef action fill:#12352F,stroke:#2DD4BF,color:#CCFBF1,stroke-width:1.5px;
    class V,A,U input;
    class O,M,D brain;
    class I,G action;
```

## 能力方向

| 维度 | 设计目标与实现方向 |
|---|---|
| **自有模型** | Yuan 自有模型与策略代码；本机执行推理和模型升级，不调用第三方大模型 API 代替决策 |
| **视听感知** | 观察游戏画面与声音，结合时间顺序和动作结果理解游戏状态，尽可能完整地保留观测信息 |
| **抽象与模拟** | 建立对场景、目标、状态和动作结果的理解，面向跨游戏的策略抽象与迁移 |
| **键鼠控制** | 将观测、决策与键盘/鼠标操作连接成闭环，以降低从画面/声音到输入的延迟为目标 |
| **网络适应** | 多下载源选择、并发分段下载、失败重试、断点续传与 SHA-256 完整性校验 |
| **硬件适应** | 感知 CPU、GPU、内存、磁盘、网络和电源状态，动态调整工作负载；资源受限时可采用 CPU 运行路径 |

> 首次联网准备的是运行环境与推理依赖，例如 Python、NumPy、ONNX Runtime / DirectML 等组件；它们不是第三方游戏智能模型。

## 运行状态机

```mermaid
flowchart TD
    A["运行 Yuan.exe"] --> B["联网下载 / 校验 / 部署运行环境"]
    B --> C["准备就绪"]
    C --> D["选择游戏窗口 / 设置停止键"]
    D --> L["学习模式"]

    L -->|点击「启动」| P["Yuan 玩游戏"]
    P -->|用户按停止键| L

    L -->|点击「升级」| U["升级 Yuan 模型"]
    U -->|用户按停止键| L

    D -.-> X["点击「黑匣子」"]
    L -.-> X
    P -.-> X
    U -.-> X
    X --> Y["桌面生成 JSON 黑匣子<br/>≤ 0.01 GiB"]
```

### 三种运行状态

- **学习**：Yuan 观察所选窗口的画面、声音和用户键鼠示范。学习期间不影响用户正常使用键盘与鼠标。
- **玩游戏**：点击「启动」后，Yuan 停止学习并开始玩游戏。用户按下停止键后，Yuan 结束游戏并恢复学习。
- **升级模型**：点击「升级」后，Yuan 停止学习并开始升级模型。用户按下停止键后，Yuan 结束升级并恢复学习。

**停止键默认是 `ESC`，也可以设置自定义按键。** 游戏和升级期间，停止键是用户结束当前任务的控制入口；在用户没有按下停止键时，Yuan 不应自行暂停或结束当前任务。

## 极简 UI

界面只保留完成操作所需的项目：

```text
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  窗口       [ 选择游戏窗口                                  ▼ ]  │
│                                                                  │
│  停止键     [ ESC / 自定义按键                              ▼ ]  │
│                                                                  │
│  当前进度   [██████████████████░░░░]  82% · 正在准备运行环境    │
│                                                                  │
│  预计剩余时间   约 00:38                                         │
│                                                                  │
│                                                                  │
│                    [ 启动 ]   [ 升级 ]   [ 黑匣子 ]               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

<sub>以上为界面结构示意，进度和剩余时间仅作排版展示。</sub>

- **窗口**：选择 Yuan 要观察和操作的游戏窗口。
- **停止键**：默认 `ESC`，支持自定义按键。
- **当前进度 / 预计剩余时间**：显示运行环境准备、下载、校验等阶段的进度。
- **启动**：停止学习，进入游戏模式。
- **升级**：停止学习，进入模型升级模式。
- **黑匣子**：在桌面生成诊断文件。

准备阶段「启动」和「升级」不可用；运行环境准备就绪后，按钮才会解锁。开始游戏前还需要选择有效的游戏窗口。

## 快速开始

1. 解压 Yuan 压缩包。
2. 运行 `Yuan.exe`。
3. 首次启动时，Yuan 会联网下载、校验并准备所需运行环境；此时「启动」和「升级」不可用。
4. 准备就绪后，选择游戏窗口并设置停止键。
5. 点击「启动」让 Yuan 玩游戏；按停止键结束游戏并返回学习。
6. 点击「升级」让 Yuan 升级模型；按停止键结束升级并返回学习。
7. 需要诊断文件时，点击「黑匣子」。

## 网络与硬件适应

**网络准备**

- 根据下载源的表现动态选择线路。
- 支持并发分段下载与未完成文件续传。
- 下载失败时重试或切换可用来源。
- 使用 SHA-256 校验下载文件，避免将不完整或不匹配的资源投入运行。

**硬件适应**

- 根据 CPU、GPU、内存、磁盘、网络和电源状态调整运行预算。
- 根据系统压力调整推理线程、视觉处理和后台工作负载。
- 在资源条件受限时，具备切换到 CPU 运行路径的机制。

## 文件与黑匣子

Yuan 尽量将运行文件保存在解压后的工作目录中；工作目录不可写时，会回退到用户缓存目录。黑匣子是例外，单独写入 Windows 桌面。

点击「黑匣子」后，会生成类似以下名称的 JSON 文件：

```text
桌面/
└── Yuan_BlackBox_YYYYMMDD_HHMMSS.json
```

<sub>黑匣子大小上限：0.01 GiB（10,737,418 bytes）。</sub>

## 仓库结构

```text
.
├── README.md
├── Yuan.exe
└── dev/
    ├── Go 源码与 Windows 平台实现
    ├── Python 策略、模型与训练模块
    ├── 自动化测试
    └── build_windows.ps1
```

运行后，Yuan 会在工作目录中准备 `runtime/`、`models/` 等本地运行数据。

---

<div align="center">
  <strong>Y U A N</strong>
  <p>让观察成为理解，让理解成为行动。</p>
  <sub>Windows 11 x64 · General Game Agent</sub>
</div>
