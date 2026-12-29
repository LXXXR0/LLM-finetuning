# Decision 路由模型：各阶段模型配置（model_config）

> 配套文档：`decision-report.md`（过程和结果）、`data_quality/iteration.csv`（各版本指标表）。
> 本文只讲**配置**：模型结构、训练参数、数据配置、每个阶段与上一阶段的区别、各模型文件的差异、使用时的注意事项。
> 数字来源：模型目录里的 `adapter_config.json`、`unsloth_decision_config.json`、`joint_head_config.json`，检查点里的 `training_args.bin`、`trainer_state.json`，各阶段的训练日志；已删除的版本（v2 到 v5）的配置来自当时的运行记录，已标注。
> 状态日期：2026-12-13。目录 `decision/`。

## 0. 模型家谱

```
unsloth/Qwen3.5-0.8B（基座，冻结，4 位量化加载）
 └─ qwen-decisions-opsd                原模型：opsd 数据，3 个 epoch，学习率 2e-4
     ├─ qwen-decision-opsd-error       阶段 1：只用错误数据，2 个 epoch，学习率 5e-5
     │   ├─ qwen-decisions-opsd-A      实验 A：错误 + opsd×5，1 个 epoch；2026-12-02 上线
     │   │   ├─ v6_fromA               v6：线上比例，5 个 epoch
     │   │   ├─ v7a / v7b              v7：中性比例，5 个 epoch
     │   │   │   └─ qwen-decisions-opsd-B   = v7b 第 3 个 epoch（选定版本）
     │   │   └─ abl_*                  消融（6 组，各 1 个 epoch）
     │   ├─ mixed3（已删）、实验 C（已删） 阶段 1 之后的另两个混合训练
     ├─ expB_orig_mixed5               实验 B：原模型 + 错误 + opsd×5，1 个 epoch
     └─ v6_orig                        v6：起点原模型，5 个 epoch
```
所有模型都是"基座 + LoRA 适配器 + 打分头"，**结构完全相同，只有权重不同**。

## 1. 共用的结构配置（所有阶段都一样）

### 1.1 基座模型
| 项目 | 值 |
|---|---|
| 名称 | `unsloth/Qwen3.5-0.8B`（本地缓存 `~/.cache/huggingface/hub/models--unsloth--Qwen3.5-0.8B/snapshots/23c69c53358a07516b5827588b3fdb12ae78fd65`） |
| 架构类 | `Qwen3_5ForConditionalGeneration`（多模态类，本任务只用文本部分），`model_type: qwen3_5` |
| 文本部分 | 隐藏维度 1024；24 层（6 层完整注意力 + 18 层线性注意力，每 4 层一个完整注意力）；注意力头 8，KV 头 2，头维度 256；MLP 中间维度 3584；词表 248320；最大位置 262144；`tie_word_embeddings: true`；权重 bfloat16 |
| 线性注意力 | 16 个 value 头、16 个 key 头，key 和 value 头维度 128，卷积核 4 |
| 总参数 | 约 699,244,100（含打分头和 LoRA，训练日志里的数字） |
| 加载精度 | 4 位量化加载（`load_in_4bit=True`），基座权重冻结，只训练 LoRA 和打分头 |
| 本地文件 | 单个 `model.safetensors`（约 1.7GB）、`tokenizer.json`、`chat_template.jinja` 等；训练和推理都必须有这份缓存（离线时设 `HF_HUB_OFFLINE=1`） |

### 1.2 LoRA 适配器（`adapter_config.json`，所有模型相同）
| 项目 | 值 |
|---|---|
| `peft_type` / `task_type` | LORA / CAUSAL_LM；PEFT 版本 0.21.2 |
| 秩 `r` / `lora_alpha` / `lora_dropout` / `bias` | 16 / 16 / 0 / none |
| `use_rslora` / `use_dora` / `lora_bias` / `init_lora_weights` | False / False / False / True |
| 作用的模块（`target_modules`，正则） | 语言模型部分的注意力和 MLP 线性层：`qkv`、`proj`、`linear_fc1`、`linear_fc2`、`out_proj`、`in_proj_qkv`、`in_proj_z`、`in_proj_b`、`in_proj_a`、`gate_proj`、`up_proj`、`down_proj`、`q_proj`、`k_proj`、`v_proj`、`o_proj`（视觉部分不加） |
| 适配器张量 | 372 个，**10,822,656 参数**，全部 float32，文件 `adapter_model.safetensors` 43,346,432 字节 |
| `base_model_name_or_path` | 原模型写的是本地缓存的完整路径；之后所有模型写的是 `unsloth/Qwen3.5-0.8B`（模型名，靠本地缓存或联网解析；换机器时要改成本地路径或确保缓存存在） |
| `auto_mapping` | `Qwen3_5ForConditionalGeneration`，`unsloth_fixed: true` |

