# Project Handover Skill

> 一键生成 Java 项目交接文档的 AI Agent Skill，让项目交接从「口口相传」变为「结构化知识库」。

适用于 **Cursor / Claude Code** 等支持 Agent Skill 的 AI 编程助手。

## 它能做什么

将一个 Java（Spring Boot + Maven + MyBatis）项目，自动分析并生成 **5 大模块**的结构化交接文档：

| 模块 | 输出内容 |
|------|---------|
| **项目架构** | 模块结构、技术栈、分层设计、核心依赖、配置中心、上下游服务关系图 |
| **接口文档** | REST API、Feign Client、MQ Producer/Consumer、定时任务，含请求/响应字段展开 |
| **数据库结构** | 表结构、索引设计、核心 SQL 分析、分库分表策略、ER 关系图 |
| **业务流程** | 核心流程的决策流程图 + 序列图（含异常分支）、状态机、异步消息流 |
| **高可用分析** | 幂等控制、并发控制、失败补偿、灰度开关、降级策略、限流策略的 6 维度覆盖度评估 |

所有图表均使用 **Mermaid** 语法，可直接在 Markdown 中渲染。

## 适用场景

- **新人入职**：快速了解接手项目的全貌，不再完全依赖「老员工口述」
- **人员离职交接**：自动沉淀项目知识，减少知识流失
- **项目梳理**：定期盘点项目架构、依赖和高可用覆盖度
- **代码审计**：结合设计文档交叉验证，发现文档与代码的不一致

## 前置要求

### 必需

- **AI 编程助手**：Cursor（Agent Mode）或 Claude Code
- **目标项目**：Java + Spring Boot + Maven + MyBatis/MyBatis-Plus

### 可选 MCP Server

Skill 可独立运行，但接入以下 MCP Server 可增强分析能力：

| MCP Server | 用途 | 不接入时的影响 |
|------------|------|-------------|
| **Maven-Decoder** | 深度分析内部依赖的源码（类结构、方法实现） | 内部依赖仅基于命名和 import 推断，无法查看源码 |
| **Confluence** | 获取设计文档，与代码分析结果交叉验证 | 跳过交叉验证阶段，输出结果仅依赖代码信息不全 |
| **其他输入型 MCP** | 获取设计文档，与代码分析结果交叉验证 | 跳过交叉验证阶段，不影响核心分析 |


## 安装

### Cursor

将本项目克隆到 Cursor 的 Skills 目录：

```bash
git clone https://github.com/<your-repo>/project-handover-skill.git \
  ~/.cursor/skills/project-handover-skill
```

### Claude Code

将本项目克隆到 Claude Code 的 Skills 目录：

```bash
git clone https://github.com/<your-repo>/project-handover-skill.git \
  ~/.claude/skills/project-handover-skill
```

安装完成后，AI 助手会自动识别该 Skill。

## 使用方式

在 AI 助手中用自然语言触发即可，以下是一些示例：

### 全量分析

```
帮我梳理这个项目，生成交接文档
```

### 指定模块

```
只分析架构和数据库结构
```

```
我只关心业务流程和高可用，其他不需要
```

### 结合设计文档

```
帮我梳理这个项目，Confluence 设计文档链接是 https://wiki.example.com/pages/viewpage.action?pageId=12345
```

```
帮我做项目交接，Confluence 上搜索关键词「订单服务」找一下设计文档
```

## 工作流程

```
Phase 0: 初始化
    │  确认项目根目录，解析分析范围
    ▼
Phase 1: 上下文收集
    │  扫描 pom.xml、包结构、配置文件
    │  分析内部依赖（Maven-Decoder）
    │  获取设计文档（Confluence，可选）
    ▼
Phase 1.5: 用户确认 ◀── 在此暂停，确认项目规模和分析范围
    │
    ▼
Phase 2: 模块分析
    │  第一批（可并行）：架构 + 接口 + 数据库
    │  第二批：业务流程（依赖接口和数据库结果）
    │  第三批：高可用（依赖业务流程结果）
    ▼
Phase 3: 交叉验证（如有设计文档）
    │  代码 vs 文档差异识别 → 嵌入到对应章节
    ▼
Phase 4: 输出生成
       写入 project-handover/ 目录
```

Phase 1.5 会展示项目规模摘要（文件数、Controller 数、表数量等），让你确认分析范围后再继续，避免浪费时间。

## 输出结构

分析完成后，在项目根目录生成 `project-handover/` 文件夹：

```
project-handover/
├── 00-overview.md           # 项目总览（技术栈、核心能力、中间件、文档索引）
├── 01-architecture.md       # 项目架构（模块结构、分层、依赖、架构图）
├── 02-api-docs.md           # 接口文档（REST / Feign / MQ / 定时任务）
├── 03-database.md           # 数据库结构（表结构、索引、SQL、ER 图）
├── 04-business-flow.md      # 业务流程（流程图 + 序列图 + 状态机）
├── 05-high-availability.md  # 高可用分析（6 维度覆盖评估）
└── .cache/                  # 中间分析文件（可忽略）
```

