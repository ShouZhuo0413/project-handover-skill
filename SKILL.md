---
name: project-handover-skill
description: "Java 项目交接/梳理技能。对 Spring Boot + Maven + MyBatis 项目进行深度分析，生成结构化的项目知识文档。覆盖 5 大模块：项目架构、接口文档、数据库结构、业务流程（Mermaid）、高可用分析（幂等/并发/补偿/灰度/降级/限流）。支持与 Confluence 设计文档交叉验证。适用场景：(1) 新员工入职接手项目 (2) 老员工离职交接项目 (3) 项目梳理与知识沉淀。关键词：项目交接、项目梳理、入职、接手、交接文档、架构分析、接口文档、数据库分析、业务流程、高可用。"
---

# Project Handover Skill

对 Java（Spring Boot + Maven + MyBatis/MyBatis-Plus）项目进行深度分析，生成结构化的交接知识文档。

## 参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| modules | 指定分析模块，逗号分隔 | 全部（architecture,api,database,flow,ha） |
| confluence_url | Confluence 设计文档链接（可选） | 无 |
| confluence_keyword | Confluence 搜索关键词（可选） | 无 |

用户可通过自然语言指定，如「只分析架构和数据库」→ modules=architecture,database。

## 工作流

### Phase 0: 初始化

1. 确认项目根目录，定位 `pom.xml`
2. 解析用户指定的模块范围（默认全量 5 模块）
3. 询问用户是否有 Confluence 设计文档链接或搜索关键词
4. 创建输出目录 `project-handover/`

### Phase 1: 上下文收集

**1.1 项目基础信息**

扫描以下内容建立项目认知：
- `pom.xml`：groupId、artifactId、版本、父 POM、Maven 模块结构
- 依赖树：区分「实际使用」和「引入但未使用」的依赖
  - 实际使用判定：代码中有 import 对应包的类
  - 中间件依赖重点关注：MySQL、Redis/Codis、RocketMQ、Elasticsearch、Ceph/S3、分布式锁
- 包结构：识别分层（controller / service / domain / infrastructure / repository / mapper 等）
- Spring 配置：`application.yml` / `application.properties`、Apollo 配置 namespace

**1.2 设计文档获取（可选）**

如用户提供了 Confluence 信息：
- 链接 → 提取 pageId，通过 Confluence MCP `get_page` 获取内容
- 关键词 → 通过 Confluence MCP `search` 搜索，展示结果让用户确认后获取

设计文档用于 Phase 3 交叉验证。

**1.3 外部依赖分析（MUST 执行检测）**

在 Phase 1.1 扫描 pom.xml 后，自动执行以下步骤：

**Step 1: 生成内部依赖清单**
从 pom.xml 中筛选所有非开源依赖（排除 org.springframework、org.apache、com.google、com.fasterxml 等开源 groupId），生成「内部依赖清单」。

**Step 2: 判断分析优先级**
| 优先级 | 判定条件 | 分析深度 |
|--------|---------|---------|
| 高 | 代码中有多处 import 且参与核心业务逻辑 | Maven-Decoder 查看核心类源码，绘制数据流转图 |
| 中 | 代码中有少量 import（<5处） | Maven-Decoder 查看主要接口定义 |
| 低 | pom.xml 中引入但代码中无 import | 标注为"引入但未使用"，跳过分析 |

**Step 3: 执行 Maven-Decoder 分析（MUST 执行，不可跳过）**

对高优先级和中优先级的内部依赖，逐一执行以下流程：

3.1 **确认版本号**
- 从 pom.xml 中提取版本号。若版本号为 Maven 属性变量引用，尝试以下方式解析：
  (a) 查找 `<properties>` 中的变量定义
  (b) 查找父 POM 的 `<properties>` 或 BOM 中的定义
  (c) 若仍无法确定，在 Phase 1.5 汇报时请用户提供

3.2 **查看核心类**
- 通过代码中的 import 语句确定实际使用的类名
- 使用 `extract_class_info` 查看这些类的字段、方法签名、继承关系
- 对每个高优先级依赖至少分析 2-3 个核心类

3.3 **查看关键方法实现**（仅高优先级）
- 对核心业务逻辑相关的方法，使用 `extract_source_code` 查看实现
- 重点关注：入参校验、异常处理、与本项目的交互方式

3.4 **输出格式**
将分析结果写入中间文件 `project-handover/.cache/maven-decoder-analysis.md`，格式：
| 依赖 | 版本 | 核心类 | 关键能力 | 在本项目中的使用位置 |
|------|------|--------|---------|-------------------|

3.5 **Fallback 策略**
若 Maven-Decoder MCP 不可用（如网络问题、依赖不在仓库中）：
- 在分析结果中标注 `⚠️ Maven-Decoder 不可用，以下为基于命名和 import 的推断`
- 在 Phase 1.5 汇报中告知用户该依赖未完成深度分析
- 不阻塞后续流程

分析结果用于 Phase 2 各模块的分析中。具体引用方式：

- **architecture 模块**：在「核心依赖分析 → 内部公共组件深度分析」章节中，引用 Maven-Decoder 分析结果的类结构和关键能力
- **ha 模块**：在「降级策略」和「幂等控制」章节中，引用依赖组件提供的 HA 能力（如资源隔离引擎的熔断机制、报文校验工具的检查策略）
- **flow 模块**：在涉及内部组件调用的流程中，标注组件交互的数据流转

