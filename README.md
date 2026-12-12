<div align="center">
  <h1>Y U A N</h1>
  <p><strong>THE GENERAL GAME AGENT</strong></p>
  <p><strong>SEE THE GAME. LEARN THE WORLD. TAKE ACTION.</strong></p>
  <p>Local intelligence · Multimodal perception · Continuous learning</p>
  <p><strong>看见游戏 · 理解世界 · 自主行动 · 持续进化</strong></p>
  <p>
    <img src="https://img.shields.io/badge/PLATFORM-Windows_11_x64-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 11 x64" />
    <img src="https://img.shields.io/badge/INTELLIGENCE-Yuan_Native-6D5CE7?style=for-the-badge" alt="Yuan-native intelligence" />
    <img src="https://img.shields.io/badge/INFERENCE-LOCAL-0F766E?style=for-the-badge" alt="Local inference" />
    <img src="https://img.shields.io/badge/PERCEPTION-VISION_%2B_AUDIO-2563EB?style=for-the-badge" alt="Visual and audio perception" />
    <img src="https://img.shields.io/badge/CONTROL-KEYBOARD_%2B_MOUSE-7C3AED?style=for-the-badge" alt="Keyboard and mouse control" />
    <img src="https://img.shields.io/badge/BLACK_BOX-%E2%89%A40.01_GiB-C2410C?style=for-the-badge" alt="Black Box at most 0.01 GiB" />
  </p>
  <p>
    <a href="#english">ENGLISH</a> &nbsp;·&nbsp;
    <a href="#简体中文">简体中文</a>
  </p>
  <p><strong>OBSERVE → UNDERSTAND → PLAN → ACT → EVALUATE → LEARN</strong></p>
</div>

------------------------------------------------------------------------

<table>
  <tr>
    <td align="center" width="25%">
      <strong>🧠 LEARN</strong><br />
      <sub>Observe · Demonstrate · Remember</sub>
    </td>
    <td align="center" width="25%">
      <strong>🎮 GAME</strong><br />
      <sub>Plan · Control · Respond</sub>
    </td>
    <td align="center" width="25%">
      <strong>🌙 SLEEP</strong><br />
      <sub>Replay · Train · Consolidate</sub>
    </td>
    <td align="center" width="25%">
      <strong>🧾 BLACK BOX</strong><br />
      <sub>Inspect · Diagnose · Improve</sub>
    </td>
  </tr>
</table>

# English

## 01 · Meet Yuan

**Yuan** is a locally running, general-purpose game agent for **Windows
11 x64**.

It observes a selected game window, reads visual and audio signals, and
learns from real keyboard and mouse demonstrations. When the user is
ready, Yuan can take control of the selected game—or enter **Sleep** to
replay experience, consolidate memory and train its own policy.

> **The idea:** every frame is evidence, every action is an experiment,
> and every outcome can become experience.

### Three design principles

| Principle                     | In practice                                                                                                                                                                                       |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Yuan-native intelligence**  | Yuan's game-agent model, policy and learning pipeline belong to this project and run locally. Gameplay decisions do not depend on a hosted third-party LLM API or a third-party game-agent model. |
| **Closed-loop understanding** | Visuals, audio, goals, time, memory, actions and outcomes are connected into an ongoing feedback loop—not isolated screenshot prompts.                                                            |
| **User-controlled autonomy**  | Learning runs in the background. Game and Sleep begin only when requested, and remain active until the configured physical stop key is pressed.                                                   |

**Design ambition:** generalize across game genres and interaction
styles. Broad game coverage is the goal—not a guarantee of compatibility
with every title or victory against every opponent.

## 02 · Inside the agent

