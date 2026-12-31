# Arxiv Daily Deep Report - 2026-12-31

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 3
---

## 1. Long-Context Adaptation and Test-Time Self-Training for ASR on Dysarthric Speech

**作者**: Robert Flynn, Wing-Zin Leung, Heidi Christensen, Anton Ragni
**链接**: [2612.46818](https://arxiv.org/abs/2612.46818)
**分类**: Speech Recognition | **关键词**: dysarthric speech recognition, long-context adaptation, test-time self-training, in-context adaptation, speaker adaptation, Conformer, CTC

### 核心痛点
- 构音障碍语音识别（DASR）因发音、发声、语速和节奏的高度变异，以及数据稀缺，导致从训练说话人到测试说话人的泛化困难。
- 现有DASR数据集（UASpeech、TORGO）规模小（23名说话人），缺乏长时录音；SAP数据集虽大（424说话人，334小时）但以短句为主，无法直接提供长时录音用于测试时自适应。
- 监督式说话人自适应需要标注数据，不实用；说话人条件化方法（i-vector/x-vector）将说话人信息压缩为固定维度，无法像监督自适应那样从每个新样本持续学习。

### 方法创新
- 利用SAP数据集中同一说话人的大量短句，通过拼接构建长时录音（>20分钟），从而研究长时数据对DASR自适应的益处。
- 比较两种无监督测试时自适应方法：
  - **上下文自适应（ICA）**：将长连续频谱图块输入ASR模型，利用模型上下文窗口内的隐式自适应；训练和评估序列长度超过20分钟。
  - **测试时自训练（TTST）**：在测试时用模型自身预测进行多轮自训练；对长录音分段，每段进行自训练更新：输入频谱X及其增强副本X'（频率掩码），分别得到概率分布P和P'，解码P得到伪标签Y*，用Loss(Y*, P')的梯度更新模型；重复多轮后推理。
- 基于预训练的Conformer CTC模型（6层，768维，6头旋转位置编码，4096词表，自条件CTC），在Spotify Podcast Dataset（60K小时）上预训练，然后在SAP数据上微调（25轮）。
- 提出缓冲评估方案：将录音分块为与上下文等长的段，步长为0.125×上下文，只取每段中间部分的预测以保证左右上下文。

### 实验结果
- 零样本（仅Spotify预训练）和微调后（SAP 25轮）的WER对比（表I）显示：
  - TTST在零样本下效果最佳：1轮预训练模型+TTST（2.7分钟上下文）WER从33.9%降至26.0%（相对降低约23.3%）；6轮预训练模型+TTST WER从30.1%降至23.4%（相对降低约22.3%）。
  - ICA在微调后效果最佳：6轮预训练模型，上下文21.8分钟时微调WER从16.5%（0.2分钟）降至14.2%（相对降低约13.9%）；但摘要指出ICA在微调后平均相对WER降低可达18%。
  - TTST在零样本下最大相对WER降低达18.8%；ICA在微调后平均相对WER降低达18%。
  - 增益因障碍类型和严重程度而异：微调后ALS说话人的相对WER降低超过25%。
  - 额外预训练（6轮 vs 1轮）降低整体WER，但可能减少ICA的相对收益；在某些困难情况下，1轮模型可匹配或超过6轮模型。
- 分析表明：ICA主要通过将识别向特定说话人适配来获益；TTST还更一般地向构音障碍语音域适配。

### 一句话评价
本文通过拼接短句构建长时构音障碍语音录音，系统比较了上下文自适应与测试时自训练两种无监督测试时自适应方法，证明了长时数据对DASR自适应的有效性，并揭示了两种方法在不同微调阶段和说话人群体中的互补优势。

---

## 2. RAPTORS: Overlap-aware Speech-augmented Language Modeling for Speaker Diarization and Recognition via Overlap Event Vector

**作者**: Jhih-Rong Guo, Bi-Cheng Yan, Tien-Hong Lo, Jeih-weih Hung, Berlin Chen
**链接**: [2612.46221](https://arxiv.org/abs/2612.46221)
**分类**: Speaker Diarization and Recognition / Speech-Language Models | **关键词**: Speaker Diarization and Recognition, Overlapping Speech, Speech-Language Models, Overlap Event Vector, Serialized Output Training, Overlap Speech Detection

## 核心痛点
- **任务定义**：说话人日志与识别（SDR）需要联合回答“谁在何时说了什么”，是多说话人对话场景中的关键任务。
- **现有路线局限**：级联框架存在误差传播、说话人特征与语义特征分辨率不匹配、边界建模解耦等问题；说话人属性 ASR 受 token 级粗粒度限制；基于 SLM 的 SDR 通过 next-word prediction 统一建模时间戳、说话人标签和转写，但在**重叠语音区域**仍显著退化。
- **重叠语音是关键瓶颈**：论文指出重叠语音仅占总音频时长约 32%，却贡献了 SDR 系统近 90% 的错误；重叠比例与 diarization/transcription 错误率高度相关。

## 方法创新
- **提出 RAPTORS**（Robust Acoustic Prompting for Temporal Overlap-aware Recognition with SLMs）：一种轻量、可插拔的 SLM-based SDR 框架，用显式重叠声学线索增强 backbone LLM。
- **Overlap Event Vector（重叠事件向量）**：定义可训练嵌入 \(e_{ov} \in \mathbb{R}^{D_{LLM}}\)，作为重叠区域音频 token 的条件信号；通过二值重叠掩码 \(M=(m_1,\dots,m_{L'})\) 控制注入位置，增强表示为 \(\hat{h}_i = h_i + m_i e_{ov}\)。
- **重叠掩码构建**：训练时由 oracle 时间戳说话人标注计算每个音频 token 的活跃说话人数 \(n_i\)，当 \(n_i \ge 2\) 时 \(m_i=1\)；推理时可来自任意 off-the-shelf OSD 系统，或由说话人日志结果中至少两个活跃说话人标记生成。
- **扰动训练策略**：为避免模型过度依赖完美重叠标注并提升对检测误差的鲁棒性，对训练掩码施加三类扰动：① 将每个重叠段平移最多 \(J\) 个音频 token；② 以概率 \(p_{drop}\) 丢弃重叠段；③ 以概率 \(p_{fp}\) 注入最多 \(K\) 个假阳性重叠段。实验设置为 \(J=1, p_{drop}=0.15, K=1, p_{fp}=0.15\)。
- **与任意 OSD 无缝集成**：可使用 Pyannote、DiariZen 或 Oracle OSD；Pyannote 直接输出帧级重叠分数，DiariZen 则对两个及以上活跃说话人的 powerset 类别概率求和。
- **模型实现**：以 Qwen2.5-Omni-7B 为 backbone，LM 采用 4-bit NF4 量化，对 audio encoder、projector 和 LM 应用 rank=16 的 LoRA，其余参数冻结；使用自回归交叉熵损失和 AdamW，学习率 1e-4，训练 10 epochs。

## 实验结果
- **数据集**：AMI-SDM 与 AliMeeting；AMI 使用单远端麦克风子集，AliMeeting 使用远场录音第一通道。重叠语音在 AMI-SDM 各 split 中约占 11.3%–14.7%，在 AliMeeting 中约占 12.8%–18.8%。
- **评价指标**：DER、WER/CER、cpWER/cpCER、\(\Delta cp\)（WER 与 cpWER 的差距，用于衡量说话人分配错误）以及 SCA。
- **主要结果（AMI-SDM）**：Qwen2.5-Omni-7B 监督微调基线 DER 18.20%、cpWER 35.72%；RAPTORS 使用 DiariZen OSD 后 DER 降至 **16.22%**、cpWER 降至 34.23%、\(\Delta cp\) 从 12.16% 降至 10.51%、SCA 提升至 74.47%。使用 Oracle OSD 时 DER 进一步降至 14.58%。
- **主要结果（AliMeeting）**：监督微调基线 DER 16.90%、cpCER 29.05%；RAPTORS 使用 DiariZen OSD 后 DER 降至 **14.91%**、cpCER 降至 27.65%、\(\Delta cp\) 从 8.02% 降至 7.43%、SCA 提升至 84.99%。使用 Oracle OSD 时 DER 降至 12.84%。
- **消融观察**：不使用 OSD 时 RAPTORS 在 AMI-SDM 上 DER 为 17.90%、在 AliMeeting 上为 15.75%，说明即使缺少外部重叠检测器，重叠事件向量与扰动训练仍带来收益；不同 OSD 质量会影响最终性能，Oracle OSD 最优。
- **对比基线**：优于 Pyannote + Whisper-large、TagSpeech、Qwen2.5-Omni-7B 及其监督微调版本等。

## 一句话评价
RAPTORS 是首个显式将重叠声学线索注入 SLM-based SDR 系统的工作，通过可训练重叠事件向量与掩码扰动训练，在多个 OSD 质量条件下显著降低重叠语音导致的 diarization 与转写错误，方法轻量且可与现成重叠检测器即插即用。

---

## 3. UniDiar: Joint Diarization of Speakers and Anonymous Sound Events

**作者**: Zihao Quan, Hang Chen, Jun Du, Qing Wang, Sabato Marco Siniscalchi, Ya Jiang, Boyuan Dong, Shuaipeng Zhang
**链接**: [2612.46179](https://arxiv.org/abs/2612.46179)
**分类**: Speaker Diarization and Sound Event Detection | **关键词**: joint diarization, speaker diarization, anonymous sound event detection, permutation-invariant training, set prediction, audio diarization

# UniDiar: Joint Diarization of Speakers and Anonymous Sound Events

## 核心痛点
- 传统说话人日志（Speaker Diarization）只按说话人分组语音区间，而声音事件检测通常把所有语音合并为一个类别，难以统一回答“谁在何时说话”和“什么非语音事件在何时发生”。
- 现有统一音频事件检测方法 T-UAED 依赖预定义声音类别词表，遇到词表外事件（如未定义玻璃碎裂声）无法给出专门输出；SA-UAED 进一步将笑声、咳嗽等关联到产生者，但本文关注“声音发生时谁在说话”，而非谁或什么产生了声音。
- 音频日志（Audio Diarization）可在无预定义类别和提示下分组重复声音，但按 DESED 约定会把所有语音合并为一个类别，无法区分个体说话人。
- 关键挑战在于：说话人和匿名非语音事件需要两套独立的可排列活动轨道；跨类型交换轨道可能改变语音区间定义，仅靠时间信息无法区分角色。

## 方法创新
- 首次形式化“联合日志”任务：同时预测最多 Q_spk 个说话人轨道和 Q_ev 个匿名非语音事件类别轨道，两类轨道各自独立可排列，但不可跨类型排列。
- 提出 UniDiar：使用共享编码器提取声学记忆，并通过共享 Transformer 解码器让说话人查询与事件查询交互，共享声学证据；但输出头与匹配过程按类型分离。
- 查询设计：每个查询由可学习槽嵌入和类型嵌入组成；两类查询堆叠后输入共享解码器，自注意力跨所有查询，交叉注意力访问共享声学记忆。
- 类型专用输出头：每种类型有独立的帧级 mask 头和片段级 presence 头；通过 presence 概率对帧级概率进行门控，抑制未使用槽位。
- 类型约束匹配与监督：按类型独立执行 Hungarian 匹配，使用 BCE 与 Dice 代价；mask 监督使用未门控 mask，presence 与计数使用门控概率；训练时加入说话人 powerset 辅助头和事件辅助头，推理时丢弃辅助头。
- 训练数据构造：将 AudioSet Strong 非语音片段叠加到 AMI、AliMeeting、AISHELL-4 会议音频中，保留原始说话人时间，按目标事件覆盖率与 SNR 随机混合；将同一标注类别的所有区间归入一个匿名事件轨道。

## 实验结果
- 在三个会议语料上，UniDiar 的宏平均说话人 DER 为 13.30%，与干净纯说话人基线 13.06% 接近；在 DESED 上音频 DER 为 38.31%。
- 分语料说话人 DER：AMI-SDM 14.98%，AliMeeting-Far 14.19%，AISHELL-4 10.73%。
- 与干净纯说话人基线相比，UniDiar 在 AMI-SDM 上 DER 降低 0.33 个百分点，在 AISHELL-4 上降低 0.05 个百分点，在 AliMeeting-Far 上增加 1.09 个百分点。
- 在合成混合数据研究中，UniDiar 达到 16.34% 说话人 DER 和 28.68% 非语音事件 DER。
- 与学习查询角色的系统相比，UniDiar 将事件 DER 降低 1.94 个百分点，代价是说话人 DER 增加 0.10 个百分点。
- 与音频日志基线相比，UniDiar 在 DESED 上显著优于 BEATs 重实现（82.80%）和 SPEAR 事件查询基线（43.25%）。

## 一句话评价
UniDiar 通过“共享查询交互 + 类型专用输出与匹配”的统一框架，在不依赖说话人注册和预定义事件词表的条件下实现了说话人与匿名非语音事件的联合日志，在保持说话人日志性能接近纯说话人基线的同时显著提升了开放类别声音事件日志能力。

---

