---
摘要: 本文档描述了一个基于强化学习的多Agent路由系统，通过四阶段渐进式训练为不同问题选择最合适的Agent。系统包含NABIT、mai-mai、mcd-dictionary、standard-qa四个Agent。训练流程包括Q-Train基础学习、Warmup格式学习、RL-Train强化学习（含Balance Batch预训练和全量训练）以及评估阶段。关键技术包括LoRA高效微调、GRPO强化学习、vLLM快速推理，并设计了五个奖励函数，以Top1准确率为核心优化目标。
标题: Rooter多Agent路由模型训练技术报告（简化版）
作者: Summer Yu(禹平)
创建时间: "2026-03-10 21:33:16"
最后修改者: Summer Yu(禹平)
版本: v1.0
---

# Rooter多Agent路由模型训练技术报告（简化版）

## 1\. 项目概述

本项目实现了一个基于强化学习的多Agent路由系统，通过训练模型学习为不同问题选择最合适的Agent进行回答。系统包含4个Agent：NABIT、mai-mai、mcd-dictionary、standard-qa。

## 2\. 系统架构

### 2\.1 整体架构图

```mermaid
graph TB
    S3[("S3数据源<br/>JSON")]
    
    subgraph Stage1["阶段1: Q-Train"]
        Q1[q_train.py<br/>SFT训练<br/>lr=2e-4]
        QM[("q_lora_model")]
    end
    
    subgraph Stage2["阶段2: Warmup"]
        W1[warmup_train.py<br/>SFT训练<br/>lr=1e-4]
        WM[("warmup_lora_model")]
    end
    
    subgraph Stage3["阶段3: RL-Train"]
        R1[Balance Batch<br/>lr=5e-5]
        R2[全量RL<br/>lr=5e-6]
        RM[("grpo_model")]
    end
    
    E1[评估<br/>Top1准确率]
    
    S3 --> Q1 --> QM
    S3 --> W1
    QM --> W1 --> WM
    WM --> R1 --> R2 --> RM
    RM --> E1
    
    style QM fill:#e1f5ff
    style WM fill:#e1f5ff
    style RM fill:#90ee90
```

### 2\.2 训练流程时序图

```mermaid
sequenceDiagram
    participant S3 as S3数据
    participant Q as Q-Train
    participant W as Warmup
    participant R as RL-Train
    participant E as 评估
    
    Note over S3,E: 完整训练流程
    
    S3->>Q: JSON数据
    Q->>Q: SFT训练(5 epochs)
    Q->>W: q_lora_model
    
    S3->>W: JSON数据
    W->>W: SFT训练(15 steps)
    W->>R: warmup_lora_model
    
    R->>R: Balance Batch预训练
    R->>R: 全量RL训练(100 steps)
    R->>E: grpo_model
    
    E->>E: 计算Top1准确率
```

## 3\. 训练流程

### 3\.1 阶段1: Q-Train（基础知识学习）

**目标**: 学习基础问答能力

**配置**:

- 文件: `q_train.py`
- 基础模型: Qwen3-8B-4bit
- LoRA: r=32, alpha=32
- 训练: batch\_size=8, epochs=5, lr=2e-4
- 输出: `q_lora_model/`

**数据格式**:

```
输入: <|input|><|question|>问题<|/question|><|agents|>...<|/agents|></|input|>
输出: <|answer|>答案</|answer|>
```

### 3\.2 阶段2: Warmup（格式学习）

**目标**: 学习Agent评估任务格式

**配置**:

- 文件: `warmup_train.py`
- 加载: `q_lora_model/`
- 训练: batch\_size=8, max\_steps=15, lr=1e-4
- 输出: `warmup_lora_model/`

**数据格式**:

```
输入: <|input|><|question|>问题</|question|></|input|>
输出: <|eval|>
        <|agent|><|name|>xxx</|name|><|conf|>0.xx</|conf|></|agent|> × 4
      </|eval|>
```

### 3\.3 阶段3: RL-Train（强化学习优化）

**目标**: 通过强化学习优化Top1准确率

#### 子阶段3.1: Balance Batch预训练

