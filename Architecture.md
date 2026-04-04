# 架构设计

## 整体架构

Claw Code 采用分层架构设计，从上到下分为 CLI 层、运行时层、API 层、工具层、插件层和存储层。

```mermaid
graph TB
    subgraph "CLI 层"
        CLI[claw-cli<br/>命令行入口]
        Args[参数解析]
        Render[终端渲染]
    end
    
    subgraph "运行时层"
        Runtime[ConversationRuntime<br/>对话运行时]
        Session[Session<br/>会话管理]
        Permission[PermissionPolicy<br/>权限策略]
        Hook[HookRunner<br/>钩子运行器]
    end
    
    subgraph "API 层"
        APIClient[ProviderClient<br/>API客户端]
        OAuth[OAuth认证]
        SSE[SSE流解析]
    end
    
    subgraph "工具层"
        Tools[ToolExecutor<br/>工具执行器]
        MCP[MCP客户端]
        Bash[Bash执行]
        FileOps[文件操作]
    end
    
    subgraph "插件层"
        Plugin[PluginManager<br/>插件管理器]
        PluginHooks[Hook管道]
    end
    
    subgraph "存储层"
        Config[ConfigLoader<br/>配置加载]
        SessionStore[会话存储]
    end
    
    CLI --> Args --> Runtime
    Runtime --> Session
    Runtime --> Permission
    Runtime --> Hook
    Runtime --> APIClient
    Runtime --> Tools
    Tools --> MCP
    Tools --> Bash
    Tools --> FileOps
    Runtime --> Plugin
    Plugin --> PluginHooks
    Runtime --> Config
    Session --> SessionStore
    APIClient --> OAuth
    APIClient --> SSE
```

## 核心组件

### CLI 层

CLI 层负责用户交互和命令行参数处理：

| 组件 | 职责 |
|------|------|
| `claw-cli` | Rust 命令行入口，处理用户输入 |
| `main.py` | Python CLI 入口，支持多种子命令 |
| `render.rs` | 终端渲染，Markdown 流式输出 |

### 运行时层

运行时层是系统的核心，负责对话循环和状态管理：

| 组件 | 职责 |
|------|------|
| `ConversationRuntime` | 核心对话运行时，实现 Agent 循环 |
| `Session` | 会话数据结构，消息历史管理 |
| `PermissionPolicy` | 权限策略，控制工具调用权限 |
| `HookRunner` | 钩子运行器，执行插件钩子 |

### API 层

API 层负责与 AI 模型通信：

| 组件 | 职责 |
|------|------|
| `ProviderClient` | API 客户端抽象 |
| `ClawApiClient` | Claw API 提供商实现 |
| `OpenAiCompatClient` | OpenAI 兼容 API 实现 |
| `SseParser` | SSE 流解析器 |

### 工具层

工具层提供各种工具执行能力：

| 组件 | 职责 |
|------|------|
| `ToolExecutor` | 工具执行器 trait |
| `McpClient` | MCP 协议客户端 |
| `BashExecutor` | Bash 命令执行 |
| `FileOps` | 文件读写操作 |

### 插件层

插件层支持扩展功能：

| 组件 | 职责 |
|------|------|
| `PluginManager` | 插件生命周期管理 |
| `HookRunner` | 钩子管道执行 |

### 存储层

存储层负责持久化：

| 组件 | 职责 |
|------|------|
| `ConfigLoader` | 配置文件加载 |
| `SessionStore` | 会话持久化存储 |

## 设计决策

### 1. 双语言架构

**决策**: 采用 Python + Rust 混合实现

**原因**:
- Python 用于快速原型开发和验证
- Rust 用于生产环境的高性能实现
- 两者共享相同的设计理念和数据结构

### 2. Trait 抽象

**决策**: 使用 Trait 定义核心接口

**原因**:
- 支持依赖注入，便于测试
- 允许不同的实现替换
- 符合开闭原则

### 3. 会话压缩

**决策**: 实现 Token 估算和会话压缩

**原因**:
- 避免超出模型上下文限制
- 降低 API 成本
- 保持对话连续性

### 4. 权限模型

**决策**: 实现细粒度的权限控制

**原因**:
- 安全性考虑，防止危险操作
- 用户可控的工具访问
- 支持不同的安全策略

## 扩展机制

### 插件扩展

通过插件系统扩展功能：

1. 创建插件目录结构
2. 编写 `plugin.json` 清单
3. 实现 Hook 脚本
4. 安装到插件目录

### MCP 扩展

通过 MCP 协议添加新工具：

1. 实现 MCP 服务器
2. 配置 MCP 连接
3. 工具自动注册到运行时

### 命令扩展

添加新的斜杠命令：

1. 实现命令处理函数
2. 注册到命令注册表
3. 添加帮助文档
