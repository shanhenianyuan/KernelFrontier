# ⚡ KernelFrontier

**真正值得攻关的科学问题**

异构硬件 Kernel 优化 × Agentic 算子研发 —— 一份开放前沿问题清单，按日期卡片式维护、持续追加。

> 主线：从「优化经验能否跨硬件迁移」→「Agent 能否自主生成 Kernel」→「模型-算子-编译器如何联合优化」，最终收敛到「Agent 的自我改进是否可验证」。

---

## 卡片索引

**📑 目录** —— 点击跳转到对应卡片

- **卡片 #01** · 2026-12-15 · Q1 — Q4 · 4 问 —— [跳转](#user-content-card-01)
- **卡片 #02** · 2026-12-16 · Q5 — Q10 · 6 问 —— [跳转](#user-content-card-02)
- **卡片 #03** · 2026-12-17 · Q11 · 1 问 —— [跳转](#user-content-card-03)

---

## 全景

| 编号 | 科学问题 | 定位 |
|------|----------|------|
| Q1 | 异构硬件下 Kernel 优化策略的可迁移性 | 横向 · 经验跨硬件迁移 |
| Q2 | 多级抽象下的 Kernel 自主生成 | 纵向 · Agent 自主生成 |
| Q3 | 模型、Kernel、编译器联合优化 | 立体 · 全局协同最优 |
| Q4 | RSI 改进的可验证性 | 元层 · 自我改进可证 |
| Q5 | 统一适配层对异构计算模式的覆盖 | 结构侧 · 超越标准 Transformer |
| Q6 | FuseFlow：通用 Mega Kernel 计算通信融合 | 融合侧 · 计算通信一体化 |
| Q7 | KVCC：KV Cache 优化编译 | 编译侧 · 缓存优化自动化 |
| Q8 | BraidKV：带宽需求感知的 KV Cache 放置 | 存储侧 · 带宽×放置联合优化 |
| Q9 | Dual-Column Tensor Parallelism（MoE） | 并行侧 · 通信带宽感知 TP |
| Q10 | Unison：SLO 驱动的带宽调度 | 调度侧 · 延迟×带宽直连 |
| Q11 | RSI 实验资源调度算法（原创研究设计） | 调度侧 · 有效研发收益最大化 |

---

## 科学问题卡片

<a id="card-01"></a>

### 📆 2026-12-15 · 卡片 #01 · 周二

> **Q1 · 异构硬件下 Kernel 优化策略的可迁移性**
>
> NVIDIA 上的优化经验如何转化为昇腾、沐曦、摩尔线程上的有效优化，而非简单复制代码？
>
> 标签：`异构硬件` · `性能迁移` · `昇腾 / 沐曦 / 摩尔线程`

> **Q2 · 多级抽象下的 Kernel 自主生成**
>
> Agent 如何根据硬件能力、算子复杂度、性能目标，自动选择 DSL 或原生 Kernel？
>
> 标签：`多级抽象` · `Agent 自主生成` · `DSL / 原生 Kernel`

> **Q3 · 模型、Kernel、编译器联合优化**
>
> 如何避免模型结构、编译参数、Kernel 实现分别独立优化，导致全局性能并非最优？
>
> 标签：`联合优化` · `模型-算子-编译器` · `全局最优`

> **Q4 · RSI 改进的可验证性**
>
> 如何证明 Agent 确实提高了自身优化能力，而不仅仅是记住某个模型、Shape 和 GPU 的特殊参数？
>
> 标签：`RSI` · `可验证性` · `泛化 vs 记忆`

<a id="card-02"></a>

### 📆 2026-12-16 · 卡片 #02 · 周三

> **Q5 · 统一适配层如何承接新模型结构的异构计算模式**
>
> vLLM v0.35.0 于 12 月 8 日发布，新增或增强了 Kimi K3.1 Pro、腾讯 HY4、Inkling 2、Nemotron Shortcut、Nemotron Diffusion 等模型支持，同时扩展了推测解码和异构 GPU 适配。
>
> 这说明统一模型适配层不能只围绕标准 Transformer 构建，还需要支持：
>
> | 模型结构类型 | 对底层计算的要求 |
> |---|---|
> | 稀疏 Attention | 动态索引与不规则访存 |
> | 线性 Attention | 递归状态更新 |
> | 混合 Attention | 多种状态和缓存机制 |
> | MoE | 动态路由、Grouped GEMM、通信 |
> | Diffusion LLM | 多轮并行去噪计算 |
> | MTP 与推测解码 | 多 Token 预测和验证 |
> | 多模态模型 | 多类型计算图与动态 Shape |
>
> 标签：`异构计算模式` · `统一模型适配层` · `超越标准 Transformer`

> **Q6 · FuseFlow：通用 Mega Kernel 计算通信融合**
>
> *FuseFlow: Mega Kernel system for General and Efficient Computation and Communication Overlapping*
>
> 核心研究方向是将计算和通信纳入更统一的 Mega Kernel 执行机制。
>
> 对于国产 GPU，尤其值得研究：
>
> 1. MoE 路由、数据分发与专家计算的融合；
> 2. 跨 GPU 通信与片上计算的流水；
> 3. Kernel 内部通信原语；
> 4. 通信与计算资源竞争；
> 5. 硬件拓扑感知的融合策略。
>
> 建议将 FuseFlow 与摩尔线程 MCCL 设备端通信、昇腾 UDMA 及 DeepEP 相关实现进行对比研究。
>
> 标签：`计算通信融合` · `Mega Kernel` · `国产 GPU`