Phase 2 启动子任务时，MUST 将 `project-handover/.cache/maven-decoder-analysis.md` 的内容传入子任务 prompt 中。

### Phase 1.5: 用户确认（MUST 执行）

Phase 1 完成后，向用户汇报以下信息并请求确认：

📋 Phase 1 分析完成，汇报如下：

**项目规模**：
- Java 文件数：{X} 个
- Controller 数：{X} 个（核心 {X} / 辅助 {X}）
- 表数量：{X} 张
- 外部服务依赖：{X} 个

**核心/辅助 Controller 分级**：
| Controller | 分级 | 理由 |
|------------|------|------|
| {name} | 核心 | {reason} |
| {name} | 辅助 | {reason} |

**内部依赖清单**（Maven-Decoder 分析结果）：
| 依赖 | 版本 | 优先级 | 核心类 | 关键能力 | 分析状态 |
|------|------|--------|--------|---------|---------|

分析状态：✅ 已完成 / ⚠️ Fallback（原因） / ❌ 失败（原因）

**设计文档获取情况**：
- ✅/❌ {文档名}

是否确认上述信息？如需调整分级或分析范围请告知。

用户确认后，进入 Phase 2。

### Phase 2: 模块分析

根据用户选定的模块，按顺序读取对应的 reference 指引文件并执行分析：

| 模块 ID | 模块名 | 指引文件 | 输出文件 |
|---------|--------|---------|---------|
| architecture | 项目架构 | [architecture-guide.md](references/architecture-guide.md) | 01-architecture.md |
| api | 接口文档 | [api-docs-guide.md](references/api-docs-guide.md) | 02-api-docs.md |
| database | 数据库结构 | [database-guide.md](references/database-guide.md) | 03-database.md |
| flow | 业务流程 | [business-flow-guide.md](references/business-flow-guide.md) | 04-business-flow.md |
| ha | 高可用 | [high-availability-guide.md](references/high-availability-guide.md) | 05-high-availability.md |

每个模块的分析细节在对应的 reference 文件中，此处不重复。执行每个模块前，读取对应的 reference 文件获取分析指引。

**执行策略**：

Phase 2 的模块间存在依赖关系，按以下策略执行：

第一批（可并行）：architecture + api + database
    ↓ 全部完成后
第二批：flow（依赖 api 和 database 的分析结果）
    ↓ 完成后
第三批：ha（依赖 flow 的分析结果）

如果执行环境支持并行（如多 agent），SHOULD 将第一批的 3 个模块并行执行以节省时间。

### Phase 3: 交叉验证

如果 Phase 1 获取了设计文档，在各模块分析结果中进行交叉验证：

#### Phase 3.1: 差异识别

将代码分析结果与设计文档描述对比，记录所有差异点。

常见差异类型：
- 接口已变更但文档未更新
- 数据库字段与文档不一致
- 流程步骤与文档描述不符
- 高可用策略文档中有但代码中未实现（或反之）

#### Phase 3.2: 差异嵌入（MUST 执行）

将 3.1 中发现的每个差异点，嵌入到对应模块文档的具体章节中：

| 差异类型 | 嵌入位置 |
|---------|---------|
| 接口定义变更 | 02-api-docs.md → 对应接口的章节 |
| 数据库字段不一致 | 03-database.md → 对应表的字段列表 |
| 流程步骤不符 | 04-business-flow.md → 对应流程的步骤说明 |
| HA 策略不一致 | 05-high-availability.md → 对应维度的章节 |
| 架构/依赖差异 | 01-architecture.md → 对应章节 |

嵌入格式：
```
> ⚠️ **设计文档差异**：设计文档描述为 XXX，但代码实现为 YYY。
> 📄 来源：{Confluence 页面标题}（pageId: {id}）
```

同时，在 00-overview.md 中保留差异汇总列表作为索引。

### Phase 4: 输出生成

1. 按 [output-templates.md](references/output-templates.md) 中定义的格式，将各模块分析结果写入 `project-handover/` 目录
2. 所有模块完成后，汇总生成 `00-overview.md`（项目总览）

`00-overview.md` 包含：
- **项目定位**：一句话描述项目用途
- **技术栈概览**：框架版本、构建工具
- **核心业务能力**：项目提供的主要能力（3-5 条）
- **中间件依赖**：
  - ✅ 实际使用的中间件（标注用途）
  - ⚠️ 引入但未使用的依赖
- **外部服务依赖**：上下游服务（通过 Feign/HTTP 调用识别）
- **各模块文档索引**：链接到各分析文件

## MCP 集成说明

### Confluence MCP

| 工具 | 用途 |
|------|------|
| `search` | 通过 CQL 搜索设计文档 |
| `get_page` | 获取指定页面的完整内容 |

### Maven-Decoder MCP

| 工具 | 用途 |
|------|------|
| `extract_class_info` | 查看依赖包中类的详细信息 |
| `extract_source_code` | 查看依赖包中类的源码 |
| `extract_method_info` | 查看依赖包中方法的签名和实现 |

**重要**：使用 Maven-Decoder 前，必须先从项目 `pom.xml` 确认依赖版本号，避免查看错误版本。