- **目的**: 解决数据不均衡
- **数据**: 每个Agent类别均匀采样N条
- **配置**: lr=5e-5, epochs=1-3
- **输出**: `grpo_pretrain_model/`

#### 子阶段3.2: 全量RL训练

- **目的**: 全量数据精细优化
- **配置**: lr=5e-6, max\_steps=100
- **输出**: `grpo_model/`

**GRPO配置**:

- 每个prompt生成4个候选
- batch\_size=4, grad\_accum=4
- vLLM快速推理

**奖励函数**（5个）:

1. **格式奖励** (+2/-3): 检查XML格式和4个Agent
2. **Top1奖励** (+20/-10): Top1正确/错误（核心）
3. **顺序奖励** (+5/-8): conf降序排列
4. **置信度奖励** (0-15): conf值准确性和差距
5. **多样性奖励** (+5/-3): 输出多样性

### 3\.4 阶段4: 评估

**配置**:

- 文件: `rl_eval.py`
- vLLM推理: temperature=0.7, max\_tokens=512

**指标**:

- Top1准确率: 预测最佳Agent是否正确
- 格式正确率: 输出格式是否合法

## 4\. 数据生成

### 4\.1 Q-Train数据

- 文件: `q_generate_data.py`
- 输入: JSON（问题+Agent回答）
- 输出: CSV（问题→答案）

### 4\.2 Warmup/RL数据

- 文件: `align_generate_data.py`
- 输入: JSON（问题+评估结果）
- 输出: CSV（问题→4个Agent评估）

### 4\.3 数据流程

```
S3下载 → JSON文件 → 数据生成器 → CSV文件 → 合并 → 训练
```

## 5\. 使用方法

### 5\.1 完整训练

```bash
# 1. Q-Train
python q_train.py

# 2. Warmup
python warmup_train.py

# 3. RL-Train (Balance Batch)
PRETRAIN_SAMPLES_PER_CLASS=20 PRETRAIN_EPOCHS=2 python rl_train.py

# 4. RL-Train (全量)
python rl_train.py

# 5. 评估
EVAL_ONLY=1 EVAL_MODEL_PATH=grpo_model python rl_train.py
```

### 5\.2 环境变量

```bash
LLM_S3_BUCKET=your-bucket
LLM_S3_KEYS_TRAIN=file1.json,file2.json
PRETRAIN_SAMPLES_PER_CLASS=20  # 每类样本数，0跳过预训练
PRETRAIN_EPOCHS=2
EVAL_ONLY=1  # 仅评估模式
```

## 6\. 关键技术点

### 6\.1 渐进式训练

- 学习率递减: 2e-4 → 1e-4 → 5e-5 → 5e-6
- 任务难度递增: 问答 → 格式 → 均衡 → 优化

### 6\.2 两阶段RL

- Balance Batch: 解决数据不均衡，避免偏向
- 全量训练: 充分利用数据，精细优化

### 6\.3 多维度奖励

- Top1准确率为核心（+20/-10强反馈）
- 格式、顺序、置信度、多样性辅助优化

### 6\.4 技术栈

- unsloth: 模型加速
- vLLM: 快速推理
- GRPO: 强化学习算法
- LoRA: 高效微调

## 7\. 输出文件

```
├── q_lora_model/              # Q-Train输出
├── warmup_lora_model/         # Warmup输出
├── grpo_pretrain_model/       # Balance Batch输出
├── grpo_model/                # 最终模型
├── merged_data.csv            # Q-Train数据
└── align_merged_data.csv      # Warmup/RL数据
```

## 8\. 总结

本系统通过**四阶段渐进式训练**实现高效的多Agent路由：

1. **Q-Train**: 学习基础问答知识
2. **Warmup**: 适应目标任务格式
3. **RL-Train**: 两阶段强化学习（均衡→全量）
4. **Evaluation**: 评估优化效果

**核心创新**:

- 分步骤训练降低学习难度
- 均衡采样预训练避免偏向
- 两阶段RL兼顾稳定性和性能
- 多维度奖励精细化优化
- Top1准确率核心优化目标