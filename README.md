<div align="center">
  <h1>YUAN</h1>
  <p><strong>THE GENERAL GAME AGENT</strong></p>
  <p>See the game. Understand the game. Play the game. Learn from every experience.</p>
  <p><strong>看见游戏 · 理解游戏 · 亲自游玩 · 持续学习</strong></p>
  <p>
    <a href="#english">English</a> &nbsp;·&nbsp;
    <a href="#简体中文">简体中文</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/PLATFORM-Windows_11_x64-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 11 x64" />
    <img src="https://img.shields.io/badge/AGENT-General_Game_Agent-172554?style=for-the-badge" alt="General Game Agent" />
    <img src="https://img.shields.io/badge/MODEL-Yuan_Native-0F766E?style=for-the-badge" alt="Yuan native model" />
    <img src="https://img.shields.io/badge/INFERENCE-Local-2563EB?style=for-the-badge" alt="Local inference" />
    <img src="https://img.shields.io/badge/CONTROL-Keyboard_%2B_Mouse-7C3AED?style=for-the-badge" alt="Keyboard and mouse control" />
    <img src="https://img.shields.io/badge/BLACK_BOX-%E2%89%A40.01_GiB-C2410C?style=for-the-badge" alt="Black box at most 0.01 GiB" />
  </p>
  <p><strong>OBSERVE → UNDERSTAND → PLAN → ACT → LEARN</strong></p>
</div>

---

# English

## 01 · What is Yuan?

**Yuan** is a locally running, general-purpose game agent for **Windows 11 x64**.

Yuan observes a selected game window, understands its visual and audio signals, and learns from the player's real keyboard and mouse demonstrations. When ready, it can take control of the selected game or enter **Sleep** to consolidate experience and train its own model.

Its central loop is:

> **Observe → Understand → Abstract → Simulate → Act → Evaluate → Learn**

### Built around three principles

| Principle | What it means |
|---|---|
| **Yuan-owned intelligence** | Yuan's model, policy and learning pipeline are maintained in this project and run locally. Game decisions do not depend on a hosted third-party LLM API. |
| **A real feedback loop** | Visuals, audio, time, goals, actions and outcomes are connected instead of treating each screenshot as an isolated prompt. |
| **User-controlled autonomy** | Yuan learns in the background, plays only when asked, and remains in Game or Sleep mode until the configured physical stop key is pressed. |

> **Ambition:** become a highly capable agent across game genres. Broad generalization is the design goal—not a guarantee that Yuan will defeat every game or every opponent.

## 02 · How Yuan works

```mermaid
flowchart LR
    subgraph INPUT["OBSERVATION · INPUT"]
        V["Game window<br/>Visual frames"]
        A["Game audio"]
        H["Human keyboard<br/>and mouse demos"]
    end

    subgraph CORE["YUAN · LOCAL INTELLIGENCE"]
        P["Multimodal<br/>perception"]
        W["World · goals<br/>memory · timing"]
        D["Policy · planning<br/>action selection"]
    end

    subgraph ACTION["INTERACTION · FEEDBACK"]
        I["Keyboard<br/>and mouse output"]
        R["Game response<br/>and outcome"]
    end

    V --> P
    A --> P
    H --> P
    P --> W --> D --> I --> R --> P

    subgraph SLEEP["SLEEP · EXPERIENCE CONSOLIDATION"]
        M["Replay → Train → Simulate<br/>Evaluate → Checkpoint"]
    end
    W -. experience .-> M

    classDef input fill:#10243A,stroke:#38BDF8,color:#E0F2FE,stroke-width:1.5px;
    classDef core fill:#172554,stroke:#818CF8,color:#EEF2FF,stroke-width:1.5px;
    classDef action fill:#12352F,stroke:#2DD4BF,color:#CCFBF1,stroke-width:1.5px;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF,stroke-width:1.5px;
    class V,A,H input;
    class P,W,D core;
    class I,R action;
    class M sleep;
```

