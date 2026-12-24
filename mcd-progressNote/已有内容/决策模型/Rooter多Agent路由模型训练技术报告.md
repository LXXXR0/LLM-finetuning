---
摘要: 本文档描述了一个基于强化学习的多Agent路由系统，包含四个Agent：NABIT、mai-mai、mcd-dictionary和standard-qa。系统通过三阶段训练（Q-Train有监督微调、Warmup格式学习、GRPO强化学习）优化Agent选择，使用Qwen3-8B基础模型和LoRA适配。奖励函数包括格式、Top1准确率、顺序、置信度和多样性五个维度。最后通过vLLM推理评估Top1准确率和格式正确率。
标题: Rooter多Agent路由模型训练技术报告
作者: Summer,Yu
创建时间: "2026-03-10 21:29:46"
最后修改者: Summer,Yu
版本: v1.0
---

# Rooter多Agent路由模型训练技术报告

## 1\. 项目概述

本项目实现了一个基于强化学习的多Agent路由系统，通过训练模型学习为不同问题选择最合适的Agent进行回答。系统包含4个Agent：NABIT、mai-mai、mcd-dictionary、standard-qa。

## 2\. 系统架构图

### 2\.1 Mermaid架构图

```mermaid
graph TB
    subgraph S3["S3数据源"]
        JSON[("JSON训练数据")]
    end
    
    subgraph Stage1["阶段1: Q-Train (SFT)"]
        QGen[q_generate_data.py]
        QCSV[(merged_data.csv)]
        QTrain[q_train.py<br/>SFT训练<br/>lr=2e-4, epochs=5]
        QModel[("q_lora_model/")]
        
        JSON --> QGen
        QGen --> QCSV
        QCSV --> QTrain
        QTrain --> QModel
    end
    
    subgraph Stage2["阶段2: Warmup (SFT)"]
        WGen[align_generate_data.py]
        WCSV[(align_merged_data.csv)]
        WTrain[warmup_train.py<br/>SFT训练<br/>lr=1e-4, steps=15]
        WModel[("warmup_lora_model/")]
        
        JSON --> WGen
        WGen --> WCSV
        QModel --> WTrain
        WCSV --> WTrain
        WTrain --> WModel
    end
    
    subgraph Stage3["阶段3: RL-Train (GRPO)"]
        Balance[Balance Batch<br/>均衡采样预训练]
        PreModel[("grpo_pretrain_model/")]
        FullRL[全量RL训练<br/>lr=5e-6, steps=100]
        FinalModel[("grpo_model/")]
        
        WModel --> Balance
        WCSV --> Balance
        Balance -->|lr=5e-5| PreModel
        PreModel --> FullRL
        WCSV --> FullRL
        FullRL --> FinalModel
    end
    
    subgraph Stage4["阶段4: 评估"]
        Eval[rl_eval.py<br/>vLLM推理]
        Metrics[Top1准确率<br/>格式正确率]
        
        FinalModel --> Eval
        Eval --> Metrics
    end
    
    subgraph Rewards["奖励函数系统"]
        R1[格式奖励<br/>+2/-3]
        R2[Top1奖励<br/>+20/-10]
        R3[顺序奖励<br/>+5/-8]
        R4[置信度奖励<br/>0-15分]
        R5[多样性奖励<br/>+5/-3]
    end
    
    Balance -.-> Rewards
    FullRL -.-> Rewards
    
    style QModel fill:#e1f5ff
    style WModel fill:#e1f5ff
    style PreModel fill:#e1f5ff
    style FinalModel fill:#90ee90
    style Rewards fill:#ffe1e1
```

### 2\.2 Mermaid时序图

#### 完整训练流程时序图

```mermaid
sequenceDiagram
    participant S3 as S3存储
    participant QGen as q_generate_data
    participant QTrain as q_train
    participant WGen as align_generate_data
    participant WTrain as warmup_train
    participant RLTrain as rl_train
    participant Eval as rl_eval
    
    Note over S3,Eval: 阶段1: Q-Train (基础知识学习)
    S3->>QGen: 下载JSON数据
    QGen->>QGen: 格式转换<br/>问题+Agent→答案
    QGen->>QTrain: merged_data.csv
    QTrain->>QTrain: 加载Qwen3-8B-4bit
    QTrain->>QTrain: LoRA配置(r=32)
    QTrain->>QTrain: SFT训练(5 epochs)
    QTrain->>QTrain: 保存q_lora_model/
    
    Note over S3,Eval: 阶段2: Warmup (格式学习)
    S3->>WGen: 下载JSON数据
    WGen->>WGen: 格式转换<br/>问题→4个Agent评估
    WGen->>WTrain: align_merged_data.csv
    WTrain->>WTrain: 加载q_lora_model/
    WTrain->>WTrain: SFT训练(15 steps)
    WTrain->>WTrain: 保存warmup_lora_model/
    
    Note over S3,Eval: 阶段3.1: Balance Batch预训练
    RLTrain->>RLTrain: 加载warmup_lora_model/
    RLTrain->>RLTrain: 均衡采样(每类N条)
    loop 预训练轮次
        RLTrain->>RLTrain: 生成4个候选
        RLTrain->>RLTrain: 计算5个奖励函数
        RLTrain->>RLTrain: GRPO优化(lr=5e-5)
    end
    RLTrain->>RLTrain: 保存grpo_pretrain_model/
    
    Note over S3,Eval: 阶段3.2: 全量RL训练
    RLTrain->>RLTrain: 加载grpo_pretrain_model/
    RLTrain->>RLTrain: 加载完整数据集
    loop 100 steps
        RLTrain->>RLTrain: 生成4个候选
        RLTrain->>RLTrain: 计算5个奖励函数
        RLTrain->>RLTrain: GRPO优化(lr=5e-6)
    end
    RLTrain->>RLTrain: 保存grpo_model/
    
    Note over S3,Eval: 阶段4: 评估
    Eval->>Eval: 加载grpo_model/
    Eval->>Eval: vLLM推理
    Eval->>Eval: 计算Top1准确率
    Eval->>Eval: 计算格式正确率
```

