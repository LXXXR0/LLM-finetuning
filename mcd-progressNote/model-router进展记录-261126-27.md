---
摘要: 该文档为工作日志，记录model-router环境配置与本地模型调用测试、数据准备和上线模型情况，包括实体抽取模型、决策模型及路由分层方案；还记录决策模型v3、v6、v7b的训练数据构成与实验结果、专利修改，以及实体属性抽取的评测标准、指标和外部技术参考。
标题: model-router进展记录
作者: Iris Li(李晓茹)
创建时间: "2026-11-26 11:03:28"
最后修改者: Iris Li(李晓茹)
版本: v1.0
---

# model-router进展记录

# 261126

- 配置model-router环境
- 测本地能否调用模型

# 261127

- 获取数据：data(1)，500条/天 × 3
- 测数据，本地回答，修改标注pompt使一致率54%→72%

# 261201

- 上线模型：
  - 实体抽取：mcd\_finetuning/align\_RL/0\_knowledge\_model/0\_maimai/opsd\_entity
  - 决策模型：/home/jovyan/mcd\_finetuing\_forrooter/mcd\_finetuning/decision/qwen-decisions-opsd-A（原expA\_stage1\_mixed5）

- 有几个问题：
  - （1）公司模型价格表 —— 官方
  - （2）query太简单，模型回复质量差不多

- 随机查了200条query，数据分布如下，**结论：用公开问题定model；用真实query定think effort。**
  - 将近一半（94 条）是系统自动发的固定内容，比如 49 条都是同一句"提醒用户喝水"。这种请求随便哪个模型都答得一样好。
  - 将近一半（约 93条）是在问公司内部的东西，比如查积分、查日历、报销怎么设置、某个系统是什么。答得好不好取决于能不能查到内部资料，不取决于模型本身聪不聪明。
  - 只有约 13 条（6.5%）是普通的通用问题，比如"G&A 是什么意思"、"写一条 cron表达式"。这些大多也很简单，所有模型都能答对。
    ![{CEFE5FDA-41C5-489A-8DDA-9219D9959324}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a23099-09a8-76b9-885f-ecda18f077ac/%7BCEFE5FDA-41C5-489A-8DDA-9219D9959324%7D.png)

- router搞两层：
  - （1）请求类型：区分定时模板、依赖工具、内部知识问答、通用问题。
  - （2）按类型选路由：
    - 模板和内部回答：选最便宜的路由加最低档；
    - 通用问题：根据公开难题的实验结果，选“够用且便宜”的模型加档位。

- 258条数据上，分类层：准确率 0.95，通用问题的召回率 0.94、精确率0.88
- 补公用数据难问题跑本地模型的回答。

# 261202

- 选择model要考虑的维度：响应时间、成本。方案如下：

![{E766D3CA-ABD9-40D6-A8ED-90B63A8B9E6A}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a234e3-7609-757b-95de-b9a2cf661202/%7BE766D3CA-ABD9-40D6-A8ED-90B63A8B9E6A%7D.png)

- 分类头A评测v1、v2。暂定v2
- 已知结论：在具有标准答案的问题上，同等thinking effort，模型质量基本一致。
-

# 261204

- 添加早期rooter的query数据（5月-9月），结论同之前一致
- 报告model-router-final.md
-

# 261207

- 改专利

# 261208

- 专利
- 决策模型训练：仅错误数据 — 错误+正确数据 — 错误+正确 混合 opsd 数据

![{587882E2-0257-4B87-8EBB-6D74ABC55B2A}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a25d8e-3e16-7249-b6f5-c535c2c8fab6/%7B587882E2-0257-4B87-8EBB-6D74ABC55B2A%7D.png)

‘

# 261210

- 专利加创新，已ok
- 决策模型再改
- V3：opsd（去dfs）+错误+正确 —— 相较于1202上线模型没有大的提升
  ![{A23E5DCB-1F07-40C9-952E-17D4E40982C4}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a25f15-1b2d-7112-9e51-81adb755b4ba/%7BA23E5DCB-1F07-40C9-952E-17D4E40982C4%7D.png)

- V6：opsd（去dfs）+错误数据（9月15-11月24抽2000条 + 11月25后的）+正确（11月25-12月4），错误和正确比例按原数据比例

![{A4C83C74-DCD1-4C1A-AC98-311B0638B238}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a25f18-e549-75f5-a6c6-0cbd6f01c9c0/%7BA4C83C74-DCD1-4C1A-AC98-311B0638B238%7D.png)

**结果：**

![{0EE8854E-F1D8-4181-BF7A-40ECD22E3D6D}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a25f25-8215-73ba-89eb-12e241ddb946/%7B0EE8854E-F1D8-4181-BF7A-40ECD22E3D6D%7D.png)

但这个再NABIT上召回率较差。

# 20261214