### 1.3 打分头（`joint_head_config.json`，所有模型相同）
| 项目 | 值 |
|---|---|
| 布局 | `clef`（`unsloth_decision_config.json` 里的 `layout`） |
| `hidden_size` | 1024（等于基座隐藏维度） |
| `width` | 512 |
| `routing_layers` | 2 |
| `layers` | 4 |
| `heads` | 8 |
| `feedforward` | 2048 |
| 参数 | 122 个张量，**27,324,932 参数** |
| 作用 | 读取基座对"问题 + 候选 agent 描述"的编码，对每个候选选项打分，再做 softmax 得到概率；不生成文字 |
| 可训练参数合计 | LoRA 10,822,656 + 打分头 27,324,932 = **38,147,588**（占 5.46%，和训练日志一致） |

### 1.4 决策配置（`unsloth_decision_config.json`）
| 字段 | 值 | 说明 |
|---|---|---|
| `layout` | clef | |
| `max_len` | 2048 | 输入最大长度（提示词 + 5 个 agent 描述 + 问题） |
| `base_model` | `unsloth/Qwen3.5-0.8B` | |
| `load_in_4bit` / `fine_tuned` | true / true | |
| `temperature` | `[≈0.9999, 1.0, 1.0]` | 三个值分别对应三种题型（choice、score、noul）的温度，路由任务只用 choice 的第一个，约等于 1 |
| `folded_temperature` | 见 3.2 | 校准后合并的温度，**每个模型不同**，影响输出概率的绝对大小，不影响排序 |

### 1.5 训练框架和损失
| 项目 | 值 |
|---|---|
| 框架 | Unsloth 2026.10.3 `FastDecisionModel` + `DecisionTrainer`；transformers 5.17.0；torch 2.14.1+cu130；Triton 3.8.0；xformers 0.0.35；Python 3.12 |
| 损失 | 软交叉熵 `-(target × log_softmax(logits)).sum().mean()`；`label_smoothing=0`（不额外平滑，标签本身已是 0.9 和 0.025 的软标签） |
| 软标签 | `build_dataset.py --label-prob 0.9`：正确 agent 0.9，其余 4 个各 0.025 |
| 打分头学习率 | `HEAD_LEARNING_RATE = 1e-4`（库内常量；LoRA 部分用训练参数里的学习率） |
| 内部留出集 | `split_holdout(fraction=0.1, max_items=400)`：从训练文件里留出 10% 和上限 400 条的较小者，用来算每个 epoch 的 eval_loss 和做温度校准；**本项目 v6 以后的数据集都是 400 条**；原模型 271 条 |
| 校准 | 训练结束后 `FastDecisionModel.calibrate` 在留出集上拟合温度，写入 `unsloth_decision_config.json`；**中间检查点（`outputs/*/checkpoint-*`）里存的是起点模型的温度，没有重新拟合**（见 3.2） |
| 库内的长度常量 | `TRAIN_MAX_LEN=1024`、`TRAIN_HEAD_MAX_LEN=256`、`CLEF_MAX_LEN=4096`、`CLEF_SERVE_MAX_LEN=16384`；训练和推理实际使用的长度由这些常量与 `max_len=2048` 共同决定，本项目没有逐项验证 |