#### GRPO训练单步时序图

```mermaid
sequenceDiagram
    participant Data as 训练数据
    participant Model as GRPO模型
    participant vLLM as vLLM引擎
    participant Reward as 奖励系统
    participant Optimizer as 优化器
    
    Note over Data,Optimizer: 单个训练步骤
    
    Data->>Model: 输入prompt (batch=4)
    Model->>vLLM: 请求生成
    
    loop 每个prompt生成4个候选
        vLLM->>vLLM: 采样生成
        vLLM-->>Model: completion
    end
    
    Model->>Reward: 发送completions + answers
    
    par 并行计算5个奖励
        Reward->>Reward: reward_format_and_count
        Reward->>Reward: reward_rank_prefix_accuracy
        Reward->>Reward: reward_conf_order_sanity
        Reward->>Reward: reward_conf_value_match
        Reward->>Reward: reward_output_diversity
    end
    
    Reward-->>Model: 总奖励分数
    
    Model->>Model: 计算策略梯度
    Model->>Optimizer: 更新参数
    Optimizer->>Model: 应用梯度
    
    Note over Data,Optimizer: 重复直到max_steps
```

#### 数据处理流程时序图

```mermaid
sequenceDiagram
    participant S3 as S3存储
    participant Download as 下载模块
    participant GenData as 数据生成器
    participant CSV as CSV文件
    participant Dataset as Dataset对象
    participant Trainer as 训练器
    
    Note over S3,Trainer: Q-Train数据处理流程
    
    S3->>Download: download_from_s3(bucket, key)
    Download->>Download: 保存local.json
    Download->>GenData: q_generate_data.py
    
    GenData->>GenData: 读取JSON
    loop 每个问题-Agent对
        GenData->>GenData: sanitize(清理文本)
        GenData->>GenData: format_input(构建XML)
        GenData->>GenData: format_output(构建XML)
        GenData->>CSV: 写入一行
    end
    
    CSV->>Dataset: prepare_csv_xml_dataset()
    Dataset->>Dataset: extract_and_adapt_input()
    Dataset->>Dataset: extract_and_adapt_output()
    Dataset->>Trainer: Dataset.from_list()
    
    Trainer->>Trainer: formatting_func()
    Trainer->>Trainer: apply_chat_template()
    Trainer->>Trainer: 开始训练
    
    Note over S3,Trainer: Warmup/RL数据处理流程
    
    S3->>Download: download_from_s3(bucket, key)
    Download->>Download: 保存local.json
    Download->>GenData: align_generate_data.py
    
    GenData->>GenData: 读取JSON
    loop 每个问题
        GenData->>GenData: format_input(仅问题)
        GenData->>GenData: format_output(4个Agent评估)
        GenData->>GenData: 按conf降序排列
        GenData->>CSV: 写入一行
    end
    
    CSV->>Dataset: prepare_csv_xml_dataset()
    Dataset->>Trainer: {prompt, answer}格式
    Trainer->>Trainer: GRPO训练
```

### 2\.4 Mermaid流程图

#### 整体训练决策流程图

```mermaid
flowchart TD
    Start([开始训练]) --> CheckStage{选择训练阶段}
    
    CheckStage -->|阶段1| Q1[Q-Train: 基础知识学习]
    CheckStage -->|阶段2| W1[Warmup: 格式学习]
    CheckStage -->|阶段3| R1[RL-Train: 强化学习]
    CheckStage -->|阶段4| E1[Evaluation: 评估]
    
    subgraph QTrain["Q-Train流程"]
        Q1 --> Q2[下载S3数据]
        Q2 --> Q3[q_generate_data生成CSV]
        Q3 --> Q4[加载Qwen3-8B-4bit]
        Q4 --> Q5[配置LoRA r=32]
        Q5 --> Q6{训练完成?}
        Q6 -->|否| Q7[SFT训练 lr=2e-4]
        Q7 --> Q6
        Q6 -->|是| Q8[保存q_lora_model/]
    end
    
    subgraph WarmupTrain["Warmup流程"]
        W1 --> W2[下载S3数据]
        W2 --> W3[align_generate_data生成CSV]
        W3 --> W4[加载q_lora_model/]
        W4 --> W5{训练完成?}
        W5 -->|否| W6[SFT训练 lr=1e-4]
        W6 --> W5
        W5 -->|是| W7[保存warmup_lora_model/]
    end
    
    subgraph RLTrain["RL-Train流程"]
        R1 --> R2{检查预训练配置}
        R2 -->|PRETRAIN>0| R3[Balance Batch预训练]
        R2 -->|PRETRAIN=0| R8[跳过预训练]
        
        R3 --> R4[均衡采样数据]
        R4 --> R5[加载warmup_lora_model/]
        R5 --> R6{预训练完成?}
        R6 -->|否| R7[GRPO训练 lr=5e-5]
        R7 --> R6
        R6 -->|是| R9[保存grpo_pretrain_model/]
        
        R8 --> R10[加载warmup_lora_model/]
        R9 --> R11[加载grpo_pretrain_model/]
        R10 --> R12[加载完整数据集]
        R11 --> R12
        
        R12 --> R13{全量训练完成?}
        R13 -->|否| R14[GRPO训练 lr=5e-6]
        R14 --> R13
        R13 -->|是| R15[保存grpo_model/]
    end
    
    subgraph Evaluation["评估流程"]
        E1 --> E2[加载模型checkpoint]
        E2 --> E3[加载评估数据]
        E3 --> E4[vLLM推理生成]
        E4 --> E5[解析输出XML]
        E5 --> E6[计算Top1准确率]
        E6 --> E7[计算格式正确率]
        E7 --> E8[输出评估报告]
    end
    
    Q8 --> End1([Q-Train完成])
    W7 --> End2([Warmup完成])
    R15 --> End3([RL-Train完成])
    E8 --> End4([评估完成])
    
    style Q8 fill:#e1f5ff
    style W7 fill:#e1f5ff
    style R15 fill:#90ee90
    style E8 fill:#ffe1e1
```

