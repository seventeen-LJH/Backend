# Spring Boot 3.2.0 Spring Security 示例

基于 **Spring Boot 3.2.0 + Spring Security 6.2 + JWT** 的示例项目，提供：

- 用户名密码登录接口，登录成功返回 JWT
- 需要认证的 Hello World 接口
- 基于内存用户（`test` / `123456`）的认证
- 无状态（Stateless）安全过滤链，未认证请求返回 401 JSON

## 环境要求

| 工具 | 版本 |
| --- | --- |
| JDK | 17 及以上（本机验证使用 JDK 21） |
| Maven | 3.6 及以上（本机验证使用 3.9.4） |

## 技术栈

- Spring Boot 3.2.0
- Spring Web
- Spring Security
- JJWT 0.12.5（JWT 生成与校验）
- Maven

## 项目结构

```
后端
├── pom.xml
├── README.md
├── .gitignore
└── src
    └── main
        ├── java/com/example/demo
        │   ├── SpringSecurityDemoApplication.java   # 启动类
        │   ├── config
        │   │   └── SecurityConfig.java              # 安全配置、内存用户、密码编码器
        │   ├── controller
        │   │   ├── AuthController.java              # 登录接口
        │   │   └── HelloController.java             # Hello World 接口
        │   ├── dto
        │   │   ├── LoginRequest.java
        │   │   └── LoginResponse.java
        │   └── security
        │       ├── JwtUtil.java                     # JWT 生成 / 解析
        │       └── JwtAuthenticationFilter.java     # 从请求头解析 token 并认证
        └── resources
            └── application.yml                      # 端口、JWT 配置
```

## 快速开始

```powershell
# 方式一：直接运行
mvn spring-boot:run

# 方式二：先打包再运行
mvn -DskipTests package
java -jar target\springboot-security-demo-0.0.1-SNAPSHOT.jar
```

启动成功后服务监听 `http://localhost:8080`。

## 接口说明

### 1. 登录

- **URL**：`POST /api/login`
- **Content-Type**：`application/json`
- **是否认证**：否

请求示例：

```json
{
  "username": "test",
  "password": "123456"
}
```

成功响应（HTTP 200）：

```json
{
  "token": "eyJhbGciOiJIUzM4NCJ9...",
  "tokenType": "Bearer",
  "username": "test"
}
```

失败响应：

| 场景 | 状态码 | 响应体 |
| --- | --- | --- |
| 用户名或密码为空 | 400 | `{"error":"用户名和密码不能为空"}` |
| 用户名或密码错误 | 401 | `{"error":"用户名或密码错误"}` |

### 2. Hello World（需要认证）

- **URL**：`GET /api/hello`
- **是否认证**：是，请求头携带 `Authorization: Bearer <token>`
- **响应**：纯文本 `Hello World`

未携带 token 或 token 无效时返回 401：

```json
{"error":"未认证，请先登录获取 token"}
```

## 调用示例

```powershell
# 1. 登录获取 token
$body = '{"username":"test","password":"123456"}'
$login = Invoke-RestMethod -Uri http://localhost:8080/api/login -Method Post -Body $body -ContentType 'application/json'

# 2. 携带 token 调用 Hello World
Invoke-RestMethod -Uri http://localhost:8080/api/hello -Headers @{Authorization="Bearer $($login.token)"}
```

预期输出：

```
Hello World
```

## 配置说明

`src/main/resources/application.yml`：

```yaml
server:
  port: 8080

app:
  jwt:
    secret: "my-super-secret-key-for-jwt-signing-2024-demo-0123456789"
    expiration-ms: 3600000
```

| 配置项 | 说明 |
| --- | --- |
| `server.port` | 服务端口 |
| `app.jwt.secret` | JWT 签名密钥，HS256 要求至少 32 字节 |
| `app.jwt.expiration-ms` | token 有效期（毫秒），默认 1 小时 |

## 注意事项

- 示例用户 `test/123456` 定义在 `SecurityConfig` 的内存用户中，仅用于演示，生产环境请改为数据库用户并妥善存储密码（已使用 BCrypt 编码）。
- `app.jwt.secret` 为示例密钥，生产环境务必通过环境变量或配置中心注入并定期更换。
- 当前为 API 无状态认证，已关闭 CSRF、表单登录与 HTTP Basic。
