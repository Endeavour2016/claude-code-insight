# Tools 模块

## 概述

Tools 模块负责工具的注册、发现和执行。支持内置工具和 MCP 工具。

## 核心组件

### Rust 端 (`rust/crates/tools/`)

| 文件 | 职责 |
|------|------|
| `lib.rs` | 工具注册表和执行框架 |

### Python 端 (`src/tools.py`)

| 功能 | 说明 |
|------|------|
| `load_tool_snapshot()` | 从快照加载工具定义 |
| `get_tools()` | 获取工具列表 |
| `get_tool()` | 获取单个工具 |
| `execute_tool()` | 执行工具 shim |
| `filter_tools_by_permission_context()` | 按权限过滤工具 |

## 工具类型

### 内置工具

| 工具名 | 职责 |
|--------|------|
| `BashTool` | 执行 Bash 命令 |
| `FileReadTool` | 读取文件内容 |
| `FileEditTool` | 编辑文件 |
| `FileWriteTool` | 写入文件 |
| `GrepTool` | 搜索文件内容 |
| `GlobTool` | 搜索文件名 |
| `TaskTool` | 创建子任务 |
| `WebSearchTool` | 网络搜索 |
| `WebFetchTool` | 获取网页内容 |

### MCP 工具

MCP 工具命名格式：`mcp__{server_name}__{tool_name}`

```rust
pub fn mcp_tool_name(server_name: &str, tool_name: &str) -> String {
    format!("mcp__{}__{}", 
        normalize_name_for_mcp(server_name), 
        normalize_name_for_mcp(tool_name)
    )
}
```

## 工具注册表

### GlobalToolRegistry

```rust
pub struct GlobalToolRegistry {
    tools: BTreeMap<String, ToolDefinition>,
}

impl GlobalToolRegistry {
    pub fn new() -> Self;
    pub fn register(&mut self, tool: ToolDefinition);
    pub fn get(&self, name: &str) -> Option<&ToolDefinition>;
    pub fn list(&self) -> Vec<&ToolDefinition>;
}
```

### ToolDefinition

```rust
pub struct ToolDefinition {
    pub name: String,
    pub description: String,
    pub input_schema: Value,
}
```

## 工具执行

### ToolExecutor Trait

```rust
pub trait ToolExecutor {
    fn execute(&mut self, tool_name: &str, input: &str) -> Result<String, ToolError>;
}
```

### ToolError

```rust
pub struct ToolError {
    message: String,
}

impl ToolError {
    pub fn new(message: impl Into<String>) -> Self;
}
```

## 权限控制

### ToolPermissionContext

```python
@dataclass
class ToolPermissionContext:
    denied_tools: frozenset[str]
    denied_prefixes: frozenset[str]

    def blocks(self, tool_name: str) -> bool:
        if tool_name in self.denied_tools:
            return True
        for prefix in self.denied_prefixes:
            if tool_name.startswith(prefix):
                return True
        return False

    @classmethod
    def from_iterables(
        cls, 
        denied_tools: list[str], 
        denied_prefixes: list[str]
    ) -> Self;
```

## Python 工具快照

### 加载快照

```python
SNAPSHOT_PATH = Path(__file__).resolve().parent / 'reference_data' / 'tools_snapshot.json'

@lru_cache(maxsize=1)
def load_tool_snapshot() -> tuple[PortingModule, ...]:
    raw_entries = json.loads(SNAPSHOT_PATH.read_text())
    return tuple(
        PortingModule(
            name=entry['name'],
            responsibility=entry['responsibility'],
            source_hint=entry['source_hint'],
            status='mirrored',
        )
        for entry in raw_entries
    )
```

### 工具过滤

```python
def get_tools(
    simple_mode: bool = False,
    include_mcp: bool = True,
    permission_context: ToolPermissionContext | None = None,
) -> tuple[PortingModule, ...]:
    tools = list(PORTED_TOOLS)
    
    # 简单模式：只保留基础工具
    if simple_mode:
        tools = [t for t in tools if t.name in {'BashTool', 'FileReadTool', 'FileEditTool'}]
    
    # 排除 MCP 工具
    if not include_mcp:
        tools = [t for t in tools if 'mcp' not in t.name.lower()]
    
    return filter_tools_by_permission_context(tuple(tools), permission_context)
```

## 工具执行 Shim

```python
@dataclass(frozen=True)
class ToolExecution:
    name: str
    source_hint: str
    payload: str
    handled: bool
    message: str

def execute_tool(name: str, payload: str = '') -> ToolExecution:
    module = get_tool(name)
    if module is None:
        return ToolExecution(
            name=name, 
            source_hint='', 
            payload=payload, 
            handled=False, 
            message=f'Unknown mirrored tool: {name}'
        )
    
    action = f"Mirrored tool '{module.name}' from {module.source_hint} would handle payload {payload!r}."
    return ToolExecution(
        name=module.name, 
        source_hint=module.source_hint, 
        payload=payload, 
        handled=True, 
        message=action
    )
```

## 使用示例

### Rust 端

```rust
let mut registry = GlobalToolRegistry::new();
registry.register(ToolDefinition {
    name: "bash".to_string(),
    description: "Execute bash commands".to_string(),
    input_schema: json!({
        "type": "object",
        "properties": {
            "command": { "type": "string" }
        },
        "required": ["command"]
    }),
});

let tool = registry.get("bash");
```

### Python 端

```python
# 获取所有工具
tools = get_tools()

# 获取简单模式工具
tools = get_tools(simple_mode=True)

# 排除 MCP 工具
tools = get_tools(include_mcp=False)

# 使用权限上下文过滤
ctx = ToolPermissionContext.from_iterables(
    denied_tools=["BashTool"],
    denied_prefixes=["mcp__"]
)
tools = get_tools(permission_context=ctx)

# 执行工具
result = execute_tool("FileReadTool", '{"path": "/tmp/test.txt"}')
print(result.message)
```

## 依赖关系

```mermaid
graph LR
    Tools[Tools模块] --> Runtime[Runtime模块]
    Tools --> MCP[MCP模块]
    Tools --> Permissions[Permissions模块]
    
    subgraph 内置工具
        Bash[BashTool]
        File[FileTools]
        Search[SearchTools]
    end
    
    subgraph MCP工具
        MCPServer[MCP Server]
    end
    
    Tools --> 内置工具
    Tools --> MCP工具
