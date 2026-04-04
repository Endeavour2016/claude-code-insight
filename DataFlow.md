# 数据流分析

## 主对话流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant CLI as CLI
    participant RT as Runtime
    participant API as API Client
    participant TE as Tool Executor
    participant MCP as MCP Server
    
    U->>CLI: 输入 Prompt
    CLI->>RT: 创建/恢复会话
    RT->>RT: 构建系统提示
    RT->>API: 发送消息请求
    API-->>RT: SSE 流式响应
    
    loop 工具调用循环
        RT->>RT: 解析 Assistant 响应
        alt 需要工具调用
            RT->>TE: 执行工具
            TE->>MCP: 调用 MCP 工具
            MCP-->>TE: 返回结果
            TE-->>RT: 工具结果
            RT->>API: 继续对话
            API-->>RT: SSE 流式响应
        else 无需工具
            RT-->>CLI: 返回最终响应
        end
    end
    
    CLI-->>U: 渲染输出
```

## 认证流程

```mermaid
flowchart LR
    A[启动] --> B{检查 Token}
    B -->|存在| C[验证 Token]
    B -->|不存在| D[OAuth 流程]
    D --> E[生成 PKCE]
    E --> F[打开浏览器]
    F --> G[回调监听]
    G --> H[交换 Token]
    H --> I[保存 Token]
    C --> J[继续运行]
    I --> J
```

### OAuth PKCE 流程详解

1. **生成 PKCE 对**
   ```rust
   let pkce = generate_pkce_pair();
   // code_verifier: 随机字符串
   // code_challenge: SHA256(code_verifier) 的 Base64URL
   ```

2. **构建授权 URL**
   ```rust
   let auth_url = format!(
       "https://api.anthropic.com/oauth/authorize?{}",
       serde_urlencoded::to_string(&[
           ("client_id", "claw-code"),
           ("redirect_uri", &loopback_redirect_uri(port)),
           ("response_type", "code"),
           ("code_challenge", &pkce.code_challenge),
           ("code_challenge_method", "S256"),
           ("state", &generate_state()),
       ])?
   );
   ```

3. **监听回调**
   ```rust
   let listener = TcpListener::bind(("127.0.0.1", port))?;
   let (stream, _) = listener.accept()?;
   // 解析回调请求中的 code 和 state
   ```

4. **交换 Token**
   ```rust
   let token_response = http_post(
       "https://api.anthropic.com/oauth/token",
       &json!({
           "grant_type": "authorization_code",
           "code": auth_code,
           "code_verifier": pkce.code_verifier,
           "redirect_uri": loopback_redirect_uri(port),
       })
   )?;
   ```

## 会话压缩流程

```mermaid
flowchart TB
    A[检查 Token 数] --> B{超过阈值?}
    B -->|否| C[继续使用]
    B -->|是| D[生成压缩摘要]
    D --> E[保留关键消息]
    E --> F[替换历史]
    F --> G[添加继续消息]
    G --> C
```

### 压缩策略

```rust
pub struct CompactionConfig {
    pub max_tokens: usize,           // 最大 Token 数
    pub preserve_recent_messages: usize,  // 保留最近消息数
}

pub fn compact_session(session: &Session, config: &CompactionConfig) -> CompactionResult {
    // 1. 估算当前 Token 数
    let current_tokens = estimate_session_tokens(session);
    
    // 2. 生成摘要
    let summary = generate_summary(&session.messages[..session.messages.len() - config.preserve_recent_messages]);
    
    // 3. 构建新会话
    let mut new_messages = vec![
        ConversationMessage {
            role: MessageRole::System,
            blocks: vec![ContentBlock::Text {
                text: format!("Previous conversation summary:\n{}", summary),
            }],
            usage: None,
        },
    ];
    
    // 4. 保留最近消息
    new_messages.extend(
        session.messages[session.messages.len() - config.preserve_recent_messages..].to_vec()
    );
    
    CompactionResult {
        summary,
        original_tokens: current_tokens,
        compacted_tokens: estimate_session_tokens(&Session { version: 1, messages: new_messages }),
    }
}
```

## 工具执行流程

```mermaid
sequenceDiagram
    participant RT as Runtime
    participant PP as PermissionPolicy
    participant Hook as HookRunner
    participant TE as ToolExecutor
    participant MCP as MCP Server
    
    RT->>PP: 检查权限
    alt 允许
        PP-->>RT: Allow
    else 拒绝
        PP-->>RT: Deny
        RT-->>RT: 返回错误
    end
    
    RT->>Hook: PreToolUse Hook
    Hook-->>RT: Hook 结果
    
    alt Hook 阻止
        RT-->>RT: 返回错误
    end
    
    RT->>TE: 执行工具
    
    alt MCP 工具
        TE->>MCP: 调用 MCP
        MCP-->>TE: 返回结果
    else 内置工具
        TE->>TE: 本地执行
    end
    
    TE-->>RT: 工具结果
    
    RT->>Hook: PostToolUse Hook
    Hook-->>RT: Hook 结果
    
    RT-->>RT: 记录结果
