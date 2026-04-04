# Runtime 模块

## 概述

Runtime 模块是 Claw Code 的核心，负责对话运行时、会话管理、权限控制、Hook 执行等核心功能。

## 核心组件

### 文件结构

| 文件 | 职责 |
|------|------|
| `conversation.rs` | 对话运行时核心，Agent 循环实现 |
| `session.rs` | 会话数据结构和持久化 |
| `permissions.rs` | 权限策略和提示机制 |
| `hooks.rs` | Hook 事件和运行器 |
| `compact.rs` | 会话压缩和 Token 估算 |
| `mcp.rs` | MCP 工具命名和配置处理 |
| `mcp_client.rs` | MCP 客户端传输层 |
| `mcp_stdio.rs` | MCP stdio 进程管理 |
| `oauth.rs` | OAuth PKCE 认证流程 |
| `prompt.rs` | 系统提示构建 |
| `usage.rs` | Token 使用追踪和成本估算 |
| `sandbox.rs` | 沙箱执行环境 |
| `config.rs` | 运行时配置加载 |
| `bash.rs` | Bash 命令执行 |
| `file_ops.rs` | 文件操作（读、写、编辑） |
| `bootstrap.rs` | 启动引导阶段 |
| `remote.rs` | 远程会话支持 |

## ConversationRuntime

### 结构定义

```rust
pub struct ConversationRuntime<C, T> {
    session: Session,
    api_client: C,
    tool_executor: T,
    permission_policy: PermissionPolicy,
    system_prompt: Vec<String>,
    max_iterations: usize,
    usage_tracker: UsageTracker,
    hook_runner: HookRunner,
}
```

### 核心方法

```rust
impl<C: ApiClient, T: ToolExecutor> ConversationRuntime<C, T> {
    pub fn new(
        session: Session,
        api_client: C,
        tool_executor: T,
        permission_policy: PermissionPolicy,
        system_prompt: Vec<String>,
    ) -> Self;

    pub fn with_max_iterations(self, max_iterations: usize) -> Self;

    pub async fn run_turn(&mut self, user_message: ConversationMessage) 
        -> Result<TurnSummary, RuntimeError>;

    pub async fn run(&mut self, user_message: ConversationMessage) 
        -> Result<(), RuntimeError>;
}
```

### TurnSummary

```rust
pub struct TurnSummary {
    pub assistant_messages: Vec<ConversationMessage>,
    pub tool_results: Vec<ConversationMessage>,
    pub iterations: usize,
    pub usage: TokenUsage,
}
```

## Session 管理

### 消息角色

```rust
pub enum MessageRole {
    System,
    User,
    Assistant,
    Tool,
}
```

### 内容块类型

```rust
pub enum ContentBlock {
    Text { text: String },
    ToolUse { id: String, name: String, input: String },
    ToolResult { 
        tool_use_id: String, 
        tool_name: String, 
        output: String, 
        is_error: bool 
    },
}
```

### 会话持久化

```rust
impl Session {
    pub fn new() -> Self;
    pub fn save_to_path(&self, path: impl AsRef<Path>) -> Result<(), SessionError>;
    pub fn load_from_path(path: impl AsRef<Path>) -> Result<Self, SessionError>;
    pub fn to_json(&self) -> JsonValue;
    pub fn from_json(json: &JsonValue) -> Result<Self, SessionError>;
}
```

## 权限系统

### 权限模式

```rust
pub enum PermissionMode {
    AcceptAll,
    AskAlways,
    DenyAll,
}
```

### 权限策略

```rust
pub struct PermissionPolicy {
    mode: PermissionMode,
    allowed_tools: BTreeSet<String>,
    denied_tools: BTreeSet<String>,
}
```

### 权限请求流程

```mermaid
sequenceDiagram
    participant RT as Runtime
    participant PP as PermissionPolicy
    participant PPrompt as PermissionPrompter
    participant User as 用户
    
    RT->>PP: 检查工具权限
    alt 已允许
        PP-->>RT: Allow
    else 已拒绝
        PP-->>RT: Deny
    else 需要确认
        PP->>PPrompt: 请求用户确认
        PPrompt->>User: 显示确认对话框
        User-->>PPrompt: 用户决定
        PPrompt-->>PP: 返回决定
        PP-->>RT: Allow/Deny
    end
```

## 会话压缩

### 压缩配置

```rust
pub struct CompactionConfig {
    pub max_tokens: usize,
    pub preserve_recent_messages: usize,
}
```

### 压缩流程

```rust
pub fn should_compact(session: &Session, config: &CompactionConfig) -> bool;
pub fn estimate_session_tokens(session: &Session) -> usize;
pub fn compact_session(session: &Session, config: &CompactionConfig) -> CompactionResult;
```

## Hook 系统

### Hook 事件

```rust
pub enum HookEvent {
    PreToolUse { tool_name: String, input: String },
    PostToolUse { tool_name: String, input: String, output: String },
}
```

### Hook 运行器

```rust
pub struct HookRunner {
    hooks: Vec<HookConfig>,
}

impl HookRunner {
    pub fn run(&self, event: HookEvent) -> Result<HookRunResult, HookError>;
}
```

## 使用追踪

### Token 使用

```rust
pub struct TokenUsage {
    pub input_tokens: u64,
    pub output_tokens: u64,
    pub cache_creation_input_tokens: Option<u64>,
    pub cache_read_input_tokens: Option<u64>,
}
```

### 成本估算

```rust
pub struct UsageTracker {
    total_usage: TokenUsage,
    turn_usages: Vec<TokenUsage>,
}

pub fn pricing_for_model(model: &str) -> Option<ModelPricing>;
pub fn format_usd(cost: f64) -> String;
```

## Python 端 Runtime

### PortRuntime

```python
class PortRuntime:
    def route_prompt(self, prompt: str, limit: int = 5) -> list[RoutedMatch];
    def bootstrap_session(self, prompt: str, limit: int = 5) -> RuntimeSession;
```

### RuntimeSession

```python
@dataclass
class RuntimeSession:
    prompt: str
    context: PortContext
    setup: WorkspaceSetup
    system_init_message: str
    history: HistoryLog
    routed_matches: list[RoutedMatch]
    turn_result: TurnResult
    command_execution_messages: tuple[str, ...]
    tool_execution_messages: tuple[str, ...]
    stream_events: tuple[dict[str, object], ...]
    persisted_session_path: str
```

## 依赖关系

```mermaid
graph TB
    subgraph Runtime
        Conv[conversation.rs]
        Sess[session.rs]
        Perm[permissions.rs]
        Hook[hooks.rs]
        Comp[compact.rs]
        Usage[usage.rs]
    end
    
    Conv --> Sess
    Conv --> Perm
    Conv --> Hook
    Conv --> Comp
    Conv --> Usage
    
    Sess --> JSON[json.rs]
    Hook --> Config[config.rs]
    Comp --> Usage
