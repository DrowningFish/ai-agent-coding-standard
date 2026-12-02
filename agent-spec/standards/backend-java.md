# Java / Spring 后端规范

适用于使用 Java/Spring 的项目。project-rules.md 和工程文件中的明确选择优先；已有项目只对本次新增或实质修改的代码应用本规范，不全库整改。

参考《阿里巴巴 Java 开发手册（黄山版）》，但手册中的示例阈值（IN 数量、覆盖率、重试次数等）不作为项目硬限制。

## 1. 基础环境

- JDK 17，Spring Boot 3.x，Maven 管理构建和多模块（已有 Gradle 等稳定工程沿用）。
- 依赖版本由父 POM 或 BOM 统一管理，子 module 不随意覆盖版本。
- 持久化优先 MyBatis-Plus 或项目已选的 JPA；缓存优先 Redis；配置/注册中心考虑 Nacos 或 Eureka。组件有明确用途才引入。

## 2. 工程结构

### Maven 模块

- module（独立 POM 和构建产物）≠ package。按业务和依赖划分 module，不按每个 Controller/实体机械拆分。
- 按共享范围决定位置：多个 module 共用 → 公共 module（如 `product-common`）；一个 module 内多个包共用 → 该 module 的 `common` 包；只有一处使用 → 留在原处。禁止复制类实现复用。
- 跨模块服务接口和 DTO 放提供方的契约 module（如 `product-order-api`）；业务实现留在业务 module。公共 module 不得依赖业务 module 或启动 module。
- 模块依赖单向无环。消费方通过公开接口调用，不直连其他 module 的 Controller、Service 实现、Mapper 或实体。禁止用扩大组件扫描、反射、循环依赖开关掩盖结构问题。
- 父 POM 用 `pom` 打包；`dependencyManagement` 只管版本，子 module 在 `dependencies` 中显式声明所需依赖。公共库不打 Spring Boot 可执行包，不引入 Web/数据库等实现依赖。
- 正式交付不依赖未冻结的 SNAPSHOT；新增/升级依赖时检查依赖树冲突。新增公共 module 必须有真实的跨模块使用者。

### 包结构

业务 module 内先按业务、再按职责分包，禁止把 Controller、Service、Entity、DTO、Mapper 平铺在同一包中。只创建实际用到的包。

```text
product-parent/
├── pom.xml
├── product-common/              # 跨 module 共享
├── product-order/
│   └── src/main/java/com/example/product/order/
│       ├── controller/
│       ├── service/             # 需要接口实现分离时建 impl/
│       ├── dto/                 # 平铺 XxxRequest、XxxResponse、XxxQuery
│       ├── entity/
│       ├── mapper/ | repository/ | dao/   # 按实际数据访问方式选择
│       ├── model/               # 按需：内部业务模型
│       └── common/              # 按需：仅本 module 共用
└── product-boot/                # 启动与装配
```

| 包 | 职责 | 禁止 |
| --- | --- | --- |
| `controller` | HTTP 适配、基本校验、获取认证上下文、调用 Service、返回响应 | 直接查库、写核心业务 |
| `service` | 业务规则、流程编排、业务授权、事务边界 | 依赖 Controller 或 Servlet 对象；变成万能大类 |
| `mapper`/`repository`/`dao` | 数据访问 | 承担完整业务流程；为一行转发多包一层 |
| `entity` | 与表映射的持久化对象 | 直接作为接口请求/响应 |
| `dto` | 边界传输对象，默认平铺 | 一个对象同时当入参、持久化和响应 |
| `model` | 内部业务模型、计算结果 | 当成职责不明对象的收容包 |

- 调用方向：`Controller → Service → Mapper/Repository/DAO`，下层不得反向依赖。校验、授权、事务放在 Service，批任务/RPC 等入口复用同一规则。
- 对外暴露的 Service 用接口 + `impl` 包下的 `XxxImpl`；内部类不强制一接口一实现；框架生成的 Mapper/Repository 不写空实现。
- 更新时区分“未提供字段”和“明确清空”，不批量复制请求字段导致越权或误更新。不为凑 DO/DTO/BO/VO 种类生成内容相同的对象。
- Mapper XML 放 `src/main/resources` 的既有映射路径。搬包时同步检查 import、扫描范围、XML 全限定名、配置和测试。

## 3. 代码格式与命名

