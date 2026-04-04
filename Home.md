# Claw Code 源码 Wiki

## 项目简介

**Claw Code** 是一个 AI 编程助手工具的重写项目，采用 **Python + Rust** 混合架构。该项目是对原始 Claw Code 的逆向工程和重新实现，旨在提供一个开源的、可定制的 AI Agent 运行时框架。

### 核心特性

- **多语言实现**: Python 移植版本 + Rust 高性能运行时
- **Agent 运行时**: 支持多轮对话、工具调用、权限管理
- **MCP 协议支持**: 完整的 Model Context Protocol 实现
- **插件系统**: 支持 Hook 机制和生命周期管理
- **会话管理**: 支持会话持久化和恢复

### 技术栈

| 层级 | Python | Rust |
|------|--------|------|
| CLI入口 | `src/main.py` | `rust/crates/claw-cli/` |
| 运行时 | `src/runtime.py` | `rust/crates/runtime/` |
| API客户端 | `src/remote/` | `rust/crates/api/` |
| 工具系统 | `src/tools.py` | `rust/crates/tools/` |
| 命令系统 | `src/commands.py` | `rust/crates/commands/` |

## 文档导航

### 架构设计
- [Architecture](Architecture.md) - 整体架构设计和核心组件
- [Summary](Summary.md) - 架构总结与思考（核心问题解答）

### 模块文档
- [CLI 模块](Modules/CLI.md) - 命令行入口和用户交互
- [Runtime 模块](Modules/Runtime.md) - 核心对话运行时
- [API 模块](Modules/API.md) - AI 模型 API 通信
- [Tools 模块](Modules/Tools.md) - 工具注册和执行
- [Commands 模块](Modules/Commands.md) - 斜杠命令系统
- [Plugins 模块](Modules/Plugins.md) - 插件生命周期管理
- [MCP 模块](Modules/MCP.md) - Model Context Protocol 实现
- [Session 模块](Modules/Session.md) - 会话状态管理

### 其他文档
- [DataFlow](DataFlow.md) - 数据流和核心流程分析
- [Development](Development.md) - 开发指南和构建说明

## 项目状态

- **版本**: 0.1.0
- **许可证**: MIT
- **维护状态**: 活跃开发中

## 快速开始

```bash
# Rust 构建
cd rust
cargo build --release

# Python 运行
python -m src.main summary
python -m src.main manifest
```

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
│   └── Cargo.toml
├── src/                     # Python 源码
│   ├── main.py             # CLI 入口
│   ├── runtime.py          # 运行时
│   ├── tools.py            # 工具
│   ├── commands.py         # 命令
│   └── reference_data/     # 快照数据
├── tests/                   # 测试
├── docs/                    # Wiki 文档
├── assets/                  # 资源文件
└── CLAW.md                  # 项目指南
```
