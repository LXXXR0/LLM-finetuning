# Decision Model + Knowledge Alignment 融合方案

## 问题分析

### 当前痛点

**Decision Model（决策模型）**：
- ✅ 快速路由（82ms 延迟）
- ✅ 高准确率（82.78%）
- ❌ 无知识沉淀 - 只做路由，不了解各 Agent 的具体知识
- ❌ 依赖外部 Agent 回答 - 无法直接生成答案

**align_RL（知识对齐训练）**：
- ✅ 知识注入 - 通过 SFT + RL 训练注入领域知识
- ✅ Self-Distillation - OPSD 方法让模型自我学习
- ❌ 无路由能力 - 不能智能分配问题到不同 Agent
- ❌ 较慢的推理速度 - 需要生成完整回答

## 融合方案

### 方案架构

```
┌─────────────────────────────────────────────────────────────┐
│                    知识增强决策模型                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Stage 1: Knowledge Foundation (知识基础层)                   │
│  ────────────────────────────────────────────               │
│  align_RL SFT/OPSD 训练 → 领域知识注入                         │
│                                                              │
│              ↓                                               │
│                                                              │
│  Stage 2: Decision Head (决策头)                             │
│  ────────────────────────────────────────────               │
│  FastDecisionModel LoRA + Scoring Head                       │
│                                                              │
│              ↓                                               │
│                                                              │
│  Stage 3: Joint Optimization (联合优化)                       │
│  ────────────────────────────────────────────               │
│  多任务学习：知识预测 + 路由决策                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 三种实现路径

---

## 方案 1: Pipeline 级联（简单可行）

**思路**：先训练知识模型，再训练决策头

```python
# 阶段 1: 使用 align_RL 注入知识
# 在 OPSD 数据上训练 SFT/OPSD 模型
python align_RL/OPSD/opsd_train.py \
  --model_name unsloth/Qwen3.5-0.8B \
  --output_dir qwen-knowledge-base \
  --num_train_epochs 3

# 阶段 2: 加载知识模型，训练决策头
# 使用 FastDecisionModel 冻结知识层，只训练决策头
python decision_train.py \
  --base_model qwen-knowledge-base \
  --dataset data/opsd \
  --output_dir qwen-knowledge-decision
```

**优点**：
- 实现简单，无需修改训练代码
- 知识和决策解耦
- 可分阶段调试

**缺点**：
- 知识和决策可能冲突
- 两阶段训练，未联合优化

---

## 方案 2: 多任务联合训练（推荐）

**思路**：同时训练知识预测和路由决策

### 数据格式设计

```json
{
  "id": "opsd-001",
  "state": "番茄能量兑换入口",
  
  // 任务 1: 路由决策
  "route_task": {
    "type": "decision",
    "questions": {
      "route": {
        "type": "choice",
        "criteria": {
          "mai-mai": "麦麦e学...",
          "standard-qa": "麦麦智库...",
          "NABIT": "餐厅营运...",
          "dfs": "DFS系统..."
        }
      }
    },
    "gold": {"route": "standard-qa"}
  },
  
  // 任务 2: 知识预测
  "knowledge_task": {
    "type": "generation",
    "instruction": "解释番茄能量兑换的流程",
    "output": "番茄能量可以通过麦麦e学平台的积分商城进行兑换..."
  }
}
```

### 训练代码架构

```python
import torch
from unsloth import FastDecisionModel
from trl import SFTTrainer

