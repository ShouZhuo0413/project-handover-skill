# 业务流程分析指引

## 分析目标

从代码中还原核心业务流程，输出 Mermaid 格式的流程图和序列图。

## 分析步骤

### 1. 识别核心业务入口

从以下入口识别核心业务流程：
- **REST Controller 方法**：每个接口代表一个业务能力
- **MQ Consumer 方法**：每个消费者代表一个异步业务处理
- **定时任务方法**：每个定时任务代表一个批处理/补偿流程

优先分析：
- 接口名/方法名暗示核心业务的（如 `create`、`process`、`execute`、`submit`）
- 调用链较长的（涉及多个 Service）
- 涉及数据库写操作 + MQ 发送 + 外部调用的复合逻辑

### 2. 调用链追踪

从每个入口方法开始，递归追踪调用链：

```
Controller.method()
  → Service.method()
    → Repository/Mapper.method()     (数据库操作)
    → FeignClient.method()           (外部服务调用)
    → MQProducer.send()              (消息发送)
    → LockManager.lock()             (分布式锁)
    → RedisTemplate.get/set()        (缓存操作)
```

追踪深度：从入口到底层操作（Mapper/Feign/MQ），完整展现。

### 2.5 业务决策流程图（MUST 为每个核心流程生成）

对每个核心业务流程，生成 Mermaid 流程图（flowchart TD），展示业务决策逻辑和分支走向：

```mermaid
flowchart TD
    A[接收请求] --> B{前置校验}
    B -->|校验失败| C[返回错误]
    B -->|校验通过| D[查询记录]
    D --> E{记录是否存在}
    E -->|不存在| F[创建新记录]
    E -->|存在| G{状态检查}
    G -->|已完成| H[返回幂等结果]
    G -->|处理中| I[调用外部服务]
    I --> J{调用结果}
    J -->|成功| K[更新状态为成功]
    J -->|失败| L[更新状态为失败]
    J -->|超时| M[标记待重试]
```

**流程图 vs 序列图的区别**：
- 流程图：展示「一个组件内部的决策逻辑」（菱形=判断，矩形=操作）
- 序列图：展示「多个组件之间的交互时序」（参与者、消息传递）

两者互补，对同一个核心业务流程 MUST 同时提供两种视图。

### 3. 生成序列图

对每个核心业务流程，生成 Mermaid 序列图：

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant Service
    participant DB as Database
    participant MQ as RocketMQ
    participant External as ExternalService

    Client->>Controller: POST /api/xxx
    Controller->>Service: processXxx(request)
    Service->>DB: selectById(id)
    DB-->>Service: entity
    Service->>External: feignClient.verify(data)
    External-->>Service: result
    Service->>DB: updateStatus(entity)
    Service->>MQ: send(topic, message)
    Service-->>Controller: response
    Controller-->>Client: 200 OK
```

序列图要素：
- 参与者：Controller、Service、DB、MQ、外部服务、缓存
- 消息：方法调用（含关键参数）
- 返回值：标注关键返回数据

**条件分支规则（MUST 遵守）**：
- 代码中的 if-else 业务分支 → MUST 使用 `alt` 块展示两条路径
- 代码中的 if (前置校验失败) return → MUST 使用 `break` 块展示提前终止
- 可选操作（if 无 else）→ 使用 `opt` 块
- 循环/重试操作 → 使用 `loop` 块

**完整闭环要求**：每条分支路径必须展示到最终返回（成功返回 or 异常返回），不允许仅展示 happy path 而省略失败分支。

示例：

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service
    participant DB as Database
    
    C->>S: request
    S->>DB: query record
    DB-->>S: record
    
    alt record not found
        S-->>C: error: not found
    else record exists
        alt status is FINAL
            S-->>C: error: already completed
        else status is INIT
            S->>DB: update status
            S-->>C: success
        end
    end
```

### 3.5 异常分支分析（核心业务流程 MUST 执行）

对每个核心业务流程，额外分析以下异常场景：

**3.5.1 超时处理**：
- 扫描代码中的超时配置（Feign timeout、HTTP timeout、MQ 超时等）
- 追踪超时后的处理逻辑（重试 / 标记失败 / 人工介入）
- 绘制超时处理的序列图或流程图

**3.5.2 异常重试**：
- 识别 @Retryable / 手动重试循环 / 定时任务扫描重试
- 标注重试次数、间隔策略、最终失败处理
- 绘制重试链路图

**3.5.3 异常回退/补偿**：
- 识别事务回滚后的补偿操作
- 追踪 catch 块中的异常处理逻辑（是否发送 MQ、是否更新状态、是否告警）

输出格式：在对应核心流程的序列图下方，新增「异常分支」子章节，包含异常场景的流程图或序列图。

### 3.6 流程级可靠性分析（核心业务流程 MUST 执行）

