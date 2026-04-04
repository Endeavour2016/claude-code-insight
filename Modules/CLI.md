# CLI 模块

## 概述

CLI 模块是 Claw Code 的命令行入口，负责处理用户输入、参数解析和输出渲染。

## 核心组件

### Rust CLI (`rust/crates/claw-cli/`)

| 文件 | 职责 |
|------|------|
| `main.rs` | 入口函数，命令分发 |
| `args.rs` | CLI 参数定义和解析 |
| `render.rs` | 终端渲染，Markdown 流式输出 |
| `init.rs` | 项目初始化和引导 |
| `input.rs` | 交互式输入处理 |
| `app.rs` | 应用状态管理 |

### Python CLI (`src/main.py`)

| 功能 | 命令 |
|------|------|
| 项目摘要 | `summary` |
| 清单输出 | `manifest` |
| 奇偶校验 | `parity-audit` |
| 设置报告 | `setup-report` |
| 命令图 | `command-graph` |
| 工具池 | `tool-pool` |
| 引导图 | `bootstrap-graph` |
| 子系统列表 | `subsystems` |
| 命令列表 | `commands` |
| 工具列表 | `tools` |
| 路由提示 | `route` |
| 引导会话 | `bootstrap` |
| 回合循环 | `turn-loop` |

## 命令行参数

### Rust CLI 参数

```rust
enum CliAction {
    DumpManifests,
    BootstrapPlan,
    Agents { args: Option<String> },
    Skills { args: Option<String> },
    PrintSystemPrompt { cwd: PathBuf, date: String },
    Version,
    ResumeSession { session_path: PathBuf, commands: Vec<String> },
    Prompt {
        prompt: String,
        model: Option<String>,
        output_format: Option<String>,
        allowed_tools: Vec<String>,
        permission_mode: Option<String>,
        // ...
    },
    // ...
}
```

### Python CLI 参数

```python
parser = argparse.ArgumentParser(description='Python porting workspace')
subparsers = parser.add_subparsers(dest='command', required=True)

# 示例：tools 子命令
tools_parser = subparsers.add_parser('tools', help='list tool entries')
tools_parser.add_argument('--limit', type=int, default=20)
tools_parser.add_argument('--query')
tools_parser.add_argument('--simple-mode', action='store_true')
tools_parser.add_argument('--no-mcp', action='store_true')
```

## 终端渲染

### Markdown 流渲染

```rust
pub struct MarkdownStreamState {
    in_code_block: bool,
    code_language: Option<String>,
    in_list: bool,
    pending_newlines: usize,
}
```

### Spinner 动画

```rust
pub struct Spinner {
    frames: Vec<&'static str>,
    interval: Duration,
    current: usize,
}
```

## 使用示例

### Rust CLI

```bash
# 基本使用
claw "帮我分析这个项目"

# 指定模型
claw --model claude-opus-4-6 "你的问题"

# 恢复会话
claw --resume /path/to/session.json

# 打印系统提示
claw --print-system-prompt --cwd /path/to/project
```

### Python CLI

```bash
# 项目摘要
python -m src.main summary

# 搜索命令
python -m src.main commands --query "git"

# 搜索工具
python -m src.main tools --query "file" --limit 10

# 路由提示
python -m src.main route "帮我创建一个新文件"
```

## 依赖关系

```mermaid
graph LR
    CLI[CLI模块] --> Runtime[Runtime模块]
    CLI --> Commands[Commands模块]
    CLI --> Tools[Tools模块]
    CLI --> Plugins[Plugins模块]
    CLI --> Config[Config模块]
```