Yuan's local pipeline combines perception, temporal memory, goal understanding, planning, action control and outcome feedback. The selected game's next frame and sound become new evidence for the next decision.

## 03 · Three operating modes

| Mode | What Yuan does | What you do |
|---|---|---|
| **LEARNING** | Observes the selected game window's visuals and audio; learns from your real keyboard and mouse demonstrations. | Use your computer normally. Learning does not take over your keyboard or mouse. |
| **GAME** | Stops learning and autonomously plays the selected game window. | Watch. Press the configured stop key when you want Yuan to stop. |
| **SLEEP** | Stops live observation and works through experience replay, memory consolidation, training, simulation, evaluation and checkpoints. | Keep using your keyboard and mouse normally. Press the stop key to end Sleep. |

### The control contract

- **Default stop key:** `ESC`. A custom key can be selected in the UI.
- **Game requires a valid selected game window.** Sleep only requires the runtime to be ready.
- When Game or Sleep starts, the mode controls are locked while the session is active.
- **Game and Sleep are user-stopped modes.** Yuan is designed not to pause or end either session on its own; the configured physical stop key is the stop control.
- Pressing the stop key ends the active session and returns Yuan to Learning.
- Sleep is Yuan's learning and consolidation mode. It does **not** put Windows into system sleep.

```mermaid
flowchart TD
    A["Launch Yuan.exe"] --> B["Prepare local runtime<br/>Download · verify · unpack · load"]
    B --> C["READY"]
    C --> L["LEARNING starts automatically"]
    L -->|"GAME · valid window selected"| G["Yuan plays the game"]
    G -->|"Physical stop key"| L
    L -->|"SLEEP"| S["Replay · train · simulate · evaluate"]
    S -->|"Physical stop key"| L

    A -.-> X["BLACK BOX can be requested"]
    B -.-> X
    C -.-> X
    L -.-> X
    G -.-> X
    S -.-> X
    X --> Y["Desktop JSON<br/>≤ 0.01 GiB"]

    classDef prep fill:#10243A,stroke:#38BDF8,color:#E0F2FE;
    classDef ready fill:#12352F,stroke:#2DD4BF,color:#CCFBF1;
    classDef play fill:#172554,stroke:#818CF8,color:#EEF2FF;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF;
    classDef box fill:#3F2A18,stroke:#F59E0B,color:#FEF3C7;
    class A,B prep;
    class C,L ready;
    class G play;
    class S sleep;
    class X,Y box;
```

## 04 · The minimal interface

Yuan keeps the UI focused on the actions that matter: choose a window, choose a stop key, see preparation progress, and select a mode.

