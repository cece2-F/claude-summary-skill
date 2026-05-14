---
name: summary
description: >
  Summarize all tool-call operations performed during the current session.
  Use whenever the user asks 总结操作, 操作摘要, 干了什么, 做了什么, 操作列表,
  summarize operations, operation summary, what did you do, session log,
  or any request to review what happened in this conversation.
---

# Operation Summary

Review the full conversation history and produce a concise, categorized list of every
tool-call operation. For each entry, include the tool name (in Chinese), the target
(file path or command), and a one-sentence explanation of *why* it was done.

## Output format

Strictly follow this format — one line per operation:

```
- [工具名] 目标 → 一句话目的
```

## Tool name mapping

| Tool       | Display    |
|------------|------------|
| Read       | 读取文件   |
| Write      | 写入文件   |
| Edit       | 编辑文件   |
| Bash       | 执行命令   |
| Grep       | 内容搜索   |
| Glob       | 文件搜索   |
| Agent      | 启动子代理 |
| WebFetch   | 网页抓取   |
| WebSearch  | 网页搜索   |
| Task       | 任务管理   |
| Skill      | 调用技能   |
| AskUserQuestion | 用户询问 |

## Rules

1. Scan the full conversation for every tool invocation.
2. Group by category **in this exact order**:
   文件搜索 → 内容搜索 → 读取文件 → 编辑文件 → 写入文件 → 执行命令 → 其他.
3. One line per operation.
4. The explanation must capture **intent**, not mechanics.
   - Good: `查看 API 客户端配置以准备对接新接口`
   - Bad: `读取了 client.ts 文件`
5. For Bash commands, show the essential part only — truncate long commands but keep the purpose clear.
6. Skip overhead operations: `ls`, directory creation (`mkdir`), symlink creation (`ln -sf`),
   and tool-formatting calls.
7. Merge repetitive operations targeting the same goal (e.g., "搜索 createskill/skill-creator 等多个 skill").
8. If this is a fresh conversation with no operations, output: `本次会话尚未执行任何操作。`

## Example output

```
- [文件搜索] src/components/*.tsx → 定位所有 React 组件文件
- [内容搜索] "useAuth" → 查找 useAuth hook 的所有引用位置
- [读取文件] src/App.tsx → 了解应用入口结构与路由配置
- [读取文件] src/api/client.ts → 查看 API 客户端配置
- [编辑文件] src/App.tsx → 在顶部导入新增的 UserMenu 组件
- [写入文件] src/components/UserMenu.tsx → 创建用户菜单组件
- [执行命令] npm run test → 运行测试验证修改未破坏现有功能
```
