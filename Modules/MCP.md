# MCP 模块

## 概述

MCP (Model Context Protocol) 模块实现了完整的 MCP 协议支持，允许 Claw Code 与外部工具服务器通信。

## 核心组件

### 文件结构

| 文件 | 职责 |
|------|------|
| `mcp.rs` | MCP 工具命名和配置处理 |
| `mcp_client.rs` | MCP 客户端传输层 |
| `mcp_stdio.rs` | MCP stdio 进程管理和协议类型 |

## MCP 传输类型

### McpServerConfig

```rust
pub enum McpServerConfig {
    Stdio(McpStdioServerConfig),
    Sse(McpRemoteServerConfig),
    Http(McpRemoteServerConfig),
    Ws(McpWebSocketServerConfig),
    ManagedProxy(McpManagedProxyServerConfig),
    Sdk(McpSdkServerConfig),
}
```

### 传输类型说明

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| `Stdio` | 标准输入输出 | 本地进程通信 |
| `Sse` | Server-Sent Events | HTTP 流式通信 |
| `Http` | HTTP 长轮询 | HTTP 请求响应 |
| `Ws` | WebSocket | 双向实时通信 |
| `ManagedProxy` | 托管代理 | Claw 托管服务 |
| `Sdk` | SDK 内嵌 | 内置工具 |

## MCP 客户端

### McpClientTransport

```rust
pub trait McpClientTransport {
    async fn initialize(&mut self, params: McpInitializeParams) 
        -> Result<McpInitializeResult, McpError>;
    
    async fn list_tools(&mut self) 
        -> Result<McpListToolsResult, McpError>;
    
    async fn call_tool(&mut self, params: McpToolCallParams) 
        -> Result<McpToolCallResult, McpError>;
    
    async fn list_resources(&mut self) 
        -> Result<McpListResourcesResult, McpError>;
    
    async fn read_resource(&mut self, params: McpReadResourceParams) 
        -> Result<McpReadResourceResult, McpError>;
}
```

### 传输实现

```rust
pub struct McpStdioTransport {
    process: McpStdioProcess,
}

pub struct McpRemoteTransport {
    url: String,
    headers: BTreeMap<String, String>,
}

pub struct McpSdkTransport {
    tools: Vec<McpTool>,
}
```

## MCP 协议类型

### 初始化

```rust
pub struct McpInitializeParams {
    pub protocol_version: String,
    pub client_info: McpInitializeClientInfo,
    pub capabilities: McpClientCapabilities,
}

pub struct McpInitializeResult {
    pub protocol_version: String,
    pub server_info: McpInitializeServerInfo,
    pub capabilities: McpServerCapabilities,
}
```

### 工具

```rust
pub struct McpTool {
    pub name: String,
    pub description: Option<String>,
    pub input_schema: Value,
}

pub struct McpListToolsParams {
    pub cursor: Option<String>,
}

pub struct McpListToolsResult {
    pub tools: Vec<McpTool>,
    pub next_cursor: Option<String>,
}

pub struct McpToolCallParams {
    pub name: String,
    pub arguments: Option<Value>,
}

pub struct McpToolCallResult {
    pub content: Vec<McpToolCallContent>,
    pub is_error: bool,
}

pub enum McpToolCallContent {
    Text { text: String },
    Image { data: String, mime_type: String },
}
```

### 资源

```rust
pub struct McpResource {
    pub uri: String,
    pub name: String,
    pub description: Option<String>,
    pub mime_type: Option<String>,
}

pub struct McpListResourcesResult {
    pub resources: Vec<McpResource>,
    pub next_cursor: Option<String>,
}

pub struct McpReadResourceParams {
    pub uri: String,
}

pub struct McpReadResourceResult {
    pub contents: Vec<McpResourceContents>,
}
```

## JSON-RPC 协议

### 请求和响应

```rust
pub struct JsonRpcRequest {
    pub jsonrpc: String,
    pub id: JsonRpcId,
    pub method: String,
    pub params: Option<Value>,
}

pub struct JsonRpcResponse {
    pub jsonrpc: String,
    pub id: JsonRpcId,
    pub result: Option<Value>,
    pub error: Option<JsonRpcError>,
}

pub struct JsonRpcError {
    pub code: i32,
    pub message: String,
    pub data: Option<Value>,
}
```