#### GRPO单步训练流程图

```mermaid
flowchart TD
    Start([GRPO训练步骤开始]) --> Load[加载batch数据]
    Load --> Gen[生成阶段]
    
    subgraph Generation["生成4个候选"]
        Gen --> G1[prompt 1]
        Gen --> G2[prompt 2]
        Gen --> G3[prompt 3]
        Gen --> G4[prompt 4]
        
        G1 --> V1[vLLM生成]
        G2 --> V2[vLLM生成]
        G3 --> V3[vLLM生成]
        G4 --> V4[vLLM生成]
        
        V1 --> C1[4个completions]
        V2 --> C2[4个completions]
        V3 --> C3[4个completions]
        V4 --> C4[4个completions]
    end
    
    C1 --> Reward[奖励计算]
    C2 --> Reward
    C3 --> Reward
    C4 --> Reward
    
    subgraph RewardCalc["奖励函数计算"]
        Reward --> R1[格式奖励]
        Reward --> R2[Top1奖励]
        Reward --> R3[顺序奖励]
        Reward --> R4[置信度奖励]
        Reward --> R5[多样性奖励]
        
        R1 --> Check1{格式正确?}
        Check1 -->|是| Score1[+2.0]
        Check1 -->|否| Score1N[-3.0]
        
        R2 --> Check2{Top1正确?}
        Check2 -->|是| Score2[+20.0]
        Check2 -->|否| Score2N[-10.0]
        
        R3 --> Check3{Top1正确?}
        Check3 -->|否| Score3Z[0.0]
        Check3 -->|是| Check3A{conf降序?}
        Check3A -->|是| Score3[+5.0]
        Check3A -->|否| Score3N[-8.0]
        
        R4 --> Check4{Top1正确?}
        Check4 -->|否| Score4Z[0.0]
        Check4 -->|是| Calc4[计算conf差异]
        Calc4 --> Score4[0-15分]
        
        R5 --> Check5{多样性比例}
        Check5 -->|≥75%| Score5H[+5.0]
        Check5 -->|25-75%| Score5M[0-3.0]
        Check5 -->|<25%| Score5L[-3.0]
        
        Score1 --> Sum[总分求和]
        Score1N --> Sum
        Score2 --> Sum
        Score2N --> Sum
        Score3 --> Sum
        Score3Z --> Sum
        Score3N --> Sum
        Score4 --> Sum
        Score4Z --> Sum
        Score5H --> Sum
        Score5M --> Sum
        Score5L --> Sum
    end
    
    Sum --> Policy[计算策略梯度]
    Policy --> Update[更新模型参数]
    Update --> Check{达到max_steps?}
    Check -->|否| Start
    Check -->|是| End([训练完成])
    
    style Score2 fill:#90ee90
    style Score2N fill:#ffcccc
    style End fill:#90ee90
```

#### 数据生成流程图

