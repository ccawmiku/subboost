# SubBoost

**English** | [简体中文](./README-CN.md)

SubBoost turns subscription URLs, YAML, and individual nodes into a single Clash/Mihomo configuration. Use the web interface to edit nodes, organize proxy groups, set routing and DNS options, and export YAML or save a subscription for automatic refresh.

This fork of [SubBoost/subboost](https://github.com/SubBoost/subboost) adds a dedicated Tailscale YAML source and configurable health checks. Set a default probe URL and interval in the advanced editor. A built-in, custom, or chain group that runs probes can override those values. Empty fields inherit the defaults.

![SubBoost configuration editor](docs/assets/screenshot-main.png)

## Run this fork with Docker Compose

Docker with Compose v2 is required. From the repository root, copy the template and replace its placeholders before starting the services. In the Compose network, the PostgreSQL hostname in `DATABASE_URL` is `db`, and its user, password, and database must match the `POSTGRES_*` settings.

```sh
cp local/local.env.example local/.env
docker compose --env-file local/.env -f local/docker-compose.yml config --quiet
docker compose --env-file local/.env -f local/docker-compose.yml up --build -d
```

Open `APP_URL` after the app becomes ready. The template binds `127.0.0.1:3000`. Use the upstream [deployment guide](https://docs.subboost.org/deploy/one-click) for details on initializing the administrator, using the installer, and running behind a reverse proxy. The upstream image and hosted site follow releases from SubBoost/subboost. Build from this checkout to run the fork's code.

| Setting | Purpose |
| --- | --- |
| `DATABASE_URL`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Database connection and Compose PostgreSQL initialization |
| `ENCRYPTION_KEY` | Protects persisted data such as saved source material. Back it up with the database. |
| `JWT_SECRET`, `CRON_SECRET` | Sign-in sessions and scheduled-refresh authentication, respectively |
| `LOCAL_SETUP_TOKEN` | Authorizes first-admin initialization |
| `APP_URL`, `SUBBOOST_BIND_ADDRESS`, `SUBBOOST_PORT` | Public base URL and host-side listen address and port |
| `TRUST_PROXY_HEADERS` | Trust forwarded client addresses only when the reverse proxy replaces those headers |

Compose starts a Next.js application, PostgreSQL, and a scheduler that calls the application’s refresh endpoints. The named `subboost-local-db` volume stores PostgreSQL data. Back up the database and encryption key before upgrading. The image runs the checked-in Prisma migrations at startup. Keep the same Compose project and volume when rebuilding. Restoring to an older image may require restoring a compatible database backup.

## Develop and validate

This npm workspace contains the Next.js/Prisma app in `local/`, configuration generation in `packages/core`, the shared React UI in `packages/ui`, server-side helpers in `packages/server-core`, and shared configuration in `packages/config`. Use Node.js 24.22.1 or a newer 24.x release. The manifest also accepts 26.12.1 and later 26.x releases.

```sh
npm ci
npm run local:db:generate
npm run lint
npm run test:coverage
npm run check:local-app
```

For a database-backed development session, provide a disposable PostgreSQL database and set `DATABASE_URL` for it. Choose your local environment values before applying migrations. The development server listens on `127.0.0.1:3001`.

```sh
npm --workspace @subboost/local run db:migrate
npm run dev
```

[Contributing](./docs/CONTRIBUTING.md) · [Release notes](./docs/release-notes.md)

## License

SubBoost is licensed under [AGPL-3.0-only](./LICENSE). If you provide a modified version over a network, offer its users the corresponding source. See [third-party notices](./docs/THIRD_PARTY_NOTICES.md) and the [upstream repository](https://github.com/SubBoost/subboost).