### 1.6 `decision_train.py` 的默认和环境变量
| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `DECISION_MODEL_NAME` | `unsloth/Qwen3.5-4B`（项目里都显式设置） | 起点：基座名，或已训练好的适配器目录 |
| `DECISION_DATASET` | `LocalLLaMA/typed-decisions` | 本地数据目录（含 `train.jsonl`） |
| `DECISION_MAX_SEQ_LENGTH` | 2048 | |
| `DECISION_LORA_RANK` | 16 | |
| `DECISION_MAX_STEPS` | 240 | 设为 0 表示按 epoch 训练（本项目都设 0） |
| `DECISION_EPOCHS` | 2 | |
| `DECISION_LR` | 2e-4 | 原模型用默认值，之后所有阶段都用 5e-5 |
| `DECISION_OUTPUT_DIR` / `DECISION_SAVE_DIR` / `DECISION_MERGED_DIR` | outputs / qwen-decisions / qwen-decisions-merged | 检查点目录、最终适配器目录、合并模型目录（本项目合并目录指向 `/tmp/unused_merged_*`，合并步骤会失败，不影响适配器） |

**本项目对 `decision_train.py` 的改动**：加载已有适配器（目录里有 `adapter_config.json`）时，检测 `model.encoder.peft_config`，不再新建 LoRA（原来会报错 `You already added LoRA adapters`），而是把名称含 `lora_` 的参数和不属于 `encoder.` 的参数（打分头）设为可训练，再调用 `FastDecisionModel.for_training`。所以"在已有模型上继续训练"实际是继续训练它的 LoRA 和打分头。

### 1.7 `TrainingArguments`（`training_args.bin` 实测，v6 起所有运行相同）
| 参数 | 值 |
|---|---|
| `learning_rate` | 5e-5（原模型 2e-4） |
| `per_device_train_batch_size` / `gradient_accumulation_steps` | 2 / 4（**有效批大小 8**） |
| `per_device_eval_batch_size` | 8 |
| `lr_scheduler_type` / `warmup_steps` | cosine / 10 |
| `weight_decay` | 0.01 |
| `optim` | `adamw_torch_fused`（β1 0.9、β2 0.999、ε 1e-8） |
| `max_grad_norm` | 1.0 |
| `bf16` | true（fp16 false） |
| `seed` | 3407 |
| `eval_strategy` / `save_strategy` | epoch / epoch（每个 epoch 评估和保存一次） |
| `save_total_limit` | 不限制（每个 epoch 的检查点都保留） |
| `load_best_model_at_end` / `metric_for_best_model` | true / `eval_loss`（**最终保存的目录是 eval_loss 最低的那个 epoch，不一定是最后一个**） |
| `logging_steps` | 1 |
| `gradient_checkpointing`（TrainingArguments 字段） | false（Unsloth 在新建 LoRA 时另有自己的 `"unsloth"` 检查点开关；继续训练已有适配器时这一项是否开启没有单独验证） |
| `dataloader_num_workers` | 0 |

训练速度：约 0.96 到 0.98 步/秒（每步 8 条，约 7.3 到 7.8 条/秒），NVIDIA H20-3e，单卡。

## 2. 各阶段训练配置（逐个）

下面所有阶段的结构配置同第 1 节，**只有数据、起点、学习率、epoch 数不同**。"实际训练 / 留出"：训练时内部自动留出一部分训练数据做 eval_loss 和校准，其余用来更新参数。

