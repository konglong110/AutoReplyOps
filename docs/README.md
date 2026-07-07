# docs/ 文档库

`docs/` 是 AutoReplyOps 的正式设计文档库，用来承载当前生效的架构设计、专题规范、架构决策记录和里程碑快照。

这里不存放临时笔记、学习过程记录或业务运营手册。  
当前生效内容只维护在 `architecture/` 与 `specs/`；`releases/` 只用于回溯历史版本。

## 文档分层

```text
docs/
├── README.md          # 文档总入口
├── architecture/      # 当前生效的主设计文档
├── specs/             # 专题规范与接口约定
├── adr/               # 架构决策记录
└── releases/          # 历史快照与里程碑版本
```

| 目录 | 角色 | 使用方式 |
|------|------|------|
| `architecture/` | 当前架构真相 | 持续维护，优先阅读 |
| `specs/` | 实现依赖的专题规范 | 逐步补齐，作为实现约束 |
| `adr/` | 关键决策记录 | 解释为什么这么设计 |
| `releases/` | 历史快照 | 只读，不作为日常编辑入口 |

## 推荐阅读路径

1. [architecture/overview.md](./architecture/overview.md)
2. [architecture/system-flow.md](./architecture/system-flow.md)
3. [architecture/system-architecture.md](./architecture/system-architecture.md)
4. [architecture/data-architecture.md](./architecture/data-architecture.md)
5. `specs/` 下对应专题规范
6. `adr/` 下相关决策记录
7. `releases/` 下历史快照

## 当前主文档索引

| 文档 | 说明 |
|------|------|
| [architecture/overview.md](./architecture/overview.md) | 项目定位、目标和当前阶段 |
| [architecture/system-flow.md](./architecture/system-flow.md) | 处理主链路与人工审核位置 |
| [architecture/system-architecture.md](./architecture/system-architecture.md) | 模块职责、代码分层与协作边界 |
| [architecture/data-architecture.md](./architecture/data-architecture.md) | `data/` 分层、治理与模块读写映射 |

## 规范索引

| 文档 | 状态 | 说明 |
|------|------|------|
| [specs/structured-output-schema.md](./specs/structured-output-schema.md) | Draft | 统一结构化输出字段与约束 |
| [specs/workflow-dsl.md](./specs/workflow-dsl.md) | Draft | 工作流定义方式与编排表达 |
| [specs/rule-schema.md](./specs/rule-schema.md) | Draft | 规则配置结构与执行语义 |
| [specs/tool-registry.md](./specs/tool-registry.md) | Draft | Tool 注册描述与调用边界 |
| [specs/llm-adapter-contract.md](./specs/llm-adapter-contract.md) | Draft | 模型适配层的统一接口约定 |

## ADR 索引

更多说明见 [adr/README.md](./adr/README.md)。

| ADR | 状态 | 说明 |
|------|------|------|
| [ADR-0001-documentation-information-architecture.md](./adr/ADR-0001-documentation-information-architecture.md) | Accepted | 为什么采用 `architecture + specs + adr + releases` |
| [ADR-0002-document-versioning-policy.md](./adr/ADR-0002-document-versioning-policy.md) | Accepted | 为什么主文档持续维护、快照只在里程碑生成 |

## 快照索引

| 快照 | 说明 |
|------|------|
| [releases/architecture-baseline-v0.1.md](./releases/architecture-baseline-v0.1.md) | 早期基线版本快照 |
| [releases/architecture-baseline-v0.2.md](./releases/architecture-baseline-v0.2.md) | 补充 `data/` 分层后的里程碑快照 |

## 维护规则

1. `docs/` 根目录只保留 `README.md` 和子目录，不再平铺版本主文档。
2. 当前生效内容只维护在 `architecture/` 和 `specs/`。
3. 版本号只允许出现在 `releases/` 快照文件中。
4. 新增设计优先更新主文档，不新增根目录 `V0.x` 文件。
5. 文件名统一使用英文 `kebab-case`，正文保持中文。
6. `architecture/` 和 `specs/` 文档统一包含以下头部字段：
   - `Status`
   - `Purpose`
   - `Source of Truth`
   - `Related Docs`
7. `adr/` 文档统一包含以下章节：
   - `Context`
   - `Decision`
   - `Consequences`
   - `Alternatives Considered`

## 与仓库其他文档的关系

- [data/README.md](../data/README.md)：运行时目录与资产落盘说明
- [architecture/data-architecture.md](./architecture/data-architecture.md)：面向架构层的数据分层设计

两者互相引用，但职责不同，不合并。
