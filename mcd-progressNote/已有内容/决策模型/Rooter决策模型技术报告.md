---
摘要: 本文档提出一种基于多阶段微调与GRPO强化学习的智能路由决策方法，用于多智能体协作架构中的意图识别和Agent选择。该方法采用三步进阶式训练策略：领域知识注入SFT、格式规范对齐、决策优化GRPO，并引入LoRA高效微调和XML结构化输出。实验表明，模型在Top-1准确率上最高达90.8%，平均相比GPT-4.1提升约170%，同时具备良好的置信度校准和工程落地价值。
标题: Rooter决策模型技术报告
作者: Summer Yu(禹平)
创建时间: "2026-03-05 10:03:53"
最后修改者: Summer Yu(禹平)
版本: v1.0
---

# Rooter决策模型技术报告

## 背景

随着大语言模型（LLM）在垂直领域的应用深化，单一智能体（Agent）已无法满足复杂多变的业务需求，"多智能体协作（Multi-Agent Collaboration）"成为主流架构。在此架构中，**路由层（Router）** 扮演着核心网关的角色，其任务是根据用户输入的 Query，精准识别意图，并从候选智能体集合（如 NABIT, mai-mai, mcd-dictionary, standard-qa 等）中选择最匹配的执行者。

然而，现有的通用大模型（如 GPT-4）在特定业务场景下的路由决策中存在以下技术瓶颈：

1. **领域知识缺失** ：缺乏对特定 Agent 能力边界的深刻理解，导致误判。
2. **格式遵循度低** ：难以稳定输出下游系统所需的结构化数据（如 XML/JSON），增加了工程解析成本。
3. **置信度校准偏差** ：通用的概率输出无法准确反映业务场景下的真实置信度（Confidence Score）。

本技术方案提出了一种**基于多阶段微调与 GRPO 强化学习的智能路由决策方法** ，旨在解决上述问题，实现高精度、高稳定性的流量分发。

## 技术方案

### 1\. 项目目标与总体设计

本方案创新性地采用了 **"三步进阶式训练 (Three-Stage Progressive Training)"** 策略：

#### 第一阶段：领域知识注入 (Domain Knowledge SFT)

**目标** : 构建"记忆层"。让模型理解 Question 与 Agent Answer 之间的语义映射。

**方法** : 使用 QA 问答对（400 FAQ + 500 知识库生成数据）进行全监督微调。

**产出** : 模型学会在给定agent描述与问题时生成该agent的答案。

#### 第二阶段：格式规范对齐 (Format Warmup)

**目标** : 构建"规范层"。解决强化学习冷启动阶段格式错误导致的 Reward 稀疏问题。

**方法** : 使用去除了 Agent 描述的纯排序数据，进行单轮次（1 Epoch）快速微调。

**产出** : 模型能够以 99% 以上的概率输出合法的 XML 结构。

#### 第三阶段：决策优化强化学习 (Decision Optimization via GRPO**)**

**目标** : 构建"决策层"。优化 Top-1 选择准确性及置信度校准。

**创新点** : 采用 **步进式数据扩充策略 (Step-wise Data Scaling)** ：

_Step 1_ : 小样本均衡训练 (100 samples/class)，消除初始偏好。

_Step 2_ : 中等样本逼近 (500 samples/class)。

_Step 3_ : 全量数据微调。

**奖励函数 (Reward Function)** :

_Rtop_1​ : 命中最佳 Agent 给予高额正向奖励。

_Rconf_​ : 置信度校准奖励，仅在 _Rtop_1​>0 时生效。

_Rformat_​ : 格式完整性约束（XML 标签闭合、Agent 全集校验）。

### 2\. 技术架构与技术栈

本系统采用分层架构设计，集成了当前最先进的模型训练与推理技术：

#### 2\.1 核心算法引擎

- 基础模型 (Backbone) : 基于 Llama-3/Qwen 架构的指令微调模型。
- 高效微调 (PEFT) : 采用 LoRA (Low-Rank Adaptation) 技术，针对 Transformer 的`q_proj, v_proj, gate_proj`等模块进行低秩适配（Rank=32, Alpha=32），在保留通用语义的同时注入领域知识。
- 强化学习 (RLHF/RLAIF) : 引入 GRPO (Group Relative Policy Optimization) 算法，相较于传统的 PPO，GRPO 更适合大模型的偏好对齐，能够有效优化 Top-1 准确率。

#### 2\.2 训练与推理框架

- 训练框架 : Unsloth (用于加速训练与显存优化) + HuggingFace TRL (SFTTrainer, GRPOTrainer)。
- 推理引擎 : vLLM (利用 PagedAttention 技术实现高吞吐量推理)。

量化技术 : 采用 4-bit/8-bit 量化 (load\_in\_4bit=True) 降低显存占用，支持在消费级显卡上进行训练。

#### 2\.3 数据与基础设施