### 2.1 数据和起点
| 阶段 / 模型 | 起点 | 数据目录 | 条数（实际训练 + 留出） | 训练集类别比例 |
|---|---|---|---|---|
| **原模型** `qwen-decisions-opsd` | 基座 `unsloth/Qwen3.5-0.8B`，新建 LoRA | `data/opsd/` | 2714（约 2443 + 271） | dfs 23%、NABIT 20%、standard-qa 20%、mai-mai 20%、mcd-dictionary 17% |
| **阶段 1** `qwen-decision-opsd-error` | 原模型 | `data/error_opsd/`（只有错误数据） | 28629（28229 + 400） | mai-mai 约 49.5%、NABIT 约 31.7%、mcd 约 11.6%、standard-qa 约 7.2%、dfs 0 |
| 阶段 2 mixed3（已删） | 阶段 1 | `data/error_opsd_mixed3/`（错误 + opsd×3） | 36771（36371 + 400） | 未单独统计 |
| **实验 A** `qwen-decisions-opsd-A` | 阶段 1 | `data/error_opsd_mixed5/`（错误 + opsd×5） | 42199（41799 + 400） | mai-mai 40.1%、standard-qa 11.3%、NABIT 28.0%、mcd 13.2%、food-safety（dfs）7.5% |
| 实验 B `expB_orig_mixed5` | **原模型** | 同实验 A | 42199（41799 + 400） | 同实验 A |
| 实验 C（已删） | 阶段 1 | `data/error_opsd_mixed/`（错误 + opsd×1） | 31343（30943 + 400） | 未单独统计 |
| **v6_orig** | 原模型 | `data/v6/` | 10906（10506 + 400） | mai-mai 64.5%、standard-qa 15.7%、NABIT 10.3%、mcd 8.5%、food-safety 0.9% |
| **v6_fromA** | 实验 A | `data/v6/` | 10906（10506 + 400） | 同上 |
| **v7a** | 实验 A | `data/v7a/` | 19304（18904 + 400） | mai-mai 60.0%、standard-qa 15.2%、NABIT 12.1%、mcd 10.1%、food-safety 2.6% |
| **v7b** | 实验 A | `data/v7b/` | 15444（15044 + 400） | mai-mai 50.0%、standard-qa 19.0%、NABIT 15.2%、mcd 12.6%、food-safety 3.3% |
| **B** `qwen-decisions-opsd-B` | 实验 A（经 v7b 训练） | 同 v7b | 同 v7b | 同 v7b |
| 消融 abl_full | 实验 A | `data/abl_full/`（= v6 数据） | 10906（10506 + 400） | 同 v6 |
| 消融 abl_no_recent | 实验 A | 去掉 12/02 到 04 日志 | 8575（8175 + 400） | mai-mai 61.2%、standard-qa 16.3%、NABIT 12.0%、mcd 9.5%、food-safety 1.0% |
| 消融 abl_no_log | 实验 A | 去掉全部完整日志 | 3965（3565 + 400） | mai-mai 46.8%、standard-qa 18.9%、NABIT 18.8%、mcd 15.5%、food-safety 0.1% |
| 消融 abl_no_replay | 实验 A | 去掉旧错误回放 | 9026（8626 + 400） | mai-mai 63.4%、standard-qa 16.8%、NABIT 10.2%、mcd 8.6%、food-safety 1.0% |
| 消融 abl_no_opsd | 实验 A | 去掉 opsd | 8860（8460 + 400） | mai-mai 73.6%、standard-qa 13.4%、NABIT 6.5%、mcd 5.4%、food-safety 1.1% |
| 消融 abl_no_clean | 实验 A | 不清洗 | 12155（11755 + 400） | mai-mai 60.5%、standard-qa 20.3%、NABIT 10.0%、mcd 8.1%、food-safety 1.1% |