<details>
<summary>v7b的数据集构成、处理及实验结果</summary>

- 训练集（15444条）

![{6DA060E1-9AE8-44A5-8A5E-E09C9DF02DDB}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a2724b-f0b2-750b-805c-72e350db3b65/%7B6DA060E1-9AE8-44A5-8A5E-E09C9DF02DDB%7D.png)

![{187780F9-6FCB-4C03-8ED4-4DBCE1BF370B}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a2724c-3aee-767e-81fa-be9dd375ce6e/%7B187780F9-6FCB-4C03-8ED4-4DBCE1BF370B%7D.png)

- 测试集（1171条）

![{30140EA4-3366-4F2F-82BB-AE69BB095ED2}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a2724d-ff60-742d-9aea-b5d39dd74bee/%7B30140EA4-3366-4F2F-82BB-AE69BB095ED2%7D.png)

- 实验结果：/mcd\_finetuing\_forrooter/mcd\_finetuning/decision/data\_quality/iteration.csv


</details>

- v7b 3epoch：/mcd\_finetuning/decision/qwen-decisions-opsd-B

![{73450977-08D9-4C11-9F4A-DD9309B6400B}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a27247-ff0b-74db-a424-3506f8dda41c/%7B73450977-08D9-4C11-9F4A-DD9309B6400B%7D.png)

# 20261215-16

- 复现线上模型评测结果，线上评审的标准是按“原文明确写了才算对、参考里没有的算误填”。propertry差由于：抽取的propertry很多是合理的分类，但是参考答案里没写，所以会被计入误填。——标准问题，已验证模型标签是有点问题的。
- 当前模型在propertry上的问题：
  - 误填：
    - 分类类默认值：原文没写，模型自己补
    - 关系信息写进属性
    - 值与参考不同
  - 漏填：占大头的也是同一类问题，就是模型的真实职责没填，被关系信息占位。
- 对应问题本质：训练标签，有一些标签原文没依据。
- 训一个版本，看是否能做到在保持实体基础上改善属性。
  - s42、s43学到：少写默认值。只是不写，但是还没教“怎么有依据的写”。——测试结果不行，起不来

<details>
<summary>严格属性F1和近似属性F1</summary>

- 严格属性F1：实体名、实体类型、键名、值的字符串 逐字相同
- 近似属性F1：前三项相同，值允许“差不多”：字符二元组 Dice ≥0.6，或逐字相同。只在名字加类型已经命中的实体上算，所以实体没抽对的不会拖累它
</details>

# 261217

- 属性的精确率能提起来，但是召回率不行
  ![{75205045-C7D0-42D2-B50B-6BFDE6528031}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a28347-ac25-75e8-939e-5909b76e0822/%7B75205045-C7D0-42D2-B50B-6BFDE6528031%7D.png)
-

# 261218

<details>
<summary>明确属性标准：属性键的评测相。对客观，“键F1”可以达到0.7；但是属性值主观，尤其分类类键（举例但不封闭）和自由文本（措辞多样），F1：0.29-0.52，这个的结果会取决于判定者口径</summary>

- 每个实体类型有固定的属性键：
  ![{EA23695C-3991-4891-8E7D-BCD741C277A8}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a28722-6a0d-726e-9741-1d7c760646d4/%7BEA23695C-3991-4891-8E7D-BCD741C277A8%7D.png)
- 属性取值没有固定：本体里每个属性带一句描述和举例，不是枚举

![{B08834C0-487D-4054-AC2D-B9480F3B9C01}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a28723-0b5b-744f-bc1c-a6358fb111ed/%7BB08834C0-487D-4054-AC2D-B9480F3B9C01%7D.png)



- 处理难点在于：
  - 分类类键和自由文本这两类，没有天然唯一的标准答案，判断标准不一样，评测分数就不一样了；
- 如何解决“客观”，拆分问题：
  - 分类类键：改成封闭列表加"原文没写就留空"，就可以精确比对，这是业界常规做法。
  - 自由文本：不要问"写得好不好"，只问两件客观的事：这句话原文支持吗？是在说这个实
    体本身吗？这两个判定者之间一致性高得多（属性判对率的一致率 82% 到
    90%）。"写得全不全"才是真正主观的。
- 当前结果差，有一部分是客观问题，需要单独处理

- 如何处理的现有技术参考