```text
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  GAME WINDOW   [ Select a game window                         ▼ ] │
│                                                                  │
│  STOP KEY     [ ESC / Custom key                              ▼ ] │
│                                                                  │
│  PROGRESS     [████████████████████████████████████████]  Ready  │
│                                                                  │
│  EST. TIME    [ 0 seconds / Preparing / Waiting for network ]    │
│                                                                  │
│                                                                  │
│                 [  GAME  ] [  SLEEP  ] [ BLACK BOX ]              │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

*Illustrative layout only. Progress, stage and remaining-time values are live runtime information, not fixed values.*

The interface follows the Windows light/dark appearance and high-contrast settings, and scales with display DPI.

## 05 · Quick start

1. Extract the Yuan distribution archive.
2. Run **`Yuan.exe`**.
3. On first launch, Yuan prepares its local runtime. It downloads missing runtime components, verifies them, unpacks them and loads the inference environment. **GAME** and **SLEEP** remain unavailable until preparation is complete.
4. When ready, Yuan automatically starts its Learning loop.
5. Select the game window you want Yuan to observe and play. Keep `ESC` as the stop key or choose a custom key.
6. Click **GAME** to let Yuan play. Press the stop key to end the session and return to Learning.
7. Click **SLEEP** to let Yuan consolidate and train. Press the stop key to end Sleep and return to Learning.
8. Click **BLACK BOX** whenever you need a diagnostic report.

**First-run network access:** required when runtime components are not already available locally. If a source is unavailable, Yuan can retry or use another configured source; when the connection is unavailable, preparation waits and retries.

## 06 · Network and hardware adaptation

### Faster, more resilient setup

- Selects download sources using observed connection performance.
- Supports parallel ranged downloads where the source allows them.
- Retries failed transfers, switches sources when possible and resumes partial files.
- Verifies downloaded assets with **SHA-256** before using them.
- Reports preparation stages, transfer progress, speed and an estimated remaining time.

### Adapts to the machine

Yuan monitors available system signals—including CPU, GPU, memory, disk, network, display and power state—and adjusts its workload accordingly.

- Uses **DirectML acceleration** when the accelerated runtime and device are available.
- Has a **CPU execution path** for constrained or unsupported environments.
- Adjusts worker, inference and perception budgets as system pressure changes.

There is no universal performance promise for every PC. The available hardware and current system load affect preparation time and gameplay performance.

### Model vs. runtime dependencies

Yuan's game-agent policy and learning logic are part of Yuan. First-run downloads prepare runtime dependencies such as Python, NumPy and ONNX Runtime / DirectML. These are execution libraries—not third-party game-agent models or hosted decision-making services.

## 07 · Local files and workspace

Yuan tries to keep its working data beside the extracted application. If that folder cannot be written to, it falls back to the current user's cache directory. The desktop Black Box export is the intentional exception.

A typical workspace after first launch looks like this:

```text
Yuan/
├── Yuan.exe
├── dev/                       # Development source and bundled assets
├── runtime/                   # Downloaded and prepared runtime
├── models/
│   ├── yuan.sqlite3           # Local learning and experience store
│   └── pending/               # Pending observations
├── yuan_sessions/             # Session journals
└── yuan_settings.json         # Stop-key setting
```

Some entries are created only when needed. Runtime contents vary with the selected execution path.

## 08 · Black Box diagnostics

Click **BLACK BOX** to write a JSON diagnostic file directly to the Windows Desktop.

```text
Desktop/
└── Yuan_BlackBox_YYYYMMDD_HHMMSS*.json
```

<kbd>MAX SIZE</kbd> **10,737,418 bytes · 0.01 GiB**

The report is designed to retain as much useful evidence as possible within the hard size limit. Depending on the session, it can include:

- Build and runtime identity, session mode, phase and status.
- Selected-window evidence, capture state, audiovisual coverage and timing.
- Actions, submitted inputs, input-release checks and visible-response measurements.
- Errors, recovery events, hook status and session history.
- Download-source diagnostics, hardware telemetry and adaptation history.
- Model identity, training progress and available evaluation results.

If the report would exceed the limit, lower-priority evidence and older details are reduced so the final JSON remains within the cap. Diagnostic text also redacts local absolute paths where applicable.

## 09 · Project layout

The supplied archive contains the runnable application and the files needed for development and offline model/policy assets. Downloadable runtime packages are prepared by Yuan on first launch; explanatory documents are delivered separately.

```text
.
├── Yuan.exe
└── dev/
    ├── Go source                  # Windows UI, capture, input, runtime, diagnostics
    ├── Python modules             # Perception, memory, planning, policy, learning
    ├── *.npz / *.pyz              # Bundled model and controller assets
    ├── *_test.go                  # Go tests
    ├── test_*.py                  # Python tests
    └── build_windows.ps1          # Windows build entry point