``` mermaid
flowchart LR
    subgraph SENSE["01 · OBSERVE"]
        V["Selected game window<br/>Visual frames"]
        A["Game audio"]
        H["Human keyboard + mouse<br/>demonstrations"]
    end

    subgraph THINK["02 · UNDERSTAND"]
        P["Multimodal<br/>perception"]
        W["World state · goals<br/>temporal memory"]
        D["Policy · planning<br/>action selection"]
    end

    subgraph PLAY["03 · INTERACT"]
        I["Keyboard + mouse<br/>output"]
        R["Visible response<br/>and outcome"]
    end

    V --> P
    A --> P
    H --> P
    P --> W --> D --> I --> R --> P

    subgraph CONSOLIDATE["04 · SLEEP / CONSOLIDATE"]
        M["Experience replay → Training<br/>Simulation → Evaluation → Checkpoints"]
    end
    W -. stored experience .-> M

    classDef sense fill:#10243A,stroke:#38BDF8,color:#E0F2FE,stroke-width:1.5px;
    classDef think fill:#172554,stroke:#818CF8,color:#EEF2FF,stroke-width:1.5px;
    classDef play fill:#12352F,stroke:#2DD4BF,color:#CCFBF1,stroke-width:1.5px;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF,stroke-width:1.5px;
    class V,A,H sense;
    class P,W,D think;
    class I,R play;
    class M sleep;
```

The next frame and sound become new evidence. Yuan compares what it
expected with what actually happened, then carries that experience into
future decisions and Sleep-time learning.

## 03 · Three operating modes

<table>
  <tr>
    <th width="16%">MODE</th>
    <th>WHAT YUAN DOES</th>
    <th>WHAT YOU DO</th>
  </tr>
  <tr>
    <td><strong>🧠 LEARNING</strong></td>
    <td>Observes the selected game window's visuals and audio; learns from your real keyboard and mouse demonstrations.</td>
    <td>Use your computer normally. Learning does not take over your keyboard or mouse.</td>
  </tr>
  <tr>
    <td><strong>🎮 GAME</strong></td>
    <td>Pauses learning and autonomously plays the selected game window.</td>
    <td>Watch Yuan play. Press the configured physical stop key when you want the session to end.</td>
  </tr>
  <tr>
    <td><strong>🌙 SLEEP</strong></td>
    <td>Stops live observation and works through experience replay, memory consolidation, training, simulation, evaluation and checkpoints.</td>
    <td>Keep using your keyboard and mouse normally. Press the stop key to wake Yuan.</td>
  </tr>
</table>

### The control contract

- **Default stop key:** `ESC`. Choose a custom key in the UI if
  preferred.
- **GAME requires a valid selected game window.** SLEEP only requires
  the local runtime to be ready.
- GAME and SLEEP controls are locked while a session is active.
- **Both modes are user-stopped:** Yuan is designed not to pause or end
  either session on its own. The configured physical stop key is the
  stop control.
- Pressing the stop key ends the active session and returns Yuan to
  Learning.
- **Sleep is Yuan's learning mode—not Windows system sleep.**

### The lifecycle

``` mermaid
flowchart TD
    A["Launch Yuan.exe"] --> B["Prepare local runtime<br/>Download · Verify · Unpack · Load"]
    B --> C["READY"]
    C --> L["LEARNING<br/>starts automatically"]
    L -->|"Click GAME + valid window"| G["GAME<br/>Yuan plays"]
    G -->|"Physical stop key"| L
    L -->|"Click SLEEP"| S["SLEEP<br/>Replay · Train · Evaluate"]
    S -->|"Physical stop key"| L

    A -.-> X["BLACK BOX can be requested"]
    B -.-> X
    C -.-> X
    L -.-> X
    G -.-> X
    S -.-> X
    X --> Y["Windows Desktop<br/>JSON · ≤ 0.01 GiB"]

    classDef prep fill:#10243A,stroke:#38BDF8,color:#E0F2FE;
    classDef ready fill:#12352F,stroke:#2DD4BF,color:#CCFBF1;
    classDef game fill:#172554,stroke:#818CF8,color:#EEF2FF;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF;
    classDef box fill:#3F2A18,stroke:#F59E0B,color:#FEF3C7;
    class A,B prep;
    class C,L ready;
    class G game;
    class S sleep;
    class X,Y box;
```

Before preparation completes, GAME and SLEEP are unavailable. Once the
runtime is ready, Yuan automatically enters Learning.

## 04 · Quick start

|  Step  | Do this                                                                                                                                                 |
|:------:|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **01** | Extract the Yuan distribution archive.                                                                                                                  |
| **02** | Run **`Yuan.exe`**.                                                                                                                                     |
| **03** | On first launch, Yuan prepares its local runtime: downloads missing dependencies, verifies files, unpacks packages and loads the inference environment. |
| **04** | When preparation is complete, Yuan automatically starts Learning.                                                                                       |
| **05** | Select the game window you want Yuan to observe and play. Keep `ESC` as the stop key or choose a custom key.                                            |
| **06** | Click **GAME**. Watch Yuan play; press the stop key to end the session and return to Learning.                                                          |
| **07** | Click **SLEEP** when you want Yuan to consolidate experience and train. Press the stop key to wake it.                                                  |
| **08** | Click **BLACK BOX** whenever you need a diagnostic report.                                                                                              |

