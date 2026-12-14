<h1 align="center"><a name="yuan"></a>Yuan · 游戏智能体</h1>

<p align="center">
  <strong>LOCAL GAME AGENT</strong> &nbsp; / &nbsp; <code>Windows 11 x64</code>
</p>
<p align="center">
  <a href="#简体中文"><strong>简体中文</strong></a> &nbsp; · &nbsp;
  <a href="#english"><strong>English</strong></a>
</p>

```mermaid
flowchart LR
    accTitle: Yuan · 本地游戏智能体
    accDescr: Yuan observes the selected game, listens to its audio and learns from your keyboard and mouse. You start Game or Sleep with a click.
    subgraph deck[" "]
      direction LR
      V("▣　画面　VISION") --> Y((("YUAN")))
      A("◍　声音　AUDIO") --> Y
      K("✥　示范　INPUT") --> Y
      Y --> L(["学习　LEARN"])
      Y --> G(["游戏　GAME"])
      Y --> S(["睡觉　SLEEP"])
    end
    style deck fill:#0B111E,stroke:#26344D,stroke-width:2px,rx:18px,ry:18px
    classDef core fill:#0A282C,stroke:#5FDEC0,stroke-dasharray:35 5 4 5,stroke-dashoffset:490,animation:dash 40s linear infinite,stroke-width:2px,text-shadow:0px 0px 8px #29E7B4,color:#C8FFF2,font-size:57px,font-weight:900
    classDef source fill:#131F34,stroke:#334E70,color:#CBE0FF,font-size:17px,font-weight:600
    classDef mint fill:#5FDEC0,stroke:#5FDEC0,color:#071C1D,font-size:19px,font-weight:bold
    classDef blue fill:#86B5FF,stroke:#86B5FF,color:#0B1C3B,font-size:19px,font-weight:bold
    classDef lilac fill:#C0A8FF,stroke:#C0A8FF,color:#241247,font-size:19px,font-weight:bold
    class Y core
    class V,A,K source
    class L mint
    class G blue
    class S lilac
    linkStyle 0,1,2 stroke:#84A3CC,stroke-width:2px,stroke-dasharray:6 6,stroke-dashoffset:600,animation:dash 32s linear infinite
    linkStyle 3 stroke:#5FDEC0,stroke-width:3px,stroke-dasharray:11 5,stroke-dashoffset:800,animation:dash 32s linear infinite
    linkStyle 4 stroke:#86B5FF,stroke-width:3px,stroke-dasharray:11 5,stroke-dashoffset:800,animation:dash 32s linear infinite
    linkStyle 5 stroke:#C0A8FF,stroke-width:3px,stroke-dasharray:11 5,stroke-dashoffset:800,animation:dash 32s linear infinite
```

<p align="center">
  <strong>你玩，Yuan 学。点「游戏」，换它上场。</strong><br>
  Yuan learns as you play. Click <strong>游戏</strong> to hand over control.<br>
  <sub>默认停止键 &nbsp; / &nbsp; DEFAULT STOP KEY</sub> &nbsp; <kbd>ESC</kbd>
</p>

## 简体中文

