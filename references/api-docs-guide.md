# 接口文档分析指引

## 分析范围

覆盖 4 类接口：REST Controller、Feign Client、MQ Producer/Consumer、定时任务。

## 分析步骤

### 1. REST Controller

扫描所有带 `@RestController` 或 `@Controller` 注解的类。

对每个 Controller 提取：

| 字段 | 提取方式 |
|------|---------|
| 路由前缀 | `@RequestMapping` 类级注解 |
| 接口路径 | `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` 方法级注解 |
| HTTP 方法 | 注解类型 |
| 请求参数 | `@RequestParam` / `@PathVariable` / `@RequestHeader` |
| 请求体 | `@RequestBody` 标注的参数类型 → 展开字段 |
| 返回类型 | 方法返回值类型 → 展开字段 |
| 关键逻辑 | 调用的 Service 方法（一句话描述） |

输出格式：按 Controller 分组，每个接口一个小节。

**参数/返回值展开规则（分级处理）**：

**Step 1: 接口分级**

在开始分析前，先将所有 Controller 分为两类：

| 类型 | 判定标准 | 示例 |
|------|---------|------|
| 核心 Controller | 参与核心业务流程（如交易、支付、结算、签约等），涉及数据写入或外部服务调用 | CreditInController, DebitOutController |
| 辅助 Controller | 测试接口、健康检查、管理工具、查询接口等 | TestController, NetworkController |

分级结果需展示在文档开头，便于读者快速了解重要程度。

**Step 2: 按级别展开**

**核心 Controller**：
- 基本类型：直接列出类型
- MUST 读取每个 Request/Response DTO 类的源码
- DTO/VO/Request/Response 类：展开到字段级，标注字段类型和含义（从字段名、注释、@ApiModelProperty 等推断）
- 嵌套对象：最多展开 2 层
- 集合类型：标注泛型参数

**辅助 Controller**：
- 仅列出接口路径 + HTTP 方法 + 一句话功能描述
- Request/Response 仅标注类名，不展开字段

### 2. Feign Client

扫描所有带 `@FeignClient` 注解的接口。

对每个 Feign Client 提取：

| 字段 | 提取方式 |
|------|---------|
| 服务名 | `@FeignClient(name=...)` 或 `@FeignClient(value=...)` |
| URL | `@FeignClient(url=...)` |
| 接口路径 | 方法上的 `@RequestMapping` / `@GetMapping` 等 |
| 请求参数 | 方法参数 |
| 返回类型 | 方法返回值 |
| 调用方 | 哪些 Service 注入并调用了该 Feign Client |

### 3. MQ Producer / Consumer

**Producer 扫描**：
- 搜索 `RocketMQTemplate` 或框架封装的 MQ 组件的 `send` / `syncSend` / `asyncSend` 调用
- 提取：Topic、Tag、消息体类型、发送模式（同步/异步/单向）、发送位置（哪个方法触发）

**Consumer 扫描**：
- 搜索 `@RocketMQMessageListener` 或框架封装的 MQ 消费者注解
- 提取：Topic、Tag、Consumer Group、消费模式（并发/顺序）、消息体类型、消费逻辑（一句话描述）

输出时将 Producer 和 Consumer 按 Topic 关联展示。

### 4. 定时任务

扫描以下类型的定时任务：

**Spring @Scheduled**：
- 搜索 `@Scheduled` 注解
- 提取：cron 表达式（转为可读描述）、方法名、所在类、任务逻辑

**XXL-Job**：
- 搜索 `@XxlJob` 注解
- 提取：handler 名称、方法名、任务逻辑

对每个定时任务说明：
- 执行频率
- 核心逻辑（一句话）
- 涉及的数据表或外部服务

## 输出组织

按接口类型分章节：
1. REST API（按 Controller 分组）
2. Feign Client（按目标服务分组）
3. MQ 接口（按 Topic 分组，关联 Producer 和 Consumer）
4. 定时任务（按执行频率排序）
