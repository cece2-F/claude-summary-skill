# Claude Code Summary Skill

A Claude Code skill that generates an operation summary after each task — listing every tool call with a concise explanation of *why* it was made.

## Features

- **One-command summary** — type `/summary` to get a full operation log
- **Chinese-friendly** — tool names and explanations are in Chinese by default
- **Intent-driven** — each entry tells you the *purpose*, not just the action
- **Categorized output** — operations are grouped logically (search → read → edit → write → execute)

## Installation

### Method 1: Via Skills CLI

```bash
npx skills add cece2-F/claude-summary-skill -g -y
```

### Method 2: Manual

```bash
# Clone the repo
git clone https://github.com/cece2-F/claude-summary-skill.git
# Copy to Claude Code skills directory
cp -r claude-summary-skill ~/.agents/skills/summary
# Create symlink (optional, for Claude Code auto-detection)
ln -sf ~/.agents/skills/summary ~/.claude/skills/summary
```

## Usage

Simply type `/summary` in any Claude Code session. The skill will:

1. Review the current conversation history
2. Extract all tool calls (Read, Write, Edit, Bash, Grep, Glob, Agent, etc.)
3. Output a categorized list with purpose-driven explanations

### Trigger phrases

The skill also activates when you use natural language:

| Chinese | English |
|---------|---------|
| 总结操作 | summarize operations |
| 操作摘要 | operation summary |
| 你都干了什么 | what did you do |
| 操作列表 | operation log |

## Example Output

```
- [文件搜索] src/components/*.tsx → 定位所有 React 组件文件
- [内容搜索] "useAuth" → 查找 useAuth hook 的所有引用位置
- [读取文件] src/App.tsx → 了解应用入口结构与路由配置
- [读取文件] src/api/client.ts → 查看 API 客户端配置
- [编辑文件] src/App.tsx → 在顶部导入新增的 UserMenu 组件
- [写入文件] src/components/UserMenu.tsx → 创建用户菜单组件
- [执行命令] npm run test → 运行测试验证修改未破坏现有功能
```

## File Structure

```
summary/
├── SKILL.md              # Core skill definition (required by Claude Code)
├── README.md             # This file
└── evals/
    └── evals.json        # Test cases for skill evaluation
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed

## License

MIT