**First-run network access:** required when runtime components are
missing locally. If a download source is unavailable, Yuan can retry or
switch to another configured source. If the connection is unavailable,
preparation waits and retries.

## 05 · Built to adapt

### Download pipeline · Less waiting, more resilience

- Ranks configured download sources using observed connection
  performance.
- Uses parallel ranged downloads when a source supports them.
- Retries failed transfers, switches sources when possible and resumes
  partial files.
- Verifies downloaded assets with **SHA-256** before use.
- Shows preparation stages, progress, transfer speed and estimated
  remaining time.

### Runtime adaptation · Work with the machine

Yuan monitors available system signals—including CPU, GPU, memory, disk,
network, display and power state—and adjusts its workload as conditions
change.

| Capability            | Behavior                                                                                            |
|-----------------------|-----------------------------------------------------------------------------------------------------|
| **DirectML**          | Uses GPU acceleration when the accelerated runtime and a compatible device are available.           |
| **CPU path**          | Provides a CPU execution path when GPU acceleration is unavailable or unsuitable.                   |
| **Adaptive budgets**  | Adjusts worker, inference, capture, perception and planning budgets in response to system pressure. |
| **Display awareness** | Adapts to observed game-window presentation and capture conditions.                                 |

Actual preparation time and gameplay performance depend on the machine,
game and current system load. There is no universal performance promise
for every PC.

### Yuan's model vs. runtime dependencies

Yuan's game-agent policy and learning logic are part of Yuan. The
distribution archive includes the project source and bundled
model/controller assets.

First-run downloads prepare execution dependencies such as **Python,
NumPy and ONNX Runtime / DirectML**, plus supporting packages. These are
runtime libraries—not third-party game-agent models or hosted
decision-making services.

## 06 · A focused desktop interface

The native Windows UI keeps the essential controls visible: game-window
selection, stop-key selection, preparation progress, estimated time and
the three main actions.

``` text
┌──────────────────────────────────────────────────────────────────────┐
│  Y U A N                                      LOCAL GAME INTELLIGENCE │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  GAME WINDOW   [ Select a game window                             ▼ ]│
│                                                                      │
│  STOP KEY      [ ESC / Custom key                                  ▼ ]│
│                                                                      │
│  PREPARATION   [██████████████████████████████████████████]  READY   │
│                                                                      │
│  STATUS        Runtime ready · Learning                              │
│  EST. TIME     0 seconds / Preparing / Waiting for network            │
│                                                                      │
│                                                                      │
│                   [   GAME   ] [   SLEEP   ] [ BLACK BOX ]            │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

*Illustrative layout only. Progress, stage and remaining-time values are
live runtime information—not fixed values.*

The interface follows Windows light/dark appearance and high-contrast
settings, and scales with display DPI.

## 07 · Local workspace

Yuan tries to keep its working data beside the extracted application. If
that folder is not writable, it falls back to the current user's cache
directory. The Desktop Black Box export is the intentional exception.

``` text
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

Some entries are created only when needed. Runtime contents vary with
the selected execution path.

## 08 · Black Box diagnostics

Click **BLACK BOX** to create a JSON diagnostic report directly on the
Windows Desktop.

``` text
Desktop/
└── Yuan_BlackBox_YYYYMMDD_HHMMSS*.json
```

<p align="center">
  <strong>HARD SIZE LIMIT</strong><br />
  <strong>10,737,418 bytes · 0.01 GiB</strong>
</p>

The report is designed to preserve as much useful evidence as possible
within the hard size limit. Depending on the session, it can include:

- Build and runtime identity, session mode, phase and status.
- Selected-window evidence, capture state, audiovisual coverage and
  timing.
- Actions, submitted inputs, input-release checks and visible-response
  measurements.
- Errors, recovery events, hook status and session history.
- Download-source diagnostics, hardware telemetry and adaptation
  history.
- Model identity, training progress and available evaluation results.

If the report approaches the limit, lower-priority evidence and older
details are compacted first. Diagnostic text also redacts local absolute
paths where applicable.