### 2.2 超参数和训练过程
| 阶段 / 模型 | epoch | 总步数 | 学习率 | 训练耗时 | 平均训练损失 | 每个 epoch 的 eval_loss | 最终保存的 epoch |
|---|---|---|---|---|---|---|---|
| 原模型 | 3 | 918 | **2e-4** | 约 17 分钟 | 0.8659 | 最终 0.7942（校准准确率 85.24%） | 最后（按 eval_loss 选） |
| 阶段 1 | 2 | 7058 | 5e-5 | 7229 秒（约 2 小时） | 1.086 | 1.104、1.096 | 第 2 个 |
| mixed3（已删） | 1 | 4547 | 5e-5 | 4700 秒 | 0.941 | 0.934 | 第 1 个 |
| **实验 A** | 1 | 5225 | 5e-5 | 5420 秒 | 0.891 | 0.8889 | 第 1 个 |
| 实验 B | 1 | 约 5225 | 5e-5 | 5390 秒 | 1.024 | 0.9834 | 第 1 个 |
| 实验 C（已删） | 3 | 11604 | 5e-5 | 11940 秒 | 0.8108 | 1.069、1.090、**1.233** | 第 1 个（`checkpoint-3868`） |
| v6_orig | 5 | 6570 | 5e-5 | 7148 秒 | 0.6785 | 0.9035、0.9246、0.9871、1.059、1.086 | 第 1 个（`checkpoint-1314`） |
| v6_fromA | 5 | 6570 | 5e-5 | 6754 秒 | 0.605 | 0.8506、0.9078、0.9628、0.9771、0.9839 | 第 1 个 |
| v7a | 5 | 11815 | 5e-5 | 12310 秒（约 3.4 小时） | 0.618 | 0.8405、0.9123、0.9398、0.955、0.967 | 第 1 个（`checkpoint-2363`） |
| v7b | 5 | 9405 | 5e-5 | 9667 秒（约 2.7 小时） | 0.6341 | 0.9514、1.004、1.093、1.092、1.089 | 第 1 个（`checkpoint-1881`）；**B 取的是第 3 个（`checkpoint-5643`），不是最终目录** |
| abl_full | 1 | 1314 | 5e-5 | 1365 秒 | 0.8343 | 0.8633 | 第 1 个 |
| abl_no_recent | 1 | 1022 | 5e-5 | 1067 秒 | 0.8281 | 0.7794 | 第 1 个 |
| abl_no_log | 1 | 447 | 5e-5 | 483 秒 | 0.658 | 0.6116 | 第 1 个 |
| abl_no_replay | 1 | 1079 | 5e-5 | 1130 秒 | 0.8303 | 0.7703 | 第 1 个 |
| abl_no_opsd | 1 | 1058 | 5e-5 | 1104 秒 | 0.8792 | 0.8334 | 第 1 个 |
| abl_no_clean | 1 | 1470 | 5e-5 | 1528 秒 | 0.8625 | 0.8477 | 第 1 个 |

**注意**：不同运行的 eval_loss 不能互相比较，因为留出的 400 条不是同一批数据（来自各自的训练集）；它只在**同一次运行内**用来选 epoch。

### 2.3 已删除版本的配置（来自当时的运行记录，原始日志已删除）
| 版本 | 起点 | 数据 | epoch、学习率 | 说明 |
|---|---|---|---|---|
| v2 两步，阶段 1 | 原模型 | 错误 + 正确（31893 条） | 3，5e-5 | eval_loss 1.131、1.137、1.268，保存第 1 个 |
| v2 两步，阶段 2 | v2 阶段 1 | 错误 + 正确 + opsd×1（34607 条） | 3，5e-5 | eval_loss 0.986、1.032、1.146，保存第 1 个 |
| v2 三步，阶段 0 | 原模型 | 只错误（28275 条） | 3，5e-5 | eval_loss 1.108、1.106、1.180，保存第 2 个 |
| v2 三步，阶段 1 | 三步阶段 0 | 错误 + 正确（31893 条） | 3，5e-5 | eval_loss 0.962、1.073、1.187，保存第 1 个 |
| v2 三步，阶段 2 | 三步阶段 1 | 错误 + 正确 + opsd×1（34607 条） | 3，5e-5 | eval_loss 0.811、0.859、0.875，保存第 1 个 |
| v3 | 原模型 | 33796 条（opsd 去 dfs + 全部错误 + 正确） | 计划 5，5e-5 | 训练到 12606/20875 步（第 3 个 epoch 中）手动停止；评测了第 1、2 个 epoch |
| v4 | 原模型 | 21142 条（9/15 以后） | 计划 3，5e-5 | 训练到 4428/7779 步手动停止；评测了第 1 个 epoch |
| v5 | — | 20640 条 | — | 只构建了数据，没有训练 |

v2 到 v5 的模型权重已全部删除，只剩评测结果（见 `decision-report.md` 第 8、10 节和 `iteration.csv`）。

### 2.4 每个阶段相对上一阶段改了什么
| 阶段 | 相对上一阶段的改动 | 想验证什么 |
|---|---|---|
| 原模型 → 阶段 1 | 起点换成原模型的适配器；学习率 2e-4 → 5e-5；数据换成错误数据；训练脚本支持继续训练 | 能不能直接用错误数据补强 |
| 阶段 1 → 实验 A | 数据加入 opsd×5 | 把遗忘的 opsd 能力补回来 |
| 实验 A → v6 | 数据换成线上完整日志（真实比例）+ 旧错误回放 + opsd；清洗规则；epoch 增加到 5；测试集换成 12/05 到 06 线上请求 | 让训练和评测更贴近线上 |
| v6 → 消融 | 每次去掉 v6 数据的一部分，epoch 1 | 哪个因素起作用 |
| v6 → v7a/v7b | 小类样本用满、mai-mai 限量（60% / 50%），加入多 agent 的 NABIT 和 opsd 的 food-safety（399 条）；验证集留出 12/04 | 让模型对类别比例变化更稳 |
| v7b → B | 取第 3 个 epoch 的检查点，复制成只含推理文件的目录 | 综合评分最高 |