```

## 10 · Notes

- **Platform:** Windows 11 x64.
- **Internet:** needed to fetch missing runtime components during preparation.
- **GPU:** dedicated GPU acceleration is optional; a CPU path is available.
- **Game coverage:** Yuan is designed for generalization, but compatibility and performance vary by title, window behavior and hardware.
- **Stop control:** set the stop key before starting a Game or Sleep session. The default is `ESC`.

---

# 简体中文

## 01 · Yuan 是什么？

**Yuan** 是一个运行于 **Windows 11 x64** 的本地通用游戏智能体。

Yuan 会观察用户选择的游戏窗口，理解画面与声音，并从用户真实的键盘、鼠标操作中学习。准备就绪后，它可以接管所选游戏自主游玩，也可以进入 **睡觉（Sleep）** 模式，巩固经验并训练自己的模型。

它的核心闭环是：

> **观察 → 理解 → 抽象 → 模拟 → 操作 → 评估 → 学习**

### 三个核心原则

| 原则 | 含义 |
|---|---|
| **Yuan 自有智能** | 模型、策略与学习流程由 Yuan 项目自身实现并在本机运行；游戏决策不依赖托管式第三方大模型 API。 |
| **真实反馈闭环** | 将画面、声音、时间、目标、动作和结果连接起来，而不是把每张截图当作互不相关的提示词。 |
| **用户掌控自主权** | Yuan 在后台学习；只有用户主动启动时才玩游戏；进入游戏或睡觉模式后，持续运行，直到用户按下指定的物理停止键。 |

> **目标：** 尽可能成为能够适应不同游戏类型的强大智能体。跨游戏泛化是设计目标，不代表保证击败所有游戏或所有对手。

## 02 · Yuan 如何工作

```mermaid
flowchart LR
    subgraph INPUT["观察 · 输入"]
        V["游戏窗口<br/>视觉画面"]
        A["游戏声音"]
        H["用户键盘<br/>与鼠标示范"]
    end

    subgraph CORE["YUAN · 本地智能核心"]
        P["多模态<br/>感知"]
        W["世界 · 目标<br/>记忆 · 时序"]
        D["策略 · 规划<br/>动作选择"]
    end

    subgraph ACTION["交互 · 反馈"]
        I["键盘<br/>与鼠标输出"]
        R["游戏响应<br/>与结果"]
    end

    V --> P
    A --> P
    H --> P
    P --> W --> D --> I --> R --> P

    subgraph SLEEP["睡觉 · 经验巩固"]
        M["经验回放 → 训练 → 模拟<br/>评估 → 检查点"]
    end
    W -. 经验 .-> M

    classDef input fill:#10243A,stroke:#38BDF8,color:#E0F2FE,stroke-width:1.5px;
    classDef core fill:#172554,stroke:#818CF8,color:#EEF2FF,stroke-width:1.5px;
    classDef action fill:#12352F,stroke:#2DD4BF,color:#CCFBF1,stroke-width:1.5px;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF,stroke-width:1.5px;
    class V,A,H input;
    class P,W,D core;
    class I,R action;
    class M sleep;
