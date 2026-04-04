# 开发指南

## 环境要求

### Python 环境

- **Python**: 3.10+
- **包管理**: pip 或 uv

### Rust 环境

- **Rust**: 1.70+ (edition 2021)
- **Cargo**: 随 Rust 安装

## 项目结构

```
claw-code-main/
├── rust/                    # Rust 工作空间
│   ├── crates/
│   │   ├── api/            # API 客户端
│   │   ├── claw-cli/       # CLI 入口
│   │   ├── commands/       # 命令系统
│   │   ├── compat-harness/ # 兼容层
│   │   ├── lsp/            # LSP 集成
│   │   ├── plugins/        # 插件系统
│   │   ├── runtime/        # 核心运行时
│   │   ├── server/         # 服务端
│   │   └── tools/          # 工具系统
│   ├── docs/               # Rust 文档
│   └── Cargo.toml          # 工作空间配置
├── src/                     # Python 源码
│   ├── main.py             # CLI 入口
│   ├── runtime.py          # 运行时
│   ├── tools.py            # 工具
│   ├── commands.py         # 命令
│   └── reference_data/     # 快照数据
├── tests/                   # 测试
├── docs/                    # Wiki 文档
├── assets/                  # 资源文件
├── CLAW.md                  # 项目指南
├── PARITY.md               # 奇偶校验文档
└── README.md               # 项目说明
```

## 构建项目

### Rust 构建

```bash
cd rust

# 开发构建
cargo build

# 发布构建
cargo build --release

# 运行
cargo run -- "你的提示"
```

### Python 运行

```bash
# 项目摘要
python -m src.main summary

# 清单输出
python -m src.main manifest

# 奇偶校验
python -m src.main parity-audit

# 命令列表
python -m src.main commands --limit 20

# 工具列表
python -m src.main tools --limit 20

# 路由提示
python -m src.main route "帮我创建一个文件"
```

## 测试

### Rust 测试

```bash
cd rust

# 运行所有测试
cargo test --workspace

# 运行特定测试
cargo test -p runtime

# 运行特定测试函数
cargo test test_session_save_load

# 显示输出
cargo test -- --nocapture
```

### Python 测试

```bash
# 运行测试
python -m pytest tests/

# 详细输出
python -m pytest tests/ -v
```

## 代码规范

### Rust 规范

```bash
# 格式化
cargo fmt

# Lint 检查
cargo clippy --workspace --all-targets -- -D warnings

# 文档生成
cargo doc --workspace --open
```

### Lint 规则

```toml
# Cargo.toml
[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
pedantic = { level = "warn", priority = -1 }
module_name_repetitions = "allow"
missing_panics_doc = "allow"
missing_errors_doc = "allow"
```

## 调试

### Rust 调试

```bash
# 启用日志
RUST_LOG=debug cargo run

# 特定模块日志
RUST_LOG=runtime=debug cargo run
```

### Python 调试

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

## 添加新工具

### Rust 端

1. 在 `runtime/lib.rs` 中导出新工具：

```rust
pub use file_ops::{read_file, write_file, ...};
```

2. 实现工具函数：

```rust
pub fn read_file(path: &str) -> Result<ReadFileOutput, FileError> {
    let contents = fs::read_to_string(path)?;
    Ok(ReadFileOutput { contents })
}
```

3. 注册到工具注册表：

```rust
registry.register(ToolDefinition {
    name: "read_file".to_string(),
    description: "Read file contents".to_string(),
    input_schema: json!({
        "type": "object",
        "properties": {
            "path": { "type": "string" }
        },
        "required": ["path"]
    }),
});
```

### Python 端

1. 在 `reference_data/tools_snapshot.json` 中添加工具定义：

```json
[
    {
        "name": "NewTool",
        "responsibility": "描述工具职责",
        "source_hint": "runtime/new_tool.rs"
    }
]
```

2. 在 `tools.py` 中实现执行 shim：

```python
def execute_tool(name: str, payload: str = '') -> ToolExecution:
    if name == "NewTool":
        # 实现工具逻辑
        pass
```

## 添加新命令

### Rust 端

1. 在 `commands/lib.rs` 中添加命令处理：

```rust
pub fn handle_new_command(args: Option<&str>) -> Result<String, CommandError> {
    Ok("Command executed".to_string())
}
```

2. 注册到命令列表：

```rust
pub fn slash_command_specs() -> Vec<SlashCommand> {
    vec![
        SlashCommand {
            name: "new-command".to_string(),
            description: "New command description".to_string(),
            handler: handle_new_command,
        },
    ]
}
```

### Python 端

1. 在 `reference_data/commands_snapshot.json` 中添加命令定义。

## 添加新插件

1. 创建插件目录：

```bash
mkdir -p plugins/my-plugin/.claw-plugin
mkdir -p plugins/my-plugin/hooks
```

2. 创建清单文件 `plugin.json`：

```json
{
    "id": "my-plugin",
    "name": "My Plugin",
    "version": "1.0.0",
    "description": "My custom plugin",
    "hooks": {
        "PreToolUse": ["hooks/pre.sh"],
        "PostToolUse": ["hooks/post.sh"]
    }
}
```

3. 创建 Hook 脚本：

```bash
#!/bin/bash
# hooks/pre.sh
echo "Pre-tool hook: $CLAW_TOOL_NAME"
```

## 配置文件

### 项目配置 (`.claw.json`)

```json
{
    "model": "claude-opus-4-6",
    "max_tokens": 4096,
    "permission_mode": "ask",
    "mcp_servers": {
        "filesystem": {
            "command": "mcp-filesystem",
            "args": ["/home/user/projects"]
        }
    }
}
```

### 本地设置 (`.claw/settings.local.json`)

```json
{
    "api_key": "your-api-key",
    "base_url": "https://api.anthropic.com"
}
```

## 常见问题

### Q: 如何切换模型？

```bash
claw --model claude-sonnet-4 "你的提示"
```

### Q: 如何恢复会话？

```bash
claw --resume ~/.claw/sessions/session-id.json
```

### Q: 如何查看 Token 使用量？

```bash
# 在对话中使用 /cost 命令
/cost
```

### Q: 如何压缩会话？

```bash
# 在对话中使用 /compact 命令
/compact
```

## 贡献指南

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

### 提交规范

- `feat:` 新功能
- `fix:` 修复 bug
- `docs:` 文档更新
- `refactor:` 代码重构
- `test:` 测试相关
- `chore:` 构建/工具相关