## 3. 各模型文件的配置差异

### 3.1 逐个模型的文件配置（实测）
| 模型目录 | 适配器 sha256（前 10 位） | 打分头 sha256（前 10 位） | `folded_temperature` | `base_model_name_or_path` | 训练时的候选名 |
|---|---|---|---|---|---|
| `qwen-decisions-opsd`（原模型） | 3c41aea416 | 26d4593691 | 0.8117 | 本地缓存完整路径 | dfs |
| `qwen-decision-opsd-error`（阶段 1） | b9ec7ed723 | 20ea39989b | 0.7604 | `unsloth/Qwen3.5-0.8B` | dfs |
| `qwen-decisions-opsd-A`（实验 A） | af20ed0436 | 645406134e | 0.6378 | 同上 | dfs |
| `expB_orig_mixed5`（实验 B） | bab8276446 | 452e880500 | 0.6251 | 同上 | dfs |
| `v6_orig` | 973457de1c | 5ad2852af7 | 0.6333 | 同上 | food-safety |
| `v6_fromA` | 03bf0a3110 | 5286488465 | 0.4775 | 同上 | food-safety |
| `v7a`（最终目录 = 第 1 个 epoch） | 46e01f57bc | 4723c72d73 | 0.4544 | 同上 | food-safety |
| `v7b`（最终目录 = 第 1 个 epoch） | 65c5a4fa43 | 6d75d5db1c | 0.5842 | 同上 | food-safety |
| **`qwen-decisions-opsd-B`**（= v7b 第 3 个 epoch） | 69f64b8aff | 806bed803e | **0.6378（沿用 A，未重新校准）** | 同上 | food-safety |
| `abl_full` | a5d398438e | cb5386d086 | 0.5505 | 同上 | food-safety |

其余字段在所有模型中完全一样：LoRA 秩 16 / alpha 16 / dropout 0、`layout: clef`、`max_len: 2048`、`load_in_4bit: true`、打分头结构相同。

### 3.2 B 的特殊之处（使用前要知道）
| 项目 | B | 其他最终目录（如 `v7b`、`qwen-decisions-opsd-A`） |
|---|---|---|
| 来源 | 训练过程中第 3 个 epoch 的**检查点**（`outputs/v7b/checkpoint-5643`）复制而来，只含推理文件 | 训练结束后保存的最终目录 |
| 打分头精度 | **122 个张量全部 float32，文件 109,311,728 字节** | 119 个 bfloat16 + 3 个 float32，54,661,902 字节 |
| 适配器精度 | 372 个张量全部 float32，43,346,432 字节 | 相同 |
| 校准温度 | `folded_temperature = 0.6378`、`temperature[0] = 0.999942`，**与实验 A 完全相同**：检查点保存的是训练起点的温度，温度拟合只在整个训练结束时才做，所以第 3 个 epoch 没有自己的校准 | 最终目录里是训练结束时按最优 epoch 重新拟合的温度 |
| 影响 | 温度整体缩放所有选项的 logit，**不改变排序和 top-1**；只影响输出概率的绝对大小（置信度）。B 输出的概率没有为它重新校准，不要把概率值直接当作可靠的置信度 | |
| 加载 | 已验证可以正常加载和推理（5 条示例、1171 条测试集，评测结果就是用它得到的） | |

### 3.3 候选名、顺序和输入配置
**候选名必须和训练时一致：**
- 原模型、阶段 1、实验 A、实验 B（以及已删的 mixed3、实验 C）训练时的候选名是 **`dfs`**（opsd 数据里的写法）。给它们推理时要用 `dfs`，再把输出的 `dfs` 映射成线上的 `food-safety`。我们复现"实验 A 与线上第一选择一致 97%"时就是这么做的。
- v6、v7、B、消融全部训练时的候选名是 **`food-safety`**，推理时直接用 `food-safety`。
- 模型的输出选项名取自输入 `criteria` 的键，所以键写错就会得到"全部低概率"的错误结果，不会报错。