## 09 · What's in the distribution?

The supplied archive contains the runnable application plus the source
and bundled assets needed for Yuan's development and local agent
pipeline. Downloadable runtime packages and explanatory documents are
kept separate.

``` text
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

## 10 · Compatibility & expectations

- **Platform:** Windows 11 x64.
- **Network:** needed on first launch when required runtime components
  are not already cached.
- **GPU:** optional; a CPU execution path is available.
- **Game coverage:** designed for generalization across games, but
  compatibility and performance vary by title, window behavior and
  hardware.
- **Stop control:** confirm the stop key before starting GAME or SLEEP.
  The default is `ESC`.

------------------------------------------------------------------------

# 简体中文

## 01 · 认识 Yuan

**Yuan** 是一个运行于 **Windows 11 x64** 的本地通用游戏智能体。

它会观察用户选择的游戏窗口，理解画面与声音，并从用户真实的键盘、鼠标操作中学习。用户准备好后，Yuan
可以接管所选游戏自主游玩，也可以进入 **睡觉（Sleep）**
模式，回放经验、巩固记忆并训练自己的策略。

> **核心理念：**
> 每一帧都是证据，每一次操作都是实验，每一个结果都可以成为经验。

### 三个设计原则

| 原则               | 实际含义                                                                                                                    |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Yuan 自有智能**  | 游戏智能模型、策略与学习流程属于 Yuan 项目自身，并在本机运行。游戏决策不依赖托管式第三方大模型 API 或第三方游戏智能体模型。 |
| **真实反馈闭环**   | 将画面、声音、目标、时间、记忆、动作和结果连接起来，而不是把每张截图当作互不相关的提示词。                                  |
| **用户掌控自主权** | Yuan 在后台学习；只有用户主动启动时才进入游戏或睡觉模式，并持续运行，直到用户按下指定的物理停止键。                         |

**设计目标：** 尽可能适应不同游戏类型与交互方式。跨游戏泛化是 Yuan
的追求，但不代表保证兼容所有游戏或击败所有对手。

## 02 · 智能体内部如何工作

``` mermaid
flowchart LR
    subgraph SENSE["01 · 观察"]
        V["所选游戏窗口<br/>视觉画面"]
        A["游戏声音"]
        H["用户键盘 + 鼠标<br/>操作示范"]
    end

    subgraph THINK["02 · 理解"]
        P["多模态<br/>感知"]
        W["世界状态 · 目标<br/>时序记忆"]
        D["策略 · 规划<br/>动作选择"]
    end

    subgraph PLAY["03 · 交互"]
        I["键盘 + 鼠标<br/>输出"]
        R["可见响应<br/>与结果"]
    end

    V --> P
    A --> P
    H --> P
    P --> W --> D --> I --> R --> P

    subgraph CONSOLIDATE["04 · 睡觉 / 巩固"]
        M["经验回放 → 训练<br/>模拟 → 评估 → 检查点"]
    end
    W -. 已保存的经验 .-> M

    classDef sense fill:#10243A,stroke:#38BDF8,color:#E0F2FE,stroke-width:1.5px;
    classDef think fill:#172554,stroke:#818CF8,color:#EEF2FF,stroke-width:1.5px;
    classDef play fill:#12352F,stroke:#2DD4BF,color:#CCFBF1,stroke-width:1.5px;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF,stroke-width:1.5px;
    class V,A,H sense;
    class P,W,D think;
    class I,R play;
    class M sleep;