| 做法 | 内容 | 来源 |
| --- | --- | --- |
| 按字段类型选不同的比较方式 | 布尔、枚举、ID、短字符串用精确匹配；数值用容差；有已知同义词的字段用 “几个可接受值任一命中”；自由文本用 LLM 裁判（改写算对，事实不符才算错） | json-extract-eval（[https://github.com/FAIRmat-NFDI/extract-eval](https://github.com/FAIRmat-NFDI/extract-eval)）（读了完整 README） |
| 用模糊匹配或 LLM 裁判，不用精确匹配 | 在商品属性抽取上，精确匹配换成模糊匹配，F1 差 0.11 到 0.12，比换模型（0.005）、换提示词（0.024）的影响都大；精确匹配判错的里面 23.2% 其实是对的（"Queen" 对 "Queen size"）。作者建议用模糊匹配或 LLM 裁判 | Beyond Exact Match ([https://arxiv.org/html/2607.22949](https://arxiv.org/html/2607.22949))（读了全文，预印本，只测了 200 个商品、2 个模型） |
| 参考答案允许多个可接受值 | 同上论文指出，参考集只记一个 “标准值”，会把正确但措辞不同的输出判错。json-extract-eval 的 oneof 就是为此设计的 | 同上两项 |
| 多个裁判，分歧时仲裁 | 用两个 LLM 裁判，只有两者不一致时才请第三个；多裁判比单裁判更可靠 | CLEV ([https://arxiv.org/html/2503.08542](https://arxiv.org/html/2503.08542))、Reference-Guided Verdict ([https://arxiv.org/pdf/2408.09235](https://arxiv.org/pdf/2408.09235))（只读了搜索摘要，任务是问答，不是属性抽取） |
| 封闭取值就做成枚举，并用约束解码保证合法 | 分类类字段在 schema 里写成 enum；约束解码在生成时屏蔽非法 token，杜绝非法字段名和非法取值 | Ludwig ([https://ludwig.ai/latest/user\_guide/llms/structured\_output/](https://ludwig.ai/latest/user_guide/llms/structured_output/))、SGLang 工作流 ([https://github.com/leeroodia/workflow-sgl-project-sglang-structured-output-generation](https://github.com/leeroodia/workflow-sgl-project-sglang-structured-output-generation))（摘要） |
| “只报文本明确说的” 作为第一原则 | 模型读过大量背景知识，会 “知道” 原文没说的事，一旦进图谱就是污染，所以提示词和审核都要求只报原文所述 | LLM Extraction with a Fixed Schema ([https://kindatechnical.com/knowledge-graphs/using-llms-for-entity-and-relation-extraction](https://kindatechnical.com/knowledge-graphs/using-llms-for-entity-and-relation-extraction))（摘要，教程性质） |
</details>

-

蒸馏总结成记忆，harness怎么弄

评判指标

| 指标 | 来源 | 含义 |
| --- | --- | --- |
| PGR、CPT、APGR | RouteLLM | PGR = (路由器质量 − 弱模型) ÷ (强模型 − 弱模型)。CPT 是要把多少比例的请求交给强模型，才能补回某个比例（如 50%）的差距。APGR 是各阈值的平均。RouteLLM 报告的结果是用 13.4% 的 GPT-4 调用补回一半差距（MT-Bench） |
| AIQ（平均质量提升） | RouterBench | 质量 - 成本曲线下的面积，在不同成本预算下都比较 |
| OGR（Oracle 差距补回） | 近期论文 | 随机选择到 Oracle 之间的差距，路由器补回了多少 |
| 五项指标：准确率、成本、最优性、鲁棒性、延迟 | RouterArena | 综合榜单；规则是只评测，任何路由器组件都不能用它的数据训练 |
| 对照基线 | 独立评测 | 必须和 “同成本下随机选两个好模型”“固定档位”“最强单模型” 比。一篇独立评测发现，6 个商用路由器没有一个胜过同成本随机选择 |
| 线上真实信号 | GPT-5 路由器 | 用户切换模型、偏好率、正确率持续训练和评估 |

- 评价指标：
  - 主指标：在设定的τ、κ 下，相对固定的Fast的效用，加95%区间。
  - 标准口径：PGR对升级比例的曲线，和随机升级的直线对比。曲线在直线上方才说明“质量上会挑”
  - 分项：质量、耗时、token、成本、分别展示
  - 基线：固定Fast、固定high、随机同比例、Oracle（并说明有噪声）
  - 线上：用户手动升级率、覆盖率、P90、Credit
  -

来源

- RouteLLM：arXiv 2406.18665
- Arch-Router：arXiv 2506.16655
- GPT-5 System Card：arXiv 2601.03267
- The Routing Plateau：arXiv 2606.07587
- Dynamic LLM Routers are Often Misguided：arXiv 2610.02762
- LLMRouterBench：arXiv 2601.07206
- 四个开源路由器的评测：arXiv 2608.14641
- Thinkless：arXiv 2505.13379；AdaptThink：2505.13417；AutoThink：2505.10832

![{36DD4FE9-D1BD-4978-A157-8DFDFEF7D430}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a2174b-f897-758d-9887-87f42868fc0f/%7B36DD4FE9-D1BD-4978-A157-8DFDFEF7D430%7D.png)

就是提问然后回答出一堆，然后再找个eval模型去评价打分