**候选 agent 的顺序不影响结果**：训练文件里是字母序（NABIT、food-safety、mai-mai、mcd-dictionary、standard-qa），推理封装 `gray_predict.py` 里是另一种顺序；用 B 在 300 条测试问题上对比两种顺序，**概率完全一致（最大差 0.000，top-1 一致 100%）**。

**输入文本配置**（所有 v6 以后的模型、B 的训练和推理都用同一份）：

**路由提示词 `instructions`（`SYSTEM_PREAMBLE`）：**
```
你是麦当劳智能助手的 agent 路由器。你需要根据用户问题和各 agent 的职责描述，评估哪个 agent 最适合回答该问题。

评估依据：
1. 问题类型与 agent 专长的匹配度
2. agent 职责范围与问题内容的相关性
3. 优先选择最能完整、准确回答该问题的 agent
```

**候选 agent 描述 `criteria`（`AGENT_DESCRIPTIONS`，键 dfs 换成 food-safety，描述文字不变；原模型到实验 A 阶段键为 dfs）：**

- `mai-mai`：
```
麦麦e学:
  - 麦麦e学智能助手专注于解答用户关于麦麦e学平台内所有资料，包含但不限于公司政策、营运标准操作流程、设备维护保养等
  - 涵盖汉堡大学、IT、HR、发展部、供应链等不同部门的培训学习知识
```

- `mcd-dictionary`：
```
麦当劳词典:
  - 专注回答关于专有名词的解释
  - 涵盖麦当劳各种专有词汇的解释
  - 根据英文全称，简称，中文名称以及描述中的任一项查询得出完整的名词解释
```

- `standard-qa`：
```
麦麦智库:
  - 回答用户关于麦当劳餐厅在中国实际运营和管理中，涉及员工招录与管理、劳动合同、工资福利、休假保险、绩效晋升、工伤工时、员工关系与合规、违纪处分与举报、工会政策，以及餐厅营运现场的食品安全、环境、设备、健康安全、应急流程等各环节的制度流程、标准要求和日常工作常见高频问题的权威解答
```

- `NABIT`：
```
NABIT：专业的麦当劳餐厅营运顾问，具备完整的麦当劳运营管理体系知识以及NGO相关问题解决。核心能力包括：NGO组织转型咨询（解答NGO转型战略、Community/Mini Market/BU组织架构、CGM角色定位与甄选流程）、产品与促销运营（提供最新产品信息、制作SOP标准、促销活动执行方案）、餐厅日常运营管理（食材存储规范、设备使用标准、营运物料更新）、业务策略支持（基于LBS和科技赋能的营运建议、人员发展与团队协作指导）。回答范围涵盖NGO转型相关问题、产品制作标准及促销活动、餐厅营运操作规范、团队管理建议。沟通风格专业严谨、清晰高效、实战导向，基于麦当劳官方标准体系提供准确信息，结合具体场景给出可执行方案
```

- `food-safety`：
```
DFS:
  - 回答用户关于DFS系统、每日/每月任务、食品安全检查、温度检查、油脂管理、废油记录、设备配置、临时任务、CA修正等相关问题
  - 基于DFS相关FAQ和标准流程提供准确解答
```


**问题类型**：固定 `choice`；`instructions` 和 `criteria` 每次都相同，只有 `state`（问题）变化。

### 3.4 检查点位置和内容
| 目录 | 检查点（`checkpoint-步数`）和对应 epoch |
|---|---|
| `outputs/v7b/` | 1881（第 1 轮）、3762（第 2 轮）、**5643（第 3 轮 = B）**、7524（第 4 轮）、9405（第 5 轮） |
| `outputs/v7a/` | 2363、4726、7089、9452、11815（第 1 到 5 轮） |
| `outputs/v6_fromA/`、`outputs/v6_orig/` | 1314、2628、3942、5256、6570（第 1 到 5 轮） |
| `outputs/abl_*/` | 各 1 个检查点（1 个 epoch；full 1314、no_recent 1022、no_log 447、no_replay 1079、no_opsd 1058、no_clean 1470） |

