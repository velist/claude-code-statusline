# Claude Code StatusLine - Enhanced Status Bar

A powerful status line configuration for Claude Code that displays real-time project information, token usage, cost tracking, and Git status.

[中文文档](#中文文档) | [English](#english)

---

## English

### Features

- **📊 Real-time Token Tracking**: Displays current session token usage with color-coded progress bar
- **💰 Cost Calculation**: Automatic cost calculation based on Claude API pricing
- **🔄 Persistent Data**: Reads from session history (JSONL) - data persists across terminal restarts
- **🌿 Git Integration**: Shows current branch and repository status
- **🎨 Visual Progress Bar**: Color-coded progress bar (Green → Yellow → Red)
- **🖥️ Cross-Platform**: Supports Windows, Linux, and macOS

### Display Format

```
▸ Project: [name] │ ⎇ Branch: [branch] │ ▤ Token: [████░░░░░░] [%] ([used]/200k) │ $ [cost] │ ◐ [date]
```

### How It Works

1. **STDIN Input**: Receives `transcript_path` from Claude Code
2. **JSONL Reading**: Reads session transcript file
3. **Smart Parsing**: Finds the latest assistant message (from end to start)
4. **Usage Extraction**: Extracts `usage` field containing token data
5. **Total Calculation**: `input_tokens + cache_read_input_tokens + cache_creation_input_tokens`
6. **Cache Magic**: `cache_read_input_tokens` already reflects accumulated historical context

### Installation

#### Windows

1. Copy the content of `settings.windows.json`
2. Paste into `%USERPROFILE%\.claude\settings.json`
3. Restart Claude Code

```powershell
# Or use command line
copy settings.windows.json %USERPROFILE%\.claude\settings.json
```

#### Linux

1. Copy the content of `settings.linux.json`
2. Paste into `~/.claude/settings.json`
3. Restart Claude Code

```bash
# Or use command line
cp settings.linux.json ~/.claude/settings.json
```

#### macOS

1. Copy the content of `settings.macos.json`
2. Paste into `~/.claude/settings.json`
3. Restart Claude Code

```bash
# Or use command line
cp settings.macos.json ~/.claude/settings.json
```

### Configuration Details

#### Token Usage Calculation

- **Input tokens**: New tokens in current request
- **Cache read tokens**: Historical context (accumulated)
- **Cache creation tokens**: New cache entries
- **Total**: Sum of all three types

#### Cost Calculation

Based on Claude Sonnet 4.5 pricing:
- Input: $3 per 1M tokens
- Output: $15 per 1M tokens

Formula: `(totalInput * 0.003 + totalOutput * 0.015) / 1000`

#### Progress Bar

- 10 characters wide
- Uses Unicode blocks: █ (filled) and ░ (empty)
- Color coding:
  - 0-50%: Green (`\x1b[32m`)
  - 51-75%: Yellow (`\x1b[33m`)
  - 76-100%: Red (`\x1b[31m`)

### Symbols Used

- `▸` Project indicator
- `⎇` Git branch symbol
- `▤` Token/progress indicator
- `$` Cost indicator
- `◐` Date indicator
- `│` Separator

### Requirements

- Node.js (required for command execution)
- Claude Code v2.0+
- Git (optional, for branch display)

### Troubleshooting

**Status bar not showing:**
- Ensure Node.js is installed and in PATH
- Check that `~/.claude/settings.json` has correct syntax
- Restart Claude Code completely

**Token count shows 0:**
- Make sure you're in an active session with message history
- Check that `transcript_path` exists in the session data

**Git branch shows "non-git":**
- Normal behavior when not in a Git repository
- Initialize Git repository if needed: `git init`

### Technical Details

The status line reads from Claude Code's session transcript (JSONL file) which contains:
- Each line is a JSON object
- Message type: `"assistant"` or `"user"`
- Usage data structure:
  ```json
  {
    "usage": {
      "input_tokens": 10,
      "cache_read_input_tokens": 93312,
      "cache_creation_input_tokens": 1423,
      "output_tokens": 250
    }
  }
  ```

### License

MIT License - Feel free to modify and distribute

### Contributing

Issues and pull requests are welcome!

---

## 中文文档

### 功能特性

- **📊 实时 Token 追踪**：显示当前会话的 token 使用情况和彩色进度条
- **💰 成本计算**：基于 Claude API 定价自动计算费用
- **🔄 持久化数据**：从会话历史（JSONL）读取数据，重启终端后数据不丢失
- **🌿 Git 集成**：显示当前分支和仓库状态
- **🎨 可视化进度条**：彩色进度条（绿→黄→红）
- **🖥️ 跨平台支持**：支持 Windows、Linux 和 macOS

### 显示格式

```
▸ Project: [项目名] │ ⎇ Branch: [分支] │ ▤ Token: [████░░░░░░] [百分比] ([已用]/200k) │ $ [费用] │ ◐ [日期]
```

### 工作原理

1. **STDIN 输入**：从 Claude Code 接收 `transcript_path`
2. **读取 JSONL**：读取会话记录文件
3. **智能解析**：从后往前查找最新的 assistant 消息
4. **提取使用数据**：提取包含 token 数据的 `usage` 字段
5. **总量计算**：`input_tokens + cache_read_input_tokens + cache_creation_input_tokens`
6. **缓存机制**：`cache_read_input_tokens` 已经反映了累积的历史上下文

### 安装方法

#### Windows 系统

1. 复制 `settings.windows.json` 的内容
2. 粘贴到 `%USERPROFILE%\.claude\settings.json`
3. 重启 Claude Code

```powershell
# 或使用命令行
copy settings.windows.json %USERPROFILE%\.claude\settings.json
```

#### Linux 系统

1. 复制 `settings.linux.json` 的内容
2. 粘贴到 `~/.claude/settings.json`
3. 重启 Claude Code

```bash
# 或使用命令行
cp settings.linux.json ~/.claude/settings.json
```

#### macOS 系统

1. 复制 `settings.macos.json` 的内容
2. 粘贴到 `~/.claude/settings.json`
3. 重启 Claude Code

```bash
# 或使用命令行
cp settings.macos.json ~/.claude/settings.json
```

### 配置详解

#### Token 使用量计算

- **Input tokens**：当前请求的新 token
- **Cache read tokens**：历史上下文（累积值）
- **Cache creation tokens**：新建缓存条目
- **总计**：三者之和

#### 费用计算

基于 Claude Sonnet 4.5 定价：
- 输入：每 100 万 token $3
- 输出：每 100 万 token $15

计算公式：`(总输入 * 0.003 + 总输出 * 0.015) / 1000`

#### 进度条

- 10 字符宽度
- 使用 Unicode 块：█（已用）和 ░（未用）
- 颜色编码：
  - 0-50%：绿色（`\x1b[32m`）
  - 51-75%：黄色（`\x1b[33m`）
  - 76-100%：红色（`\x1b[31m`）

### 使用的符号

- `▸` 项目指示器
- `⎇` Git 分支符号
- `▤` Token/进度指示器
- `$` 费用指示器
- `◐` 日期指示器
- `│` 分隔符

### 系统要求

- Node.js（必需，用于执行命令）
- Claude Code v2.0+
- Git（可选，用于显示分支）

### 故障排除

**状态栏不显示：**
- 确保已安装 Node.js 并在 PATH 中
- 检查 `~/.claude/settings.json` 语法是否正确
- 完全重启 Claude Code

**Token 计数显示 0：**
- 确保你在有消息历史的活动会话中
- 检查会话数据中是否存在 `transcript_path`

**Git 分支显示 "non-git"：**
- 不在 Git 仓库中时的正常行为
- 如需显示分支，请初始化 Git：`git init`

### 技术细节

状态栏从 Claude Code 的会话记录（JSONL 文件）读取数据，包含：
- 每行是一个 JSON 对象
- 消息类型：`"assistant"` 或 `"user"`
- 使用数据结构：
  ```json
  {
    "usage": {
      "input_tokens": 10,
      "cache_read_input_tokens": 93312,
      "cache_creation_input_tokens": 1423,
      "output_tokens": 250
    }
  }
  ```

### 许可证

MIT 许可证 - 可自由修改和分发

### 贡献

欢迎提交 Issue 和 Pull Request！

---

## Credits

Created with assistance from Claude Code.

**Author**: velist
**Repository**: https://github.com/velist/claude-code-statusline