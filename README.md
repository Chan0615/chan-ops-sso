# chan-ops-sso

独立的 OAuth 2.1 / OpenID Connect SSO 服务，负责登录、LDAP、授权码、PKCE、Token、UserInfo 和注销。登录会话与 OAuth 流程已经可以本地验证，JWKS 签名密钥和 Redis/MySQL 持久化仍待接入。

## 前端

`frontend` 是 SSO 登录页，采用 Soft Utility 风格：米白底色、黑色细线、橙色强调、清晰的表单层级和响应式布局。它只负责登录交互和协议状态展示，不保存 client secret。

登录页会调用 `POST http://localhost:18082/api/auth/login`，使用 LDAP 账号验证并建立 `chan_ops_sso` 会话 Cookie。登录状态可通过 `GET /api/auth/me` 查询，退出使用 `POST /api/auth/logout`。本地 LDAP 测试账号为 `test / Test@12345`，管理员账号为 `admin / admin123`。

## 快速启动

```powershell
cd backend
Copy-Item config.example.yaml config.yaml
go build -o chan-ops-sso.exe ./cmd/server
.\chan-ops-sso.exe
```

后端监听 `:18082`，前端 Vite 开发服务器监听 `:18083`。服务配置统一从 `backend/config.yaml` 读取。

数据库迁移先创建独立数据库，再执行 `migrations/001_sso_init.sql`。该数据库只包含 SSO 会话、授权码、Refresh Token、登录尝试和审计事件，不包含认证中心业务表。

本地依赖配置：LDAP 使用 `192.168.234.138:389`，Redis 使用 `192.168.234.138:6379`，数据库使用该主机上的 MySQL root 账号；配置 section 使用 `mysql.auth_center` 和 `mysql.sso`，Redis 预留 `redis.auth_center` 和 `redis.sso` 两个实例配置。

## 接口边界

业务客户端使用 `/oauth2/authorize`、`/oauth2/token`、`/oauth2/userinfo`、`/oauth2/logout` 和 OIDC discovery/JWKS 接口。SSO 通过内部 auth-center API 获取用户、项目、客户端和权限信息，不能直接访问认证中心数据库。

## 检查

```powershell
gofmt -w .
go vet ./...
```
