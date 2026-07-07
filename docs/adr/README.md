# ADR 索引

`adr/` 用来记录 AutoReplyOps 的关键架构决策，解释为什么这样设计，而不是只记录最后结论。

## 目录规则

- 文件名格式：`ADR-XXXX-topic.md`
- 编号一旦分配，不重复使用
- `Accepted` 后仍可被后续 ADR `Superseded`

## 当前 ADR

| ADR | 状态 | 说明 |
|------|------|------|
| [ADR-0001-documentation-information-architecture.md](./ADR-0001-documentation-information-architecture.md) | Accepted | 文档库为何采用 `architecture + specs + adr + releases` |
| [ADR-0002-document-versioning-policy.md](./ADR-0002-document-versioning-policy.md) | Accepted | 为何主文档持续维护、快照只在里程碑生成 |
