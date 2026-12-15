# limit-rate

> A Go Echo service implementing and testing common rate-limiting algorithms: fixed window, sliding window, leaky bucket, token bucket and sliding log.

[![Go](https://img.shields.io/badge/Go-1.24.5-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Echo](https://img.shields.io/badge/Echo-v3-00ADD8?style=flat-square)](https://github.com/labstack/echo)
[![Wire](https://img.shields.io/badge/DI-Google_Wire-00ADD8?style=flat-square)](https://github.com/google/wire)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/limit-rate?style=flat-square&logo=github)](https://github.com/Rson9/limit-rate/commits/main)
[![Stars](https://img.shields.io/github/stars/Rson9/limit-rate?style=flat-square&logo=github)](https://github.com/Rson9/limit-rate/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/limit-rate?style=flat-square&logo=github)](https://github.com/Rson9/limit-rate/forks)

**English** | [简体中文](README.zh_CN.md)

## Overview

The project wraps common rate-limiting algorithms behind a unified interface and exposes an HTTP test endpoint through Echo middleware. Change `strategy` in `configs/config.yaml` to compare algorithm behavior.

## Features

- **Five algorithms**: fixed window, sliding window, leaky bucket, token bucket and sliding log.
- **Unified interface**: all algorithms implement `Limter.Check() bool` and are interchangeable.
- **Middleware integration**: returns `429 Too Many Requests` through Echo middleware.
- **Config-driven switching**: choose strategy and parameters in YAML.
- **Dependency injection**: Google Wire assembles limiter dependencies.

## Algorithms

| Config value | Algorithm | Implementation | Main parameters |
| --- | --- | --- | --- |
| `fixed` | Fixed window | `internal/limiter/fixed_window.go` | `limit`, `interval` |
| `sliding` | Sliding window | `internal/limiter/sliding_window.go` | `limit`, `interval` |
| `leaky` | Leaky bucket | `internal/limiter/leaky_bucket.go` | `limit`, `rate` |
| `token` | Token bucket | `internal/limiter/token_bucket.go` | `limit`, `rate` |
| `log` | Sliding log | `internal/limiter/sliding_log.go` | `limit`, `interval` |

## Tech Stack

- Go 1.24.5
- [Echo v3](https://github.com/labstack/echo)
- [Viper](https://github.com/spf13/viper)
- [Google Wire](https://github.com/google/wire)

## Requirements

- Go 1.24.5 or later

## Quick Start

1. Prepare the configuration file:

```bash
cp configs/config.yaml.example configs/config.yaml
```

2. Start the service:

```bash
make main
# equivalent to: go run ./cmd
```

3. Call the test endpoint:

```bash
curl http://127.0.0.1:1323/hello
```

The service listens on `:1323` and rate-limits `/hello`; rejected requests return:

```text
429 rate limit exceeded
```

## Configuration

`configs/config.yaml`:

```yaml
limiter:
  strategy: token      # fixed / sliding / leaky / token / log
  limit: 10            # total limit (bucket capacity for token/leaky)
  interval: 1s         # time window (fixed window, sliding window, sliding log)
  rate: 1              # refill/leak rate per second (token bucket, leaky bucket)
```

| Field | Description |
| --- | --- |
| `strategy` | Rate-limit strategy: `fixed`, `sliding`, `leaky`, `token`, `log` |
| `limit` | Requests allowed per window, or bucket capacity |
| `interval` | Time window length, defaults to `1s` |
| `rate` | Token refill or leak rate per second |

## Project Structure

```text
cmd/                         Service entry point
configs/config.yaml.example  Example configuration
internal/
  config/                    Configuration loading
  di/                        Wire dependency injection
  limiter/                   Five rate-limit algorithms and tests
  middleware/                Echo rate-limit middleware
```

## Development

```bash
go test ./...    # run tests
go vet ./...     # static checks
```

## Notes

> [!NOTE]
> Limiter state is kept in process memory and only suits single-instance scenarios; counters reset on restart.

## License

Licensed under the [MIT License](LICENSE).
