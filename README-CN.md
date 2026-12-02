# SubBoost

[English](./README.md) | **简体中文**

SubBoost 将订阅链接、YAML 和单个节点转换为一份 Clash/Mihomo 配置。可在网页中编辑节点、组织代理组、调整分流和 DNS 设置，再导出 YAML 或保存为可自动刷新的订阅。

本 Fork 基于 [SubBoost/subboost](https://github.com/SubBoost/subboost)，增加了专用的 Tailscale YAML 来源和可配置的健康检查。可在高级配置中设置默认测速地址与间隔，支持测速的内置组、自定义组和链式代理组可以分别覆盖。留空时使用默认值。

![SubBoost 配置界面](docs/assets/screenshot-main.png)

## 使用 Docker Compose 部署本 Fork

需要 Docker 和 Compose v2。从仓库根目录复制配置模板，替换占位值后再启动服务。Compose 网络中 PostgreSQL 的主机名为 `db`。`DATABASE_URL` 中的用户名、密码和数据库名要与 `POSTGRES_*` 一致。

```sh
cp local/local.env.example local/.env
docker compose --env-file local/.env -f local/docker-compose.yml config --quiet
docker compose --env-file local/.env -f local/docker-compose.yml up --build -d
```

服务就绪后打开 `APP_URL`。模板绑定 `127.0.0.1:3000`。首次初始化管理员、使用安装器及配置反向代理可参考[上游部署文档](https://docs.subboost.org/deploy/one-click)。上游镜像和在线站点跟随 SubBoost/subboost 发布。需要运行本 Fork 时，从当前检出构建镜像。

| 配置 | 用途 |
| --- | --- |
| `DATABASE_URL`、`POSTGRES_DB`、`POSTGRES_USER`、`POSTGRES_PASSWORD` | 应用数据库连接及 Compose PostgreSQL 初始化 |
| `ENCRYPTION_KEY` | 加密保存的来源等数据。与数据库一起备份。 |
| `JWT_SECRET`、`CRON_SECRET` | 分别用于登录会话和定时刷新鉴权 |
| `LOCAL_SETUP_TOKEN` | 首次创建管理员时的鉴权 |
| `APP_URL`、`SUBBOOST_BIND_ADDRESS`、`SUBBOOST_PORT` | 对外访问地址与宿主机绑定地址和端口 |
| `TRUST_PROXY_HEADERS` | 反向代理会清洗并重写转发头时才开启 |

Compose 会启动 Next.js 应用、PostgreSQL 和定时调用应用刷新接口的调度服务。PostgreSQL 数据保存在 `subboost-local-db` 命名卷。升级前备份数据库和加密密钥。镜像启动时会执行仓库内的 Prisma 迁移。重建时沿用原 Compose 项目与数据卷。回退镜像可能需要恢复兼容的数据库备份。

## 开发与验证

仓库使用 npm workspaces。`local/` 是 Next.js 和 Prisma 应用，`packages/core` 负责配置生成，`packages/ui` 提供 React 界面，`packages/server-core` 和 `packages/config` 提供服务端逻辑和共享配置。使用 Node.js 24.22.1 或更新的 24.x 版本。项目清单也接受 26.12.1 或更新的 26.x 版本。

```sh
npm ci
npm run local:db:generate
npm run lint
npm run test:coverage
npm run check:local-app
```

需要运行带数据库的开发环境时，准备独立的 PostgreSQL 测试库，并设置该库的 `DATABASE_URL` 和本地环境值，再执行迁移。开发服务监听 `127.0.0.1:3001`。

```sh
npm --workspace @subboost/local run db:migrate
npm run dev
```

[贡献指南](./docs/CONTRIBUTING.md) · [发行说明](./docs/release-notes.md)

## 开源许可

SubBoost 使用 [AGPL-3.0-only](./LICENSE)。通过网络向用户提供修改版时，应向这些用户提供对应源码。参见[第三方声明](./docs/THIRD_PARTY_NOTICES.md)及[上游仓库](https://github.com/SubBoost/subboost)。
