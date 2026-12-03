## MyBatis

MyBatis 是**半自动 ORM**：SQL 由开发者编写，框架负责参数映射、执行和结果映射。相比 JPA/Hibernate 的"对象生成 SQL"，MyBatis 更贴近 SQL，适合复杂查询、报表和需要精细控制 SQL 的场景。MyBatis-Plus 在其之上提供了 CRUD 抽象和条件构造器，大幅减少样板代码。

### 一、核心组件与执行流程

```
配置解析（mybatis-config.xml + Mapper.xml）
   ↓
SqlSessionFactory（重量级，应用单例）
   ↓
SqlSession（一次数据库会话，非线程安全）
   ↓
Mapper 代理对象（JDK 动态代理）
   ↓
MappedStatement → Executor → StatementHandler → ParameterHandler
   ↓
JDBC PreparedStatement 执行
   ↓
ResultSetHandler → 结果对象
```

| 组件 | 职责 |
| --- | --- |
| SqlSessionFactoryBuilder | 解析配置，创建 SqlSessionFactory，用完即弃 |
| SqlSessionFactory | 创建 SqlSession，全局单例 |
| SqlSession | 执行 SQL、管理事务和一级缓存 |
| Executor | SQL 执行器（Simple/Reuse/Batch），事务与缓存调度 |
| StatementHandler | 创建 Statement、绑定参数 |
| ParameterHandler | `#{}` 参数映射到 PreparedStatement |
| ResultSetHandler | 结果集映射到 Java 对象 |
| TypeHandler | Java 类型 ↔ JDBC 类型 |

Spring 集成后由 `SqlSessionTemplate` 代理 SqlSession，保证线程安全并参与 Spring 事务；**不要自己注入裸 SqlSession 长期持有**。

### 二、`#{}` 与 `${}`

```xml
<select id="listByUser" resultType="UserVO">
    SELECT * FROM sys_user
    WHERE login_name = #{loginName}    <!-- 预编译占位符，防 SQL 注入 -->
    ORDER BY ${orderColumn}             <!-- 字符串拼接，有注入风险 -->
</select>
```

- `#{}` → `?`，由 PreparedStatement 设置参数，**绝大多数场景必须用这个**；
- `${}` → 直接拼接到 SQL，仅用于**表名、列名、排序方向**等无法参数化的位置，且必须白名单校验。

反面例子：`${name}` 传入 `' OR '1'='1` 会导致条件恒成立，拖库/删库风险。

### 三、动态 SQL

```xml
<select id="queryUsers" parameterType="UserQuery" resultType="UserVO">
    SELECT id, login_name, status FROM sys_user
    <where>
        <if test="loginName != null and loginName != ''">
            AND login_name LIKE CONCAT('%', #{loginName}, '%')
        </if>
        <if test="status != null">
            AND status = #{status}
        </if>
        <if test="ids != null and ids.size() > 0">
            AND id IN
            <foreach collection="ids" item="id" open="(" separator="," close=")">
                #{id}
            </foreach>
        </if>
    </where>
    ORDER BY create_time DESC
</select>
```

要点：

- `<where>` 自动去掉开头的 `AND/OR`，比手写 `WHERE 1=1` 更清晰（也便于优化器处理）；
- `<set>` 用于 UPDATE 动态列，自动去掉末尾逗号；
- `<choose>/<when>/<otherwise>` 相当于 switch；
- XML 中 `<`、`>`、`&` 要转义为 `&lt;`、`&gt;`、`&amp;`，或用 `<![CDATA[ ... ]]>`；
- `foreach` 的 `collection` 按参数类型不同分别是 `list`、`array` 或 `@Param("xxx")` 指定的名字。

### 四、缓存

| 级别 | 范围 | 默认开启 | 特点 |
| --- | --- | --- | --- |
| 一级缓存 | SqlSession | 是 | 同一会话内相同 SQL 命中；`flushCache=true`、执行 UPDATE/COMMIT 后清空 |
| 二级缓存 | namespace（Mapper） | 否 | 跨 SqlSession 共享，需要 `<cache/>` 且实体可序列化 |

二级缓存的坑：

- 只缓存**当前 namespace** 的结果，其他 Mapper 更新同一张表不会使其失效 → **脏读**；
- 集群部署各节点缓存独立，与分布式缓存（Redis）不一致；
- 返回对象必须实现 `Serializable`（或配置序列化器）。

**生产环境建议关闭二级缓存**，用 Redis/Caffeine 做统一缓存（见[缓存原理及使用](Interview/cache.md)）：

```yaml
mybatis:
  configuration:
    cache-enabled: false
```

### 五、插件机制

MyBatis 插件是拦截器，可拦截四类对象：

- `Executor`（update/query）
- `StatementHandler`（prepare/parameterize）
- `ParameterHandler`（setParameters）
- `ResultSetHandler`（handleResultSets）

