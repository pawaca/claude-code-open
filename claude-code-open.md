# Claude Code CLI 内置工具与 System Prompt 调研文档

> 本文档深入分析 Claude Code CLI v2.1.4 的内置工具系统设计和 System Prompt 工具指引策略，为自研 Agent 系统和内置工具设计提供参考。

## 目录

1. [工具系统架构概述](#1-工具系统架构概述)
2. [核心工具详解](#2-核心工具详解)
3. [工具设计规范](#3-工具设计规范)
4. [System Prompt 工具指引策略](#4-system-prompt-工具指引策略)
5. [权限与安全机制](#5-权限与安全机制)
6. [子代理系统](#6-子代理系统)
7. [设计启示与最佳实践](#7-设计启示与最佳实践)

---

## 1. 工具系统架构概述

### 1.1 核心架构

```
┌─────────────────────────────────────────────────────────────┐
│                    ConversationLoop                          │
│  ┌─────────────────────────────────────────────────────────┐│
│  │                   ToolRegistry                           ││
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       ││
│  │  │  BaseTool   │ │  BaseTool   │ │  BaseTool   │  ...  ││
│  │  │   (Bash)    │ │   (Read)    │ │   (Edit)    │       ││
│  │  └─────────────┘ └─────────────┘ └─────────────┘       ││
│  └─────────────────────────────────────────────────────────┘│
│                           ↓                                  │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              Permission System                           ││
│  │   allow | deny | ask → User Approval → Execute          ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

### 1.2 工具分类（25+ 工具）

| 类别 | 工具名称 | 用途 | 不可或缺性 |
|------|----------|------|-----------|
| **文件操作** | Read | 读取文件内容 | 核心：理解代码的基础 |
| | Write | 写入新文件 | 核心：生成代码能力 |
| | Edit | 精确编辑文件 | 核心：修改现有代码 |
| **搜索工具** | Glob | 按模式查找文件 | 核心：定位目标文件 |
| | Grep | 搜索文件内容 | 核心：理解代码结构 |
| **命令执行** | Bash | 执行 Shell 命令 | 核心：运行构建/测试/部署 |
| | KillShell | 终止后台进程 | 辅助：进程管理 |
| **网络工具** | WebFetch | 抓取网页内容 | 扩展：查阅文档 |
| | WebSearch | 网络搜索 | 扩展：获取最新信息 |
| **任务管理** | TodoWrite | 任务列表管理 | 核心：复杂任务追踪 |
| **子代理** | Task | 启动子代理 | 核心：分解复杂任务 |
| | TaskOutput | 获取任务输出 | 辅助：检查后台任务 |
| **编辑器** | NotebookEdit | Jupyter 编辑 | 扩展：数据科学场景 |
| **模式控制** | EnterPlanMode | 进入规划模式 | 辅助：复杂任务规划 |
| | ExitPlanMode | 退出规划模式 | 辅助：执行规划结果 |

---

## 2. 核心工具详解

### 2.1 Read 工具 - 文件读取

**设计目的**：让 AI 能够"看到"文件内容，是理解代码的基础。

**参数设计**：
```typescript
{
  file_path: string;  // 必须是绝对路径
  offset?: number;    // 起始行（长文件分页读取）
  limit?: number;     // 读取行数（默认 2000）
}
```

**返回值特点**：
- 使用 `cat -n` 格式，带行号显示（便于后续编辑定位）
- 支持多媒体：图片、PDF、Jupyter Notebook
- 超长行自动截断（2000 字符）
- 大输出自动持久化到临时文件

**Description 设计要点**：
```
- 明确说明支持的文件类型
- 强调路径必须是绝对路径
- 说明分页参数的使用场景
- 鼓励并行读取多个文件
```

### 2.2 Edit 工具 - 精确编辑

**设计目的**：通过字符串替换实现精确的代码修改。

**参数设计**：
```typescript
{
  file_path: string;   // 文件路径
  old_string: string;  // 要替换的文本
  new_string: string;  // 替换后的文本
  replace_all?: boolean; // 是否全局替换
}
```

**核心机制**：
1. **先读后写验证**：必须先用 Read 读取文件
2. **唯一性检查**：`old_string` 必须在文件中唯一（除非 `replace_all=true`）
3. **智能匹配**：支持智能引号转换、行号前缀移除
4. **外部修改检测**：检查文件是否被外部修改

**Description 设计要点**：
```
- 强调必须先 Read 再 Edit
- 解释 old_string 唯一性要求
- 说明 replace_all 的使用场景
- 提醒保留原始缩进格式
```

### 2.3 Bash 工具 - 命令执行

**设计目的**：执行系统命令，支持构建、测试、部署等操作。

**参数设计**：
```typescript
{
  command: string;              // 要执行的命令
  timeout?: number;             // 超时时间（默认 120s，最大 600s）
  description?: string;         // 命令描述（5-10 词）
  run_in_background?: boolean;  // 后台执行
  dangerouslyDisableSandbox?: boolean; // 禁用沙箱
}
```

**安全机制**：
- 危险命令黑名单检查
- 沙箱隔离执行（Bubblewrap）
- 审计日志记录
- 跨平台适配（Windows PowerShell/CMD）

**Description 设计要点**：
```
- 明确说明工具的使用场景
- 列举不应该用 Bash 的操作（应使用专用工具）
- 详细的 Git 操作指南
- PR 创建的完整流程
```

### 2.4 Grep 工具 - 内容搜索

**设计目的**：基于 ripgrep 的高效代码搜索。

**参数设计**：
```typescript
{
  pattern: string;           // 正则表达式
  path?: string;             // 搜索路径
  glob?: string;             // 文件筛选（如 "*.ts"）
  type?: string;             // 文件类型（js, py, rust 等）
  output_mode?: 'content' | 'files_with_matches' | 'count';
  '-i'?: boolean;            // 大小写不敏感
  '-n'?: boolean;            // 显示行号
  '-A'?: number;             // 后文行数
  '-B'?: number;             // 前文行数
  '-C'?: number;             // 上下文行数
  multiline?: boolean;       // 多行匹配
  head_limit?: number;       // 结果限制
  offset?: number;           // 结果偏移
}
```

**Description 设计要点**：
```
- 强调使用 Grep 工具而非 bash grep
- 说明不同输出模式的使用场景
- 提供模式语法示例
- 结果按修改时间排序
```

### 2.5 TodoWrite 工具 - 任务管理

**设计目的**：追踪复杂任务进度，让用户了解工作状态。

**参数设计**：
```typescript
{
  todos: Array<{
    content: string;     // 任务描述（祈使句形式）
    status: 'pending' | 'in_progress' | 'completed';
    activeForm: string;  // 进行时形式（如 "Running tests"）
  }>;
}
```

**使用规范**：
- 3 个以上步骤的任务才使用
- 同时只能有一个 `in_progress` 任务
- 完成后立即标记（不要批量标记）
- 全部完成后自动清空列表

**Description 设计要点**（超长 description 的典范）：
```
- 详细的使用场景说明（何时用、何时不用）
- 多个正例和反例
- 任务状态管理规范
- 完成标准定义
```

### 2.6 Task 工具 - 子代理系统

**设计目的**：启动专门化子代理处理复杂任务。

**参数设计**：
```typescript
{
  description: string;    // 任务描述（3-5 词）
  prompt: string;         // 详细任务指令
  subagent_type: string;  // 代理类型
  model?: 'sonnet' | 'opus' | 'haiku' | 'inherit';
  resume?: string;        // 恢复已有代理
  run_in_background?: boolean;
}
```

**内置代理类型**：
| 类型 | 用途 | 默认模型 | 可用工具 |
|------|------|----------|----------|
| general-purpose | 复杂搜索和多步骤任务 | inherit | 全部 |
| Explore | 快速代码库探索 | haiku | Glob, Grep, Read |
| Plan | 实现方案设计 | inherit | 全部（只读模式）|
| claude-code-guide | 文档查询 | inherit | Glob, Grep, Read, Web |

---

## 3. 工具设计规范

### 3.1 BaseTool 基类

```typescript
abstract class BaseTool<TInput, TOutput extends ToolResult> {
  abstract name: string;
  abstract description: string;
  abstract getInputSchema(): ToolDefinition['inputSchema'];
  abstract execute(input: TInput): Promise<TOutput>;

  // 权限检查（可选重写）
  async checkPermissions(input: TInput): Promise<PermissionCheckResult>;

  // 带重试和超时的执行包装器
  protected async executeWithRetryAndTimeout(
    executeFunc: () => Promise<TOutput>
  ): Promise<TOutput>;
}
```

### 3.2 输入 Schema 设计原则

**JSON Schema 格式**：
```typescript
{
  type: 'object',
  properties: {
    param_name: {
      type: 'string' | 'number' | 'boolean' | 'array' | 'object',
      description: '参数说明',
      enum?: ['option1', 'option2'],  // 枚举值
      default?: 'default_value',       // 默认值
    },
  },
  required: ['required_param'],  // 必需参数
}
```

**命名约定**：
- 工具名：PascalCase（如 `TodoWrite`）
- 参数名：snake_case（如 `file_path`）
- 布尔标志：使用原生 CLI 风格（如 `-i`, `-n`）

### 3.3 返回值设计

```typescript
interface ToolResult {
  success: boolean;
  output?: string;    // 成功时的输出
  error?: string;     // 失败时的错误信息
  errorCode?: number; // 错误码（便于程序化处理）
  data?: any;         // 结构化数据
  newMessages?: Message[]; // 追加消息（如图片、PDF）
}
```

### 3.4 Description 设计模式

**短描述型**（简单工具）：
```
- 一句话说明功能
- 关键使用提示
- 特殊限制说明
```

**长描述型**（复杂工具，如 TodoWrite）：
```
## 功能概述
一段话说明工具用途

## 使用场景
1. 场景 A
2. 场景 B

## 不适用场景
1. 反例 A
2. 反例 B

## 使用示例
<example>
user: ...
assistant: ...
<reasoning>
解释为什么这样使用
</reasoning>
</example>

## 参数说明
- param1: 说明
- param2: 说明

## 注意事项
- 注意点 1
- 注意点 2
```

---

## 4. System Prompt 工具指引策略

### 4.1 模块化提示词架构

System Prompt 由以下模块组成：

```typescript
const SYSTEM_PROMPT = [
  CORE_IDENTITY,        // 身份描述
  SECURITY_RULES,       // 安全规则
  OUTPUT_STYLE,         // 输出风格
  TOOL_GUIDELINES,      // 工具使用指南
  CODING_GUIDELINES,    // 代码编写指南
  GIT_GUIDELINES,       // Git 操作指南
  TASK_MANAGEMENT,      // 任务管理
  PERMISSION_MODES,     // 权限模式
  ENVIRONMENT_INFO,     // 环境信息
].join('\n\n');
```

### 4.2 工具使用指南（TOOL_GUIDELINES）

**核心原则**：
```
# Tool usage policy
- 文件搜索时优先使用 Task 工具（减少上下文）
- 主动使用 Task 工具的专门化代理
- 多工具并行调用以提高效率
- 使用专用工具而非 bash 命令
```

**具体指引**：

1. **专用工具优先**：
   ```
   - File search: Use Glob (NOT find or ls)
   - Content search: Use Grep (NOT grep or rg)
   - Read files: Use Read (NOT cat/head/tail)
   - Edit files: Use Edit (NOT sed/awk)
   - Write files: Use Write (NOT echo >/cat <<EOF)
   ```

2. **并行调用策略**：
   ```
   - 无依赖的工具调用应并行执行
   - 有依赖的工具调用应顺序执行
   - 用户要求"并行"时，必须在单个消息中发送多个工具调用
   ```

3. **代码库探索**：
   ```
   - 非精确查询时使用 Task + Explore 代理
   - 例如"客户端错误在哪里处理？" → 使用 Explore 代理
   - 精确查询（如特定类名）直接使用 Grep
   ```

### 4.3 权限模式说明

```typescript
const PERMISSION_MODES = {
  default: '默认模式：写文件、执行命令需要用户批准',
  acceptEdits: '自动批准文件编辑，其他操作仍需批准',
  bypassPermissions: '所有操作自动批准',
  plan: '规划模式：只允许只读工具',
  delegate: '委托模式：权限由父代理决定',
};
```

### 4.4 任务管理指引

**核心规则**：
```
- 3 步以上的任务使用 TodoWrite
- 实时更新任务状态
- 完成后立即标记（不要批量）
- 同时只有一个 in_progress 任务
```

**示例驱动**：
```
<example>
user: 添加暗黑模式切换
assistant: 创建任务列表：
1. 创建切换组件
2. 添加状态管理
3. 实现主题样式
4. 更新现有组件
5. 运行测试

<reasoning>
这是多步骤功能，需要追踪进度
</reasoning>
</example>
```

### 4.5 Git 操作指引

**安全协议**：
```
- 永不更新 git config
- 永不执行破坏性命令（除非明确要求）
- 永不跳过 hooks
- 永不 force push 到 main/master
- 谨慎使用 --amend
- 只在用户明确要求时才 commit
```

**Commit 流程**：
```
1. 并行执行 git status, git diff, git log
2. 分析变更并草拟 commit message
3. 添加文件并创建 commit
4. 验证 commit 成功
```

---

## 5. 权限与安全机制

### 5.1 三态权限模型

```typescript
interface PermissionCheckResult {
  behavior: 'allow' | 'deny' | 'ask';
  message?: string;
  updatedInput?: TInput;  // 可修正输入
}
```

**执行流程**：
```
工具调用 → 权限检查 →
  allow → 直接执行
  deny  → 返回错误
  ask   → 询问用户 → 批准/拒绝
```

### 5.2 安全检查机制

**Bash 工具安全检查**：
```typescript
// 危险命令黑名单
const DANGEROUS_COMMANDS = [
  'rm -rf /',
  'mkfs',
  'dd if=/dev/zero',
  ':(){ :|:& };:',  // fork bomb
];

// 警告模式
const WARNING_PATTERNS = [
  /rm\s+-rf/,
  /sudo\s+rm/,
  /curl.*\|\s*bash/,
];
```

**WebFetch 安全检查**：
```typescript
// 不安全域名
const unsafeDomains = [
  'localhost',
  '127.0.0.1',
  '169.254.169.254',  // AWS 元数据
];

// 私有 IP 检查
function isPrivateIP(host: string): boolean;
```

### 5.3 沙箱隔离

- Linux：使用 Bubblewrap 沙箱
- Windows：依赖进程隔离
- 特定命令（如 MCP）可跳过沙箱

---

## 6. 子代理系统

### 6.1 代理类型设计

```typescript
interface AgentTypeDefinition {
  agentType: string;       // 代理名称
  whenToUse: string;       // 使用场景说明
  tools?: string[];        // 可用工具列表
  forkContext?: boolean;   // 是否继承父对话上下文
  permissionMode?: string; // 权限模式
  model?: string;          // 默认模型
  getSystemPrompt?: () => string; // 系统提示词
}
```

### 6.2 内置代理

1. **general-purpose**：通用代理
   - 工具：全部
   - 用途：复杂搜索、多步骤任务

2. **Explore**：探索代理
   - 工具：Glob, Grep, Read
   - 模型：haiku（快速）
   - 用途：代码库快速探索

3. **Plan**：规划代理
   - 工具：全部（只读模式）
   - 用途：实现方案设计

4. **blueprint-worker**：蓝图工作者
   - 工具：全部
   - 方法：TDD（测试驱动开发）

### 6.3 代理调度策略

**System Prompt 中的指引**：
```
- 代码库探索 → 使用 Explore 代理
- 实现规划 → 使用 Plan 代理
- 文档查询 → 使用 claude-code-guide 代理
- 并行启动多个代理以提高效率
```

---

## 7. 设计启示与最佳实践

### 7.1 工具设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **单一职责** | 每个工具只做一件事 | Read 只读、Edit 只改 |
| **幂等性** | 相同输入产生相同结果 | Glob 搜索 |
| **可组合性** | 工具可以组合使用 | Read + Edit |
| **失败透明** | 清晰的错误信息 | 文件不存在、权限拒绝 |
| **安全优先** | 默认安全，显式授权 | 权限检查、沙箱 |

### 7.2 Description 写作技巧

1. **功能导向**：说明工具"能做什么"
2. **场景驱动**：说明"什么时候用"和"什么时候不用"
3. **示例丰富**：提供正例和反例
4. **限制明确**：说明参数约束和边界条件
5. **格式清晰**：使用 Markdown 结构化

### 7.3 System Prompt 组织策略

1. **模块化**：按功能分离不同指引
2. **优先级**：核心规则在前，细节在后
3. **示例驱动**：通过 `<example>` 标签提供具体示例
4. **条件指引**：针对不同场景给出不同建议
5. **动态生成**：根据上下文动态添加相关指引

### 7.4 工具选择矩阵

| 任务类型 | 推荐工具 | 不推荐 |
|----------|----------|--------|
| 读取文件 | Read | bash cat |
| 编辑文件 | Edit | bash sed |
| 搜索文件名 | Glob | bash find |
| 搜索内容 | Grep | bash grep |
| 执行命令 | Bash | - |
| 代码探索 | Task(Explore) | 直接 Grep |
| 复杂任务 | Task(general) | 单独执行 |

### 7.5 错误处理最佳实践

```typescript
// 1. 使用错误码便于程序化处理
return { success: false, error: '...', errorCode: 8 };

// 2. 提供可操作的错误信息
return {
  success: false,
  error: `File not found: ${path}. Use Glob to search for the file.`
};

// 3. 支持重试机制
class MyTool extends BaseTool {
  constructor() {
    super({
      maxRetries: 3,
      retryableErrors: [ErrorCode.NETWORK_TIMEOUT],
    });
  }
}
```

---

## 附录

### A. 完整工具列表

| # | 工具名 | 文件 | 必需性 |
|---|--------|------|--------|
| 1 | Bash | bash.ts | 核心 |
| 2 | KillShell | bash.ts | 辅助 |
| 3 | Read | file.ts | 核心 |
| 4 | Write | file.ts | 核心 |
| 5 | Edit | file.ts | 核心 |
| 6 | Glob | search.ts | 核心 |
| 7 | Grep | search.ts | 核心 |
| 8 | WebFetch | web.ts | 扩展 |
| 9 | WebSearch | API Server Tool | 扩展 |
| 10 | TodoWrite | todo.ts | 核心 |
| 11 | Task | agent.ts | 核心 |
| 12 | TaskOutput | agent.ts | 辅助 |
| 13 | NotebookEdit | notebook.ts | 扩展 |
| 14 | EnterPlanMode | planmode.ts | 辅助 |
| 15 | ExitPlanMode | planmode.ts | 辅助 |

### B. 关键配置项

```bash
# 环境变量
BASH_MAX_OUTPUT_LENGTH=30000        # Bash 输出限制
BASH_DEFAULT_TIMEOUT_MS=120000      # Bash 默认超时
BASH_MAX_BACKGROUND_SHELLS=10       # 最大后台任务数
GREP_TIMEOUT_MS=30000               # Grep 超时
CLAUDE_EDIT_REQUIRE_READ=true       # Edit 前必须 Read
```

### C. 参考源码路径

```
src/tools/
├── base.ts           # BaseTool 和 ToolRegistry
├── index.ts          # 工具注册
├── bash.ts           # Bash 和 KillShell
├── file.ts           # Read, Write, Edit
├── search.ts         # Glob, Grep
├── web.ts            # WebFetch
├── todo.ts           # TodoWrite
├── agent.ts          # Task, TaskOutput
├── notebook.ts       # NotebookEdit
└── planmode.ts       # PlanMode 工具

src/prompt/
├── templates.ts      # 提示词模板
├── builder.ts        # 提示词构建器
├── attachments.ts    # 动态附件
└── types.ts          # 类型定义
```

---

**文档版本**: v1.0
**基于版本**: Claude Code CLI v2.1.4
**调研日期**: 2026-02-04
