# 数据库结构分析指引

## 分析步骤

### 1. 数据源配置

从配置文件中识别数据源：
- `application.yml` / `application.properties` 中的 DataSource 配置
- `DruidDatasource` 配置
- 多数据源配置（如有）

记录：数据库名称、数据源数量、主从配置。

### 2. 表结构提取

**方式一：从 Entity/DO 类推导（主要方式）**

扫描带以下注解的类：
- `@TableName`（MyBatis-Plus）
- `@Table`（JPA，如有）
- 或位于 entity/model/domain 包下、与 Mapper 关联的类

对每个 Entity 提取：

| 字段 | 提取方式 |
|------|---------|
| 表名 | `@TableName` 注解值，或类名转下划线 |
| 字段列表 | 类的成员变量 |
| 字段类型 | Java 类型 → 推断数据库类型 |
| 主键 | `@TableId` / `@Id` 注解 |
| 主键策略 | `@TableId(type=...)` |
| 字段注释 | 代码注释或 `@TableField` 描述 |
| 逻辑删除 | `@TableLogic` 注解 |
| 自动填充 | `@TableField(fill=...)` |

**方式二：从 SQL 文件提取（补充方式）**

扫描 `src/main/resources` 下的 `.sql` 文件（如 `schema.sql`、`init.sql`、`migration/` 目录），提取 DDL 中的表结构定义。

### 3. 索引分析

从以下来源识别索引：
- SQL 文件中的 `CREATE INDEX` / `ALTER TABLE ADD INDEX` 语句
- Entity 类上的 `@Index` 注解（如有）
- MyBatis XML 中高频 WHERE 条件涉及的字段（推断可能的索引）

### 4. 核心 SQL 分析

扫描 MyBatis Mapper XML（`*Mapper.xml`）和 Mapper 接口：

**XML 方式**：
- 提取所有 `<select>` / `<insert>` / `<update>` / `<delete>` 语句
- 识别复杂 SQL：多表 JOIN、子查询、动态 SQL（`<if>`、`<foreach>`）
- 标注涉及的表

**注解方式**：
- 扫描 Mapper 接口上的 `@Select` / `@Insert` / `@Update` / `@Delete` 注解
- MyBatis-Plus Wrapper 构建的动态查询（在 Service 层扫描 `QueryWrapper` / `LambdaQueryWrapper` 使用）

输出时按表分组，列出每张表相关的所有 SQL 操作。

### 5. 分库分表分析

检查是否使用分库分表：
- ShardingSphere 配置（`sharding-` 相关配置项）
- 自定义分片算法（实现 `ShardingAlgorithm` 接口的类）
- 分片键和分片策略

如有分库分表，说明：
- 分片键
- 分片算法（取模/范围/自定义）
- 数据源路由策略
- 分表数量

### 6. 表关系图

基于业务代码中的实际操作推导表间关系，而非仅依赖 SQL JOIN：

**推导依据（按优先级）**：

1. **Service 层业务逻辑**：同一方法/事务中对多张表的操作，暗示业务关联
   - 例：`createOrder()` 方法中同时写入 `order` 表和 `order_item` 表 → 一对多关系
2. **SQL JOIN 关系**：Mapper XML 中的 JOIN 语句直接体现表关联
3. **外键字段**：Entity 中以 `_id` 结尾的字段指向的目标表
4. **查询关联**：先查 A 表，用结果中的字段查 B 表的模式

**确定性标记**：

- 实线（`||--o{`）：有明确 JOIN 或同事务操作的确定关系
- 虚线（`..`）+ `❓` 注释：根据字段命名推断但代码中未发现直接关联操作的不确定关系，需人工确认

```mermaid
erDiagram
    TABLE_A ||--o{ TABLE_B : "confirmed: JOIN in mapper"
    TABLE_A {
        bigint id PK
        varchar name
        datetime create_time
    }
    TABLE_B {
        bigint id PK
        bigint table_a_id FK
        varchar status
    }
   TABLE_B }o..o{ TABLE_C : "❓ inferred: field naming"
```

对不确定关系，在 ER 图下方以列表形式说明推断依据，方便接手人确认：

```markdown
**待确认关系**：
- TABLE_B → TABLE_C：字段 `table_c_id` 命名暗示关联，但代码中未发现两表的联合操作，请确认。
```

## 输出组织

1. 数据源配置概览
2. 表结构清单（按业务域分组）
3. 索引设计
4. 核心 SQL 列表（按表分组）
5. 分库分表策略（如有）
6. 表关系 ER 图
