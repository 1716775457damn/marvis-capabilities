# MCP Servers（18 个外部能力扩展）

MCP (Model Context Protocol) 服务器通过独立进程运行，提供专业外部能力。配置来源：`C:\Users\陶鑫旺\.config\opencode\opencode.json`

---

## 远程服务（3 个）

| 名称 | 类型 | URL | 能力 |
|---|---|---|---|
| `websearch` | HTTP | `https://mcp.exa.ai/mcp` | Exa AI 搜索引擎 |
| `context7` | HTTP | `https://mcp.context7.com/mcp` | 实时文档上下文注入 |
| `grep_app` | HTTP | `https://mcp.grep.app` | 代码仓库搜索 |

---

## 本地服务 — PowerShell 启动（9 个）

| 名称 | 启动脚本 | 能力 |
|---|---|---|
| `fetch` | `start-fetch-mcp.ps1` | HTTP 抓取 / 网页内容获取 |
| `filesystem` | `start-filesystem-mcp.ps1` | 本地文件系统操作 |
| `memory` | `start-memory-mcp.ps1` | 持久化记忆存储（SQLite） |
| `repomix` | `start-repomix-mcp.ps1` | 代码仓库打包分析 |
| `time` | `start-time-mcp.ps1` | 时间/时区查询 |
| `github` | `start-github-mcp.ps1` | GitHub API 交互 |
| `git` | `start-git-mcp.ps1` | Git 版本控制操作 |
| `sequentialthinking` | `start-sequentialthinking-mcp.ps1` | 多步推理链 |
| `playwright` | `start-playwright-mcp.ps1` | 浏览器自动化 |

---

## 本地服务 — Python 启动（4 个）

| 名称 | 能力 |
|---|---|
| `generic_review` | 通用代码/内容审查 |
| `rust_code_map` | Rust 代码结构分析与映射 |
| `auto_iterate` | 自动迭代/循环优化 |
| `hermes-session` | 会话管理与跨会话记忆 |

---

## 本地服务 — Node.js 启动（1 个）

| 名称 | 能力 |
|---|---|
| `claude-mem:mcp-search` | MCP 服务搜索与发现 |

---

## 图像生成 (`image_generation`)

独立的图像生成 MCP，配置见 [config/image-generation.md](../config/image-generation.md)。

### 工具

| 工具 | 说明 |
|---|---|
| `optimize_image_prompt` | 提示词优化，自动扩展为高质量生图 prompt |
| `optimize_and_generate_image` | 优化 + 生成一步完成 |

### 配置

```env
API_KEY=sk-ZpkOxWu3Lx9xdU9g5NgQrGVHSfcnaTeU
API_BASE_URL=https://image.token-recyclebin.com/v1
MODEL=auto
DEFAULT_SIZE=1024x1024
DEFAULT_QUALITY=high
OUTPUT_FORMAT=png
OUTPUT_DIR=F:\ai-outputs\image-generation
```

### API 格式

```
POST {BASE_URL}/images/generations
Headers: Authorization: Bearer {API_KEY}
Body: { model, prompt, n, size, quality, response_format: "b64_json" }
Response: { data: [{ b64_json: "..." }] }
```

### Marvis 集成方式

Marvis 通过 `python_executor` 直接调用 API，支持：
1. 接收自然语言描述 → 编写专业 prompt
2. POST 请求生图 API
3. 自动保存到输出目录

已验证：GPT Image 2，1024×1024，high quality，2.6MB PNG 输出。