## 输出示例

### 项目总览（00-overview.md）

```markdown
## 技术栈概览

| 维度 | 版本/配置 |
|------|----------|
| Java | 11 |
| Spring Boot | 2.7.18 |
| 构建工具 | Maven |
| ORM | MyBatis-Plus 3.5.3 |

## 核心业务能力

1. 订单创建：接收上游请求，创建交易订单并推送至下游处理
2. 回调处理：接收下游处理结果，更新订单状态并通知上游
3. 对账补偿：定时扫描异常订单，触发重试或人工介入

## 中间件依赖

### ✅ 实际使用
| 中间件 | 用途 |
|--------|------|
| MySQL | 订单数据持久化，ShardingSphere 分库分表 |
| Redis | 分布式锁、幂等控制 |
| RocketMQ | 异步消息通知 |
```

### 业务流程图（04-business-flow.md）

生成的 Mermaid 序列图包含完整的条件分支：

```mermaid
sequenceDiagram
    participant C as Client
    participant S as OrderService
    participant DB as Database
    participant MQ as RocketMQ
    participant Ext as PaymentService

    C->>S: POST /api/v1/orders
    S->>DB: 查询幂等记录
    DB-->>S: record

    alt 记录已存在且状态为终态
        S-->>C: 返回幂等结果
    else 记录不存在
        S->>DB: 插入订单（INIT）
        S->>Ext: 调用支付服务
        alt 调用成功
            S->>DB: 更新状态（SUCCESS）
            S->>MQ: 发送成功通知
            S-->>C: 200 OK
        else 调用失败
            S->>DB: 更新状态（FAILED）
            S-->>C: 500 Error
        else 调用超时
            S->>DB: 标记待重试
            S-->>C: 202 Accepted
        end
    end
```

### 高可用覆盖汇总（05-high-availability.md）

```markdown
| 维度 | 状态 | 覆盖率 | 关键风险 |
|------|------|--------|---------|
| 幂等控制 | ✅ | 3/3 核心接口 | - |
| 并发控制 | ✅ | 3/3 核心操作 | - |
| 失败补偿 | ⚠️ | 2/3 核心流程 | 回调流程无补偿任务 |
| 灰度开关 | ✅ | 2 个 Apollo 开关 | - |
| 降级策略 | ❌ | 0/2 外部调用 | 支付服务调用无熔断降级 |
| 限流策略 | ❌ | 0 个接口 | 核心接口无限流保护 |
```

### 交叉验证差异（嵌入到各模块中）

当接入了 Confluence 设计文档时，差异会直接嵌入对应章节：

```markdown
> ⚠️ **设计文档差异**：设计文档描述返回值包含 `estimatedTime` 字段，
> 但代码实现的 Response DTO 中不存在该字段。
> 📄 来源：订单服务技术设计文档（pageId: 12345）
```

## 参数说明

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `modules` | 指定分析模块，逗号分隔：`architecture`, `api`, `database`, `flow`, `ha` | 全部 5 个模块 |
| `confluence_url` | Confluence 设计文档页面链接 | 无（跳过交叉验证） |
| `confluence_keyword` | Confluence 搜索关键词 | 无（跳过交叉验证） |

参数通过自然语言传递，无需记忆格式。例如「只看架构和接口」会自动映射为 `modules=architecture,api`。

## 项目结构

```
project-handover-skill/
├── SKILL.md                              # Skill 主文件（工作流定义）
├── references/
│   ├── architecture-guide.md             # 架构分析指引
│   ├── api-docs-guide.md                 # 接口文档分析指引
│   ├── database-guide.md                 # 数据库结构分析指引
│   ├── business-flow-guide.md            # 业务流程分析指引
│   ├── high-availability-guide.md        # 高可用分析指引
│   └── output-templates.md               # 输出格式模板
├── README.md
└── LICENSE                               # Apache License 2.0
```

## 常见问题

**Q: 分析需要多长时间？**

取决于项目规模。小型项目（<20 个 Java 文件）约 5-10 分钟，中型项目（50-100 个文件）约 15-30 分钟。可通过指定模块缩小范围来加速。

**Q: 支持 Gradle 项目吗？**

当前版本针对 Maven 项目优化（依赖分析基于 `pom.xml`）。Gradle 项目可能无法完整解析依赖树，但分层结构、接口、数据库等模块的分析仍然有效。

**Q: 没有 MCP Server 能用吗？**

可以。Maven-Decoder 和 Confluence 都是可选增强。没有它们，Skill 会自动降级：内部依赖基于命名推断，跳过交叉验证。核心 5 大模块的分析不受影响。

**Q: 支持多模块 Maven 项目吗？**

支持。会自动识别 `<modules>` 标签下的子模块，并分析模块间依赖关系。

## License

[Apache License 2.0](LICENSE)
