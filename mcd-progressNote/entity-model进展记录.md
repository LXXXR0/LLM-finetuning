---
摘要: 本文档记录知识模型从Stage0数据构造到Stage1 CPT知识注入、Stage2 SFT与KG抽取的研发进度，涵盖NebulaGraph与RooterNote文档处理、三元组回标、实体覆盖率评估、强模型补标、CPT训练及R0/R1b关系抽取优化。文档还列出数据质量指标、训练配置、失败分析和后续待办。
标题: entity-model进展记录
作者: Iris Li(李晓茹)
创建时间: "2026-09-15 09:38:46"
最后修改者: Iris Li(李晓茹)
版本: v1.0
---

# entity-model进展记录

stage0：数据环节  
1\.文档格式转换：Markdown→JSONL  
2\.KG抽取标注扩充：从当前342条扩充到1000条  
3\.QA数据构建：从知识文档生成问答对

# 260915

## **DO**

- 明确数据源: RooterNote 文档 (0\_restored\_books\_md\_v2)+ docparser 输出(knowledge\_data/\*.xlsx)(这些Excel文件就是docparser解析后的输出;包含：system\_prompt, user\_prompt, llm\_response 三列)+现有 NebulaGraph 图谱选择文档库知识图谱（Note vs2 `/api/v2/graph)`(自己导);
- 知识库数据转换脚本convert\_knowledge\_to\_training\_data.py:原始知识库Markdown批量加工成三类训练数据: CPT预训练预 \\ QA问答对 \\ KG抽取标注.  支持5种运行模式:all(全量执行), cpt(只做CPT语料),curate(只做筛选), qa(只生成问答), kg(只处理KG数据)
  - **功能:**
    - 将知识库Markdown文档转换为CPT预训练格式（JSONL）,按文本长度自动分桶（2k/4k/8k/64k）- cpt\_data
    - 支持失败感知curation（去冗余、保留多样性、质量筛选）---- 
    - KGdata: 直接复制了原来的273条数据 ----- **! 待扩充**
    - QAdata: 从新知识库简单生成 -----  **! 质量不高,需改**
    - 保存运行日志 - log中
- 明确CPT/QA/KG数据特点 , 形式 , 服务阶段 .

- 明确后续数据如何处理
  - cpt暂时不动,后面新增的话再改
  - kg直接复制已有的273条
  - qa把知识库的全提取出来,大概三千三多条
- 学知识图谱的内容

## **TODO**

- [x] 将知识库Markdown文档转换为CPT训练格式；CPT数据-cpt\_data中.
- [ ] 知识图谱的数据,导出ontology ID,
- [ ] 需要: 扩充KG抽取数据: NebulaGraph 图谱访问; 文档↔三元组对齐算法;强模型补标新实体/关系
- [ ] 数据构建: 完成distant supervision回标:需要知道docparser输出位置;NebulaGraph图谱的三元组的数据

---

# 260916

Stage0-2的内容，暂时到这里，先处理stage0-1的内容

![{D0A44B51-2154-4F34-A931-2EE7323882C7}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0a811-0f01-70c4-ace2-fae60318cf6d/{D0A44B51-2154-4F34-A931-2EE7323882C7}.png)

docparser输出直接复用原有数据 → 273条三元组标注（直接用）

NebulaGraph导出（部分）：Graph.txt,127条边，仅10条有效。数据不够

RooterNote文档 —— 待处理 需强模型补标抽取三元组。抽取完三元组之后才能 distant supervision

**重新明确Stage0任务：**

stage0-1.导出知识图谱-知识库数据，先搞成（文档，三元组）

可以直接做distant supervision 回标

stage0-2.对RooterNote文档 用强模型 补标三元组+人工校验 （麦麦e学的数据）

先用Qwen2.5-7B，等评估完质量之后，再用付费的

## **DO**

- 导出NebulaGraph部分数据做实验，用的是IT Academy+Graph数据；
- 检查小样本数据完整性：文档匹配率（图谱节点→文档）+评估数据质量
  - 
    ![{09CA0536-8BC4-407B-BC21-B80F2F2A347D}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0a911-8710-7622-8bc3-8181e012e487/{09CA0536-8BC4-407B-BC21-B80F2F2A347D}.png)
- 就小样本编写Distant Supervision回标脚本
  - 
    ![{ED0EA7A1-BA0E-437F-BD02-390F00559065}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0a912-7751-763d-baa2-c9148ad0bcde/{ED0EA7A1-BA0E-437F-BD02-390F00559065}.png)

- 导出NebulaGraph据八日知识图谱-知识库 的数据

![{BE9430FB-7BA3-490B-AEDA-D768A4700424}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ad17-a07d-76ee-9dd2-891fa0e0b489/{BE9430FB-7BA3-490B-AEDA-D768A4700424}.png)

## 待办：

- 写个脚本处理导出来的数据，
- 0916写的小样本测试代码保留；新建一个处理全部数据

## 疑问：

- 把NebulaGraph上所有数据都处理完distant supervision后训练 or 先用上面的小样本训练？
- NebulaGraph上所有数据均使用？

---

# 260917

<details>
<summary>知识库实体数据链接</summary>

财务系统架构：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/29/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/29/graph?)

AI Foundation 研发记录：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/67/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/67/graph?)

Campaign Planning Reports：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/54/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/54/graph?)

Enterprise Knowledge：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/32/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/32/graph?)

Harriet：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/71/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/71/graph?)

MITA Committee：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/41/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/41/graph?)

Place：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/63/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/63/graph?)

IT Academy：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/72/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/72/graph?)



MIT 知识库：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/39/graph?limit=10000](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/39/graph?limit=10000)

Boss Foundation BCP：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/66/graph?limit=10000](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/66/graph?limit=10000)

CampaignClawWiki：#39：[gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/39/graph?](https://gateway.ai.mcdchina.net/knowledge/api/v2/graph/ontologies/39/graph?limit=200000)

smart campaign（不用）



备注：

![{ECF3E28E-2F1F-4167-9C40-0FC3198D383F}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ad37-91de-7548-85aa-c7c6bb5a5e70/{ECF3E28E-2F1F-4167-9C40-0FC3198D383F}.png)

![{3D707370-C264-4346-8ED0-FC8BE391F803}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ad37-c9ca-7665-abe8-713c5121e18a/{3D707370-C264-4346-8ED0-FC8BE391F803}.png)
</details>

## **DO**

1. **文档全部导完，三元组全部导完；文档-三元组对齐**
   1. 训练数据说明
      ![{CE712EBC-347D-42B6-A759-2E1BD3B4D79C}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ae0d-3159-716b-bd6f-b57f11c95ab9/{CE712EBC-347D-42B6-A759-2E1BD3B4D79C}.png)
   2. **NebulaGraph知识库数据+贡献占比**
      ![{6ED42239-7D09-4072-922A-E5C76D53DE13}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ae11-09b8-72ae-9344-ed5c07d1ab4c/{6ED42239-7D09-4072-922A-E5C76D53DE13}.png)
      ![{2E3CD899-9AA4-42F6-9B05-08F31EB3C539}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ae10-dd47-7199-bd21-80d20f2107c3/{2E3CD899-9AA4-42F6-9B05-08F31EB3C539}.png)
   3. 数据质量评估
      ![{65A2F430-A3D2-43A9-97E5-502EDC10D854}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ae21-3e5e-71bf-97a7-3ac2df6e71b4/{65A2F430-A3D2-43A9-97E5-502EDC10D854}.png)
      （质量评分：基础分数: 100 分. 减分项:  
      1\. 格式错误: -20 分  
      2\. 实体覆盖率低: -1030 分  
      3\. 文本长度不合理: -1015 分  
      4\. 数据多样性不足: -10 分  
      5\. 关系类型过少: -10 分
      最终分数: max(0, min(100, score))
      
   4. 当前实体覆盖率低（**260917——保留，先不改**）

![{730C47C7-EA94-4DB1-952E-BB619CAB1EE2}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ae5a-5c83-77ba-b182-608164e038a8/{730C47C7-EA94-4DB1-952E-BB619CAB1EE2}.png)

<details>
<summary>为什么实体覆盖率低？，v1：19.4%，8257条distant supervision远程监督样本</summary>

1\.distant supervision对齐天然噪声： distant supervision的逻辑：只要文档里包含头实体和尾实体，就自动打上这条三元组.但存在：（1）文档里虽然同时存在两个实体，但**句子描述的关系不是图谱里的关系**；（2）实体同名歧义：同名但不是同一个实体，强行匹配，导致实体覆盖率低；（3）实体别名问题：图谱本体写的是全程，文档里只用简称/缩写，字符串匹配不上。

2\.实体边界/文本切分： 基于整段MD文档对齐三元组，文档很长；实体可能出现在别的段落，而这条样本对应的证据短句里并没有出现实体，评估统计的时候就判定未命中。

3\.图谱实体和知识库文档不同步：图谱是历史入库的，文档有新增/修订，实体版本不一致。

