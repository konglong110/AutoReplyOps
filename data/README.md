# data/ 目录说明

`data/` 是本项目的数据资产层，不直接承载业务代码，而是承载工作流运行所需的输入、知识、配置、参考数据和运行产物。

## 顶层分层

```text
data/
├── configs/    # 配置驱动层：规则、工作流、意图、评分、Tool、LLM 等配置
├── inputs/     # 渠道输入层：原始邮件、解析结果、结构化输入
├── knowledge/  # 知识层：RAG 资料、客服 playbook、回复模板
├── reference/  # 参考数据层：CRM/订单/订阅/客户历史/分类法快照
└── runtime/    # 运行时产物：评分结果、决策结果、命令执行、草稿、审计
```

## 当前约定

1. `inputs/*/raw/` 只放原始输入，默认不可覆盖。
2. `knowledge/playbooks/` 放人工维护的源资料。
3. `knowledge/reply_templates/` 放可被系统直接读取的编译后模板，不直接把 Excel 当运行时查询源。
4. `reference/` 放外部系统同步过来的快照数据，不放人工编辑的业务规则。
5. `runtime/` 放流程运行生成的中间结果和最终结果，可按日期或批次继续细分。

## 已落地的客服 playbook 资产

```text
knowledge/playbooks/customer_service/
├── source/ResponsePlaybook.xlsx
└── examples/raw_screenshots/
```

- `ResponsePlaybook.xlsx`：当前客服回复策略的人工维护源文件。
- `raw_screenshots/`：与 playbook 对应的案例截图样本，用于人工校验、规则沉淀和模板抽取。

后续建议增加一个标准化脚本，将 `source/` 下的 Excel 抽取为 `knowledge/reply_templates/customer_service/compiled/` 中的 YAML 或 JSON 文件，再由 Prompt Engine / Workflow Engine 直接消费。
