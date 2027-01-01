# go-anyway

Go 应用框架，按能力拆分为独立仓库发布（Go modules，当前 v1.0.0）。

## 模块索引

### 核心与配置
- [framework-core](https://github.com/go-anyway/framework-core) — 框架核心
- [framework-bootstrap](https://github.com/go-anyway/framework-bootstrap) — 启动引导
- [framework-config](https://github.com/go-anyway/framework-config) — 配置
- [framework-configcenter](https://github.com/go-anyway/framework-configcenter) — 配置中心
- [framework-hotreload](https://github.com/go-anyway/framework-hotreload) — 热重载

### 网关与通信
- [framework-gateway](https://github.com/go-anyway/framework-gateway) — 网关
- [framework-auth](https://github.com/go-anyway/framework-auth) — 认证
- [framework-interceptor](https://github.com/go-anyway/framework-interceptor) — 拦截器
- [framework-ratelimit](https://github.com/go-anyway/framework-ratelimit) — 限流
- [framework-circuitbreaker](https://github.com/go-anyway/framework-circuitbreaker) — 熔断
- [framework-websocket](https://github.com/go-anyway/framework-websocket) — WebSocket

### 数据与存储
- [framework-db](https://github.com/go-anyway/framework-db) — 数据库
- [framework-cache](https://github.com/go-anyway/framework-cache) — 缓存
- [framework-lock](https://github.com/go-anyway/framework-lock) — 分布式锁
- [framework-mongodb](https://github.com/go-anyway/framework-mongodb) — MongoDB
- [framework-clickhouse](https://github.com/go-anyway/framework-clickhouse) — ClickHouse
- [framework-elasticsearch](https://github.com/go-anyway/framework-elasticsearch) — Elasticsearch
- [framework-oss](https://github.com/go-anyway/framework-oss) — 对象存储
- [framework-gormgen](https://github.com/go-anyway/framework-gormgen) — GORM 代码生成

### 调度
- [framework-cron](https://github.com/go-anyway/framework-cron) — 定时任务
- [framework-xxljob](https://github.com/go-anyway/framework-xxljob) — XXL-Job
- [framework-messagequeue](https://github.com/go-anyway/framework-messagequeue) — 消息队列

### 可观测与通用
- [framework-log](https://github.com/go-anyway/framework-log) — 日志
- [framework-trace](https://github.com/go-anyway/framework-trace) — 链路追踪
- [framework-metrics](https://github.com/go-anyway/framework-metrics) — 指标
- [framework-errors](https://github.com/go-anyway/framework-errors) — 错误处理
- [framework-email](https://github.com/go-anyway/framework-email) — 邮件
- [framework-version](https://github.com/go-anyway/framework-version) — 版本

## 使用

```bash
go get github.com/go-anyway/framework-core@v1.0.0
```

各模块独立发布（v1.0.0，2026-01-12），具体用法见各模块仓库的 README。