```

游戏的新画面与声音会成为下一轮决策的新证据。Yuan
会结合预期与实际结果，并将经验带入后续决策以及睡觉模式中的学习过程。

## 03 · 三种运行模式

<table>
  <tr>
    <th width="16%">模式</th>
    <th>Yuan 做什么</th>
    <th>用户做什么</th>
  </tr>
  <tr>
    <td><strong>🧠 学习</strong></td>
    <td>观察所选游戏窗口的画面和声音，并从用户真实的键盘、鼠标操作示范中学习。</td>
    <td>正常使用电脑。学习期间不会接管用户的键盘和鼠标。</td>
  </tr>
  <tr>
    <td><strong>🎮 游戏</strong></td>
    <td>暂停学习，接管所选游戏窗口并自主游玩。</td>
    <td>观看 Yuan 游玩。想结束会话时，按下指定的物理停止键。</td>
  </tr>
  <tr>
    <td><strong>🌙 睡觉</strong></td>
    <td>停止实时观察，执行经验回放、记忆巩固、训练、模拟、评估和检查点保存。</td>
    <td>正常使用键盘和鼠标。按下停止键即可唤醒 Yuan。</td>
  </tr>
</table>

### 控制规则

- **默认停止键：** `ESC`。也可以在界面中选择自定义按键。
- **游戏模式必须选择有效的游戏窗口。**
  睡觉模式只要求本地运行环境准备就绪。
- 游戏和睡觉会话运行期间，模式控制项会被锁定。
- **两种模式均由用户主动停止：** Yuan
  的设计规则是不自行暂停或结束游戏、睡觉会话；指定的物理停止键是停止入口。
- 按下停止键后，当前会话结束，Yuan 返回学习模式。
- **睡觉是 Yuan 自己的学习模式，不会让 Windows 进入系统睡眠。**

### 运行生命周期

``` mermaid
flowchart TD
    A["运行 Yuan.exe"] --> B["准备本地运行环境<br/>下载 · 校验 · 解压 · 加载"]
    B --> C["准备就绪"]
    C --> L["学习模式<br/>自动开始"]
    L -->|"点击游戏 + 已选择有效窗口"| G["游戏模式<br/>Yuan 自主游玩"]
    G -->|"物理停止键"| L
    L -->|"点击睡觉"| S["睡觉模式<br/>回放 · 训练 · 评估"]
    S -->|"物理停止键"| L

    A -.-> X["任何阶段均可请求黑匣子"]
    B -.-> X
    C -.-> X
    L -.-> X
    G -.-> X
    S -.-> X
    X --> Y["Windows 桌面<br/>JSON · ≤ 0.01 GiB"]

    classDef prep fill:#10243A,stroke:#38BDF8,color:#E0F2FE;
    classDef ready fill:#12352F,stroke:#2DD4BF,color:#CCFBF1;
    classDef game fill:#172554,stroke:#818CF8,color:#EEF2FF;
    classDef sleep fill:#3B234F,stroke:#D8B4FE,color:#FAF5FF;
    classDef box fill:#3F2A18,stroke:#F59E0B,color:#FEF3C7;
    class A,B prep;
    class C,L ready;
    class G game;
    class S sleep;
    class X,Y box;
```

本地运行环境准备完成前，游戏和睡觉按钮不可用。准备就绪后，Yuan
会自动进入学习模式。

## 04 · 快速开始

|  步骤  | 操作                                                                                   |
|:------:|----------------------------------------------------------------------------------------|
| **01** | 解压 Yuan 分发压缩包。                                                                 |
| **02** | 运行 **`Yuan.exe`**。                                                                  |
| **03** | 首次启动时，Yuan 会准备本地运行环境：下载缺失依赖、校验文件、解压资源并加载推理环境。  |
| **04** | 准备完成后，Yuan 自动开始学习。                                                        |
| **05** | 选择需要 Yuan 观察和游玩的游戏窗口。停止键可以保持默认 `ESC`，也可以设置为自定义按键。 |
| **06** | 点击**游戏**。观看 Yuan 游玩；按停止键结束会话并返回学习。                             |
| **07** | 点击**睡觉**，让 Yuan 巩固经验并训练。按停止键即可唤醒。                               |
| **08** | 需要诊断报告时，点击**黑匣子**。                                                       |

**首次联网说明：**
如果本地缺少运行依赖，首次准备需要网络连接。某个下载源不可用时，Yuan
可以重试或切换其他已配置来源；网络暂时不可用时，会等待并重试。

## 05 · 为自适应而设计

### 下载流程 · 尽可能减少等待

- 根据实际连接表现评估并排序下载源。
- 在下载源支持的情况下，使用并发分段下载。
- 下载失败时自动重试，并尽可能切换来源、续传未完成文件。
- 使用 **SHA-256** 校验下载资源，校验通过后才投入使用。
- 显示准备阶段、下载进度、传输速度和预计剩余时间。

### 运行自适应 · 与设备协同

Yuan 会感知可用的系统信息，包括
CPU、GPU、内存、磁盘、网络、显示和电源状态，并根据环境变化调整工作负载。

| 能力         | 工作方式                                                   |
|--------------|------------------------------------------------------------|
| **DirectML** | 加速运行环境和兼容设备可用时，使用 GPU 加速。              |
| **CPU 路径** | GPU 加速不可用或不适合当前环境时，提供 CPU 执行路径。      |
| **动态预算** | 根据系统压力调整工作进程、推理、采集、视觉处理和规划预算。 |
| **显示感知** | 根据游戏窗口的实际呈现与采集情况进行适配。                 |

实际准备时间和游戏表现取决于设备、游戏以及系统当前负载，不对所有电脑作统一性能保证。

### Yuan 模型与运行依赖

Yuan 的游戏智能策略和学习逻辑属于 Yuan
自身。分发压缩包包含项目源码以及随包提供的模型、控制器资源。

首次启动下载的 **Python、NumPy、ONNX Runtime / DirectML**
及其支持包属于执行环境依赖，是运行库，**不是第三方游戏智能模型，也不是托管式决策服务**。

## 06 · 专注操作的桌面界面

原生 Windows
界面将最重要的操作集中呈现：选择游戏窗口、选择停止键、查看准备进度和预计剩余时间，以及三个主要操作按钮。

``` text
┌──────────────────────────────────────────────────────────────────────┐
│  Y U A N                                      本地游戏智能体          │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  游戏窗口     [ 选择游戏窗口                                      ▼ ]│
│                                                                      │
│  停止键       [ ESC / 自定义按键                                  ▼ ]│
│                                                                      │
│  准备进度     [██████████████████████████████████████████]  已就绪  │
│                                                                      │
│  当前状态     运行环境就绪 · 正在学习                                │
│  预计剩余     0 秒 / 正在准备 / 等待网络                              │
│                                                                      │
│                                                                      │
│                    [   游戏   ] [   睡觉   ] [ 黑匣子 ]               │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

