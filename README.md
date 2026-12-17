# ⚡ KernelFrontier

**真正值得攻关的科学问题**

异构硬件 Kernel 优化 × Agentic 算子研发 —— 一份开放前沿问题清单，按日期卡片式维护、持续追加。

> 主线：从「优化经验能否跨硬件迁移」→「Agent 能否自主生成 Kernel」→「模型-算子-编译器如何联合优化」，最终收敛到「Agent 的自我改进是否可验证」。

---

## 卡片索引

<div style="border:1px solid #d0d7de; border-radius:12px; background:#f6f8fa; padding:14px 18px; margin:14px 0;">
  <div style="font-weight:700; color:#1f2328; font-size:14.5px;">📑 目录</div>
  <div style="color:#57606a; font-size:12.5px; margin-top:2px;">点击任意条目，跳转到对应卡片 ↓</div>
<a href="#user-content-card-01" style="text-decoration:none; display:block;">
    <div style="border:1px solid #d8dee4; border-left:4px solid #0969da; background:#ffffff; border-radius:8px; padding:9px 14px; margin:8px 0;">
      <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
        <span style="font-weight:700; color:#0969da; font-size:14px; white-space:nowrap;">卡片 #01</span>
        <span style="color:#57606a; font-size:12.5px; white-space:nowrap;">2026-12-15 · 周二</span>
        <span style="flex:1;"></span>
        <span style="color:#1f2328; font-size:13px; font-weight:600;">Q1 — Q4 · 4 问</span>
        <span style="color:#0969da; font-size:14px; font-weight:700;">→</span>
      </div>
      <div style="color:#57606a; font-size:12.5px; margin-top:3px;">主线问题：Kernel 优化可迁移性 / 多级抽象自主生成 / 模型-算子-编译器联合优化 / RSI 可验证性</div>
    </div>
  </a>
<a href="#user-content-card-02" style="text-decoration:none; display:block;">
    <div style="border:1px solid #d8dee4; border-left:4px solid #0969da; background:#ffffff; border-radius:8px; padding:9px 14px; margin:8px 0;">
      <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
        <span style="font-weight:700; color:#0969da; font-size:14px; white-space:nowrap;">卡片 #02</span>
        <span style="color:#57606a; font-size:12.5px; white-space:nowrap;">2026-12-16 · 周三</span>
        <span style="flex:1;"></span>
        <span style="color:#1f2328; font-size:13px; font-weight:600;">Q5 — Q10 · 6 问</span>
        <span style="color:#0969da; font-size:14px; font-weight:700;">→</span>
      </div>
      <div style="color:#57606a; font-size:12.5px; margin-top:3px;">新结构适配（超越标准 Transformer）+ 五项前沿方向：FuseFlow / KVCC / BraidKV / Dual-Column TP / Unison</div>
    </div>
  </a>
<a href="#user-content-card-03" style="text-decoration:none; display:block;">
    <div style="border:1px solid #d8dee4; border-left:4px solid #0969da; background:#ffffff; border-radius:8px; padding:9px 14px; margin:8px 0;">
      <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
        <span style="font-weight:700; color:#0969da; font-size:14px; white-space:nowrap;">卡片 #03</span>
        <span style="color:#57606a; font-size:12.5px; white-space:nowrap;">2026-12-17 · 周四</span>
        <span style="flex:1;"></span>
        <span style="color:#1f2328; font-size:13px; font-weight:600;">Q11 · 1 问</span>
        <span style="color:#0969da; font-size:14px; font-weight:700;">→</span>
      </div>
      <div style="color:#57606a; font-size:12.5px; margin-top:3px;">RSI 实验资源调度算法（原创研究设计，含目标函数 / 算法选型 / 评价指标）</div>
    </div>
  </a>
</div>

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

