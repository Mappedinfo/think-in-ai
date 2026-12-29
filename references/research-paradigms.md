# 研究范式与学科地图：AI 的范式、框架、流程、数据、方法、指标

回答"AI 研究是怎么做的""这个方向属于哪个范式""一篇论文的流程、数据和指标站不站得住""常用数据集与方法有哪些坑"这类问题。
用户在看论文、设计实验、选数据与指标、评估项目或给研究路线定位时读。更详细的展开见 GIStudioNote 的 research-map-ai 页
（<https://notes.gistudio.xyz/think/research-map-ai>）；各主题的机制细节见相邻主题文件。

## 核心观点

1. **范式先于问题：它规定什么算智能、什么算证据、什么算进展。** 符号主义把智能写成对符号的搜索 (Newell & Simon, 1976)；连接主义把知识放进可微网络的分布式表征，用数据与算力端到端地学 (Rumelhart et al., 1986; LeCun et al., 2015)；概率建模把学习写成对不确定性的推断 (Ghahramani, 2015)；强化学习把它写成序贯决策中的奖励最大化 (Sutton & Barto, 2018)。同一个任务的"好方法"在不同范式下不是同一个答案；讨论"哪个范式更强"之前先对齐问题与评价标准。
2. **一个完整的研究闭环是"问题与假设 → 数据 → 基线 → 模型与训练 → 验证与测试 → 消融与误差分析 → 报告与复现"，最常被跳过的是消融和泄漏检查。** 基准分数高不等于方法有效：调参预算不对等时新方法常不占优 (Musgrave et al., 2020; Lucic et al., 2017)；只报最好一次会误导 (Dodge et al., 2019)；增益来源没查清是论文通病 (Lipton & Steinhardt, 2019)；切分前预处理与重复样本会漏信息 (Kapoor & Narayanan, 2023)；大模型还要查训练语料污染 (Sainz et al., 2023)。
3. **数据既决定上限，也把世界的偏见写进标签与指标。** 每个基准都是有偏抽样，不是世界的无偏样本 (Torralba & Efros, 2011)；用医疗支出代理健康需求会把可及性不平等学成"健康风险" (Obermeyer et al., 2019)；数据文档化（datasheets）是基本治理 (Gebru et al., 2021)。算力最优下数据要与参数同步扩展 (Hoffmann et al., 2022)，但数量不会自动修复分布与标注问题 (Geirhos et al., 2020)。
4. **指标一旦成为优化目标就会被博弈；选指标就是选什么行为被奖励。** 当度量被当作目标来考核，它就不再是好度量 (Strathern, 1997)；机器学习里的版本是奖励黑客——优化代理目标会钻空子 (Amodei et al., 2016)。静态榜单会饱和并被统计捷径刷分 (Wang et al., 2018)；不连续的指标会制造"涌现"假象 (Schaeffer et al., 2023)；LLM 裁判自带位置、冗长与自我偏好偏差 (Zheng et al., 2023)。评测本身已是一门需要专门方法学的学科 (Chang et al., 2024)。
5. **泛化要指定分布，方法比较要指定预算；同分布留出集和单点分数都不够。** 所有随机源都影响排名，只换几个种子会低估方差 (Bouthillier et al., 2021)；高方差领域要用区间与足够的运行次数 (Agarwal et al., 2021)；留出集等价的模型在压力测试下行为可以迥异 (D'Amour et al., 2022)；按原协议重采测试集，主流分类器准确率普遍下降但排序基本不变 (Recht et al., 2019)。先写清"泛化到什么分布"，再选模型。
6. **规模是当前主导范式的一部分，但规模律只保证平均损失下降，不保证能力、对齐或安全。** 测试损失随参数、数据、算力按幂律平滑变化 (Kaplan et al., 2020)；给定训练算力，参数与数据要同步扩展 (Hoffmann et al., 2022)；"靠算力扩展的通用方法长期胜出"是 Sutton (2019) 的方法学史观，不是定律。基础模型带来同质化与系统性风险 (Bommasani et al., 2021)，下游能力、拒答与对齐要单独评测 (Ouyang et al., 2022; Wei et al., 2022b; Schaeffer et al., 2023)。
7. **范式在融合，但各自的评价标准没有统一：神经符号、多模态与具身补的是不同缺口。** 符号路线补严格验证与规划 (Kambhampati et al., 2024)；具身路线补感知与行动的实时耦合 (Brooks, 1991)；认知科学路线补因果世界模型、直觉物理与组合性 (Lake et al., 2017)；大模型路线把检索、工具与外部验证器接进来 (Lewis et al., 2020; Yao et al., 2022)。看一个混合系统，先问它补的是哪个缺口、在哪个指标上被验证。

## 学科地图速览

| 维度 | 速览 |
|---|---|
| 主导范式 | 连接主义与深度学习主导，当前形态是基础模型（预训练 + 适配）(LeCun et al., 2015; Bommasani et al., 2021)；符号主义退到验证器与工具层 (Kambhampati et al., 2024)，概率建模与强化学习作为方法来源并存 (Ghahramani, 2015; Sutton & Barto, 2018)。 |
| 研究框架 | 日常是经验比较与基准驱动；理论框架有 PAC 可学习性 (Valiant, 1984)、没有免费午餐 (Wolpert, 1996)、偏差—方差与双下降 (Geman et al., 1992; Belkin et al., 2019)、缩放律 (Kaplan et al., 2020; Hoffmann et al., 2022)。 |
| 典型流程 | 问题与假设 → 数据构建与划分 → 强基线与调参预算 → 模型与训练 → 验证与测试 → 消融与误差分析 → 报告与复现 (Pineau et al., 2021; Kapoor & Narayanan, 2023)。 |
| 常用数据 | ImageNet 式大规模图像 (Deng et al., 2009)、GLUE 式多任务文本基准 (Wang et al., 2018)、MMLU 式综合知识基准 (Chang et al., 2024)、偏好对战数据 (Zheng et al., 2023)、领域审计数据 (Buolamwini & Gebru, 2018; Obermeyer et al., 2019) 与交互环境 (Mnih et al., 2015; Silver et al., 2017)。 |
| 常用方法 | 强基线（正则化线性模型、树集成）(Hastie et al., 2009; Breiman, 2001a)、监督/自监督预训练 + 微调 (Devlin et al., 2019; Brown et al., 2020)、强化学习与 RLHF (Sutton & Barto, 2018; Ouyang et al., 2022)、检索与工具调用 (Lewis et al., 2020; Yao et al., 2022)。 |
| 数据处理 | 先划分后预处理、去重与分组、清洗标签噪声、tokenization、归一化、数据增强、污染检查、数据文档化 (Kapoor & Narayanan, 2023; Sainz et al., 2023; Gebru et al., 2021)。 |
| 评价指标 | 分类（accuracy/F1/AUC）、语言建模（perplexity/交叉熵）、生成（BLEU/ROUGE/pass@k）、人类或 LLM 偏好（win rate）、校准、鲁棒性/OOD、效率/能耗、公平/安全；指标会塑造行为 (Wang et al., 2018; Schaeffer et al., 2023; Zheng et al., 2023; Amodei et al., 2016)。 |

## 范式与传统

- **符号主义 / GOFAI**。核心假设：智能是对符号结构的操作与启发式搜索，物理符号系统是一般智能行为的必要充分条件 (Newell & Simon, 1976)。典型问题：棋类、定理证明、规划、专家系统。代表工作：Samuel (1959) 的跳棋程序、物理符号系统假设 (Newell & Simon, 1976)；中文房间是它的哲学批评 (Searle, 1980)。局限：感知、运动、常识与模糊模式识别难以形式化，"充分性"从未被证明；今天更多以外部验证器/规划器的角色回到系统里 (Kambhampati et al., 2024)。
- **连接主义与深度学习**。核心假设：知识存在于网络的分布式表征中，反向传播 + 大规模数据 + GPU 算力可端到端学出层级特征 (Rumelhart et al., 1986; Krizhevsky et al., 2012; LeCun et al., 2015)。典型问题：图像与语音识别、文本理解与生成、推荐与预测。代表工作：阈值神经元 (McCulloch & Pitts, 1943)、单层感知机的反例 (Minsky & Papert, 1969)、AlexNet (Krizhevsky et al., 2012)、ResNet (He et al., 2016)、Transformer (Vaswani et al., 2017)。局限：依赖训练分布，捷径学习与分布外退化 (Geirhos et al., 2020; Recht et al., 2019)；可解释性与公平风险 (Rudin, 2019; Buolamwini & Gebru, 2018)。
- **概率图模型与贝叶斯方法**。核心假设：学习是对隐变量和参数的不确定性推断（先验、似然、后验），用概率图表达条件独立结构 (Ghahramani, 2015)。典型问题：小数据学习、不确定性量化、潜变量与生成建模、结构化推断。代表工作：概率机器学习综述 (Ghahramani, 2015)、变分自编码器 (Kingma & Welling, 2013)、GAN 的隐式生成视角 (Goodfellow et al., 2014)、扩散模型 (Ho et al., 2020)。局限：精确推断不可行、依赖近似推断与先验假设；在超大规模端到端模型面前，其"统一视角"的主张仍有争议 (Ghahramani, 2015)。
- **强化学习与决策**。核心假设：智能体通过与环境交互、试错最大化累积奖励；序贯决策可写成马尔可夫决策过程 (Sutton & Barto, 2018)。典型问题：控制、博弈、机器人、序贯推荐、LLM 对齐。代表工作：Q-learning (Watkins & Dayan, 1992)、DQN (Mnih et al., 2015)、自博弈 AlphaGo Zero (Silver et al., 2017)、从人类偏好学奖励与 PPO (Christiano et al., 2017; Schulman et al., 2017; Ouyang et al., 2022)、"奖励即足够"假说 (Silver et al., 2021)。局限：奖励难写且会被钻空子 (Amodei et al., 2016)；样本效率低、方差大 (Agarwal et al., 2021)；开放任务缺少可廉价试错的模拟器 (Silver et al., 2017)。
- **大模型、基础模型与对齐**。核心假设：广谱数据上的自监督预训练能产出可适配多任务的通用底座，适配靠提示、微调或 RLHF (Devlin et al., 2019; Brown et al., 2020; Bommasani et al., 2021)。典型问题：语言理解与生成、上下文学习、指令遵循、检索与工具使用、代码与多模态【经验】。代表工作：Transformer (Vaswani et al., 2017)、BERT 的"预训练 + 微调" (Devlin et al., 2019)、GPT-3 上下文学习 (Brown et al., 2020)、InstructGPT/RLHF (Ouyang et al., 2022)、LoRA (Hu et al., 2021)、RAG 与 ReAct (Lewis et al., 2020; Yao et al., 2022)。局限：幻觉、规划与自我验证不可靠 (Ji et al., 2023; Kambhampati et al., 2024)；基准污染与评测偏差 (Sainz et al., 2023; Zheng et al., 2023)；同质化与系统性风险、对齐受标注规范限制 (Bommasani et al., 2021; Ouyang et al., 2022)。
- **神经符号、多模态与具身**。核心假设：纯连接主义缺显式推理与接地；要么把符号验证/规划与学习组合，要么让智能从感知与行动的耦合中涌现 (Brooks, 1991; Lake et al., 2017; Kambhampati et al., 2024)。典型问题：带严格约束的规划、可验证推理、机器人控制与导航、因果与组合泛化。代表工作：包容架构 (Brooks, 1991)、LLM-Modulo (Kambhampati et al., 2024)、认知科学路线 (Lake et al., 2017)。局限：外部验证器自身要正确完备、反应式架构缺长期规划；多模态多是基础模型与跨模态对齐的延伸，尚未形成独立统一范式【经验】；神经符号与具身的规模化评测标准未成熟【经验】。

## 研究框架

1. **监督 / 自监督 / 强化学习三件套**：监督学习从带标签样本学输入到输出的映射 (Hastie et al., 2009)；自监督从数据自身构造监督信号（掩码语言建模、下一 token 预测）(Devlin et al., 2019; Brown et al., 2020)；强化学习优化序贯决策的累积奖励 (Sutton & Barto, 2018)。现代大模型通常把三者串起来：自监督预训练 → 监督微调 → 偏好奖励模型 + 强化学习 (Christiano et al., 2017; Ouyang et al., 2022)。
2. **泛化与偏差—方差**：偏差—方差权衡解释容量与误差的关系 (Geman et al., 1992)；没有免费午餐说明脱离先验没有普遍最优算法 (Wolpert, 1996)；PAC 学习以独立同分布数据为前提 (Valiant, 1984)；双下降把过参数化纳入同一条曲线 (Belkin et al., 2019)；随机标签也能被拟合，说明经典容量界解释不了深度网络的泛化 (Zhang et al., 2021)。实务上先写清目标分布与偏移类型 (Recht et al., 2019; D'Amour et al., 2022)。
3. **缩放律与计算最优**：测试损失随参数、数据、训练算力呈幂律变化 (Kaplan et al., 2020)；给定训练算力，参数与数据应大致同步扩展 (Hoffmann et al., 2022)；幂律只预测损失，不保证下游任务或对齐同步改善 (Kaplan et al., 2020; Schaeffer et al., 2023)；推理成本主导时可以有意"过训练"较小模型 (Hoffmann et al., 2022)。
4. **评测、基准与对齐**：基准与公开排行榜让进展可比，也会饱和并被捷径刷分 (Wang et al., 2018; Geirhos et al., 2020)；污染让高分可能来自背诵 (Sainz et al., 2023)；比较要控制调参预算、随机源与统计功效 (Dodge et al., 2019; Bouthillier et al., 2021; Agarwal et al., 2021)；对齐从人类偏好学奖励，也以人类偏好评估 (Christiano et al., 2017; Ouyang et al., 2022)，LLM 裁判要测偏差 (Zheng et al., 2023)。
5. **可解释性、不确定性与公平**：事后解释与内在可解释是两条路 (Ribeiro et al., 2016; Lundberg & Lee, 2017; Rudin, 2019)，事后解释可被操纵 (Slack et al., 2020)；公平指标在基础率不等时不可兼得 (Chouldechova, 2017; Kleinberg et al., 2016)；高风险决策优先可解释模型 (Rudin, 2019)；不确定性建模把预测与决策连起来 (Ghahramani, 2015)。

## 典型流程

1. **问题与假设**：写清任务、输入/输出、目标分布、评价指标与基线；把"在哪个分布、哪类能力上成立"写在前面 (Wolpert, 1996; D'Amour et al., 2022)。
2. **数据构建与划分**：先划分训练/验证/测试，再预处理；查重复、分组与特征泄漏；记录来源、许可与标注流程 (Kapoor & Narayanan, 2023; Gebru et al., 2021)。
3. **基线与预算**：先跑简单强基线 (Breiman, 2001a; Hastie et al., 2009)，给所有方法同等调参预算，报告预算—性能曲线 (Musgrave et al., 2020; Dodge et al., 2019; Bergstra & Bengio, 2012)。
4. **模型与训练**：选架构、损失、优化器与搜索空间；记录参数量、数据量与算力；大模型从预训练模型开始适配 (Devlin et al., 2019; Hoffmann et al., 2022; Hu et al., 2021)。
5. **验证与调参**：只用验证集选模型与超参；报多种子与区间，不只报最好一次 (Bouthillier et al., 2021; Agarwal et al., 2021; Dodge et al., 2019)。
6. **测试与压力测试**：测试集只用一次；加分布外、子群体与压力测试；大模型查污染与 LLM 裁判偏差 (Recht et al., 2019; Buolamwini & Gebru, 2018; D'Amour et al., 2022; Sainz et al., 2023)。
7. **消融与误差分析**：逐个去掉组件、查明增益来源、区分猜想与解释；按子群体切片看错误 (Lipton & Steinhardt, 2019; Buolamwini & Gebru, 2018)。
8. **报告与复现**：按可复现性清单披露数据划分、超参范围、运行次数、算力与能耗；代码与环境锁定 (Pineau et al., 2021; Strubell et al., 2019)。

## 常用数据

| 数据类型 | 来源/例子 | 典型用途 | 主要局限 |
|---|---|---|---|
| 大规模图像分类 | ImageNet (Deng et al., 2009) | 视觉预训练、分类基准 | 单标签、类别偏物体名词，有标签噪声与文化偏差；高分不等于鲁棒场景理解 |
| 跨领域视觉数据集 | 12 个视觉基准 (Torralba & Efros, 2011) | 数据集偏差诊断、跨数据集迁移 | 每个数据集都是带偏置的封闭世界，跨数据集迁移会掉分 |
| 通用文本理解基准 | GLUE (Wang et al., 2018) | 多任务 NLU 评测、排行榜 | 静态公开榜单会饱和，被统计捷径刷分 |
| 综合知识与推理基准 | MMLU 等 (Chang et al., 2024) | 测大模型的多学科知识与推理 | 公开题库可能进训练语料，高分不能排除背诵 (Sainz et al., 2023) |
| 偏好与对话对战 | MT-Bench、Chatbot Arena (Zheng et al., 2023)；成对轨迹偏好 (Christiano et al., 2017) | 人类偏好评估、奖励模型、RLHF | 标注员与任务分布有限；LLM 裁判有位置/冗长/自我偏好偏差 (Zheng et al., 2023) |
| 领域高风险数据 | 医疗风险预测 (Obermeyer et al., 2019)；带肤色/性别标注的人脸基准 (Buolamwini & Gebru, 2018) | 公平审计、部署风险与子群体误差 | 代理标签写入结构性偏见；子群体样本少、测量口径敏感 |
| 交互环境与模拟器 | Atari (Mnih et al., 2015)、围棋 (Silver et al., 2017) | 强化学习训练与评测 | 完美信息、清晰奖励与高速模拟器是特例，迁移到开放任务难 |
| 预训练语料 | 大规模网页与文本 (Brown et al., 2020; Bommasani et al., 2021) | 自监督预训练与基础模型 | 不透明、难审计；基准污染难查 (Sainz et al., 2023) |

## 常用方法

| 方法族 | 何时用 | 代表做法 | 局限 |
|---|---|---|---|
| 线性模型、树模型与集成 | 表格/小数据、必须先有强基线 | 正则化线性模型 (Hastie et al., 2009)、随机森林 (Breiman, 2001a)、Boosting (Hastie et al., 2009) | 外推弱；高维原始感知信号上常不如深度网络 |
| 卷积与残差网络 | 图像、语音等局部结构明显的感知任务 | AlexNet (Krizhevsky et al., 2012)、ResNet (He et al., 2016)、BatchNorm (Ioffe & Szegedy, 2015; Santurkar et al., 2018) | 依赖大数据与算力；捷径与分布外脆弱 (Geirhos et al., 2020) |
| Transformer 与预训练 + 微调 | 文本与序列建模、需要迁移的任务 | BERT (Devlin et al., 2019)、GPT 式自回归与上下文学习 (Brown et al., 2020)、LoRA (Hu et al., 2021) | 注意力开销随序列长度二次增长 (Vaswani et al., 2017)；上下文学习对提示敏感 (Brown et al., 2020) |
| 生成建模与自监督 | 无标注或数据稀缺、生成与表示学习 | 掩码/自回归预训练 (Devlin et al., 2019; Brown et al., 2020)、VAE (Kingma & Welling, 2013)、GAN (Goodfellow et al., 2014)、扩散 (Ho et al., 2020) | 训练不稳、样本模糊或采样慢等各自局限；生成质量评测困难 |
| 强化学习与 RLHF | 序贯决策、奖励可定义或可从偏好学习 | Q-learning/DQN (Watkins & Dayan, 1992; Mnih et al., 2015)、PPO (Schulman et al., 2017)、偏好奖励模型 (Christiano et al., 2017) | 样本效率低、奖励黑客 (Amodei et al., 2016)、方差大 (Agarwal et al., 2021) |
| 检索、工具与验证器增强 | 要事实溯源、外部动作或严格约束 | RAG (Lewis et al., 2020)、ReAct (Yao et al., 2022)、LLM-Modulo 外部验证 (Kambhampati et al., 2024) | 依赖检索/工具/验证器的质量；错误累积与成本上升 (Yao et al., 2022) |
| 解释与公平审计 | 高风险决策、合规与子群体检查 | LIME/SHAP (Ribeiro et al., 2016; Lundberg & Lee, 2017)、公平约束 (Hardt et al., 2016)、子群体审计 (Buolamwini & Gebru, 2018) | 事后解释可被操纵 (Slack et al., 2020)；公平定义不可兼得 (Chouldechova, 2017) |

## 数据处理

- **先划分，后预处理**：标准化、特征选择、过采样若在切分前做，会把测试信息漏进训练 (Kapoor & Narayanan, 2023)。
- **去重与分组**：重复样本跨集合、按用户/地点/时间分组切分都会破坏 i.i.d. 前提；先查重复与分组泄漏 (Kapoor & Narayanan, 2023; Valiant, 1984)。
- **清洗与标签噪声**：深度网络能拟合随机标签，标签噪声下照样会泛化失败 (Zhang et al., 2021)；自动清洗规则要先在验证集看效果【经验】。
- **归一化 / 标准化**：统计量只在训练集上拟合，再应用到验证与测试；图像与文本的规范化规则要和训练一致【经验】。
- **Tokenization**：子词/字节分词影响序列长度、多语言与词表外处理；分词器与预训练语料绑定 (Devlin et al., 2019; Brown et al., 2020)。
- **数据增强**：裁剪、翻转、加噪等必须保持标签语义；增强不能引入泄漏或制造训练/测试不一致 (Krizhevsky et al., 2012; Geirhos et al., 2020)。
- **污染控制**：大模型预训练语料与公开基准要去重、做 n-gram 重叠审计，并用私有/动态测试集与污染声明 (Sainz et al., 2023)。
- **文档化、代表性与偏见**：记录动机、构成、标注与许可 (Gebru et al., 2021)；基准有选择/拍摄偏差 (Torralba & Efros, 2011)；按子群体报告误差，警惕代理标签 (Buolamwini & Gebru, 2018; Obermeyer et al., 2019)。

## 评价指标

| 指标 | 衡量什么 | 注意 |
|---|---|---|
| Accuracy / 错误率 | 预测正确的样本比例 | 类别不平衡会掩盖少数类错误；按子群体报告 (Buolamwini & Gebru, 2018) |
| Precision / Recall / F1 | 查准、查全与两者的调和平均 | 阈值、类别分布与宏/微平均会改变结论；同时报混淆矩阵【经验】 |
| AUC-ROC / PR-AUC | 排序能力（与阈值无关） | 极不平衡下 ROC 偏乐观；排序好不等于校准好【经验】 |
| Perplexity / 交叉熵 | 语言模型对测试文本的平均负对数似然 | 只衡量分布拟合，不衡量事实性、指令遵循或安全 (Kaplan et al., 2020; Chang et al., 2024) |
| BLEU / ROUGE | 生成文本与参考文本的 n-gram / 最长公共子序列重叠 | 与人类判断和事实正确性不是一回事，对同义改写与幻觉不敏感 (Ji et al., 2023) |
| pass@k | 采样 k 个候选中至少一个通过测试的比例 | 依赖 k、采样温度与测试用例质量，不等于真实工程能力【经验】 |
| Win rate / 人类偏好 | 成对比较的胜率或偏好比例 | 受标注员、任务与提示影响；LLM 裁判有位置、冗长、自我偏好偏差 (Zheng et al., 2023; Ouyang et al., 2022) |
| 校准（calibration） | 预测概率与经验频率是否一致 | 与准确率可背离；不同群体可有不同的校准误差 (Chouldechova, 2017; Kleinberg et al., 2016) |
| 鲁棒性 / OOD | 分布偏移、压力测试与子群体上的性能保持 | 同分布留出集看不出捷径；要指定偏移类型与测试集 (Recht et al., 2019; Geirhos et al., 2020; D'Amour et al., 2022) |
| 效率 / 成本 | 延迟、显存、FLOPs、能耗与碳排 | 与精度和规模一起报；2019 年的能耗估算不能当当前固定值 (Strubell et al., 2019; Hoffmann et al., 2022) |
| 公平 / 安全 | 子群体误差、伤害率、拒答/越狱与对齐表现 | 公平定义是价值选择且不可兼得 (Chouldechova, 2017; Mehrabi et al., 2022)；对齐受标注规范限制 (Ouyang et al., 2022) |

## 常见误区

| 常见说法 | 学科内怎么看 | 依据 |
|---|---|---|
| 有一个范式或模型普遍最好 | 没有免费午餐；跨范式先对齐问题与评价标准 | (Wolpert, 1996; Newell & Simon, 1976) |
| 分数刷新 SOTA，说明方法进步 | 先看调参预算、方差、泄漏与污染 | (Musgrave et al., 2020; Bouthillier et al., 2021; Kapoor & Narayanan, 2023; Sainz et al., 2023) |
| 换个新测试集掉分，说明榜单被过拟合 | 同构重采下主因是分布偏移，模型排序基本稳定 | (Recht et al., 2019) |
| 留出集分数好，就可以部署 | 留出集等价的模型在压力测试下可能迥异 | (D'Amour et al., 2022) |
| 数据更多、模型更大就会解决 | 规模律只覆盖损失；分布、标签与评测问题仍在 | (Kaplan et al., 2020; Hoffmann et al., 2022; Geirhos et al., 2020) |
| 指标客观，挑个顺手的就行 | 指标被优化会被博弈；LLM 裁判有偏 | (Amodei et al., 2016; Zheng et al., 2023; Schaeffer et al., 2023) |
| 有了基础模型，数据和评测就不重要 | 适配、对齐、污染与安全要单独处理 | (Bommasani et al., 2021; Ouyang et al., 2022; Sainz et al., 2023) |
| 符号主义、概率方法已经过时 | 外部验证器、不确定性建模与结构先验仍有用 | (Kambhampati et al., 2024; Ghahramani, 2015) |

## 争议与前沿

- **规模还是结构**（主流争议）：Sutton (2019) 认为算力加通用方法长期胜出；Lake et al. (2017) 主张因果模型、直觉物理与组合性；Ghahramani (2015) 强调不确定性推断；Kambhampati et al. (2024) 主张外部符号验证。共同点是承认静态基准上的模式识别有缺口，分歧在补法。
- **涌现能力**（前沿）：Wei et al. (2022b) 报告小模型接近随机、跨阈值跃升；Schaeffer et al. (2023) 指出很大程度是不连续指标的假象。工程上"到某规模才可用"的门槛真实存在，但"不可预测的质变"证据不足。
- **评测是否跟得上模型**（前沿）：静态基准饱和、污染、LLM 裁判偏差 (Wang et al., 2018; Sainz et al., 2023; Zheng et al., 2023)；Chang et al. (2024) 主张把评测当作独立学科；动态/私有测试集与可审计的污染度量是方向 (Sainz et al., 2023)。
- **对齐是工程还是核心难题**（主流争议）：RLHF 有效，但存在对齐税与标注员偏差 (Christiano et al., 2017; Ouyang et al., 2022)；另一派认为目标不确定性、可纠正性与控制问题是根本 (Hadfield-Menell et al., 2017; Russell, 2019)。公平与安全指标本身也是价值选择 (Jobin et al., 2019; Chouldechova, 2017)。
- **神经符号、多模态与具身能否规模化**（初步）：几条路线都指出纯连接主义的缺口，但缺少统一评测与大规模实证；现有证据多是案例与综述【经验】。

## 引用边界

- Ghahramani (2015)：2015 年的综述，未覆盖 Transformer 与大模型；其概率方法"统一视角"是作者立场，不等于共识。
- Chang et al. (2024)：覆盖 2024 年前的公开基准与方法；只引用其分类框架，不引具体榜单分数；MMLU 只作为其综述提到的基准例子。
- Newell & Simon (1976) 的物理符号系统假设是可检验假说而非定理；Minsky & Papert (1969) 的不可能性只针对单层感知机；Samuel (1959) 是封闭棋类，不能外推到开放感知。
- Sutton (2019) 是方法学史观随笔，不是定量实证；不能据此否定数据质量、问题形式化与安全约束。
- Kaplan et al. (2020) 与 Hoffmann et al. (2022)：幂律针对测试损失；计算最优针对训练算力，不针对部署推理成本。
- Wei et al. (2022b) 报告的涌现受指标不连续性影响；Schaeffer et al. (2023) 不否认工程上存在可用门槛。
- Recht et al. (2019) 只在图像分类同构重采下成立；D'Amour et al. (2022) 的压力测试需按部署场景自定，尚无统一规范。
- Buolamwini & Gebru (2018) 针对 2017–2018 年商用系统与特定人脸基准；Torralba & Efros (2011) 基于早期特征与视觉分类器。
- Ouyang et al. (2022)：RLHF 有对齐税，且受标注规范与标注员群体限制。
- 本表没有 COCO 等检测/分割数据集与 BLEU/ROUGE/pass@k 原始出处的文献，这两类内容只按学科常识给出定义，不引具体来源；需要引用时按规则标【待核实引用】再核实。
