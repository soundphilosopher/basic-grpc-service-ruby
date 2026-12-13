# Basic gRPC Service (Ruby)

A TLS-secured gRPC service in Ruby with CloudEvents payloads, health checks and reflection.

## Quick start

```bash
mise install        # ruby, buf, grpcurl, mkcert, mkdocs
mise run setup      # bundle install + mkcert certificates
mise run server     # listen on 127.0.0.1:50443 (TLS)
```

## Try the RPCs

| Task                          | RPC                                     | Kind          |
|-------------------------------|-----------------------------------------|---------------|
| `mise run call:hello [name]`  | `basic.v1.BasicService/Hello`           | unary         |
| `mise run call:talk`          | `basic.v1.BasicService/Talk`            | bidi stream   |
| `mise run call:background [n]`| `basic.v1.BasicService/Background`      | server stream |
| `mise run call:health`        | `grpc.health.v1.Health/Check`           | unary         |
| `mise run call:list`          | reflection                              | –             |

## Test

```bash
mise run test       # buf lint + standardrb + e2e (spins up its own server)
```
