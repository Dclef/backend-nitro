# backend-nitro

[English](./README.md)

`backend-nitro` 是一个通用的 Codex skill，用于构建和维护基于 Nitro/h3 的 REST 优先后端。

它适合处理这类任务：

- 实现或重构路由处理器
- 设计 service 层和数据访问层结构
- 分离 API 响应模型与存储模型
- 添加 middleware、plugin、scheduler 或后台任务
- 优化查询性能、缓存、鉴权、日志或限流

## 文件结构

- `SKILL.md`：skill 的触发描述与工作指引
- `agents/openai.yaml`：界面展示元数据与默认 prompt
- `references/architecture-patterns.md`：可复用的后端架构参考

## 设计目标

- 保持路由层简洁
- 将业务逻辑放在 service 层
- 避免在 HTTP 层混入持久化细节
- 保持 API 契约稳定
- 优先选择清晰、可维护的实现，而不是过度抽象

## 调用示例

```text
Use $backend-nitro to add a paginated Nitro endpoint with service-layer mapping, Redis caching, and consistent error handling.
```
