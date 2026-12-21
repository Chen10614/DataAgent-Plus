# DataAgent-Plus｜自然语言数据分析助手

用户用中文提出业务问题，系统检索指标定义和表结构，生成查询计划，执行 SQL，并按需用 Python 做统计分析，输出图表和报告。用户可以在执行前审核计划，也可以在对话中继续追问。

**我的改进集中在三个问题：模型生成的 SQL 能否执行、不同请求的结果会不会串用、怎样验证查询结果是否正确。** 我为此增加了只读校验、隔离了独立问数请求，并分别建立了 SQL 执行评测和检索评测。

| SQL 结果匹配 | SQL 可执行 | 单题平均耗时 | 单题 P95 耗时 |
| :---: | :---: | :---: | :---: |
| **30 / 30** | **30 / 30** | **14.33 秒** | **19.18 秒** |

以上为 2026-12-04 在 `product_db` 六张示例表上的单轮复测结果，仅衡量该题集上的 SQL 查询，不含 Python 分析和报告生成。

[个人改进](#个人改进) · [故障复盘](#故障复盘) · [评测结果](#评测结果) · [系统设计](#系统设计) · [运行与验证](#运行与验证)

## 个人改进

| 问题 | 我的改动 | 代码入口 |
|---|---|---|
| 模型生成的 SQL 可能超出只读查询范围 | 在工作流执行前增加只读校验。用 JSqlParser 检查语句数量和类型，解析失败时执行补充检查；将拒绝原因交给已有的 SQL 重试流程。 | [校验器](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/util/SqlSafetyValidator.java) · [执行节点](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/workflow/node/SqlExecuteNode.java) |
| 独立查询提前结束时可能读到上一题的 SQL | 将独立的自然语言转 SQL（NL2SQL）请求与多轮对话分开编译。独立请求不恢复历史检查点，每次分配唯一的线程标识，保留对话流程的人工审核能力。 | [图服务](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/service/graph/GraphServiceImpl.java) · [回归测试](data-agent-management/src/test/java/com/alibaba/cloud/ai/dataagent/service/graph/GraphServiceImplTest.java) |
| SQL 能运行，却不一定回答了问题 | 构建 30 题回归集，在同一数据源执行参考 SQL 和生成 SQL，分别记录生成、执行、结果匹配和耗时；补齐空结果的列数校验。 | [SQL 评测](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/service/evaluation/EvaluationService.java) · [比较器测试](data-agent-management/src/test/java/com/alibaba/cloud/ai/dataagent/service/evaluation/EvaluationServiceTest.java) |
| 最终答案出错时，难以区分检索遗漏与生成错误 | 增加表和知识片段的独立评测，记录每题的候选项、命中项、遗漏项和失败原因。默认配置启用 Elasticsearch 混合检索，H2 开发配置保留内存向量库。 | [检索评测](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/service/evaluation/RetrievalEvaluationService.java) · [检索配置](data-agent-management/src/main/resources/application.yml) |

## 故障复盘

### 第 11 题为什么返回了第 10 题的 SQL？

首轮评测中，`e11` 触发了日期口径澄清，工作流在生成 SQL 前结束，评测报告却仍记录了一条可执行的 SQL。对照前一题发现，它与 `e10` 的输出完全相同。

两次调用共用了默认线程标识。工作流从检查点恢复了上一题的状态，而本题提前结束，没有覆盖旧的 SQL 输出。**如果只统计执行是否成功，这次没有生成 SQL 的请求也会被算作成功。**

我将独立请求的状态与多轮对话隔离，并把问题中的日期口径明确为下单日期。下面是复测时的实际案例。

> 已完成的订单中，按下单日期（order_date）统计每天的销售额（订单总金额之和）。只返回下单日期和销售额两列，不限定统计时间范围。

```sql
SELECT DATE(`order_date`) AS `order_date`, SUM(`total_amount`) AS `total_sales`
FROM `orders`
WHERE `status` = 'completed'
GROUP BY DATE(`order_date`)
ORDER BY `order_date`;
```

复测返回 **5 行、2 列**，与参考查询的结果匹配。另一个案例 `e15` 则暴露了比较器的问题：两条查询都返回零行，但列数不同。现在即使结果为空，也要先检查列数。

## 评测结果

### SQL 执行评测

[SQL 题集](data-agent-management/src/main/resources/evaluation/golden-set-product-db.json) 包含 11 道简单题、15 道中等题和 4 道困难题，覆盖聚合、过滤、分组、排序和多表关联。聊天模型为 `deepseek-v4.1-flash`，温度为 `0`；向量模型为 `text-embedding-v3`，维度为 `1024`。

| 轮次 | 可执行 | 执行结果匹配率（EX） | 如何解读 |
|---|---:|---:|---|
| 首轮原始记录 | 30/30 | 25/30（83.33%） | 审计发现跨题状态残留、空结果误判和中文数据乱码，不能作为模型能力基线。 |
| 修复后复测 | 30/30 | 30/30（100%） | 整轮耗时约 7 分 10 秒；另行复核 7 道重点题，结果均匹配。 |

**匹配规则。** 比较器按列位置取值，保留重复行，忽略行顺序和列别名，并将 `3088.00` 与 `3088` 视为同一数值。因此，结果匹配不保证排序正确，也不能证明两条 SQL 在其他数据上等价。

**为什么不计算提升幅度？** 两轮之间同时修复了状态隔离、比较器和示例库编码，澄清了 6 道题的输出列或日期口径，并重建了索引。参考 SQL 未变，但实验条件已经改变。部分生成 SQL 还附加了日期过滤，只是恰好没有排除样本行。

### 表召回评测

这项评测单独调用检索服务，不经过问题改写或 SQL 生成。[表级标注](data-agent-management/src/main/resources/evaluation/schema-retrieval-product-db.json) 由参考 SQL 和表结构整理，尚未经独立业务验收。每题的 Recall@K 是前 K 个候选中命中的相关表数除以该题的相关表总数，下表对 30 题取平均。

| 轮次 | Recall@1 | Recall@3 | Recall@5 | Recall@10 | 不同排序数 |
|---|---:|---:|---:|---:|---:|
| 首轮 | 39.83% | 72.72% | 93.50% | 100% | 1 |
| 重建索引后 |71.5% | 97.83% | 100% | 100% | 1 |


**最有价值的发现是：每轮 30 个不同问题都得到同一种表排序。** 当前表检索按数据源等元数据过滤后截取前 K 项，没有用问题文本对表做相关性排序。示例库只有 6 张表，取前 10 项就能覆盖全库，因此 Recall@10 满分不能说明系统选对了表。

这也解释了为什么 SQL 评测可以全匹配，而表检索仍有改进空间。知识检索配置中的关键词与向量融合是另一条路径，本次没有测量知识片段召回率，也没有比较混合检索与纯向量检索。

## 系统设计

**技术栈**：Java 17、Spring Boot、Spring WebFlux、Spring AI、Spring AI Alibaba Graph、MyBatis、MySQL、Elasticsearch、Python、Vue 3、ECharts。

```mermaid
flowchart LR
    A[用户提问] --> B[意图识别与知识检索]
    B --> C[表结构与关联关系]
    C --> D[生成计划]
    D --> E{计划校验与调度}
    E -->|需要复核| F[人工审核]
    F -->|修改计划| D
    F -->|通过| E
    E --> G[生成 SQL 与语义校验]
    G --> H[只读校验与执行]
    H -->|失败反馈| G
    H -->|查询结果| E
    E --> I[按需执行 Python 分析]
    I --> E
    E --> J[图表与报告]
```

[工作流配置](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/config/DataAgentConfiguration.java) 注册了 16 个节点和 11 组条件路由。模型可以规划 SQL、Python 分析和报告步骤，程序负责校验参数、选择分支和限制重试。上图只展示主要执行路径。

网页通过服务端事件流（SSE）接收分析进度。[MCP 工具服务](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/service/mcp/McpServerService.java) 则向外部客户端提供智能体列表查询和自然语言转 SQL 两个工具；后者只返回 SQL，不执行查询。

## 运行与验证

[快速开始](docs/QUICK_START.md) · [架构说明](docs/ARCHITECTURE.md) · [知识配置](docs/KNOWLEDGE_USAGE.md) · [评测接口源码](data-agent-management/src/main/java/com/alibaba/cloud/ai/dataagent/controller/EvaluationController.java)

从仓库根目录启动 H2 开发模式，无需单独启动 MySQL 和 Elasticsearch。首次使用仍需配置聊天模型、向量模型和分析数据源。

```bash
# 终端一：后端
./mvnw -pl data-agent-management spring-boot:run -Dspring-boot.run.profiles=h2
```

```bash
# 终端二：前端
cd data-agent-frontend
npm install
npm run dev
```

评测使用独立的 `product_db` 示例库。先导入[表结构](data-agent-management/src/main/resources/sql/product_schema.sql)和[示例数据](data-agent-management/src/main/resources/sql/product_data.sql)，将数据源绑定到智能体并初始化表结构索引。下面的 `2` 是示例智能体 ID，需替换为实际值。

> SQL 评测会调用真实模型并直接执行参考 SQL 和生成 SQL，不经过工作流的只读校验。请使用隔离的测试库和只读账号。H2 开发模式不等同于上述 Elasticsearch 评测环境。

```bash
# 先验证一道 SQL 题；去掉 limit 参数可运行全部 30 题
curl -X POST 'http://localhost:8065/api/evaluation/run?agentId=2&limit=1'

# 评测表召回；将 topK 分别设为 1、3、5、10
curl -X POST 'http://localhost:8065/api/evaluation/retrieval/run' \
  -H 'Content-Type: application/json' \
  -d '{"agentId":2,"target":"SCHEMA_TABLE","topK":3}'
```

## 许可证

[Apache License 2.0](LICENSE)