<div id="card-01" style="border:1px solid #d0d7de; border-left:5px solid #0969da; border-radius:12px; background:#f6f8fa; padding:18px 20px 20px; margin:22px 0;">

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px; margin:0 0 12px;">
  <span style="display:inline-block; background:#0969da; color:#ffffff; font-weight:700; font-size:14px; padding:4px 14px; border-radius:20px;">2026-12-15 · 周二</span>
  <span style="color:#57606a; font-size:13px;">卡片 #01 · 4 个问题</span>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q1</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">异构硬件下 Kernel 优化策略的可迁移性</span></div>
      <div style="margin-top:8px; color:#24292f; font-size:14.5px; line-height:1.8;">NVIDIA 上的优化经验如何转化为昇腾、沐曦、摩尔线程上的有效优化，而非简单复制代码？</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">异构硬件</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">性能迁移</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">昇腾 / 沐曦 / 摩尔线程</span>
      </div>
    </div>
  </div>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q2</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">多级抽象下的 Kernel 自主生成</span></div>
      <div style="margin-top:8px; color:#24292f; font-size:14.5px; line-height:1.8;">Agent 如何根据硬件能力、算子复杂度、性能目标，自动选择 DSL 或原生 Kernel？</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">多级抽象</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">Agent 自主生成</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">DSL / 原生 Kernel</span>
      </div>
    </div>
  </div>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q3</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">模型、Kernel、编译器联合优化</span></div>
      <div style="margin-top:8px; color:#24292f; font-size:14.5px; line-height:1.8;">如何避免模型结构、编译参数、Kernel 实现分别独立优化，导致全局性能并非最优？</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">联合优化</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">模型-算子-编译器</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">全局最优</span>
      </div>
    </div>
  </div>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q4</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">RSI 改进的可验证性</span></div>
      <div style="margin-top:8px; color:#24292f; font-size:14.5px; line-height:1.8;">如何证明 Agent 确实提高了自身优化能力，而不仅仅是记住某个模型、Shape 和 GPU 的特殊参数？</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">RSI</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">可验证性</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">泛化 vs 记忆</span>
      </div>
    </div>
  </div>
</div>

</div>

<div id="card-02" style="border:1px solid #d0d7de; border-left:5px solid #0969da; border-radius:12px; background:#f6f8fa; padding:18px 20px 20px; margin:22px 0;">

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px; margin:0 0 12px;">
  <span style="display:inline-block; background:#0969da; color:#ffffff; font-weight:700; font-size:14px; padding:4px 14px; border-radius:20px;">2026-12-16 · 周三</span>
  <span style="color:#57606a; font-size:13px;">卡片 #02 · 6 个问题</span>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q5</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">统一适配层如何承接新模型结构的异构计算模式</span></div>
      <div style="margin-top:8px; color:#57606a; font-size:13.5px; line-height:1.7;">vLLM v0.35.0 于 12 月 8 日发布，新增或增强了 Kimi K3.1 Pro、腾讯 HY4、Inkling 2、Nemotron Shortcut、Nemotron Diffusion 等模型支持，同时扩展了推测解码和异构 GPU 适配。</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">这说明统一模型适配层不能只围绕标准 Transformer 构建，还需要支持：</div>
      <table style="border-collapse:collapse; width:100%; margin:8px 0 4px; font-size:13.5px;">
        <thead><tr><th style="border:1px solid #d8dee4; background:#f6f8fa; padding:6px 10px; text-align:left; color:#1f2328; font-weight:700;">模型结构类型</th><th style="border:1px solid #d8dee4; background:#f6f8fa; padding:6px 10px; text-align:left; color:#1f2328; font-weight:700;">对底层计算的要求</th></tr></thead>
        <tbody><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">稀疏 Attention</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">动态索引与不规则访存</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">线性 Attention</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">递归状态更新</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">混合 Attention</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">多种状态和缓存机制</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">MoE</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">动态路由、Grouped GEMM、通信</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Diffusion LLM</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">多轮并行去噪计算</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">MTP 与推测解码</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">多 Token 预测和验证</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">多模态模型</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">多类型计算图与动态 Shape</td></tr></tbody>
      </table>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">异构计算模式</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">统一模型适配层</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">超越标准 Transformer</span>
      </div>
    </div>
  </div>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q6</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">FuseFlow：通用 Mega Kernel 计算通信融合</span></div>
      <div style="color:#57606a; font-size:12.5px; margin-top:2px;">FuseFlow: Mega Kernel system for General and Efficient Computation and Communication Overlapping</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">核心研究方向是将计算和通信纳入更统一的 Mega Kernel 执行机制。</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">对于国产 GPU，尤其值得研究：</div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">1</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">MoE 路由、数据分发与专家计算的融合；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">2</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">跨 GPU 通信与片上计算的流水；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">3</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">Kernel 内部通信原语；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">4</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">通信与计算资源竞争；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">5</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">硬件拓扑感知的融合策略。</span>
          </div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">计算通信融合</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">Mega Kernel</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">国产 GPU</span>
      </div>
    </div>
  </div>
