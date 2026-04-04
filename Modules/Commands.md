# Commands 模块

## 概述

Commands 模块负责斜杠命令（Slash Commands）的处理，包括内置命令、插件命令和 Skill 命令。

## 核心组件

### Rust 端 (`rust/crates/commands/`)

| 文件 | 职责 |
|------|------|
| `lib.rs` | 命令注册和处理 |

### Python 端 (`src/commands.py`)

| 功能 | 说明 |
|------|------|
| `load_command_snapshot()` | 从快照加载命令定义 |
| `get_commands()` | 获取命令列表 |
| `get_command()` | 获取单个命令 |
| `execute_command()` | 执行命令 shim |
| `render_command_index()` | 渲染命令索引 |

## 命令类型

### 内置命令

| 命令 | 职责 |
|------|------|
| `/help` | 显示帮助信息 |
| `/clear` | 清除对话历史 |
| `/compact` | 压缩会话 |
| `/cost` | 显示成本统计 |
| `/doctor` | 诊断环境问题 |
| `/init` | 初始化项目 |
| `/login` | 登录认证 |
| `/logout` | 登出 |
| `/memory` | 管理记忆 |
| `/permissions` | 管理权限 |
| `/pr-comments` | PR 评论 |
| `/review` | 代码审查 |
| `/status` | 显示状态 |
| `/terminal-setup` | 终端设置 |
| `/vim` | Vim 模式 |
| `/config` | 配置管理 |

### 插件命令

由插件提供的命令，来源标记为 `plugin`。

### Skill 命令

由 Skills 系统提供的命令，来源标记为 `skills`。

## 命令注册

### SlashCommand

```rust
pub struct SlashCommand {
    pub name: String,
    pub description: String,
    pub handler: fn(&str) -> Result<String, CommandError>,
}
```

### 命令发现

```rust
pub fn slash_command_specs() -> Vec<SlashCommand>;
pub fn suggest_slash_commands(query: &str) -> Vec<&'static str>;
pub fn resume_supported_slash_commands() -> Vec<&'static str>;
```

## 命令处理

### 命令处理器

```rust
pub fn handle_agents_slash_command(args: Option<&str>) -> Result<String, CommandError>;
pub fn handle_skills_slash_command(args: Option<&str>) -> Result<String, CommandError>;
pub fn handle_plugins_slash_command(args: Option<&str>) -> Result<String, CommandError>;
pub fn render_slash_command_help() -> String;
```

## Python 命令快照

### 加载快照

```python
SNAPSHOT_PATH = Path(__file__).resolve().parent / 'reference_data' / 'commands_snapshot.json'

@lru_cache(maxsize=1)
def load_command_snapshot() -> tuple[PortingModule, ...]:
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

### 命令过滤

```python
def get_commands(
    cwd: str | None = None, 
    include_plugin_commands: bool = True, 
    include_skill_commands: bool = True
) -> tuple[PortingModule, ...]:
    commands = list(PORTED_COMMANDS)
    
    if not include_plugin_commands:
        commands = [c for c in commands if 'plugin' not in c.source_hint.lower()]
    
    if not include_skill_commands:
        commands = [c for c in commands if 'skills' not in c.source_hint.lower()]
    
    return tuple(commands)
```

## 命令执行 Shim

```python
@dataclass(frozen=True)
class CommandExecution:
    name: str
    source_hint: str
    prompt: str
    handled: bool
    message: str

def execute_command(name: str, prompt: str = '') -> CommandExecution:
    module = get_command(name)
    if module is None:
        return CommandExecution(
            name=name, 
            source_hint='', 
            prompt=prompt, 
            handled=False, 
            message=f'Unknown mirrored command: {name}'
        )
    
    action = f"Mirrored command '{module.name}' from {module.source_hint} would handle prompt {prompt!r}."
    return CommandExecution(
        name=module.name, 
        source_hint=module.source_hint, 
        prompt=prompt, 
        handled=True, 
        message=action
    )
```

## 使用示例

### Rust 端

```rust
// 获取所有命令
let specs = slash_command_specs();
for spec in specs {
    println!("/{} - {}", spec.name, spec.description);
}

// 建议命令
let suggestions = suggest_slash_commands("co");
// 返回: ["/compact", "/config", "/cost"]
```

### Python 端

```python
# 获取所有命令
commands = get_commands()
for cmd in commands:
    print(f"{cmd.name} - {cmd.source_hint}")

# 搜索命令
matches = find_commands("git", limit=10)

# 执行命令
result = execute_command("/help", "show me usage")
print(result.message)

# 渲染命令索引
index = render_command_index(limit=20, query="config")
print(index)
```

## 命令索引渲染

```python
def render_command_index(limit: int = 20, query: str | None = None) -> str:
    modules = find_commands(query, limit) if query else list(PORTED_COMMANDS[:limit])
    lines = [f'Command entries: {len(PORTED_COMMANDS)}', '']
    
    if query:
        lines.append(f'Filtered by: {query}')
        lines.append('')
    
    lines.extend(f'- {module.name} — {module.source_hint}' for module in modules)
    return '\n'.join(lines)
```

## 依赖关系

```mermaid
graph LR
    Commands[Commands模块] --> CLI[CLI模块]
    Commands --> Runtime[Runtime模块]
    Commands --> Plugins[Plugins模块]
    Commands --> Skills[Skills模块]
    
    subgraph 命令类型
        BuiltIn[内置命令]
        Plugin[插件命令]
        Skill[Skill命令]
    end
    
    Commands --> BuiltIn
    Commands --> Plugin
    Commands --> Skill
