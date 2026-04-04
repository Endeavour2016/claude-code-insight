# Session 模块

## 概述

Session 模块负责会话状态管理，包括消息历史、内容块和会话持久化。

## 核心组件

### 文件结构

| 文件 | 职责 |
|------|------|
| `session.rs` | 会话数据结构和持久化 |
| `json.rs` | JSON 解析和序列化 |

## 数据结构

### Session

```rust
pub struct Session {
    pub version: u32,
    pub messages: Vec<ConversationMessage>,
}
```

### ConversationMessage

```rust
pub struct ConversationMessage {
    pub role: MessageRole,
    pub blocks: Vec<ContentBlock>,
    pub usage: Option<TokenUsage>,
}
```

### MessageRole

```rust
pub enum MessageRole {
    System,     // 系统消息
    User,       // 用户消息
    Assistant,  // 助手消息
    Tool,       // 工具结果消息
}
```

### ContentBlock

```rust
pub enum ContentBlock {
    Text {
        text: String,
    },
    ToolUse {
        id: String,
        name: String,
        input: String,
    },
    ToolResult {
        tool_use_id: String,
        tool_name: String,
        output: String,
        is_error: bool,
    },
}
```

## 会话持久化

### 保存会话

```rust
impl Session {
    pub fn save_to_path(&self, path: impl AsRef<Path>) -> Result<(), SessionError> {
        fs::write(path, self.to_json().render())?;
        Ok(())
    }
}
```

### 加载会话

```rust
impl Session {
    pub fn load_from_path(path: impl AsRef<Path>) -> Result<Self, SessionError> {
        let contents = fs::read_to_string(path)?;
        Self::from_json(&JsonValue::parse(&contents)?)
    }
}
```

### JSON 序列化

```rust
impl Session {
    pub fn to_json(&self) -> JsonValue {
        JsonValue::Object(vec![
            ("version".to_string(), JsonValue::Number(self.version as f64)),
            ("messages".to_string(), JsonValue::Array(
                self.messages.iter().map(|m| m.to_json()).collect()
            )),
        ].into_iter().collect())
    }
    
    pub fn from_json(json: &JsonValue) -> Result<Self, SessionError> {
        let version = json.get("version").and_then(|v| v.as_u64()).unwrap_or(1) as u32;
        let messages = json.get("messages")
            .and_then(|v| v.as_array())
            .map(|arr| arr.iter().filter_map(|m| ConversationMessage::from_json(m).ok()).collect())
            .unwrap_or_default();
        
        Ok(Self { version, messages })
    }
}
```

## 会话文件格式

### JSON 格式

```json
{
    "version": 1,
    "messages": [
        {
            "role": "user",
            "blocks": [
                {
                    "type": "text",
                    "text": "Hello, how are you?"
                }
            ],
            "usage": null
        },
        {
            "role": "assistant",
            "blocks": [
                {
                    "type": "text",
                    "text": "I'm doing well, thank you!"
                }
            ],
            "usage": {
                "input_tokens": 10,
                "output_tokens": 8
            }
        },
        {
            "role": "user",
            "blocks": [
                {
                    "type": "text",
                    "text": "Create a file"
                }
            ]
        },
        {
            "role": "assistant",
            "blocks": [
                {
                    "type": "tool_use",
                    "id": "toolu_123",
                    "name": "FileWriteTool",
                    "input": "{\"path\": \"/tmp/test.txt\", \"content\": \"Hello\"}"
                }
            ]
        },
        {
            "role": "tool",
            "blocks": [
                {
                    "type": "tool_result",
                    "tool_use_id": "toolu_123",
                    "tool_name": "FileWriteTool",
                    "output": "File created successfully",
                    "is_error": false
                }
            ]
        }
    ]
}
```

## 错误处理

### SessionError

```rust
pub enum SessionError {
    Io(std::io::Error),
    Json(JsonError),
    Format(String),
}

impl Display for SessionError {
    fn fmt(&self, f: &mut Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::Io(error) => write!(f, "{error}"),
            Self::Json(error) => write!(f, "{error}"),
            Self::Format(error) => write!(f, "{error}"),
        }
    }
}
```

## 会话存储路径

### Python 端

```python
# src/session_store.py

DEFAULT_SESSION_DIR = Path.home() / ".claw" / "sessions"

def save_session(session: Session, session_id: str) -> str:
    path = DEFAULT_SESSION_DIR / f"{session_id}.json"
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(session.to_json())
    return str(path)

def load_session(session_id: str) -> Session | None:
    path = DEFAULT_SESSION_DIR / f"{session_id}.json"
    if not path.exists():
        return None
    return Session.from_json(path.read_text())
```

### Rust 端

```rust
const DEFAULT_SESSION_DIR: &str = ".claw/sessions";

fn session_path(session_id: &str) -> PathBuf {
    dirs::home_dir()
        .unwrap_or_else(|| PathBuf::from("."))
        .join(DEFAULT_SESSION_DIR)
        .join(format!("{}.json", session_id))
}
```

## 使用示例

### 创建新会话

```rust
let mut session = Session::new();

session.messages.push(ConversationMessage {
    role: MessageRole::User,
    blocks: vec![ContentBlock::Text {
        text: "Hello!".to_string(),
    }],
    usage: None,
});
```

### 添加工具调用

```rust
session.messages.push(ConversationMessage {
    role: MessageRole::Assistant,
    blocks: vec![ContentBlock::ToolUse {
        id: "toolu_001".to_string(),
        name: "BashTool".to_string(),
        input: r#"{"command": "ls -la"}"#.to_string(),
    }],
    usage: Some(TokenUsage {
        input_tokens: 10,
        output_tokens: 5,
        cache_creation_input_tokens: None,
        cache_read_input_tokens: None,
    }),
});

session.messages.push(ConversationMessage {
    role: MessageRole::Tool,
    blocks: vec![ContentBlock::ToolResult {
        tool_use_id: "toolu_001".to_string(),
        tool_name: "BashTool".to_string(),
        output: "total 0\n".to_string(),
        is_error: false,
    }],
    usage: None,
});
```

### 保存和加载

```rust
// 保存
session.save_to_path("/path/to/session.json")?;

// 加载
let loaded = Session::load_from_path("/path/to/session.json")?;

// 恢复会话
let runtime = ConversationRuntime::new(
    loaded,
    api_client,
    tool_executor,
    permission_policy,
    system_prompt,
);
```

## 会话压缩

当会话 Token 数超过阈值时，需要进行压缩：

```rust
// 检查是否需要压缩
if should_compact(&session, &CompactionConfig::default()) {
    let result = compact_session(&session, &CompactionConfig::default());
    
    // 创建新会话，保留压缩摘要
    let mut new_session = Session::new();
    new_session.messages.push(ConversationMessage {
        role: MessageRole::System,
        blocks: vec![ContentBlock::Text {
            text: result.summary,
        }],
        usage: None,
    });
}
```

## 依赖关系

```mermaid
graph TB
    Session[Session模块] --> JSON[JSON模块]
    Session --> Usage[Usage模块]
    
    subgraph 数据结构
        S[Session]
        M[ConversationMessage]
        B[ContentBlock]
        R[MessageRole]
    end
    
    S --> M
    M --> B
    M --> R
    
    subgraph 持久化
        Save[save_to_path]
        Load[load_from_path]
    end
    
    Session --> 持久化