</div>
<div style="margin-top:8px; color:#57606a; font-size:13.5px; line-height:1.7;">建议将 FuseFlow 与摩尔线程 MCCL 设备端通信、昇腾 UDMA 及 DeepEP 相关实现进行对比研究。</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q7</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">KVCC：KV Cache 优化编译</span></div>
      <div style="color:#57606a; font-size:12.5px; margin-top:2px;">KVCC: Compiling KV Cache Optimizations into Production Inference Engines</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">这项研究的标题揭示了一个非常有价值的方向：将 KV Cache 优化从手工修改推理引擎，转变为编译驱动的优化过程。</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">对于推理 RSI 而言，潜在价值在于 Agent 不必为每一种缓存策略重新修改整个推理引擎，而可以生成受约束的优化表达，再通过编译器转化为具体执行逻辑。</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">编译驱动</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">KV Cache 优化</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">推理 RSI</span>
      </div>
    </div>
  </div>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q8</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">BraidKV：带宽需求感知的 KV Cache 放置</span></div>
      <div style="color:#57606a; font-size:12.5px; margin-top:2px;">BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">智能体工作负载具有长上下文、多轮调用、前缀共享和突发访问等特点。</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">建议重点研究 KV Cache 的访问热度、带宽需求和存储层次之间的联合优化，而不仅是缓存容量管理。</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">带宽感知</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">KV Cache 放置</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">Agentic Serving</span>
      </div>
    </div>
  </div>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q9</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">Dual-Column Tensor Parallelism</span></div>
      <div style="color:#57606a; font-size:12.5px; margin-top:2px;">MoE 推理的张量并行方式重新设计（Dual-Column Tensor Parallelism for MoE Inference）</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">值得关注 MoE 模型张量并行方式的重新设计，特别是不同 GPU 通信带宽与矩阵计算能力下的并行策略选择。</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">张量并行</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">MoE 推理</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">通信带宽</span>
      </div>
    </div>
  </div>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q10</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">Unison：SLO 驱动的带宽调度</span></div>
      <div style="color:#57606a; font-size:12.5px; margin-top:2px;">Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">值得结合算力调度平台研究：如何将推理请求的延迟目标与带宽资源调度建立直接联系。</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">SLO 调度</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">带宽资源</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">弹性 LLM 服务</span>
      </div>
    </div>
  </div>
</div>

</div>

<div id="card-03" style="border:1px solid #d0d7de; border-left:5px solid #0969da; border-radius:12px; background:#f6f8fa; padding:18px 20px 20px; margin:22px 0;">

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px; margin:0 0 12px;">
  <span style="display:inline-block; background:#0969da; color:#ffffff; font-weight:700; font-size:14px; padding:4px 14px; border-radius:20px;">2026-12-17 · 周四</span>
  <span style="color:#57606a; font-size:13px;">卡片 #03 · 1 个问题</span>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q11</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">RSI 实验资源调度算法</span></div>
      <div style="color:#57606a; font-size:12.5px; margin-top:2px;">建议开展的原创研究（可与现有算力管理平台产品直接结合）</div>
<div style="margin:16px 0 6px; color:#0969da; font-weight:700; font-size:13.5px; letter-spacing:0.5px;">◆ 1. 科学问题</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.9;">在异构 GPU 集群中，如何联合优化 <b>Agent 探索、候选方案验证、GPU 驻留状态复用和优化知识迁移</b>，使有限算力资源产生最大的有效研发收益？</div>
      <div style="margin-top:6px; color:#57606a; font-size:13.5px; line-height:1.7;">传统调度优化通常追求作业完成时间、吞吐或资源利用率。<br>RSI 调度则可以进一步追求：<b>单位 GPU 时间内经过验证的有效优化收益</b>。</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; font-weight:600;">定义目标函数：</div>
      <pre style="margin-top:6px; background:#f6f8fa; border:1px solid #d8dee4; border-radius:8px; padding:12px 14px; font-size:12.5px; line-height:1.6; color:#24292f; overflow-x:auto;">\[
\max_{\pi}
\frac{\sum_{i=1}^{N}w_i\Delta_i V_i}
{\sum_{i=1}^{N}C_i^{GPU}}
\]</pre>
      <div style="margin-top:6px; color:#57606a; font-size:12px;">（LaTeX 源码，可在支持 MathJax 的阅读器中渲染）</div>
      <div style="margin-top:8px;">
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">1</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">Δ_i：第 i 项优化产生的性能收益；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">2</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">V_i：是否通过独立验证；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">3</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">w_i：优化收益的业务权重；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">4</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">C_i^GPU：实验消耗的 GPU 时间；</span>
          </div>
          <div style="display:flex; gap:10px; align-items:baseline; margin:7px 0;">
            <span style="flex:0 0 auto; width:22px; height:22px; line-height:22px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:12px;">5</span>
            <span style="color:#24292f; font-size:14px; line-height:1.7;">π：实验调度与资源分配策略。</span>
          </div>
      </div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">进一步加入模型质量、数值正确性、版本依赖、硬件兼容性和实验预算约束。</div>
