# limit-rate

> 基于 Go Echo 的限流算法实现与测试服务，支持固定窗口、滑动窗口、漏桶、令牌桶和滑动日志五种策略。

[![Go](https://img.shields.io/badge/Go-1.24.5-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Echo](https://img.shields.io/badge/Echo-v3-00ADD8?style=flat-square)](https://github.com/labstack/echo)
[![Wire](https://img.shields.io/badge/DI-Google_Wire-00ADD8?style=flat-square)](https://github.com/google/wire)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/limit-rate?style=flat-square&logo=github)](https://github.com/Rson9/limit-rate/commits/main)
[![Stars](https://img.shields.io/github/stars/Rson9/limit-rate?style=flat-square&logo=github)](https://github.com/Rson9/limit-rate/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/limit-rate?style=flat-square&logo=github)](https://github.com/Rson9/limit-rate/forks)

**简体中文** | [English](README.md)

## 概述

项目以统一接口封装常见限流算法，并通过 Echo 中间件提供 HTTP 测试入口。修改 `configs/config.yaml` 中的 `strategy` 即可切换算法，便于对比不同限流策略的行为。

## 功能特性

- **五种限流算法**：固定窗口、滑动窗口、漏桶、令牌桶、滑动日志。
- **统一接口**：所有算法实现 `Limter.Check() bool`，可替换接入。
- **中间件集成**：通过 Echo 中间件对请求返回 `429 Too Many Requests`。
- **配置化切换**：YAML 配置选择策略与参数。
- **依赖注入**：使用 Google Wire 组装限流器依赖。

## 限流算法

| 配置值 | 算法 | 实现文件 | 主要参数 |
| --- | --- | --- | --- |
| `fixed` | 固定窗口 | `internal/limiter/fixed_window.go` | `limit`、`interval` |
| `sliding` | 滑动窗口 | `internal/limiter/sliding_window.go` | `limit`、`interval` |
| `leaky` | 漏桶 | `internal/limiter/leaky_bucket.go` | `limit`、`rate` |
| `token` | 令牌桶 | `internal/limiter/token_bucket.go` | `limit`、`rate` |
| `log` | 滑动日志 | `internal/limiter/sliding_log.go` | `limit`、`interval` |

## 技术栈

- Go 1.24.5
- [Echo v3](https://github.com/labstack/echo)
- [Viper](https://github.com/spf13/viper)
- [Google Wire](https://github.com/google/wire)

## 环境要求

- Go 1.24.5 或更高版本

## 快速开始

1. 准备配置文件：

```bash
cp configs/config.yaml.example configs/config.yaml
```

2. 启动服务：

```bash
make main
# 等价于：go run ./cmd
```

3. 访问测试接口：

```bash
curl http://127.0.0.1:1323/hello
```

服务监听 `:1323`，对 `/hello` 施加限流；超过限制时返回：

```text
429 rate limit exceeded
```

## 配置

`configs/config.yaml`：

```yaml
limiter:
  strategy: token      # fixed / sliding / leaky / token / log
  limit: 10            # 总限制量（令牌桶/漏桶为容量）
  interval: 1s         # 时间窗口（固定窗口、滑动窗口、滑动日志）
  rate: 1              # 每秒补充/漏出速率（令牌桶、漏桶）
```

| 字段 | 说明 |
| --- | --- |
| `strategy` | 限流策略，支持 `fixed`、`sliding`、`leaky`、`token`、`log` |
| `limit` | 窗口内允许请求数，或桶容量 |
| `interval` | 时间窗口长度，未设置时默认 `1s` |
| `rate` | 令牌生成速率或漏水速率（每秒） |

## 项目结构

```text
cmd/                       服务入口
configs/config.yaml.example 配置示例
internal/
  config/                  配置加载
  di/                      Wire 依赖注入
  limiter/                 五种限流算法及测试
  middleware/              Echo 限流中间件
```

## 开发

```bash
go test ./...    # 运行测试
go vet ./...     # 静态检查
```

## 说明

> [!NOTE]
> 当前限流器状态保存在进程内存中，仅适用于单实例场景；重启后计数会重置。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
