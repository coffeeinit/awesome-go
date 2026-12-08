<div align="center">

<h1>Awesome Go Packages</h1>

<p>A curated list of Go packages, tools, and resources.</p>

<p>
  <a href="https://github.com/coffeeinit/awesome-go/actions">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/ci/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="CI" src="https://shieldcn.dev/github/ci/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-go/releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/release/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="Latest release" src="https://shieldcn.dev/github/release/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-go/blob/main/LICENSE">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/license/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="License" src="https://shieldcn.dev/github/license/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-go/stargazers">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/stars/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="Stars" src="https://shieldcn.dev/github/stars/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-go/commits">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/last-commit/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="Last commit" src="https://shieldcn.dev/github/last-commit/coffeeinit/awesome-go.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
</p>

</div>

---

Go packages worth knowing, grouped by what you are trying to build. Standard library is preferred where it is good enough; third-party packages are listed when they clearly earn their place. Contributions are welcome: see [Contributing](#contributing).

## Contents

- [Web Frameworks & Routers](#web-frameworks--routers)
- [Laravel-Style Go](#laravel-style-go)
- [HTTP Clients & Networking](#http-clients--networking)
- [API: GraphQL, gRPC, OpenAPI](#api-graphql-grpc-openapi)
- [Databases & Drivers](#databases--drivers)
- [ORMs & Query Builders](#orms--query-builders)
- [Migrations](#migrations)
- [Caching & Redis](#caching--redis)
- [Messaging & Queues](#messaging--queues)
- [Background Jobs & Scheduling](#background-jobs--scheduling)
- [Authentication & Security](#authentication--security)
- [CLI](#cli)
- [Configuration](#configuration)
- [Logging](#logging)
- [Observability](#observability)
- [Validation](#validation)
- [Serialization](#serialization)
- [Concurrency & Utilities](#concurrency--utilities)
- [Testing](#testing)
- [Templates & Frontend](#templates--frontend)
- [Real-time & WebSockets](#real-time--websockets)
- [Files, Storage & Cloud](#files-storage--cloud)
- [Email & Notifications](#email--notifications)
- [Geospatial](#geospatial)
- [AI, LLMs & MCP](#ai-llms--mcp)
- [Search & Payments](#search--payments)
- [Self-Hosted Apps Built with Go](#self-hosted-apps-built-with-go)
- [From Zerodha Tech](#from-zerodha-tech)
- [DevOps & Infrastructure](#devops--infrastructure)
- [Dev Tools & Linters](#dev-tools--linters)
- [Resources](#resources)
- [Contributing](#contributing)

## Web Frameworks & Routers

- [net/http](https://pkg.go.dev/net/http) - Standard library; since Go 1.22 `ServeMux` supports methods and path params.
- [chi](https://github.com/go-chi/chi) - Lightweight, idiomatic router compatible with `net/http`.
- [gin](https://github.com/gin-gonic/gin) - Fast, popular framework with middleware and JSON binding.
- [echo](https://github.com/labstack/echo) - High-performance, minimalist framework.
- [fiber](https://github.com/gofiber/fiber) - Express-inspired framework built on fasthttp.
- [gorilla/mux](https://github.com/gorilla/mux) - Powerful URL router and dispatcher.
- [huma](https://github.com/danielgtaylor/huma) - REST/RPC framework with OpenAPI generation.
- [goa](https://github.com/goadesign/goa) - Design-first API framework.
- [buffalo](https://github.com/gobuffalo/buffalo) - Full-stack web development ecosystem.
- [beego](https://github.com/beego/beego) - Full-featured framework with ORM and tooling.
- [fasthttp](https://github.com/valyala/fasthttp) - Fast HTTP server and client implementation.
- [fastglue](https://github.com/zerodha/fastglue) - Bare-bones micro framework gluing fasthttp and a router (Zerodha).

## Laravel-Style Go

Batteries-included frameworks for people who like the Laravel developer experience (Artisan-style CLI, ORM, queues, migrations, scheduler, auth).

- [Goravel](https://github.com/goravel/goravel) - Laravel-inspired full-stack framework: routing, ORM, queue, cache, schedule, mail, storage, auth, and an `artisan` CLI.
- [Goyave](https://github.com/go-goyave/goyave) - Laravel-inspired REST API framework with validation, auth, and an expressive structure.
- [GoFrame](https://github.com/gogf/gf) - Modular, full-featured framework with ORM, config, logging, and CLI tooling.
- [Buffalo](https://github.com/gobuffalo/buffalo) - Rails-style rapid web development with generators and asset pipeline.
- [Beego](https://github.com/beego/beego) - Full framework with ORM, tasks, and the `bee` code generator.
- [Revel](https://github.com/revel/revel) - High-productivity, full-stack framework.

### Laravel concept -> Go equivalent

| Laravel | Go option |
| --- | --- |
| Artisan | [cobra](https://github.com/spf13/cobra), Goravel's `artisan` |
| Eloquent | [GORM](https://github.com/go-gorm/gorm), [ent](https://github.com/ent/ent), [bun](https://github.com/uptrace/bun) |
| Query builder | [Squirrel](https://github.com/Masterminds/squirrel), [goqu](https://github.com/doug-martin/goqu), [sqlc](https://github.com/sqlc-dev/sqlc) |
| Migrations | [goose](https://github.com/pressly/goose), [golang-migrate](https://github.com/golang-migrate/migrate) |
| Queues / Horizon | [asynq](https://github.com/hibiken/asynq), [river](https://github.com/riverqueue/river), [Tasqueue](https://github.com/kalbhor/Tasqueue) |
| Task scheduling | [gocron](https://github.com/go-co-op/gocron), [robfig/cron](https://github.com/robfig/cron) |
| Blade | [templ](https://github.com/a-h/templ), [html/template](https://pkg.go.dev/html/template) |
| Form requests / validation | [validator](https://github.com/go-playground/validator), [ozzo-validation](https://github.com/go-ozzo/ozzo-validation) |
| Collections | [lo](https://github.com/samber/lo), `slices` and `maps` (stdlib) |
| Sanctum / Passport | [golang-jwt](https://github.com/golang-jwt/jwt), [Ory Hydra](https://github.com/ory/hydra) |
| Socialite | [goth](https://github.com/markbates/goth) |
| Gates and Policies | [casbin](https://github.com/casbin/casbin) |
| Mail | [go-mail](https://github.com/wneessen/go-mail) |
| Storage (Flysystem) | [afero](https://github.com/spf13/afero), [simples3](https://github.com/rhnvrm/simples3) |
| Cache | [ristretto](https://github.com/dgraph-io/ristretto), [go-redis](https://github.com/redis/go-redis) |
| Events | [watermill](https://github.com/ThreeDotsLabs/watermill) |
| Broadcasting / Echo | [centrifugo](https://github.com/centrifugal/centrifugo), [coder/websocket](https://github.com/coder/websocket) |
| Tinker | [yaegi](https://github.com/traefik/yaegi) (Go interpreter) |
| Dusk | [playwright-go](https://github.com/playwright-community/playwright-go) |
| Sail / Forge | [Docker](https://github.com/moby/moby), [Caddy](https://github.com/caddyserver/caddy) |
| Telescope / Pulse | [OpenTelemetry Go](https://github.com/open-telemetry/opentelemetry-go), [pprof](https://pkg.go.dev/net/http/pprof) |

## HTTP Clients & Networking

- [resty](https://github.com/go-resty/resty) - Simple HTTP and REST client.
- [req](https://github.com/imroc/req) - Simple, feature-rich HTTP client.
- [go-retryablehttp](https://github.com/hashicorp/go-retryablehttp) - Retrying HTTP client.
- [colly](https://github.com/gocolly/colly) - Scraping framework.
- [goquery](https://github.com/PuerkitoBio/goquery) - jQuery-style HTML parsing.
- [cleanhttp](https://github.com/hashicorp/go-cleanhttp) - Pre-configured, safe `http.Client` and transports.
- [gopacket](https://github.com/google/gopacket) - Packet decoding and capture.
- [quic-go](https://github.com/quic-go/quic-go) - QUIC and HTTP/3 implementation.
- [miekg/dns](https://github.com/miekg/dns) - DNS library.

## API: GraphQL, gRPC, OpenAPI

- [gqlgen](https://github.com/99designs/gqlgen) - Schema-first GraphQL server generator.
- [graphql-go](https://github.com/graphql-go/graphql) - GraphQL implementation.
- [grpc-go](https://github.com/grpc/grpc-go) - Official gRPC implementation.
- [connect-go](https://github.com/connectrpc/connect-go) - gRPC-compatible RPC that also works over plain HTTP/JSON.
- [grpc-gateway](https://github.com/grpc-ecosystem/grpc-gateway) - Generates a REST gateway for gRPC services.
- [buf](https://github.com/bufbuild/buf) - Protobuf tooling, linting, and breaking-change detection.
- [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) - Generate Go server and client code from OpenAPI.
- [ogen](https://github.com/ogen-go/ogen) - OpenAPI v3 code generator.
- [swag](https://github.com/swaggo/swag) - Generate Swagger docs from annotations.
- [twirp](https://github.com/twitchtv/twirp) - Simple RPC framework over protobuf.

## Databases & Drivers

- [pgx](https://github.com/jackc/pgx) - PostgreSQL driver and toolkit (recommended).
- [lib/pq](https://github.com/lib/pq) - Pure Go PostgreSQL driver (maintenance mode).
- [go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) - MySQL driver.
- [modernc.org/sqlite](https://gitlab.com/cznic/sqlite) - CGO-free SQLite driver.
- [mattn/go-sqlite3](https://github.com/mattn/go-sqlite3) - SQLite3 driver (CGO).
- [mongo-go-driver](https://github.com/mongodb/mongo-go-driver) - Official MongoDB driver.
- [clickhouse-go](https://github.com/ClickHouse/clickhouse-go) - ClickHouse client.
- [bbolt](https://github.com/etcd-io/bbolt) - Embedded key/value store.
- [badger](https://github.com/dgraph-io/badger) - Fast embedded key/value database.
- [pebble](https://github.com/cockroachdb/pebble) - LSM key/value store.
- [elastic/go-elasticsearch](https://github.com/elastic/go-elasticsearch) - Official Elasticsearch client.
- [sqlx](https://github.com/jmoiron/sqlx) - Extensions to `database/sql`.
- [goyesql](https://github.com/knadh/goyesql) - Named queries in `.sql` files, prepared and scanned into structs (Zerodha).
- [pgxpool](https://pkg.go.dev/github.com/jackc/pgx/v5/pgxpool) - Connection pooling for pgx.

## ORMs & Query Builders

- [sqlc](https://github.com/sqlc-dev/sqlc) - Generates type-safe Go from SQL.
- [GORM](https://github.com/go-gorm/gorm) - Full-featured ORM.
- [ent](https://github.com/ent/ent) - Entity framework with code generation.
- [bun](https://github.com/uptrace/bun) - SQL-first ORM.
- [Squirrel](https://github.com/Masterminds/squirrel) - Fluent SQL generator.
- [goqu](https://github.com/doug-martin/goqu) - SQL builder and query library.
- [jet](https://github.com/go-jet/jet) - Type-safe SQL builder with code generation.
- [Atlas](https://github.com/ariga/atlas) - Schema management and migration tooling.

## Migrations

- [goose](https://github.com/pressly/goose) - Database migration tool.
- [golang-migrate](https://github.com/golang-migrate/migrate) - Database migrations as CLI and library.
- [atlas](https://github.com/ariga/atlas) - Declarative schema migrations.
- [dbmate](https://github.com/amacneil/dbmate) - Lightweight, framework-agnostic migration tool.

## Caching & Redis

- [go-redis](https://github.com/redis/go-redis) - Official Redis client.
- [rueidis](https://github.com/redis/rueidis) - Fast Redis client with client-side caching.
- [ristretto](https://github.com/dgraph-io/ristretto) - High-performance, memory-bound cache.
- [otter](https://github.com/maypok86/otter) - High-performance in-memory cache.
- [bigcache](https://github.com/allegro/bigcache) - Fast, GC-friendly in-memory cache.
- [groupcache](https://github.com/golang/groupcache) - Distributed caching and cache filling.
- [freecache](https://github.com/coocood/freecache) - Cache with zero GC overhead.
- [redsync](https://github.com/go-redsync/redsync) - Distributed mutex using Redis.

## Messaging & Queues

- [franz-go](https://github.com/twmb/franz-go) - Feature-complete Kafka client.
- [confluent-kafka-go](https://github.com/confluentinc/confluent-kafka-go) - Kafka client based on librdkafka.
- [segmentio/kafka-go](https://github.com/segmentio/kafka-go) - Pure Go Kafka client.
- [nats.go](https://github.com/nats-io/nats.go) - NATS and JetStream client.
- [amqp091-go](https://github.com/rabbitmq/amqp091-go) - RabbitMQ client.
- [watermill](https://github.com/ThreeDotsLabs/watermill) - Event-driven application toolkit.
- [machinery](https://github.com/RichardKnop/machinery) - Asynchronous task queue.
- [Sarama](https://github.com/IBM/sarama) - Kafka client library.
- [kaf-relay](https://github.com/zerodha/kaf-relay) - Replicate and sync Kafka topics between clusters (Zerodha).

## Background Jobs & Scheduling

- [river](https://github.com/riverqueue/river) - Postgres-backed job queue.
- [asynq](https://github.com/hibiken/asynq) - Redis-backed task queue.
- [Tasqueue](https://github.com/kalbhor/Tasqueue) - Background jobs with pluggable brokers and stores (Zerodha).
- [dungbeetle](https://github.com/knadh/sql-jobber) - Distributed job server for heavy async SQL read jobs (Zerodha).
- [gocron](https://github.com/go-co-op/gocron) - Job scheduling library.
- [robfig/cron](https://github.com/robfig/cron) - Cron spec parser and runner.
- [temporal sdk-go](https://github.com/temporalio/sdk-go) - Durable workflow execution.
- [faktory](https://github.com/contribsys/faktory) - Language-agnostic background job server.

## Authentication & Security

- [golang-jwt](https://github.com/golang-jwt/jwt) - JSON Web Tokens.
- [lestrrat-go/jwx](https://github.com/lestrrat-go/jwx) - JWT, JWS, JWE, JWK implementation.
- [go-oidc](https://github.com/coreos/go-oidc) - OpenID Connect client.
- [oauth2](https://pkg.go.dev/golang.org/x/oauth2) - OAuth2 client.
- [goth](https://github.com/markbates/goth) - Multi-provider authentication.
- [casbin](https://github.com/casbin/casbin) - Authorization with ACL, RBAC, ABAC.
- [Ory Kratos](https://github.com/ory/kratos) - Identity and user management.
- [Ory Hydra](https://github.com/ory/hydra) - OAuth 2.0 and OpenID Connect server.
- [webauthn](https://github.com/go-webauthn/webauthn) - WebAuthn and passkeys.
- [argon2](https://pkg.go.dev/golang.org/x/crypto/argon2) - Password hashing (also `bcrypt` in `x/crypto`).
- [securecookie](https://github.com/gorilla/securecookie) - Secure cookie encoding.
- [simplesessions](https://github.com/vividvilla/simplesessions) - Session management agnostic of framework, store, and cookie jar (Zerodha).
- [otpgateway](https://github.com/knadh/otpgateway) - Standalone OTP and address verification server (Zerodha).
- [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) - Vulnerability scanner for Go modules.

## CLI

- [cobra](https://github.com/spf13/cobra) - Modern CLI framework.
- [urfave/cli](https://github.com/urfave/cli) - Simple, fast CLI apps.
- [kong](https://github.com/alecthomas/kong) - Struct-based CLI parser.
- [pflag](https://github.com/spf13/pflag) - POSIX-style flags.
- [bubbletea](https://github.com/charmbracelet/bubbletea) - TUI framework.
- [lipgloss](https://github.com/charmbracelet/lipgloss) - Terminal styling.
- [bubbles](https://github.com/charmbracelet/bubbles) - Components for Bubble Tea.
- [huh](https://github.com/charmbracelet/huh) - Terminal forms and prompts.
- [glamour](https://github.com/charmbracelet/glamour) - Markdown rendering in the terminal.
- [survey](https://github.com/AlecAivazis/survey) - Interactive prompts.
- [tview](https://github.com/rivo/tview) - Rich terminal UI components.
- [color](https://github.com/fatih/color) - Terminal colors.
- [progressbar](https://github.com/schollz/progressbar) - Terminal progress bars.

## Configuration

- [viper](https://github.com/spf13/viper) - Configuration with files, env, and flags.
- [koanf](https://github.com/knadh/koanf) - Lightweight, extensible configuration; a viper alternative (Zerodha).
- [envconfig](https://github.com/kelseyhightower/envconfig) - Environment-based configuration.
- [env](https://github.com/caarlos0/env) - Parse environment variables into structs.
- [godotenv](https://github.com/joho/godotenv) - Load `.env` files.
- [cleanenv](https://github.com/ilyakaznacheev/cleanenv) - Minimal config reader.
- [go-toml](https://github.com/pelletier/go-toml) - TOML library.
- [yaml.v3](https://github.com/go-yaml/yaml) - YAML support.

## Logging

- [log/slog](https://pkg.go.dev/log/slog) - Standard library structured logging.
- [zap](https://github.com/uber-go/zap) - Fast, structured logging.
- [zerolog](https://github.com/rs/zerolog) - Zero-allocation JSON logger.
- [logrus](https://github.com/sirupsen/logrus) - Structured logger (maintenance mode).
- [lumberjack](https://github.com/natefinch/lumberjack) - Rolling log files.
- [charmbracelet/log](https://github.com/charmbracelet/log) - Colorful, leveled logging.

## Observability

- [OpenTelemetry Go](https://github.com/open-telemetry/opentelemetry-go) - Traces, metrics, and logs.
- [prometheus/client_golang](https://github.com/prometheus/client_golang) - Prometheus instrumentation.
- [pprof](https://pkg.go.dev/net/http/pprof) - Built-in profiling.
- [expvar](https://pkg.go.dev/expvar) - Standard library exported variables.
- [sentry-go](https://github.com/getsentry/sentry-go) - Error tracking.
- [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) - Fast, cost-effective monitoring and time series database.
- [Jaeger](https://github.com/jaegertracing/jaeger) - Distributed tracing platform.
- [Grafana Pyroscope](https://github.com/grafana/pyroscope) - Continuous profiling.

## Validation

- [validator](https://github.com/go-playground/validator) - Struct and field validation.
- [ozzo-validation](https://github.com/go-ozzo/ozzo-validation) - Code-based validation rules.
- [govalidator](https://github.com/asaskevich/govalidator) - String validators and sanitizers.
- [jsonschema](https://github.com/santhosh-tekuri/jsonschema) - JSON Schema validation.
- [cel-go](https://github.com/google/cel-go) - Common Expression Language for policy and rules.

## Serialization

- [encoding/json](https://pkg.go.dev/encoding/json) - Standard library JSON.
- [sonic](https://github.com/bytedance/sonic) - Fast JSON library.
- [go-json](https://github.com/goccy/go-json) - Drop-in faster JSON encoder/decoder.
- [jsoniter](https://github.com/json-iterator/go) - High-performance JSON.
- [msgpack](https://github.com/vmihailenco/msgpack) - MessagePack encoding.
- [protobuf-go](https://github.com/protocolbuffers/protobuf-go) - Protocol Buffers.
- [gjson](https://github.com/tidwall/gjson) - Read JSON values quickly.
- [sjson](https://github.com/tidwall/sjson) - Set JSON values quickly.
- [mapstructure](https://github.com/go-viper/mapstructure) - Decode maps into structs.
- [gocsv](https://github.com/gocarina/gocsv) - CSV to struct mapping.

## Concurrency & Utilities

- [errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup) - Goroutine groups with error handling.
- [conc](https://github.com/sourcegraph/conc) - Structured concurrency helpers.
- [ants](https://github.com/panjf2000/ants) - Goroutine pool.
- [pond](https://github.com/alitto/pond) - Worker pool with result handling.
- [singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight) - Suppress duplicate calls.
- [rate](https://pkg.go.dev/golang.org/x/time/rate) - Token-bucket rate limiter.
- [gobreaker](https://github.com/sony/gobreaker) - Circuit breaker.
- [backoff](https://github.com/cenkalti/backoff) - Exponential backoff.
- [lo](https://github.com/samber/lo) - Generics-based Lodash-style helpers.
- [uuid](https://github.com/google/uuid) - UUID generation.
- [ulid](https://github.com/oklog/ulid) - Sortable unique identifiers.
- [shortid / nanoid](https://github.com/matoous/go-nanoid) - Short unique IDs.
- [decimal](https://github.com/shopspring/decimal) - Arbitrary-precision decimals.
- [carbon](https://github.com/dromara/carbon) - Time and date helpers.
- [goleak](https://github.com/uber-go/goleak) - Goroutine leak detection.

## Testing

- [testing](https://pkg.go.dev/testing) - Standard library testing, fuzzing, and benchmarks.
- [testify](https://github.com/stretchr/testify) - Assertions and mocks.
- [go-cmp](https://github.com/google/go-cmp) - Value comparison.
- [gomock](https://github.com/uber-go/mock) - Mock generation.
- [mockery](https://github.com/vektra/mockery) - Mock code generator.
- [testcontainers-go](https://github.com/testcontainers/testcontainers-go) - Throwaway containers for integration tests.
- [httpmock](https://github.com/jarcoal/httpmock) - HTTP response mocking.
- [go-sqlmock](https://github.com/DATA-DOG/go-sqlmock) - Mock `database/sql`.
- [ginkgo](https://github.com/onsi/ginkgo) / [gomega](https://github.com/onsi/gomega) - BDD testing and matchers.
- [goldie](https://github.com/sebdah/goldie) - Golden file testing.
- [rapid](https://github.com/flyingmutant/rapid) - Property-based testing.
- [k6](https://github.com/grafana/k6) - Load testing.
- [vegeta](https://github.com/tsenart/vegeta) - HTTP load testing.
- [playwright-go](https://github.com/playwright-community/playwright-go) - Browser end-to-end testing.

## Templates & Frontend

- [html/template](https://pkg.go.dev/html/template) - Standard library HTML templating.
- [templ](https://github.com/a-h/templ) - Type-safe HTML templating.
- [htmx](https://htmx.org) with [gomponents](https://github.com/maragudk/gomponents) - HTML components in Go.
- [Sprig](https://github.com/Masterminds/sprig) - Template function library.
- [embed](https://pkg.go.dev/embed) - Embed static assets into binaries.
- [Wails](https://github.com/wailsapp/wails) - Desktop apps with Go and web frontends.
- [Fyne](https://github.com/fyne-io/fyne) - Cross-platform native UI toolkit.
- [Gio](https://gioui.org) - Immediate-mode GUI.
- [goldmark](https://github.com/yuin/goldmark) - Markdown parser.
- [Hugo](https://github.com/gohugoio/hugo) - Static site generator.

## Real-time & WebSockets

- [coder/websocket](https://github.com/coder/websocket) - Minimal, idiomatic WebSocket library.
- [gorilla/websocket](https://github.com/gorilla/websocket) - Widely used WebSocket implementation.
- [centrifugo](https://github.com/centrifugal/centrifugo) - Scalable real-time messaging server.
- [melody](https://github.com/olahol/melody) - Minimalist WebSocket framework.
- [pion/webrtc](https://github.com/pion/webrtc) - Pure Go WebRTC.
- [LiveKit server](https://github.com/livekit/livekit) - Scalable WebRTC infrastructure.
- [socket.io (zishang520)](https://github.com/zishang520/socket.io) - Socket.IO server implementation.

## Files, Storage & Cloud

- [afero](https://github.com/spf13/afero) - File system abstraction.
- [fsnotify](https://github.com/fsnotify/fsnotify) - File system notifications.
- [minio-go](https://github.com/minio/minio-go) - S3-compatible client.
- [aws-sdk-go-v2](https://github.com/aws/aws-sdk-go-v2) - AWS SDK.
- [google-cloud-go](https://github.com/googleapis/google-cloud-go) - Google Cloud client libraries.
- [azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go) - Azure SDK.
- [rclone](https://github.com/rclone/rclone) - Cloud storage sync.
- [bimg](https://github.com/h2non/bimg) - Image processing via libvips.
- [imaging](https://github.com/disintegration/imaging) - Simple image processing.
- [excelize](https://github.com/qax-os/excelize) - Read and write Excel files.
- [simples3](https://github.com/rhnvrm/simples3) - Simple S3 client with V4 signing, no AWS SDK (Zerodha).
- [stuffbin](https://github.com/knadh/stuffbin) - Compress and embed static files into Go binaries (Zerodha).
- [gofpdf / fpdf](https://github.com/go-pdf/fpdf) - PDF generation.
- [unipdf](https://github.com/unidoc/unipdf) - PDF processing.

## Email & Notifications

- [go-mail](https://github.com/wneessen/go-mail) - Modern email library.
- [gomail](https://github.com/go-gomail/gomail) - Simple SMTP email sending.
- [go-smtp](https://github.com/emersion/go-smtp) - SMTP client and server.
- [go-imap](https://github.com/emersion/go-imap) - IMAP client and server.
- [shoutrrr](https://github.com/containrrr/shoutrrr) - Notification library for many services.
- [firebase admin-go](https://github.com/firebase/firebase-admin-go) - Firebase Admin SDK, including push.
- [whatsmeow](https://github.com/tulir/whatsmeow) - WhatsApp Web multi-device client.

## Geospatial

- [orb](https://github.com/paulmach/orb) - 2D geometry, GeoJSON, and encoding.
- [s2](https://github.com/golang/geo) - S2 geometry library.
- [h3-go](https://github.com/uber/h3-go) - Bindings for Uber's H3 hex grid.
- [geohash](https://github.com/mmcloughlin/geohash) - Geohash encoding and decoding.
- [tile38](https://github.com/tidwall/tile38) - Geospatial database and geofencing server.
- [geodesic](https://github.com/pymaxion/geodesic) - Geodesic computations.
- [go-geom](https://github.com/twpayne/go-geom) - Geometry types, WKB, WKT, GeoJSON.
- [geoidx](https://github.com/coffeeinit/geoidx) - Pure-Rust geohash and grid index (companion project, not Go).

## AI, LLMs & MCP

- [anthropic-sdk-go](https://github.com/anthropics/anthropic-sdk-go) - Official Anthropic SDK.
- [openai-go](https://github.com/openai/openai-go) - Official OpenAI SDK.
- [go-genai](https://github.com/googleapis/go-genai) - Google Gen AI SDK.
- [langchaingo](https://github.com/tmc/langchaingo) - LangChain for Go.
- [ollama](https://github.com/ollama/ollama) - Run LLMs locally (Go server and API client).
- [mcp-go](https://github.com/mark3labs/mcp-go) - Model Context Protocol implementation.
- [go-sdk (MCP)](https://github.com/modelcontextprotocol/go-sdk) - Official MCP Go SDK.
- [genkit](https://github.com/firebase/genkit) - Framework for building AI-powered apps.

## Search & Payments

- [bleve](https://github.com/blevesearch/bleve) - Full-text search and indexing library.
- [meilisearch-go](https://github.com/meilisearch/meilisearch-go) - Meilisearch client.
- [typesense-go](https://github.com/typesense/typesense-go) - Typesense client.
- [opensearch-go](https://github.com/opensearch-project/opensearch-go) - OpenSearch client.
- [stripe-go](https://github.com/stripe/stripe-go) - Official Stripe library.
- [razorpay-go](https://github.com/razorpay/razorpay-go) - Razorpay client.
- [paypal-go / checkout](https://github.com/plutov/paypal) - PayPal REST client.
- [gokiteconnect](https://github.com/zerodha/gokiteconnect) - Official Kite Connect trading API client (Zerodha).

## Self-Hosted Apps Built with Go

Real-world Go codebases worth reading and running.

- [PocketBase](https://github.com/pocketbase/pocketbase) - Backend in a single file: database, auth, files, realtime.
- [Gitea](https://github.com/go-gitea/gitea) - Self-hosted Git service.
- [Forgejo](https://codeberg.org/forgejo/forgejo) - Community fork of Gitea.
- [Grafana](https://github.com/grafana/grafana) - Dashboards and observability.
- [Caddy](https://github.com/caddyserver/caddy) - Web server with automatic HTTPS.
- [Hugo](https://github.com/gohugoio/hugo) - Static site generator.
- [Syncthing](https://github.com/syncthing/syncthing) - Continuous file synchronization.
- [Mattermost](https://github.com/mattermost/mattermost) - Team collaboration.
- [Memos](https://github.com/usememos/memos) - Lightweight note-taking.
- [Gatus](https://github.com/TwiN/gatus) - Health dashboard and status page.
- [Vikunja](https://github.com/go-vikunja/vikunja) - Self-hosted to-do and project app.

## From Zerodha Tech

Go projects from [zerodha.tech/projects](https://zerodha.tech/projects/): FOSS built and dog-fooded at Zerodha. Non-Go projects (Rust, Dart, Python, Frappe apps) are skipped; see the source page for those. License is noted where it matters for reuse (AGPL-3.0 is network copyleft).

### Apps

- [listmonk](https://github.com/knadh/listmonk) - High-performance, self-hosted newsletter and mailing list manager, single binary. AGPL-3.0.
- [libredesk](https://github.com/abhinavxd/libredesk) - Self-hosted customer support desk (Intercom/Zendesk alternative), single binary. AGPL-3.0.
- [whatomate](https://github.com/shridarpatil/whatomate) - Open-source WhatsApp integration. AGPL-3.0.
- [bureaucat](https://github.com/bureaucatorg/bureaucat) - AI-native project management (Jira/Linear alternative), single binary. AGPL-3.0.
- [logchef](https://github.com/mr-karan/logchef) - Log analytics for ClickHouse, VictoriaLogs, and Grafana Loki. AGPL-3.0.
- [flowctl](https://github.com/cvhariharan/flowctl) - Self-service workflow execution platform. Apache-2.0.
- [checkpost](https://github.com/cvhariharan/checkpost) - osquery manager. Apache-2.0.
- [torii](https://github.com/toriigateorg/torii) - Identity-aware reverse proxy. AGPL-3.0.
- [linkpage](https://github.com/rhnvrm/linkpage) - Self-hosted LinkTree alternative. BSD-2-Clause.

### Services

- [dungbeetle (sql-jobber)](https://github.com/knadh/sql-jobber) - Distributed job server for async SQL read jobs (MySQL, Postgres, ClickHouse). MIT.
- [kaf-relay](https://github.com/zerodha/kaf-relay) - Kafka topic replication with remapping, healthchecks, and hot failover. MIT.
- [otpgateway](https://github.com/knadh/otpgateway) - OTP and address verification server with pluggable providers. MIT.
- [toru](https://github.com/mr-karan/toru) - Go module proxy with caching and rewrite rules. MIT.
- [calert](https://github.com/mr-karan/cAlert) - Prometheus Alertmanager to Google Chat. MIT.
- [listmonk-messenger](https://github.com/joeirimpan/listmonk-messenger) - Forward listmonk webhooks to other messengers. MIT.
- [damon](https://github.com/Thunderbottom/damon) - Automate Nomad tasks from cluster events. AGPL-3.0.
- [nomad-events-sink](https://github.com/mr-karan/nomad-events-sink) - Ship Nomad events to external sinks. MIT.
- [store-exporter](https://github.com/mr-karan/store-exporter) - Prometheus metrics from arbitrary data stores. MIT.
- [terraform-provider-warpgate](https://github.com/warp-tech/terraform-provider-warpgate) - Terraform provider for Warpgate.

### Libraries

- [koanf](https://github.com/knadh/koanf) - Lightweight configuration management (JSON, TOML, YAML, env, flags, S3); a viper alternative. MIT.
- [fastglue](https://github.com/zerodha/fastglue) - Micro HTTP framework over fasthttp. MIT.
- [Tasqueue](https://github.com/kalbhor/Tasqueue) - Background jobs with pluggable brokers and stores. BSD-2-Clause.
- [simplesessions](https://github.com/vividvilla/simplesessions) - HTTP-library-agnostic session management. MIT.
- [simples3](https://github.com/rhnvrm/simples3) - Minimal AWS S3 client without the AWS SDK.
- [goyesql](https://github.com/knadh/goyesql) - Parse SQL files with named queries and scan into structs. BSD-2-Clause.
- [querytostruct](https://github.com/knadh/querytostruct) - Unmarshal querystrings into structs. MIT.
- [simplehealth](https://github.com/mr-karan/simplehealth) - Health-check endpoints in Prometheus/JSON format. MIT.
- [lzo1z](https://github.com/rhnvrm/lzo1z) - Pure Go LZO1Z compression. MIT.
- [go-frappe-client](https://github.com/joeirimpan/go-frappe-client) - Frappe client in Go. MIT.
- [terraform-provider-kite](https://github.com/mr-karan/terraform-provider-kite) - Terraform provider for managing a portfolio on Zerodha Kite. MIT.
- [lil](https://github.com/vividvilla/lil) - Simple URL shortener.
- [easyjson (fork)](https://github.com/zerodha/easyjson) - Fast JSON serializer generator.
- [gokiteconnect](https://github.com/zerodha/gokiteconnect) - Official Kite Connect Go client.

### Utils

- [stuffbin](https://github.com/knadh/stuffbin) - Compress and embed static files into Go binaries with a virtual FS.
- [csvtotable](https://github.com/vividvilla/csvtotable) - Convert CSV, TSV, or Excel files into a self-contained searchable HTML page. MIT.
- [gotp](https://github.com/vividvilla/gotp) - Live preview and render Go templates with custom data. MIT.
- [pfxsigner](https://github.com/knadh/pfxsigner) - Sign PDFs using PFX (PKCS#12) files. AGPL-3.0.
- [kubekutr](https://github.com/mr-karan/kubekutr) - Scaffold Kubernetes manifests. MIT.
- [mvm](https://github.com/cvhariharan/mvm) - Create dev sandbox microVMs from container images. MIT.
- [nomctx](https://github.com/mr-karan/nomctx) - Switch Nomad clusters and namespaces quickly. MIT.
- [nomadboard](https://github.com/joeirimpan/nomadboard) - Read-only status page for Nomad clusters. MIT.
- [shelf](https://github.com/iamd3vil/shelf) - Symlinks manager. MIT.
- [consul-cfg](https://github.com/vividvilla/consul-cfg) - Convert TOML/JSON/YAML config into Consul KV pairs. MIT.
- [grafana-export](https://github.com/Thunderbottom/grafana-export) - Back up Grafana dashboards to S3. BSD-0.
- [aws-exporter](https://github.com/Thunderbottom/aws-exporter) - AWS Cost Explorer and EC2 metrics for Prometheus. MIT.
- [openmetadata-ingestion-go](https://github.com/codingcoffee/openmetadata-ingestion-go) - OpenMetadata ingestion CLI. MIT.
- [osquery-nftables-ext](https://github.com/codingcoffee/osquery-nftables-ext) - osquery extension adding an nftables table. Apache-2.0.

## DevOps & Infrastructure

- [Kubernetes client-go](https://github.com/kubernetes/client-go) - Official Kubernetes client.
- [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime) - Build Kubernetes controllers.
- [Operator SDK](https://github.com/operator-framework/operator-sdk) - Kubernetes operators.
- [Docker SDK](https://github.com/moby/moby) - Docker Engine API client.
- [Terraform](https://github.com/hashicorp/terraform) - Infrastructure as code.
- [Pulumi](https://github.com/pulumi/pulumi) - Infrastructure as code in real languages.
- [Consul](https://github.com/hashicorp/consul) - Service discovery and configuration.
- [Vault](https://github.com/hashicorp/vault) - Secrets management.
- [Nomad](https://github.com/hashicorp/nomad) - Workload orchestrator.
- [Traefik](https://github.com/traefik/traefik) - Cloud-native reverse proxy.
- [Caddy](https://github.com/caddyserver/caddy) - Web server with automatic HTTPS.
- [CoreDNS](https://github.com/coredns/coredns) - Pluggable DNS server.
- [etcd](https://github.com/etcd-io/etcd) - Distributed key-value store.
- [Dagger](https://github.com/dagger/dagger) - Programmable CI/CD pipelines.
- [GoReleaser](https://github.com/goreleaser/goreleaser) - Release automation.
- [air](https://github.com/air-verse/air) - Live reload for development.
- [Firecracker Go SDK](https://github.com/firecracker-microvm/firecracker-go-sdk) - Manage Firecracker microVMs.

## Dev Tools & Linters

- [golangci-lint](https://github.com/golangci/golangci-lint) - Linters runner.
- [staticcheck](https://github.com/dominikh/go-tools) - Advanced static analysis.
- [gofumpt](https://github.com/mvdan/gofumpt) - Stricter `gofmt`.
- [goimports](https://pkg.go.dev/golang.org/x/tools/cmd/goimports) - Manage imports.
- [delve](https://github.com/go-delve/delve) - Debugger.
- [gopls](https://github.com/golang/tools/tree/master/gopls) - Official language server.
- [wire](https://github.com/google/wire) - Compile-time dependency injection.
- [fx](https://github.com/uber-go/fx) - Runtime dependency injection framework.
- [stringer](https://pkg.go.dev/golang.org/x/tools/cmd/stringer) - Generate `String()` methods.
- [mage](https://github.com/magefile/mage) - Make-like build tool in Go.
- [task](https://github.com/go-task/task) - Task runner / build tool.
- [gotestsum](https://github.com/gotestyourself/gotestsum) - Better `go test` output.
- [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) - Benchmark comparison.

## Resources

- [Go documentation](https://go.dev/doc/) - Official docs.
- [Effective Go](https://go.dev/doc/effective_go) - Idiomatic Go guidance.
- [Go by Example](https://gobyexample.com) - Annotated examples.
- [A Tour of Go](https://go.dev/tour/) - Interactive introduction.
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) - Common review feedback.
- [Go Proverbs](https://go-proverbs.github.io) - Rob Pike's Go proverbs.
- [pkg.go.dev](https://pkg.go.dev) - Package discovery and docs.
- [Go Blog](https://go.dev/blog/) - Official blog.
- [Awesome Go (avelino)](https://github.com/avelino/awesome-go) - The original, much larger list.
- [Zerodha Tech projects](https://zerodha.tech/projects/) - FOSS built and dog-fooded at Zerodha.
- [Goravel docs](https://www.goravel.dev) - Laravel-style Go framework documentation.
- [Go Time podcast](https://changelog.com/gotime) - Community podcast.
- [Gophers Slack](https://invite.slack.golangbridge.org) - Community chat.

## Contributing

Pull requests are welcome.

1. One package per line, alphabetical within its section.
2. Format: `- [name](url) - Short, factual description.`
3. The project should be maintained, documented, and have a license.
4. Prefer packages with a clear reason to exist over standard-library wrappers.

## License

[MIT](LICENSE)