```

Yuan 的本地流程将感知、时序记忆、目标理解、规划、动作控制和结果反馈连接起来。游戏的新画面与声音会成为下一轮决策的新证据。

## 03 · 三种运行模式

| 模式 | Yuan 做什么 | 用户做什么 |
|---|---|---|
| **学习（LEARNING）** | 观察所选游戏窗口的画面和声音，并从用户真实的键盘、鼠标示范中学习。 | 正常使用电脑。学习期间不会接管用户的键盘和鼠标。 |
| **游戏（GAME）** | 停止学习，接管所选游戏窗口并自主游玩。 | 只需观看；想让 Yuan 停止时，按下指定停止键。 |
| **睡觉（SLEEP）** | 停止实时观察，执行经验回放、记忆巩固、训练、模拟、评估和检查点保存。 | 正常使用键盘和鼠标；按停止键结束睡觉。 |

### 控制规则

- **默认停止键：** `ESC`。可以在界面中选择自定义按键。
- **游戏模式必须选择有效的游戏窗口。** 睡觉模式只要求运行环境准备就绪。
- 游戏或睡觉开始后，运行期间会锁定模式和窗口控制项。
- **游戏和睡觉均由用户主动停止。** Yuan 的设计规则是不自行暂停或结束这两种会话；指定的物理停止键是停止入口。
- 按下停止键后，当前会话结束，Yuan 返回学习模式。
- 睡觉是 Yuan 自己的学习与记忆巩固模式，**不会让 Windows 进入系统睡眠**。

```mermaid
flowchart TD
    A["运行 Yuan.exe"] --> B["准备本地运行环境<br/>下载 · 校验 · 解压 · 加载"]
    B --> C["准备就绪"]
    C --> L["自动开始学习"]
    L -->|"游戏 · 已选择有效窗口"| G["Yuan 自主玩游戏"]
    G -->|"物理停止键"| L
    L -->|"睡觉"| S["回放 · 训练 · 模拟 · 评估"]
    S -->|"物理停止键"| L

    A -.-> X["任何阶段均可请求黑匣子"]
    B -.-> X
    C -.-> X
    L -.-> X
    G -.-> X
    S -.-> X
    X --> Y["桌面 JSON<br/>≤ 0.01 GiB"]

    classDef prep fill:#10243A,stroke:#38BDF8,color:#E0F2FE;
    classDef ready fill:#12352F,stroke:#2DD4BF,color:#CCFBF1;
    classDef play fill:#172554,stroke:#818CF8,color:#EEF2FF;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF;
    classDef box fill:#3F2A18,stroke:#F59E0B,color:#FEF3C7;
    class A,B prep;
    class C,L ready;
    class G play;
    class S sleep;
    class X,Y box;
```

## 04 · 极简操作界面

Yuan 只保留最重要的操作：选择窗口、设置停止键、查看准备进度，以及选择运行模式。

```text
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  游戏窗口     [ 选择游戏窗口                                  ▼ ] │
│                                                                  │
│  停止键       [ ESC / 自定义按键                              ▼ ] │
│                                                                  │
│  当前进度     [████████████████████████████████████████] 已就绪  │
│                                                                  │
│  预计剩余时间 [ 0 秒 / 正在准备 / 等待网络 ]                     │
│                                                                  │
│                                                                  │
│                   [  游戏  ] [  睡觉  ] [ 黑匣子 ]                │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

*以上仅为布局示意。进度、阶段和剩余时间由运行环境实时提供，并非固定数值。*

界面会跟随 Windows 浅色 / 深色外观与高对比度设置，并适配显示器 DPI 缩放。

## 05 · 快速开始

1. 解压 Yuan 压缩包。
2. 运行 **`Yuan.exe`**。
3. 首次启动时，Yuan 会准备本地运行环境：下载缺失的运行依赖、校验文件、解压并加载推理环境。准备完成前，**游戏**和**睡觉**按钮不可用。
4. 准备就绪后，Yuan 自动开始学习。
5. 选择需要 Yuan 观察和游玩的游戏窗口。停止键可以保持默认 `ESC`，也可以设置为自定义按键。
6. 点击**游戏**，让 Yuan 自主游玩。按停止键结束游戏并返回学习。
7. 点击**睡觉**，让 Yuan 巩固经验并训练。按停止键结束睡觉并返回学习。
8. 需要诊断信息时，点击**黑匣子**。

**首次联网说明：** 如果本地尚无所需运行依赖，首次准备需要网络连接。某个下载源不可用时，Yuan 可以重试或切换已配置的来源；网络暂时不可用时，会等待并重试。

## 06 · 网络与硬件自适应

### 更快、更可靠的环境准备

- 根据实际连接表现选择下载源。
- 在下载源支持的情况下，使用并发分段下载。
- 下载失败时自动重试，并尽可能切换来源、续传未完成文件。
- 使用 **SHA-256** 校验下载资源，校验通过后才投入使用。
- 实时显示准备阶段、下载进度、速度和预计剩余时间。

### 根据设备状态调整