实体覆盖率低：模型无法学到
</details>

<details>
<summary>修正：improve\_text\_extraction.py。改进后的训练数据: data/data\_train\_json/train\_data\_all\_improved.jsonl——这个待定，是主观提升，使用了模糊检索，是否客观待考证</summary>

扩展文本提取范围：提取更多文本内容，增加实体被包含的概率

处理跨文档三元组：合并两个文档的内容
</details>

2. 先对NebulaGraph图谱数据 质量做评测：实体覆盖率（实体在文本中的出现率）；Schema合法率（数据格式正确率）；数据多样性分布（关系类型分布）——V0
   1. 实体覆盖率（实体在文本中的出现率）：19.4%
   2. Schema合法率100%
3. V0的文本提取策略和Distant Supervision策略
   1. 文本提取策略：按段落分割-查找包含实体的段落（精确匹配）-合并相关段落（最多取前3个）
      ![{B06E5C73-5A84-41FB-BC7A-DFC2059C92AF}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b21a-1e24-77f5-ba0c-d70ffdd81fb1/{B06E5C73-5A84-41FB-BC7A-DFC2059C92AF}.png)
      存在问题：（1）精准匹配会丧失类似语义实。（2）限制段落数量，只取前3个段落，如果实体出现在后面段落，被忽略/截断，文本长度限制2000字符，可能截断信息。（3）无上下文扩展，只提取包含实体的段落，不包含前后的上下文段落；（4）单一文档选择：只选了第一个文档：doc\_name = docs\[0\]。有跨文档三元组（头实体在文档A，尾实体在文档B），只选择一个文档导致另一个实体不在文本中。
   2. Distant Supervision策略：
      ![{65579F82-A596-442A-B211-9B5D2B1D74C1}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b24f-eb3e-7380-ae10-34583bccb05b/{65579F82-A596-442A-B211-9B5D2B1D74C1}.png)
      存在问题：（1）宽松模式：只保留至少有一个文档的三元组；
   3. 问题：
      - 接受只有 source 文档或只有 target 文档的三元组
      - 导致跨文档三元组数量增加
      统计：
      - 有 source 文档：大部分
      - 有 target 文档：大部分
      - 两端都有文档：较少
      影响：
      - 大量跨文档三元组
      - 单一文档选择导致实体覆盖率低
        ![{42E46028-F186-4015-9FC1-C690C7ED184F}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b253-a649-70ff-8fea-b702cce4c0ec/{42E46028-F186-4015-9FC1-C690C7ED184F}.png)
      ![{4731510E-413A-4C88-9830-721B2D5BDE44}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b254-92a3-72fb-8159-7a6f0404e2f6/{4731510E-413A-4C88-9830-721B2D5BDE44}.png)

---

## 待处理：

- V0的评测指标结果要改进：
  - 实体覆盖率低：改进文本提取策略；使用模糊匹配/扩大提取范围；接受当前质量，依赖后续训练阶段改进
  - 优化Distant Supervision策略；使用强模型重新标注部分数据。
  - 确认现有文本提取策略和Distant Supervision策略
  - 
- 处理RooterNote数据，

---

## 现进度

Stage0：数据构造进度

![{2C772C07-D8AA-4B00-81D4-39ECE0643E97}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ae82-e9c5-7122-8771-0cbc2fcbc2c7/{2C772C07-D8AA-4B00-81D4-39ECE0643E97}.png)

NebulaGraph数据 KG抽取-V0 评测

point：

- 遵循"体量决定下限、质量决定上限，当下优先体量"：先规模化回标铺量
- **失败感知 curation**（借鉴 Ecdysis）：优先保留暴露新实体类型/新关系模式的样本，去冗余
- 统一输出 schema：抽取强制 JSON（entity/type/relation/attribute），问答带 evidence span

---

## 备注：

**stage0-1：NebulaGraph数据**

- 原始Graph数据可训练样本8275条，实体覆盖率低19.4%。——需提升，未处理
- 后续引入强模型标注+跨文档处理三元组。

<details>
<summary>0\_knowledge\_model/0\_graph\_data 中处理得到的 输出文件：</summary>

- 训练数据:
  - train\_data\_all.jsonl - 合并的训练数据（8,275 条）
  - train\_data\_\*.jsonl - 各知识库的训练数据（11 个文件）
- 报告文件:
  - data\_integrity\_report\_all.json - 数据完整性报告
  - data\_quality\_report\_all.json - 数据质量报告
  - final\_report.md - 完整汇总报告
- 脚本文件:
  - batch\_process\_v3.py - 批量处理脚本
  - check\_data\_integrity\_all.py - 数据完整性检查
  - validate\_data\_quality\_all.py - 数据质量验证
  - generate\_final\_report.py - 报告生成
</details>

### 0917的实体覆盖率低待处理。优先：CPT知识注入 —— 待处理

# 260918

<details>
<summary>Stage1：CPT知识注入</summary>

- **目的**：类 pretrain，把领域知识写入参数——”知道什么“
- **数据**：RooterNote 原始文档 / 领域语料，
- **训练方式：**next-token 预测，全序列 loss
- **防遗忘**（呼应 Compose-CL 组合互补机制、DeepSeek CPT 后通用能力下降）：混入部分通用语料 replay + 控制学习率 + LoRA 增量
</details>

### **stage1：CPT**

**数据：**

![{72F43DE3-DA10-4CF5-BE4C-E85C200340D0}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b25b-dc20-70eb-9fb5-c4c25f0e26ec/{72F43DE3-DA10-4CF5-BE4C-E85C200340D0}.png)

<details>
<summary>**明确CPT需要做的事情**</summary>

整理原始文档：

- 合并 NebulaGraph + RooterNote 文档
- 清洗文本（去除 Markdown 格式标记等）

混入通用语料 replay：

- 比例：领域文档 70% + 通用语料 30%
- 目的：防止灾难性遗忘
- 通用语料来源：开源数据集（如 Wikipedia、Common Crawl 等）

生成训练格式：

- 格式：纯文本，用于 next-token 预测
- 不需要问答对，不需要三元组
</details>

<details>
<summary>原来已有的CPT的数据分析：</summary>

1. 数据来源，已有的 CPT 数据：

- 位置：/home/jovyan/mcd\_finetuning/align\_RL/continue\_pretrain/data/
- 内容：麦当劳内部 MD 文档
- 特点：纯领域文档，没有混入通用语料

2. 防遗忘策略，已有方案采用：

- ✅ 互斥分桶 + 锚点防遗忘（V2 方案）
- ✅ LoRA 增量训练（而非全参）
- ❌ 没有混入通用语料 replay

具体做法：

原方案：2k阶段训A → 4k阶段训A+B → 8k阶段训A+B+C  
（A训3遍，B训2遍，C训1遍），，选择

V2方案： 2k阶段训A → 4k阶段训B+锚点(A) → 8k阶段训C+锚点(A+B)  
（各文档均衡训练，锚点防遗忘）
</details>

<details>
<summary>通用语料选择：Wikipedia 中文数据</summary>