```mermaid
flowchart TD
    Start([数据生成开始]) --> Type{数据类型}
    
    Type -->|Q-Train| Q1[q_generate_data.py]
    Type -->|Warmup/RL| A1[align_generate_data.py]
    
    subgraph QGen["Q-Train数据生成"]
        Q1 --> Q2[读取JSON文件]
        Q2 --> Q3[遍历results数组]
        Q3 --> Q4[获取question]
        Q4 --> Q5[遍历agent_responses]
        
        Q5 --> Q6[提取agent信息]
        Q6 --> Q7[sanitize清理文本]
        Q7 --> Q8[format_input构建]
        Q8 --> Q9{构建input XML}
        Q9 --> Q10["&lt;|input|&gt;<br/>&lt;|question|&gt;...&lt;|/question|&gt;<br/>&lt;|agents|&gt;...&lt;|/agents|&gt;<br/>&lt;|/input|&gt;"]
        
        Q10 --> Q11[format_output构建]
        Q11 --> Q12{构建output XML}
        Q12 --> Q13["&lt;|answer|&gt;...&lt;|/answer|&gt;"]
        
        Q13 --> Q14[写入CSV行]
        Q14 --> Q15{还有agent?}
        Q15 -->|是| Q5
        Q15 -->|否| Q16{还有问题?}
        Q16 -->|是| Q3
        Q16 -->|否| Q17[生成CSV完成]
    end
    
    subgraph AGen["Warmup/RL数据生成"]
        A1 --> A2[读取JSON文件]
        A2 --> A3[遍历results数组]
        A3 --> A4[获取question]
        A4 --> A5[获取evaluation数组]
        
        A5 --> A6[提取所有agent评估]
        A6 --> A7[按conf降序排序]
        A7 --> A8[format_input构建]
        A8 --> A9{构建input XML}
        A9 --> A10["&lt;|input|&gt;<br/>&lt;|question|&gt;...&lt;|/question|&gt;<br/>&lt;|/input|&gt;"]
        
        A10 --> A11[format_output构建]
        A11 --> A12[遍历4个agent]
        A12 --> A13{构建output XML}
        A13 --> A14["&lt;|eval|&gt;<br/>&lt;|agent|&gt;<br/>&lt;|name|&gt;...&lt;|/name|&gt;<br/>&lt;|conf|&gt;...&lt;|/conf|&gt;<br/>&lt;|/agent|&gt; × 4<br/>&lt;|/eval|&gt;"]
        
        A14 --> A15[写入CSV行]
        A15 --> A16{还有问题?}
        A16 -->|是| A3
        A16 -->|否| A17[生成CSV完成]
    end
    
    Q17 --> Merge[合并多个CSV]
    A17 --> Merge
    Merge --> Final[merged_data.csv /<br/>align_merged_data.csv]
    Final --> End([数据生成完成])
    
    style Q17 fill:#e1f5ff
    style A17 fill:#e1f5ff
    style Final fill:#90ee90
```

#### 模型推理流程图

```mermaid
flowchart TD
    Start([推理开始]) --> Load[加载模型]
    Load --> CheckLora{是否有LoRA?}
    CheckLora -->|是| LoadLora[加载LoRA权重]
    CheckLora -->|否| LoadBase[仅加载基础模型]
    
    LoadLora --> Init[初始化vLLM]
    LoadBase --> Init
    
    Init --> GetInput[获取输入问题]
    GetInput --> BuildPrompt[构建prompt]
    
    subgraph PromptBuild["Prompt构建"]
        BuildPrompt --> AddSys[添加system prompt]
        AddSys --> AddUser[添加user content]
        AddUser --> Template[apply_chat_template]
    end
    
    Template --> Generate[vLLM生成]
    
    subgraph Generation["生成配置"]
        Generate --> SetTemp[temperature=0.7]
        SetTemp --> SetMax[max_tokens=512]
        SetMax --> SetStop[stop=eos_token]
    end
    
    SetStop --> Output[获取生成结果]
    Output --> Parse[解析XML输出]
    
    subgraph Parsing["XML解析"]
        Parse --> FindEval[查找eval标签]
        FindEval --> FindAgent[查找agent标签]
        FindAgent --> ExtractName[提取name]
        ExtractName --> ExtractConf[提取conf]
        ExtractConf --> CheckCount{agent数量=4?}
        CheckCount -->|否| ParseFail[解析失败]
        CheckCount -->|是| ParseSuccess[解析成功]
    end
    
    ParseSuccess --> GetLabel[获取标签答案]
    GetLabel --> Compare[比较Top1]
    
    Compare --> CheckTop1{Top1匹配?}
    CheckTop1 -->|是| Correct[正确+1]
    CheckTop1 -->|否| Wrong[错误]
    
    ParseFail --> FormatError[格式错误]
    
    Correct --> CheckMore{还有样本?}
    Wrong --> CheckMore
    FormatError --> CheckMore
    
    CheckMore -->|是| GetInput
    CheckMore -->|否| CalcMetrics[计算指标]
    
    CalcMetrics --> Top1Acc[Top1准确率]
    CalcMetrics --> FormatAcc[格式正确率]
    
    Top1Acc --> Report[生成评估报告]
    FormatAcc --> Report
    
    Report --> End([推理完成])
    
    style Correct fill:#90ee90
    style Wrong fill:#ffcccc
    style Report fill:#e1f5ff
```

### 2\.5 文本流程图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           整体训练流程架构                                    │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────┐
│   S3 存储    │
│ JSON数据源   │
└──────┬───────┘
       │
       ├─────────────────────────────────────────────────────────────┐
       │                                                             │
       ▼                                                             ▼
