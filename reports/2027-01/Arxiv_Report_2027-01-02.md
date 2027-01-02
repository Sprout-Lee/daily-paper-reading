# Arxiv Daily Deep Report - 2027-01-02

**来源**: https://arxiv.org/list/eess.AS/recent
**篇数**: 5
---

## 1. Interaction Models: Foundations, Advances, and Opportunities

**作者**: Chengbin Liang, Borui Kang, Jianan Shi, Yukun Cui, Yueran Zhong, Chunxun Zhang, Qizhen Wang, Hangjie Yuan, Zixiang Zhao, Qi Zhu, Zhijin Qin, Tao Feng, Minlie Huang
**链接**: [2612.51085](https://arxiv.org/abs/2612.51085)
**分类**: Full-Duplex Speech Interaction (Real-Time Interaction Models Survey) | **关键词**: full-duplex interaction, real-time interaction models, turn-taking, audiovisual generation, agentic interaction, speech-language models, proactive interaction

## 一句话评价
这是一篇以**全双工交互（Full-Duplex Interaction）**为统一视角的实时交互模型综述，系统梳理了语音、音视频感知/生成、Agentic 交互四条研究脉络的架构、表征、数据与训练范式，并统一回答核心问题：**新信息应在何时、以何种方式影响模型的言与行**。

## 核心痛点
1. **传统范式受限于严格轮次（strict turn taking）**：即使 LLM 将响应延迟大幅降低，仍无法在“说话中”持续接收并响应新信息，与人类“边说边听、随时调整”的自然交互存在本质差距。
2. **研究碎片化**：语音全双工、多模态音视频交互、Agentic 任务交互三个方向各自发展，缺少统一框架说明它们如何相互支撑与递进。
3. **实时交互的目标被误读为“降延迟”**：论文强调真正目标应是让 **incoming information 在交互展开过程中持续塑造交互行为**（何时回应、说什么、何时让出话轮）。
4. **跨模态时序对齐困难**：音视频线索到达时间不同，需在语言内容、语音韵律与非语言行为（表情、目光、手势）间保持时间与语义一致性。
5. **主动性（Proactive）与任务连续性不足**：如 LiveAV-Bench 显示 Gemini Live Duplex 1 在用户说话时对视觉事件的及时/准确告警能力下降；且用户打断语音回复不等于应终止底层任务，系统需判断最新指令如何影响正在执行的动作。
6. **评测协议难以刻画真实交互的时序动态**：现有数据集与 benchmark 对“边听边说”“重叠语音”“中途改指令”等行为的覆盖有限。

## 方法创新与统一框架
### 1. 四个交互维度的分类体系（Figure 1）
- **(a) 交互范式**：Turn-based 与 Full-duplex 的对比，全双工允许在简短确认（“Mm-hm.”）或打断（“Wait!”）时发生语音重叠（overlap）。
- **(b) 交互模态**：Speech 与 Audiovisual 两档，引入视觉理解与视觉表达。
- **(c) 交互主动性**：Reactive 与 Proactive 两档；环境变化可触发模型先开口（如航班取消提示）。
- **(d) 交互能力**：Conversation 与 Task execution 两档；用户可用语音在执行中重定向任务（“No, book Friday’s flight.”）。

### 2. 模型演进的四象限（Figure 2）
按“输入/输出是否含视频”划分四种配置，并标注是否直接调用工具或委派任务：
- **Speech Interaction Models**：语音输入到语音输出。话轮控制可由**独立控制模块**（FireRedChat 的显式 controller 检测目标用户语音、暂停播放、用 end-of-turn detector 决策）或**统一模型学习**（Moshi 并行建模双方音频流，把 turn-taking 学进语音生成过程）实现。
- **Audiovisual Perception**：音视频输入到语音输出。视觉有两类作用，一是**消歧指代对象**，包括当前视野中的对象和此前视频片段中出现过的对象；二是**指导话轮切换**（如 GPT-Live-1.2 边说边看边听）。
- **Audiovisual Generation**：同步语音和视频生成。包括由助手语音驱动 avatar 面部动作，也包括语音和视频联合生成（Duo）。视觉反馈可超出 avatar 本身；在 Duo 这类交互式世界模型中，共享虚拟场景会随用户动作与指令演进。被用户打断时，avatar 可停止说话并停止唇动，但仍通过表情或手势确认。
- **Agentic Interaction**：对话与任务执行并行协调。前端可直接调用工具，也可委派给后端 agent 规划执行（如 Skydive 结合 computer use，在点击与打字的同时持续监听用户并监控屏幕）。

### 3. 语音对话的三类架构（Figure 4）
- **级联（Cascade）**：ASR 提供转写文本再交给 LLM，最后由 TTS 输出。
- **半级联（Semi-cascade）**：adapter 将语音编码器输出映射到 LLM 输入空间，可**保留转写文本会丢失的停顿与语调**；FireRedChat 的半级联变体还会用用户语音引导合成。
- 架构决定**用户反馈从何处进入系统**；语音表征决定**保留哪些副语言线索**。

### 4. 综述覆盖的系统性维度
对每一方向均按 **架构 → 表征 → 数据构造策略 → 训练范式 → 数据集/评测基准** 五层展开，最后归纳开放挑战与未来方向（更自然、更主动的实时交互与持续的人机协作）。

## 关键来源与代表性系统
- **业界里程碑**：OpenAI GPT-Live-1、TML（Thinking Machines Lab）提出的 Interaction Models（视交互性为与智能同步扩展的**内在模型能力**）、Gemini Live Duplex 1（统一流式框架，连续音视频输入 + 语音输出）。
- **代表性模型谱系**：Moshi、SpeechGPT、SyncLLM、OmniFlatten、GLM-4-Voice、Freeze-Omni、Mini-Omni2、VITA-1.5、Kimi-Audio、LLaMA-Omni 2、SALMONN-omni/duo、GPT-Realtime 系列、Step-Audio 2、FireRedChat、Qwen2.5/3-Omni、Gemini 2.5/3.1 Flash Live、PersonaPlex、MoshiRAG、Duo v1、Skydive、Moshi-Face、Wan-Streamer 等。
- **时间线证据**：视频作为**输入**首次出现于 2024 年，作为**输出**出现于 2026 年；到 2026 年下半年，四种输入输出配置均有模型覆盖。

## 实验结果（本片段为综述，无原创实验）
- 引用 **LiveAV-Bench** 评测结论：Gemini Live Duplex 1 在**用户正在说话**时，对视觉事件给出及时准确告警的概率更低，说明**连续感知、主动决策与全双工话轮管理三者强耦合**。
- 综述性的评测分析指出现有 benchmark 难以充分捕捉真实交互的时间动态（重叠语音、打断、任务中重定向等）。

## 开放挑战与未来方向
1. 何时、如何判定“新信息应当影响当前输出”，避免过度触发与漏触发。
2. 机制设计：全双工下的显式控制模块与端到端学习话轮管理之间的取舍与融合。
3. 主动交互的触发机制（环境显著事件、对话状态、任务状态变化）与误报控制。
4. 打断后的语义继承：如何将最新用户指令映射到正在进行的任务/工具调用。
5. 跨模态时序同步与语义一致（语言内容、韵律、表情、目光、手势）。
6. 构建真正体现时间动态的数据集、数据构造策略与评测协议。
7. 面向持续人机协作的长时程任务执行与计划动态更新。

## 备注
原文以 2026 年 12 月 arXiv 版本呈现，包含大量 2026 年发布的模型条目；本摘要严格按给定片段内容提取，未做外部补充。

---

## 2. How Much of the Teacher Survives? Student Capacity and Transfer Data in Distilling Anti-Spoofing Capability from XLS-R

**作者**: Jaskirat Sudan, Surya Subramani, Hafiz Malik
**链接**: [2612.49651](https://arxiv.org/abs/2612.49651)
**分类**: Audio Anti-Spoofing / Speech Representation Distillation | **关键词**: XLS-R, knowledge distillation, anti-spoofing, audio deepfake detection, student capacity, transfer data, representation distillation

# 论文总结：How Much of the Teacher Survives? Student Capacity and Transfer Data in Distilling Anti-Spoofing Capability from XLS-R

## 核心痛点
- 大型自监督语音模型（如 XLS-R 1B）虽然从未用伪造语音训练，却能通过通用语音表示获得较强的音频深度伪造检测/anti-spoofing 能力，但其参数量大、部署成本高。
- 关键未知问题是：这种 anti-spoofing 能力有多少可以被蒸馏到明显更小的学生模型中。
- 现有语音表示蒸馏工作多在 SUPERB 等通用语音基准上评估，缺少对 spoofing 检测能力的系统分析；而任务特定的 anti-spoofing 蒸馏通常依赖伪造标签或伪造音频，无法回答通用冻结基础模型的能力继承问题。
- 学生容量与迁移数据量之间存在混淆：增加迁移语音通常也会增加教师监督样本和优化更新次数，因此难以判断提升来自更多独特语音，还是来自更多训练暴露。

## 方法创新
- 提出一个受控的表示知识蒸馏研究框架 RepKD：使用冻结的 XLS-R 1B 教师（48 层 Transformer，隐藏维度 1280）监督一组 XLS-R 风格学生。
- 学生容量覆盖约 25M 到 315M 参数，共五个受控配置：Tiny 25.49M、Medium 47.21M、Large 94.38M、Intermediate 184.72M、Very Large 315.44M。所有学生共享卷积特征编码器和 XLS-R 风格结构，仅缩放深度、隐藏维度、FFN 维度和注意力头数。
- 蒸馏采用中间层表示匹配：主实验使用 K=4，将学生层匹配到教师层 12、24、36、48；通过训练专用的线性投影将学生表示映射到教师宽度，计算 MSE 损失，投影头训练后丢弃。
- 迁移语音来自 Emilia 英文部分，构建五个嵌套池：50、100、250、500、978 crop-hours；所有容量–数据配置均固定接收 5000 crop-hours 的教师监督音频，从而在固定监督预算下单独变化独特迁移语音量。
- 评估时冻结编码器，统一使用最后一层的均值和标准差池化，并在 ASVspoof 2019 LA 标注数据上训练同一个浅层线性探针，再在五个 anti-spoofing 基准上测量 EER；探针作为固定测量工具，用于比较表示差异。
- 研究定位是受控实证分析，不提出新的蒸馏损失或任务特定 SOTA 检测器。

## 实验结果
- 学生容量是主导因素：在固定教师监督预算下，47M 到 315M 参数之间，学生相对教师的平均 EER 差距从 4.6 个百分点缩小到 2.1 个百分点。
- 独特迁移语音是次要因素：将独特语音量增加约二十倍，平均 EER 差距最多只改变 1.2 个百分点，不能弥补容量不足。
- 剩余差距具有基准依赖性：最大学生在 ASVspoof 2019 LA 上距教师约 0.5 个百分点，在 In-the-Wild 上达到与教师相当，但在 ASVspoof 2021 DF 和 ASVspoof 5 上仍落后 3 到 6 个百分点。
- 论文指出，在这两个基准上，最大学生对伪造音频的表示与教师最不忠实，说明残余差距集中在特定攻击/条件相关的表示保真度上。
- 所有五个学生的最佳模型已公开在 Hugging Face。

## 一句话评价
这是一项控制变量清晰、可复现性较强的实证研究，表明在固定教师监督预算下，学生容量比独特迁移语音量更能决定 anti-spoofing 能力的保留程度，但其定位是分析性研究而非新蒸馏方法或新 SOTA 检测器。

---

## 3. sori-metrics: dependency-free Rust implementations of the 2f model, ViSQOL v3 (audio mode) and Total NMR for objective music quality assessment

**作者**: Heejin Park
**链接**: [2612.50561](https://arxiv.org/abs/2612.50561)
**分类**: Audio Quality Assessment (Objective Audio Quality Metrics) | **关键词**: Objective Audio Quality Assessment, 2f model, ViSQOL v3, ITU-R BS.1387 PEAQ, Total NMR, Rust implementation, WebAssembly, Audio Codec Evaluation, MUSHRA / MOS-LQO, BSS Eval v4, SI-SDR

# sori-metrics：零依赖 Rust 实现的 2f 模型、ViSQOL v3（audio 模式）与 Total NMR 客观音乐质量评估

**作者**：Heejin Park（独立研究者 / 首尔科学技术大学讲师，韩国）｜arXiv:2612.50561v1 [cs.SD]，2026-12-30

## 一、核心痛点

1. **客观指标位于编解码器开发流程中**：编解码器每做一次改动，就要在整个测试集上评分；而两个设置之间“零点几 MUSHRA/MOS 点”的成对差异，往往决定该设置是否保留。因此实现必须**忠实于公开方法**。
2. **现有参考实现是独立的 Python/C++ 程序**，难以嵌入编解码器自身的工具链，更无法在浏览器（WebAssembly）中运行。浏览器是编解码器在用户机器上挑选候选码率的场景之一。
3. **Rust 生态空白**：截至 2026 年 12 月，crates.io 上没有 PEAQ 耳模型或 2f 模型的 Rust 实现；找到的唯一 ViSQOL Rust 移植在音乐上与 visqol-python 相差最高 **1.4 MOS**。
4. **公开文本留有细节空白**：帧起始边界、3×3 相似度窗的边缘处理、谱图静音下界、patch 网格等均未写明；不同解释会带来显著偏差，例如零填充会改变最低和最高频带，并在 48 对样本上让 MOS 漂移最高 0.30。

## 二、方法创新

### 1. 库的功能范围（全部 safe Rust、零依赖、无 unsafe）

- **peaq**：ITU-R BS.1387 Annex 2（Basic Version）FFT 耳模型，计算到 2f 所需的 MOV（AvgModDiff1、ADB）与 Total NMR。
- **twof**：用已发表回归把 AvgModDiff1 和 ADB 映射为 MUSHRA 估计（Kastner & Herre 的 2f 模型）。
- **visqol**：ViSQOL v3 audio 模式——互相关全局对齐、电平匹配、32 频带 gammatone 谱图（80 ms 帧 / 20 ms 跳）、0.6 s patch 的 NSIM 比较、已发表 SVR 模型（按 Apache-2.0 原样作为数据打包）。
- **separation**：BSS Eval v4（image criteria，含空间失真项）与 SI-SDR；互相关用块 FFT，滤波拟合的块 Toeplitz 正规方程（四路立体声源为 4096 个未知数）用 packed Cholesky 直接求解。
- 自带小型 radix-2 FFT；运算顺序固定，同平台**逐位一致**，native x86-64 与 WebAssembly 结果约 15 位有效数字一致。

### 2. “以输出定义保真度”的验证方法论

- 所有文本未定项**只通过与参考工具的输出比对来确定，从不阅读其源码**，并在代码中标注。
- 参考输出连同 ViSQOL 的**各阶段中间值**（频带中心频率、逐带相似度、patch 位置）一起打包为测试数据，实现**逐阶段单元测试**。
- 唯一例外是 visqol-rs：在作为依赖评估时读过其部分代码（本实现开始之前）；本 crate 中没有任何取值或选择依赖它。
- 通过输出比对揭示的行为示例：3×3 窗边缘必须复制边缘值；BSS Eval v4 每个窗口只用 track 级滤波器过滤该窗口的参考段（零填充），并且**任一参考源静音的窗口对全部源都记为未评分**。

### 3. 内存与复用设计

- **输入永不整体驻留**：两个耳模型都是因果的帧级滤波器，通过 `Source` trait 以 **10 s 分片**读取；slice API 原地读取调用方的交织缓冲区，不做去交织或 f64 拷贝。唯一与长度相关的缓冲是 ViSQOL 全局对齐变换（3.5 分钟约 32 MiB），原地无表计算。
- **一次参考、多次候选**：`Reference` 对象只对原始信号分析一次，供多个待测信号复用；一次性函数走同一代码路径，结果完全相同。
- 提供 per-block / per-window 输出，用于定位曲目中编码误差最严重的局部位置。

### 4. 验证语料与配置

23 段公开音乐片段（10–15 s）：ODAQ（10 段，48 kHz）、vocadito（4 段清唱，44.1 kHz）、OpenGameArt（9 段）。所有原始信号重采样到 48 kHz，编码文件解码到 48 kHz，按互相关峰值延迟对齐并裁剪到原始长度，不做增益匹配，裁剪到 ±1，存为 float WAV。2f 与 Total NMR 使用双声道；ViSQOL 对均值（单声道）评分（与 visqol-python 的 mode="audio"、search window 60 一致）。编解码器覆盖 sori-mp3、LAME 3.100、ffmpeg 6.1.1 原生 AAC（含关闭 PNS/IS 变体）、libopus 1.4。

## 三、实验结果

### 与参考工具的一致性（最终得分的绝对差）

| 指标 | 参考 | 对数 | 中位 \|Δ\| | 最大 \|Δ\| | Pearson |
|---|---|---|---|---|---|
| 2f（MUSHRA 0–100） | seabass-2f 0.1.0 | 92 | 0.011 | 0.531 | 0.999994 |
| 2f（全编解码器） | seabass-2f（3 位小数） | 368 | 0.007 | 0.506 | – |
| ViSQOL（MOS 1–5） | visqol-python 3.8.0 | 368 | 0.0054 | 0.053 | 0.99983 |
| 同上 | Google C++ | 184 | 0.0054 | 0.053 | 0.99986 |
| visqol-python | Google C++ | 184 | 0.0000 | 0.0048 | 0.9999997 |
| visqol-rs 0.4.1 | visqol-python 3.8.0 | 368 | 0.094 | **1.418** | 0.883 |
| 2f（由 GstPEAQ MOV 计算） | GstPEAQ 0.6.1 | 152 | 0.003 | 1.80 | 0.99990 |
| Total NMR（dB） | GstPEAQ 0.6.1 | 152 | 0.0033 | 0.014 | 0.9999998 |
| Total NMR（自有解码） | 自写 Python | 322 | – | 1.8×10⁻¹⁴ | – |
| BSS Eval v4 SDR（track） | museval 0.4.1 | 60 | 1.0×10⁻¹³ | 2.7×10⁻¹³ | – |
| BSS Eval v4（全窗） | museval 0.4.1 | 432 | – | 2.9×10⁻⁹ | – |
| SI-SDR（dB） | pb_bss_eval 0.0.2 | 120 | – | 2.7×10⁻⁸ | – |

### 2f 细节
- 92 对 MP3 上，MOV 的中位相对误差：ADB **0.043%**、AvgModDiff1 **0.081%**。
- 368 对（MP3/AAC/Opus）最大差分别为 0.51 / 0.25 / 0.10 MUSHRA 点。
- 编解码器设置成对比较（128 kbit/s）：参考侧 MUSHRA 差 +0.96 [+0.17, +1.75]，本实现 +0.95 [+0.16, +1.73]（23 段上的 95% 置信区间），结论一致。

### ViSQOL 细节
- 七组成对编解码器比较（MP3 编码器 vs LAME 64/96/128、MP3 vs Opus/AAC、AAC 关闭 PNS/IS、Opus VBR vs CBR 等）**与本实现得到相同结论**，差异 ∼0.003 MOS 量级。
- 相对 Google 官方 C++ 程序平均约低 0.005 MOS，最大 0.053。

### 效率
- 内存：3.5 分钟立体声对一个 **18 MiB（2f）/ 53 MiB（ViSQOL）**。
- 速度（单核）：3 分钟一对 **2.7 s（2f）/ 7.9 s（ViSQOL）**。
- 可编译为 WebAssembly，便于在浏览器端编解码器内直接评分。

### 局限
- 仅实现音乐（audio）模式；**未实现 ViSQOL 语音模式，指标也未在语音上验证**。
- 作者自己指出 Total NMR 的自写 Python 对照并非独立参考。

## 四、一句话评价

这是一篇以**工程保真度**为核心贡献的论文：它给出首个零依赖、无 unsafe、可分片流式、可编译到 WebAssembly 的 Rust 实现，同时覆盖 2f / ViSQOL v3 audio / Total NMR（并附带 BSS Eval v4 与 SI-SDR）；它用“只比对输出、不读源码”的逐阶段方法，把与各官方/参考工具的一致性压到 0.003–0.011 的中位绝对误差量级，明显优于现有 visqol-rs（最大偏差 1.418 MOS），并且以 18/53 MiB 内存和数秒级单核耗时证明其可直接嵌入编解码器迭代循环。


---

## 4. A 60.6 mW 0.386 mm^2 Automatic Speech Recognition Accelerator with K/V Local Token Merging and Phase-Aware Scheduling

**作者**: Tseng-Jen Li, Tian-Sheuan Chang
**链接**: [2612.50550](https://arxiv.org/abs/2612.50550)
**分类**: Speech Recognition | **关键词**: Automatic Speech Recognition, Token Merging, Transformer Accelerator, Phase-Aware Scheduling, Hardware-Software Co-Design, Low-Power Edge Inference

# 论文总结：A 60.6 mW 0.386 mm² Automatic Speech Recognition Accelerator with K/V Local Token Merging and Phase-Aware Scheduling

## 核心痛点
- Transformer 类 ASR 模型（如 Whisper）在多 head attention（MHA）和 FFN 中需要大量矩阵乘法计算与数据搬运，边缘设备上的推理延迟和能耗不仅受 MAC 影响，还受外部存储访问（EMA）、片上 SRAM 访问和中间激活传输限制。
- 现有输入无关压缩方法（结构化剪枝、量化、低秩近似、知识蒸馏）通常带来精度下降，并需要微调恢复性能。
- 现有 token merging 方法存在不足：A-ToMe 的二合一合并会强制合并不相似 token，导致特征漂移；FastAST 的全局匹配带来较大的相似度计算和数据访问开销。
- 硬件方面，已有 Transformer ASR 加速器虽能提高能效，但仍消耗较大面积和功耗，低功耗场景仍有优化空间。
- 论文指出 Whisper decoder 每生成一个 token 只使用一次权重，算术强度约 2.3 MAC/byte，受限于访存；encoder 对 1500 个 token 复用权重，算术强度约 2.5×10³ MAC/byte，因此本文聚焦 encoder。

## 方法创新
1. **KV-LTM（K/V Local Token Merging）**
   - 只在 MHA 的 K 和 V 投影输入上应用局部 token merging，保留 Q 的完整分辨率。
   - 采用 16-token 局部窗口，基于语音 token 相似度随距离衰减并在 d=9 后饱和的观察，16 为硬件友好的 2 的幂窗口。
   - 采用 50% 合并比例。KV-LTM 在 MHA 中减少 43.6% 的 MAC 运算，同时避免压缩对精度敏感的 Q 信息。
   - 由于 Q 保持全分辨率，Q 与合并后的 K/V 计算 attention 后天然保持全分辨率，因此不需要 unmerge 步骤，实现零开销 MHA 分辨率恢复。
   - 对 FFN 输入也应用 LTM；encoder 输出仍恢复为 1500 个 token，decoder 不变。

2. **精度与计算量权衡**
   - 在 LibriSpeech test-clean 上，量化基线 WER 为 4.31%；KV-LTM 为 4.34%（+0.03），Q-LTM 为 4.59%（+0.28），QKV-LTM 为 5.26%（+0.94）。
   - Q-LTM 和 QKV-LTM 分别减少 43.6% 和 68.6% MHA 计算，但精度损失更大；KV-LTM 以 43.6% 计算减少实现最低精度损失。
   - KV-LTM 使 K/V 合并后的总运算量与 Q 投影运算量达到约 1:1，便于双引擎并行平衡。

3. **Phase-Aware Scheduling（PAS，相位感知调度）**
   - 采用双矩阵乘法引擎（dual Matrix-Multiplication Engines, MEs）。
   - 在 KV-LTM 阶段两个引擎并行执行；在 self-attention 和 FFN 阶段以流水线方式执行。
   - 支持引擎间中间数据转发，避免通过外部存储搬运中间数据，从而提高硬件利用率并减少数据移动。

4. **空间数据复用与低缓冲设计**
   - 在每个 ME 内，多个计算块共享权重，实现空间数据复用，降低模型权重的大量数据搬运。
   - 采用 tile-based outer-product dataflow，每个计算块的活跃部分和缓冲降至 512 B；16 个计算块合计仅 8 KB。

5. **实现结果**
   - 16-nm 工艺，1 GHz 时钟，核心面积 0.386 mm²，功耗 60.6 mW。
   - 系统级包含外部 DRAM 访问时，对于 30 s 音频窗口达到 44.7 µs/token 和 5.87 µJ/token。
   - 与软件 Whisper-Base 模型相比性能损失可忽略；核心级能效和面积效率优于已有工作。

## 实验结果
- 30 s 音频输入的 Whisper-Base encoder 总 MAC：55.96 GMAC 降至 30.41 GMAC，减少约 1.84×。
- 各模块 MAC 变化：Q/K/V 投影 7.08→4.72 GMAC（1.5×）；QKᵀ、PV 27.65→13.82 GMAC（2.0×）；O 投影 2.36 GMAC 不变；FFN 18.87→9.44 GMAC（2.0×）；相似度计算仅 0.07 GMAC，占 0.2%。
- WER 对比：量化基线 4.31%，KV-LTM 4.34%（+0.03）；全精度基线为 4.28%。
- 硬件指标：60.6 mW、0.386 mm²、1 GHz、44.7 µs/token、5.87 µJ/token（30 s 音频窗口、系统级含 DRAM）。
- 论文声称核心级能效与面积效率优于已有工作，并面向资源受限边缘设备实现高效 ASR。

## 一句话评价
该论文通过 KV-LTM 以极低精度损失降低 MHA 计算并免除 unmerge，再结合相位感知双引擎调度、权重空间复用和低缓冲数据流，实现了面向边缘低功耗 Whisper-Base ASR 的高能效、高面积效率算法-架构协同设计。

---

## 5. Robust Streaming ASR with Decoupled Separation and Recognition

**作者**: Yufeng Yang, Cheng Yu, Vahid Ahmadi Kalkhorani, DeLiang Wang
**链接**: [2612.49410](https://arxiv.org/abs/2612.49410)
**分类**: Speech Recognition | **关键词**: Robust Streaming ASR, Speech Separation, Multi-condition Training, FastMambaformer, CHiME-4, LibriCSS

## 核心痛点
- 真实场景流式 ASR 受背景噪声、房间混响和干扰说话人影响；流式模型因未来上下文受限，噪声下失败模式与离线模型不同，且缺少流式鲁棒 ASR 基准。
- 主流多条件训练 MCT 需要大规模多条件数据，并在干净语音上性能退化。
- 分离前端与 ASR 后端存在失配：分离语音偏离 ASR 训练数据；若后端只用干净语音训练，需要强在线分离前端弥补。

## 方法创新
- 提出解耦框架：在线语音分离前端与仅在干净语音上训练的流式 ASR 后端分别训练，模块可替换，避免任务特定重训练和 MCT。
- 前端：DPDFNet（在线，基于 DeepFilterNet2 与 dual-path 块，3.54M 预训练 dpdfnet8）与 TF-CrossNet（复谱映射，预测 STFT 实虚部；通过因果注意力掩码和因果卷积改为零 lookahead 的 oTF-CrossNet；离线全上下文 TF-CrossNet 作对照；7.95M）。
- 后端：FastMambaformer，在 FastConformer 编码器中将卷积模块替换为 Mamba 选择性状态空间模型，保留多头注意力，提升长序列建模；RNN-T 解码器，130M，训练多 lookahead、推理零 lookahead。
- 预训练后端：NeMo 流式 FastConformer、SimulStreaming（基于 Whisper large-v3 的流式变体）。
- 评测：LibriSpeech 训练（清洁与按 SNR 混合噪声），CHiME-4 和 LibriCSS 跨语料测试；CHiME-4 用 1-ch 模拟/真实数据；LibriCSS 取第一通道、utterance-wise，0S/0L 及 10%-40% 重叠。

## 实验结果
- LibriSpeech 测试集不同 SNR（-5/-2/0/2/5/10 dB）平均 WER：无前端 Clean-trained 76.8%，Noisy-trained MCT 36.9%，NeMo Pre-trained 50.9%，SimulStreaming 45.8%。
- 解耦 + Clean-trained：DPDFNet 48.5%，oTF-CrossNet 36.1%，TF-CrossNet 离线 29.3%。
- 解耦 + NeMo Pre-trained：DPDFNet 41.0%，oTF-CrossNet 30.9%，TF-CrossNet 离线 25.4%，为表中最佳；在线 oTF-CrossNet 已优于 MCT 基线 36.9%。
- 解耦 + SimulStreaming：DPDFNet 44.5%，oTF-CrossNet 33.5%，TF-CrossNet 离线 26.6%。
- 结论：强在线 SS 前端与干净训练 ASR 后端在流式条件下可优于 MCT 基线；框架架构无关，可接入不同前端/后端和预训练大模型，避免任务特定重训练和 MCT。片段未包含 CHiME-4/LibriCSS 具体数值结果。

## 一句话评价
提出模块化解耦的鲁棒流式 ASR 方案，用强在线语音分离前端配干净训练流式后端，在 LibriSpeech 噪声测试上优于 MCT 基线并展现架构无关性，但依赖强前端且离线 TF-CrossNet 结果不等同于在线部署性能。

---