> **与 05-high-availability.md 的关系**：
> - 本步骤（3.6）= **流程级视角**：按流程维度列出该流程涉及的可靠性实现，作为流程文档的一部分
> - 05-high-availability.md = **全局视角**：按可靠性维度汇总所有流程的覆盖度，识别风险缺口
> - 3.6 的分析结果将被 HA 模块引用，HA 模块不需要重新扫描代码，只需从 3.6 的结果中汇总

分析深度定位为**快照级**（每个维度 1-2 句话 + 是否实现 + 关键代码位置），详细的实现分析（扫描目标、分析要点）放在 HA 模块。

对每个核心业务流程，从以下四个维度分析其可靠性设计：

**3.6.1 幂等控制**：
- 该流程是否支持重复调用（同一请求多次执行结果一致）
- 幂等实现方式：唯一约束 / 幂等表 / 状态前置校验 / 分布式锁
- 幂等 Key 的组成字段和生成逻辑
- 在序列图中标注幂等校验的位置（通常在 Service 层入口处）

**3.6.2 并发控制**：
- 该流程是否存在并发风险（如同一笔交易的并发请求）
- 并发控制方式：分布式锁（GlobalLockManager）/ 数据库乐观锁 / 状态机前置校验
- 锁的粒度和范围（锁 Key 组成、锁超时时间）
- 在序列图中标注加锁/解锁的位置

**3.6.3 熔断保护**：
- 该流程调用的外部服务是否配置了熔断（Sentinel / Hystrix / 自定义）
- 熔断触发条件（错误率阈值、慢调用比例等）
- 熔断后的 fallback 处理逻辑

**3.6.4 降级策略**：
- 该流程是否支持降级（当下游不可用时的兜底逻辑）
- 降级触发方式：Apollo 开关 / 灰度标识 / 自动探测
- 降级后的表现（返回缓存数据 / 跳过非核心步骤 / 返回默认值）

输出格式：在对应核心流程的「异常分支」子章节之后，新增「可靠性分析」子章节，以表格形式汇总四个维度的分析结果：

| 维度 | 是否实现 | 实现方式 | 关键代码位置 |
|------|---------|---------|------------|
| 幂等控制 | ✅/❌ | {方式} | `{Class.method()}` |
| 并发控制 | ✅/❌ | {方式} | `{Class.method()}` |
| 熔断保护 | ✅/❌ | {方式} | `{Class.method()}` |
| 降级策略 | ✅/❌ | {方式} | `{Class.method()}` |

### 4. 状态机分析

搜索项目中的状态转换逻辑：
- 枚举类中定义的状态值（如 `OrderStatus`、`TransactionStatus`）
- Service 中修改状态字段的逻辑（`setStatus()`、`updateStatus()`）
- 状态校验逻辑（当前状态 → 允许的目标状态）

如存在明确的状态流转，生成 Mermaid 状态图：

```mermaid
stateDiagram-v2
    [*] --> INIT: 创建
    INIT --> PROCESSING: 提交处理
    PROCESSING --> SUCCESS: 处理成功
    PROCESSING --> FAILED: 处理失败
    FAILED --> PROCESSING: 重试
    SUCCESS --> [*]
```

### 5. MQ 驱动的异步流程（MUST 执行检测）

**检测步骤**：
1. 从 Phase 2 API 模块的 MQ 接口分析结果中，提取所有 MQ Producer 发送点和 Consumer 消费点
2. 如果存在任何 MQ Producer（即使对应 Consumer 不在本服务中），MUST 绘制异步消息流图

```mermaid
graph LR
    ServiceA -->|"send(topic-x)"| MQ[RocketMQ]
    MQ -->|"consume(topic-x)"| ServiceB
    ServiceB -->|"send(topic-y)"| MQ
    MQ -->|"consume(topic-y)"| ServiceC
```

**绘制要求**：
- 对每条 MQ 消息链路，标注：
  - Topic + Tag
  - 消息体关键字段（至少列出 3 个核心字段）
  - 触发场景（什么业务操作触发发送）
  - 消费方（本服务内 / 外部服务名）

注意：即使本服务的 MQ Consumer 已弃用/迁移，只要 MQ Producer 仍在发送消息，就 MUST 绘制发送端的消息流图，标注消费方为外部服务。

### 6. 流程汇总

完成所有核心流程的分析后，生成一张全局业务流程概览图，展示各流程之间的关系：

```mermaid
graph TD
    A[接口A: 创建订单] --> B[MQ: 订单处理]
    B --> C[接口B: 回调通知]
    D[定时任务: 超时检查] --> E[MQ: 超时处理]
    E --> C
```

## 输出组织

1. 核心业务流程清单（表格：流程名、入口、类型、简述）
2. 各流程的业务决策流程图 + 序列图 + 异常分支 + 可靠性分析（按业务重要性排序）
3. 状态机图（如有）
4. 异步消息流图（MUST 检测后输出）
5. 全局业务流程概览图