┌─────────────────────────────┐                    ┌─────────────────────────────┐
│  阶段1: Q-Train (SFT)       │                    │  阶段2: Warmup (SFT)        │
│  文件: q_train.py           │                    │  文件: warmup_train.py      │
├─────────────────────────────┤                    ├─────────────────────────────┤
│ 数据生成:                   │                    │ 数据生成:                   │
│  q_generate_data.py         │                    │  align_generate_data.py     │
│  ↓                          │                    │  ↓                          │
│ 输入格式:                   │                    │ 输入格式:                   │
│  <|input|>                  │                    │  <|input|>                  │
│    <|question|>问题         │                    │    <|question|>问题         │
│    <|agents|>Agent信息      │                    │  </|input|>                 │
│  </|input|>                 │                    │                             │
│  ↓                          │                    │ 输出格式:                   │
│ 输出格式:                   │                    │  <|eval|>                   │
│  <|answer|>答案</|answer|>  │                    │    <|agent|>                │
│  ↓                          │                    │      <|name|>Agent名        │
│ 基础模型:                   │                    │      <|conf|>0.xx           │
│  Qwen3-8B-4bit              │                    │    </|agent|> × 4           │
│  ↓                          │                    │  </|eval|>                  │
│ LoRA配置:                   │                    │  ↓                          │
│  r=32, alpha=32             │                    │ 加载模型:                   │
│  target: q/k/v/o/gate/up/   │                    │  q_lora_model/              │
│         down_proj           │                    │  ↓                          │
│  ↓                          │                    │ 训练配置:                   │
│ 训练参数:                   │                    │  batch_size: 8              │
│  batch_size: 8              │                    │  grad_accum: 8              │
│  grad_accum: 4              │                    │  max_steps: 15              │
│  epochs: 5                  │                    │  lr: 1e-4 (降低)            │
│  lr: 2e-4                   │                    │  ↓                          │
│  ↓                          │                    │ 学习目标:                   │
│ 学习目标:                   │                    │  • 理解评估任务格式         │
│  • 基础问答能力             │                    │  • 学习4个Agent输出         │
│  • Agent回答模式            │                    │  • 置信度分配规则           │
│  ↓                          │                    │  • 降序排列要求             │
└──────────┬──────────────────┘                    └──────────┬──────────────────┘
           │                                                  │
           ▼                                                  │
    ┌─────────────┐                                          │
    │ q_lora_model│ ─────────────────────────────────────────┘
    └─────────────┘                                          │
                                                             ▼
                                                      ┌─────────────────┐
                                                      │ warmup_lora_model│
                                                      └────────┬─────────┘
                                                              │
                    ┌─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  阶段3: RL-Train (GRPO强化学习)                                              │
│  文件: rl_train.py                                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │  子阶段3.1: Balance Batch预训练                                │        │
│  ├────────────────────────────────────────────────────────────────┤        │
│  │  数据准备:                                                     │        │
│  │   create_balanced_pretrain_dataset()                          │        │
│  │   ├─ 统计各Agent类别样本数                                    │        │
│  │   ├─ 每类均匀采样N条 (PRETRAIN_SAMPLES_PER_CLASS)             │        │
│  │   └─ 打乱生成均衡数据集                                       │        │
│  │   ↓                                                            │        │
│  │  加载模型: warmup_lora_model/                                 │        │
│  │   ↓                                                            │        │
│  │  GRPO配置:                                                     │        │
│  │   • num_generations: 4 (每prompt生成4个候选)                  │        │
│  │   • batch_size: 4                                             │        │
│  │   • grad_accum: 4                                             │        │
│  │   • lr: 5e-5 (较大学习率)                                     │        │
│  │   • epochs: 1-3                                               │        │
│  │   • vLLM快速推理                                              │        │
│  │   ↓                                                            │        │
│  │  奖励函数 (多维度):                                            │        │
│  │   ┌──────────────────────────────────────────────────┐        │        │
│  │   │ 1. reward_format_and_count (+2/-3)              │        │        │
│  │   │    • 唯一eval块                                 │        │        │
│  │   │    • 恰好4个agent                               │        │        │
│  │   │    • name/conf完整且合法                        │        │        │
│  │   ├──────────────────────────────────────────────────┤        │        │
│  │   │ 2. reward_rank_prefix_accuracy (+20/-10)        │        │        │
│  │   │    • Top1正确: +20 (核心奖励)                   │        │        │
│  │   │    • Top1错误: -10 (强负反馈)                   │        │        │
│  │   ├──────────────────────────────────────────────────┤        │        │
│  │   │ 3. reward_conf_order_sanity (+5/-8)             │        │        │
│  │   │    • 仅Top1正确时检查                           │        │        │
│  │   │    • conf严格降序: +5                           │        │        │
│  │   │    • 违反降序: -8                               │        │        │
│  │   ├──────────────────────────────────────────────────┤        │        │
│  │   │ 4. reward_conf_value_match (0-15分)             │        │        │
│  │   │    • 仅Top1正确时评估                           │        │        │
│  │   │    • Top1 conf准确性: 最高10分                  │        │        │
│  │   │    • 相邻conf差距≥0.05: +5分                    │        │        │
│  │   │    • 差距<0.02: -5分                            │        │        │
│  │   ├──────────────────────────────────────────────────┤        │        │
│  │   │ 5. reward_output_diversity (+5/-3)              │        │        │
│  │   │    • 多样性≥75%: +5                             │        │        │
│  │   │    • 多样性<25%: -3                             │        │        │
│  │   └──────────────────────────────────────────────────┘        │        │
│  │   ↓                                                            │        │
│  │  输出: grpo_pretrain_model/                                    │        │
│  └────────────────────────────────────────────────────────────────┘        │
│                              │                                              │
│                              ▼                                              │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │  子阶段3.2: 全量RL训练                                         │        │
│  ├────────────────────────────────────────────────────────────────┤        │
│  │  数据: 完整训练集 (align_merged_data.csv)                     │        │
│  │   ↓                                                            │        │
│  │  加载模型: grpo_pretrain_model/                               │        │
│  │   ↓                                                            │        │
│  │  GRPO配置:                                                     │        │
│  │   • num_generations: 4                                        │        │
│  │   • batch_size: 4                                             │        │
│  │   • grad_accum: 4                                             │        │
│  │   • lr: 5e-6 (小学习率精调)                                   │        │
│  │   • max_steps: 100                                            │        │
│  │   ↓                                                            │        │
│  │  使用相同的5个奖励函数                                         │        │
│  │   ↓                                                            │        │
│  │  输出: grpo_model/ (最终模型)                                  │        │
│  └────────────────────────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  阶段4: 评估 (Evaluation)                                                    │
│  文件: rl_eval.py / q_eval.py                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  加载模型: grpo_model/ (或任意checkpoint)                                   │
│   ↓                                                                         │
│  vLLM推理配置:                                                              │
│   • temperature: 0.7                                                        │
│   • max_tokens: 512                                                         │
│   • stop: eos_token                                                         │
│   ↓                                                                         │
│  评估指标:                                                                  │
│   ┌─────────────────────────────────────────────────────────┐              │
│   │ • Top1准确率: 预测最佳Agent是否与标签一致               │              │
│   │ • 格式正确率: 输出是否符合XML格式要求                   │              │
│   └─────────────────────────────────────────────────────────┘              │
│   ↓                                                                         │
│  输出: 评估报告 (准确率统计)                                                │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│                           数据流转详细架构                                    │
└─────────────────────────────────────────────────────────────────────────────┘