class JointDecisionKnowledgeTrainer:
    """
    联合训练：决策头 + 知识生成
    """
    
    def __init__(self, model, tokenizer, decision_weight=0.7, knowledge_weight=0.3):
        self.model = model
        self.tokenizer = tokenizer
        
        # 决策头（来自 FastDecisionModel）
        self.decision_head = DecisionHead(
            input_dim=model.config.hidden_size,
            num_questions=len(questions)
        )
        
        # 权重平衡
        self.decision_weight = decision_weight
        self.knowledge_weight = knowledge_weight
    
    def compute_loss(self, batch):
        # 前向传播
        hidden_states = self.model(
            input_ids=batch["input_ids"],
            attention_mask=batch["attention_mask"]
        ).last_hidden_state
        
        # Loss 1: 决策损失
        decision_loss = self.compute_decision_loss(
            hidden_states, 
            batch["route_task"]
        )
        
        # Loss 2: 知识生成损失
        knowledge_loss = self.compute_knowledge_loss(
            hidden_states,
            batch["knowledge_task"]
        )
        
        # 联合损失
        total_loss = (
            self.decision_weight * decision_loss + 
            self.knowledge_weight * knowledge_loss
        )
        
        return total_loss, {
            "decision_loss": decision_loss.item(),
            "knowledge_loss": knowledge_loss.item()
        }
    
    def compute_decision_loss(self, hidden_states, route_task):
        """
        使用 FastDecisionModel 的 scoring head
        """
        # 提取 [CLS] 或最后一个 token 的 hidden state
        pooled = hidden_states[:, -1, :]
        
        # 对每个问题进行分类
        questions = route_task["questions"]
        losses = []
        
        for q_name, q_spec in questions.items():
            # Scoring head 输出各选项的分数
            logits = self.decision_head(pooled, q_name)
            
            # Cross-entropy loss
            target = route_task["gold"][q_name]
            loss = F.cross_entropy(logits, target)
            losses.append(loss)
        
        return torch.stack(losses).mean()
    
    def compute_knowledge_loss(self, hidden_states, knowledge_task):
        """
        使用标准的语言模型损失
        """
        # 生成任务的 teacher forcing
        outputs = self.model(
            input_ids=knowledge_task["input_ids"],
            labels=knowledge_task["labels"]
        )
        
        return outputs.loss
```

### 训练脚本

```bash
# 联合训练
CUDA_VISIBLE_DEVICES=1 python joint_train.py \
  --model unsloth/Qwen3.5-0.8B \
  --dataset data/opsd_with_knowledge.jsonl \
  --decision_weight 0.7 \
  --knowledge_weight 0.3 \
  --epochs 3 \
  --lr 2e-4
```

**优点**：
- 知识和决策相互增强
- 单次训练，端到端优化
- 决策模型可以利用内部知识

**缺点**：
- 需要修改训练代码
- 数据准备复杂（需要同时有路由标注和知识标注）

---

## 方案 3: OPSD + Decision 蒸馏（创新方案）

**思路**：用 OPSD 的 self-distillation 方法训练决策模型

### 核心创新

OPSD 的 teacher-student 框架可以改造为：
- **Teacher**：看到问题 + 正确答案 + 知识上下文
- **Student（决策模型）**：只看到问题，学习预测路由

```python
class OPSDDecisionTrainer:
    """
    On-Policy Self-Distillation for Decision Models
    """
    
    def __init__(self, model, tokenizer):
        self.student = model  # Decision model
        self.teacher = self.create_teacher(model)
    
    def create_teacher(self, student_model):
        """
        Teacher = Student + 知识上下文
        """
        teacher = copy.deepcopy(student_model)
        
        # 可选：固定 teacher (fixed_teacher)
        # 或使用 EMA teacher
        for param in teacher.parameters():
            param.requires_grad = False
        
        return teacher
    
    def distill_step(self, batch):
        """
        Self-distillation: Teacher 引导 Student
        """
        # Student: 只看 state
        student_logits = self.student(
            input_ids=batch["state_ids"],
            decision_mode=True  # 只输出路由分数
        )
        
        # Teacher: 看 state + knowledge + gold_answer
        teacher_context = self.build_teacher_context(
            state=batch["state"],
            knowledge=batch["agent_knowledge"],  # 各 Agent 的知识库
            gold_answer=batch["gold_route"]
        )
        
        with torch.no_grad():
            teacher_logits = self.teacher(
                input_ids=teacher_context,
                decision_mode=True
            )
        
        # KL 散度蒸馏
        loss = F.kl_div(
            F.log_softmax(student_logits, dim=-1),
            F.softmax(teacher_logits, dim=-1),
            reduction="batchmean"
        )
        
        return loss
