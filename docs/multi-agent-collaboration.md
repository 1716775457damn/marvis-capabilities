# 多 Agent 协作机制

Marvis 的多 Agent 协作基于 `dispatch_task` 工具，支持单 Agent 闭环、多 Agent 串行协作、对话继承三种模式。

---

## 协作架构

```
Main Agent (Marvis)
  ├─ 意图理解 → 任务拆解
  ├─ 领域匹配 → 选择 Sub Agent
  └─ 结果整合 → 呈现给用户

Sub Agents:
  ├─ file-agent       → 文件相关任务
  ├─ computer-agent   → 系统相关任务
  ├─ app-agent        → 应用相关任务
  ├─ browser          → 浏览器交互任务
  └─ search-agent     → 深度搜索任务
```

---

## 三种协作模式

### 1. 单 Agent 闭环

任务全部在一个 Sub Agent 能力范围内，一次派发完成。

```
用户: "找到所有周报并据此生成月报"
→ dispatch_task(file-agent, "找到周报并据此生成月报")
→ file-agent 内部自主规划：搜索 → 读取 → 分析 → 生成
```

### 2. 多 Agent 串行协作

任务跨越多个领域，按阶段顺序派发。

```
用户: "打开游戏，然后把系统音量调到 50%"
→ dispatch_task(app-agent, "打开游戏")     → 阶段 1
→ dispatch_task(computer-agent, "音量调到 50%") → 阶段 2
```

### 3. 对话继承（`inherit_agent_id`）

延续上一次 Sub Agent 的对话上下文，适用于迭代修正场景。

```
用户: "搜索小红书上的咖啡店"        → app-agent (sa-xxx)
用户: "把第三条收藏一下"            → app-agent (inherit=sa-xxx)
用户: "不对，是第二条"              → app-agent (inherit=sa-xxx)
```

---

## 记忆传递（`memory_ids`）

`memory_ids` 将历史工具执行结果自动注入 Sub Agent 上下文，避免重复读取。

```
主 Agent 已读取文件 → 结果标记 [memory_id: memory_xxx]
用户: "把这个文件翻译成英文"
→ dispatch_task(file-agent, task="翻译", memory_ids=["memory_xxx"])
```

---

## 降级路由

```
Sub Agent 可用？
  ├─ 是 → 派发 Sub Agent
  └─ 否 → Skill 可用？
            ├─ 是 → use_skill
            └─ 否 → Tool 可用？
                      ├─ 是 → 直接调用 Tool
                      └─ 否 → python_executor / shell_executor 兜底
```

---

## 任务派发协议

```
<overall_goal>     ← 用户原始完整需求（多 Agent 协作时保持一致）
<current_task>     ← 本次派发的具体子目标（自包含、可独立执行）
  <attachments>    ← 用户附件路径原样透传
```

- `task` 只写目标/路径/格式/约束，不写执行步骤
- 历史数据通过 `memory_ids` 传递，不复制到 `task` 里
- 每次派发后必须验收：目标完成？产物存在？缺口补齐？
