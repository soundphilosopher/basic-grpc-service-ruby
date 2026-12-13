# 🚀 Basic gRPC Service in Ruby

> A TLS-secured gRPC service written in Ruby with CloudEvents payloads, health checks and the reflection API! 💎

[![Ruby](https://img.shields.io/badge/ruby-4.0-red.svg)](https://www.ruby-lang.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![gRPC](https://img.shields.io/badge/gRPC-1.86.0-blue.svg)](https://grpc.io/)
[![Buf](https://img.shields.io/badge/Buf-1.76.0-orange.svg)](https://buf.build/)
[![mise](https://img.shields.io/badge/mise-ready-purple.svg)](https://mise.jdx.dev/)
[![TLS](https://img.shields.io/badge/TLS-Secured-brightgreen.svg)](https://github.com/FiloSottile/mkcert)

## 🎯 What's This All About?

This is a **learning project** that shows how the pieces of a modern gRPC service fit together in Ruby:

- 🔐 **TLS encryption** with locally trusted certificates via `mkcert`
- 🔀 **All three RPC styles**: unary, server streaming and bidirectional streaming
- 🌩️ **CloudEvents** envelopes around response payloads (`google.protobuf.Any`)
- 🔍 **gRPC reflection**, so `grpcurl` works without proto files
- 🏥 **Health checking** following the standard `grpc.health.v1` protocol
- 📦 **Buf CLI** for linting, formatting, breaking-change checks and code generation
- 🧰 **mise** for the whole toolchain and every task: setup, run, test and docs

## 🚀 Quick Start

### Prerequisites

The only thing you need to install yourself is **[mise](https://mise.jdx.dev/getting-started.html)**. It installs everything else, with the versions pinned in [`mise.toml`](./mise.toml):

| Tool | Version | Used for |
|------|---------|----------|
| 💎 Ruby | 4.0.10 | running the server |
| 🔧 buf | 1.76.0 | proto lint / format / generate |
| 🌐 grpcurl | 1.9.4 | calling the service from the shell |
| 🛡️ mkcert | 1.4.4 | local TLS certificates |
| 📚 mkdocs (+ Material) | 1.6.1 | documentation site |

### Installation

```bash
git clone https://github.com/soundphilosopher/basic-grpc-service-ruby.git
cd basic-grpc-service-ruby

mise trust          # allow mise to use this project's mise.toml
mise install        # install the toolchain
mise run setup      # bundle install + mkcert certificates (first run asks for sudo to trust the CA)
```

### Run it

```bash
mise run server     # BasicService (TLS) listening on 127.0.0.1:50443 ...
```

In a second terminal:

```bash
mise run call:hello Ruby
```

Stop the server with `Ctrl+C`; it shuts down cleanly.

## 🧰 Tasks

`mise tasks` lists everything. Here are the important ones:

| Task | What it does |
|------|--------------|
| `mise run setup` | install gems and create certs (skips certs that already exist) |
| `mise run server` | start the server (alias: `mise run run`) |
| `mise run test` | buf lint + standardrb + end-to-end test |
| `mise run test:e2e` | e2e only: starts its own server, waits until it is healthy, calls every RPC, stops it |
| `mise run lint` / `mise run fmt` | check / auto-fix Ruby and proto style |
| `mise run proto:generate` | regenerate `sdk/` from `proto/` |
| `mise run proto:breaking` | check for breaking changes against `main` |
| `mise run certs:renew` | recreate the TLS certificates |
| `mise run bundle:update` | update all gems |
| `mise run docs:serve` / `docs:build` | MkDocs site with live reload / static build into `site/` |

Host and port come from `GRPC_HOST` / `GRPC_PORT` in the `[env]` section of `mise.toml` (default `127.0.0.1:50443`).

## 📡 The Service

`basic.v1.BasicService` has three RPCs, each showing a different streaming style:

| RPC | Style | Behaviour |
|-----|-------|-----------|
| `Hello` | unary | returns a greeting wrapped in a CloudEvent |
| `Talk` | bidirectional stream | chat with an [ELIZA](https://en.wikipedia.org/wiki/ELIZA)-style bot; say `bye` to end |
| `Background` | server stream | fans out N fake workers and streams a progress snapshot (`STATE_PROCESS`) after each one finishes, then a final `STATE_COMPLETE` |

Alongside it the server registers `grpc.health.v1.Health` and the reflection services (`grpc.reflection.v1` and `v1alpha`).

### Calling it with grpcurl

Each RPC has a ready-made task. They verify TLS against the mkcert root CA, so no `-insecure` is needed:

```bash
mise run call:list                  # services via reflection
mise run call:describe              # describe basic.v1.BasicService (or any symbol)
mise run call:health                # → SERVING
mise run call:hello World           # unary
mise run call:talk                  # bidi stream with a short scripted conversation
mise run call:background 5          # server stream with 5 workers
```

To call it by hand, this is what the tasks run:

```bash
CA="$(mkcert -CAROOT)/rootCA.pem"

grpcurl -cacert "$CA" 127.0.0.1:50443 list

grpcurl -cacert "$CA" -d '{"message":"World"}' \
  127.0.0.1:50443 basic.v1.BasicService/Hello

grpcurl -cacert "$CA" -d @ 127.0.0.1:50443 basic.v1.BasicService/Talk <<'EOF'
{"message":"Hello"}
{"message":"I need more coffee"}
{"message":"bye"}
EOF

grpcurl -cacert "$CA" -d '{"processes":3}' \
  127.0.0.1:50443 basic.v1.BasicService/Background

grpcurl -cacert "$CA" -d '{"service":"basic.v1.BasicService"}' \
  127.0.0.1:50443 grpc.health.v1.Health/Check
```

## 📁 Project Structure

```
basic-grpc-service-ruby/
├── 📋 proto/                     # Protocol Buffer definitions
│   ├── basic/v1/                 # BasicService (the RPCs)
│   ├── basic/service/v1/         # request/response messages
│   └── io/cloudevents/v1/        # CloudEvents schema
├── 🔧 sdk/                       # generated Ruby code (buf) - don't edit by hand
├── 📚 lib/
│   ├── service.rb                # BasicService implementation
│   ├── health.rb                 # gRPC health service
│   └── utils.rb                  # CloudEvent builders + the Talk bot
├── 🛡️ certs/                     # mkcert certificates (git-ignored)
├── 📖 docs/ + mkdocs.yml         # documentation site
├── 🚀 server.rb                  # server entry point
├── 🧰 mise.toml                  # toolchain + tasks
├── ⚙️ buf.yaml / buf.gen.yaml    # buf module + code generation config
├── 💅 .standard.yml              # Ruby style config (ignores sdk/)
└── 💎 Gemfile / basic-grpc-service.gemspec
```

## 🛠️ Development

### Changing the protos

1. Edit the files under `proto/`.
2. `mise run proto:format && mise run proto:lint`
3. `mise run proto:breaking` to see whether you broke wire/JSON compatibility.
4. `mise run proto:generate` regenerates `sdk/` with the remote buf plugins `grpc/ruby` and `protocolbuffers/ruby`.
5. `mise run test` 🎉

> 💡 The generated Ruby lives under the `ruby_package` namespaces, e.g. `Basic::Service::V1::Proto::HelloResponse` and `Basic::V1::Proto::BasicService`.

### Code style

Ruby follows [Standard](https://github.com/standardrb/standard), protos follow buf's `STANDARD` lint rules. `mise run fmt` fixes most issues automatically.

## 🔐 TLS

The server always runs with TLS and loads `certs/local.crt` and `certs/local.key`. `mise run setup` creates them with mkcert for `localhost`, `127.0.0.1` and `::1`, and installs the mkcert root CA into your trust store.

For production, replace the local certificates with proper CA-signed ones.

## 🌩️ CloudEvents

`Hello` and `Background` responses wrap their payload in a [CloudEvent](https://cloudevents.io/) (`io.cloudevents.v1.CloudEvent`) using the official protobuf format: `id`, `source`, `spec_version`, `type`, optional attributes such as `time`, and the actual event message packed into `proto_data` as a `google.protobuf.Any`.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run `mise run fmt && mise run test`
5. Commit and push your branch
6. Open a Pull Request

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

## 🙏 Acknowledgments

- [gRPC](https://grpc.io/) for the RPC framework
- [buf.build](https://buf.build/) for Protocol Buffer tooling
- [grpcurl](https://github.com/fullstorydev/grpcurl) for curl-like gRPC calls
- [mkcert](https://github.com/FiloSottile/mkcert) for easy local TLS
- [CloudEvents](https://cloudevents.io/) for event standardization
- [mise](https://mise.jdx.dev/) for taming the toolchain
- [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) for the docs

---

**Made with ❤️ and a healthy dose of 💎**

*Happy gRPC-ing! 🎉*
