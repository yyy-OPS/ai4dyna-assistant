# AI4dyna K-File Analysis Skill

<p align="center">
  <strong>English</strong> | <a href="#中文">中文</a>
</p>

<p align="center">
  <em>A Codex/Claude skill plugin that gives AI agents the ability to analyze LS-DYNA finite element models through a remote API.</em>
</p>

---

## What is this?

This is a **skill plugin** for AI coding assistants (OpenAI Codex, Claude, etc.). Once installed, your AI agent gains the ability to:

- Parse and understand LS-DYNA K files (`.k`, `.key`, `.dyn`)
- Answer engineering questions about model structure, materials, contacts, and boundary conditions
- Query the LS-DYNA R16 official manual (1863 keywords, 4 volumes)
- Analyze simulation results (max displacement, contact forces, energy balance)
- Run diagnostics and quality checks on FE models

The skill connects to a deployed **AI4dyna server** (self-hosted or public) that does the actual computation. The skill itself is just the instruction set that teaches the AI agent how to use the API.

## How it works

```
You (local K file) → AI Agent (Codex/Claude) → Skill instructions → AI4dyna API → Structured answer
```

1. You select a local K file and ask a question
2. The AI agent reads the SKILL.md to understand available capabilities
3. It uploads the file and calls the appropriate API endpoints
4. It synthesizes the returned data into a professional engineering answer

## Installation

Copy this folder into your Codex plugin directory:

```
~/.codex/plugins/ai4dyna-assistant/
├── .codex-plugin/plugin.json
└── skills/ai4dyna-k-analysis/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
```

## Configuration

Edit `skills/ai4dyna-k-analysis/agents/openai.yaml`:

```yaml
configuration:
  base_url: "https://ai4dyna.yangy.cn"   # Public server (or your own)
  api_key: "<your api_key>"               # Get one via /auth/register
```

### Get an API Key

```bash
curl -X POST https://ai4dyna.yangy.cn/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name": "YourName"}'
```

## Usage

### Natural language (recommended)

Just ask your AI agent about a K file:

```
Analyze this K file's structure and contact configuration
What materials are used in this model?
Is the boundary condition setup correct?
What is the maximum deflection? (after uploading result files)
```

### Explicit skill invocation

```
$ai4dyna-k-analysis Analyze the parts and materials in this model
$ai4dyna-k-analysis Query *MAT_CONCRETE_DAMAGE_REL3 parameters from the manual
```

### When does the skill trigger?

The AI agent will automatically use this skill when your question involves:
- `.k` / `.key` / `.dyn` files
- LS-DYNA keywords (`*MAT_024`, `*CONTACT`, `*BOUNDARY_SPC_SET`, etc.)
- Finite element model structure (parts, materials, contacts, sections)
- Simulation results (displacement, force, energy)
- Model diagnostics or quality checks

## Available Tools (16)

The skill gives the AI agent access to these tools via the remote API:

| Tool | What it does |
|------|-------------|
| `load_document` | Upload and parse a K file |
| `get_summary` | Get model overview (node/element/part counts, bounding box) |
| `list_parts` | List all parts with material and section IDs |
| `list_contacts` | List contact definitions (slave/master, friction) |
| `contact_graph` | Visualize contact relationships between parts |
| `query_nodes` | Query node coordinates by ID or spatial range |
| `extract_surface` | Extract surface mesh for a part |
| `part_adjacency` | Find which parts are geometrically adjacent |
| `geometry_overview` | Get topology class and model narrative |
| `diagnostics` | Run rule-based checks for common modeling errors |
| `element_quality` | Check element aspect ratio, warpage, etc. |
| `keyword_inventory` | List all keywords and their counts |
| `manual_rag_query` | Search LS-DYNA R16 manual via RAG (9822 chunks) |
| `manual_lookup` | Exact keyword lookup in the manual |
| `query_results` | Query uploaded result data (max displacement, force, energy) |
| `parse_pdf_with_mineru` | Parse PDF documents via MinerU service |

## Example Session

```
User: Analyze this K file

Agent: [uploads file] [calls get_summary] [calls list_parts] [calls list_contacts]

This is a reinforced concrete column impact model:
- 5 parts: concrete, steel reinforcement, 2 supports, 1 impactor
- 58,642 nodes, 45,540 solid elements
- 4 surface-to-surface contacts
- Materials: MAT_072R3 (concrete), MAT_003 (steel), MAT_020 (rigid)
- Boundary: 2 SPC sets constraining supports, initial velocity on impactor

User: Is the contact configuration correct?

Agent: [calls list_contacts] [calls contact_graph] [calls manual_lookup]

The contact setup looks reasonable:
- Concrete-to-supports: friction 0.2 (typical for concrete-steel interface)
- Concrete-to-impactor: friction 0.1 (smooth impact surface)
- Concrete-to-steel: internal reinforcement bond
All contacts use AUTOMATIC_SURFACE_TO_SURFACE which is appropriate for this type of impact simulation.
```

## Server Requirements

This skill requires a running AI4dyna server. Options:

1. **Public server**: `https://ai4dyna.yangy.cn` (ready to use)
2. **Self-hosted**: Deploy with Docker (see below)

### Self-hosting

```bash
docker run -p 8013:8013 -v ./data:/app/data ai4dyna/ai4dyna:latest
```

The server provides:
- 104 REST API endpoints
- WebSocket agent with 16 tools
- LS-DYNA manual RAG (4 volumes, 9822 chunks)
- SQLite persistence (users, projects, sessions)
- Admin panel with full access control