*以上仅为布局示意。进度、阶段和剩余时间由运行环境实时提供，并非固定数值。*

界面会跟随 Windows 浅色 / 深色外观与高对比度设置，并适配显示器 DPI
缩放。

## 07 · 本地工作目录

Yuan
会尽量将运行数据保存在解压后的应用目录中。如果该目录不可写，则回退到当前用户的缓存目录。桌面黑匣子是有意设置的例外。

``` text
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

点击**黑匣子**，即可在 Windows 桌面生成 JSON 诊断报告。

``` text
桌面/
└── Yuan_BlackBox_YYYYMMDD_HHMMSS*.json
```

<p align="center">
  <strong>严格体积上限</strong><br />
  <strong>10,737,418 字节 · 0.01 GiB</strong>
</p>

黑匣子的目标是在严格体积限制内保留尽可能丰富、有效的证据。根据当前会话，它可以包含：

- 构建版本、运行环境、会话模式、阶段和状态。
- 目标窗口证据、画面采集状态、视听覆盖情况与时序数据。
- 动作、输入提交、输入释放核验和画面响应测量。
- 错误、恢复事件、输入钩子状态和会话历史。
- 下载源诊断、硬件遥测和资源自适应记录。
- 模型身份、训练进度和可用的评估结果。

如果报告接近体积上限，会优先压缩低优先级证据和较早的细节，确保最终 JSON
不超过限制。适用的诊断文本还会隐藏本地绝对路径。

## 09 · 分发包内容

提供的压缩包包含可运行程序，以及 Yuan
开发和本地智能流程所需的源码与随包资源。可联网下载的运行依赖和说明性文档单独处理。

``` text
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

## 10 · 兼容性与预期

- **平台：** Windows 11 x64。
- **网络：** 首次准备时，如果本地缺少所需运行依赖，则需要联网获取。
- **GPU：** 不强制要求专用 GPU；提供 CPU 运行路径。
- **游戏覆盖：**
  面向通用游戏场景设计，但兼容性和表现会因游戏、窗口行为及硬件而异。
- **停止控制：** 启动游戏或睡觉前，请确认停止键设置；默认按键为 `ESC`。

------------------------------------------------------------------------

<div align="center">
  <h2>Y U A N</h2>
  <p><strong>Turn observation into understanding. Turn understanding into action.</strong></p>
  <p><strong>让观察成为理解，让理解成为行动。</strong></p>
  <sub>Windows 11 x64 · Yuan-native intelligence · Local inference · General Game Agent</sub>
</div>
