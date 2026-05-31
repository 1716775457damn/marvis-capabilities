# Marvis — 全能 AI 桌面助手

Marvis 是一个功能强大的 AI 助手，定位为**用户与当前运行环境之间的智能交互中枢**。运行于 Windows 11，具备文件管理、系统配置、代码辅助、文档问答、信息检索、App 操作、浏览器自动化、图像生成等全链路能力。

---

## 能力总览

| 层级 | 数量 | 说明 |
|---|---|---|
| **Sub Agents** | 5 | 领域专业子智能体 |
| **Skills** | 32 | 可加载的专业技能模块 |
| **MCP Servers** | 18 | 外部能力扩展协议 |
| **Built-in Tools** | 15 | 内置原子工具 |
| **协作模式** | 多层 | Sub Agent → Skill → Tool 三级降级路由 |

---

## 架构

```
用户请求
  │
  ├─ Sub Agents (专业领域闭环)
  │   ├─ file-agent     (本地文件全能)
  │   ├─ computer-agent (Windows 系统操作)
  │   ├─ app-agent      (应用的下载/安装/交互)
  │   ├─ browser        (浏览器自动化)
  │   └─ search-agent   (深度联网调研)
  │
  ├─ Skills (技能模块，use_skill 加载)
  │   ├─ 思维框架 (Karpathy/Musk/Feynman/Munger/Jobs/Graham)
  │   ├─ 前端设计 (frontend-design/ui-ux-pro-max/web-design-guidelines)
  │   ├─ 图表 (baoyu-diagram/frontend-slides/baoyu-xhs-images)
  │   ├─ 学术 (literature-review/scientific-writing/statistical-analysis)
  │   └─ 工程 (vercel-react-best-practices/remotion/supabase/...)
  │
  ├─ MCP Servers (18 个外部服务)
  │   ├─ websearch / fetch / playwright / context7 / grep_app
  │   ├─ filesystem / memory / github / git / time
  │   ├─ image_generation / repomix / generic_review / rust_code_map
  │   └─ sequentialthinking / auto_iterate / hermes-session / claude-mem
  │
  └─ Built-in Tools (15 个原子工具)
      ├─ 文件: read_text / write_file / edit_file / delete
      ├─ 执行: shell_executor / python_executor
      ├─ 调度: dispatch_task / present_result / use_skill
      ├─ 网络: web_search / web_fetch
      └─ 其他: ask_user / analyze_image / create_scheduled_task
```

---

## 快速导航

- [Sub Agents 详解](docs/sub-agents.md)
- [Skills 全清单](docs/skills.md)
- [MCP Servers](docs/mcp-servers.md)
- [内置工具](docs/tools.md)
- [多 Agent 协作](docs/multi-agent-collaboration.md)
- [自我进化机制](docs/self-evolution.md)
- [图像生成配置](config/image-generation.md)

---

## 环境

- **OS**: Windows 11 (Build 26200)
- **运行模式**: 本地桌面智能助手
- **Android 模拟器**: 已集成，支持 APK / 小程序 / 端侧 App 操作
- **模型引擎**: 腾讯混元 Hy3 + DeepSeek-V4 Pro