- UTF-8，4 空格缩进，每行不超过 120 字符；`if/else/for/while/do` 必须加大括号；一行一条语句；不用星号导入。
- 类成员顺序：常量 → 静态字段 → 实例字段 → 构造方法 → public → protected → private 方法。
- 类名大驼峰，方法/变量小驼峰，常量全大写下划线，包名小写单数。不用拼音，不用 `Data`、`Object` 等含糊命名。
- POJO 布尔字段不加 `is` 前缀。方法前缀用 `get`/`list`/`count`/`save`/`remove`/`update`，业务命令用业务动词；不为套前缀改动既有契约。
- 不散落魔法值，用常量或枚举。常量按实际共享范围放置，不建大而全的常量类；不用枚举 `ordinal` 做数据库或接口编码。
- 空集合返回空集合而非 `null`；可缺失的返回值用 `Optional`，但 `Optional` 不用作字段或参数。

## 4. 中文 Javadoc

手写的类、接口、枚举、record、方法（含 private 和覆盖方法）、构造方法、常量都必须写 `/** */` 中文 Javadoc。第三方和生成代码不补；已有项目只要求本次新增或实质修改的部分。

- 第一句说明职责并以句号结束；补充前置条件、副作用、失败方式另起段落。
- 每个参数写 `@param`，非 void 写 `@return`，调用方需处理的异常写 `@throws`；不虚构标签。
- 写业务含义：是否可空、单位、范围、格式；返回值说明空值/空集合的含义。不要只复述方法名（不写“获取订单”，写“按订单号返回当前用户可见的订单，不存在时返回空”）。
- 覆盖方法不能只写 `{@inheritDoc}`。常量和枚举项写明含义及单位。record 在类型注释中用 `@param` 说明各组件。测试类、测试方法及辅助方法同样使用中文 Javadoc，说明测试意图及必要前置条件。
- 长方法在关键分段、批次/事务边界、特殊算法处加简短 `//` 注释说明原因；方法太复杂应拆分而不是堆注释。
- 修改行为时同步更新注释；不保留注释掉的旧代码。

```java
/** 写入执行批次的起始条数，不代表每批独立提交事务。 */
private static final int DEFAULT_WRITE_BATCH_SIZE = 1000;

/**
 * 创建订单并冻结对应库存。
 *
 * <p>库存不足时不保存订单，也不部分冻结库存。
 *
 * @param command 已完成入口校验的下单命令，不能为空
 * @return 新建订单的编号
 * @throws InsufficientStockException 可售库存小于购买数量时
 */
public String createOrder(CreateOrderCommand command) {
    // ...
}
```

## 5. 编码要求

### 通用

- 构造器注入；配置走配置文件和环境变量，不在代码中写密码、令牌、环境地址。
- 不吞异常，不用宽泛的 `catch (Exception)` 隐藏错误；包装异常时保留 cause。不用空集合、零值或成功响应替代系统失败。
- 统一异常处理边界负责错误映射和脱敏，调用链中不层层重复记录。
- 资源用 try-with-resources；`finally` 中不 `return`、不覆盖原异常。
- 外部调用设置超时；只有幂等操作才重试，且限定次数。
- 构造器、getter/setter 中不查库、不远程调用。覆写 `equals` 必须同时覆写 `hashCode`。
- 公开接口字段、类型、枚举编码变化需核查兼容性；废弃接口用 `@Deprecated` 说明替代方式。

### 数值与日期

- 包装类型比较不用 `==`，注意拆箱空指针；数据库可空字段不用基本类型默认值掩盖。
- 金额用 `BigDecimal` 或最小货币单位整数，明确币种、精度、舍入。禁止 float/double 表示金额，禁止 `new BigDecimal(double)`；比较用 `compareTo`。
- 使用 `java.time` 和 `DateTimeFormatter`，明确时区；不在线程间共享 `SimpleDateFormat`。
- 面向 JavaScript 的超大整数 ID 用字符串传输。

### 集合与流程

- 使用明确泛型和类型化对象，不用原始集合或任意 `Map` 代替稳定契约。
- 遍历时修改集合用 `Iterator` 或 `removeIf`；注意 `subList`、`Arrays.asList`、不可变集合的修改语义。
- `Collectors.toMap` 明确重复键处理，不随意丢数据；Comparator 用比较方法而非相减。需要稳定顺序时显式排序，不依赖 HashMap 顺序。
- 用卫语句减少嵌套；不用异常控制正常流程；不为减少 if 引入策略框架。

### 并发与事务