S3数据源 (JSON)
  │
  ├─── Q-Train数据流 ────────────────────────────────────────┐
  │                                                          │
  │    download_from_s3(bucket, key)                         │
  │              ↓                                           │
  │    local_file.json                                       │
  │              ↓                                           │
  │    q_generate_data.generate_data()                       │
  │              ↓                                           │
  │    ┌─────────────────────────────────────┐              │
  │    │ 处理逻辑:                           │              │
  │    │  • sanitize(): 清理\r\n\t           │              │
  │    │  • format_input(): 构建input XML    │              │
  │    │  • format_output(): 构建output XML  │              │
  │    │  • 每个Agent-问题对生成一条样本    │              │
  │    └─────────────────────────────────────┘              │
  │              ↓                                           │
  │    generated_data.csv                                    │
  │              ↓                                           │
  │    多文件合并 → merged_data.csv                          │
  │              ↓                                           │
  │    prepare_csv_xml_dataset()                             │
  │              ↓                                           │
  │    Dataset.from_list([{user_text, assistant_text}])     │
  │              ↓                                           │
  │    formatting_func() → chat_template                     │
  │              ↓                                           │
  │    SFTTrainer训练                                        │
  │                                                          │
  └──────────────────────────────────────────────────────────┘

  │
  ├─── Warmup/RL数据流 ──────────────────────────────────────┐
  │                                                          │
  │    download_from_s3(bucket, key)                         │
  │              ↓                                           │
  │    local_file.json                                       │
  │              ↓                                           │
  │    align_generate_data.generate_data()                   │
  │              ↓                                           │
  │    ┌─────────────────────────────────────┐              │
  │    │ 处理逻辑:                           │              │
  │    │  • format_input(): 仅问题           │              │
  │    │  • format_output(): 评估结果        │              │
  │    │  • 按conf降序排列Agent              │              │
  │    │  • 确保包含全部4个Agent             │              │
  │    └─────────────────────────────────────┘              │
  │              ↓                                           │
  │    align_generated_data.csv                              │
  │              ↓                                           │
  │    多文件合并 → align_merged_data.csv                    │
  │              ↓                                           │
  │    prepare_csv_xml_dataset()                             │
  │              ↓                                           │
  │    Dataset.from_list([{prompt, answer}])                │
  │              ↓                                           │
  │    ┌─ Warmup: formatting_func() → SFTTrainer            │
  │    │                                                     │
  │    └─ RL: 直接用于GRPOTrainer                           │
  │           ↓                                              │
  │       每个prompt生成4个候选                              │
  │           ↓                                              │
  │       5个奖励函数计算分数                                │
  │           ↓                                              │
  │       GRPO优化策略                                       │
  │                                                          │
  └──────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│                           模型演进路径                                        │
└─────────────────────────────────────────────────────────────────────────────┘

Qwen3-8B-unsloth-bnb-4bit (基础模型)
         │
         │ + LoRA (r=32, alpha=32)
         │   SFT训练 (5 epochs, lr=2e-4)
         ▼
    q_lora_model/
         │ 能力: 基础问答、Agent回答模式
         │
         │ + 继续LoRA训练
         │   SFT训练 (15 steps, lr=1e-4)
         ▼
    warmup_lora_model/
         │ 能力: + 评估格式、4个Agent输出、置信度分配
         │
         │ + GRPO强化学习
         │   均衡数据 (每类N条, lr=5e-5)
         ▼
    grpo_pretrain_model/
         │ 能力: + 均衡的Agent选择分布
         │
         │ + GRPO强化学习
         │   全量数据 (100 steps, lr=5e-6)
         ▼
    grpo_model/ (最终模型)
         │ 能力: + 精准的Top1选择、置信度优化
         │
         ▼
    生产部署
