# 架构分析指引

## 分析步骤

### 1. 项目模块结构

扫描根 `pom.xml`，识别 Maven 多模块结构：

```
检查点：
- <modules> 标签下的子模块列表
- 各子模块的 pom.xml 中的依赖关系（模块间依赖）
- 打包方式（jar/war/pom）
```

输出格式：用树状图展示模块结构及模块间依赖关系。

### 2. 技术栈版本

从 `pom.xml` 和 `properties` 中提取：

| 维度 | 提取源 |
|------|--------|
| Java 版本 | `<java.version>` 或 `<maven.compiler.source>` |
| Spring Boot 版本 | parent POM 或 `<spring-boot.version>` |
| 内部框架版本 | 如项目使用统一框架，提取框架版本 |
| MyBatis/MyBatis-Plus 版本 | 对应依赖版本 |
| 其他关键框架 | ShardingSphere、Sentinel 等 |

### 3. 分层结构

扫描 `src/main/java` 下的包结构，识别项目分层：

```
典型分层模式：
├── controller/     # 接口层（REST API）
├── service/        # 业务逻辑层
│   ├── impl/       # 业务实现
│   └── facade/     # 门面层（可选）
├── domain/         # 领域层
│   ├── entity/     # 领域实体
│   ├── model/      # 领域模型/DTO
│   └── enums/      # 枚举定义
├── infrastructure/ # 基础设施层
│   ├── config/     # 配置类
│   ├── mq/         # MQ 生产者/消费者
│   ├── feign/      # Feign Client
│   └── sharding/   # 分片策略
├── repository/     # 数据访问层
│   ├── mapper/     # MyBatis Mapper
│   └── dao/        # DAO（可选）
└── common/         # 公共组件
    ├── constant/   # 常量
    ├── exception/  # 异常定义
    └── util/       # 工具类
```

如项目分层不符合典型模式，按实际结构描述，并标注每个包的职责。

### 4. 核心依赖分析

将依赖分为以下类别：

**中间件依赖**（需判断是否实际使用）：
- MySQL：检查是否有 DataSource 配置、Mapper 接口、SQL XML
- Redis/Codis：检查是否有 RedisTemplate/StringRedisTemplate 使用或框架封装的 Cache 注入
- RocketMQ：检查是否有 Producer/Consumer 类
- Elasticsearch：检查是否有 ES 客户端使用
- Ceph/S3：检查是否有 S3Client 使用
- 分布式锁：检查是否有使用

**框架依赖**：
- starter 组件
- ShardingSphere（分库分表）
- Sentinel（限流降级）
- XXL-Job（分布式任务调度）

**业务依赖**：
- 内部 SDK/公共包
- 第三方服务 SDK

对每个依赖标注：
- ✅ 实际使用 → 简述用途
- ⚠️ 引入但未使用 → 标记

**内部公共组件深度分析**（MUST 对以下类型的依赖执行）：

适用范围：与本服务同 groupId 或同部门开发的公共组件（如 xxx-tool-*、xxx-common-* 等）。
排除范围：开源依赖（org.springframework、org.apache 等）。

对每个内部公共组件：

1. **通过 Maven-Decoder 查看源码**（从 pom.xml 确认版本号后调用）
2. **提取核心能力**：该组件提供什么能力（如：资源隔离、灰度路由、加解密等）
3. **展示数据流转**：用 Mermaid 图展示本服务的业务数据如何流经该组件

```mermaid
graph LR
    Service[业务Service] -->|"调用方法"| Component[公共组件]
    Component -->|"内部逻辑：xxx"| Middleware[中间件/外部服务]
    Middleware -->|"返回结果"| Component
    Component -->|"处理后结果"| Service
```

4. **标注配置项**：该组件依赖的 Apollo 配置项
5. **标注使用位置**：本服务中哪些类/方法使用了该组件

### 5. 配置中心

扫描 Apollo 配置：
- `@Value` 注解引用的配置项
- `@ApolloConfigChangeListener` 监听的 namespace
- `apollo-env.properties` 或 `META-INF/app.properties` 中的 app.id

列出所有 Apollo namespace 及其用途。

### 6. 外部服务依赖

识别所有外部服务调用：
- Feign Client 接口 → 标注对应的服务名和接口列表
- HTTP RestTemplate 调用 → 标注调用的 URL 模式
- MQ 消息的上下游 → 标注 Topic 和消费方/生产方

输出分层上下游依赖关系图（Mermaid），MUST 包含以下要素：

**分层结构**：
- 第一层：上游调用方（谁调用本服务）
- 第二层：本服务（居中突出显示）
- 第三层：下游依赖（本服务调用谁）

**标注要求**：
- 调用方式：Feign / MQ / HTTP / gRPC
- 关键接口：标注核心业务接口的路径（如 `/api/v1/credit/transfer`）
- 方向性：箭头方向 = 调用方向

```mermaid
graph TD
    subgraph 上游调用方
        UpA[upstream-service-a<br/>描述其角色]
        UpB[upstream-service-b<br/>描述其角色]
    end
    
    subgraph 本服务
        This[本服务名称]
    end
    
    subgraph 下游依赖
        DownA[downstream-service-a<br/>描述其角色]
        DownB[downstream-service-b<br/>描述其角色]
    end
    
    UpA -->|"Feign: /api/核心接口路径"| This
    UpB -->|"MQ: topic-名称"| This
    This -->|"Feign: /api/核心接口路径"| DownA
    This -->|"MQ: topic-名称"| DownB
```

如果上下游关系复杂（>10 个服务），可拆分为多张图，按业务域分组。

### 7. 架构图

综合以上信息，生成一张 Mermaid 架构图，包含：
- 模块划分
- 分层结构
- 中间件连接
- 上下游服务关系