> **Q7 · KVCC：KV Cache 优化编译**
>
> *KVCC: Compiling KV Cache Optimizations into Production Inference Engines*
>
> 这项研究的标题揭示了一个非常有价值的方向：将 KV Cache 优化从手工修改推理引擎，转变为编译驱动的优化过程。
>
> 对于推理 RSI 而言，潜在价值在于 Agent 不必为每一种缓存策略重新修改整个推理引擎，而可以生成受约束的优化表达，再通过编译器转化为具体执行逻辑。
>
> 标签：`编译驱动` · `KV Cache 优化` · `推理 RSI`

> **Q8 · BraidKV：带宽需求感知的 KV Cache 放置**
>
> *BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving*
>
> 智能体工作负载具有长上下文、多轮调用、前缀共享和突发访问等特点。
>
> 建议重点研究 KV Cache 的访问热度、带宽需求和存储层次之间的联合优化，而不仅是缓存容量管理。
>
> 标签：`带宽感知` · `KV Cache 放置` · `Agentic Serving`

> **Q9 · Dual-Column Tensor Parallelism**
>
> *MoE 推理的张量并行方式重新设计（Dual-Column Tensor Parallelism for MoE Inference）*
>
> 值得关注 MoE 模型张量并行方式的重新设计，特别是不同 GPU 通信带宽与矩阵计算能力下的并行策略选择。
>
> 标签：`张量并行` · `MoE 推理` · `通信带宽`

> **Q10 · Unison：SLO 驱动的带宽调度**
>
> *Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving*
>
> 值得结合算力调度平台研究：如何将推理请求的延迟目标与带宽资源调度建立直接联系。
>
> 标签：`SLO 调度` · `带宽资源` · `弹性 LLM 服务`

<a id="card-03"></a>

### 📆 2026-12-17 · 卡片 #03 · 周四

> **Q11 · RSI 实验资源调度算法**
>
> *建议开展的原创研究（可与现有算力管理平台产品直接结合）*
>
> **◆ 1. 科学问题**
>
> 在异构 GPU 集群中，如何联合优化 **Agent 探索、候选方案验证、GPU 驻留状态复用和优化知识迁移**，使有限算力资源产生最大的有效研发收益？
>
> 传统调度优化通常追求作业完成时间、吞吐或资源利用率。
>
> RSI 调度则可以进一步追求：**单位 GPU 时间内经过验证的有效优化收益**。
>
> **定义目标函数：**
>
> ```
> \[
> \max_{\pi}
> \frac{\sum_{i=1}^{N}w_i\Delta_i V_i}
> {\sum_{i=1}^{N}C_i^{GPU}}
> \]
> ```
>
> 1. Δ_i：第 i 项优化产生的性能收益；
> 2. V_i：是否通过独立验证；
> 3. w_i：优化收益的业务权重；
> 4. C_i^GPU：实验消耗的 GPU 时间；
> 5. π：实验调度与资源分配策略。
>
> 进一步加入模型质量、数值正确性、版本依赖、硬件兼容性和实验预算约束。
>
> **◆ 2. 建议采用的优化算法**
>
> | 算法 | 适用环节 |
> |---|---|
> | Contextual Bandit | 自主选择优化方向 |
> | Bayesian Optimization | Kernel 参数搜索 |
> | UCB | 实验收益与探索平衡 |
> | DAG Scheduling | 候选方案依赖调度 |
> | Bin Packing | GPU 实验资源分配 |
> | Affinity Scheduling | 驻留模型与引擎复用 |
> | Pareto Optimization | 多目标性能优化 |
> | Meta-Learning | 跨 GPU 优化经验迁移 |
>
> **◆ 3. 实验评价指标**
>
> 建议重点评价以下指标，而不是仅仅比较最终 Kernel 加速比：
>
> | 指标 | 衡量价值 |
> |---|---|
> | Validated Gain/GPU-hour | 单位 GPU 时间有效优化收益 |
> | Time-to-Target | 达到目标性能所需时间 |
> | GPU Occupancy | GPU 实验资源利用 |
> | Warm Reuse Rate | 驻留环境复用率 |
> | Duplicate Exploration Rate | Agent 重复探索比例 |
> | Cross-GPU Transfer Gain | 跨芯片经验迁移收益 |
> | Improver Gain | Agent 自身优化能力提升 |
>
> 其中，**Validated Gain/GPU-hour** 非常适合作为 RSI 实验调度的核心研究指标。
>
> 标签：`调度算法` · `有效研发收益` · `GPU 时间`

---

## 维护约定（不断追加）

1. 每个自然日一张卡片；同一天的新问题直接追加进当日卡片，不另开卡片。
2. 问题全局连续编号（Q1, Q2, Q3, …），编号一经分配不复用。
3. 新卡片按时间顺序追加在「科学问题卡片」区末尾，并在顶部「卡片索引」登记一行目录条目。
4. 每个问题至少包含：标题 + 问题陈述；建议补充 背景 / 攻关方向 / 评估标准。
5. 追加模板：复制下方内容到卡片区末尾（并把 `<a id="card-NN"></a>` 中的 NN 改为下一个卡片编号）：
```markdown
<a id="card-NN"></a>

### 📆 YYYY-MM-DD · 卡片 #NN · 星期X

> **QN · 问题标题**
>
> 问题陈述……
>
> 标签：`标签1` · `标签2`
```

---

## 状态

- 最近追加：2026-12-17（卡片 #03 · 1 个问题）
- 累计问题：Q1 — Q11（共 11 问）