```

## 2\. 训练流程

### 2\.1 Q-Train阶段（SFT知识学习）

**文件**: `q_train.py`

**目标**: 让模型学习基础的问答能力，理解各Agent的回答模式。

**训练方式**:

- 使用SFT（Supervised Fine-Tuning）训练
- 基础模型: Qwen3-8B-unsloth-bnb-4bit（4bit量化）
- LoRA配置: r=32, alpha=32, 目标模块包括q/k/v/o\_proj和gate/up/down\_proj
- 训练参数:
  - batch\_size: 8
  - gradient\_accumulation: 4
  - epochs: 5
  - learning\_rate: 2e-4

**数据格式**:

- 输入: `<|input|><|question|>问题<|/question|><|agents|>...<|/agents|><|/input|>`
- 输出: `<|answer|>答案<|/answer|>`

**数据生成**: `q_generate_data.py` \- 从JSON格式转换为CSV训练数据

**输出**: `q_lora_model/` \- 保存的LoRA权重

### 2\.2 Warmup阶段（学习目标任务格式）

**文件**: `warmup_train.py`

**目标**: 让模型学习Agent评估任务的输出格式，理解如何为4个Agent分配置信度。

**训练方式**:

- 基于q\_train的输出继续SFT训练
- 加载模型: `q_lora_model/`
- 训练参数:
  - batch\_size: 8
  - gradient\_accumulation: 8
  - max\_steps: 15
  - epochs: 1
  - learning\_rate: 1e-4（降低学习率）

**数据格式**:

- 输入: 问题 + 各Agent历史回答
- 输出: `<|eval|><|agent|><|name|>xxx<|/name|><|conf|>0.xx<|/conf|><|/agent|>...<|/eval|>`
- 要求: 必须包含全部4个Agent，conf为0-1之间的置信度，按置信度降序排列

**数据生成**: `align_generate_data.py` \- 生成Agent评估格式的训练数据

**输出**: `warmup_lora_model/` \- 保存的LoRA权重

### 2\.3 RL-Train阶段（分步骤强化学习）

**文件**: `rl_train.py`

**目标**: 通过强化学习优化模型的Agent选择能力，重点提升Top1准确率。

**分阶段训练策略**:

#### 阶段1: Balance Batch预训练

- **目的**: 解决数据不均衡问题，让模型学习各Agent的基础分布
- **数据**: 从每个Agent类别均匀采样（如每类10-50条）
- **参数**:
  - learning\_rate: 5e-5（较大学习率快速学习）
  - epochs: 1-3
  - 环境变量: `PRETRAIN_SAMPLES_PER_CLASS`, `PRETRAIN_EPOCHS`
- **输出**: `grpo_pretrain_model/`

#### 阶段2: 全量RL训练

- **目的**: 在均衡基础上用全量数据精细优化
- **数据**: 使用完整训练集
- **参数**:
  - learning\_rate: 5e-6（小学习率精调）
  - max\_steps: 100
  - 基于阶段1的checkpoint继续训练
- **输出**: `grpo_model/`

**GRPO训练配置**:

- 使用GRPO（Group Relative Policy Optimization）算法
- 基于warmup\_lora\_model继续训练
- 启用vLLM快速推理加速
- 训练参数:
  - num\_generations: 4（每个prompt生成4个候选）
  - batch\_size: 4
  - gradient\_accumulation: 4

**奖励函数设计**（多维度强化）:

1. **格式奖励** (`reward_format_and_count`): +2.0/-3.0
   - 必须输出唯一的`<|eval|>...</|/eval|>`块
   - 必须包含恰好4个Agent
   - 每个Agent必须有name和conf，conf∈\[0,1\]
2. **排序奖励** (`reward_rank_prefix_accuracy`): +20.0/-10.0
   - Top1准确：+20.0（核心奖励）
   - Top1错误：-10.0（强负反馈）
3. **置信度顺序奖励** (`reward_conf_order_sanity`): +5.0/-8.0
   - 仅在Top1正确时检查
   - conf必须严格降序排列
   - 违反降序：-8.0
4. **置信度值匹配** (`reward_conf_value_match`): 0-15分
   - 仅在Top1正确时评估
   - Top1 conf准确性：最高10分
   - 相邻conf差距≥0.05：+5分
   - 差距\<0.02：-5分
5. **输出多样性** (`reward_output_diversity`): +5.0/-3.0
   - 鼓励不同样本的Top1有多样性
   - 多样性≥75%：+5.0
   - 多样性\<25%：-3.0

**预训练阶段**:

- **目的**: 通过均衡采样解决数据不均衡，避免模型偏向某个Agent
- **实现**: `create_balanced_pretrain_dataset`函数
  - 统计各Agent类别的样本数
  - 从每个类别均匀采样固定数量（如10-50条）
  - 打乱顺序生成均衡数据集
- **配置**: 
  - 环境变量: `PRETRAIN_SAMPLES_PER_CLASS`（每类样本数，0表示跳过预训练）
  - 环境变量: `PRETRAIN_EPOCHS`（预训练轮数）
  - 学习率: 5e-5（比全量训练大10倍，快速学习基础分布）
- **输出**: `grpo_pretrain_model/`

**全量训练阶段**:

- **目的**: 在均衡基础上用完整数据集精细优化
- **数据**: 使用全部训练样本
- **配置**:
  - 学习率: 5e-6（小学习率避免过拟合）
  - 加载预训练checkpoint继续训练
- **输出**: `grpo_model/` \- 最终训练的模型

### 2\.4 评估阶段

**文件**: `rl_eval.py`, `q_eval.py`

**评估指标**:

- **Top1准确率**: 预测的最佳Agent是否与标签一致
- **格式正确率**: 输出是否符合要求的XML格式

**评估方式**:

- 使用vLLM快速推理
- temperature=0.7, max\_tokens=512
- 支持LoRA权重加载评估

**环境变量**:

- `EVAL_ONLY=1`: 仅评估模式
- `EVAL_MODEL_PATH`: 评估的模型路径
- `EVAL_LORA_PATH`: LoRA权重路径
- `EVAL_CSV_PATH`: 评估数据CSV
- `EVAL_SAMPLES`: 评估样本数量

## 3\. 数据生成逻辑

### 3\.1 Q-Train数据生成 (`q_generate_data.py`)

**输入**: JSON格式的问答数据

```json
{
  "results": [
    {
      "question": "...",
      "agent_responses": [
        {
          "agent_name": "...",
          "description": "...",
          "answer": "..."
        }
      ]
    }
  ]
}
```

**输出**: CSV格式

- input列: `<|input|><|question|>...<|/question|><|agents|>...<|/agents|><|/input|>`
- output列: `<|answer|>...<|/answer|>`

**处理逻辑**:

- 清理文本中的换行符、制表符
- 为每个Agent-问题对生成一条训练样本
- 格式化为XML标签结构

### 3\.2 Warmup/RL数据生成 (`align_generate_data.py`)

**输入**: 包含evaluation字段的JSON数据

```json
{
  "results": [
    {
      "question": "...",
      "evaluation": [
        {
          "agent_name": "...",
          "conf": 0.xx
        }
      ]
    }
  ]
}
```

**输出**: CSV格式

- input列: `<|input|><|question|>...<|/question|><|/input|>`
- output列: `<|eval|><|agent|><|name|>...<|/name|><|conf|>...<|/conf|><|/agent|>...<|/eval|>`

**处理逻辑**:

- 按置信度降序排列Agent
- 确保输出包含全部4个Agent
- 格式化为标准的评估输出格式

### 3\.3 数据下载与合并

**S3集成** (`s3_utils.py`):

- 从S3下载训练数据JSON文件
- 环境变量: `LLM_S3_BUCKET`, `LLM_S3_KEYS_TRAIN`
- 支持多文件下载和合并

**合并逻辑**:

- 将多个JSON文件分别转换为CSV
- 使用pandas合并所有CSV为单一训练文件
- 输出: `merged_data.csv` 或 `align_merged_data.csv`

## 4\. 关键技术点

### 4\.1 模型架构

- 基础模型: Qwen3-8B
- 量化: 4bit/16bit（使用unsloth加速）
- 微调方法: LoRA (Low-Rank Adaptation)
- 推理加速: vLLM

### 4\.2 训练策略

- 渐进式训练: SFT → Warmup → RL
- 学习率递减: 2e-4 → 1e-4 → 5e-6
- 梯度累积: 提高有效batch size
- Checkpoint保存: 每个阶段独立保存

### 4\.3 强化学习优化

- GRPO算法: 组相对策略优化
- 多候选生成: 每个prompt生成4个候选答案
- 多维度奖励: 格式、排序、置信度、多样性
- 强负反馈: Top1错误给予-10分惩罚

### 4\.4 评估与调试

- 实时评估: 训练过程中定期评估
- 调试打印: `debug_print_reward`函数输出详细信息
- 均衡采样: 预训练阶段确保各类样本均衡

## 5\. 环境配置

**依赖包** (`requirements.txt`):

- unsloth: 模型加速库
- transformers: HuggingFace模型库
- trl: 强化学习训练库
- vllm: 快速推理引擎
- modelscope: 模型下载
- boto3: S3访问

**环境变量** (`.env`):

- `LLM_S3_BUCKET`: S3存储桶
- `LLM_S3_KEYS_TRAIN`: 训练数据S3路径（逗号分隔）
- `EVAL_ONLY`: 是否仅评估模式
- `PRETRAIN_SAMPLES_PER_CLASS`: 预训练每类样本数
- `PRETRAIN_EPOCHS`: 预训练轮数

## 6\. 使用流程

### 6\.1 完整训练流程

```bash
# 1. Q-Train: SFT基础知识学习
python q_train.py

