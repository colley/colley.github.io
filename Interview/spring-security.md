## Spring Security

Spring Security 是 Spring 生态的认证（Authentication）与授权（Authorization）框架，核心是一组 Servlet Filter 链：请求先经过安全过滤器链，完成身份识别、权限校验后才进入 Controller。

### 一、两个核心概念

| 概念 | 含义 | 关键对象 |
| --- | --- | --- |
| 认证 | 证明"你是谁" | `Authentication`、`AuthenticationManager`、`UserDetailsService` |
| 授权 | 判断"你能做什么" | `GrantedAuthority`、`AccessDecisionManager`、`SecurityMetadataSource` |

一次认证流程：

1. 过滤器从请求中提取凭证（用户名密码、Token、Cookie）；
2. 封装成 `Authentication` 交给 `AuthenticationManager`；
3. `ProviderManager` 委托 `DaoAuthenticationProvider`，调用 `UserDetailsService.loadUserByUsername()`；
4. `PasswordEncoder.matches()` 比对密码；
5. 成功后把 `Authentication` 放入 `SecurityContextHolder`（底层 ThreadLocal），并生成会话或 Token。

### 二、最小配置（Spring Boot 2.7 + 表单登录）

```java
@Configuration
@EnableWebSecurity
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Resource
    private UserDetailsService userDetailsService;

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userDetailsService).passwordEncoder(passwordEncoder());
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .antMatchers("/login", "/actuator/health", "/public/**").permitAll()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            .and()
                .formLogin().permitAll()
            .and()
                .logout().permitAll()
            .and()
                .csrf().disable();   // 仅 REST + Token 场景才关闭；有 Cookie 会话时必须开启
    }
}
```

方法级权限：

```java
@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.userId")
public OrderVO getOrder(Long userId, Long orderId) { ... }

@PostAuthorize("returnObject.owner == authentication.name")
public Document getDocument(Long id) { ... }
```

`@PreAuthorize` 能访问参数（需要 `-parameters` 编译选项或 `@P` 注解），`@PostAuthorize` 能检查返回值；**Spring Security 默认不启用方法级注解**，必须加 `@EnableGlobalMethodSecurity`。

### 三、密码存储

- **绝不明文存储**，用 `BCryptPasswordEncoder`（自适应哈希，自带盐，可通过 strength 调节成本）；
- 旧系统迁移用 `DelegatingPasswordEncoder`（ `{bcrypt}...`、`{noop}...` 前缀）平滑过渡；
- 不要自己写 MD5/SHA 加盐实现，除非有明确合规要求。

```java
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder(10);
String hash = encoder.encode("rawPassword");   // 每次结果都不同（随机盐）
encoder.matches("rawPassword", hash);          // true
```

### 四、JWT 与无状态认证

微服务架构常用"登录换 Token，后续请求带 Token"：

```
登录 → 认证服务校验密码 → 签发 JWT（userId、roles、exp、jti）
请求 → 网关/服务校验签名与过期时间 → 解析出身份 → 放入 SecurityContext
```

要点：

- 签名密钥不能下发到前端，支持**密钥轮换**（kid + 公钥 JWKS）；
- `exp` 要短（如 30 分钟），刷新用 refresh token，且 refresh token 可撤销；
- JWT 无法主动失效，需要"登出即失效"时用 Redis 黑名单（存 `jti` 到过期时间）或改 Short-lived token；
- 不要把敏感信息写进 JWT Payload——它只是 Base64 编码，**任何人都能解码**。

Spring Security 集成 JWT 一般自定义一个 `OncePerRequestFilter` 解析 Header，构造 `UsernamePasswordAuthenticationToken` 放入上下文。

### 五、OAuth2 / OIDC 速记

| 角色 | 说明 |
| --- | --- |
| Resource Owner | 用户 |
| Client | 第三方应用 |
| Authorization Server | 颁发 Token（如 Keycloak、Spring Authorization Server） |
| Resource Server | 提供受保护 API |

常用授权模式：

- **授权码 + PKCE**：前后端分离/移动端的推荐方式；
- **客户端凭证（client_credentials）**：服务间调用；
- 密码模式已不推荐，隐式模式基本被废弃。

Spring Boot 2.7 中资源服务器用 `spring-boot-starter-oauth2-resource-server`，配 `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` 即可校验 JWT。

### 六、常见防护

| 攻击 | 防护 |
| --- | --- |
| CSRF | Cookie 会话场景开启 CSRF Token；纯 JWT Header 场景可关闭 |
| XSS | 输出编码、CSP、Cookie 设 `HttpOnly` + `Secure` + `SameSite` |
| 会话固定 | 登录成功后更换 sessionId |
| 暴力破解 | 登录失败次数限制 + 验证码 + 账号锁定 |
| 越权 | 服务端每次校验资源归属，不能只靠前端隐藏按钮 |
| 敏感信息泄露 | 错误响应不回显堆栈、密码字段不出现在日志中 |

### 七、常见踩坑

- **`csrf().disable()` 一刀切**：有 Cookie 会话的后台管理系统关闭 CSRF 会被跨站请求伪造；REST + Token 场景才关。
- **权限注解不生效**：忘了 `@EnableGlobalMethodSecurity(prePostEnabled = true)`，或者方法被同类内部调用（绕过代理）。
- **`SecurityContextHolder` 跨线程丢失**：默认 ThreadLocal，异步/线程池任务里拿不到用户身份；用 `DelegatingSecurityContextExecutor` 或手动传递。
- **`hasRole` 与 `hasAuthority` 混用**：`hasRole("ADMIN")` 实际匹配 `ROLE_ADMIN` 权限，数据库里只存 `ADMIN` 会全部失败。
- **BCrypt 每次编码结果不同却担心"不匹配"**：这是随机盐的正常表现，用 `matches()` 验证即可。
- **网关校验了 Token，服务又校验一次**：要么全链路校验，要么网关校验后通过内部头传递身份并禁止外部直连服务，不能半吊子。
- **放行 `/actuator/**`**：健康检查可放 `/actuator/health`，其余端点（env、heapdump）必须鉴权，否则泄露配置与密钥。

### 八、面试高频问法

1. **Spring Security 的过滤器链是怎样的？** 请求经过一串 Filter：SecurityContextPersistence → 认证过滤器（用户名密码/JWT）→ 匿名/记住我 → 异常转换 → FilterSecurityInterceptor 做授权，成功后进入 Controller。
2. **认证和授权的区别？** 认证确认身份（你是谁），授权判断权限（你能做什么）。
3. **JWT 如何实现登出？** 无状态 JWT 本身无法失效，靠短过期时间 + refresh token 撤销 + Redis 黑名单（jti）实现。
4. **为什么密码用 BCrypt？** 自适应计算成本可抵御暴力破解，内置随机盐防止彩虹表，不依赖开发者自己实现盐管理。