- 数据存储 : MinIO (S3 Protocol) 对象存储，实现训练数据与模型权重的云端化管理。
- 数据格式 : 采用 XML 结构化标记语言 (`<|agent|><|name|>...`) 作为输入输出的标准接口，增强鲁棒性。

### 3\.训练细节

**训练流程拓扑图（Training Pipeline）**

![](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/019cbd03-c951-74ef-8328-94eda27233a1/image.png)

#### Stage 1：知识记忆 SFT

●**目的**：让模型具备领域问答能力、记忆 Agent 专长

●**数据来源**：

来自 knowledge_dataset_1200.json + 额外 FAQ 数据（根据描述约 400 FAQ + 500 知识库生成 FAQ）

数据格式：

```xml
<|input|><|question|>问题内容<|/question|><|agents|><|agent|><|name|>Agent名称<|/name|><|desc|>描述<|/desc|><|/agent|><|/agents|><|/input|>
输出：
<|answer|>答案内容<|/answer|>
```

●**训练参数**（见 q_[train.py](http://train.py)）：

epoch 默认 50（高轮次），有 LoRA

batch_size = 16

gradient_accumulation_steps = 4

learning_rate = 2e-4

seed = 3407

LoRA 配置：

r=32, target_modules=\[“q_proj”,“k_proj”,“v_proj”,“o_proj”,“gate_proj”,“up_proj”,“down_proj”\]

lora_alpha=32, dropout=0

●**模型保存**：

保存为q_lora_model

###

#### Stage 2：Warmup SFT（格式预热）

●**目的**：训练模型输出符合 XML 排序格式的决策结果，保证 RL 阶段稳定

●**数据来源**：

生成 Q + Agent 列表

去掉 Agent 描述，保持只做排序任务

数据格式：

```xml
<|input|><|question|>问题内容<|/question|><|/input|>
输出：
<|eval|><|agent|><|name|>xxx<|/name|><|conf|>xxx<|/conf|>...<|/eval|>
```

●**训练参数**（见 warmup_[train.py](http://train.py)）：

epoch = 1（快速预热）

batch_size = 16

gradient_accumulation_steps = 8（为了减少显存压力）

learning_rate = 1e-4

seed = 3407

●**模型保存**：

保存为warmup_lora_model

###

#### Stage 3：GRPO（强化学习）

●**目的**：优化 Top1 Agent 决策准确性和置信度校准

●**数据来源**：

与 Stage2 类似，但在 RL 中不会提供描述/历史答案，仅列出候选 Agent

多阶段步进训练（20260130 新策略）

Step1：均衡小样本 100\*4 （每个 Agent 各 100 条）

Step2：均衡中样本 500\*4

Step3：全量（2000 决策数据 + 1000 知识库 FAQ）

●**奖励函数设计**（门控式分解）：

**主目标**：Top-1 决策正确（强奖励/强惩罚）

**在 Top-1 正确前提下**，再对格式与数值做强约束：

唯一 `<|eval|>` 块 + 4 agent + conf 合法

conf 降序与范围

conf 数值贴近 label + 差距约束

●**产出**：

决策优化模型（Route Selector）

格式稳定且置信度差距显著（≥0.05）

## 结论

基于验证集数据的对比测试，本模型（Rooter-LLM-FT）在关键指标上显著优于通用大模型（GPT-4.1）。

| **数据集** | **模型** | **Top-4全对** | **Top-1正确** |
| --- | --- | --- | --- |
| knowledge\_dataset\_500 | llm-微调 | 23/500 | 454/500 |
| output\_cleaned.json | llm-微调 | 13/100 | 59/100 |
| output\_cleaned.json | gpt-4.1 | 0/100 | 20/100 |
| dataset\_20251230\_151636.json | llm-微调 | 8/100 | 47/100 |
| dataset\_20251230\_151636.json | gpt-4.1 | 0/100 | 18/100 |
| dataset\_20251222\_181358.json | llm-微调 | 9/100 | 53/100 |
| dataset\_20251222\_181358.json | gpt-4.1 | 3/100 | 18/100 |
| evaluation\_results\_3.json（知识库） | llm-微调 | 7/100 | 89/100 |
| evaluation\_results\_3.json（知识库） | gpt-4.1 | 4/100 | 32/100 |
| agent\_qa\_dataset\_20260107\_170846.json | llm-微调 | 3/100 | 69/100 |
| agent\_qa\_dataset\_20260107\_170846.json | gpt-4.1 | 3/100 | 24/100 |

实验数据表明：

1. **有效性验证** ：通过引入 GRPO 强化学习与多阶段训练策略，模型在特定垂直领域的智能体路由选择任务中，Top-1 准确率最高可达 **90\.8%** ，平均相比 GPT-4.1 提升约 **170%** 。
2. **置信度校准** ：模型不仅能选对 Agent，还能输出具有区分度的置信度（Confidence Score），为下游系统的阈值截断提供了可靠依据。
3. **工程落地价值** ：通过量化技术与结构化 XML 输出，该模型具备低资源占用、高鲁棒性的特点，完全满足生产环境的部署要求。