## 工具命名

### 命名规范

```rust
pub fn normalize_name_for_mcp(name: &str) -> String {
    name.chars()
        .map(|ch| match ch {
            'a'..='z' | 'A'..='Z' | '0'..='9' | '_' | '-' => ch,
            _ => '_',
        })
        .collect()
}

pub fn mcp_tool_prefix(server_name: &str) -> String {
    format!("mcp__{}__", normalize_name_for_mcp(server_name))
}

pub fn mcp_tool_name(server_name: &str, tool_name: &str) -> String {
    format!("{}{}", 
        mcp_tool_prefix(server_name), 
        normalize_name_for_mcp(tool_name)
    )
}
```

### 示例

```
服务器: "github-api"
工具: "create_issue"

MCP 工具名: "mcp__github_api__create_issue"
```

## Stdio 进程管理

### McpStdioProcess

```rust
pub struct McpStdioProcess {
    child: Child,
    stdin: ChildStdin,
    stdout: BufReader<ChildStdout>,
    pending_requests: BTreeMap<JsonRpcId, oneshot::Sender<JsonRpcResponse>>,
}

pub fn spawn_mcp_stdio_process(
    command: &str, 
    args: &[String], 
    env: &BTreeMap<String, String>
) -> Result<McpStdioProcess, McpError>;
```

## 配置哈希

用于检测配置变化：

```rust
pub fn scoped_mcp_config_hash(config: &ScopedMcpServerConfig) -> String {
    match &config.config {
        McpServerConfig::Stdio(stdio) => format!(
            "stdio|{}|{}|{}",
            stdio.command,
            render_command_signature(&stdio.args),
            render_env_signature(&stdio.env)
        ),
        McpServerConfig::Sse(remote) => format!(
            "sse|{}|{}|{}|{}",
            remote.url,
            render_env_signature(&remote.headers),
            remote.headers_helper.as_deref().unwrap_or(""),
            render_oauth_signature(remote.oauth.as_ref())
        ),
        // ...
    }
}
```

## 使用示例

### 配置 MCP 服务器

```json
{
    "mcpServers": {
        "filesystem": {
            "command": "mcp-filesystem",
            "args": ["/home/user/projects"],
            "env": {}
        },
        "github": {
            "url": "https://mcp.github.com/sse",
            "headers": {
                "Authorization": "Bearer ${GITHUB_TOKEN}"
            }
        }
    }
}
```

### 使用 MCP 工具

```rust
// 初始化传输
let mut transport = McpStdioTransport::new(
    "mcp-filesystem",
    &["/home/user/projects"],
    &Default::default(),
)?;

// 初始化连接
let result = transport.initialize(McpInitializeParams {
    protocol_version: "2024-11-05".to_string(),
    client_info: McpInitializeClientInfo {
        name: "claw-code".to_string(),
        version: "0.1.0".to_string(),
    },
    capabilities: Default::default(),
})?;

// 列出工具
let tools = transport.list_tools()?;
for tool in tools.tools {
    println!("{}: {}", tool.name, tool.description.unwrap_or_default());
}

// 调用工具
let result = transport.call_tool(McpToolCallParams {
    name: "read_file".to_string(),
    arguments: Some(json!({ "path": "/home/user/projects/test.txt" })),
})?;
```

## 依赖关系

```mermaid
graph TB
    subgraph MCP模块
        Config[mcp.rs 配置]
        Client[mcp_client.rs 客户端]
        Stdio[mcp_stdio.rs 进程]
    end
    
    Config --> Client
    Client --> Stdio
    
    subgraph 传输类型
        StdioTransport[Stdio]
        SseTransport[SSE]
        HttpTransport[HTTP]
        WsTransport[WebSocket]
    end
    
    Client --> 传输类型
    
    subgraph 协议
        JSONRPC[JSON-RPC]
        Tools[工具协议]
        Resources[资源协议]
    end
    
    Stdio --> JSONRPC
    Client --> Tools
    Client --> Resources