# 2. Warmup: 学习任务格式
python warmup_train.py

# 3. RL-Train阶段1: Balance Batch预训练
PRETRAIN_SAMPLES_PER_CLASS=20 PRETRAIN_EPOCHS=2 python rl_train.py

# 4. RL-Train阶段2: 全量RL训练
python rl_train.py

# 5. 评估
EVAL_ONLY=1 EVAL_MODEL_PATH=grpo_model python rl_train.py
```

### 6\.2 仅评估

```bash
python rl_eval.py  # 或 q_eval.py
```

### 6\.3 数据生成

```bash
python q_generate_data.py
python align_generate_data.py
```

## 7\. 输出文件结构

```
.
├── q_lora_model/              # Q-Train输出
├── warmup_lora_model/         # Warmup输出
├── grpo_model/                # RL-Train最终输出
├── grpo_pretrain_model/       # RL预训练输出（可选）
├── merged_data.csv            # Q-Train合并数据
├── align_merged_data.csv      # Warmup/RL合并数据
└── docs/
    └── 技术报告.md            # 本文档
```

## 8\. 总结

本系统通过四阶段渐进式训练实现了高效的多Agent路由：

1. **Q-Train**: 学习基础问答知识
2. **Warmup**: 适应目标任务格式
3. **RL-Train阶段1**: Balance Batch预训练解决数据不均衡
4. **RL-Train阶段2**: 全量数据强化学习精细优化

核心创新点：

- 分步骤训练降低学习难度
- **均衡采样预训练**避免模型偏向某个Agent
- **两阶段RL训练**：先均衡后全量，兼顾稳定性和性能
- 多维度奖励函数精细化优化
- Top1准确率为核心优化目标
- 强负反馈机制避免错误选择
- vLLM加速提升训练效率