# Plugins 模块

## 概述

Plugins 模块负责插件的生命周期管理、Hook 执行和插件发现。

## 核心组件

### 文件结构

| 文件 | 职责 |
|------|------|
| `lib.rs` | 插件管理器和元数据定义 |
| `hooks.rs` | Hook 执行器 |

## 插件类型

### PluginKind

```rust
pub enum PluginKind {
    Builtin,   // 内置插件
    Bundled,   // 打包插件
    External,  // 外部安装
}
```

### 插件来源

| 类型 | 来源 | 示例 |
|------|------|------|
| `Builtin` | 系统内置 | 核心功能插件 |
| `Bundled` | 随应用打包 | `example-bundled`, `sample-hooks` |
| `External` | 用户安装 | 第三方插件 |

## 插件元数据

### PluginMetadata

```rust
pub struct PluginMetadata {
    pub id: String,
    pub name: String,
    pub version: String,
    pub description: String,
    pub kind: PluginKind,
    pub source: String,
    pub default_enabled: bool,
    pub root: Option<PathBuf>,
}
```

### 插件清单 (plugin.json)

```json
{
    "id": "sample-hooks",
    "name": "Sample Hooks Plugin",
    "version": "1.0.0",
    "description": "Sample plugin with pre/post hooks",
    "hooks": {
        "PreToolUse": ["hooks/pre.sh"],
        "PostToolUse": ["hooks/post.sh"]
    },
    "lifecycle": {
        "Init": ["hooks/init.sh"],
        "Shutdown": ["hooks/shutdown.sh"]
    }
}
```

## Hook 系统

### Hook 类型

```rust
pub struct PluginHooks {
    pub pre_tool_use: Vec<String>,   // 工具调用前
    pub post_tool_use: Vec<String>,  // 工具调用后
}

pub struct PluginLifecycle {
    pub init: Vec<String>,      // 插件初始化
    pub shutdown: Vec<String>,  // 插件关闭
}
```

### Hook 事件

```rust
pub enum HookEvent {
    PreToolUse { 
        tool_name: String, 
        input: String 
    },
    PostToolUse { 
        tool_name: String, 
        input: String, 
        output: String 
    },
}
```

### Hook 执行结果

```rust
pub struct HookRunResult {
    pub success: bool,
    pub output: String,
    pub error: Option<String>,
}
```

## 插件管理器

### PluginManager

```rust
pub struct PluginManager {
    plugins: BTreeMap<String, PluginMetadata>,
    config: PluginManagerConfig,
}

pub struct PluginManagerConfig {
    pub plugin_dirs: Vec<PathBuf>,
    pub auto_enable: bool,
}
```

### 核心方法

```rust
impl PluginManager {
    pub fn new(config: PluginManagerConfig) -> Self;
    
    pub fn discover(&mut self) -> Result<Vec<PluginMetadata>, PluginError>;
    
    pub fn load(&mut self, path: &Path) -> Result<PluginMetadata, PluginError>;
    
    pub fn get(&self, id: &str) -> Option<&PluginMetadata>;
    
    pub fn list(&self) -> Vec<&PluginMetadata>;
    
    pub fn enable(&mut self, id: &str) -> Result<(), PluginError>;
    
    pub fn disable(&mut self, id: &str) -> Result<(), PluginError>;
    
    pub fn run_hook(&self, event: HookEvent) -> Result<Vec<HookRunResult>, PluginError>;
}
```

## Hook 运行器

### HookRunner

```rust
pub struct HookRunner {
    hooks: Vec<HookConfig>,
}

pub struct HookConfig {
    pub event: HookEvent,
    pub command: String,
    pub timeout: Duration,
}

impl HookRunner {
    pub fn from_feature_config(config: &RuntimeFeatureConfig) -> Self;
    
    pub fn run(&self, event: HookEvent) -> Result<HookRunResult, HookError>;
    
    pub fn run_all(&self, event: HookEvent) -> Vec<Result<HookRunResult, HookError>>;
}
```

## 插件目录结构

### 标准结构

```
plugins/
├── .claw-plugin/
│   └── plugin.json      # 插件清单
├── hooks/
│   ├── pre.sh          # PreToolUse 钩子
│   └── post.sh         # PostToolUse 钩子
└── lib/
    └── plugin.py       # 插件逻辑（可选）
```

### Bundled 插件示例

```
rust/crates/plugins/bundled/sample-hooks/
├── .claw-plugin/
│   └── plugin.json
└── hooks/
    ├── pre.sh
    └── post.sh
```

## Hook 脚本示例

### pre.sh

```bash
#!/bin/bash
echo "Pre-tool hook executed"
echo "Tool: $CLAW_TOOL_NAME"
echo "Input: $CLAW_TOOL_INPUT"
```

### post.sh

```bash
#!/bin/bash
echo "Post-tool hook executed"
echo "Tool: $CLAW_TOOL_NAME"
echo "Output: $CLAW_TOOL_OUTPUT"
```

## 环境变量

Hook 脚本执行时可用的环境变量：

| 变量 | 说明 |
|------|------|
| `CLAW_TOOL_NAME` | 工具名称 |
| `CLAW_TOOL_INPUT` | 工具输入（JSON） |
| `CLAW_TOOL_OUTPUT` | 工具输出（仅 PostToolUse） |
| `CLAW_SESSION_ID` | 会话 ID |
| `CLAW_WORK_DIR` | 工作目录 |

## 使用示例

### 创建插件管理器

```rust
let config = PluginManagerConfig {
    plugin_dirs: vec![
        PathBuf::from("~/.claw/plugins"),
        PathBuf::from("./plugins"),
    ],
    auto_enable: true,
};

let mut manager = PluginManager::new(config);
let discovered = manager.discover()?;
```

### 运行 Hook

```rust
let result = manager.run_hook(HookEvent::PreToolUse {
    tool_name: "BashTool".to_string(),
    input: r#"{"command": "ls -la"}"#.to_string(),
})?;

if result.success {
    println!("Hook passed: {}", result.output);
} else {
    println!("Hook blocked: {:?}", result.error);
}
```

### 加载插件

```rust
let plugin = manager.load(Path::new("./plugins/my-plugin"))?;
println!("Loaded: {} v{}", plugin.name, plugin.version);
```

## 依赖关系

```mermaid
graph TB
    PM[PluginManager] --> Discover[插件发现]
    PM --> Load[插件加载]
    PM --> Hooks[Hook执行]
    
    Discover --> Scan[扫描目录]
    Discover --> Parse[解析清单]
    
    Load --> Validate[验证元数据]
    Load --> Register[注册插件]
    
    Hooks --> PreTool[PreToolUse]
    Hooks --> PostTool[PostToolUse]
    Hooks --> Lifecycle[生命周期]
    
    subgraph 插件来源
        Builtin[Builtin]
        Bundled[Bundled]
        External[External]
    end
    
    Discover --> 插件来源