[上手](#01-快速开始) · [模式](#02-模式切换) · [接球示例](#03-一次接球) · [运行环境](#04-运行环境) · [黑匣子](#05-黑匣子)

**Yuan** 是运行在 Windows 11 x64 上的本地通用游戏智能体。它把所选游戏窗口的画面、声音和你的键鼠操作按时间对齐，学习每个动作带来的变化，再用自己的模型决定下一步。

### 01 快速开始

1. **启动 Yuan**。从压缩包中单独解压 `Yuan.exe` 到可写文件夹，双击运行。
2. **等待就绪**。Yuan 会联网下载缺失的运行库，校验、解压并加载。准备期间，**游戏** 和 **睡觉** 按钮不可用。就绪后，Yuan 自动开始学习。
3. **选中游戏窗口**。打开游戏，在 Yuan 的 **窗口** 列表中选中它。确认 **停止键** 后，切回游戏，照常操作。
4. **选择下一步**。点击 **游戏** 让 Yuan 接手，或点击 **睡觉** 让它回放经验、训练策略。两个按钮都不点，Yuan 就继续在后台学习。

> [!IMPORTANT]
> **按实体停止键即可结束游戏或睡觉，默认是 <kbd>ESC</kbd>。** 如需换键，在 **停止键** 列表中选择 **自定义按键…**，按下并松开新键。之后以界面显示的按键为准。

### 02 模式切换

```mermaid
flowchart LR
    accTitle: 从学习进入游戏或睡觉，再用停止键返回
    accDescr: 准备就绪后自动学习。由你点击游戏或睡觉，按下已设置的实体停止键后返回学习。
    subgraph ctl[" "]
        direction LR
        L(["就绪 · 自动学习"]) --> G("点击游戏 · 自主游玩")
        L --> S("点击睡觉 · 回放训练")
        G --> R[["按下停止键"]]
        S --> R
        R -.-> L
    end
    style ctl fill:#0B111E,stroke:#26344D,stroke-width:2px,rx:18px,ry:18px
    style L fill:#5FDEC0,stroke:#5FDEC0,color:#071C1D,font-size:18px,font-weight:bold
    style G fill:#152C50,stroke:#86B5FF,color:#ADCEFF,font-size:17px,font-weight:bold
    style S fill:#291E48,stroke:#C0A8FF,color:#DECCFF,font-size:17px,font-weight:bold
    style R fill:#1B273B,stroke:#BFD5F3,color:#F0F7FF,font-size:17px,font-weight:bold
    linkStyle 0,2 stroke:#86B5FF,stroke-width:2px
    linkStyle 1,3 stroke:#C0A8FF,stroke-width:2px
    linkStyle 4 stroke:#5FDEC0,stroke-width:3px,stroke-dasharray:6 6,stroke-dashoffset:600,animation:dash 28s linear infinite
```

| 模式 | 键鼠 | Yuan 的任务 |
| :---: | :---: | :--- |
| 🟢 **学习** | 你 | 在后台学习，观察你在所选窗口中的操作。 |
| 🔵 **游戏** | Yuan | 停止后台学习，接管选定的游戏窗口。 |
| 🟣 **睡觉** | 你 | 停止实时观察，回放经验，训练并评估策略。 |

**游戏需要有效的游戏窗口。** Yuan 接手后，你只需观看。**睡觉时无需选择窗口**，也不会让 Windows 进入睡眠。学习和睡觉时，你都可以照常使用键鼠。

只有你点击 **游戏** 或 **睡觉**，Yuan 才会离开学习模式。两个按钮随即锁定。按下停止键前，Yuan 会持续玩游戏或训练。会话保存完成后，按钮解锁，Yuan 自动恢复学习。

### 03 一次接球

球正往右下方落。你轻点 <kbd>→</kbd>，挡板向右挪了一小段。下次球落得更远时，Yuan 该按住方向键多久？

```mermaid
flowchart LR
    accTitle: 一次接球中的观察、判断与反馈
    accDescr: 学习时，Yuan 把你的示范存为经验。游戏时，它预测落点，移动挡板，核对位置。睡觉时回放经验并训练。
    subgraph sim[" "]
        direction LR
        V("球的轨迹") --> P("预判落点")
        P --> A(["移动挡板"])
        A --> R("核对位置")
        R -.-> P
        K("你的示范") --> M[("本地经验")]
        M --> T("回放与训练")
        M -.-> P
    end
    style sim fill:#0B111E,stroke:#26344D,stroke-width:2px,rx:18px,ry:18px
    classDef data fill:#1A2B46,stroke:#47658D,color:#DEEBFF,font-size:17px
    classDef state fill:#103933,stroke:#5FDEC0,color:#99FCE2,font-size:17px
    classDef active fill:#152C50,stroke:#86B5FF,color:#ACCFFF,font-size:17px
    class V,K data
    class M state
    class P,R active
    style A fill:#86B5FF,stroke:#86B5FF,color:#0B1C3B,font-weight:bold,font-size:17px
    style T fill:#291E48,stroke:#C0A8FF,color:#DECCFF,font-size:17px
    linkStyle default stroke:#89A2C5,stroke-width:2px
    linkStyle 4,6 stroke:#5FDEC0,stroke-width:2px
    linkStyle 3 stroke:#86B5FF,stroke-width:3px,stroke-dasharray:7 5,stroke-dashoffset:600,animation:dash 30s linear infinite
    linkStyle 5 stroke:#C0A8FF,stroke-width:2px
```

- **你示范时**，Yuan 会记录按键时机，把它与前后的画面和声音对应起来。
- **轮到 Yuan 时**，它结合球的轨迹、目标和记忆预判落点，移动挡板，再根据下一帧的位置偏差调整动作。
- **睡觉时**，Yuan 可以回放这一段，模拟其他动作，评估策略并保存训练检查点。

这是一个简化示例。Yuan 以跨游戏学习为目标，实际兼容性与表现因游戏、窗口显示方式、硬件和系统负载而异。

### 04 运行环境

在 **当前进度** 查看 Yuan 正在做什么。准备期间还会显示下载速度和 **预计剩余时间**。

<table align="center">
  <tr><th colspan="3" align="left">Yuan &nbsp; <sub>界面示意 · 已选中游戏窗口</sub></th></tr>
  <tr><td>窗口</td><td colspan="2">示例游戏 &nbsp; ▾</td></tr>
  <tr><td>停止键</td><td colspan="2"><kbd>ESC</kbd> &nbsp; ▾</td></tr>
  <tr><td>当前进度</td><td colspan="2"><strong>100%</strong> · CPU 就绪，学习所选窗口</td></tr>
  <tr><td>预计剩余时间</td><td colspan="2">0 秒</td></tr>
  <tr>
    <td align="center" width="38%">🔵 <strong>游戏</strong></td>
    <td align="center" width="27%">🟣 <strong>睡觉</strong></td>
    <td align="center" width="35%">🟠 <strong>黑匣子</strong></td>
  </tr>
</table>

界面会跟随 Windows 的浅色、深色和高对比度设置，并适配 DPI 缩放。

<details>
<summary><strong>界面提示</strong>　·　等待联网、窗口失效或目录不可写时怎么办？</summary>

| 看到的提示 | 接下来怎么做 |
| :--- | :--- |
| 等待联网 | 恢复网络连接，Yuan 会继续尝试获取缺失的文件。 |
| CPU 就绪 / DirectML 就绪 | 运行环境已可用。选中目标窗口即可示范，点击 **游戏** 才会交出控制。 |
| 请选择目标窗口，然后点击游戏 | 在 **窗口** 列表中选中仍在运行的游戏，再点击 **游戏**。 |
| 请将 Yuan.exe 移至可写文件夹 | 把程序移到你有写入权限的文件夹，重新打开。 |
| 正在保存会话 | 等待保存完成，Yuan 会恢复学习。 |

</details>

<details>
<summary><strong>下载与推理</strong>　·　联网下载什么？没有独立显卡能用吗？</summary>

- **运行库**包括 Python、NumPy 和按需安装的 ONNX Runtime / DirectML 等。Yuan 使用自己的游戏模型，无需调用托管的大模型 API。
- **下载**时，Yuan 会根据连接表现选择来源，在支持分段时并行传输。下载中断后会自动重试，并尽可能续传或切换来源。文件通过 SHA-256 校验后才会使用。
- **本地推理**支持 CPU，无需独立显卡。设备兼容且加速运行库可用时，Yuan 可通过 DirectML 使用 GPU。
- **资源调度**会参考 CPU、GPU、内存、磁盘、网络、显示和电源状态，动态调整采集频率以及推理、感知、规划和训练的工作量。

</details>

<details>
<summary><strong>本地文件</strong>　·　运行数据和随包源码分别在哪？</summary>

除导出到桌面的黑匣子外，Yuan 的工作文件都放在 `Yuan.exe` 所在目录下，按需创建。

| 路径 | 内容 |
| :--- | :--- |
| `runtime/` | 下载并解压的运行环境 |
| `models/yuan.sqlite3` | 学习记录与本地经验 |
| `models/pending/` | 等待处理的观测数据 |
| `yuan_sessions/` | 会话记录 |
| `yuan_settings.json` | 保存的停止键设置 |

压缩包另附 `dev/`，用于开发。Go 源码负责 Windows 界面、采集、输入、运行环境和诊断，Python 模块负责感知、记忆、规划与学习。目录还包含 `.npz` 模型资源、Go 与 Python 测试、`package_files.json` 清单和 Windows 构建脚本 `build_windows.ps1`。

</details>

### 05 黑匣子

点击 **黑匣子**，Yuan 会在 Windows 桌面生成一份 JSON 诊断报告。准备期间或会话中也可以导出，当前模式保持不变。

<p align="center">
  <strong>🟠 Windows 桌面　·　JSON　·　≤ 0.01 GiB</strong><br>
  <code>Yuan_BlackBox_YYYYMMDD_HHMMSS*.json</code><br>
  <sub>每份最多 10,737,418 字节</sub>
</p>

<details>
<summary><strong>按问题查报告</strong>　·　下载、键鼠响应与训练</summary>

| 想查什么 | 在 JSON 中搜索 |
| :--- | :--- |
| 启动卡在哪一步？ | `runtime_stages`、`asset_downloads` |
| 窗口画面和声音采集正常吗？ | `last_capture_error`、`model_audio_coverage` |
| 上一次提交了什么输入？ | `last_receipt`、`submitted_input_events` |
| 从操作到画面变化用了多久？ | `stage_latency` 下的 `input_to_visible_change` |
| 按停止键后多久交还控制？ | `input_release`、`stop_to_release_ms` |
| 睡觉时回放和训练了多少？ | `sleep_replayed_actions`、`model_upgrade_steps`、`sleep_training` |
| 之前发生过什么？ | `session_history`、`last_fault`、`adaptation_history` |

报告还可包含构建版本、设备状态、输入监听、模型标识和评估结果。字段随会话而异。接近上限时，Yuan 优先精简较早的记录和低优先级细节。

</details>

> **分享前请检查内容。** Yuan 会在部分诊断文本中隐藏本机绝对路径。报告仍可能包含游戏画面、进程名称和操作记录。

<p align="right"><a href="#简体中文">↑ 中文导航</a> &nbsp; · &nbsp; <a href="#english">English ↓</a></p>

---

## English

[Start](#01-quick-start) · [Modes](#02-controls) · [Example](#03-a-paddle-game) · [Runtime](#04-runtime) · [Black Box](#05-black-box)

**Yuan** is a general-purpose game agent for Windows 11 x64. It learns what your actions do by matching your keyboard and mouse input to video and audio from a selected game window. Its own model runs locally and decides what to do next.

### 01 Quick start

1. **Start Yuan.** You only need `Yuan.exe` from the archive. Extract it to a writable folder and double-click it.
2. **Let Yuan prepare the runtime.** It downloads any missing components, verifies and unpacks them, then loads the model. **游戏** (Game) and **睡觉** (Sleep) are unavailable during preparation. Learning starts automatically when Yuan is ready.
3. **Choose a window and check the stop key.** Open the game, select it under **窗口** (Window), then bring the game to the foreground. Play as usual to demonstrate your moves.
4. **Choose who plays.** Click **游戏** to let Yuan play or **睡觉** to start replay and training. Yuan keeps learning in the background until you choose a mode.

> [!IMPORTANT]
> **The default stop key is <kbd>ESC</kbd>.** Check **停止键** (Stop key) before starting. To change it, select **自定义按键…**, then press and release the new key. Use that physical key to end either session.

### 02 Controls

```mermaid
flowchart LR
    accTitle: Start Game or Sleep and return to Learning
    accDescr: Yuan starts in Learning. Click Game or Sleep, then press the physical stop key to return to Learning.
    subgraph ctl[" "]
        direction LR
        L(["Learning"]) --> G("Game · Yuan plays")
        L --> S("Sleep · Yuan trains")
        G --> R[["Press the stop key"]]
        S --> R
        R -.-> L
    end
    style ctl fill:#0B111E,stroke:#26344D,stroke-width:2px,rx:18px,ry:18px
    style L fill:#5FDEC0,stroke:#5FDEC0,color:#071C1D,font-size:18px,font-weight:bold
    style G fill:#152C50,stroke:#86B5FF,color:#ADCEFF,font-size:17px,font-weight:bold
    style S fill:#291E48,stroke:#C0A8FF,color:#DECCFF,font-size:17px,font-weight:bold
    style R fill:#1B273B,stroke:#BFD5F3,color:#F0F7FF,font-size:17px,font-weight:bold
    linkStyle 0,2 stroke:#86B5FF,stroke-width:2px
    linkStyle 1,3 stroke:#C0A8FF,stroke-width:2px
    linkStyle 4 stroke:#5FDEC0,stroke-width:3px,stroke-dasharray:6 6,stroke-dashoffset:600,animation:dash 28s linear infinite
```

| Mode | Input | What Yuan does |
| :---: | :---: | :--- |
| 🟢 **Learn** | You | Learns from what you do in the selected window. |
| 🔵 **Game** | Yuan | Stops background learning and plays the game. |
| 🟣 **Sleep** | You | Stops watching, replays experience and trains its policy. |

**Game requires a valid game window.** Once Yuan takes over, watch it play. **Sleep works without a selected window** and leaves Windows running. You can use your keyboard and mouse normally during Learning and Sleep.

Yuan enters Game or Sleep only when you click the corresponding button. Both buttons lock and the session continues until you press the stop key. Once Yuan saves the session, both buttons unlock and Learning resumes automatically.

### 03 A paddle game

A ball is falling to the right. You tap <kbd>→</kbd> and the paddle slides a few pixels. To catch the next ball, Yuan needs to learn how long to hold the key to move the right distance.

```mermaid
flowchart LR
    accTitle: How Yuan positions a paddle
    accDescr: Demonstrations help inform predictions. Yuan moves the paddle and checks its position again. Sleep replays past experience.
    subgraph sim[" "]
        direction LR
        V("Ball path") --> P("Predict")
        P --> A(["Move paddle"])
        A --> R("Check position")
        R -.-> P
        K("Your inputs") --> M[("Memory")]
        M --> T("Replay and train")
        M -.-> P
    end
    style sim fill:#0B111E,stroke:#26344D,stroke-width:2px,rx:18px,ry:18px
    classDef data fill:#1A2B46,stroke:#47658D,color:#DEEBFF,font-size:17px
    classDef state fill:#103933,stroke:#5FDEC0,color:#99FCE2,font-size:17px
    classDef active fill:#152C50,stroke:#86B5FF,color:#ACCFFF,font-size:17px
    class V,K data
    class M state
    class P,R active
    style A fill:#86B5FF,stroke:#86B5FF,color:#0B1C3B,font-weight:bold,font-size:17px
    style T fill:#291E48,stroke:#C0A8FF,color:#DECCFF,font-size:17px
    linkStyle default stroke:#89A2C5,stroke-width:2px
    linkStyle 4,6 stroke:#5FDEC0,stroke-width:2px
    linkStyle 3 stroke:#86B5FF,stroke-width:3px,stroke-dasharray:7 5,stroke-dashoffset:600,animation:dash 30s linear infinite
    linkStyle 5 stroke:#C0A8FF,stroke-width:2px
```

- **When you play**, Yuan pairs each input with the game frames and sounds around it.
- **When Yuan plays**, it uses the ball’s path and past experience to predict where the ball will land. It moves the paddle, checks the next frame and adjusts the position again if needed.
- **During Sleep**, Yuan can replay that sequence, simulate other moves, evaluate its policy and save a checkpoint.

This is a simplified example. Yuan aims to learn across games. Compatibility and performance vary with the game, how its window renders, your hardware and system load.

### 04 Runtime

**当前进度** shows the current task. During preparation, the interface also shows transfer speed and **预计剩余时间** (estimated time left).

<table align="center">
  <tr><th colspan="3" align="left">Yuan &nbsp; <sub>Example · Game window selected</sub></th></tr>
  <tr><td>窗口</td><td colspan="2">示例游戏 &nbsp; ▾</td></tr>
  <tr><td>停止键</td><td colspan="2"><kbd>ESC</kbd> &nbsp; ▾</td></tr>
  <tr><td>当前进度</td><td colspan="2"><strong>100%</strong> · CPU 就绪，学习所选窗口</td></tr>
  <tr><td>预计剩余时间</td><td colspan="2">0 秒</td></tr>
  <tr>
    <td align="center" width="38%">🔵 <strong>游戏</strong></td>
    <td align="center" width="27%">🟣 <strong>睡觉</strong></td>
    <td align="center" width="35%">🟠 <strong>黑匣子</strong></td>
  </tr>
</table>

The interface follows Windows light, dark and high-contrast settings and scales with display DPI.

<details>
<summary><strong>Status guide</strong> · Network, window selection and folder access</summary>

| On screen | What to do |
| :--- | :--- |
| 等待联网 | Reconnect to the network. Yuan will retry missing downloads. |
| CPU 就绪 / DirectML 就绪 | Ready. Select a window to demonstrate moves. Click **游戏** to hand over control. |
| 请选择目标窗口，然后点击游戏 | Select a running game under **窗口**, then click **游戏** again. |
| 请将 Yuan.exe 移至可写文件夹 | Move the executable to a writable folder and reopen it. |
| 正在保存会话 | Wait for the save to finish. Learning will resume automatically. |

</details>

<details>
<summary><strong>Downloads and inference</strong> · Runtime libraries, CPU and DirectML</summary>

- **Dependencies** include Python, NumPy and, when needed, ONNX Runtime / DirectML. Yuan uses its own game model and requires no hosted language model API.
- **Downloads** use responsive sources and fetch multiple file segments in parallel when supported. Yuan retries interrupted transfers, resumes partial files or switches sources when possible, and verifies downloads with SHA-256 before use.
- **Inference** runs on CPU or, with a compatible device and runtime, on GPU through DirectML. A dedicated GPU is optional.
- **Workload** adapts to CPU, GPU, memory, disk, network, display and power conditions. Yuan adjusts capture frequency, inference, perception, planning and training accordingly.

</details>

<details>
<summary><strong>Local files</strong> · Working data and development files</summary>

Yuan creates working files next to `Yuan.exe` as needed. The Black Box report goes to the Desktop.

| Path | Use |
| :--- | :--- |
| `runtime/` | Local runtime files |
| `models/yuan.sqlite3` | Play data and memory |
| `models/pending/` | Queued data |
| `yuan_sessions/` | Session logs |
| `yuan_settings.json` | Saved stop key |

The archive also includes `dev/` for development. Go handles the Windows UI, capture, input, runtime and diagnostics. Python modules cover perception, memory, planning and learning. The folder includes `.npz` model assets, Go and Python tests, the `package_files.json` manifest and the `build_windows.ps1` Windows build script.

</details>

### 05 Black Box

Click **黑匣子** (Black Box) to save a JSON report to the Windows Desktop. You can export during preparation or an active session without changing modes.

<p align="center">
  <strong>🟠 Windows Desktop · JSON · ≤ 0.01 GiB</strong><br>
  <code>Yuan_BlackBox_YYYYMMDD_HHMMSS*.json</code><br>
  <sub>Maximum 10,737,418 bytes per report</sub>
</p>

<details>
<summary><strong>Find a field</strong> · Startup, controls and training</summary>

- **Startup** — `runtime_stages`, `asset_downloads`
- **Video and audio** — `last_capture_error`, `model_audio_coverage`
- **Inputs sent** — `last_receipt`, `submitted_input_events`
- **Time to visible response** — `input_to_visible_change` under `stage_latency`
- **Return of control** — `input_release`, `stop_to_release_ms`
- **Training** — `sleep_replayed_actions`, `model_upgrade_steps`, `sleep_training`
- **History** — `session_history`, `last_fault`, `adaptation_history`

The report can also include build details, device state, input monitoring, model identity and evaluation results. Fields vary by session. As the report approaches its size limit, Yuan trims older and lower-priority details first.

</details>

> **Review the report before sharing.** Yuan masks absolute paths in some diagnostic text. Game frames, process names and input history may still be present.

---

<p align="center">
  <strong>Y U A N</strong><br>
  <a href="#简体中文">↑ 简体中文</a> &nbsp; · &nbsp; <a href="#english">↑ English</a> &nbsp; · &nbsp; <a href="#yuan">↑ Top</a>
</p>
