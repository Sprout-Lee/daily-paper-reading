# Arxiv Daily Deep Report - 2026-12-14

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 6
---

## 1. VoiceJudge: Human-Aligned Reward Models for Multidimensional Speech Evaluation and Post-Training

**作者**: Jingbin Hu, Wenkang Hou, Jianguo Zheng, Haoyu Zhang, Qirui Zhan, Xiaming Ren, Zihang Yang, Shengming Ling, Bengu Wu, Guirong Chang, Yingying Sun, Yunxiang Chen, Houdun Liu, Su Feng, Liumeng Xue, Lei Xie
**链接**: [2612.18832](https://arxiv.org/abs/2612.18832)
**分类**: Text-to-Speech (TTS) Reward Modeling and Speech Evaluation | **关键词**: VoiceJudge, Reward Model, Speech Evaluation, Text-to-Speech, Human Preference, Multidimensional Perception, GRPO, DPO

# VoiceJudge 论文总结

## 核心痛点
- TTS 系统即使能复现目标文字和参考音色，仍可能在短语中间停顿、重音位置错误或韵律不自然，导致听感不自然甚至改变语义理解。
- 仅依赖转录错误率和说话人相似度无法捕捉这些“表达方式（delivery）”差异。
- 现有评估方法各有侧重：UTMOS 预测 MOS；EmergentTTS-Eval 测试困难语言/韵律案例；InstructTTSEval 衡量风格指令遵循；SpeechJudge 从人类偏好学习自然度判断。论文进一步追问：能否用独立奖励分别捕捉同一语音在不同感知维度上的判断，以及自然度奖励能否实际改进 TTS 生成。

## 方法创新
- 提出 VoiceJudge：一个面向中文合成语音、覆盖 9 个感知维度的 audio-only 奖励模型家族，每个模型学习一个维度特定的标量奖励。
- 数据构建：构造 90,667 个唯一音频对，所有配对在匹配文本和参考说话人条件下生成，包含系统间（cross-system）与系统内（within-system）比较；使用 6 个 TTS 系统生成候选，并以 Qwen3-ASR 转录和字符错误率过滤明显错误候选。
- 参考语音来自内部数据和 Emilia-Large，经双标注员独立审核后形成 360 条参考录音库。文本通过 DeepSeek API 按应用领域和语言子类型生成，覆盖标点停顿、无标点停顿、长复杂句切分、歧义切分、重复词节奏、绕口令、重音、音节省略/弱化、中英 code-switching 等现象。
- 9 个维度包括 5 个通用维度（自然度、可懂度、表现力、标点停顿、句内停顿）和 4 个专门维度（重音、音节省略、音节弱化、code-switching 自然度）。
- 标注采用 pair-relative 五点评分：两名受训标注员独立对同一对中的两个语音分别打分，且每个维度单独判断；最终偏好由配对内原始分差导出，并通过按标注员历史中位数中心化、计算标注员间分歧 δ 来分析一致性。标注员经过 pilot 筛选，最终保留 50 名标注员。
- 模型结构：使用冻结的中文 HuBERT 编码器加维度特定评分头，对单个语音独立打分；两个语音的分数差用于预测听者偏好。与生成式比较判断模型不同，该结构既可衡量与人类偏好的一致性，也可分析输入顺序反转时的决策稳定性。
- 后训练应用：将自然度奖励用于 DPO、拒绝采样微调，以及 Qwen3-TTS 上的 GRPO。

## 实验结果
- 在 3,256 个内部自然度比较上，VoiceJudge 与听者偏好一致率为 67.35%；跨系统准确率为 76.40%，显著高于系统内准确率 55.80%，差距为 20.60 个百分点。9 个维度上跨系统准确率均高于系统内准确率。
- 在 158 个外部自然度比较上，VoiceJudge 正确预测 94 个偏好（59.49%），高于 SpeechJudge-GRM 的 91 个；并且在所有 158 次输入顺序反转中均选择同一语音，表现出顺序稳定性。
- 情绪探针显示：在测试的快乐强度设置下，表现力模型通常偏好更强版本，而自然度模型通常偏好更温和版本，说明不同维度奖励可以产生不同判断。
- DPO 和拒绝采样实验中，最大目标增益出现在 Llasa-1B；对于基线错误率较低的模型，转录准确率和说话人相似度变化较小。
- 在 Qwen3-TTS 上进行 GRPO 后，150 条提示的配对自然度测试中，10 名听者对 GRPO checkpoint 的平均偏好为 59.2%；在困难措辞和叙事材料上偏好更强。

## 一句话评价
VoiceJudge 通过维度解耦的成对偏好奖励建模，将自然度、表现力、韵律等语音感知判断转化为可独立打分、可排序且对输入顺序稳定的奖励信号，并在多种 TTS 后训练中验证了其作为人类对齐奖励模型的有效性；但系统内区分度（55.80%）和外部准确率（59.49%）表明细粒度语音偏好判断仍具挑战。

---

## 2. Difference in Task Performance on Sparse Speech Representations

**作者**: Wenjie Peng, Chen Chen, Thomas Hain
**链接**: [2612.18817](https://arxiv.org/abs/2612.18817)
**分类**: Error | **关键词**: 

总结生成失败: Invalid \escape: line 1 column 594 (char 593)

---

## 3. Low-Complexity Multi-Channel Target Speaker Extraction on Hearables with Seamless Speaker Enrollment

**作者**: Tongtao Ling, Pengjie Shen, Shulin He, Yuxuan Ma, Yue Qiao, Fan Fan, Zhong-Qiu Wang
**链接**: [2612.18019](https://arxiv.org/abs/2612.18019)
**分类**: Audio Enhancement / Target Speaker Extraction | **关键词**: Multi-Channel Target Speaker Extraction, Seamless Speaker Enrollment, Low-Complexity Target Speaker Extraction, Frequency-Aware Speaker Embedding, Selective Hearing, Hearables

## 核心痛点
- 在多人同时说话、存在噪声和混响的环境中，耳戴设备需要实现实时选择性听觉，即提取佩戴者想听的目标说话人语音；但耳戴设备是算力和内存受限的边缘设备。
- 现有目标说话人提取（TSE）通常依赖预先录制的目标说话人注册语音来提取说话人嵌入，日常使用中不够方便，尤其当佩戴者想听当前正在说话但未提前注册的人时。
- 已有“Look Once to Hear”利用自然空间先验进行注册，但其注册网络使用非因果 TFGridNet，需要访问完整注册片段，计算和内存开销大；并且它将整个注册语音压缩为单一全局嵌入，丢失了频率相关的说话人特征。
- 离线注册还会造成注册与提取阶段分离：系统必须先收集足够注册语音、计算嵌入，之后才能条件化 TSE 网络，不适合实时交互。

## 方法创新
- 提出“无缝说话人注册”（Seamless Speaker Enrollment, SSE）范式：将自然对话中的短时交互转化为在线注册阶段，无需专用注册语音或独立离线说话人编码流程。
- 注册阶段假设目标说话人位于佩戴者正前方 ±30° 的宽泛frontal区域内，干扰说话人位于区域外；轻量级因果注册网络利用多通道空间线索增强目标语音，同时以流式、因果方式计算频率感知说话人嵌入。
- 频率感知说话人嵌入保留频率维度的说话人特征，并可随新注册帧到达在线更新；与后续 TSE 网络内部的时频张量直接对齐，而非聚合成单一全局向量。
- 注册完成后不再要求目标说话人保持frontal方向，系统可使用已获得的说话人嵌入继续跟踪和提取目标说话人，即使其移动到其他空间位置。
- 设计面向该嵌入的轻量级因果 MC-TSE 网络：从因果 TFGridNet 出发移除昂贵的自注意力模块，保留轻量循环模块，并引入频率感知说话人门控机制，用频率感知嵌入自适应调制混合表示。
- 系统参数量和计算量很低：注册网络仅 0.12 M 参数、1.05 GMACs/s；流式 TSE 网络仅 0.11 M 参数、0.94 GMACs/s。

## 实验结果
- 在真实录制的带噪混响多说话人混合数据上评估，论文摘要称取得了强性能；但当前片段未给出具体指标数值，需结合全文查看。
- 作者还开发了耳戴设备原型和基于 Web 的控制界面，用于验证 SSE 及后续 TSE 在真实带噪混响多说话人场景中的有效性。
- 原型硬件包括 Raspberry Pi 5、USB 8 麦克风阵列、USB 转 3.5mm 外置声卡和 3.5mm 耳机；麦克风阵列几何在左右耳罩中给出。

## 一句话评价
该工作将空间线索用于短时在线注册，并以频率感知流式说话人嵌入条件化超轻量因果 TSE 网络，为资源受限耳戴设备上的实时选择性听觉提供了低复杂度、无需预先注册的可行方案。

---

## 4. Algorithm-Architecture-Front-End Co-Design for Streaming Keyword Spotting and Barge-In on Non-Cacheable-Memory IoT Microcontrollers

**作者**: Yanbo Li
**链接**: [2612.18764](https://arxiv.org/abs/2612.18764)
**分类**: Keyword Spotting and Embedded Acoustic Front-End | **关键词**: streaming keyword spotting, Cortex-M33, knowledge distillation, INT8 quantization-aware training, non-cacheable PSRAM, acoustic echo cancellation, barge-in, dual-path front-end

## 核心痛点
- 在无 NPU 的 ARM Cortex-M33 IoT MCU 上，持续流式关键词唤醒（KWS）与全双工 barge-in 受跨层瓶颈制约：长上下文模型状态溢出到不可缓存外部 QSPI PSRAM（MAIR=0x44），分散访问和跨步 memmove 导致 PSRAM 流量与 RTF 飙升（例：48,964 B float32 状态、150,528 B/fr、RTF 1.124、138 次溢出）。
- 既有工作分层优化：KWS 模型假设缓存驻留和干净语音；TinyML 编译器不建模不可缓存 PSRAM 流量；串行 HPF→NS→AEC→AGC 前端把待机 KWS 与 ASR/VAD 耦合，带来 NS 衰减唤醒词、无界 AGC2 削波、跨轮增益残留等问题。
- 密封小腔体中扬声器-麦克风强耦合，频响起伏达 48.5×，线性 ERLE 仅 6.42 dB，双讲与回采使 barge-in 困难；商用 BK7258 上还出现前缀捷径、教师误报复制、状态溢出等跨层故障链。

## 方法创新
1. **算法层**：提出因果 8 帧 block-max 二值 KL 蒸馏与负类钳制（12.5→100 Hz），结合 logit 空间 softplus 完成监督和平台化解码，保证零前瞻（80 样本/5 ms 余量）；学生 ARCH127 采用 3 栈×5 层多尺度时间卷积，100 Hz、INT8 QAT，约 3.83 MMAC/s。
2. **架构层**：宽度不变的位掩码零拷贝环形缓存，避免非缓存 PSRAM 的跨步搬运；利用 ARMv8-M INT8 SIMD（__SMLAD）将 KWS 状态打包进 SRAM，权重置于 XIP Flash，在 22.74 KiB SRAM 内实现 KWS 状态零 PSRAM 流量。
3. **前端层**：状态门控双路径。Path A 为待机原始麦克风 KWS，绕过 NS 与 AGC2；Path B 为活跃对话，经 HPF+AECM4、有界 AGC2（最大 15 dB、350 ms 旁路）、Silero VAD/Barge Guard，并执行回采与 AGC2 复位；全轮次状态复位消除跨轮增益残留。
4. 论文以四类跨层不变式组织设计：因果 block-max KD/INT8 QAT/平台化解码、非缓存 ring 与 INT8 SRAM 驻留、相干性上限与双路径/AGC2 复位、三板实机与开放复现工具包。

## 实验结果
- **公共基准**：3-seed GSC v2 Official 11K 达 94.27%，领先 5.43–21.02×更重的因果基线；GSC-12 为 94.72%（仅让 0.40 pp）；0 dB 为 70.94%（让 2.33 pp）；因果 MA(7) 下每关键词 FRR@1.0 FA/h/kw 为 17.44%，10-head 0.10 FA/h/kw 时为 40.03%（raw 41.10%）；354 名真人说话人上 1.57 FA/h（p=3.11×10^-15）。
- **QEMU/架构**：位掩码环在 0.0 bit-exact float32 一致性下将 PSRAM 流量削减 10.00×/14.70×/34.03×；INT8 SIMD 指令数减少 4.13×（3.13 cycles/MAC，CPI=1.2 时 0.50 ms/20 ms），SRAM 22.74 KiB，KWS 状态 PSRAM 流量 0 B/fr。
- **实机**：三块 BK7258、两种外壳。轻载 AP 下 23 次启动、544,246 个 20 ms 包=3.024 h，溢出<1.00 次/h，RTF 0.696–0.730；重载 WebRTC+Silero AP 下 1,153 稳态/1,489 累计 20 ms 包，RTF 0.900；记录 29 次真实唤醒。Stage B QEMU 在回采+AGC2 复位后 ERLE 达 48.02 dB，解决 39.18 dB 下降并移除削波（32,768→4,433）。
- **前端声学**：OOS FIR 为 4.49/4.40 dB（未加 padding 4.03 dB），5 折 CV 为 4.81/4.70 dB，支持 6.42 dB Welch LTI 上限判断。

## 一句话评价
这是一项面向非 NPU Cortex-M33 IoT MCU 的算法-架构-前端协同设计，用可证明因果的蒸馏、非缓存 PSRAM 友好的环形缓存与 INT8 SRAM 驻留、以及状态门控双路径前端，在严格 RTF 与 SRAM 约束下同时推进流式 KWS 和 barge-in 的可实现性，工程完整性与实验闭环较强。

---

## 5. Certified Frame Pruning for CTC-Based Speech and Text Recognition

**作者**: Kang Liu, Suyan Li
**链接**: [2612.18572](https://arxiv.org/abs/2612.18572)
**分类**: Speech Recognition | **关键词**: CTC, frame pruning, edit Wasserstein-1 distance, keyword spotting, lexicon decoding, dynamic programming, greedy frame selection, total variation bound, OCR / scene text recognition, distribution certification

# Certified Frame Pruning for CTC-Based Speech and Text Recognition

## 核心痛点
- CTC 解码时，一段录音或一张文字图像产生的帧数远多于输出字符数；当解码器要在同一输入上搜索数百个关键词、或用多套词典对同一图像重复打分时，同一批帧概率会被反复读取，造成大量重复计算。
- 现有的局部剪枝规则（Blank Collapse、spike window 剪枝、符号 run 内只保留一帧、裁剪低概率符号）只能保证「greedy transcript 不变」，却无法保证分布层面的其他转录不变：删帧会让某些 transcript 概率改变，进而翻转关键词判定或词典排序。
- 论文举出的反例：三帧序列中，外侧两帧恒发 A，中间帧以 0.9 发 A、0.1 发 blank；删除中间帧后，最高概率文本不变，但 P(AA) 从 0.1 降到 0，期望长度下降 0.1。
- 实际危害可见 Figure 1（IIIT5K / 2375_1）：GWALIAB 在 50 词词典中占比超过 99.99%，但词典总质量仅 5.29×10⁻⁵；把 13 帧剪到 8 帧后，winner 反转为 BALL（91.97%），而 greedy 转录仍是 GWALIA；恢复空白概率为 97.8% 的第 13 帧后，GWALIAB 回到第一位。

## 背景
- CTC 通过先合并相邻相同符号、再删除 blank 把帧级路径映射为文本；blank 的连续段很长。
- 已知性质：CTC 相邻帧概率即可决定 collapse 后的期望符号数（前作用于 n-gram 匹配、同传、自适应时的超额发射控制），但此前没有人把它与「删除帧造成的分布偏移」严格对应起来。

## 方法创新
1. **共享路径耦合（shared-path coupling）**：先一次性抽取帧符号序列 A，再对完整路径与保留帧子路径分别做 collapse，得到 (Y, Y_S)。可证明 Y_S 恒为 Y 的子序列（选每个非 blank run 的首帧，这些帧落在原路径的不同 run 中且顺序一致）。
2. **定理 1（精确失真）**：对任意保留集 S，共享路径耦合达到编辑距离耦合的下确界，且
   `W₁^edit(P, P_S) = E[|Y|] − E[|Y_S|]`，
   即**编辑 Wasserstein-1 距离恰等于期望转录长度的减少量**；由于每个编辑最多缩短 1 个符号，任何耦合的期望代价都至少是期望长度差，故该耦合最优（Appendix A.1 给出形式化证明）。
3. **推论 1（事件概率变化界）**：对任意转录事件 E（如关键词出现），`TV(P, P_S) ≤ W₁^edit(P, P_S)`，因此概率偏移被失真直接约束。
4. **帧贡献公式**：r(i, j) = Σ_{a∈A} p_j(a)(1 − p_i(a))，表示相邻保留位置 i、j 间 j 帧贡献一个符号的概率；引入 0 与 T+1 处的虚拟 blank 帧，r(0,j)=1−p_j(⊥)，r(i,T+1)=0。由此 d(S) = Σ_{t=1}^T r(t−1,t) − Σ_{h=1}^m r(s_{h−1}, s_h)，只需累加相邻项，无需枚举文本。
5. **删除增益**：删去被保留帧 j（邻居 i、k）时 Δ_j = r(i,j)+r(j,k)−r(i,k) ≥ 0。
6. **跳跃代价（jump cost）与最短路视角**：c(i,j) = Σ_{t=i+1}^j r(t−1,t) − r(i,j) ≥ 0；则 d(S) = Σ_{h=1}^{m+1} c(s_{h−1}, s_h)，帧选择等价于从 0 到 T+1、以中间节点为保留帧的递增路径，路径代价即失真。
7. **预算化帧选择**：min_S |S| s.t. d(S) ≤ ε。用动态规划 D_q(j)（保留 q 帧时的最小失真）求最优最小帧数；同时给出快速贪心算法，并且贪心解的**真实失真可精确计算**（非近似上界）。
8. **下游决策认证**：给出关键词判定与 top-1 词典词与全帧解码一致的充分条件，并给出在词典上归一化后全变差距离的界；据此形成三级策略——用压缩结果、回退（selective fallback）到全帧、或在压缩时已知词典的情况下恢复个别帧（frame restoration）。

## 实验结果（片段所给）
- 在语音与场景文字（scene text / OCR）多个基准上，贪心选择总体上**删除超过一半的帧**，且保留帧数**接近 DP 最优解**。
- 配合 selective fallback 或 frame restoration 后，**所有被评估的关键词判定与词典判定都与全帧解码完全一致**（即零决策翻转）。
- 案例：IIIT5K / 2375_1，13→8 帧导致 lexicon winner 由 GWALIAB 变为 BALL；恢复 1 帧（97.8% blank）即可纠正，验证「认证+按需恢复」的有效性。
- 论文正文后半（DP 细节、实验表格、超参、基线对比）在本片段中被截断。

## 一句话评价
该工作把「CTC 删帧」从启发式压缩升级为**可证明、可认证、可预算控制**的分布失真问题：一条 elegant 的恒等式（编辑 Wasserstein-1 = 期望长度下降）同时催生了精确 DP、可精确计价的贪心算法，以及不翻转下游关键词/词典决策的充分条件与回退/恢复机制，兼具理论干净性与工程可直接落地的价值。

---

## 6. OmniMemory: Towards Unified Omnimodal Memory for Long-Horizon Interactive Assistants

**作者**: Donghua Cai, Yunfei Chu, Yongheng Deng, Ruixun Liu, Yuxuan Wang, Hongcheng Liu, Jin Xu, Ju Ren
**链接**: [2612.17453](https://arxiv.org/abs/2612.17453)
**分类**: Multimodal Memory / Long-Horizon Video Understanding | **关键词**: Omnimodal Memory, Long-Horizon Video Understanding, Audiovisual Memory, Training-Free Framework, Memory Consolidation, Query-Aware Routing, Paralinguistic Attributes, Non-Speech Audio

### 一句话评价
OmniMemory 是一个免训练的统一全模态记忆框架，核心价值在于将长时程交互中的视听经验构造成渐进、可修订、可回溯原始证据的记忆体系，尤其补足了说话人关联、副语言线索、环境声和音乐等非文本听觉信息。

### 核心痛点
- 长时程交互助手需要在有限上下文窗外持续推理，记忆必须支持不断累积的视听经验。
- 现有记忆方法偏向视觉观察和语音转写，低估了更丰富的听觉线索，如说话人身份、语气、笑声、背景声和音乐。
- 跨片段上下文碎片化、早期解释错误持续存在、文本化过程中的感知信息损失，都会降低记忆可靠性。
- 记忆不应是静态档案，而应是可随新证据修订、必要时应能回到原始视听证据的动态表示。

### 方法创新
- 提出 OmniMemory：一个免训练框架，使用统一全模态模型构建持续演化的视听记忆。
- 设计三类互补记忆：
  - Episodic Memory：保留详细视听经验，显式记录视觉事件、实体引用、与话语对齐的副语言属性、环境声和音乐。
  - Core Memory：将跨片段可复用知识进行巩固。
  - Native Memory：保留原始视听片段，在文本记忆不足时提供感知证据。
- 三项关键机制：
  - Progressive Memory Construction：在连续片段间传播场景和实体上下文，逐步累积连贯记忆。
  - Retrospective Consolidation & Auditing：利用后续证据修订早期身份分配、转写或事件解释，并更新受影响记录。
  - Query-Aware Memory Routing：根据查询动态路由到巩固知识、详细情景记忆或原始视听片段，平衡准确率与感知成本。
- 贡献在于将长时程全模态记忆形式化为渐进、可修订、证据锚定的构建问题，并显式保留话语之外的听觉证据。

### 实验结果
- 在 M3-Bench-Robot、M3-Bench-Web 和 VideoOdyssey-AV 三个基准上评估。
- 对比 agentic、检索增强和基于记忆的方法，并以全视频基础模型作为有限输入参考。
- 论文报告在被评估系统中取得最高总体准确率，并在 Sound 和 Music 问题上相较记忆基线有显著提升。
- 消融实验表明听觉字段、回顾性审计和互补记忆来源均有收益；效率分析显示准确率、构建开销与查询成本之间具有较好的权衡。
- 片段未给出具体数值结果，实际数值需以论文全文表格为准。

### 局限与备注
- 当前片段未展开局限性与失败案例分析；方法依赖统一全模态模型进行记忆构建与审计，实际部署成本和模型能力边界仍需结合全文评估。

---