<div style="margin:16px 0 6px; color:#0969da; font-weight:700; font-size:13.5px; letter-spacing:0.5px;">◆ 2. 建议采用的优化算法</div>
      <table style="border-collapse:collapse; width:100%; margin:8px 0 4px; font-size:13.5px;">
        <thead><tr><th style="border:1px solid #d8dee4; background:#f6f8fa; padding:6px 10px; text-align:left; color:#1f2328; font-weight:700;">算法</th><th style="border:1px solid #d8dee4; background:#f6f8fa; padding:6px 10px; text-align:left; color:#1f2328; font-weight:700;">适用环节</th></tr></thead>
        <tbody><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Contextual Bandit</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">自主选择优化方向</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Bayesian Optimization</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Kernel 参数搜索</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">UCB</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">实验收益与探索平衡</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">DAG Scheduling</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">候选方案依赖调度</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Bin Packing</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">GPU 实验资源分配</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Affinity Scheduling</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">驻留模型与引擎复用</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Pareto Optimization</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">多目标性能优化</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Meta-Learning</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">跨 GPU 优化经验迁移</td></tr></tbody>
      </table>
<div style="margin:16px 0 6px; color:#0969da; font-weight:700; font-size:13.5px; letter-spacing:0.5px;">◆ 3. 实验评价指标</div>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">建议重点评价以下指标，而不是仅仅比较最终 Kernel 加速比：</div>
      <table style="border-collapse:collapse; width:100%; margin:8px 0 4px; font-size:13.5px;">
        <thead><tr><th style="border:1px solid #d8dee4; background:#f6f8fa; padding:6px 10px; text-align:left; color:#1f2328; font-weight:700;">指标</th><th style="border:1px solid #d8dee4; background:#f6f8fa; padding:6px 10px; text-align:left; color:#1f2328; font-weight:700;">衡量价值</th></tr></thead>
        <tbody><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Validated Gain/GPU-hour</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">单位 GPU 时间有效优化收益</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Time-to-Target</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">达到目标性能所需时间</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">GPU Occupancy</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">GPU 实验资源利用</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Warm Reuse Rate</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">驻留环境复用率</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Duplicate Exploration Rate</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Agent 重复探索比例</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Cross-GPU Transfer Gain</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">跨芯片经验迁移收益</td></tr><tr><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Improver Gain</td><td style="border:1px solid #d8dee4; padding:6px 10px; color:#24292f;">Agent 自身优化能力提升</td></tr></tbody>
      </table>
      <div style="margin-top:8px; color:#24292f; font-size:14px; line-height:1.8;">其中，<b>Validated Gain/GPU-hour</b> 非常适合作为 RSI 实验调度的核心研究指标。</div>
    </div>
  </div>
</div>

</div>

---

## 维护约定（不断追加）

1. 每个自然日一张卡片；同一天的新问题直接追加进当日卡片，不另开卡片。
2. 问题全局连续编号（Q1, Q2, Q3, …），编号一经分配不复用。
3. 新卡片按时间顺序追加在「科学问题卡片」区末尾，并在顶部「卡片索引」登记。
4. 每个问题至少包含：标题 + 问题陈述；建议补充 背景 / 攻关方向 / 评估标准。
5. 追加模板：复制下方代码块内容到卡片区末尾，替换日期与内容即可，样式自动与已有卡片一致。

```html
<!-- 新卡片模板：将整块复制到「科学问题卡片」区末尾，替换日期 / 卡片号 / 问题内容；并给最外层 div 加 id="card-NN"（NN=下一个卡片编号）以支持目录跳转 -->
<div style="border:1px solid #d0d7de; border-left:5px solid #0969da; border-radius:12px; background:#f6f8fa; padding:18px 20px 20px; margin:22px 0;">

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px; margin:0 0 12px;">
  <span style="display:inline-block; background:#0969da; color:#ffffff; font-weight:700; font-size:14px; padding:4px 14px; border-radius:20px;">YYYY-MM-DD · 星期X</span>
  <span style="color:#57606a; font-size:13px;">卡片 #NN · N 个问题</span>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">QN</span>
    <div style="flex:1; min-width:260px;">
      <div style="display:flex; align-items:center; gap:8px; margin:2px 0 0;"><span style="display:inline-block; flex:0 0 auto; width:4px; height:18px; border-radius:2px; background:#0969da;"></span><span style="font-weight:800; font-size:17px; color:#1f2328; line-height:1.5;">问题标题</span></div>
      <div style="margin-top:8px; color:#24292f; font-size:14.5px; line-height:1.8;">问题陈述……</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">标签1</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">标签2</span>
      </div>
    </div>
  </div>
</div>

</div>
```

---

## 状态

- 最近追加：2026-12-17（卡片 #03 · 1 个问题）
- 累计问题：Q1 — Q11（共 11 问）