```java
@Intercepts({
    @Signature(type = StatementHandler.class, method = "prepare",
               args = {Connection.class, Integer.class})
})
public class SqlLogInterceptor implements Interceptor {
    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        StatementHandler handler = (StatementHandler) invocation.getTarget();
        BoundSql boundSql = handler.getBoundSql();
        log.info("SQL: {} | params: {}", boundSql.getSql(), boundSql.getParameterObject());
        return invocation.proceed();
    }

    @Override
    public Object plugin(Object target) {
        return Plugin.wrap(target, this);       // 必须是这个方法
    }
}
```

分页插件（PageHelper）原理就是拦截 `Executor.query`，从 ThreadLocal 读取 pageNum/pageSize，改写 SQL 追加 `LIMIT`（或数据库方言对应语法）并额外执行 count 查询。**ThreadLocal 必须清理**，否则分页参数会串到后续查询；只在紧邻的查询前调用 `PageHelper.startPage()`。

多个插件形成责任链，**顺序会影响行为**（比如分页要在某些改写 SQL 的插件之后执行）；注册时按需求排序。

### 六、MyBatis-Plus 实践

```yaml
mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  global-config:
    db-config:
      id-type: assign_id          # 雪花算法，见分布式ID
      logic-delete-field: delFlag
      logic-delete-value: 1
      logic-not-delete-value: 0
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```

```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final SysUserMapper userMapper;

    public List<UserVO> list(String name, Integer status) {
        return userMapper.lambdaQuery()
                .like(StringUtils.hasText(name), SysUser::getLoginName, name)
                .eq(status != null, SysUser::getStatus, status)
                .orderByDesc(SysUser::getCreateTime)
                .list()
                .stream()
                .map(userConverter::toVo)
                .collect(Collectors.toList());
    }

    public boolean updateStatus(Long id, Integer status) {
        SysUser user = new SysUser();
        user.setId(id);
        user.setStatus(status);
        return userMapper.updateById(user) > 0;   // 默认忽略 null 字段
    }
}
```

常用能力：

| 能力 | 用法 |
| --- | --- |
| 条件构造 | `LambdaQueryWrapper` / `lambdaQuery()`，编译期校验字段名 |
| 分页 | 注册 `MybatisPlusInterceptor` + `PaginationInnerInterceptor` |
| 乐观锁 | 字段加 `@Version`，更新时自动带版本条件 |
| 自动填充 | `@TableField(fill = FieldFill.INSERT/INSERT_UPDATE)` + `MetaObjectHandler` |
| 逻辑删除 | 配置后查询自动加 `del_flag=0`，DELETE 变 UPDATE |
| 批量插入 | `insertBatchSomeColumn`（需自定义注入 SQL）或分批 insert |

### 七、常见踩坑

- **Lambda 条件构造器反射失败**：实体字段与数据库列名映射不一致、未开启 `-parameters` 编译参数时获取不到字段名；用 `LambdaQueryWrapper` 时检查 `TableField` 注解。
- **`updateById` 不更新 null**：默认 FieldStrategy 为 NOT_NULL；要清空字段用 `UpdateWrapper.set()` 或改字段策略。
- **逻辑删除 + 唯一索引冲突**：已逻辑删除的行仍占唯一键，重新插入同值失败；唯一索引要包含删除标记字段或用物理删除。
- **分页插件失效**：未注册 Interceptor、用了 MyBatis 原生 `RowBounds`、或分页后又在 Java 里二次过滤。
- **XML 与注解混用混乱**：简单 CRUD 用 BaseMapper，复杂 SQL 放 XML；同一个方法不要既写注解又写 XML。
- **SQL 注入**：`${}` 用于用户输入、order by 字段名直接拼接；必须白名单。
- **大结果集一次性查询**：`list()` 拉回百万行导致 OOM；用分页/游标或流式查询。
- **一级缓存脏读**：同一 SqlSession 里先查再改再查拿到旧值；跨会话更新后要清空或刷新会话（Spring 事务内通常同一 SqlSession）。

### 八、面试高频问法

1. **MyBatis 执行流程？** 解析配置 → Mapper 代理 → MappedStatement → Executor → StatementHandler/ParameterHandler → JDBC → ResultSetHandler 映射。
2. **`#{}` 和 `${}` 区别？** 前者预编译占位符防注入，后者字符串拼接仅用于表/列名且要白名单校验。
3. **一级/二级缓存的区别？** 一级是 SqlSession 级默认开启，二级是 namespace 级需显式开启；生产建议关二级用 Redis 统一缓存。
4. **MyBatis 插件能拦截什么？** Executor、StatementHandler、ParameterHandler、ResultSetHandler 的方法，通过 `Plugin.wrap` 生成代理形成责任链。
