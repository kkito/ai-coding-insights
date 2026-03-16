# Token Saver MCP2Skill

> Use CLI + Skill to replace MCP, saving Code Agent Token consumption

**Published: 2026-03-07**

---

## Token Consumption Too High - Monthly Plan Not Enough?

When using Code Agents like Cursor, Claude Code, or Qwen Code, do you often find yourself running low on tokens?

**Token = Money**. Every conversation burns tokens, but the actual value-generating operations are few.

Try this solution! It not only saves a lot of tokens, but also allows large models to focus more on solving your problems, rather than being distracted by dozens of tool schemas.

---

## Background: The Token Consumption Problem with MCP

In the past year, MCP (Model Context Protocol) tool ecosystem has been very popular, with a large number of tools emerging. Everyone has dozens of MCP tools in their toolbox.

**Core Problems:**

1. **Huge token consumption** - Every conversation, the complete schemas of all MCP tools are sent to the large model
2. **Most scenarios don't play a role** - The number of times MCP tools are actually triggered is very small
3. **But must be sent** - Cannot predict when the large model needs to evaluate using these tools, so they must be sent every time

This leads to a lot of token waste.

**Typical MCP Configuration:**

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

## Solution: CLI + Skill Mode

This project is an attempt, and also a recommended pattern: **Use local CLI commands + Skill to replace the traditional MCP tool pattern**.

**Core Idea:**

- Use local CLI commands to complete the same functionality
- Through the Skill pattern, let the large model call when needed
- Although a single Skill call may trigger a few more large model interactions, for Code Agent calls that happen hundreds or thousands of times a day, it's very cost-effective

**Project Test Plan:**

This project uses **Qwen Code** (https://github.com/QwenLM/qwen-code) as the test platform, replacing **Playwright MCP** with **Playwright CLI Skill** to compare token consumption between the two modes.

**Related Projects:**

- Playwright MCP: https://github.com/microsoft/playwright-mcp
- Playwright CLI: https://github.com/microsoft/playwright-cli

---

## Token Consumption Comparison Test

### Test Tools

- **Code Agent**: Qwen Code
- **Comparison Tools**: Playwright MCP vs Playwright CLI Skill
- **Test Command**: `qwen --openai-logging -p "test echo, pls say hi"`

### Test Data

| Test Scenario | Prompt Tokens | Completion Tokens | Total Tokens | Description |
|---------------|---------------|-------------------|--------------|-------------|
| **Baseline** | 10,492 | 25 | 10,517 | No Skill, no MCP, only basic prompts and built-in tools |
| **+ Playwright MCP** | 14,990 | 23 | 15,013 | Added 22 Playwright MCP tools |
| **+ Playwright CLI Skill** | 10,586 | 26 | 10,612 | Removed MCP, switched to Skill mode |
| **+ 3 MCPs** | 26,092 | 26 | 26,118 | Playwright + SQLite + Redis |

### Data Analysis

**Playwright MCP vs Playwright CLI Skill Comparison:**

| Metric | MCP Mode | Skill Mode | Savings |
|--------|----------|------------|---------|
| Prompt Tokens | 14,990 | 10,586 | **4,404 (29%)** |
| Total Tokens | 15,013 | 10,612 | **4,401 (29%)** |

**Multi-MCP Scenario Overhead:**

After adding 3 MCPs (Playwright + SQLite + Redis), token consumption surged to **26,118**, which is **2.5x** the baseline test.

**Key Conclusions:**

- Default prompts and basic tools already consume about **10k tokens**
- Each additional MCP significantly increases consumption (Playwright MCP adds about 4.5k)
- If you have 10+ MCPs, consumption will be even worse
- Adding a Skill only costs about **100 tokens**

### MCP Tool Example

Playwright MCP contains 22 tools, and each tool's schema is sent during every conversation:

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

Single tool schema example (sent every conversation):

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

## Quick Start: From MCP to Skill

### 1. Remove MCP Configuration

```json
// Delete or comment out
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

### 2. Install Playwright CLI

```bash
# Install Playwright CLI
npm install -g @playwright/cli
```

### 3. Install Skill

```bash
# Install playwright-cli skill
playwright-cli install --skills
```

This automatically installs the Skill file to Qwen Code's skills directory:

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

### 4. Verify Token Savings

Run the test command again to compare token consumption:

```bash
qwen --openai-logging -p "test echo, pls say hi"
```

Check the token statistics in the output to confirm the drop from ~15k to ~10.6k.

---

## Practical Example: Creating a Web Search Skill

**If you have a CLI, it's very easy to create a Skill.**

Web Search is a very common tool that everyone needs. Refer to [`demo_SKILL_for_websearch.md`](demo_SKILL_for_websearch.md) for a Web Search Skill generated by AI that implements Bing search and summarization.

**Skill File Structure:**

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

**Core Idea:**

Use `playwright-cli` command sequences to replace Playwright MCP's 22 tools, and let the large model understand how to call through Skill descriptions.

**Token Consumption Comparison:**

| Mode | Token Consumption | Savings |
|------|-------------------|---------|
| Playwright MCP (22 tools) | ~4,500 | - |
| Web Search Skill | ~100 | **98%** |

---

## Questions and Thoughts

### Question 1: Why is MCP Still Popular?

According to the above content, CLI + Skill mode has obvious advantages in token savings. But in reality, the MCP ecosystem is still very popular, with a large number of developers and companies investing in MCP tool development.

**Why is this?**

Perhaps we should put more effort into **local CLI development** rather than MCP.

**Advantages of CLI tools:**
- Independent of any Agent framework
- Can be used in scripts, CI/CD, and other scenarios
- More in line with Unix philosophy: small tools, combined use
- Not bound to a specific protocol, low migration cost

**Suggestion:** If you have a good tool idea, consider making it a CLI first, then consider whether MCP encapsulation is needed.

### Question 2: Skill Waste Problem

Although the Skill mode saves more tokens than MCP, there is still waste.

Take [OpenSpec](https://openspec.dev/) as an example, it generates several Skills. These Skills are only a few hundred or thousand tokens, not taking up much resources, but in actual applications, Skills like `/opsx:propose` are **manually triggered**.

**Problem:** Since these Skills are manually triggered, why should their descriptions be sent to the large model every conversation? These few hundred or thousand tokens are essentially wasted.

**Extended Thinking:**

Is it possible that besides MCP/Skill, we are still missing some form of **local Command/Tool**?

- A form that is only triggered locally
- Does not need to be sent to the large model
- Executes only when the user explicitly calls

This form might be closer to traditional CLI commands, but needs to be better integrated with Agent tools.
> Just remembered, this is the slash command scenario! Most code agents support this.

---

## Related Links

- **Qwen Code**: https://github.com/QwenLM/qwen-code
- **Playwright MCP**: https://github.com/microsoft/playwright-mcp
- **Playwright CLI**: https://github.com/microsoft/playwright-cli
- **OpenSpec**: https://openspec.dev/
- **Web Search Skill Example**: [`demo_SKILL_for_websearch.md`](demo_SKILL_for_websearch.md)