Yuan 会感知可用的系统信息，包括 CPU、GPU、内存、磁盘、网络、显示和电源状态，并据此调整工作负载。

- 在加速运行环境和设备可用时使用 **DirectML 加速**。
- 在资源受限或不支持加速的环境中，具备 **CPU 运行路径**。
- 根据系统压力动态调整工作进程、推理和视觉处理预算。

不对所有电脑作统一性能保证。硬件条件和系统当前负载会影响准备时间与实际游戏表现。

### 模型与运行依赖的区别

Yuan 的游戏智能策略和学习逻辑属于 Yuan 自身。首次启动下载的 Python、NumPy、ONNX Runtime / DirectML 等属于运行依赖，是执行库，**不是第三方游戏智能模型，也不是托管式决策服务**。

## 07 · 本地文件与工作目录

Yuan 会尽量将运行数据保存在解压后的应用目录中。如果该目录不可写，则回退到当前用户的缓存目录。桌面黑匣子是有意设置的例外。

首次启动后，工作目录通常会逐步形成以下结构：

```text
Yuan/
├── Yuan.exe
├── dev/                       # 开发源码与随包资源
├── runtime/                   # 下载并准备好的运行环境
├── models/
│   ├── yuan.sqlite3           # 本地学习与经验数据
│   └── pending/               # 待处理观测数据
├── yuan_sessions/             # 会话记录
└── yuan_settings.json         # 停止键设置
```

部分目录会在需要时才创建；运行环境目录的具体内容会随执行路径而变化。

## 08 · 黑匣子诊断

点击**黑匣子**，即可在 Windows 桌面生成 JSON 诊断文件。

```text
桌面/
└── Yuan_BlackBox_YYYYMMDD_HHMMSS*.json
```

<kbd>最大体积</kbd> **10,737,418 字节 · 0.01 GiB**

黑匣子的目标是在严格体积限制内保留尽可能丰富、有效的证据。根据当前会话，它可以包含：

- 构建版本、运行环境、会话模式、阶段和状态。
- 目标窗口证据、画面采集状态、视听覆盖情况与时序数据。
- 动作、输入提交、输入释放核验和画面响应测量。
- 错误、恢复事件、输入钩子状态和会话历史。
- 下载源诊断、硬件遥测和资源自适应记录。
- 模型身份、训练进度和可用的评估结果。

如果内容超过上限，会优先缩减低优先级证据和较早的细节，确保最终 JSON 不超过限制。适用的诊断文本还会隐藏本地绝对路径。

## 09 · 项目结构

提供的压缩包包含可运行程序，以及开发和离线模型 / 策略资源所需的文件。可联网下载的运行依赖由 Yuan 首次启动时准备；说明性文档单独交付。

```text
.
├── Yuan.exe
└── dev/
    ├── Go 源码                    # Windows UI、采集、输入、运行环境、诊断
    ├── Python 模块                # 感知、记忆、规划、策略、学习
    ├── *.npz / *.pyz              # 随包模型与控制器资源
    ├── *_test.go                  # Go 测试
    ├── test_*.py                  # Python 测试
    └── build_windows.ps1          # Windows 构建入口
```

## 10 · 使用说明

- **平台：** Windows 11 x64。
- **网络：** 首次准备时，需要联网获取本地缺失的运行依赖。
- **GPU：** 不强制要求专用 GPU；提供 CPU 运行路径。
- **游戏覆盖：** Yuan 面向通用游戏场景设计，但兼容性和表现会因游戏、窗口行为及硬件而异。
- **停止控制：** 启动游戏或睡觉前，请确认停止键设置；默认按键为 `ESC`。

---

<div align="center">
  <h2>Y U A N</h2>
  <p><strong>让观察成为理解，让理解成为行动。</strong></p>
  <p><strong>Turn observation into understanding. Turn understanding into action.</strong></p>
  <sub>Windows 11 x64 · Yuan-native · Local inference · General Game Agent</sub>
</div>
