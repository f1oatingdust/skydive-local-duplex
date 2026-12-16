# 项目文档：Skydive 全双工桌面 Agent 本地复刻工程

> **RTX 4080 Edition**

| 字段 | 内容 |
| --- | --- |
| 项目代号 | `Project Skydive-Local` |
| 版本 | v1.2 |
| 目标硬件 | 单卡 NVIDIA RTX 4080（16 GB，消费级桌面端） |
| 核心模型 | Qwen4-35B-A3B（MoE 35B 总参 / 3B 激活，多模态 + 工具调用） |
| 文档定位 | 架构设计、双工协议、状态机、延迟预算与落地实施规范 |

> 🔗 **在线演示页（90 秒全双工交互演示）**：<https://f1oatingdust.github.io/skydive-local-duplex/duplex-demo.html>  
> 本地直接打开同目录的 `duplex-demo.html` 亦可。

---

## 目录

1. [项目概述](#1-项目概述)
2. [核心设计原则](#2-核心设计原则)
3. [系统总体架构](#3-系统总体架构)
4. [双工共享时间轴缓存（核心协议）](#4-双工共享时间轴缓存核心协议)
5. [模块详细设计](#5-模块详细设计)
6. [端到端时序与状态机](#6-端到端时序与状态机)
7. [延迟预算与性能基线](#7-延迟预算与性能基线rtx-4080)
8. [接口协议与目录结构](#8-接口协议与目录结构)
9. [安全边界与回滚策略](#9-安全边界与回滚策略)
10. [社区优化与参考指针](#10-社区优化与参考指针)
11. [里程碑与验收标准](#11-里程碑与验收标准)
12. [总结](#12-总结)

---

## 1. 项目概述

### 1.1 背景与目标

本项目在单卡消费级 **RTX 4080** 上，完整复刻 Skydive 的全双工实时桌面协作 Agent 体验。核心响应指标如下：

| 场景 | 指标 | 说明 |
| --- | --- | --- |
| **边听边起手** | 实际延迟 300–450 ms | 用户尚未说完一句话，系统即完成流式局部语音识别、界面状态差分与动作策略输出，并开始执行可逆前置动作。 |
| **中途改口急刹** | 实际响应 80–120 ms（上限 150 ms） | 用户吐出「等等、先别、取消」等改口词后，旁路检测立即置位中断标志，执行器在 20 ms 内撤回在途不可逆动作并保持悬停。 |
| **改口后重规划与闭环** | 实际耗时 0.5–0.8 s | 异步生成新意图、圈选标注坐标与 TTS 文本，通过透明标注层与实时语音完成闭环，全程不阻塞前面的急刹。 |
| **端到端交互闭环** | 典型场景 2.2 s 内 | 「起手 → 夜景灯光切换 → 渲染悬停 → 改口急刹 → 圈出阴影开关 → 语音播报」。 |

> **注意区分「场景时钟」与「响应延迟」**：演示页与旁白里的 0.6 s / 1.4 s / 2.2 s 是**演示场景时钟刻度**（画面时间轴上的位置：0.6 s 起手、1.4 s 改口急刹、2.2 s 闭环），**不是**各环节的响应延迟。真实延迟见上表与 §7：边听边起手 **300–450 ms**、中途改口急刹 **80–120 ms**（≤150 ms）、改口后重规划+标注+TTS 闭环 **0.5–0.8 s**。

### 1.2 核心判断

> 复刻 Skydive 体验**不需要**端到端原生双工大模型，低延迟与可控性来自系统架构。

1. **持续环境感知**：连续音视频流 + AX 差分 + OCR / 视觉变化检测，任何时候都在更新世界状态，而不是等用户开口才去截图；
2. **持续决策**：5 Hz 决策 tick 常驻运行，状态无实质变化时只走廉价空转，有变化才升档到大模型；
3. **工具可发现、可切换**：动作不是写死的原语清单，而是从运行时工具注册表（内建 provider / 应用插件 / MCP）动态发现、随窗口切换；鼠标键盘与 shell 是永远在线的底牌；
4. 快慢模型分离与多路并行；
5. 统一单调时钟的双工共享时间轴缓存；
6. 独立旁路打断检测（80–120 ms 响应）；
7. 两阶段提交与可抢占执行器；
8. 物理鼠标键盘本地接管最高优先。

### 1.3 非目标

- 不训练端到端副语言情感大模型；
- 不展开底层推理引擎算子魔改细节，直接复用社区调优方案（见 [§10](#10-社区优化与参考指针)）；
- 首版聚焦 macOS 桌面与 Blender / 通用窗口场景。

---

## 2. 核心设计原则

| 原则 | 说明 |
| --- | --- |
| **快慢分离** | 5 Hz 增量动作策略走极速短解码（单次 15-token 约 24 ms）；长程规划与表达走异步慢思考，不阻塞刹车。 |
| **单一事实来源** | 所有流挂载到同一单调时钟与双工缓存，消除音画动作竞态。 |
| **旁路急刹** | 打断检测独立于主策略模型；声学粗检 40–70 ms、文本确认 80–120 ms，直接置位 `INTERRUPT_FLAG`。 |
| **不可逆动作两阶段提交** | 聚焦 / 选中 / 悬停直行；渲染 / 删除 / 覆盖保存必须进入悬停缓冲窗，收到中断标志在 20 ms 内撤回。 |
| **本地接管绝对优先** | 真实物理键盘 / 鼠标事件权重大于任何 Agent 动作，10 ms 内冻结 Agent 队列。 |
| **事件驱动更新，但感知常驻** | 桌面画面靠 AX 差分、OCR、局部变化检测驱动状态更新（不逐帧跑 VLM），但采集与状态图是**一直在线**的，不存在「事件到达才启动」的链路。 |
| **工具可发现、可切换** | 策略器看到的是运行时工具清单（名称 + JSON Schema + risk 注解 + 时延估计），不是硬编码枚举。前台应用 / 窗口变化时工具集随之加入、注销或切换 provider；缺工具就按 `shell → keyboard → pointer` 回落。 |
| **言语不写死** | 播报文本由表达层按当前意图、目标、上下文与语言实时生成；模板只作兜底，不允许出现「固定台词」。 |
| **持续感知 + 持续决策** | 听（ASR）/ 看（视觉 + AX）/ 说（TTS）/ 做（执行器）四条流共用同一时钟同时在线；5 Hz 决策 tick 常驻，「沉默」也是合法输出（`calls: []`）。 |

---

## 3. 系统总体架构

```mermaid
flowchart LR
    subgraph Client["macOS 客户端（零 RTT 边缘层）"]
        VID["连续桌面流<br/>ScreenCaptureKit / WebRTC H.264"]
        AX["AX 树差分 / 窗口事件"]
        MIC["麦克风音频流<br/>VAD + 分片"]
        INJECT["系统输入注入<br/>CGEvent / AX / 透明标注层 / TTS"]
        LOCAL["物理鼠键本地接管<br/>最高抢占优先级"]
    end

    subgraph Brake["旁路打断检测器（80–120ms）"]
        VADB["声学关键词/端点小模型<br/>等等/先别/取消/圈出"]
    end

    subgraph Cache["双工共享时间轴缓存<br/>Duplex Blackboard"]
        CLK["单调时钟 / RTP 对齐"]
        STATE["UI 状态图 + 活跃意图"]
        FLAG["INTERRUPT_FLAG + 置信度"]
        QUEUE["可抢占动作队列 + 回执"]
    end

    subgraph Fast["极速执行通道"]
        QWEN["Qwen4-35B-A3B (RTX 4080)<br/>5Hz 持续决策 tick · 工具调用"]
    end

    subgraph Slow["异步慢思考通道"]
        PLAN["Planner / 局部重规划<br/>圈选坐标 + TTS 文本"]
    end

    subgraph Exec["抢占式安全执行器（Harness）"]
        SCHED["抢占调度器"]
        GATE["两阶段门禁<br/>可逆直行 / 不可逆悬停缓冲<br/>撤回 <20ms"]
        REC["执行回执与拦截反馈"]
    end

    VID --> Cache
    AX --> Cache
    MIC --> VADB
    MIC --> Cache
    VADB -->|高优置位 ~80ms| FLAG
    Cache --> QWEN
    QWEN -->|工具调用 ≤5次/秒| SCHED
    FLAG -->|毫秒级抢占 <20ms| GATE
    QUEUE --> SCHED
    SCHED --> GATE
    GATE -->|可逆 / 已确认提交| INJECT
    INJECT --> REC
    REC --> QUEUE
    Cache --> PLAN
    PLAN -->|透明标注 + 语音| INJECT
    LOCAL -.->|绝对优先 10ms 冻结| SCHED
```

### 模块职责

1. **客户端边缘层**：采集连续画面、AX 差分、麦克风音频；负责本地注入与透明叠加层。
2. **旁路打断检测器**：极轻量声学 + 局部文本分类，截获改口词并直写 `INTERRUPT_FLAG`。
3. **双工共享时间轴缓存**：统一时间戳、UI 状态图、意图、动作队列、安全标志。
4. **Qwen4 策略器**：常驻 5 Hz 决策 tick，读取最新状态快照与局部语音文本，从当前工具清单里挑选并输出工具调用（聚焦、选中、悬停、取消悬停……）。
5. **抢占式安全执行器**：执行前检查中断标志与两阶段门禁，回写执行回执。
6. **慢思考 Planner**：改口或状态大跳变后异步重规划、生成圈选坐标和播报文本。
7. **工具层（Tool Registry）**：维护可发现、可切换的工具清单（内建鼠标键盘 / shell / AX、应用插件、外部 MCP），带 risk 注解供门禁判定，并负责工具缺失时的回落。

---

## 4. 双工共享时间轴缓存（核心协议）

### 4.1 设计目标

- 所有输入流使用统一单调时钟（`t_mono_ms`）与媒体时间戳（`rtp_ts`）；
- 快模型、慢模型、执行器始终读取同一份状态快照；
- 支持高优抢占写（打断标志）与低延迟广播。

### 4.2 核心状态字段

```json
{
  "clock": {
    "mono_ms": 1730000000000,
    "rtp_ts": 482910,
    "session_id": "sess_9f2a"
  },
  "ui_state": {
    "active_window": "Blender 4.x",
    "revision": 142,
    "elements": {
      "render_btn": { "visible": true, "bbox": [340, 168, 108, 38], "risk": "irreversible" },
      "lighting_panel": { "visible": true, "mode": "night", "risk": "reversible" },
      "shadow_toggle": { "visible": true, "bbox": [116, 94, 112, 42], "risk": "reversible" }
    }
  },
  "speech": {
    "partial_text": "把模型切到夜景灯光，然后直接",
    "committed_text": "把模型切到夜景灯光，然后直接渲染",
    "is_speaking": true
  },
  "intent": {
    "current": "switch_night_light_then_render",
    "version": 7
  },
  "interrupt": {
    "flag": 0,
    "confidence": 0.0,
    "source": null,
    "ts_ms": null
  },
  "pending_actions": [],
  "in_flight": {
    "action_id": "act_09",
    "type": "hover_render",
    "phase": "hover_buffer",
    "expires_ms": 1327
  },
  "receipts": []
}
```

### 4.3 写入优先级与冲突规则

| 优先级 | 写入源 | 行为 |
| :---: | --- | --- |
| **P0** | 物理鼠键事件 | 立即冻结 Agent 队列，标记 `local_override=true`（< 10 ms）。 |
| **P0** | 旁路打断标志 | `interrupt.flag=1` 原子写入，递增 `interrupt_epoch`。 |
| **P1** | 执行回执 | 更新在途动作状态（已执行 / 已撤回 / 拦截）。 |
| **P2** | UI 差分与 ASR 局部词 | 合并写入，版本号递增。 |
| **P3** | 慢思考重规划结果 | 若 `intent.version` 落后则丢弃或降级为建议。 |

---

## 5. 模块详细设计

### 5.1 感知旁路（客户端边缘层）

- **桌面视频流**：ScreenCaptureKit 采集，变化区域裁剪 + H.264 低延迟编码，不逐帧送入 VLM。
- **AX 树差分**：监听窗口焦点、按钮出现 / 消失、控件坐标、`enabled` 状态，每 50–100 ms 聚合成增量。
- **音频流**：16 kHz PCM 分片；本地 VAD 切分，流式 ASR 每 80–150 ms 输出局部词。

### 5.2 旁路打断检测器

- **输入**：最近 600 ms 音频特征 + 流式局部文本。
- **触发词表**：`等等 / 等一下 / 先别 / 暂停 / 取消 / 不要 / 停 / 圈出 / 改成…`
- **双阈值防抖**：
  - 声学粗检命中：40–70 ms 内**暂挂**待提交不可逆动作（不立即撤销可逆动作）；
  - 文本确认命中：80–120 ms 内置位 `INTERRUPT_FLAG=1`，触发执行器撤回与状态重估。
- **端到端急刹响应**：从检出改口音节到撤回在途不可逆动作并悬停，实际耗时 80–120 ms，最迟不超过 150 ms。

### 5.3 推理引擎：Qwen4-35B-A3B（RTX 4080）

- **职责**：5 Hz 增量动作策略器。
  - 输入：紧凑 JSON 状态快照 + 局部语音文本 + 最近回执；
  - 输出：1–3 个**工具调用**（tool_call，不是固定枚举）：`{"tool": "<注册表里的工具名>", "args": {...}, "risk": ...}`，工具清单由运行时按当前前台窗口动态下发（见 [§5.7](#57-工具层可发现可切换)）；
  - 单次输出限制 10–25 tokens；`calls: []` + `stop_reason: "no_change"` 表示本 tick 选择沉默。
- **部署基线**：RTX 4080 16 GB，Qwen4-35B-A3B 本地推理。
  - 社区优化后基线：单流 decode **631.9 t/s**，8 路并行 **1394 t/s**；15-token 动作原语解码约 **24 ms**。
  - 底层优化与复现脚本直接参考社区方案：**沈三殊《1394t/s？！压榨显卡极限，千问4引擎调优黑科技！！！！》** 视频：<https://b23.tv/kKF0ywg>；作者开源的调优工具集（算子搜索、KV 压缩、分块预取等）：**<https://github.com/1314521gjy/engine-tuning-kit>**（`engine-tuning-kit`）
- **上下文与 KV 策略**：
  - 4-bit KV 压缩与滑动窗口，只保留最近 UI 状态摘要与活跃意图；
  - 会话恢复采用分块预取（社区 patch，512K 恢复降至 5.9 s）。

### 5.4 抢占式安全执行器（Harness）

**动作分类**

| 类别 | 覆盖动作 |
| --- | --- |
| 可逆 / 低危 | 聚焦窗口、移动 / 悬停指针、选中面板、切换开关预览、绘制透明标注、TTS |
| 不可逆 / 高危 | 点击渲染、删除对象、覆盖保存、提交表单、执行终端命令 |

> 上表是 `risk` 注解的**典型映射示例**，不是硬编码清单；真实分类以工具注册表里每个工具的 `risk` 注解为准（见 [§5.7](#57-工具层可发现可切换)），未注解的工具默认按 `irreversible` 处理。

**两阶段提交流程**

1. `hover_buffer`：不可逆动作先悬停并进入稳定窗（300–600 ms 或语义安全窗）；
2. 提交前检查：`interrupt.flag == 0 && local_override == false && ui_state.revision 未漂移`；
3. 通过则注入点击并写回执；否则 20 ms 内撤回悬停、保持焦点。

**回执机制**：每次工具调用带 `tool_call_id`，执行后 20 ms 内回写成功 / 失败 / 撤回。

### 5.5 慢思考 Planner 与表达生成

- **触发条件**：`INTERRUPT_FLAG=1`、用户改口、复杂指代、多步重规划。
- **输入**：最新 UI 状态图 + 完整改口文本 + 历史意图。
- **输出**：
  - 新意图结构；
  - 标注目标 bbox（如阴影开关）；
  - **实时生成的播报文本**（不是固定台词）：由表达层按意图、目标名、界面上下文与用户语言 / 语气 / 长度约束生成，例如「已将阴影开关圈出」；只有在生成失败、超时或需要极速兜底时才回落到模板。
- **耗时**：200–400 ms 生成，TTS 首包 150–300 ms；异步执行，不阻塞急刹链路。

### 5.6 本地物理接管

监听全局 `NSEvent` / `CGEvent` 来源；识别为真实硬件 HID 时立即：

- `local_override = true`；
- 清空 Agent 待提交动作；
- 隐藏 Agent 自定义指针，透明标注保持只读或淡出；
- 冻结响应 < 10 ms。

### 5.7 工具层：可发现、可切换

**工具 = 名字 + JSON Schema + risk 注解（`reversible` / `irreversible` / `destructive`）+ 时延与成功率估计 + 当前可用性**

- **三层发现来源**
  1. **内建基础工具（永远在线）**：`pointer`（鼠标移动 / 点击 / 拖拽 / 悬停）、`keyboard`（按键 / 文本输入）、`shell`（本地命令行执行，默认 `irreversible`）、`screen`（截屏 / OCR）、`ax`（可访问性树查询与动作）；
  2. **应用 / 窗口 provider**：前台窗口变化时自动探测——应用桥接（如 Blender 插件）、AX 动作、菜单项、快捷键表，动态注册 / 注销工具；
  3. **外部 MCP / 插件服务**：按需拉起，`tools/list` 取清单，`tools/call` 调用。
- **切换**：策略器每 tick 只拿到「当前可见工具子集」，清单随窗口 / 焦点 / 模式刷新；用户显式切工具集（如「用 shell 做」）时立刻生效并写入 `intent.toolset`。
- **未发现即降级**：工具缺失或参数不符时，按 `shell → keyboard → pointer` 回落通用路径，绝不因「没有对应原语」而卡死。
- **安全由注解驱动**：门禁不认工具名，只认 risk 注解与门禁策略；新注册工具若没写 risk，默认按 `irreversible` 处理。
- **回执**：每次调用带 `tool_call_id`，结果写入 `receipts`，供策略器与慢思考闭环。

```jsonc
// 一次工具调用（带 risk 注解，由门禁判定是否需要两阶段悬停）
{ "tool_call_id": "tc_0042", "tool": "shell.run", "args": { "cmd": "ls ~/Desktop" }, "risk": "irreversible" }
```

### 5.8 持续感知与持续决策（全双工内核）

- **持续感知（always-on perception）**
  - 桌面流 30 fps 只做「变化检测 + 轻量编码」，AX 差分 50–100 ms 聚合，音频 100 ms 帧流式 ASR；
  - 世界状态 `ui_state` 带 `revision` 与置信度，任何时候都在刷新——用户没说话时也照样更新（只是不产生动作）；
  - 静默期保活：模型权重常驻显存、KV 只留摘要，避免冷启动把 24 ms 拖成 300 ms。
- **持续决策（always-on decision tick）**
  - 5 Hz tick 常驻：
    1. `ui_state.revision` 未变且无新语音 → 空转 tick（零大模型调用，成本 ≈ 0）；
    2. 有实质变化 → 快模型短解码产出工具调用；
    3. 复杂 / 改口 → 慢思考异步补位，结果回写 `intent`。
  - tick 的语义只是「读最新快照 → 判断是否升档 → 输出或沉默」，因此「边听边起手」是常态而不是特例；
  - **沉默是合法输出**：`calls: []` + `stop_reason: "no_change"`。
- **「双」在四个方向**：听（ASR）/ 看（视觉 + AX）/ 说（TTS，可被打断）/ 做（执行器）共用同一时钟与缓存；说和做都可被 `INTERRUPT_FLAG` 或物理接管随时撤回。

---

## 6. 端到端时序与状态机

### 6.1 时序图

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户 / 桌面流
    participant Cache as 双工时间轴缓存
    participant Brake as 旁路打断检测(80–120ms)
    participant Qwen as Qwen4 策略器(4080, ~24ms/步)
    participant Exec as 两阶段执行器(撤回<20ms)
    participant Slow as 慢思考 / 标注 TTS

    U->>Cache: 连续画面流 + 语音“切夜景灯光，然后直接渲染…”
    Cache->>Qwen: 状态快照 v1
    U->>Cache: AX 差分：渲染按钮可见
    Note over Qwen,Exec: 边听边起手实际耗时 300–450 ms
    Cache->>Qwen: 状态快照 v2
    Qwen->>Exec: 工具调用：ax.focus_window (~24ms)
    Exec->>Cache: 回执：聚焦成功
    Qwen->>Exec: 工具调用：blender.set_lighting(night)
    Exec->>Cache: 回执：已选夜景灯光
    Qwen->>Exec: 工具调用：pointer.hover(render_btn)
    Exec->>Exec: 不可逆 → 进入 hover_buffer 悬停缓冲
    Exec->>Cache: 回执：pending_render (悬停中)

    U->>Brake: 语音改口：“等等，先别渲染，把阴影开关圈出来”
    Note over Brake,Exec: 急刹实际响应 80–120 ms（撤回<20ms）
    Brake-->>Cache: 40–70ms 声学粗检 / 80–120ms 置位 INTERRUPT_FLAG=1
    Cache-->>Exec: 高优抢占信号
    Exec->>Exec: <20ms 撤回待提交渲染，保持悬停
    Exec->>Cache: 拦截回执：cancel_render
    Cache->>Slow: 触发改口重规划
    Slow->>Cache: 新意图 + 阴影开关 bbox + TTS 文本（200–400ms）
    Exec->>U: 透明标注圈出阴影开关 + TTS：“已圈出开关”（总耗时 0.5–0.8s）
```

### 6.2 执行器状态机

**状态列表**

- `IDLE`
- `EXECUTING_REVERSIBLE`
- `HOVER_PENDING_IRREVERSIBLE`
- `BRAKED_HOLD`
- `LOCAL_OVERRIDE_FROZEN`
- `REPLANNED_COMPLETED`

**状态迁移规则**

| 触发事件 | 迁移行为 |
| --- | --- |
| 任意状态收到 `INTERRUPT_FLAG=1` | · `EXECUTING_REVERSIBLE`：允许当前原子步骤收尾后停止后续<br>· `HOVER_PENDING_IRREVERSIBLE`：20 ms 内迁至 `BRAKED_HOLD` 并撤回 |
| 任意状态收到真实物理鼠标 / 键盘 | 10 ms 内迁至 `LOCAL_OVERRIDE_FROZEN`，释放控制权 |

---

## 7. 延迟预算与性能基线（RTX 4080）

| 环节 | 实际耗时 / 目标 | 说明 |
| --- | --- | --- |
| 流式 ASR 首字 / 局部词 | 150–200 ms | 本地 VAD + 流式识别 |
| AX 差分 / UI 事件同步 | 30–60 ms | 事件驱动，非逐帧 |
| Qwen4 15-token 动作原语解码 | ~24 ms | 社区调优后 631.9 t/s 基线 |
| 本地输入注入（CGEvent / AX） | 15–25 ms | 可逆动作直行 |
| **边听边起手总延迟** | **300–450 ms** | 从音频 / 画面输入到开始可逆动作 |
| 旁路打断声学粗检 | 40–70 ms | 暂挂不可逆提交 |
| 旁路打断文本确认置位 | 80–120 ms | 写入 `INTERRUPT_FLAG=1` |
| 执行器撤回悬停 | < 20 ms | 取消提交、保持焦点 |
| **中途改口急刹总响应** | **80–120 ms（≤ 150 ms）** | 从改口音节检出到撤回在途不可逆动作 |
| 慢思考重规划 + 标注 bbox | 200–400 ms | 异步，不阻塞急刹 |
| TTS 首包 + 透明层绘制 | 150–300 ms | 异步闭环 |
| **改口后重规划 + 标注 + TTS 闭环** | **0.5–0.8 s** | 完成新意图表达与圈选反馈 |

---

## 8. 接口协议与目录结构

### 8.1 策略器输入 / 输出协议

```jsonc
// 0) 每个 tick 运行时下发给策略器的工具清单（策略器只看到这一份，内容随前台应用变化）
{
  "toolset": "blender+builtin",
  "tools": [
    { "name": "pointer.move",        "risk": "reversible",   "schema": { "to": "[x, y]" } },
    { "name": "keyboard.type",       "risk": "reversible",   "schema": { "text": "string" } },
    { "name": "shell.run",           "risk": "irreversible", "schema": { "cmd": "string", "timeout_s": "number" } },
    { "name": "ax.focus_window",     "risk": "reversible",   "schema": { "title": "string" } },
    { "name": "blender.set_lighting","risk": "reversible",   "schema": { "mode": "night|day" } },
    { "name": "pointer.hover",       "risk": "irreversible", "schema": { "element_id": "string" } }
  ]
}

// 1) Qwen4 5Hz 策略器输出：工具调用
{
  "intent_version": 12,
  "progress": "切到夜景灯光",
  "calls": [
    { "tool": "ax.focus_window",      "args": { "title": "Blender" }, "risk": "reversible" },
    { "tool": "blender.set_lighting", "args": { "mode": "night" },    "risk": "reversible" },
    { "tool": "pointer.hover",        "args": { "element_id": "render_btn" }, "risk": "irreversible" }
  ],
  "say": null,                       // 需要开口时才给，文本本身由表达层生成
  "stop_reason": "await_commit_window"
}
```

> `stop_reason` 等枚举是**协议层**的固定值（便于校验与回放）；**工具名 / 参数 / 台词**都不固定，由注册表与表达层在运行时给出。

### 8.2 推荐代码目录

```text
skydive-local/
├── tools/                     # 工具层：注册表 / 发现 / 切换 / 基础工具
│   ├── registry/              # 工具 = 名字 + JSON Schema + risk 注解 + 时延估计
│   ├── discover/              # AX / 应用插件 / MCP 自动发现与热插拔
│   ├── builtin/
│   │   ├── pointer/           # 鼠标移动 / 点击 / 悬停 / 拖拽
│   │   ├── keyboard/          # 按键 / 文本输入
│   │   └── shell/             # 本地命令行（默认 irreversible）
│   └── providers/             # 各应用 provider（如 blender bridge）
├── client-macos/              # ScreenCaptureKit / AX / 注入 / 透明层 / TTS
│   ├── capture/
│   ├── ax_diff/
│   ├── injector/
│   └── overlay/
├── duplex-cache/              # 双工共享时间轴缓存
│   ├── clock/
│   ├── state_graph/
│   ├── interrupt_flag/
│   └── action_queue/
├── brake-detector/            # 旁路打断小模型 + 双阈值防抖（80–120ms）
├── qwen-engine/               # Qwen4-35B-A3B 本地推理服务 (RTX 4080)
│   ├── configs/               # 量化、KV、并发参数（引用社区基线）
│   └── policy_prompt/
├── executor/                  # 抢占调度 + 两阶段门禁 + 回执（撤回<20ms）
├── slow-planner/              # 异步重规划 + 标注坐标 + TTS
└── demo-blender/              # 全双工演示场景脚本
```

---

## 9. 安全边界与回滚策略

1. **不可逆动作白名单与二次确认**：渲染、删除、覆盖保存、付费、终端执行必须经过 `hover_buffer` 或人工确认。
2. **UI 版本漂移检测**：从 hover 到 commit 期间若 `ui_state.revision` 变化，自动放弃提交。
3. **误触发打断恢复**：若旁路检测误判，可在 400 ms 冷却窗口内恢复未提交动作，但必须重新经过两阶段门禁。
4. **日志脱敏**：原始音视频默认不落盘，仅保留事件回执与状态摘要用于回放调试。

---

## 10. 社区优化与参考指针

### 10.1 引擎调优：沈三殊 / engine-tuning-kit

RTX 4080 上 Qwen4-35B-A3B 推理引擎调优（单流 631.9 t/s、8 路 1394 t/s、4-bit KV、分块预取、投机解码等）直接采用社区公开方案，出处如下：

| 资源 | 链接 | 说明 |
| --- | --- | --- |
| 视频分享页 | <https://b23.tv/kKF0ywg> | B 站 UP 主 **沈三殊**：《1394t/s？！压榨显卡极限，千问4引擎调优黑科技！！！！》（BV1Z2UgzhEM6） |
| GitHub 仓库 | <https://github.com/1314521gjy/engine-tuning-kit> | 作者开源的调优工具集 `engine-tuning-kit`：按本机显卡 / CPU 自动搜索专用算子、4-bit KV 压缩、分块预取等（不提供成品引擎，只提供优化工具与 skill） |
| 作者其他发布 | <https://pan.quark.cn/s/4a7111daf573> | 视频简介中给出的夸克网盘备用下载 |

### 10.2 本项目的边界

- 本项目仅封装策略提示词、双工缓存与执行器 Harness，**不维护算子级分叉**。

---

## 11. 里程碑与验收标准

| 里程碑 | 内容 | 验收标准 |
| :---: | --- | --- |
| **M1** | 双工缓存 + 客户端采集 | 连续流、AX 差分、统一时钟；端到端时钟偏差 < 20 ms |
| **M2** | Qwen4 4080 策略器联调 | 5 Hz 动作原语输出；单次 15-token 解码 < 35 ms（目标 ~24 ms），动作合法率 > 95% |
| **M3** | 旁路打断 + 两阶段执行器 | 毫秒级急刹；改口音节检出到撤回悬停 < 150 ms（目标 80–120 ms） |
| **M4** | Blender 全流程复刻 | 起手 + 急刹 + 标注闭环；连续 20 次演示无越权提交、无状态漂移 |
| **M5** | 慢思考补位与本地接管 | 标注 + TTS + 物理鼠键抢占；物理事件 < 10 ms 冻结 Agent |

---

## 12. 总结

本项目通过连续音视频流、常驻的持续感知与 5 Hz 持续决策 tick、可发现可切换的工具层（鼠标键盘 / shell / AX / 应用插件 / MCP）、独立旁路打断、Qwen4-35B-A3B 增量策略、双工共享时间轴缓存、两阶段悬停门禁与异步慢思考（含动态生成的播报文本），在单张 RTX 4080 上复刻 Skydive 的全双工桌面协作体验。

**核心响应指标**

- 边听边起手：**300–450 ms**
- 中途改口急刹：**80–120 ms**（不超过 150 ms）
- 改口后重规划、标注与 TTS 闭环：**0.5–0.8 s**

---

## 附录 · 变更记录

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| v1.1 | — | 初版：六大模块、双工缓存、旁路打断、两阶段提交、延迟预算 |
| **v1.2** | 2026-12-16 | ① 工具层改为**可发现、可切换**（§5.7）：取消写死的动作原语枚举，改为工具注册表（名字 + JSON Schema + risk 注解 + 时延估计），内建 `pointer` / `keyboard` / `shell` / `screen` / `ax` 永远在线，另有应用 provider 与外部 MCP 动态发现；<br>② 输出协议改为工具调用 `calls: [{tool, args, risk}]`，每 tick 下发 `tools` 清单（§8.1）；<br>③ 播报文本改为**动态生成**，模板仅兜底（§5.5）；<br>④ 新增 §5.8 **持续感知 + 5 Hz 持续决策 tick**，`calls: []` 沉默合法；<br>⑤ 术语统一：图 / 时序 / 回执中的「动作原语」改为「工具调用」；<br>⑥ §10 补全社区引擎调优出处（视频 + GitHub `1314521gjy/engine-tuning-kit`）。 |