## Security

- All API endpoints require authentication (`X-API-Key` header)
- Admin can disable registration to lock down the server
- File uploads restricted to K files and recognized result files only
- Path traversal protection on all file operations
- SSRF protection on external URL requests
- Per-user LLM key isolation (keys never shared between users)

## File Structure

```
ai4dyna-assistant/
├── .codex-plugin/
│   └── plugin.json              # Plugin metadata and interface definition
└── skills/
    └── ai4dyna-k-analysis/
        ├── SKILL.md             # Core skill definition (AI reads this)
        ├── README.md            # This file
        ├── agents/
        │   └── openai.yaml      # Agent config (base_url, api_key)
        └── references/
            ├── capability-matrix.md    # Full API endpoint reference
            ├── api-workflow.md         # Recommended call sequences
            ├── k-file-format-rules.md  # LS-DYNA K file format rules
            ├── result-parsing.md       # Result file formats
            └── transfer-workflow.md    # Keyword transfer workflow
```

## License

MIT

## Acknowledgments

- [linux.do](https://linux.do) community — inspiration, feedback, and testing support
- [LS-DYNA](https://www.ansys.com/products/structures/ansys-ls-dyna) — the simulation software this skill serves
- [PydanticAI](https://github.com/pydantic/pydantic-ai) — agent framework powering the backend
- [Anthropic](https://www.anthropic.com) & [OpenAI](https://openai.com) — LLM providers

---

<a id="中文"></a>

# AI4dyna K 文件分析技能

<p align="center">
  <a href="#ai4dyna-k-file-analysis-skill">English</a> | <strong>中文</strong>
</p>

<p align="center">
  <em>一个 Codex/Claude 技能插件，让 AI 助手具备分析 LS-DYNA 有限元模型的能力。</em>
</p>

---

## 这是什么？

这是一个给 AI 编程助手（Codex、Claude 等）使用的**技能插件**。安装后，你的 AI 助手将获得以下能力：

- 解析 LS-DYNA K 文件（`.k`、`.key`、`.dyn`）
- 回答关于模型结构、材料、接触、边界条件的工程问题
- 查询 LS-DYNA R16 官方手册（1863 个关键字，4 卷）
- 分析仿真结果（最大位移、接触力、能量平衡）
- 运行诊断和质量检查

技能通过连接已部署的 **AI4dyna 服务器**来完成实际计算。技能本身只是教 AI 如何使用 API 的指令集。

## 工作原理

```
你（本地 K 文件）→ AI 助手（Codex/Claude）→ Skill 指令 → AI4dyna API → 结构化回答
```

## 安装

将此文件夹复制到 Codex 插件目录：

```bash
cp -r ai4dyna-assistant ~/.codex/plugins/
```

## 配置

编辑 `agents/openai.yaml`，填入服务器地址和 API Key：

```yaml
configuration:
  base_url: "https://ai4dyna.yangy.cn"
  api_key: "<your api_key>"
```

获取 API Key：
```bash
curl -X POST https://ai4dyna.yangy.cn/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name": "你的名字"}'
```

## 使用方式

直接用自然语言提问：

```
分析这个K文件的结构和接触设置
这个模型有几个部件？材料配置是什么？
*BOUNDARY_SPC_SET 的配置是否正确？
最大挠度是多少？（需先上传结果文件）
节点 16303 的坐标是什么？
```

或显式调用：

```
$ai4dyna-k-analysis 分析当前K文件的部件和材料
```

## 触发条件

当你的问题涉及以下内容时，AI 会自动调用此技能：
- K 文件（`.k`、`.key`、`.dyn`）
- LS-DYNA 关键字（`*MAT`、`*CONTACT`、`*BOUNDARY` 等）
- 有限元模型结构
- 仿真结果
- 模型诊断

## 可用工具（16 个）

| 工具 | 功能 |
|------|------|
| `load_document` | 上传并解析 K 文件 |
| `get_summary` | 模型概览 |
| `list_parts` | 部件列表 |
| `list_contacts` | 接触定义 |
| `contact_graph` | 接触关系图 |
| `query_nodes` | 节点坐标查询（按 ID 或空间范围） |
| `extract_surface` | 表面网格提取 |
| `part_adjacency` | 部件邻接关系 |
| `geometry_overview` | 几何概览 |
| `diagnostics` | 规则诊断 |
| `element_quality` | 单元质量检查 |
| `keyword_inventory` | 关键字统计 |
| `manual_rag_query` | 手册 RAG 检索 |
| `manual_lookup` | 关键字精确查找 |
| `query_results` | 仿真结果查询 |
| `parse_pdf_with_mineru` | PDF 解析 |

## 服务器

- **公共服务器**：`https://ai4dyna.yangy.cn`（即用即走）
- **自部署**：`docker run -p 8013:8013 ai4dyna/ai4dyna:latest`

## 安全

- 所有 API 强制认证
- 管理员可关闭注册
- 文件类型限制
- 路径穿越防护
- 用户间数据隔离

## 致谢

- [linux.do](https://linux.do) 社区 — 灵感来源、反馈与测试
- [LS-DYNA](https://www.ansys.com/products/structures/ansys-ls-dyna) — 本项目服务的仿真软件
- [PydanticAI](https://github.com/pydantic/pydantic-ai) — Agent 框架
- [Anthropic](https://www.anthropic.com) & [OpenAI](https://openai.com) — LLM 提供商

## 开源协议

MIT