```

### 训练流程

```
┌─────────────────────────────────────────────────┐
│  OPSD Decision Training Pipeline                │
├─────────────────────────────────────────────────┤
│                                                  │
│  1. SFT Warmup (知识预热)                        │
│     python sft_train.py → base_knowledge_model  │
│                                                  │
│  2. OPSD Self-Distillation (决策蒸馏)            │
│     - Teacher: base_knowledge_model + 知识      │
│     - Student: decision_head only               │
│     python opsd_decision_train.py               │
│                                                  │
│  3. Decision Fine-tuning (决策精调)              │
│     - 冻结知识层                                 │
│     - 只训练 decision head                      │
│     python decision_train.py                    │
│                                                  │
└─────────────────────────────────────────────────┘
```

**优点**：
- 结合了 OPSD 的高效性和 Decision Model 的快速推理
- Teacher 可以利用知识库引导路由
- 8-12× 更少的生成 token

**缺点**：
- 需要实现新的 trainer
- 复杂度最高

---

## 推荐实施路线

### Phase 1: 快速验证（方案 1）

```bash
# 1. 使用现有 align_RL 训练知识模型
cd /home/jovyan/mcd_finetuing_forrooter/mcd_finetuning/align_RL/OPSD
bash scripts/run_opsd.sh  # 或 run_sft.sh

# 2. 使用知识模型作为 base，训练决策头
cd /home/jovyan/mcd_finetuing_forrooter/mcd_finetuning/decision
CUDA_VISIBLE_DEVICES=1 \
  DECISION_MODEL_NAME=../align_RL/OPSD/output/opsd_model \
  DECISION_DATASET=data/opsd \
  .venv/bin/python decision_train.py
```

### Phase 2: 数据准备（方案 2 前置）

```python
# 构建联合训练数据
import json

def build_joint_dataset(opsd_data, knowledge_base):
    """
    合并 OPSD 数据 + Agent 知识库
    """
    joint_data = []
    
    for sample in opsd_data:
        route = sample["gold"]["route"]["label"]
        
        joint_sample = {
            "id": sample["id"],
            "state": sample["state"],
            
            # 决策任务
            "route_task": {
                "questions": json.loads(sample["questions"]),
                "gold": json.loads(sample["gold"])
            },
            
            # 知识任务（从对应 Agent 的知识库中提取）
            "knowledge_task": {
                "instruction": sample["state"],
                "output": knowledge_base[route].get_response(sample["state"])
            }
        }
        
        joint_data.append(joint_sample)
    
    return joint_data
```

### Phase 3: 联合训练（方案 2）

实现 `joint_train.py`，使用多任务损失。

### Phase 4: 创新优化（方案 3）

实现 OPSD + Decision 蒸馏框架。

---

## 预期效果

| 方案 | 知识沉淀 | 路由准确率 | 推理延迟 | 实现难度 |
|------|----------|------------|----------|----------|
| 现有 Decision | ❌ | 82.78% | 82ms | ✅ 已完成 |
| 方案 1 Pipeline | ⚠️ 部分 | ~80% | 85ms | ⭐ 简单 |
| 方案 2 Joint | ✅ | ~85% | 90ms | ⭐⭐ 中等 |
| 方案 3 OPSD | ✅✅ | ~87% | 85ms | ⭐⭐⭐ 复杂 |

---

## 立即可执行的操作

```bash
# 1. 准备知识数据
# 提取各 Agent 的知识库文本
python extract_agent_knowledge.py \
  --agent mai-mai \
  --output data/knowledge/mai-mai.jsonl

# 2. 训练知识基础模型
cd ../align_RL/OPSD
python opsd_train.py \
  --model_name unsloth/Qwen3.5-0.8B \
  --dataset opsd_with_knowledge \
  --output_dir qwen-opsd-knowledge

# 3. 在知识模型上训练决策头
cd ../../decision
CUDA_VISIBLE_DEVICES=1 \
  DECISION_MODEL_NAME=../align_RL/OPSD/qwen-opsd-knowledge \
  DECISION_DATASET=data/opsd \
  DECISION_SAVE_DIR=qwen-knowledge-decision \
  .venv/bin/python decision_train.py
```
