# Token Saver MCP2Skill

> 使用 CLI + Skill 替代 MCP，节省 Code Agent 的 Token 消耗

**发布日期：2026-03-07**

---

## Token 消耗太多、包月仍不够用吗？

使用 Cursor、Claude Code、Qwen Code 等 Code Agent 工具时，是否经常遇到 token 告急的困境？

**Token = Money**。每次对话都在烧钱，但真正产生价值的操作却很少。

试试这种方案吧！不仅可以节省大量 token，还能让大模型更专注于解决你的问题，而不是被几十个工具的 schema 分散注意力。

---

## 背景：MCP 的 token 消耗问题

过去的一年中，MCP（Model Context Protocol）工具生态非常火爆，大量工具涌现。每个人的工具箱里都有几十个 MCP 工具。

**核心问题：**

1. **MCP 的 token 消耗巨大** - 每次对话时，所有 MCP 工具的完整 schema 都会发送给大模型
2. **绝大多数场景下并没有发挥作用** - 真正触发使用 MCP 工具的次数非常少
3. **但又不得不发** - 无法预知何时需要大模型评估使用这些工具，所以每次都必须发送

这导致了大量的 token 浪费。

**典型的 MCP 配置：**

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    },
    "sqlite": {
      "command": "npx",
      "args": ["-y", "@executeautomation/database-server", "/tmp/database.db"]
    },
    "redis": {
      "command": "uvx",
      "args": ["redis-mcp-server", "--url", "redis://localhost:6379/0"]
    }
  }
}
```

---

## 解决方案：CLI + Skill 模式

这个项目是一个尝试，也是一种推荐模式：**使用本地 CLI 命令 + Skill 的方式，替代传统的 MCP 工具模式**。

**核心思路：**

- 使用本地 CLI 命令完成同样的功能
- 通过 Skill 的方式，让大模型在需要时调用
- 虽然单次 Skill 调用时会多触发几次大模型交互，但对于每天成百上千次的 Code Agent 调用来说，非常合算

**项目测试方案：**

本项目使用 **Qwen Code**（https://github.com/QwenLM/qwen-code）作为测试平台，用 **Playwright CLI Skill** 替换 **Playwright MCP**，对比两种模式的 token 消耗。

**相关项目：**

- Playwright MCP: https://github.com/microsoft/playwright-mcp
- Playwright CLI: https://github.com/microsoft/playwright-cli

---

## Token 消耗对比测试

### 测试工具

- **Code Agent**: Qwen Code
- **对比工具**: Playwright MCP vs Playwright CLI Skill
- **测试命令**: `qwen --openai-logging -p "test echo, pls say hi"`

### 测试数据

| 测试场景 | Prompt Tokens | Completion Tokens | Total Tokens | 说明 |
|----------|---------------|-------------------|--------------|------|
| **基准测试** | 10,492 | 25 | 10,517 | 无 Skill、无 MCP，仅基础提示词和内置工具 |
| **+ Playwright MCP** | 14,990 | 23 | 15,013 | 增加 22 个 Playwright MCP 工具 |
| **+ Playwright CLI Skill** | 10,586 | 26 | 10,612 | 去掉 MCP，改用 Skill 模式 |
| **+ 3 个 MCP** | 26,092 | 26 | 26,118 | Playwright + SQLite + Redis |

### 数据分析

**Playwright MCP vs Playwright CLI Skill 对比：**

| 指标 | MCP 模式 | Skill 模式 | 节省 |
|------|----------|------------|------|
| Prompt Tokens | 14,990 | 10,586 | **4,404 (29%)** |
| Total Tokens | 15,013 | 10,612 | **4,401 (29%)** |

**多 MCP 场景的开销：**

添加 3 个 MCP（Playwright + SQLite + Redis）后，token 消耗激增至 **26,118**，是基准测试的 **2.5 倍**。

**关键结论：**

- 默认提示词和基础工具已消耗约 **10k tokens**
- 每增加一个 MCP，消耗显著增加（Playwright MCP 增加约 4.5k）
- 如果有 10 多个 MCP，消耗会更严重
- 而添加一个 Skill 仅需约 **100 tokens**

### MCP 工具示例

Playwright MCP 包含 22 个工具，每个工具的 schema 都会在每次对话时发送：

```
playwright - Ready (22 tools)
Tools:
- mcp__playwright__browser_click
- mcp__playwright__browser_close
- mcp__playwright__browser_console_messages
- mcp__playwright__browser_drag
- mcp__playwright__browser_evaluate
- mcp__playwright__browser_file_upload
- mcp__playwright__browser_fill_form
- mcp__playwright__browser_handle_dialog
- mcp__playwright__browser_hover
- mcp__playwright__browser_install
- mcp__playwright__browser_navigate
- mcp__playwright__browser_navigate_back
- mcp__playwright__browser_network_requests
- mcp__playwright__browser_press_key
- mcp__playwright__browser_resize
- mcp__playwright__browser_run_code
- mcp__playwright__browser_select_option
- mcp__playwright__browser_snapshot
- mcp__playwright__browser_tabs
- mcp__playwright__browser_take_screenshot
- mcp__playwright__browser_type
- mcp__playwright__browser_wait_for
```

单个工具 schema 示例（每次对话都要发送）：

```json
{
  "type": "function",
  "function": {
    "name": "mcp__playwright__browser_tabs",
    "description": "List, create, close, or select a browser tab.",
    "parameters": {
      "type": "object",
      "properties": {
        "action": {
          "type": "string",
          "enum": ["list", "new", "close", "select"],
          "description": "Operation to perform"
        },
        "index": {
          "description": "Tab index, used for close/select. If omitted for close, current tab is closed.",
          "type": "number"
        }
      },
      "required": ["action"],
      "$schema": "https://json-schema.org/draft/2020-12/schema",
      "additionalProperties": false
    }
  }
}
```

---

## 快速开始：从 MCP 到 Skill

### 1. 移除 MCP 配置

```json
// 删除或注释掉
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

