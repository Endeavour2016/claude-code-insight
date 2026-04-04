# API 模块

## 概述

API 模块负责与 AI 模型 API 通信，处理认证、请求构建和流式响应解析。

## 核心组件

### 文件结构

| 文件 | 职责 |
|------|------|
| `lib.rs` | 模块导出 |
| `client.rs` | HTTP 客户端，请求构建 |
| `providers/mod.rs` | 提供商抽象 |
| `providers/claw_provider.rs` | Claw API 提供商实现 |
| `providers/openai_compat.rs` | OpenAI 兼容 API 实现 |
| `sse.rs` | SSE 流解析器 |
| `types.rs` | API 类型定义 |
| `error.rs` | 错误类型定义 |

## Provider 抽象

### ProviderKind

```rust
pub enum ProviderKind {
    Claw,
    OpenAiCompat,
}
```

### 提供商检测

```rust
pub fn detect_provider_kind(base_url: &str) -> ProviderKind;
pub fn resolve_model_alias(model: &str) -> String;
pub fn max_tokens_for_model(model: &str) -> u32;
```

## API 客户端

### ClawApiClient

```rust
pub struct ClawApiClient {
    base_url: String,
    auth_source: AuthSource,
    http_client: reqwest::Client,
}

pub enum AuthSource {
    OAuthToken(String),
    ApiKey(String),
    Environment,
}
```

### ProviderClient Trait

```rust
pub trait ProviderClient {
    async fn stream(&mut self, request: MessageRequest) 
        -> Result<Vec<StreamEvent>, ApiError>;
}
```

## 请求类型

### MessageRequest

```rust
pub struct MessageRequest {
    pub model: String,
    pub max_tokens: u32,
    pub messages: Vec<InputMessage>,
    pub system: Option<Vec<String>>,
    pub tools: Vec<ToolDefinition>,
    pub tool_choice: Option<ToolChoice>,
}
```

### InputMessage

```rust
pub struct InputMessage {
    pub role: String,
    pub content: Vec<InputContentBlock>,
}
```

### InputContentBlock

```rust
pub enum InputContentBlock {
    Text { text: String },
    Image { source: ImageSource },
    ToolUse { id: String, name: String, input: Value },
    ToolResult { 
        tool_use_id: String, 
        content: Vec<ToolResultContentBlock> 
    },
}
```

## 响应类型

### StreamEvent

```rust
pub enum StreamEvent {
    MessageStart(MessageStartEvent),
    ContentBlockStart(ContentBlockStartEvent),
    ContentBlockDelta(ContentBlockDeltaEvent),
    ContentBlockStop(ContentBlockStopEvent),
    MessageDelta(MessageDeltaEvent),
    MessageStop(MessageStopEvent),
}
```

### MessageResponse

```rust
pub struct MessageResponse {
    pub id: String,
    pub model: String,
    pub role: String,
    pub content: Vec<OutputContentBlock>,
    pub stop_reason: Option<String>,
    pub usage: Usage,
}
```

### OutputContentBlock

```rust
pub enum OutputContentBlock {
    Text { text: String },
    ToolUse { id: String, name: String, input: Value },
}
```

## SSE 解析

### SseParser

```rust
pub struct SseParser {
    buffer: String,
}

impl SseParser {
    pub fn new() -> Self;
    pub fn feed(&mut self, chunk: &str) -> Vec<SseEvent>;
    pub fn parse_frame(data: &str) -> Option<StreamEvent>;
}
```

### 事件格式

```
event: content_block_delta
data: {"index":0,"delta":{"type":"text_delta","text":"Hello"}}

event: content_block_stop
data: {"index":0}

event: message_stop
data: {}
```

## OAuth 认证

### PKCE 流程

```rust
pub fn generate_pkce_pair() -> PkceCodePair;
pub fn generate_state() -> String;
pub fn code_challenge_s256(verifier: &str) -> String;

pub struct PkceCodePair {
    pub code_verifier: String,
    pub code_challenge: String,
}
```

### Token 管理

```rust
pub fn save_oauth_credentials(path: &Path, token_set: &OAuthTokenSet) -> Result<(), Error>;
pub fn load_oauth_credentials(path: &Path) -> Result<Option<OAuthTokenSet>, Error>;
pub fn clear_oauth_credentials(path: &Path) -> Result<(), Error>;
pub fn oauth_token_is_expired(token_set: &OAuthTokenSet) -> bool;
```

### OAuthTokenSet

```rust
pub struct OAuthTokenSet {
    pub access_token: String,
    pub refresh_token: Option<String>,
    pub expires_at: Option<i64>,
    pub token_type: String,
}
```

## 使用示例

### 创建客户端

```rust
let client = ClawApiClient::new(
    "https://api.anthropic.com".to_string(),
    AuthSource::Environment,
);
```

### 发送请求

```rust
let request = MessageRequest {
    model: "claude-opus-4-6".to_string(),
    max_tokens: 4096,
    messages: vec![InputMessage {
        role: "user".to_string(),
        content: vec![InputContentBlock::Text { 
            text: "Hello!".to_string() 
        }],
    }],
    ..Default::default()
};

let events = client.stream(request).await?;
for event in events {
    match event {
        StreamEvent::ContentBlockDelta(delta) => {
            print!("{}", delta.delta.text);
        }
        _ => {}
    }
}
```

## 错误处理

### ApiError

```rust
pub enum ApiError {
    Http(reqwest::Error),
    Json(serde_json::Error),
    Auth(String),
    RateLimit { retry_after: Option<u64> },
    Server { status: u16, message: String },
}
```

## 依赖关系

```mermaid
graph LR
    API[API模块] --> HTTP[reqwest]
    API --> JSON[serde_json]
    API --> OAuth[OAuth模块]
    API --> SSE[SSE解析]
    
    subgraph Providers
        Claw[ClawProvider]
        OpenAI[OpenAICompat]
    end
    
    API --> Providers
