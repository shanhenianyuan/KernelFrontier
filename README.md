# ⚡ KernelFrontier

**真正值得攻关的科学问题**

异构硬件 Kernel 优化 × Agentic 算子研发 —— 一份开放前沿问题清单，按日期卡片式维护、持续追加。

> 主线：从「优化经验能否跨硬件迁移」→「Agent 能否自主生成 Kernel」→「模型-算子-编译器如何联合优化」，最终收敛到「Agent 的自我改进是否可验证」。

---

## 卡片索引

| 卡片 | 日期 | 星期 | 问题 | 数量 |
|------|-----------|------|-----------|------|
| #01 | 2026-12-15 | 周二 | Q1 — Q4 | 4 |

## 全景

| 编号 | 科学问题 | 定位 |
|------|----------|------|
| Q1 | 异构硬件下 Kernel 优化策略的可迁移性 | 横向 · 经验跨硬件迁移 |
| Q2 | 多级抽象下的 Kernel 自主生成 | 纵向 · Agent 自主生成 |
| Q3 | 模型、Kernel、编译器联合优化 | 立体 · 全局协同最优 |
| Q4 | RSI 改进的可验证性 | 元层 · 自我改进可证 |

---

## 科学问题卡片

<div style="border:1px solid #d0d7de; border-left:5px solid #0969da; border-radius:12px; background:#f6f8fa; padding:18px 20px 20px; margin:22px 0;">

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px; margin:0 0 12px;">
  <span style="display:inline-block; background:#0969da; color:#ffffff; font-weight:700; font-size:14px; padding:4px 14px; border-radius:20px;">2026-12-15 · 周二</span>
  <span style="color:#57606a; font-size:13px;">卡片 #01 · 4 个问题</span>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">Q1</span>
    <div style="flex:1; min-width:260px;">
      <div style="font-weight:700; font-size:16px; color:#1f2328;">异构硬件下 Kernel 优化策略的可迁移性</div>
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
      <div style="font-weight:700; font-size:16px; color:#1f2328;">多级抽象下的 Kernel 自主生成</div>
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
      <div style="font-weight:700; font-size:16px; color:#1f2328;">模型、Kernel、编译器联合优化</div>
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
      <div style="font-weight:700; font-size:16px; color:#1f2328;">RSI 改进的可验证性</div>
      <div style="margin-top:8px; color:#24292f; font-size:14.5px; line-height:1.8;">如何证明 Agent 确实提高了自身优化能力，而不仅仅是记住某个模型、Shape 和 GPU 的特殊参数？</div>
      <div style="margin-top:10px;">
        <span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">RSI</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">可验证性</span><span style="display:inline-block; background:#f6f8fa; border:1px solid #d8dee4; color:#57606a; font-size:12px; padding:2px 10px; border-radius:12px; margin:2px 6px 2px 0;">泛化 vs 记忆</span>
      </div>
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
<!-- 新卡片模板：将整块复制到「科学问题卡片」区末尾，替换日期 / 卡片号 / 问题内容 -->
<div style="border:1px solid #d0d7de; border-left:5px solid #0969da; border-radius:12px; background:#f6f8fa; padding:18px 20px 20px; margin:22px 0;">

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:10px; margin:0 0 12px;">
  <span style="display:inline-block; background:#0969da; color:#ffffff; font-weight:700; font-size:14px; padding:4px 14px; border-radius:20px;">YYYY-MM-DD · 星期X</span>
  <span style="color:#57606a; font-size:13px;">卡片 #NN · N 个问题</span>
</div>

<div style="border:1px solid #d0d7de; border-radius:10px; background:#ffffff; padding:16px 18px; margin:12px 0;">
  <div style="display:flex; gap:12px; flex-wrap:wrap;">
    <span style="flex:0 0 auto; width:34px; height:34px; line-height:34px; text-align:center; border-radius:50%; background:#ddf4ff; color:#0969da; font-weight:700; font-size:14px;">QN</span>
    <div style="flex:1; min-width:260px;">
      <div style="font-weight:700; font-size:16px; color:#1f2328;">问题标题</div>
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

- 最近追加：2026-12-15（卡片 #01 · 4 个问题）
- 累计问题：Q1 — Q4（共 4 问）
