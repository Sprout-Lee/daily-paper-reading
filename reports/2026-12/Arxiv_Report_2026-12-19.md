# Arxiv Daily Deep Report - 2026-12-19

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 4
---

## 1. Muguet: Precise Audio Editing - Change What You Want, Preserve the Rest

**作者**: Hao Liang, Shangyue Jia, Xu Shen, Shiyu Lou, Siyu Chen, Jingru Ma, Enze Zhao, Wenhao Li, Lijian Yang, Yike Zhu, Jingbin Hu, Huakang Chen, Xupeng Liu, Yunxiang Chen, Houdun Liu, Su Feng, Lei Xie, Liumeng Xue
**链接**: [2612.29252](https://arxiv.org/abs/2612.29252)
**分类**: Instruction-based Audio Editing | **关键词**: 音频编辑, 指令遵循, 一致性保持, DiffusionART, 强化学习, LoRA, AuK

# Muguet: Precise Audio Editing — Change What You Want, Preserve the Rest

## 核心痛点
- 指令音频编辑需要在精准遵循自然语言编辑指令的同时，保留非目标音频的内容与声学属性。
- 音频编辑具有开放式输出特性：同一指令可能存在多个有效结果，仅依赖单一参考进行评估并不充分。
- 需要同时评估“指令遵循”和“一致性保持”，且二者之间存在权衡：更积极地执行编辑可能损害未编辑内容。
- 论文面向 ICASSP 2027 Audio Editing Challenge，基于 MMAE 的细粒度 rubrics 评估体系进行优化。

## 方法创新
1. **两阶段训练框架**：先进行大规模配对数据上的监督微调 SFT，再使用细粒度 rubrics 奖励驱动强化学习，以联合优化指令遵循与非目标内容一致性。
2. **AuK 骨干模型**：采用 AuK 作为 backbone。Qwen2.5-Omni-3B 联合编码源音频与编辑指令，音频 VAE 提取声学特征，混合 rectified-flow Transformer 融合两类表示并生成编辑后的 latent，再由 VAE 解码。
3. **LoRA 监督微调**：冻结 AuK 预训练参数，仅更新 Transformer 中的 LoRA adapters，rank 为 16，alpha 为 32。保留条件 flow-matching 目标，通过线性插值构造中间状态，并以带 padding mask 的均方误差预测 velocity。
4. **大规模 SFT 数据构建**：SFT 数据集约包含 1.3M 组“输入音频—编辑指令—目标音频”三元组。任务按 speech、sound、music 三类模态及编辑操作划分，既使用 DSP 技术，也使用 teacher models 生成或编辑音频，并由 Qwen3.5-27B 根据 stem 元数据、混合参数和编辑操作生成自然语言指令；所有样本需通过质量检查。
5. **DiffusionART 强化学习**：使用 12.8k 组 MMAE 格式的“输入音频—编辑指令—rubrics”三元组。对每个输入生成 8 个候选编辑，由 Qwen3-Omni-30B-A3B-Instruct 按细粒度 rubrics 评判。候选奖励定义为 r_i = 0.55 s_IF + 0.25 s_C + 0.20 s_EM，其中 s_IF 和 s_C 分别为指令遵循与一致性通过率，s_EM 为全部 rubrics 通过的二值 indicator。DiffusionART 计算最终 latent 与奖励的协方差，并用 RMS 归一化得到共享更新方向，在缓存状态处将目标 velocity 设为 rollout velocity 加该更新方向。
6. **训练与推理设置**：两阶段均使用 16 张 NVIDIA RTX PRO 5000 GPU 和 AdamW。SFT 训练 3 个 epoch，学习率线性升至 5e-4 后线性衰减，并随机丢弃条件以支持 CFG。ART 从 SFT LoRA 的 EMA 权重初始化，完成 800 次 optimizer updates，峰值学习率 1e-5，采用 cosine decay。推理时关闭 Prompt Enhancer，使用 32-step Euler solver、sway coefficient -1、CFG scale 2。挑战提交时还基于公开 MMAE 样本及 rubrics 预选了随机种子。

## 实验结果
- **MMAE Single 开发集（1,003 个样本）**：
  - AuK base：EMR 7.58%，IFR 42.12%，CR 75.78%。
  - SFT：EMR 11.63%，IFR 42.42%，CR 91.88%。
  - ART：EMR 15.02%，IFR 51.98%，CR 86.51%。
  - 分析：SFT 显著提升一致性保持 CR，从 75.78% 提升至 91.88%；ART 进一步提升指令遵循和精确匹配率，但 CR 回落至 86.51%，显示指令遵循与一致性保持之间存在权衡。
- **挑战测试集**：
  - Baseline：EMR 7.00%，IFR 40.07%，CR 73.99%。
  - Muguet：EMR 21.13%，IFR 63.15%，CR 86.48%。
  - Muguet 的 EMR 超过 baseline 14.13 个百分点，在单模型赛道排名第二。
- **评估细节**：使用固定版本的 Qwen3-Omni-30B-A3B-Instruct 作为评估器；每个 rubric 判定三次，至少两次为 positive 才通过；所有 rubrics 均通过才计为 exact match；指令遵循和一致性按样本计算后在全数据集上平均。开发集分数为同一组生成波形在三轮评分上的平均值。

## 一句话评价
Muguet 通过大规模配对数据 SFT 与基于细粒度 rubric 奖励的 DiffusionART 强化学习，在 AuK 骨干上显著提升了指令音频编辑的精确性和非目标内容保持能力，并以 21.13% EMR 获得 ICASSP 2027 Audio Editing Challenge 单模型赛道第二名；不过 ART 阶段仍体现出指令遵循与一致性保持之间的权衡。

---

## 2. MMAX-ja: A Japanese Audio Benchmark that Localizes, Extends, and Audits Its Source Benchmarks

**作者**: Daisuke Niizumi, Yukiya Hono, Haesung Jeon, Ryo Sato, Hayato Futami, Quentin Jodelet, Yu Nakagome, Yuki Ito, Yusuke Fujita, Yui Sudo
**链接**: [2612.28201](https://arxiv.org/abs/2612.28201)
**分类**: Audio-Language Model Benchmarking | **关键词**: Japanese audio understanding, Large audio-language models, Benchmark localization, Benchmark auditing, Regional audio, MMAU

# MMAX-ja 论文总结

## 核心痛点
- 大型音频语言模型（LALM）的评估主要依赖英语全球基准（MMAU、MMAU-Pro、MMAR），对日语等区域音频理解覆盖不足。
- 简单把基准翻译成目标语言，可能退化为测试琐碎的本地知识，而不是真正的听觉感知；同时机器翻译噪声与上游基准缺陷会扭曲子类分数。
- 现有本地化/多语言音频基准并非这三个基准的忠实对应：EXAM2 只翻译 MMAU 用于测试、MMAR 仅用于训练；KMMAU 是重新编写题目而非翻译。
- 现有审计工作 ORCA 只覆盖部分 MMAU-Pro，且把选择题改为开放题，未检查选项；需要更系统、可扩展的基准审计。

## 方法创新
- 提出 MMAX-ja，一个日语音频理解基准套件，包含 MMAU-ja、MMAR-ja、MMAU-Pro-ja。
- 数据构成：共 8080 项，其中 7305 项由原基准翻译/localize，775 项为日本来源音频扩展项；使用 7980 个唯一音频文件，扩展部分使用约 1.5 小时日本来源音频。
- 两条构建轨道：
  - 翻译轨道：LLM 翻译/生成 → 人工审阅 → LLM 验证 → 人工 Judge/Fix → LLM 重生成，形成 human-in-the-loop 质量门；使用 Gemma 4 模型和人工双语术语表，12 名审阅者参与，1 名 judge 投入 80+ 小时。
  - 扩展轨道：使用 INCE-J 日本环境声、JVS-MuSiC 和 PJS 日语歌唱语料，生成 600 个环境声题和 175 个歌唱题；通过“有音频/无音频”准确率检查音频贡献，拒绝无音频可解、答案泄漏或选项结构过于简单的问题。
- 跨语言验证同时承担基准审计功能：在翻译流程中标记原题缺陷与本地知识依赖，共发现 394 个 questionable 项（5.4%）和 231 个 local-knowledge 项（3.2%）；其中 338 个 questionable 项不在 ORCA 审计集中。
- 设计原则：不测试琐碎本地知识，而是测试普遍听觉概念如何泛化到区域声音；语音题保留英文音频；MMAU-Pro 的 IF 任务用日语指令、英文作答，以沿用原指标。

## 实验结果
- 评估 5 个 LALM：Qwen2.5-Omni-7B、Qwen3-Omni-30B-A3B-Instruct、Nemotron-3-Nano-Omni-30B、Gemini 3.6 Flash、Gemini 3.1 Pro；开放题使用 gpt-oss-120b 作为 LLM judge。
- 翻译一致性：在 MMAR、MMAU、MMAU-Pro MCQ 上，JA− 与 EN 的差异 |Δ| ≤ 0.057；排除 Qwen2.5 后 ≤ 0.033。异常主要来自 Qwen2.5 对日语提示的 IF 失败（−0.184）以及 Gemini 3.1 Pro 的 Open judge 波动（+0.102）。
- 题目级跨语言一致性：Qwen3 对同一题仅一种语言答对的比例为 13.6%，接近仅重排英文选项时的 11.8%，说明翻译带来的不稳定性较小。
- 扩展项有效性：INCE-J 的 600 个环境声扩展项上，所有模型均比翻译集高约 0.12–0.15，排名变化小；去掉音频后 Qwen3 在扩展项上准确率下降 0.34，在翻译项上下降 0.23，说明扩展项确实依赖听觉理解。
- 歌唱扩展项表现与翻译集趋势不同（论文片段未完整展示）。
- 审计发现：questionable 项集中于 MMAU-Pro 的 Acoustic Trend Estimation 和 Temporal Reasoning；local-knowledge 项有 83.5% 与印度或中国文化相关，在 Socio-cultural Interpretation 中占比达 20%。
- 表 2 显示 Gemini 3.1 Pro 总体最高：MMAR 0.846、MMAU 0.818、MMAU-Pro MCQ 0.728、IF 0.989、Open 2.662；Qwen3 等模型次之。

## 一句话评价
MMAX-ja 是一个面向日语区域音频理解的严谨本地化与扩展基准，并通过跨语言验证把翻译流程转化为上游基准审计，兼顾评估有效性、区域适配与可复现性。

---

## 3. Complete audio-to-lead-sheet transcription using modular and end-to-end approaches on the new SheetSage-A2LS dataset

**作者**: Alexandre D'Hooge, Eoin Cummins, Zhongyi Huang, Benjamin Honeray Lee, Yaolong Ju
**链接**: [2612.28192](https://arxiv.org/abs/2612.28192)
**分类**: Music Information Retrieval / Automatic Music Transcription | **关键词**: Audio-to-Lead-Sheet Transcription, Music Transcription, Lyrics Transcription, Lead Sheets, Dataset, Symbol Error Rate

# 论文总结

## 核心痛点
- 现有 **Audio-to-Score (A2S)** 系统主要转写旋律与和弦，缺少歌词；**Automatic Lyrics Transcription (ALT)** 系统只转写歌词，不生成乐谱。两类研究彼此割裂，无法从音频直接得到包含旋律、和弦和歌词的完整 lead sheet。
- 缺少同时包含音频、对齐旋律/和弦与歌词的公开数据集。已有 SheetSage-A2S 只提供旋律与和弦，没有歌词；人工对齐音频、乐谱和歌词成本高，限制了数据规模。

## 任务定义
- 论文提出 **Audio-to-Lead-Sheet (A2LS) transcription**：从音频中联合转写旋律记谱、和弦和音节对齐歌词，并输出统一的完整 lead sheet。
- 输出采用 **Humdrum Kern** 格式，以多列对齐方式表示旋律、和弦与歌词；歌词列用连字符表示音节边界，用尾随下划线和后续点表示 melisma 的一对多对齐。

## 方法创新
1. **SheetSage-A2LS 数据集**：基于 SheetSage 构建可复现的数据创建管线。
   - Kern preparation：将 SheetSage 标注转换为 Kern lead sheet，并通过音频提取音高匹配解决旋律八度问题。
   - Lyrics preparation：使用 Essentia AudioSet-VGGish 做语音活动检测，过滤纯器乐片段；从 lrclib 检索歌词，并用 fast-langdetect 保留英文歌词；使用 SoulX-Singer 做歌词转写与强制对齐，再通过滑动窗口歌词匹配选择 WER 最低的片段。
   - A2LS merging：先进行音节切分（CMUdict + g2p_en fallback），再用 madmom 做节拍检测并插值音符时间戳，最后用动态规划对齐音节与音符；DP 允许最多 1 秒全局时间偏移，并按“最少已分配音符优先、最大时间重叠优先”分配音符。
   - 质量保障：基于 100 首人工验证歌曲设定排除阈值，要求最终歌词列 `(1-WER) > 90%`；验证集和测试集全部人工核查。最终保留 **5,919 个片段、37.5 小时**，其中 **1,050 个片段经人工验证**，以 CC-BY-NC-SA 4.0 发布。
2. **两种互补 A2LS 范式**：
   - **端到端方法**：扩展已有 A2S 架构，使用 MuQ 基础模型提取音频特征，再由 8 层 Transformer 解码；扩展输出词表和投影层以加入歌词 token。比较 word、character、BPE 等歌词 tokenization；旋律与和弦列使用 word-level tokenization。
   - **模块化方法**：使用预训练 A2S 模型预测旋律与和弦；使用 Qwen3-ASR-1.7B 做歌词转写，使用 wav2vec2.0 做强制对齐；最后通过 A2LS merging 将音节映射到音符。

## 实验结果
- 论文建立了完整 A2LS 的首个基准。
- 最佳模型采用**模块化管线**，取得 **19.81% total Symbol Error Rate (SER)**。
- 端到端模型可作为 A2LS 基线，但受 SheetSage-A2LS 数据规模限制存在性能上限；论文还比较了不同歌词 tokenization 策略对性能的影响。
- 数据集对比显示，SheetSage-A2LS 是同时具备 Audio、Score、Lyrics 三种模态的 A2LS 数据集。

## 一句话评价
论文首次系统定义完整 Audio-to-Lead-Sheet 转写任务，发布带歌词对齐的 SheetSage-A2LS 数据集，并比较模块化与端到端范式；模块化方法以 19.81% SER 建立首个基准，但完整 A2LS 仍受数据规模、自动对齐误差和端到端建模能力限制。

---

## 4. A Comparative Study of Geminate Duration in Arabic: Mandarin Speakers' Production Patterns

**作者**: Chih-Han Lin
**链接**: [2612.28169](https://arxiv.org/abs/2612.28169)
**分类**: Second Language Speech Production / Phonetic Acoustic Analysis | **关键词**: geminate consonants, L2 speech production, second language learning, acoustic analysis, Standard Arabic, duration ratio, Mandarin L1 transfer

## 核心痛点

- **阿拉伯语长辅音（geminate）的辨义功能**：阿拉伯语中长辅音时长通常约为短辅音的 2 倍，是区分词义的主要声学线索；但普通话是声调语言，时长不承担辨义功能，因此普通话母语者在习得阿拉伯语长短辅音对立时存在跨语言迁移困难。
- **音系结构差异**：普通话严格限制辅音丛，且任何位置都不允许长辅音；而阿拉伯语（部分方言如摩洛哥、黎凡特、海湾方言）允许长辅音出现在词首、词中、词尾所有位置。
- **长辅音对相邻元音时长的影响结论不一**：部分研究认为长辅音前的元音会缩短、长辅音后的元音会延长（Al-Tamimi et al., 2010; Aoyama, 2002; Khattab & Al-Tamimi, 2008）；另有研究认为影响可忽略（Ghalib, 1984; Hassan, 2002）。由于结论不一致，本文聚焦辅音时长的对比。
- **研究空白**：既有二语语音习得理论（CAH、CPH、PAM、SLM-r）虽指出 L1 感知偏向会阻碍 L2 语音习得，但鲜有研究系统考察普通话母语者产长辅音时长模式。

## 方法创新

- **实验设计**：采用 “fa+S/G+a+la” 框架词，仅中间辅音为短辅音（S）或长辅音（G），从而控制语境；共录制 10 个辅音，其中 3 个为真实阿拉伯语词，其余为假词。设置 “SWM (Same With Mandarin)” 列标记该短辅音是否存在于普通话，用以检验 L1 缺失音是否更难习得。
- **被试与设备**：17 名台湾政治大学阿拉伯语系本科生参与测试，最终纳入 12 名（大一至大三各 4 人，7 男 5 女）；另有 4 名约旦阿拉伯语母语者（3 男 1 女）。学生均使用 Alctron UM100 USB 麦克风（采样率 48 kHz）在安静教室录音，部分母语者使用自备设备提交 WAV。
- **切分与声学分析**：从 10 对中选 6 对分析（/b/、/m/、/k/、/ð/、/ðˤ/、/dˤ/ 及其长辅音）。使用 Praat 脚本（Boersma & Weenink, 2024）将每个词切分为 5 段并提取各段时长与总词时长；用 R 和 Python 做描述统计与作图，用 Python 的 SciPy 做 t 检验和单因素方差分析。采用 Holm (1979) 方法对 12 次比较进行多重比较校正。
- **比例分析视角**：除绝对时长外，引入“各音段占词总时长的比例”以及 G/S（长辅音/短辅音）比值，比较两组在词内时间分配上的差异。

## 实验结果

**1）G/S 时长比值（关键区分指标）**

母语者组长辅音与短辅音的时长比值 G/S 全部大于 2，部分高达 3；而二语学习者组的 G/S 比值全部低于 2。

| 辅音对 | 母语者 S 均时长 | 母语者 G 均时长 | 母语者 G/S | 学习者 S 均时长 | 学习者 G 均时长 | 学习者 G/S |
|---|---|---|---|---|---|---|
| b vs bb | 69.357 | 189.473 | 2.732 | 103.314 | 179.682 | 1.739 |
| m vs mm | 77.403 | 193.787 | 2.504 | 110.731 | 198.850 | 1.796 |
| k vs kk | 110.980 | 242.147 | 2.182 | 145.109 | 178.707 | 1.232 |
| ð vs ðð | 78.482 | 189.052 | 2.409 | 151.752 | 167.869 | 1.106 |
| ðˤ vs ðˤðˤ | 84.340 | 184.015 | 2.182 | 127.119 | 170.927 | 1.345 |
| dˤ vs dˤdˤ | 60.016 | 191.874 | 3.197 | 125.755 | 157.231 | 1.250 |

**2）箱线图分布**

- 母语者组每对辅音的短辅音与长辅音的中位时长区分清晰，四分位距不重叠（长辅音的四分位距较大，作者归因于样本量小）。
- 学习者组每对的中位时长更接近，多对出现四分位距几乎重叠，尤其是普通话中不存在的辅音：/ð/–/ðð/、/ðˤ/–/ðˤðˤ/、/dˤ/–/dˤdˤ/。
- 例外：/b/–/bb/ 虽为普通话缺失音，却是学习者组中时长对比最明显的一对。

**3）时长占比的独立样本 t 检验（Holm 校正）**

- 所有长辅音（bb、mm、kk、ðð、ðˤðˤ、dˤdˤ）的词内占比在两组间均无显著差异。
- 短辅音中 /b/（校正 p=.0047）、/m/（p=.0076）、/ð/（p=.0423）、/dˤ/（p<.0001）的占比显著不同；/k/ 与 /ðˤ/ 接近显著（校正 p=.0505）。
- 关键解释：两组长辅音的绝对时长和占比差异不大，是母语者短辅音明显更短，导致其 G/S 比值更高。

**4）其他发现**

- /f/ 音段占比：母语者组平均 16.95%，显著大于学习者组的 5.41%。
- 元音时长：母语者组长辅音前的元音（绿色）与长辅音后的元音（紫色）均缩短；学习者组仅长辅音后的元音出现缩短。
- 年级效应：对大一至大三各 4 名学习者进行单因素 ANOVA，短辅音与长辅音的占比在三个年级间均无显著差异（p > .05）。

## 一句话评价

该研究通过严格控制框架词的声学实验，揭示了普通話母语者产出阿拉伯语长辅音的核心问题在于“短辅音拖长、G/S 比值不足 2”，而非长辅音本身不足；这对阿拉伯语二语语音教学与声学建模均有明确指导价值，但样本量偏小，仅分析 6 对辅音，且部分母语者使用自备设备录音，因此结论仍有待扩大验证。

---