官方地址：[https://dumps.wikimedia.org/zhwiki/latest/](https://dumps.wikimedia.org/zhwiki/latest/)  
推荐文件：`zhwiki-latest-pages-articles.xml.bz2`（约 2-3 GB）  
镜像地址：[https://dumps.wikimedia.org/mirrors.html](https://dumps.wikimedia.org/mirrors.html)



通用预料的选择：考虑指标：长度/ 类型/ 内容质量/ 文章主题多样性

先选择和领域预料类似的：长度

所以采用分层抽样

![{9C348E1D-3B75-46D6-8BF8-F322B19EAD85}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b329-2514-74ab-b505-9546e8ba0d8d/{9C348E1D-3B75-46D6-8BF8-F322B19EAD85}.png)

先考虑长度，先数量，后质量。

后面考虑指标：/ 类型 / 内容质量 / 文章主题多样性

![{B4057741-A6D3-4822-BDA7-A3E02B9E8E83}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b32a-6d66-71b4-89e6-df9f39795cdb/{B4057741-A6D3-4822-BDA7-A3E02B9E8E83}.png)

**不过加入通用数据只是为了防遗忘，所以直接长度的就行。后续要是通用能力跟不上了，再考虑高质量通用语料。**
</details>

## DO

1. 先采用RooterNote+NebulaGraph知识：14276条
2. 准备通用语料：从Wikipedia中文数据中，流式读取+分层抽样3500条通用语料。
   1. 代码extract\_from\_bz2\_stratified.py：位置：align\_RL/0\_knowledge\_model/0\_general\_corpus/extract\_f
      rom\_bz2\_stratified.py
      ![{80263949-2396-4A72-A73B-1BE86A0EA269}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b37e-c3b4-77a4-9dd7-e3aff8900cda/{80263949-2396-4A72-A73B-1BE86A0EA269}.png)
      ![{D31EEBA8-7CD6-4596-BEF5-53E6C0B458A1}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b37f-18ec-70ae-9a61-24b8a8349a10/{D31EEBA8-7CD6-4596-BEF5-53E6C0B458A1}.png)
      ![{454B88F2-7391-45D0-80F0-AD9262D92FBF}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0b37f-7b46-718f-9a15-9138ab479733/{454B88F2-7391-45D0-80F0-AD9262D92FBF}.png)
3. 合并领域语料+通用语料：领域语料（RooterNote+NebulaGraph）10776条+通用预料（Wikipedia）3500条。
   1. merge\_corpus.py：位置：align\_RL/0\_knowledge\_model/1\_CPT\_pretrain/cpt\_data/me  
      rge\_corpus.py。
4. cpt\_train\_v2.py：
   1. 
      ## LoRA 参数
      LORA\_R=64
      LORA\_ALPHA=32
      ## 训练参数
      BATCH\_SIZE=8
      GRAD\_ACCUM=4
      EPOCHS=3
      LR=1e-5
      VAL\_RATIO=0.05

# 260922

## DO

- 小样本链路测试完毕(\_test+\_test\_cpt\_lora\_model+run\_cpt\_train\_test.sh)，开始完整体训练。
  - **删除缺失内容（8.67%）+删除内容过短（3.82%）+未删除重复数据（0.33%）**（较少影响小）
  - 更新为**v3版本**（v2用的是未处理数据）
  - 2K训练结果 —— 保留不变
    - analysis\_2k\_cpt\_v3.md
      训4k~64k-ing
- KG抽取：做强模型补标
  - v1：gpt-5.5 - 小样本补标
    - 从文本中抽取实体和关系；实体只能从12个类型、关系中选择；实体必须出现在原文；关系必须有明确文本依据；输出JSON。实体必须是原文；关系两端在同一句；JSON合法；可别训练；可被后续judge审核和改正。
      ![{C5B2E516-211B-4072-A4AF-6DE6058AB9FB}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0c89a-5b64-752f-81b5-75b888e41372/{C5B2E516-211B-4072-A4AF-6DE6058AB9FB}.png)
    - 输入：非整个知识库直接灌给模型，而是一个RooterNote文档或一个文档片段。
    - 输出：带三元组、实体类型、关系的领域文本
      ![{87E15BEA-E54C-4BFD-93FC-2AC173E57683}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0c89c-b6e0-7136-acf0-a6e407da519d/{87E15BEA-E54C-4BFD-93FC-2AC173E57683}.png)

# 260923

## DO

### Stage1\_CPT训练阶段

- v4\_4k：在v3版本上对4k修改 —— GPU0 （失败，效果不如v3-4k，训练-验证分布不匹配，验证集中无2k数据，导致过拟合）
  ![{B906CC34-BA9A-4755-AE7D-9D342AE58F18}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0cc26-60ad-75ed-b49e-37ad13e765fe/{B906CC34-BA9A-4755-AE7D-9D342AE58F18}.png)
- v3-8k —— 采用版本（先把流程走完）
- v3版本全部训练完（采用）

### Stage0\_KG抽取数据强模型补标

处理路径：RooterNote短证据片段 → GPT5.5直接抽取 → Gold/Reject → 双端evidence结构校验

<details>
<summary>GPT5.5小样本补标（200条）情况</summary>

**第一轮 直接抽取模型GPT5.5**

![{56B0514F-1724-46C9-A370-9036B4EC3D3F}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0cd18-d385-774b-8cfc-871ccf1aecbf/{56B0514F-1724-46C9-A370-9036B4EC3D3F}.png)

已满足：JSON格式/实体原文复制/端点有效/双端evidence grouding。

**第二轮 二次审查模型GPT5.5**

从第一轮200条中抽30条。

与第一轮差别：提示词不同。

![{6BB3081B-CCD8-4ED7-9002-DB4A5B071FB5}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0cd22-8caf-724d-bc2d-6be68d1c8762/{6BB3081B-CCD8-4ED7-9002-DB4A5B071FB5}.png)



可作为 stage2\_SFT的高质量小样本候选；

强模型Teacher校准集


</details>

- 处理得到小样本200条：199条Gold，1条Rejected，质量结果见列表。——**待办：**从200条GPT Gold中抽20-30条，做独立**人工/异模审计。**

### Stage2\_SFT阶段

<details>
<summary>明确SFT任务格式对齐</summary>

![{4FC63BDC-49DE-4176-AC4E-70452EB94D93}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ccda-8e13-731a-bcd6-571cb6342209/{4FC63BDC-49DE-4176-AC4E-70452EB94D93}.png)

- **数据链路**
  - stage2\_SFT：0\_RooterNote\_data 原始文档 **→ KG标注/judge**，得到的RooterNote Gold KGE（即强模型标注）
  - stage2\_SFT：已验证的RooterNote Gold KGE关系证据 + 0\_graph\_data已验证节点/边/路径 + 原始RooterNote **→ 自动构造的单跳/两跳QA**

- **对齐能力**
  - **KG抽取：**
    - 输入RooterNote原文证据块，输出受控JSON：entities + relations + evidence
    - 目标：让模型学会“从哪段文本抽什么、怎样按schema输出、关系如何回指证据”。
  - **证据化QA：**
    - 输入问题与已检索的关系证据，输出：answer + quote/source/section
    - 目标：让模型学会“基于证据回答并引用”，而非脱离证据凭参数记忆编答案
    - 
- Gold用于：构造问题、构造答案、构造单跳/两跳路径、过滤错误关系；
- 原始RooterNote用于：QA上下文、evidence grounding、引用、source引用
</details>

<details>
<summary>SFT小样本数据构建：Gold关系负责出题和定答案，保证问题和答案正确；原始文档负责提供QA证据，保证QA真实可循</summary>

1\.从 Gold 三元组取关系（A,relation,B）（单跳/两跳，两跳关系来自两个单跳关系）

2\.自动生成问题：“A和B是什么关系”/“A需要使用什么”...

3\.自动生成答案：“A使用B”...

4\.根据 Gold 中的 source.document 和 evidence，回原始RooterNote文档中取 evidence 前后的一小段文本

5\.组成 QA训练样本：问题 + 原始证据文本 → 答案 + 引证
</details>

- 小规模数据：200条（用的没人工/异模审的）
  - 数据情况。train169：validation31（KGE18+KGQA13）。token长度\<4k
    ![{072CB95C-EC3E-4F78-BD20-D6CC6BB3AF94}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0cd94-7bf4-70e4-a147-4a85529dd1be/{072CB95C-EC3E-4F78-BD20-D6CC6BB3AF94}.png)
  - 模型：v3-4k。
  - 训练完毕 + 推理评测**×**：KGE不达标，需人工审

<details>
<summary>评测不达标分析：analysis\_small.md</summary>

模型表现是：

会输出 JSON；

但会使用训练集中不存在的新类型、新关系；

不遵守 Gold relation schema；

不输出关系 evidence；

会过度抽取文档中看似合理但不在 Gold 中的关系；

结果与 Gold 三元组没有重合。

**链路：**数据构建没有明显结构错误；v3-4k adapter加载和梯度训练没有问题；SFT训练也成功完成。

**失败点：**当前 KGE + KGQA 混训配方：RooterNote v1 / NebulaGraph 两套本体同时训练，KGE监督量和任务信号不够集中。

![{4A1C7011-8006-406F-A3A8-8CCE9F1D845D}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0d125-cef6-74d7-967b-12758bfe8d96/{4A1C7011-8006-406F-A3A8-8CCE9F1D845D}.png)




</details>

- 疑问：每一个阶段，训练完模型以后，除了loss，还能看那些指标？  我能想到的就是用推理测试看效果。

![image.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0cd0d-d3b9-716f-b28d-bc44ea469094/image.png)

# 260928

- 8B版本CPT训练完
- 人工审查、修改了规则表和关系，重新训小样本SFT
- 小样本SFT数据存在问题：（1）Role → Activity：RESPONSIBLE\_FOR / PARTICIPATES\_IN 边界不稳定；（2）Document / Metric：MEASURES / CONTAINS 边界不稳定；（3）R0 false positive
  - 解决方法1：从原始文档中抽取符合设定规则的文档

<details>
<summary>数据构造、训练处理</summary>

KGE、KGQA分开训练。先把KGE做成可靠、可写入图谱的基础能力 → 再基于稳定的图谱关系和原文evidence做KGQA。

![{6F4410B3-CF9C-4541-A2FB-644995C9F22F}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0e725-a13a-7066-bc9a-7cd55fdc69dc/%7B6F4410B3-CF9C-4541-A2FB-644995C9F22F%7D.png)

![{B179C594-BF42-40D0-87C3-08C31EBB5AEC}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0e725-dab4-72a3-9947-5fa5cd4dc2c5/%7BB179C594-BF42-40D0-87C3-08C31EBB5AEC%7D.png)



**KGE：**

**Stage E 实体候选：**

输入：短 evidence window

输出：规范 entity span + entity type

实体覆盖通过：第一轮教师实体覆盖 → 第二轮实体覆盖，完全一致后才自动接受，不一致专项裁决。

筛选出来的稳定的entity span/type进入Stage R，得到稳定实体集

**R0：关系是否存在：**

输入：envidence window + 固定方向的候选 head / tail

输出：YES/NO

推理限制：score(YES | prompt)和score(NO | prompt)

作用：过滤无关系pair，避免模型自由生成的 NO\_RELATION

**R1b：关系是什么：**

只对R0 = YES的候选pair做分类

输入：evidence window + 固定 head / tail

输出：受限的relation标签：CONTAINS USES RESPONSIBLE\_FOR PRECEDES MEASURES PARTICIPATES\_IN DEPENDS\_ON PRODUCES

推理受限：score(CONTAINS | prompt)、score(USES | prompt)...

作用：确认“存在关系”的pair中选择唯一canonical relation

**Stage A：确定性组装：**

Stage E entity + R0 = YES pair + R1b relation + 原文evidence → canonical graph triple

就是候选下来的规范entity + 关系存在 + 什么关系 + 原文证据

![{8D012AC3-DFAD-4A3C-94CB-C82805927C73}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0e71b-40a8-7256-b159-6c8b27608d0f/%7B8D012AC3-DFAD-4A3C-94CB-C82805927C73%7D.png)
</details>

<details>
<summary>问题+处理</summary>

1\.Role → Activity：RESPONSIBLE\_FOR / PARTICIPATES\_IN 边界仍不够稳定

2\.Document / Metric：MEASURES / CONTAINS 边界仍不够稳定

3\.R0 false positive

**需要补充：**Role → Activity的对比样本；Document / Metric对比样本；YES / NO hard-negative 候选对。

**处理方法1：**数据量较少，对比边界样本较少，扩充小样本数据集。

**扩充文档：**按当前 R0/R1失败边界（Role→Activity、USES/DEPENDS、Record/Metric、工具/动作、时序）构建可审计的新真实文档候选队列；队列经过 source/semantic 去重后，再用 human canonical vNext card 做完整覆盖标注。

![{36EF06EE-2225-4B35-ABA5-0C4C1322F3D5}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0e75e-3d70-718a-8096-ca027d38e7c4/%7B36EF06EE-2225-4B35-ABA5-0C4C1322F3D5%7D.png)

（1）构建：每领域5个、目标40个的新source队列；8个领域 × 5；

（2）新source经过human canonical vNext card：完整实体覆盖；全 directed candidate pairs；canonical relation / NO\_RELATION；source/semantic隔离


</details>

<details>
<summary>明确现阶段目标</summary>

原始企业文档 → 规范实体、候选实体对、是否存在关系、是什么canonical relation、统一方向+原文证据、可写入Knoeledge Graph、后续再做KGQA

模型回答要有：高precision、有evidence、有唯一relation direction、可追溯、可写入图谱。
</details>

# 260929

<details>
<summary>CPT版本更新为qwen\_8B\_fixed：</summary>

stage2k：数据2k：6020条

stage4k：数据2k+4k：6020 + 1424

stage8k：数据2k+4k+8k：6020 + 1424 + 994

stage64k：数据2k+4k+8k+64k：6020 + 1424 + 994 + 554条

**原始数据：**0\_graph\_data（knowledge console） + 0\_RooterNote\_data（麦麦e学文档）



**数据处理：**0\_knowledge\_model/1\_data\_process/convert\_data.py；然后经过clean\_missing\_data.py



**训练数据：**align\_RL/0\_knowledge\_model/2\_CPT\_pretrain/cpt_data_cleaned中2k-64k数据 ——（cpt\_data\_cleaned数据删除wiki语料，即经过1\_data\_process/convert\_data.py + clean\_missing\_data.py + filter\_wikipedia.py）（align\_RL/continue\_pretrain/prepare\_pretrain\_data.py）——**记得更新到qwen\_8B\_fixed**

![{9E060684-C1AA-426E-8612-D7289F800CE2}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ebd4-d34e-75a4-a864-32bef1fb3e56/%7B9E060684-C1AA-426E-8612-D7289F800CE2%7D.png)

（1）align\_RL/0\_knowledge\_model/2\_CPT\_pretrain/cpt\_data\_cleaned这个是再此基础上经过clean\_missing\_data.py（去除了≤100 token）后的版本。  
（2）是2\_CPT\_pretrain/qwen\_8B\_fixed/data\_cleaned，这个是在（1）基础上去除URL。——最新的用的是这个



**0929变动内容：**

数据去除wiki数据；

添加清洗URL操作；新数据：data\_cleaned

训练2k-data 2k → data 2k+4k，逐级递增。



**数据分析：**

数据统计指标说明：data\_quality\_metrics.md

数据分析脚本：analyze\_data\_quality.py

数据结果：result.md



**模型训练：**/model



**指令：**nohup bash run\_cpt\_cumulative.sh \> model/train\_2k.log 2\>&1 &


</details>

<details>
<summary>SFT：R0 V2版本——失败</summary>

有问题，训练数据分布变化，造成YES/NO判别边界偏移

![{D8493E1C-377C-4548-A57E-AE9F68BD91E8}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ec49-5c78-761a-8fa8-70a7ca6dbd1c/%7BD8493E1C-377C-4548-A57E-AE9F68BD91E8%7D.png)

修正：判别边界向 YES偏移，先在独立 calibration source上选择更合适的 threshold

![{39AF3B43-D8CF-489E-8C29-13EAD12D1A31}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0ec4b-c7ae-73fa-a6aa-8f99209eb0cb/%7B39AF3B43-D8CF-489E-8C29-13EAD12D1A31%7D.png)


</details>

尝试 三路机制：只有自动YES或二次复核通过的pair才能进入R1b；自动NO不进R1b；未复合的不确定pair不能直接进入Stage A。

进度：审review队列、审auto\_no 中的 FN、

# 260930

- CPT模型
  - 模型更新：2\_CPT\_pretrian/ qwen\_8B\_fixed/
  - 评测内容：2\_CPT\_pretrian / qwen\_8B\_fixed / evaluate\_2k 和 evaluate\_4k
  - 2k与4k模型对比报告：2\_CPT\_pretrian / qwen\_8B\_fixed / COMPARISON\_REPORT.md

R0阶段：candidate pair 有R0 score(YES) - score(NO)：YES→进入R1b，NO→默认过滤；

真实有关系的pair被判成N0，会被过滤掉，形成FN；如果没有关系的pair被判成YES，就会进入R1b，形成FP。

三类 NO：

（1）正确NO：gold = NO，prediction = NO：直接过滤

（2）错误NO，即FN：gold = YES，prediction = NO：这种pair真实有关系，但被R0截拦，后续不会进入R1b，会造成图谱关系缺失

（3）错误YES，即FP：gold = NO，prediction = YES：这个会进入R1b，由于R1b中没有NO\_RELATION选项，它会被迫从已知关系中选择一个关系，可能形成错误graph triple。

R0 FN → 漏掉真实关系；R0 FP → 可能制造错误关系都需控制。

现在的问题是，NO RELATION本来应该在R0被滤掉，就是判定为NO，结果被判定成了YES，然后经过了R0进入了R1b，导致R1b中没有这种关系类型，就会瞎给一个关系类型，导致正确率低。

流程变成：

R0：先做 YES/NO 过滤

R1b+NR：如果确实有关系 → 选择8类中的一个；如果R0漏放了无关系pair → 输出NO\_RELATION

![{8C463714-6210-4B5D-A3DA-260E94AC7482}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0f109-533e-77c6-8b53-df2a4620650b/%7B8C463714-6210-4B5D-A3DA-260E94AC7482%7D.png)

![{1C644D68-16D3-437C-9593-4EA5B70615DB}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0f109-a962-74c1-8405-4f69b311d9a2/%7B1C644D68-16D3-437C-9593-4EA5B70615DB%7D.png)

![{F52653F9-F206-488B-BD3D-57097659DFDC}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0f109-d622-71dd-9d2c-1f65e57dd2e5/%7BF52653F9-F206-488B-BD3D-57097659DFDC%7D.png)

1\.分层处理：

R0先行：先判断关系是否存在，避免无效的关系分类；

R1b后续：只在确认存在关系的基础上进行分类；

人工审核：确保高质量的gold数据用于后续训练

2\.证据化要求：

所有关系必须有直接证据支持；

不能依赖常识或泛化语义推理；

证据必须明确表达head → tail的方向；

反向关系必须判为NO；

3\.数据边界控制：

只使用Stage0提升后的数据资产；

不修改上游原始文档或图谱；

严格按source\_id划分train/validation；

避免数据泄漏；

1\.200条pilot数据：60% GPT-5.5 RooterNote Gole + 40% NebulaGraph样本；位置：data/rooternote\_graph\_200\_pilot/；

2\.VNext：

（1）添加大量新文档源，用别的模型对文档进行边界标注（实体和关系提取）；人工审核，生成审核后的高质量gold标注

（2）数据规模增加：filter\_report.json：训练数据：4472条（保持）+ 158条（延迟处理）；验证数据：808条（保持）+ 28条（延迟处理）；关系分布：符合R1b八类白名单关系

3\.训练数据构建：过滤掉不符合白名单的关系：

保留关系：CONTAINS, USES, RESPONSIBLE\_FOR, PRECEDES, MEASURES, PARTICIPATES\_IN, DEPENDS\_ON, PRODUCES；延迟处理关系：MANAGES, RELATED\_TO（不在白名单内）

4\.任务格式转换：原始标注转换为训练格式

![{B2BCD292-4450-4742-BFF0-5C8F7951A7D6}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0f11c-a040-710d-9e5b-3c67f1ce76c6/%7BB2BCD292-4450-4742-BFF0-5C8F7951A7D6%7D.png)

![{ACFCA1C2-4E34-4811-ABBF-62955146A915}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0f11a-1e4b-714b-ac86-06a1e55f859f/%7BACFCA1C2-4E34-4811-ABBF-62955146A915%7D.png)

**当天的长对话结束后，让kiro生成一版上下文压缩窗口内容，方便后续继承**

# 261008

关系边界问题，一下四类关系F1太低

DEPENDS\_ON：0.400

PARTICIPATES\_IN：0.563

RESPONSIBLE\_FOR：0.667

MEASURES：0.667

定位错误所属：

R0 false positive

R0 false negative

RESPONSIBLE\_FOR ↔ PARTICIPATES\_IN

MEASURES ↔ CONTAINS

DEPENDS\_ON ↔ USES

构建定向contrastive数据

<details>
<summary>方案</summary>

**KGE部分**

1\.数据

![{65542ED9-2616-46E2-99CE-CDA0761ACBD0}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a11a32-663b-71db-aee8-f1066067e653/%7B65542ED9-2616-46E2-99CE-CDA0761ACBD0%7D.png)

真实RooteNote文档 → GPT5.5初始标注

→ 人工canonical规则确认

→ canonical Gold vNext

→ 双轮实体覆盖/NO\_RELATION 覆盖

当前 canonical规则已确认：

13类实体，包含Record

CONTAINS 统一容器方向

PRECEDES 统一时序方向

Role-Activity：

主持/组织/负责 → RESPONSIBLE\_FOR

参加/协助/出席 →PARTICIPATES\_IN

低置信关系：

RELATED\_TO

MANAGES

暂不作为主要训练标签，避免兜底污染

2\.模型任务拆分

Stage E：证据 → 实体span/type

Stage R0：固定 head/tail → YES/NO；

使用受限likelihood，不自由生成JSON

    R1b：R0=YES → canonical relation

使用受限 relation label likelihood

Stage A：组装 实体+关系+evidence → canonical KG JSON

KGQA部分

KGE达标后，进行canonical KG relation/path+原文evidence/context →evidence-first KGQA





**当前已完成：**

Qwen8B-8k R1b + NO\_RELATION intrinsic：Accuracy：0.912、Macro F1：0.728

Qwen8B R0 intrinsic：Positive F1：0.733

R0 + R1b 端到端：Accuracy：0.931、Positive macro F1：0.692



**主要剩余问题：**

RESPONSIBLE\_FOR / PARTICIPATES\_IN

MEASURES / CONTAINS



R0 false positive



当前处理：

R0 v2：加入281条针对性hard negative——效果提升

positive F1：0.733→0.741

Recall：0.87→0.892

R1bv2效果下降——删除，保留v1即可。R1b阶段提不上来：数据中关系分布不均衡。

![{9569DF82-47F6-4602-B0D7-95ED8CAE2BFD}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a11a1a-2ba9-70d4-ad96-39811bcefb79/%7B9569DF82-47F6-4602-B0D7-95ED8CAE2BFD%7D.png)



数据层面：source diversity，高难度关系样本，同一关系在不同业务领域中的表达。

新增真实source，保持canonical数据质量。

新增数据必须优先补：

RESPONSIBLE\_FOR

PARTICIPATES\_IN

MEASURES

DEPENDS\_ON





并且每条关系要来自：

独立真实 evidence

完整实体覆盖

完整 candidate pair 覆盖

安全 NO\_RELATION

高质量数据边界
</details>

<details>
<summary>整理下输入输出数据</summary>

stageE：证据→实体及其类型

输入：原始文档中的短证据窗口；

输出：实体原文span、实体类型

输出内容在：proposed\_entity\_coverage.jsonl

输出包含：queue\_id、source\_id、quote、entities、entity\_count、known\_endpoint\_count、status
</details>

# 261009

- 明确SFT阶段输出规范（graph-extract-prompt.md）

- 拿到数据：2\_SFT/0\_new/data\_original/  
  - 处理：
    - （1）恢复现有数据的原始文档ID —— 防止数据泄露，避免同一篇长文档被切分后同时进入train、validation；
    - （2）按documen\_id切分得到train / validation；—— 对数据审核：4类未知properties，不在ontology上的，不是幻觉：名字归一化、缩写
    - 训练+验证数据：2\_SFT/0\_new/data\_use/train.jsonl；2\_SFT/0\_new/data\_use/validation.jsonl
    -

# 261010

- 验证1009模型V0——差

<details>
<summary>验证指标</summary>

- 输出格式验证
  - 是否是合法JSON对象；是否只有一个JSON对象；是否包含entities和relations；实体id是否符合e1、e2、e3格式；实体type是否属于公司ontology；关系type是否属于公司ontology；relation source\_id/target\_id是否存在；是否出现Markdown、解释文字、额外字段；
  - 指标：JSON parse rate、schema valid rate、entity id valid rate、relation endpoint valid rate
- 实体抽取效果
  - 比较输出与target比较：实体name、type、properties
  - 比较：entity precision、entity recall、entity F1、entity type accuracy
  - 单独统计：漏实体、多抽实体、实体类型错误、properties错误
- 关系抽取效果
  - 关系按：（source实体name，target实体name、relation type）比较
  - 统计：relation precision、relation recall、relation F1、source/target方向正确率、relation type accuracy
  - 单独看每种关系哪些容易漏或错
- properties验证
  - 检查公司模型有的properties，Qwen是否能复现；propweties类型是否正确；扩展属性是否被模型丢失；扩展属性是否被模型乱造
</details>

- 拆分数据：实体 + 关系分别训，最后联合处理

- 实体部分：先学name+type - v4版本；——做小样本过拟合验证，确定是训练链路问题还是数据量问题。
  - 过拟合成功（JSON合法率≈1，Entity F1≈1；exact match≈1）
  - 证明： 训练链路√；assistant-only loss能工作；Entity-only prompt能工作；模型能学name、type
  - 对properties也做过拟合验证，确认properties的学习链路，验证没问题。（后期增加）name + type + properties - v5
- 对数据质量处理——v5已处理
  - 正确性、完整性、一致性、可追溯性、数据分布，训练分布和验证分布

# 261012

- 整理当前SFT代码内容
- 学习决策模型内容
- 拿到数据，初步整理，复用v5处理方式

# 261013

- 增加数据2000条样本后train+validation：entity\_full\_v1。与V5相比指标：
  - JSON合法率：0.478 → 0.883
  - Schema合法率：0.435 → 0.861
  - Entity Recall：0.021 → 0.245
  - Entity F1：0.040 → 0.246
  - Property F1：0 → 0.087

- 问题：
  - （1）长输入+大量实体+properties+长JSON输出
    - properties让输出变长，导致JSON截断。validation中：JSON失败：27/230；Schema失败：32/230
    - 很多错误样本的raw output都是已经生成了多个实体和properties，但最后没有完整闭合JSON。这说明不是完全不会抽，而是输出太长时生成不稳定。
  - （2）实体边界不准、实体类型不准、过度抽取、部分文档仍空预测

- validation加入人工gold（entity\_human\_gold\_full.jsonl）验证：
  1\.full\_gold:
  - (1)模型 vs 人工gold：
  - Entity F1：0.205
    Property F1：0.019
    JSON合法率：0.820
    Schema合法率：0.787
  - （2）公司原始标签 vs 人工gold
  - Entity F1：0.780
    Property F1：0.177
  - （3）entity\_full\_v1模型 vs 公司原始标签
  - Validation：
    Entity F1：0.246
    Property F1：0.087
    Test：
    Entity F1：0.286
    Property F1：0.087

- Core模式：validation加入人工gold（entity\_human\_gold.jsonl）

（1）Core模型 vs公司原始标签

JSON合法率：0.864
Schema合法率：0.809

Entity Precision：0.224
Entity Recall：0.255
Entity F1：0.238

（2）Core模型 vs 人工Gold

# 261014

- v3失败
- 先验证gold之后对name、type是否有提升——标签处理后是否正确 entity\_core\_clean\_v1——没提升
- 多模型复核数据
- 以上属于无用功
- 
- full\_v1 validation的问题：
  1. （1）过度抽取：Procedure、Equipment、Role、OrganizationUnit较多
  2. （2）漏抽：Product、OrganizationUnit、Equipment较明显
  3. （3）类型错误：模型输出Person、Organization、Course等公司ontology之外类型
  4. （4）JSON截断：长文本、大量实体、properties导致输出过长
  5. （5）properties不稳定：模型大量生成无法和Gold匹配的属性

- gold之后的问题：（1）Procedure/Equipment过抽严重；（2）product漏抽；（3）实体边界错误（2）实体type判断错误；（4）漏抽；（5）properties生成不一致

- full2：不做gold，先直接根据full\_v1的validation结果做限制：
  - 更严格限制实体只能使用公司12类ontology
  - 强化实体必须有原文证据的prompt
  - 禁止把动作、步骤、描述性短语抽成实体
  - 强化Procedure、Equipment、Role边界
  - 保持properties，但只输出有证据支持的属性
  - 评估时提高生成上限，减少JSON截断
  - 仍然保留full\_v1的长度分布和公司原始标签

- stageE0：entity\_e0\_1200
  - 找文档中可能实体 —— 判断实体type —— 给出原文证据
  - 输出：原文mention + type + evidence
  - 目的：从原文中找出实体并证明其确实存在
- stageE1：

—— pass掉，不用了，直接用公司原始标签数据训练模型即可。只需要关注输出格式正确率。

# 261015

- 学习决策模型reward设计规则
- 设计reward，暂时4条
- 先进行warmup：强化完整ExtractionResult的输出格式。
- form\_full：JSON合法率：92.3%、Schema合法率：64.5%

# 261016

- 做warmup，对比两套方法：
  - form\_500全部数据对应的single：entity+relation直接warmup
    - JSON合法率：94.7%；Schema合法率：71.6%
  - split：entity、relation分别warmup——淘汰
    - Entity JSON合法率：96.7%；Entity Schema合法率：96.7%
    - Relation JSON合法率：96.7%；Relation Schema合法率：33.3%——Entity的预测错误传递给Relation模型了。
- train：validation = 100：30条；lr=2e-5
  - JSON合法率：94.7%；Schema合法率：72.6%

- 小样本grpo目前结果：有个parser bug。parse\_completion()把所有list直接当成“已经解析好的JSON”，导致错误识别，reward没有区分度。——已解决
  - 现逻辑：dict：直接视为解析后的JSON；list：先提取assistant content，再解析JSON、
  - 增加逐completion调试日志

- 验证修正后reward是否有效——grpo
  - JSON合法率：93.7%
  - Schema合法率：73.7%
  - Entity F1：0.345
  - Relation F1：0.0415
  - Property F1：0.148

# 261020

- grpo：200条样本
  - grpo v1：Relation：10；Entity：6；Schema：4；JSON：2
  - grpo v2：Relation：8；Entity：10；Schema：4；JSON：2；Property：2

![{2F4B7324-5959-46AF-8C74-763E902F4EF0}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1572f-7abf-749b-8bfe-8a232da3096e/%7B2F4B7324-5959-46AF-8C74-763E902F4EF0%7D.png)

- 判断到底是Relation reward有效还是Property reward有效；分别：Relation-focused reward 和 Property-focused reward
  - Relation-focused：对JSON、Schema和Relation有小幅帮助；但损伤了Entity和Property
  - Property-focused：没有明显提升Property；整体格式和Entity反而下降
- 检查v2 reward结果检查结论：（1）模型生成的实体/关系结构不稳定；（2）关系ID引用错误；（3）关系type经常非法；（4）think前缀影响严格闭合
- v3：关闭\<think\>输出；
- v4：增加Entity type和Relation端点类型的连续reward
- v5：加入完整13类关系-source/target类型硬约束提示，Relation source/target类型约束；
  - Entity F1：0.355；Relation F1：0.047
  - 原因：**Entity预测误差引入Relation中 + Relation任务本身更难 + 一次性生成任务过重**，证据如下：
    - Relation模型 + 目标实体：Relation F1约0.699
    - 端到端 + Entity模型预测实体：Relation F1约0.023

- 更新方案：
  - Entity reward为主、Relation/Schema作为保护
  - 完成后再评估Entity F1、Relation F1和Schema，确认Entity-focused阶段
  - Entity-focused阶段：主要提升Entity F1；弱化Relation F1，保护JSONL合法率、Schema合法率、Entity合法、Relation端点合法
  -

<details>
<summary>v1、v2参数：</summary>

per\_device\_train\_batch\_size：2

gradient\_accumulation\_steps：1

max\_steps：10

num\_generations：8

learning\_rate：1e-6

temperature：1.3

top\_p：0.9

top\_k：50

repetition\_penalty：1.05

max\_prompt\_length：24576

max\_completion\_length：4096
</details>

<details>
<summary>v3参数：——暂时没训</summary>

per\_device\_train\_batch\_size：2

gradient\_accumulation\_steps：2

max\_steps：50

num\_generations：8

learning\_rate：2e-6

temperature：1.3

top\_p：0.9

top\_k：50

repetition\_penalty：1.05

max\_prompt\_length：24576

max\_completion\_length：4096
</details>

R = (10 \* local\_entity\_f1 + 8 \* local\_relation\_f1 + 2 \* property\_f1 + schema\_reward + json\_reward)

# 261021

- 人工审核小样本数据的实体的原文证据
  - 实体是否应该抽取；name是否正确；实体边界；type是否正确；是否过抽/漏抽；别名和规范名称——这里relation时记得将关系也删除
  - 确认别名范围
- 整理别名/名称变体，做别名/变体 → 规范名称 映射，输出统一使用规范名称
- validation阶段名称归一化映射：别名统一归一化
- bash run\_grpo\_entity\_clean\_v2.sh：用归一化名称后数据训练版本，validation也是同样规则；
  - Entity precision：0.326
  - Entity recall：0.483
  - Entity F1：0.3892

# 261022-23

- clean\_v3：加强过抽惩罚
  - Entity precision：0.3584
  - Entity recall：0.4526
  - Entity F1：0.4
  - schema：0.789
- 接下来围绕：precision、无证据实体惩罚、步骤/属性过滤、实体边界、过抽
- clean\_v3 : train上判断：是否过拟合、模型是否学会clean train目标、reward是否有效
  - Entity Precision：0.3514
  - Entity Recall：0.4234
  - Entity F1：0.3840
  - schema：0.70
- warmup + clean\_v3 + step200：new/run\_eval\_entity\_precision\_clean\_v3\_steps200.sh
  - Entity Precision：0.4021
  - Entity Recall：0.4073
  - Entity F1：0.4047
  - JSONL：97.9%
  - schema：91.6%

- 修正warmup数据：clean\_warmup + clean\_v3+step50
  - 验证集：
    - Entity Precision：0.4147
    - Entity Recall：0.4246
    - Entity F1：0.4196
    - JSONL：97.9%
    - schema：86.3%
  - train集
    - Entity Precision：0.3762
    - Entity Recall：0.3965
    - Entity F1：0.3861
- clean\_warmup + clean\_v3 + step200 + new\_reward：new/run\_eval\_entity\_new\_reward\_cleanwarm\_steps200.sh

- 验证非步数太低、非reward问题

- new\_reward\_v2

# 261026

- base 指标
  ![{8D75FAB6-4B8D-4D01-B05A-90157DABFCCF}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a177ac-4132-725b-a089-84e38d6fd2a2/%7B8D75FAB6-4B8D-4D01-B05A-90157DABFCCF%7D.png)
- 基线GRPO：4\_grpo/new/model/grpo\_entity\_new\_reward\_cleanwarm\_steps200\_v2
  - 训练链路是：3\_warmup/model/clean\_single\_warmup\_100/best
    - → clean train
    - → new\_reward v2
    - → 200 GRPO steps
    - → grpo\_entity\_new\_reward\_cleanwarm\_steps200\_v2
  - 指标：
    - Entity Precision：0.4460
    - Entity Recall：0.4095
    - Entity F1：0.4270
    - Relation F1：0.0375
    - Property F1：0.1477
    - Schema合法率：0.8105
    - JSON合法率：0.9474
- OPSD
  - JSON合法率：0.9684
  - Schema合法率：0.8316
  - Entity Precision：0.4
  - Entity Recall：0.4784
  - Entity F1：0.4357

# 261027

- OPSD\_V3——效果比v1差，未记录
- 测试SFT阶段，修正

# 261028

- 整理现有内容
- 全套更换，用新数据集从SFT开始更换
- SFT指标：（best = checkpoint-90 = 1.96 epoch（约 2epoch），best\_metric=0.4349（eval\_loss 最低点），目前保留2epoch（best）、4epoch（last））
  ![{8D33B86E-8CC8-45A0-B445-45E66EE23705}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18242-e032-779b-9214-875c402d6bd2/%7B8D33B86E-8CC8-45A0-B445-45E66EE23705%7D.png)
  ![{F7CB56C1-BEB9-4069-8DB8-44302F681531}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1827b-8e80-74ac-9e1b-d77b84ed94ef/%7BF7CB56C1-BEB9-4069-8DB8-44302F681531%7D.png)

![{AC5721E4-8F39-4D1D-9285-5AB649A34A88}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18314-eb37-747f-a32f-6fb181f7b18a/%7BAC5721E4-8F39-4D1D-9285-5AB649A34A88%7D.png)

- SFT：8epoch

![{C9388AAC-0822-4FF7-A63F-2D95C9336F8C}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1831c-3199-767b-8d29-d8f1779232c5/%7BC9388AAC-0822-4FF7-A63F-2D95C9336F8C%7D.png)

# 261029

- grpo\_v2：SFT\_8epoch
- grpo\_v3：SFT\_2epoch + warmup + grpo\_v3 （先使用不过拟合的SFT\_epoch）
  ![{0DBE711A-47B5-40E4-95FD-25BB12197FC9}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18633-8f50-735b-b2ef-d96195659b53/%7B0DBE711A-47B5-40E4-95FD-25BB12197FC9%7D.png)
  （最佳点checkpoint-100）
  ![{7B12BEC2-4A9D-413F-83F2-D2AB05E4235E}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a186b5-e39f-745d-a501-95616b387e3e/%7B7B12BEC2-4A9D-413F-83F2-D2AB05E4235E%7D.png)

![{71FA72DE-44D9-4DF1-84D3-7E386BA3C91A}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18718-b6f7-76de-aad7-460f6fd83fd8/%7B71FA72DE-44D9-4DF1-84D3-7E386BA3C91A%7D.png)

- 150条数据的OPSD\_v1、opsd\_v2

![{33D6773A-1480-4AFB-B504-1D765E977DB5}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a187e4-4667-71cc-adf4-1d806b2e7abb/%7B33D6773A-1480-4AFB-B504-1D765E977DB5%7D.png)

- OPSD\_full

![image.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18a4c-336d-7218-ad7e-2035aa2e44bb/image.png)

# 261030

### 模型环节：

- opsd\_full：只训错误版本，未添加正确样本
- opsd\_full\_replay：错误：正确=6：4，效果\<opsd\_full
- GRPO\_v4a（prompt一致版本）：证明prompt不一致是GRPO\_v3 在 100步后退化的主要原因之一。

![{D2EE02A1-2C88-496C-9EE9-5021A9A3B5ED}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18ceb-8fed-735e-bc07-42ee8c11d6b2/%7BD2EE02A1-2C88-496C-9EE9-5021A9A3B5ED%7D.png)

### 数据环节

- 类型A：模型多抽（模型有，gold无的）。人工审核Procedure、BusinessTerm边界（目前F1：0.23-0.35，提升空间较大）
- 数据类型B：模型漏抽（gold有，模型无的）

![{FCEDB4DB-B24F-4399-8EC9-F00BD7C98BFB}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18ba2-adc9-7447-b812-a5255407c147/%7BFCEDB4DB-B24F-4399-8EC9-F00BD7C98BFB%7D.png)

### 测试验证内容及结果（见all.md）

- 测试teacher是否有优势：把gold放进教师prompt，让ck100贪心生成，看其entity F1是多少。—— 验证是**信号稀释，**不加掩码的蒸馏信号大部分被属性、关系这类长文本占去，所以opsd\_ce只算实体名token，按能都学进去，能否迁移到val。

- opsd\_ce：关闭在线生成、蒸馏、锚点，相当于“在错误样本上做定向SFT”
  - 验证什么？：只要监督信号够直接，模型能否见实体名学进去，学到后是否能迁移到val。
  - opsd\_full的问题：opsd的设计本身：老师是同一个模型+gold提示，两者几乎一样（蒸馏损失才0.01），没有东西可教。
  - 数据不变，是ck100在训练集上的140条错误样本（entity F1\<0.5）。
  - 错误样本140条来源：对每条样本，grpo-ck100输出的实体集合和gold的实体集合比较，按（名字，类型）严格匹配entity F1，筛出来\<0.5的“错误样本”。
- entity中两大类的F1

![{A721CE9C-8DD7-4306-A23C-2CDB5574833D}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18c28-4c3f-74ac-bbcb-95978698b384/%7BA721CE9C-8DD7-4306-A23C-2CDB5574833D%7D.png)

- GRPO（原prompt版本重跑GRPO），v4a-ck200，好，暂时以这个为基础进行测试

### 目前结果

实体名称 严格 → 宽松 的F1指标

![{7C25944A-97B3-47CA-BD94-B26C7AA83978}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a19545-4990-7549-89d9-35a0f1253667/%7B7C25944A-97B3-47CA-BD94-B26C7AA83978%7D.png)

GRPO\_V5：SFT2-8epoch的平均 →对应warmup2-8的平均

GRPO\_v4a：原prompt + SFT2epoch + warmup2

GRPO\_V6：GRPO\_V5基础上训练1epoch的

# 2611102

- 验证其余细节，现阶段所有内容保存到：0\_maimai/report/final\_report.md
- 整理现阶段内容、文件夹等。

# 261103

- OPSD训练集上指标：

![{DE6BADEC-1571-462B-9F97-EE99DFCD8A49}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1a50a-5021-734a-bc39-8ddbe3cd5b15/%7BDE6BADEC-1571-462B-9F97-EE99DFCD8A49%7D.png)

# 261104

- 数据去重；按之前规则处理数据
- 启动SFT链路8epoch（soup：epoch2-8）

![{05FBAD82-57F5-4A49-992D-8AB1DA5E7770}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1aa8b-64cc-7717-a302-946eec9c5bd3/%7B05FBAD82-57F5-4A49-992D-8AB1DA5E7770%7D.png)

# 261105

- 新旧数据存在口径不一致问题，按照新规则清洗一下数据，data1000/data\_clean
- lora\_model1000\_v2

![{41D37BC8-391D-4CBA-AAAB-663A87E15F47}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1aebe-c601-753d-bf0e-81583035bce0/%7B41D37BC8-391D-4CBA-AAAB-663A87E15F47%7D.png)

- warmup\_v1(data\_1000 - lora\_model1000)

![{B6664BC8-74A1-491D-B0CE-5BC3D53F0099}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1aad2-9fab-71b1-bab4-3b3ab9301c11/%7BB6664BC8-74A1-491D-B0CE-5BC3D53F0099%7D.png)

- 还剩一个点（prompt针对是否接受后缀的统一）——未验证，等结果出来

# 261106

- warmup\_clean

![{EFF772CB-5003-4674-AE1C-39C1143BF6F7}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1af48-c6d2-74be-8e87-48669be1c03b/%7BEFF772CB-5003-4674-AE1C-39C1143BF6F7%7D.png)

（warmup\_clean反而降低是因为：有效与无效之间摇摆得样本，0.039的降幅主要来自几条长样本的循环）

长样本、多实体样本容易循环（gold实体多、输入长），是SFT模型稳定性的问题。每个模型上都存在，7个模型无效条数都在 7 到 12 之间。要解决它，方向是生成稳定性（比如重复惩罚、限制实体数、GRPO 的格式惩罚）。

- GRPO\_clean（基于clean\_SFT — clean\_warmup）
- GRPO中识别问题
  ![{B22609F1-4F4D-43BC-BB93-78349461E1D1}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1bb18-64ac-764b-9c57-48e4e44f070c/%7BB22609F1-4F4D-43BC-BB93-78349461E1D1%7D.png)

![{4789D58C-F86A-4B6B-BC77-51545A73924B}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1bb18-e939-761a-b68d-a39ade294113/%7B4789D58C-F86A-4B6B-BC77-51545A73924B%7D.png)

![{75AA1CD5-9534-4465-93AD-01F50D136848}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1bb23-12d0-729d-ae01-9d7f6a6d5f24/%7B75AA1CD5-9534-4465-93AD-01F50D136848%7D.png)

# 261109

- 加大prompt：1→8/步（生成候选的参数），其中40%无效——待处理，等b8（种子43复现）结束

![{2B1574DC-7D18-48AF-BA31-710D4A29D39F}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1be98-1ff6-703e-ab14-2f59b355ea89/%7B2B1574DC-7D18-48AF-BA31-710D4A29D39F%7D.png)

- 现有结论：

![{40741D5A-B16B-4A5F-9F5B-2CBC71350E21}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1be98-c24c-71e6-9370-1bfc39d3e5dc/%7B40741D5A-B16B-4A5F-9F5B-2CBC71350E21%7D.png)

# 20261110

- Procedure口径统一，review/label中

![{9B33A42C-2C61-4271-9FD0-B2559029ADFC}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1bea6-1d3a-7408-804d-09d606291a70/%7B9B33A42C-2C61-4271-9FD0-B2559029ADFC%7D.png)

- GRPO参数修改

![{678BEE06-CCCD-46C8-9981-6A2B2E1F6949}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1c43b-45c9-74dc-99c2-a6a6c2def573/%7B678BEE06-CCCD-46C8-9981-6A2B2E1F6949%7D.png)

- OPSD数据采样准备
- SFT3000样本

# 261111

- 数据重标2950条测试
- SFT3000：F1指标**0\.518**（SFT1000：0.488）——扩大数据量有效。
- SFT全量

# 261112

- SFT全量（筛出来的7160行）
  ![{70452E95-005D-4EFC-B71B-BF226E43D44C}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1cd82-ebc6-7108-a6ab-ac4950720578/%7B70452E95-005D-4EFC-B71B-BF226E43D44C%7D.png)

- 加入否定清单的重标数据2950条训SFT得到结果 —— 单次重标精确率高，原标注召回率高，所以尝试融合标签多次重标数据（根据不同标签类采用不同规则，见report1000）

val-54

![{925E51BA-2880-4CBC-BB40-AEE81A2B1A52}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1ce7c-13d8-733f-a6fb-cf5fbba73919/%7B925E51BA-2880-4CBC-BB40-AEE81A2B1A52%7D.png)

val-84

![{C3C0153E-08F2-4C5B-AD71-CB92BCAF63B7}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1cee1-d5cd-706f-a831-795f108214ea/%7BC3C0153E-08F2-4C5B-AD71-CB92BCAF63B7%7D.png)

# 261113

- 3次重标2950条（restore\_data）—— 多次重标+混合标签C-980方案——否定掉，不升反降。
- 对graph\_data.md生成schema，基于md+schema rebuild数据，先抽60条单独验证新数据是否靠谱，然后全部标注——5192条
- 合并new\_graph\_data5190+new\_restore\_data8170 = 1.3w
- SFT8170-8epoch-soup2-8epoch
- SFT1.3w

# 261117

- graph数据类型
  ![{9F3B4390-3E13-4060-BFB4-47D424E2D6F7}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1e840-4b6d-728c-a734-43122ed07e8e/%7B9F3B4390-3E13-4060-BFB4-47D424E2D6F7%7D.png)
- 1\.3wSFT训练

![{F0180207-265C-4013-B34B-8B9771CB9AA2}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1e804-2853-76a9-bd22-2c95b96d9b34/%7BF0180207-265C-4013-B34B-8B9771CB9AA2%7D.png)

整体一览表：

![{E1360071-5EAD-481F-9C02-56ECBD9A0B39}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1e890-c292-70b6-b507-d2ac66f9189e/%7BE1360071-5EAD-481F-9C02-56ECBD9A0B39%7D.png)

# 261118

- 1\.3w-warmup

![{97A96C35-FC5B-492C-915D-A7278ED2C03E}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1e963-fe46-708e-bae1-e84bdd191852/%7B97A96C35-FC5B-492C-915D-A7278ED2C03E%7D.png)

- 做一版只entity训练的SFT-2950条：只训实体（去关系和属性，种子42、种子43）——提升不明显，说明影响不大
- 需要验证一个问题：GRPO：整条序列一个奖励，梯度分摊到所有token，现有样本输出92%的token与奖励无关，信号被稀释
- 对restore数据迭代——（进行中）

restore 一旦也有了口径块，精确率就和 graph在同一水平。所以更准确的说法是：restore 原标注"差"，主要差在没有对齐的标准

![{5330453E-79E4-49A1-8DBE-B7B440082351}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1ee95-e88b-72e6-a233-c1c9760a8dc0/%7B5330453E-79E4-49A1-8DBE-B7B440082351%7D.png)

# 261119

- 约束口径的数据标注980条验证有效r13-980——会上确定不需要重造数据

![{DBBCBB6E-97F1-4800-985C-0772583F507F}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1f1a0-b2af-769e-b035-a681a04bc0cc/%7BDBBCBB6E-97F1-4800-985C-0772583F507F%7D.png)

- warmup1w3
- grpo1w3启动

# 261120

- vLLM替换原来HF推理框架
- 进行GRPO

# 261123

- 进行opsd，多种子
  ![{1D29AD05-7CEB-4C15-B973-1B18DCAEE41C}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a208c1-9e9a-70ca-93b4-9ef98f77887a/%7B1D29AD05-7CEB-4C15-B973-1B18DCAEE41C%7D.png)
- decision-summary（决策模型的错误数据）处理

# 2611124

- 错误样本补强训练
- 阶段一（只训练错误数据：decision-summary）；阶段2：阶段1模型基础上 + 错误数据decision-summary×1 + opsd×3；
  - 实验A： 阶段1模型基础上 + 错误数据decision-summary×1 + opsd×5  -1epoch
  - 实验B：原模型基础上 + 错误数据decision-summary×1 + opsd×5  -1epoch
  - 实验C：阶段1模型基础上 + 错误数据decision-summary×1 + opsd×1  - 3epoch
  - （opsd数据重复n次防遗忘；错误数据不重复防过拟合）

![{569610FC-B673-4C77-9C14-ACD15A5E47CE}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a20b33-3a12-741d-89f9-8611b742788b/%7B569610FC-B673-4C77-9C14-ACD15A5E47CE%7D.png)

![{2FD194CB-841F-496F-9B8E-191CD30CACF8}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a20c0d-1547-7460-9491-64c81ac1a354/%7B2FD194CB-841F-496F-9B8E-191CD30CACF8%7D.png)

- 模型说明。可选实验A结果

![{9CB0EDED-7522-4F0A-961B-123DABB12E49}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a20c13-ebbf-705d-bda0-3e6b10c0d621/%7B9CB0EDED-7522-4F0A-961B-123DABB12E49%7D.png)

# 261125

- 整理opsd版本
- agent-decision-model结果验证

26/28°

外面30°

![{057A2E07-7A8F-433C-A85C-DDB0911D780B}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1ce88-d467-70ef-aa00-b31d9fcdc91d/%7B057A2E07-7A8F-433C-A85C-DDB0911D780B%7D.png)

为什么在val\_220的220条prompt上评测，之后用val\_clean打分。

模型的预测只取决于原文和提示词，不取决于标签。val\_clean是val\_220去掉清洗后零实体的2条，原文和提示词完全相同。生成一次220条的而预测，之后技能对val\_clean218条打分，也能对原val\_2002条等价，只是少了和其他模型逐条对齐的好处。

dssh

# 小样本数据gold质量

![{4A891C27-CE5B-47BA-9069-77C41A46550C}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a19b61-bba8-77e0-9fa1-9d3310ed0cbf/%7B4A891C27-CE5B-47BA-9069-77C41A46550C%7D.png)

![{BD67AD7E-E944-4D8C-8B3D-8BAD514D7C6F}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a19b62-10f0-71dd-90de-dd8a9569e065/%7BBD67AD7E-E944-4D8C-8B3D-8BAD514D7C6F%7D.png)

![{3828C146-2EB2-4663-B927-FF172CC1CFA3}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a19b62-c926-751b-9ae6-49126590ef71/%7B3828C146-2EB2-4663-B927-FF172CC1CFA3%7D.png)

带教还做的处理：会统计
name\_not\_verbatim（实体名不在原文中的实体），我们的 audit.json 里这项是 962
条，和前面我们算出的"约 22.8% 到 28.6% 的 gold
实体名不是原文原样"是同一回事

- 可以两个版本：（1）严格匹配（2）放宽到同类型的子串
- 待办：OPSD\_full这个版本：可以再放宽到同类型子串测一版本
- 
- 现在的问题是：没有严格术语表？

![{11FA2DE0-C24F-449D-B399-CA0A44CB1E93}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a18547-d0ef-75e5-8dcd-40e9ea961067/%7B11FA2DE0-C24F-449D-B399-CA0A44CB1E93%7D.png)

用过拟合去验证能不能学到。

kiro-cli --resume-id fb53c2f8-6c7e-4322-9a82-0c9df9e0a4de

数据

过拟合：80——90

要在带教基础上弄了，我自己的删除

sft的数据做泛化

先改评估，然后再改训练

在Entity确认后，再检查：

source实体
target实体
relation type
关系是否真的存在
原文证据

从validation中识别出来：

模型漏实体的类型
长文档失败
JSON生成失败
某些实体type困难
某些properties困难

然后针对这些失败类型调用强模型补充。

真实数据
→ 训练初始SFT模型
→ validation发现失败类型
→ 强模型针对失败样本补标
→ 修正/补充公司训练数据
→ 重新训练
→ 验证格式和抽取质量

![{10C2B4E1-1F51-4761-87C4-68423DED067D}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a1251c-50e5-71aa-8e2d-ecd51d842797/%7B10C2B4E1-1F51-4761-87C4-68423DED067D%7D.png)

先审计2\_SFT/0\_new/data
→ 恢复文档级ID
→ 审核公司模型标签
→ 建立公司真实数据baseline SFT
→ 评估失败类型
→ 再决定哪些地方需要GPT-5.5补标

![{54FF01BC-DA62-41BC-949B-488D3C088386}.png](https://ai-rooternote-cdn.mcdonalds.cn/019addf4-0aac-7337-bebc-cd8416f5a49a/files/01a0a7ff-b02b-748a-a33c-38cec665080e/{54FF01BC-DA62-41BC-949B-488D3C088386}.png)