每个检查点约 460MB，里面有：`adapter_model.safetensors`、`joint_head.safetensors`（fp32）、`adapter_config.json`、`unsloth_decision_config.json`、`joint_head_config.json`、分词器文件、`optimizer.pt`、`scheduler.pt`、`rng_state.pth`、`trainer_state.json`、`training_args.bin`。**检查点里的配置温度是起点的温度，不是校准后的。**

### 3.5 使用配置
| 项目 | 值 |
|---|---|
| 加载 | `FastDecisionModel.from_pretrained("<模型目录>", load_in_4bit=True)`，然后 `FastDecisionModel.for_inference(model)` |
| 推理 | `FastDecisionModel.predict(model, tokenizer, 问题, questions)`，返回 `{"route": {"answer", "probabilities", "confidence"}}`；B 可用 `gray_predict.py`（`GrayRouter("qwen-decisions-opsd-B").route(问题)`，返回排序和概率） |
| 环境变量 | `UNSLOTH_USE_MODELSCOPE=1`；离线运行加 `HF_HUB_OFFLINE=1`、`TRANSFORMERS_OFFLINE=1` |
| 基座缓存 | 必须有 `unsloth/Qwen3.5-0.8B`（HF 缓存或本地路径）；适配器目录里的基座名是模型名，换机器时先确认缓存存在 |
| 显存 | 训练单进程在 nvidia-smi 里约 2.7GB（批大小 2，4 位量化基座 + LoRA + 打分头，H20 上实测）；推理的显存没有单独测，应不高于这个量级 |
| 速度 | 约 82.7ms/条，12 请求/秒（原模型的基准测试；B 结构相同，数量级一致，未单独测） |
| 偏置校准 | B 的 `calibration.json` 为全 0（不校准）；曾尝试在 12/04 验证集上拟合偏置，在测试集上变差，已否决 |

### 3.6 数据构建和评测的固定参数
| 项目 | 值 |
|---|---|
| 软标签 | `label_prob = 0.9`，其余各 0.025 |
| 随机种子 | 3407（训练、打乱、抽样、划分统一） |
| 问题归一化 | 转小写、去掉所有非字母数字字符，用于去重、冲突检测、训练和测试的重叠判断 |
| 每个问题最多保留 | 5 行（v6 以后） |
| v6 测试集 | 12/05 到 06 全部单 agent 请求，1171 条，不抽样 |
| v7 验证集 | 12/04 完整日志，792 条 |
| 随机比例评测 | Dirichlet 分布，浓度 30，围绕当前比例（mai-mai 71.4%、standard-qa 20.6%、NABIT 4.4%、mcd 3.2%），抽 3000 到 5000 组 |
| 评测脚本 | `eval_v6.py`；每个 epoch 的检查点由 `eval_watch6.sh`、`run_v7.sh` 里的循环自动评测，结果追加到 `*_results.txt`，逐条预测写入 `preds_v6_<tag>.csv` |

### 3.7 已知的配置风险
1. **适配器里的基座名是模型名，不是路径**（除原模型外）：换机器、断网或没有缓存时加载会失败或一直重试联网。
2. **训练结束的"合并成完整模型"步骤会失败**（有 SOCKS 代理且没装 `socksio`，或离线时联网检查失败）：适配器已经保存，不影响使用，日志里的 Traceback 可以忽略；项目里没有使用合并模型（`qwen-decisions-merged` 是更早的通用模型的合并版）。
3. **B 的温度没有校准**（见 3.2）；若要把概率当置信度使用，需要用留出集重新拟合。
4. **两套候选名**（dfs 和 food-safety）：给 A 和给 B 推理时的输入不同，混用会得到错误结果且不报错。
5. 继续训练已有适配器时，`TrainingArguments.gradient_checkpointing` 是 false，Unsloth 自己的检查点开关是否开启没有单独验证；不影响结果，只影响显存。
6. 训练日志里的"留出 400 条"每次不同（来自各自的训练集），不同运行的 eval_loss 不可比。