- Spring 单例 Bean 不保存请求级可变状态；`volatile` 不保证复合操作原子性。
- 使用框架管理或已有的有界线程池。禁止 `Executors` 无界池、用 `parallelStream` 跑阻塞任务、每行新建线程。异步结果必须被检查，正确处理中断。
- 锁按固定顺序获取、在 `finally` 释放，锁内不做慢调用。`ThreadLocal`、MDC 在作用域结束时清理。
- 事务放在 Service 业务边界，范围尽量小。注意同类自调用导致 `@Transactional` 不生效；捕获异常不能导致应回滚的操作被提交；不靠本地事务制造跨服务原子性。
- 重复请求、并发更新、消息消费需明确幂等和并发策略。

### 安全

- 服务端按契约校验必填、类型、范围、长度、枚举；校验数据归属、租户和数据范围，不只校验登录。
- 防范 SSRF、开放重定向、路径穿越、危险文件上传；SQL 和命令不拼接不可信输入；浏览器自动带凭据时核对 CSRF。
- 不对不可信数据做多态反序列化；不自行实现加密算法。
- 错误响应和日志不暴露 SQL、堆栈、凭据或敏感原文，见 [api.md](api.md)。

## 6. 数据库

### 表设计与查询

- 新表/字段用小写下划线命名，明确主键、唯一约束、空值、精度；Java 类型覆盖数据库取值范围。已有表结构和迁移策略按项目约定；迁移只追加新版本，不改写已发布迁移。
- 并发下的业务唯一性靠数据库唯一约束，不能只靠先查后插。
- 显式列出查询字段，不默认 `SELECT *`；统计行数用 `COUNT(*)`；空值判断用 `IS NULL`。
- 更新限定业务范围和允许字段，保留乐观锁和更新时间机制；不因 DTO 缺字段清空已有值。
- 数据订正先只读核对影响；实际写入和破坏性 SQL 需要授权。

### SQL 位置

- 常规 CRUD 用 MyBatis-Plus Mapper/条件构造器，或 JPA Repository/派生查询。数据访问集中在持久化层，不散落在 Controller 和业务循环中。
- 手写的关联、聚合、批处理 SQL 放 Mapper XML 等外置映射文件。**禁止**在 Java 中写原生 SQL 字符串、文本块、SQL 常量类、MyBatis 注解 SQL、SQL Provider 或 JPA 原生 SQL 注解。DDL 放迁移文件。
- XML 中同样参数化；动态表名/列名只能来自白名单。
- 已有 JDBC 项目不全库迁移；确有框架能力不足需要例外时，说明原因并由用户确认。

### 后端铁律：批量优先，禁止逐条往返

处理多条记录时，禁止“遍历一条 → 查一条 → 写一条 → 提交一条”。单记录业务正常执行单次操作即可。

| 操作 | 正确做法 | 禁止 |
| --- | --- | --- |
| 查询/校验 | 业务键去重后分批 IN 查询或 JOIN，建立 Map/Set 在内存中校验 | 循环中调用 `getById`/`exists`/`count`，或重复加载同一字典 |
| 新增 | 先批量校验，再用框架/驱动的真实批量写入 | 循环调用单条 `insert`/`save` 并逐条提交 |
| 更新 | 按相同条件分组集合更新，或批量执行参数化更新 | 每条先查再改 |
| 删除 | 确认权限和范围后按条件或分批业务键删除 | 逐条查询再逐条 delete |

- 循环内只做内存计算，数据库调用移到循环外。检查 for/while、Stream、回调和被调用的辅助方法；ORM 懒加载 N+1 同样违规。
- 方法名带 `batch`/`saveAll` 不代表真的批量，须核实实际 SQL 和驱动行为；单条操作改成异步并行仍然是逐条交互。
- 同一数据源内优先 JOIN、聚合、`INSERT ... SELECT`、条件批量更新，避免全量搬到应用层再逐条写回；不为提速绕过权限、乐观锁、审计。
- 空集合直接返回，不生成空 `IN ()`。
- 确有无法集合化的跨记录依赖时，先论证替代方案，例外须用户确认。

### 批次与读取

- 无实测配置时，后台扫描可从每批 10000 条读、每批 1000 条写开始评估；这只是起点，不是安全值。页面查询按页面大小。
- 查询页大小、IN 参数数、fetchSize、写入批次、事务提交批次是不同概念，不强行共用一个 batchSize，也不为区分它们新增不需要的配置项。
- 不把记忆中的数据库默认值（如 `max_allowed_packet`）写成应用硬限制，不新增报文估算、参数探测、自动拆批或失败重试；底层失败按既有异常和事务处理。
- 大表扫描用稳定唯一的排序键，优先键集分页或游标，避免深 OFFSET。标称流式读取就不要再 collect 成全量 List。

