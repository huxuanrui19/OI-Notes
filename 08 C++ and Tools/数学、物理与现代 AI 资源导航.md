---
aliases:
  - 数学物理与 AI 资源
  - GitHub 收藏夹
  - OI、计算机科学与 GitHub 资源
tags: [oi, index, math, physics, ai]
---

# 数学、物理与现代 AI 资源导航

[[OI Index]] · [[C++ and Tools]] · [[git_使用流程指南]]

- **快速选择**　[[#按领域选起点]]
- **数学与科学**　[[#数学]] · [[#物理]] · [[#科学 AI 与数学推理]] · [[#研究组织与论文入口]]
- **人工智能**　[[#机器学习与深度学习]] · [[#大语言模型与生成式 AI]] · [[#跨学科学习路线]]
- **竞赛与开发**　[[#算法竞赛与开源工程]] · [[#计算机科学与 C++]] · [[#Git 与 GitHub 实用指南]]
- **工具与收藏**　[[#macOS 与终端]] · [[#Obsidian 与知识管理]] · [[#发现开源项目]]

## 按领域选起点

> [!info] 推荐星级
> 按 OI 训练中的实用性、上手难度和长期参考价值综合评定。人物主要看其公开作品的学习价值。星级与 GitHub 收藏数无关。
>
> **★★★★★** 优先投入时间　**★★★★** 适合专题深入　**★★★** 遇到具体需求时再查

| 领域 | 首选仓库 | 优先 Follow | 第一个练习 |
| --- | --- | --- | --- |
| 数学 | [videos](https://github.com/3b1b/videos) | [Grant Sanderson](https://github.com/3b1b) | 看线性变换动画，再对照源码画出两个基向量。 |
| 物理 | [nbody-python](https://github.com/pmocz/nbody-python) | [Philip Mocz](https://github.com/pmocz) | 把时间步长减半，比较总能量误差。 |
| 深度学习 | [micrograd](https://github.com/karpathy/micrograd) | [Andrej Karpathy](https://github.com/karpathy) | 沿计算图走一遍反向传播，检查共享节点的梯度。 |
| 大语言模型 | [LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | [Sebastian Raschka](https://github.com/rasbt) | 从第 3 章开始，手算一个注意力矩阵。 |
| 科学 AI | [deepxde](https://github.com/lululxvi/deepxde) | [Lu Lu](https://github.com/lululxvi) | 用弹簧振子的解析解检验网络预测。 |
| OI | [OI-wiki](https://github.com/OI-wiki/OI-wiki) | [灵茶山艾府](https://github.com/EndlessCheng) | 查算法原理，再从分类题单找一道变式。 |
| 论文与研究 | [mathlib4](https://github.com/leanprover-community/mathlib4) | [陶哲轩](https://github.com/teorth) | 对照陶哲轩的形式化项目，查一条定理在 Lean 中的写法。 |
| C++ | [compiler-explorer](https://github.com/compiler-explorer/compiler-explorer) | [Matt Godbolt](https://github.com/mattgodbolt) | 在网页版比较同一段 C++ 在不同优化等级下的汇编。 |
| Git | [learnGitBranching](https://github.com/pcottle/learnGitBranching) | [Peter Cottle](https://github.com/pcottle) | 在练习关卡里比较 merge 与 rebase 的提交图。 |
| 终端 | [ripgrep](https://github.com/BurntSushi/ripgrep) | [Andrew Gallant](https://github.com/BurntSushi) | 用 rg 找出自己写过的 Tarjan 模板。 |
| Obsidian | [obsidian-dataview](https://github.com/blacksmithgu/obsidian-dataview) | [Tres Brenan](https://github.com/blacksmithgu) | 给三篇题解加属性，生成按日期排序的复习表。 |
| 开源发现 | [awesome](https://github.com/sindresorhus/awesome) | [Sindre Sorhus](https://github.com/sindresorhus) | 从专题索引找一个能用在当前项目里的工具。 |

> [!tip] 从一个小实验开始
> - **数学**　读《线性代数的艺术》的矩阵乘法，再用 NumPy 验证两个变换交换顺序后结果是否相同。
> - **物理**　跑一次 N 体模拟，把时间步长减半，比较相同模拟时长下的能量误差。
> - **AI**　读 micrograd 的反向传播，手算 $z=xy+x$ 在 $(2,3)$ 处的梯度，再用程序核对 $(4,2)$。

## 数学

### 直观理解与科学绘图

- ★★★★★ **首选仓库** [3b1b/videos](https://github.com/3b1b/videos) — 3Blue1Brown 的动画源码，可对照视频研究傅里叶变换的画法。
- ★★★★★ [kenjihiranabe/The-Art-of-Linear-Algebra](https://github.com/kenjihiranabe/The-Art-of-Linear-Algebra) — 用图解释矩阵乘法、基变换与分解，提供简体中文版。
- ★★★★ [ManimCommunity/manim](https://github.com/ManimCommunity/manim) — 用 Python 编排公式、坐标轴和几何动画。
- ★★★★ [matplotlib/matplotlib](https://github.com/matplotlib/matplotlib) — 绘制函数、实验曲线和误差图。
- ★★★★ [rougier/scientific-visualization-book](https://github.com/rougier/scientific-visualization-book) — 从配色到排版，学习怎样把数据画清楚。

### 计算数学与概率

- ★★★★ [fastai/numerical-linear-algebra](https://github.com/fastai/numerical-linear-algebra) — 用视频背景分离理解奇异值分解（SVD）。
- ★★★★ [probml/pyprobml](https://github.com/probml/pyprobml) — Kevin Murphy《概率机器学习》的 Python 实验。
- ★★★★ [sympy/sympy](https://github.com/sympy/sympy) — 符号求导、积分与代数化简。
- ★★★ [sagemath/sage](https://github.com/sagemath/sage) — 适合做组合数学、数论与代数实验。
- ★★★ [Mathics3/mathics-core](https://github.com/Mathics3/mathics-core) — 开源的 Wolfram 语言解释器，可研究符号运算如何实现。
- ★★★★ [numpy/numpy](https://github.com/numpy/numpy) — 数组、矩阵运算与向量化的基础工具。
- ★★★★ [scipy/scipy](https://github.com/scipy/scipy) — 求解微分方程、做数值积分和优化。
- ★★★ [JuliaMath](https://github.com/JuliaMath) — Julia 数学软件组织，适合按问题寻找计算库。
- ★★★★ [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) — 用接近数学公式的写法描述凸优化问题。

### 形式化证明

- ★★★ [leanprover/lean4](https://github.com/leanprover/lean4) — 定理证明器和编程语言，由计算机检查证明步骤。
- ★★★★ [leanprover-community/mathematics_in_lean](https://github.com/leanprover-community/mathematics_in_lean) — 边读教材边补全 Lean 证明。
- ★★★ [leanprover-community/lean4game](https://github.com/leanprover-community/lean4game) — 数学证明闯关游戏的开发框架。

### 网站

- ★★★★★ [3Blue1Brown](https://www.3blue1brown.com/) — 用动画理解微积分、微分方程与神经网络。
- ★★★★★ [线性代数的本质](https://www.3blue1brown.com/?topic=linear-algebra) — 从向量和线性变换入门。
- ★★★★ [Seeing Theory](https://seeing-theory.brown.edu/) — 用交互实验理解概率分布与统计推断。
- ★★★★★ [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) — 在浏览器中从自然数定义出发证明运算性质。
- ★★★★ [陶哲轩的博客 What’s New](https://terrytao.wordpress.com/) — 研究笔记、数学写作和学习建议。
- ★★★★ [陶哲轩学术主页](https://teorth.github.io/tao-web/) — 查论文、著作和互动工具。

### 人物

- ★★★★★ **优先 Follow** [Grant Sanderson @3b1b](https://github.com/3b1b) — 数学动画的设计与实现。
- ★★★★ [Nicolas Rougier @rougier](https://github.com/rougier) — 科学绘图、NumPy 与计算实验。
- ★★★★ [Jake VanderPlas @jakevdp](https://github.com/jakevdp) — Python 数据科学与天文学。

## 物理

### 费曼物理学讲义

- ★★★★★ [中文 PDF](https://github.com/RockLakeGrass/Feynman-Lectures-Latex/blob/main/Feynman%20Lectures%20on%20Physics.pdf) — 社区排版版。按项目说明，第一卷第 1–52 章，第二、三卷各收录第 1 章。
- ★★★★ [RockLakeGrass/Feynman-Lectures-Latex](https://github.com/RockLakeGrass/Feynman-Lectures-Latex) — 查看中文整理进度与 LaTeX 源文件。
- ★★★★★ [Caltech 英文官网](https://www.feynmanlectures.caltech.edu/) — 三卷原文与讲课录音。本机访问曾被 Cloudflare 拦截（403），可先用上面的中文入口。
- ★★★★ [第一卷英文目录](https://www.feynmanlectures.caltech.edu/I_toc.html) — 力学、辐射与热学，与官网同域名。

### 力学与流体

- ★★★★★ **首选仓库** [pmocz/nbody-python](https://github.com/pmocz/nbody-python) — 从万有引力出发模拟多天体运动。试着减小时间步长，观察总能量误差。
- ★★★ [pmocz/nbody-jax](https://github.com/pmocz/nbody-jax) — 同一作者的可微分模拟，适合与 NumPy 版本对照。
- ★★★★★ [barbagroup/CFDPython](https://github.com/barbagroup/CFDPython) — 从一维对流到二维流体的 12 步实验。
- ★★★★ [taichi-dev/taichi](https://github.com/taichi-dev/taichi) — 用并行编程实现粒子和网格模拟。
- ★★★ [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco) — 研究关节、碰撞和机器人运动。
- ★★★ [bulletphysics/bullet3](https://github.com/bulletphysics/bullet3) — 阅读 C++ 刚体动力学与碰撞检测实现。
- ★★★ [OpenFOAM](https://github.com/OpenFOAM) — 计算流体力学组织，收录求解器和相关工具。

### 量子、天文与相对论

- ★★★★ [qutip/qutip](https://github.com/qutip/qutip) — 用矩阵和算符描述量子态随时间的演化。
- ★★★★★ [qutip/qutip-tutorials](https://github.com/qutip/qutip-tutorials) — 可运行的量子物理示例，建议先看两能级系统。
- ★★★ [Qiskit/qiskit](https://github.com/Qiskit/qiskit) — 构建量子电路，研究量子门与测量。
- ★★★ [quantumlib/Cirq](https://github.com/quantumlib/Cirq) — 用 Python 编写和模拟量子电路。
- ★★★★ [astropy/astropy](https://github.com/astropy/astropy) — 天文坐标、物理单位与观测数据处理。
- ★★★ [yt-project/yt](https://github.com/yt-project/yt) — 分析和可视化多维科学模拟数据。
- ★★★ [einsteinpy/einsteinpy](https://github.com/einsteinpy/einsteinpy) — 用数值与符号方法研究广义相对论。

### 人物

- ★★★★★ **优先 Follow** [Philip Mocz @pmocz](https://github.com/pmocz) — 用短程序解释天体物理模拟。
- ★★★★ [Lorena Barba @labarba](https://github.com/labarba) — 计算流体力学与可复现的科学教学。

## 机器学习与深度学习

### 入门课程与实现

- ★★★★★ [d2l-ai/d2l-zh](https://github.com/d2l-ai/d2l-zh) — 《动手学深度学习》中文教材源码与实验。
- ★★★★★ [karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) — 从标量求导逐步搭建 GPT 的视频课与代码。
- ★★★★★ **首选仓库** [karpathy/micrograd](https://github.com/karpathy/micrograd) — 把运算看成 DAG，沿逆拓扑序累积梯度。
- ★★★★ [karpathy/makemore](https://github.com/karpathy/makemore) — 用字符级预测比较不同语言模型。
- ★★★★ [fastai/fastbook](https://github.com/fastai/fastbook) — 从实际任务出发学习模型训练与评估。
- ★★★★ [pytorch/tutorials](https://github.com/pytorch/tutorials) — PyTorch 官方教程，先看张量与自动求导。
- ★★★★ [mrdbourke/pytorch-deep-learning](https://github.com/mrdbourke/pytorch-deep-learning) — 通过 Notebook 练习完整训练流程。
- ★★★ [microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) — 覆盖搜索、知识表示与神经网络的入门课程。
- ★★★★ [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) — 经典回归、分类、聚类及模型评估。
- ★★★ [GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML) — 从数据准备到部署、测试的工程实践。

### 网站

- ★★★★★ [动手学深度学习](https://zh.d2l.ai/) — 中文在线阅读，适合随代码查公式。
- ★★★★★ [Distill](https://distill.pub/) — 交互式文章存档，适合建立卷积、嵌入等概念的直觉。
- ★★★★★ [Zero to Hero](https://karpathy.ai/zero-to-hero.html) — 按视频顺序学习，第一课配合 micrograd。
- ★★★★ [Karpathy 个人主页](https://karpathy.ai/) — 查找课程、文章与研究项目。

### 人物

- ★★★★★ **优先 Follow** [Andrej Karpathy @karpathy](https://github.com/karpathy) — 从自动求导到语言模型训练的精简实现。
- ★★★★ [François Chollet @fchollet](https://github.com/fchollet) — Keras、抽象推理和智能评测。
- ★★★★ [Jeremy Howard @jph00](https://github.com/jph00) — fast.ai 与实践导向的深度学习课程。
- ★★★★★ [李沐 Mu Li @mli](https://github.com/mli) — 中文深度学习教材与论文讲解。
- ★★★ [Yann LeCun @ylecun](https://github.com/ylecun) — 卷积网络、视觉与表征学习。
- ★★★★ [Daniel Bourke @mrdbourke](https://github.com/mrdbourke) — 循序渐进的 PyTorch 练习。

## 大语言模型与生成式 AI

### 从分词到训练

- ★★★★★ **首选仓库** [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) — 从零实现语言模型。重点读 [第 3 章](https://github.com/rasbt/LLMs-from-scratch/tree/main/ch03)，跟踪注意力矩阵的维度。
- ★★★★ [karpathy/minbpe](https://github.com/karpathy/minbpe) — 从字节对合并理解文本如何变成 token。
- ★★★★ [jaymody/picoGPT](https://github.com/jaymody/picoGPT) — 用精简的 NumPy 代码追踪一次 GPT 推理。
- ★★★ [karpathy/minGPT](https://github.com/karpathy/minGPT) — 教学用 GPT，适合读模型结构。
- ★★★★★ [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) — 对照模型定义和训练循环，理解预训练。
- ★★★★ [karpathy/nanochat](https://github.com/karpathy/nanochat) — 串联分词、预训练、后训练与聊天推理。
- ★★★★ [karpathy/llm.c](https://github.com/karpathy/llm.c) — 对照 C 和 CUDA 理解张量运算与反向传播。
- ★★★★ [huggingface/smol-course](https://github.com/huggingface/smol-course) — 小模型指令微调与偏好对齐课程。

### 框架与推理

- ★★★ [pytorch/pytorch](https://github.com/pytorch/pytorch) — 张量运算与自动求导的底层实现。
- ★★★★ [huggingface/transformers](https://github.com/huggingface/transformers) — 查不同模型的架构、分词器与推理接口。
- ★★★★★ [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) — C/C++ 本地推理，适合研究量化与内存占用。
- ★★★★ [ollama/ollama](https://github.com/ollama/ollama) — 管理、运行本地模型并提供调用接口。
- ★★★ [vllm-project/vllm](https://github.com/vllm-project/vllm) — 研究批量推理、并发请求与显存管理。
- ★★★ [ml-explore/mlx](https://github.com/ml-explore/mlx) — Apple Silicon 上的数组计算和机器学习框架。
- ★★★★ [ml-explore/mlx-lm](https://github.com/ml-explore/mlx-lm) — 在 Apple Silicon 上运行与微调语言模型。
- ★★★★ [Dao-AILab/flash-attention](https://github.com/Dao-AILab/flash-attention) — 研究分块计算如何降低注意力运算的显存读写量。
- ★★★ [tinygrad/tinygrad](https://github.com/tinygrad/tinygrad) — 从精简框架理解张量运算如何变成计算内核。

### 强化学习、扩散模型与智能体

- ★★★ [openai/spinningup](https://github.com/openai/spinningup) — 强化学习经典教材，旧代码可能需要匹配依赖版本。
- ★★★★ [DLR-RM/stable-baselines3](https://github.com/DLR-RM/stable-baselines3) — 用现成的强化学习算法建立实验基线。
- ★★★★ [vwxyzjn/cleanrl](https://github.com/vwxyzjn/cleanrl) — 单文件实现，便于追踪采样、奖励和参数更新。
- ★★★★ [Farama-Foundation/Gymnasium](https://github.com/Farama-Foundation/Gymnasium) — 强化学习环境，先用 CartPole 理解状态与动作。
- ★★★★ [huggingface/diffusers](https://github.com/huggingface/diffusers) — 体验图像生成和逐步去噪。
- ★★★★ [huggingface/diffusion-models-class](https://github.com/huggingface/diffusion-models-class) — 从加噪与去噪实验学习扩散模型。
- ★★★ [huggingface/smolagents](https://github.com/huggingface/smolagents) — 观察智能体怎样选择和调用工具。
- ★★★ [openai/openai-agents-python](https://github.com/openai/openai-agents-python) — 用 Python 组织工具调用和多智能体协作。

### 人物

- ★★★★★ **优先 Follow** [Sebastian Raschka @rasbt](https://github.com/rasbt) — 逐章讲解语言模型与训练实验。
- ★★★ [George Hotz @geohot](https://github.com/geohot) — tinygrad 与底层计算。
- ★★★★ [Tri Dao @tridao](https://github.com/tridao) — 高性能注意力算法。
- ★★★★ [Georgi Gerganov @ggerganov](https://github.com/ggerganov) — 本地推理与 C/C++ 性能优化。

## 科学 AI 与数学推理

### 研究代码

- ★★★★★ **首选仓库** [lululxvi/deepxde](https://github.com/lululxvi/deepxde) — 将微分方程和边界条件写进神经网络损失函数。
- ★★★★ [maziarraissi/PINNs](https://github.com/maziarraissi/PINNs) — 物理信息神经网络的早期研究实现，适合对照论文阅读。
- ★★★ [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) — 面向物理模拟的科学机器学习框架。
- ★★★ [google-deepmind/weathernext](https://github.com/google-deepmind/weathernext) — 天气预测模型，原 GraphCast 地址现指向此仓库。
- ★★★★ [neuraloperator/neuraloperator](https://github.com/neuraloperator/neuraloperator) — 学习从一组输入函数到解函数的映射。
- ★★★★★ [google-deepmind/alphageometry](https://github.com/google-deepmind/alphageometry) — 研究几何辅助构造与符号推理的配合。
- ★★★★ [lean-dojo/LeanDojo](https://github.com/lean-dojo/LeanDojo) — 让模型与 Lean 证明环境交互。
- ★★★★ [deepseek-ai/DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2) — 研究语言模型怎样生成形式化证明。

### 人物

- ★★★★★ **优先 Follow** [Lu Lu @lululxvi](https://github.com/lululxvi) — 科学机器学习与微分方程求解。
- ★★★★ [Maziar Raissi @maziarraissi](https://github.com/maziarraissi) — 物理信息神经网络与方程发现。

## 算法竞赛与开源工程

### 算法学习与模板

- ★★★★★ **首选仓库** [OI-wiki/OI-wiki](https://github.com/OI-wiki/OI-wiki) — 中文算法百科，查定义、复杂度与典型题。
- ★★★★★ [cp-algorithms/cp-algorithms](https://github.com/cp-algorithms/cp-algorithms) — 英文算法文章，适合核对证明和实现细节。
- ★★★★★ [kth-competitive-programming/kactl](https://github.com/kth-competitive-programming/kactl) — KTH 的 ICPC 手册，对照自己的模板精简代码。
- ★★★★★ [ShahjalalShohag/code-library](https://github.com/ShahjalalShohag/code-library) — 进阶数据结构、数论和 DP 优化，结合例题阅读。
- ★★★★★ [EndlessCheng/codeforces-go](https://github.com/EndlessCheng/codeforces-go) — 灵茶山艾府的中文题型总结。即使不写 Go，也可以按技巧找题。
- ★★★★ [bqi343/cp-notebook](https://github.com/bqi343/cp-notebook) — 竞赛模板与训练资料，部分旧索引可能落后于目录。
- ★★★★ [atcoder/ac-library](https://github.com/atcoder/ac-library) — 从接口、边界条件和测试学习 C++ 算法库设计。
- ★★★★★ [cpinitiative/usaco-guide](https://github.com/cpinitiative/usaco-guide) — 分阶段课程与专题练习。
- ★★★★ [yosupo06/library-checker-problems](https://github.com/yosupo06/library-checker-problems) — 用标准题面与测试数据检验模板。
- ★★★★★ [MikeMirzayanov/testlib](https://github.com/MikeMirzayanov/testlib) — 编写生成器、输入验证器、答案检查器和交互程序。
- ★★★ [TheAlgorithms/C-Plus-Plus](https://github.com/TheAlgorithms/C-Plus-Plus) — 对照不同算法的 C++ 实现。

### 人物

- ★★★★★ **优先 Follow** [灵茶山艾府 @EndlessCheng](https://github.com/EndlessCheng) — 按算法技巧整理题单和例题。
- ★★★★★ [Shahjalal Shohag @ShahjalalShohag](https://github.com/ShahjalalShohag) — 进阶竞赛算法与数据结构。
- ★★★★ [Benjamin Qi @bqi343](https://github.com/bqi343) — 竞赛学习资源和实现笔记。
- ★★★★ [Mike Mirzayanov @MikeMirzayanov](https://github.com/MikeMirzayanov) — Codeforces 与 testlib 出题工具。
- ★★★★ [Linus Torvalds @torvalds](https://github.com/torvalds) — Linux 内核开发。
- ★★★ [Fabrice Bellard @bellard](https://github.com/bellard) — 小型解释器、模拟器与底层软件。
- ★★★★ [阮一峰 @ruanyf](https://github.com/ruanyf) — 科技周刊与开源项目推荐。

### 网站

- ★★★★★ [Algorithmica](https://en.algorithmica.org/hpc/) — 研究缓存、分支预测与算法实际性能。

## 研究组织与论文入口

- ★★★★★ **首选仓库** [leanprover-community/mathlib4](https://github.com/leanprover-community/mathlib4) — 查找已经形式化的数学定义、引理与证明。
- ★★★★★ **优先 Follow** [陶哲轩 Terence Tao @teorth](https://github.com/teorth) — 数学研究与 Lean 形式化项目。

### 数学与科学计算组织

- ★★★★ [mitmath](https://github.com/mitmath) — MIT 数学课程、计算思维与数值实验。
- ★★★★ [leanprover-community](https://github.com/leanprover-community) — 数学形式化社区与 Lean 学习资源。
- ★★★★ [CERN](https://github.com/CERN) — 高能物理实验相关软件。
- ★★★ [numfocus](https://github.com/numfocus) — 开源科学计算社区及项目支持。

### 人工智能组织

- ★★★★★ [google-deepmind](https://github.com/google-deepmind) — 科学 AI、强化学习与数学推理。
- ★★★★ [openai](https://github.com/openai) — 模型接口、智能体工具与研究示例。
- ★★★★ [anthropics](https://github.com/anthropics) — Claude 开发工具和应用示例。
- ★★★★ [deepseek-ai](https://github.com/deepseek-ai) — 语言模型、推理与训练系统。
- ★★★★ [QwenLM](https://github.com/QwenLM) — 通义千问语言和多模态模型。
- ★★★★ [facebookresearch](https://github.com/facebookresearch) — Meta 的视觉、表征学习与机器学习研究。
- ★★★★★ [huggingface](https://github.com/huggingface) — 模型、数据集、训练工具与课程。
- ★★★★ [microsoft](https://github.com/microsoft) — 综合软件工程与 AI 教学资源。
- ★★★★ [NVIDIA](https://github.com/NVIDIA) — GPU 计算、深度学习和物理模拟。
- ★★★ [apple](https://github.com/apple) — Apple 开源软件与机器学习研究项目。

### 网站

- ★★★★★ [arXiv](https://arxiv.org/) — 按标题或作者搜索预印本，留意版本和同行评审状态。
- ★★★★ [cs.AI](https://arxiv.org/list/cs.AI/recent) — 浏览人工智能方向的新论文。
- ★★★★ [cs.LG](https://arxiv.org/list/cs.LG/recent) — 浏览机器学习方向的新论文。
- ★★★★ [Hugging Face Papers](https://huggingface.co/papers) — 从社区讨论发现论文和实现。
- ★★★★★ [MIT OpenCourseWare](https://ocw.mit.edu/) — 按课程查讲义、作业和考试题。
- ★★★★★ [Quanta Magazine](https://www.quantamagazine.org/) — 从科普文章了解数学、理论计算机和物理前沿。

## 计算机科学与 C++

### 课程与项目

- ★★★★★ [PKUFlyingPig/cs-self-learning](https://github.com/PKUFlyingPig/cs-self-learning) — 中文自学指南，按先修关系挑选系统、网络与编译课程。
- ★★★★★ [CS 自学指南在线版](https://csdiy.wiki/) — 查看课程评价和作业入口。
- ★★★★ [ossu/computer-science](https://github.com/ossu/computer-science) — 按本科课程体系组织的自学计划。
- ★★★ [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) — 按清单查漏补缺，覆盖数据结构与系统基础。
- ★★★★ [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) — 按语言和主题查找免费书籍。
- ★★★★ [papers-we-love/papers-we-love](https://github.com/papers-we-love/papers-we-love) — 计算机科学经典论文与讨论资料。
- ★★★★ [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) — 跟着教程写解释器、数据库或小型 Git。
- ★★★★★ [algorithmica-org/algorithmica](https://github.com/algorithmica-org/algorithmica) — 高性能计算教材源文件，配合 Algorithmica 网站阅读。

### C++ 实现与性能

- ★★★★★ [changkun/modern-cpp-tutorial](https://github.com/changkun/modern-cpp-tutorial) — 用中文学习现代 C++ 语言特性。
- ★★★ [CppCon/CppCon2023](https://github.com/CppCon/CppCon2023) — C++ 大会报告资料，按主题找讲义。
- ★★★★ [isocpp/CppCoreGuidelines](https://github.com/isocpp/CppCoreGuidelines) — 查对象生命周期、接口和资源管理建议。
- ★★★★ [fffaraz/awesome-cpp](https://github.com/fffaraz/awesome-cpp) — 按用途查 C++ 库与工具。
- ★★★ [light-city/CPlusPlusThings](https://github.com/light-city/CPlusPlusThings) — 中文 C++ 语法和底层机制笔记。
- ★★★★★ **首选仓库** [compiler-explorer/compiler-explorer](https://github.com/compiler-explorer/compiler-explorer) — 编译器探索工具的源代码。
- ★★★★★ [Compiler Explorer](https://godbolt.org/) — 切换编译器和优化等级，比较乘 8 与左移 3 位的汇编。
- ★★★★★ **优先 Follow** [Matt Godbolt @mattgodbolt](https://github.com/mattgodbolt) — 从 Compiler Explorer 了解编译器如何优化 C++。

## Git 与 GitHub 实用指南

### 从查资料到提交题解

Git 在电脑上保存提交历史，GitHub 托管远程仓库。网页下载 ZIP 只拿到快照，想持续同步用 `git clone`。下载作者打包的软件先看 Releases。

| 想做的事 | 操作 |
| --- | --- |
| 看懂一个仓库 | 先读 README 和 LICENSE，再进 Code 看目录。Raw 看原文，History 查版本，Blame 追溯某一行。 |
| 管理收藏 | Star 后按 OI、数学、物理、AI 建列表。Follow 关注人，Watch 订阅仓库通知。 |
| 上传第一份代码 | 右上角 + → New repository → 选可见性。新练习仓库可加 README 和 C++ 忽略规则。Add file → Upload files 或 Create new file → Commit changes。 |
| 参与协作 | Issues 讨论问题。没有写权限时先 Fork，在分支上修改，发 Pull Request（PR）供维护者审阅和合并。 |
| 管理项目 | Projects 跟踪补题，Actions 跑自动测试，Pages 发布静态网站。发布前检查可见性，浏览器本地记录不会随网站自动同步。 |

**搜索练习**　按 `/` 定位搜索框。在 Repositories 搜 `competitive programming language:C++ stars:>100`，再用 `user:用户名` 或 `pushed:>2026-01-01` 缩小范围。在 Code 搜 `repo:用户名/仓库名 path:P5518.cpp` 定位代码。

**已有仓库的日常操作**　以下假设已配置远程和上游分支。先确认目录、分支和工作区。若有未提交改动，先处理好再同步。

```bash
git status
git pull --ff-only
# 修改并测试后，只暂存本次题解
git add -- P5518/P5518.cpp
git diff --cached
git commit -m "修复 P5518 前缀积边界"
git push
```

Commit 保存在本地，Push 后远程才有这次提交。桌面版对应 Fetch origin → 必要时 Pull origin → 勾选文件 → Commit → Push origin。若快进失败，先看 `git log --oneline --graph --all -15` 确认分叉原因。

**保留可用版本**　按「暴力 → 优化 → 修复 → 通过」分次提交。尝试卡常前用 `git switch -c experiment` 创建分支，用 `git log --oneline -- P5518/P5518.cpp` 查历史，用 `git show HEAD:P5518/P5518.cpp` 只读查看当前提交。练习顺序建议为分支 → 合并冲突 → rebase → cherry-pick → revert。

**资料组织**　按题号保存代码、暴力和生成器，按专题整理模板，在 Obsidian 记录建模、证明、复杂度、错因和同类题。未公开赛题与个人训练记录适合放在私有仓库。

### 练习与查询

- ★★★★★ **首选仓库** [pcottle/learnGitBranching](https://github.com/pcottle/learnGitBranching) — 用提交图演示分支、合并和变基。
- ★★★★★ [Learn Git Branching 中文版](https://learngitbranching.js.org/?locale=zh_CN) — 在线练习 HEAD、rebase 和 cherry-pick。
- ★★★★★ [k88hudson/git-flight-rules](https://github.com/k88hudson/git-flight-rules) — 按误操作场景查找补救方法。
- ★★★★★ [Git Flight Rules 中文版](https://github.com/k88hudson/git-flight-rules/blob/master/README_zh-CN.md) — 查提交错分支等问题。
- ★★★★ [progit/progit2-zh](https://github.com/progit/progit2-zh) — 《Pro Git》中文译本源码。
- ★★★★ [github/gitignore](https://github.com/github/gitignore) — 各种语言的忽略规则，按需选用 C++ 模板。
- ★★★★ [skills/resolve-merge-conflicts](https://github.com/skills/resolve-merge-conflicts) — GitHub 官方冲突解决练习。
- ★★★★ [GitHub Desktop](https://github.com/apps/desktop) — 图形界面查看差异、提交和同步。
- ★★★★ [GitHub](https://github.com/) — 登录、查看关注动态与仓库。
- ★★★ [新建仓库](https://github.com/new) — 需要登录，练习时可选 Private。
- ★★★★ [官方入门](https://docs.github.com/zh/get-started/using-github/hello-world) — 跟着练习分支、提交与 PR。
- ★★★ [上传文件](https://docs.github.com/zh/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) — 网页上传步骤与限制。
- ★★★ [下载源码](https://docs.github.com/zh/repositories/working-with-files/using-files/downloading-source-code-archives) — 下载分支或标签的快照。
- ★★★ [探索项目](https://docs.github.com/zh/get-started/exploring-projects-on-github/discovering-projects-on-github) — 利用推荐、主题和收藏发现仓库。
- ★★★★★ **优先 Follow** [Peter Cottle @pcottle](https://github.com/pcottle) — 用交互式提交图解释分支和历史改写。

## macOS 与终端

- ★★★★ [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac) — 按功能浏览 Mac 软件。
- ★★★★ [Homebrew/brew](https://github.com/Homebrew/brew) — 安装和更新开发工具。
- ★★★★ [rxhanson/Rectangle](https://github.com/rxhanson/Rectangle) — 用快捷键整理编辑器和终端窗口。
- ★★★ [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) — 管理 Zsh 插件与提示符。
- ★★★★★ [tldr-pages/tldr](https://github.com/tldr-pages/tldr) — 按命令查常用示例。
- ★★★★ [jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line) — 命令行技巧与中文译本。
- ★★★★ [sharkdp/bat](https://github.com/sharkdp/bat) — 带语法高亮的文件预览。
- ★★★★ [sharkdp/fd](https://github.com/sharkdp/fd) — 按文件名快速搜索。
- ★★★★★ **首选仓库** [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) — 递归搜索代码内容，命令名为 rg。
- ★★★★ [junegunn/fzf](https://github.com/junegunn/fzf) — 用模糊匹配筛选文件和历史命令。
- ★★★ [eza-community/eza](https://github.com/eza-community/eza) — 带目录树和 Git 状态的文件列表。
- ★★★★ [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) — 在终端中浏览差异、暂存文件和切换分支。
- ★★★★★ **优先 Follow** [Andrew Gallant @BurntSushi](https://github.com/BurntSushi) — 关注 ripgrep 的搜索性能与正则表达式实现。

在代码仓库根目录试试以下命令，需安装 ripgrep。

```bash
rg 'lowbit' -g '*.cpp'          # 搜索树状数组实现
rg -i 'tarjan' -g '*.cpp'       # 忽略大小写
rg -l '__int128' -g '*.cpp'     # 只列文件名
```

## Obsidian 与知识管理

- ★★★★ [Vinzent03/obsidian-git](https://github.com/Vinzent03/obsidian-git) — 在库中提交和同步笔记，换设备前先确认已推送。
- ★★★★★ **首选仓库** [blacksmithgu/obsidian-dataview](https://github.com/blacksmithgu/obsidian-dataview) — 按属性自动汇总题解。
- ★★★★★ [SilentVoid13/Templater](https://github.com/SilentVoid13/Templater) — 自动填充题号、日期等模板字段。
- ★★★★ [obsidian-tasks-group/obsidian-tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) — 管理待补题目与重复复习任务。
- ★★★★ [zsviczian/obsidian-excalidraw-plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin) — 在笔记里手绘图论和数据结构示意图。
- ★★★ [jackyzha0/quartz](https://github.com/jackyzha0/quartz) — 把筛选后的公开笔记构建为静态网站。
- ★★★★★ **优先 Follow** [Tres Brenan @blacksmithgu](https://github.com/blacksmithgu) — 关注 Dataview 的查询语法与笔记索引。

**按专题生成复习表**　给题解添加属性 `algorithm: 莫比乌斯反演`、`status: 待复习` 和日期属性 `review`。启用 Dataview 后，以下查询会按复习日期排列同类题。

```dataview
TABLE algorithm AS "专题", status AS "状态", review AS "复习日期"
FROM "OI"
WHERE algorithm = "莫比乌斯反演"
SORT review ASC
```

## 发现开源项目

- ★★★★★ **优先 Follow** [Sindre Sorhus @sindresorhus](https://github.com/sindresorhus) — 开源工具和 Awesome 资源索引。
- ★★★★★ **首选仓库** [sindresorhus/awesome](https://github.com/sindresorhus/awesome) — 按主题检索其他精选清单。
- ★★★★ [521xueweihan/HelloGitHub](https://github.com/521xueweihan/HelloGitHub) — 中文开源项目月刊。
- ★★★★ [HelloGitHub 网站](https://hellogithub.com/) — 按领域浏览项目介绍。
- ★★★★ [ruanyf/weekly](https://github.com/ruanyf/weekly) — 阮一峰的科技爱好者周刊。
- ★★★★ [public-apis/public-apis](https://github.com/public-apis/public-apis) — 按类别查找可供练手的 API。
- ★★★ [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) — 在线手绘白板的源码。
- ★★★ [3b1b/manim](https://github.com/3b1b/manim) — 3Blue1Brown 使用的动画引擎，和社区版的接口有差异。
- ★★★★ [microsoft/vscode](https://github.com/microsoft/vscode) — 阅读编辑器核心实现。
- ★★★ [torvalds/linux](https://github.com/torvalds/linux) — Linux 内核源码，可按子系统探索。
- ★★★★ [github/opensource.guide](https://github.com/github/opensource.guide) — 开源项目贡献与维护指南。
- ★★★★ [Trending](https://github.com/trending) — 近期热门项目。
- ★★★ [Trending C++](https://github.com/trending/cpp) — 限定 C++ 的热门项目。
- ★★★ [Explore](https://github.com/explore) — 根据兴趣探索仓库。
- ★★★★ [Competitive Programming](https://github.com/topics/competitive-programming) — 竞赛模板与工具。
- ★★★★ [Algorithms](https://github.com/topics/algorithms) — 算法实现与教学。
- ★★★★ [Mathematics](https://github.com/topics/mathematics) — 数学计算与可视化。

> [!info] 访问提示
> 三个 GitHub Topics 页面在批量访问时可能返回 429。稍后再试，或在 GitHub 的 Repositories 搜索框输入 `topic:competitive-programming`、`topic:algorithms` 或 `topic:mathematics`。

## 跨学科学习路线

| 目标 | 建议顺序 | 可以完成的小实验 |
| --- | --- | --- |
| OI 模板与对拍 | OI Wiki → CP-Algorithms → KACTL → testlib | 写暴力和优化解，对同一批随机输入比较输出，保留失败样例与种子。 |
| 数学直觉 | 线性代数的本质 → SVD → 傅里叶变换 | 画 Mandelbrot 集，或观察增加傅里叶项数后曲线怎样逼近方波。 |
| 形式化证明 | Natural Number Game → Mathematics in Lean → mathlib4 | 先在游戏中证明加法交换律，再查库中的 `Nat.add_comm`。 |
| 计算物理 | N 体模拟 → 一维扩散 → 二维流体 | 先实现每步 $O(n^2)$ 的直接求和，再比较 Barnes–Hut 近似的误差与耗时。 |
| 神经网络 | micrograd → 动手学深度学习 → 手写数字识别 | 用 C++ 实现标量自动求导，测试同一个变量被多次引用时梯度是否累加。 |
| 大模型 | makemore → minbpe → Attention → nanoGPT → nanochat | 用小词表预测下一个字符，先跑推理，再研究预训练和微调。 |
| 科学 AI | 微积分 → 微分方程 → DeepXDE | 对比弹簧振子的解析解、数值解和神经网络近似。 |

### 三个可以手算的检查点

1. **反向传播**　$z=xy+x$ 中，$x$ 沿两条路径影响结果，所以 $\partial z/\partial x=y+1$。漏掉加法分支，梯度就会少 1。
2. **自注意力**　$\mathrm{softmax}(QK^\top/\sqrt{d_k})V$ 中，若有 $n$ 个 token，单头的 $Q,K$ 都是 $n\times d_k$，则分数矩阵是 $n\times n$。按行做 softmax 后，每行权重之和应为 1。
3. **物理约束**　设 $m,k>0$，弹簧满足 $mx''+kx=0$，初值为 $x(0)=1,\ x'(0)=0$。把方程残差的均方与两项初值误差的平方相加作为损失。用 $x(t)=\cos(\sqrt{k/m}\,t)$ 检查预测误差。