```

## 权限检查流程

```mermaid
flowchart TB
    A[工具调用请求] --> B{检查模式}
    
    B -->|AcceptAll| C[直接允许]
    B -->|DenyAll| D[直接拒绝]
    B -->|AskAlways| E[询问用户]
    
    E --> F{用户选择}
    F -->|允许| G[记住选择?]
    F -->|拒绝| H[记住选择?]
    F -->|允许一次| C
    F -->|拒绝一次| D
    
    G -->|是| I[添加到允许列表]
    G -->|否| C
    
    H -->|是| J[添加到拒绝列表]
    H -->|否| D
    
    I --> C
    J --> D
    
    C --> K[执行工具]
    D --> L[返回错误]
```

## 插件 Hook 流程

```mermaid
sequenceDiagram
    participant RT as Runtime
    participant PM as PluginManager
    participant P1 as Plugin 1
    participant P2 as Plugin 2
    
    RT->>PM: 触发 PreToolUse 事件
    PM->>P1: 执行 pre.sh
    P1-->>PM: 返回结果
    PM->>P2: 执行 pre.sh
    P2-->>PM: 返回结果
    
    alt 任一 Hook 失败
        PM-->>RT: 阻止执行
    else 全部成功
        PM-->>RT: 允许执行
    end
    
    Note over RT: 执行工具...
    
    RT->>PM: 触发 PostToolUse 事件
    PM->>P1: 执行 post.sh
    P1-->>PM: 返回结果
    PM->>P2: 执行 post.sh
    P2-->>PM: 返回结果
    
    PM-->>RT: Hook 完成
```

## SSE 流解析流程

```mermaid
flowchart LR
    A[HTTP 响应流] --> B[SseParser]
    B --> C[解析事件类型]
    C --> D{事件类型}
    
    D -->|message_start| E[解析 MessageStartEvent]
    D -->|content_block_start| F[解析 ContentBlockStartEvent]
    D -->|content_block_delta| G[解析 ContentBlockDeltaEvent]
    D -->|content_block_stop| H[解析 ContentBlockStopEvent]
    D -->|message_delta| I[解析 MessageDeltaEvent]
    D -->|message_stop| J[解析 MessageStopEvent]
    
    E --> K[返回 StreamEvent]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

## 消息路由流程

```mermaid
flowchart TB
    A[用户输入] --> B[分词]
    B --> C[匹配命令]
    B --> D[匹配工具]
    
    C --> E{命令匹配?}
    E -->|是| F[执行命令]
    E -->|否| G[无匹配]
    
    D --> H{工具匹配?}
    H -->|是| I[记录工具]
    H -->|否| G
    
    F --> J[返回结果]
    I --> K[构建请求]
    K --> L[发送到 API]
    L --> M[流式响应]
    M --> N[渲染输出]
```

## 状态转换图

### 会话状态

```mermaid
stateDiagram-v2
    [*] --> Idle: 启动
    Idle --> Processing: 用户输入
    Processing --> WaitingAPI: 发送请求
    WaitingAPI --> Processing: 收到响应
    Processing --> WaitingTool: 工具调用
    WaitingTool --> Processing: 工具结果
    Processing --> Idle: 完成
    Processing --> Error: 错误
    Error --> Idle: 恢复
```

### 工具状态

```mermaid
stateDiagram-v2
    [*] --> Pending: 请求执行
    Pending --> Checking: 权限检查
    Checking --> Allowed: 允许
    Checking --> Denied: 拒绝
    Allowed --> PreHook: PreToolUse
    PreHook --> Executing: Hook 通过
    PreHook --> Blocked: Hook 阻止
    Executing --> PostHook: 执行完成
    PostHook --> Completed: Hook 完成
    Denied --> [*]
    Blocked --> [*]
    Completed --> [*]
```