### 批量执行 ≠ 批量提交

- 每 1000 条 flush 不等于每 1000 条 commit。需要整体原子的业务（审批、账务、库存、状态切换）在同一事务内分批执行后统一提交。
- 只有业务允许部分成功且可识别、可恢复时，才按批独立提交，并明确检查点、幂等键和失败范围。
- 不在框架管理的事务中手动 `commit` 或切换 `autoCommit`。
- 批处理异常后不得报告全部成功；不逐条自动重试整批。批次按稳定顺序处理以降低锁竞争。

## 7. 性能

- 查询只取需要的列；不在每页重复读取全量数据或重复 COUNT。
- 慢查询先看实际 SQL、执行计划和索引命中；避免在过滤列上套函数和隐式类型转换。
- 列表匹配和去重用 Map 索引避免 O(n²)；导入导出分段处理。
- 先减少无效工作和往返，再考虑并发；数据库并发受连接池限制。
- 长事务和持锁期间不做慢网络/文件操作。
- 缓存需有明确收益，规定容量、过期和失效策略；不用过期缓存做权限或关键状态判定。
- **交互次数审查**：单次业务操作出现几十次数据库往返时，必须沿调用链排查 N+1、重复查询、逐条更新和过碎事务，不能用加线程、加连接池、延长超时掩盖。“几十次”是排查信号而非允许上限。
- 声称性能优化时，提供优化前后的数据规模、查询/批写/提交次数和耗时；未测则说明，不能凭代码看似简洁就宣称改善。

## 8. 日志

- 统一使用 SLF4J，每个类声明 `private static final Logger log = LoggerFactory.getLogger(Xxx.class);`。禁止 `System.out`、`printStackTrace()`。使用 `{}` 占位符，不拼接字符串。
- 消息格式为单行 `key=value`，包含事件名和业务标识；有请求上下文时带 `traceId`。
- 异常只在最终处理位置记录一次，异常对象作为最后一个参数。

| 级别 | 用途 |
| --- | --- |
| ERROR | 当前操作失败且需要人工或上游处理，有异常时附带异常对象 |
| WARN | 可继续但偏离正常路径：重试、降级、兜底、脏数据 |
| INFO | 关键业务操作、状态变化、最终结果；批量任务开始与结束 |
| DEBUG | 定位问题需要的分支、中间结果、外部调用摘要；生产默认不开 |

**必须记录**：应用启动完成；定时任务和消息消费的开始/结束；业务命令（创建、提交、取消、审核、支付等）的最终结果；关键状态迁移的前后状态；外部调用的目标、结果、耗时；重试、降级和最终失败。批量任务记录总数、成功数、失败数，空数据也要记录结束。

**禁止**：循环中逐条 INFO；直接输出整个 DTO/请求体/响应体；输出密码、令牌、私钥、证件号、完整支付账号（DEBUG 也不行）；记录可能含凭据的完整 URL。用户输入中的换行和控制字符需安全处理。

```java
log.info("event=order_created orderId={} userId={}", order.getId(), command.getUserId());
log.info("event=order_status_changed orderId={} fromStatus={} toStatus={}",
        order.getId(), previousStatus, order.getStatus());
log.info("event=inventory_sync_finished taskId={} total={} succeeded={} failed={} durationMs={}",
        taskId, total, succeeded, failed, durationMs);
log.error("event=order_create_failed userId={}", command.getUserId(), exception);
```

## 9. 测试与验证

- 业务规则用快速单元测试；数据库、Spring 配置、序列化、外部契约用针对性集成测试。
- 测试必须自动化、独立、可重复，用断言判断结果，不依赖执行顺序或真实生产服务；验证业务结果而不只断言 Mock 调用。
- 修复缺陷优先补能复现的回归测试，确认修复前失败、修复后通过。
- 按实际风险覆盖：边界值、权限与数据隔离、事务回滚、并发与重复请求、外部超时与失败。涉及批量时覆盖空数据、尾批不足、重复键、失败回滚。
- 拆 module 或搬包后用实际模块构建和相关测试验证引用完整，不只看 IDE 移动成功。
- 从构建文件、Wrapper、CI 确定命令，优先用 Wrapper（Windows 用对应脚本）；按差异选择格式/静态检查、相关测试和构建，不固定执行 `clean` 或全量测试。
- 依赖下载、网络、权限问题与代码失败分开报告。格式检查通过不代表业务正确，构建通过不代表运行正确。
