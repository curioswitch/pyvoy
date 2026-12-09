# Settings

The following options can be used to configure pyvoy when using the pyvoy CLI. Most parameters have a corresponding
keyword argument when using `PyvoyServer` programmatically. Envoy can also be [invoked directly](#envoy) with
pyvoy for even further customization.

## Application

- `app` - A single positional argument that is the Python application to run, in the format `<module>:<attribute>`,
  e.g., `myapp.server:app`. If `attribute` matches `app`, it can be omitted, e.g., `myapp.server`.
- `--interface` - One of `asgi` or `wsgi` to indicate the type of application being served. **Default**: _asgi_.
- `--root-path` - The root path the application is mounted on if behind a reverse proxy.
- `--worker-threads` - The positive number of Python threads to serve requests with. When using ASGI, this should generally
  be kept at 1 unless using free-threaded Python. **Default**: 1 for ASGI, 200 for WSGI.
- `--io-threads` - The positive number of threads handling connections and HTTP in Envoy, passed to Envoy as
  `--concurrency`, or `auto` for one per available CPU core. **Default**: _auto_.
- `--[no-]lifespan` - Whether to require or disable ASGI lifespan support. By default, we try to run the application
  with lifespan and ignore any exception that is raised. If enabled explicitly, an exception will cause the server to
  fail to start. If disabled, lifespan will not be run at all.
- `--loop` - The event loop to run ASGI applications on, one of `asyncio`, `uvloop`, `winloop`, `zuvloop`, or `trio`.
  `asyncio` is the standard library event loop. Only the default event loop is installed with pyvoy, others must be
  installed separately. Applications built on anyio, such as Starlette and FastAPI, run on any of them.
  **Default**: _uvloop_, or _winloop_ on Windows.
- `--additional-mount` - Can be specified any number of times to mount additional applications in the server. Takes
  a value in the format `app=path=interface`, with the path being where the application is mounted. For more
  complicated routing, it is recommended to invoke Envoy [directly](#envoy) with a full config.

## Static files

pyvoy can serve static files from disk alongside your application, backed by the
[envoy-files](https://github.com/curioswitch/envoy-files) dynamic module. This can be useful for example to serve a
single-page app bundle along with an API in the same server. Using a static mount will be several times faster
than serving in Python with e.g., Starlette.

- `--static-mount` - Can be specified any number of times to serve a directory of static files. Takes a value in
  the format `prefix=root[=opt:val,opt:val,...]`, where `prefix` is the URL path prefix to mount at and `root` is the
  directory to serve (`~` is expanded). The `prefix` is stripped before resolving files under `root`, so
  `--static-mount /assets=./dist` serves `./dist/app.js` at `/assets/app.js`. Supported options:
    - `directory:index|listing|deny` - Behavior when a directory has no matching index file. **Default**: _deny_.
    - `index:a.html;b.html` - Files (`;`-separated) attempted in order for directory requests. **Default**: _index.html_.
    - `precompressed:br;gzip;zstd` - Precompressed variants (`;`-separated) served when available. **Default**: _br;gzip_.
    - `dotfiles:true|false` - Whether to serve path segments beginning with a dot. **Default**: _false_.

  For `cache_control`, `mime_overrides`, and other envoy-files knobs, use `PyvoyServer` directly with
  [`StaticMount`](./api.md#pyvoy.StaticMount), which also exposes an `options` dictionary as an escape hatch for any
  remaining envoy-files setting.

## Server

- `--address` - The address to listen on. `--address 0.0.0.0` would listen on all addresses, which is commonly
  needed in container deployments like k8s. **Default**: _127.0.0.1_.
- `--port` - The port to listen on. If `0`, an available port will be automatically used. **Default**: _8000_.
- `--uds` - The path of a Unix domain socket to listen on instead of `--address` and `--port`. Any existing file at
  the path is replaced, and the socket is created with permissions for any local user to connect. TLS can be enabled
  on the socket with `--tls-key` / `--tls-cert`, but `--tls-port` cannot be used and HTTP/3 is not enabled.
- `--tls-key` / `--tls-cert` - Paths to the TLS key and cert files to enable listening with TLS.
- `--tls-ca-cert` - Path to the TLS cert to verify client certificates with.
- `--tls-require-client-certificate` - Whether a valid TLS client certificate must be present to connect, for mTLS.
  Has no effect if `--tls-ca-cert` is not provided.
- `--tls-port` - Must be used with `--tls-key` / `--tls-cert`. If set, `--port` will listen with plaintext
  and this port will in addition listen with TLS.
- `--tls-disable-http3` - By default, if TLS is enabled, the port will also listen on UDP for HTTP/3 connections.
  Set to disable support for HTTP/3 connections.
- `--content-encodings` - A comma-separated list of content encodings, out of `gzip`, `br`, and `zstd`, to compress
  responses with, in order of preference, for example `zstd,br,gzip`. Responses that are already encoded, such as
  precompressed static files, are passed through untouched. **Default**: _unset_, meaning responses are not compressed.

  The client's `Accept-Encoding` header decides which of the offered encodings is used: the one the client gives
  the highest q-value wins, and `Accept-Encoding: *` selects the first encoding in the list. Unfortunately, due to
  an Envoy limitation, only the first entry in the list is a true server-side preference - it is chosen whenever
  the client accepts it at the same q-value as another offered encoding.

  When this is set, applications no longer receive the `Accept-Encoding` request header so compression is handled
  entirely in Envoy.
- `--forwarded-allow-ips` - A comma-separated list of IP addresses and CIDR ranges of reverse proxies, such as a load
  balancer, to trust with proxy headers like `X-Forwarded-For` or `X-Forwarded-Proto`. The value `*` trusts any peer.
  while an empty value trusts no peer. **Default**: _127.0.0.1,::1_.
- `--access-log` - Log each request, for example `127.0.0.1 - - [12/Nov/2026:08:42:34 +0000] "GET /hello HTTP/1.1" 200 13 "-" "curl/8.7.1"`.
  Logs are flushed every 100ms, which can be changed by passing Envoy's flag after `--`, for example
  `pyvoy --access-log myapp -- --file-flush-interval-msec 1000`.
- `--request-idle-timeout` - The positive number of seconds a request, including a WebSocket connection, may go without
  sending or receiving any data before it is closed. **Default**: _never closes idle requests_.

## HTTP Client

- `--upstream` - Defines an upstream that can be used with the pyvoy [HTTP Client](./http-client.md). Every upstream
  defines a name and its URL, for example `auth-service=http://auth.svc:8080`. To enable TLS, specify `https://`
  instead - the server's CA cert will be used to authenticate backends, and if TLS key / cert are provided, they
  will be sent for mTLS.

## WebSockets

- `--websockets` - Enables support for ASGI WebSockets over HTTP/1.1, HTTP/2, and HTTP/3. WebSocket connections are
  routed to application mounts by path like HTTP requests, and only applications using ASGI accept them, so at least
  one application must use ASGI. Not enabled by default.
- `--websockets-max-message-size` - Sets the non-negative maximum WebSocket message size in bytes. **Default**: _64 MiB_.
- `--websockets-compression` - Sets whether to enable WebSocket per-message deflate compression. **Default**: _enabled_.
- `--websockets-compression-no-context-takeover` - Forces WebSocket per-message deflate compression to reset its context after every message in both directions, regardless of client settings. This lowers the compression ratio for streams of similar messages. Not enabled by default.
- `--websockets-ping-interval` - Sets the positive number of seconds between pings sent to WebSocket clients, which must be less than `--request-idle-timeout`. **Default**: _no pings_.

## OpenTelemetry

- `--[no-]otel` - Whether to export Envoy's traces and metrics with OTLP as configured by the standard
  [OpenTelemetry environment variables](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/).
  **Default**: _enabled_.

Traces and metrics are each exported when their `OTEL_TRACES_EXPORTER` / `OTEL_METRICS_EXPORTER` variable includes
`otlp`, or when it is unset and an OTLP endpoint is set with `OTEL_EXPORTER_OTLP_ENDPOINT` or its signal-specific
variant. With nothing configured, nothing is exported.

When traces are exported, Envoy starts a server span for each request and applications receive its trace context in
the `traceparent` request header. Instrumentation such as `opentelemetry-instrumentation-asgi` then continues the
trace from Envoy's span without any extra configuration.

This also applies to tracing configured directly in a customized Envoy config, such as the `envoy.tracers.opentelemetry`
tracer in the HTTP connection manager. Envoy does not expose whether its span is sampled, so pyvoy assumes the
tracer's default sampling, following a sampled `traceparent` flag and otherwise sampling every request. If the tracer
configures a sampler, set the same sampler in the pyvoy filter config's `trace_sampler` field, which
`--print-envoy-config` shows with the `OTEL_*` variables set, for example `{"parent_based": true, "ratio": 100000}`
for `parentbased_traceidratio` with a ratio of 0.1.

Envoy's stats are exported as metrics with an `envoy.` prefix, for example `envoy.http.downstream_rq_total` and
`envoy.http.downstream_rq_time`, with Envoy's stat tags as attributes.

The following variables are recognized, with signal-specific variants such as `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`
where the specification defines them:

- `OTEL_SDK_DISABLED`, `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES`
- `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER` - `otlp`, `otlp_proto_grpc`, `otlp_proto_http`, or `none`
- `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_INSECURE`
- `OTEL_EXPORTER_OTLP_PROTOCOL` - `grpc` or `http/protobuf`. **Default**: _grpc_, matching the OpenTelemetry Python SDK
- `OTEL_EXPORTER_OTLP_CERTIFICATE`, `OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE`, `OTEL_EXPORTER_OTLP_CLIENT_KEY` - As with
  upstreams, an `https` endpoint's certificate is only verified when a CA certificate is set
- `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG` - `always_on`, `always_off`, `traceidratio`, and their `parentbased_`
  variants. **Default**: _parentbased_always_on_. Envoy traces are not exported with other samplers
- `OTEL_METRIC_EXPORT_INTERVAL` - Must be less than 300000 (5 minutes)
- `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE`
- `OTEL_EXPORTER_OTLP_TIMEOUT` - In seconds like the OpenTelemetry Python SDK, rather than the specification's
  milliseconds. **Default**: _10_

The variables are read when the Envoy config is generated, so a config printed with `--print-envoy-config` uses the
values at the time it was printed.

## Development

- `--reload` - Whether to automatically restart the server on code changes. Requires the `watchfiles` dev dependency to be installed.
- `--reload-dirs` - Directories to watch for code changes. **Default**: current directory
- `--reload-includes` - File patterns to include for reload. **Default**: `*.py`
- `--reload-excludes` - File patterns to exclude from reload. **Default**: `.*,*.py[cod],*.sw.*,~*`

## Envoy

pyvoy can be used by directly invoking Envoy with an appropriate YAML config. This can be useful for production
deployments by unlocking _all_ the features of Envoy itself. The pyvoy CLI captures common configuration options,
and more may be added with popular demand, but it is impossible to expose every single feature via a CLI option.

These flags cause the CLI to print output rather than start a server to help setup for running Envoy directly.

- `--print-envoy-config` - Prints the Envoy config YAML that would be used if actually starting the server.
- `--print-envoy-entrypoint` - Prints a shell script with environment variables included needed for setting up pyvoy.

You can see more details in [deployment](./deployment.md).