### 2. 安装 Playwright CLI

```bash
# 安装 Playwright CLI
npm install -g @playwright/cli
```

### 3. 安装 Skill

```bash
# 安装 playwright-cli skill
playwright-cli install --skills
```

这会自动将 Skill 文件安装到 Qwen Code 的 skills 目录：

```
.qwen/
  skills/
    playwright-cli/
      SKILL.md
      references/
        - request-mocking.md
        - running-code.md
        - session-management.md
        ...
```

### 4. 验证 Token 节省

再次运行测试命令，对比 token 消耗：

```bash
qwen --openai-logging -p "test echo, pls say hi"
```

查看输出中的 token 统计，确认从 ~15k 降至 ~10.6k。

---

## 实战示例：创建 Web Search Skill

**如果有 CLI，我们非常简单就能创建一个 Skill。**

Web Search 是一个非常通用的、大家都需要的工具。参考 [`demo_SKILL_for_websearch.md`](demo_SKILL_for_websearch.md)，这是一个用 AI 生成的 Web Search Skill，实现用 Bing 搜索并总结结果的功能。

**Skill 文件结构：**

```markdown
---
name: websearch
description: Performs web search using Bing search engine via playwright-cli...
---

# Web Search with Bing and playwright-cli

## Usage Pattern

playwright-cli open https://www.bing.com/
playwright-cli type "your search query"
playwright-cli press Enter
playwright-cli snapshot
...
```

**核心思路：**

使用 `playwright-cli` 命令序列替代 Playwright MCP 的 22 个工具，通过 Skill 描述让大模型理解如何调用。

**Token 消耗对比：**

| 模式 | Token 消耗 | 节省 |
|------|------------|------|
| Playwright MCP（22 个工具） | ~4,500 | - |
| Web Search Skill | ~100 | **98%** |

---

## 疑问与思考

### 疑问 1：为什么 MCP 仍然火爆？

按照上述内容，CLI + Skill 模式在 token 节省上有明显优势。但现实中，MCP 生态仍然非常火爆，大量开发者和公司在投入 MCP 工具的开发。

**这是为什么？**

也许我们应该把更多的力量投入到 **本地 CLI 的开发**，而非 MCP。

CLI 工具的优势：
- 独立于任何 Agent 框架
- 可以在脚本、CI/CD 等多种场景下使用
- 更符合 Unix 哲学：小工具，组合使用
- 不绑定特定协议，迁移成本低

**建议：** 如果你有好的工具想法，先考虑做成 CLI，再考虑是否需要 MCP 封装。

### 疑问 2：Skill 的浪费问题

Skill 模式虽然比 MCP 节省 token，但仍有浪费。

以 [OpenSpec](https://openspec.dev/) 为例，它会生成几个 Skill。这些 Skill 虽然只有几百上千的 token，不占太多资源，但实际应用中，`/opsx:propose` 等 Skill 的调用都是**手动触发**的。

**问题：** 既然这些 Skill 是手动触发的，为什么每次对话都要把它们的描述发给大模型？这几百上千的 token 本质上也是浪费的。

**引申思考：**

是不是除了 MCP/Skill 之外，我们还缺少某种 **本地 Command/Tool** 的形式？

- 一种只在本地触发的形式
- 不需要发给大模型
- 用户明确调用时才执行

这种形式可能更接近传统的 CLI 命令，但需要与 Agent 工具更好地集成。
> 想起来了，就是 slash command的场景 ! 一般code agent都支持

---

## 相关链接

- **Qwen Code**: https://github.com/QwenLM/qwen-code
- **Playwright MCP**: https://github.com/microsoft/playwright-mcp
- **Playwright CLI**: https://github.com/microsoft/playwright-cli
- **OpenSpec**: https://openspec.dev/
- **Web Search Skill 示例**: [`demo_SKILL_for_websearch.md`](demo_SKILL_for_websearch.md)

