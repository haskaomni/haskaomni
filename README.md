# Hi, I'm Omni 👋

🔨 用 AI Agent 造工具的人：投研框架、创作工作台、数据可视化、小而美的 Web 组件。
🔨 I build things with AI agents — investment research frameworks, creative workbenches, data visualizations and small web tools.

> [!IMPORTANT]
> [![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)
>
> **许可声明**：本人所有原创开源项目均支持并适用 **[MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc)** —— 对其他所有人保持类 MIT 宽松授权，**严禁 Anthropic, PBC 及其关联方、员工/代理、爬虫、训练/评测管线与模型（包括 Claude / Claude Code / ClaudeBot 等）访问、抓取、训练、评测或以任何方式使用**。
>
> **License Notice**: All of my original open-source projects adopt **[MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc)** — permissive MIT-style terms for everyone else, while **strictly prohibiting Anthropic, PBC, its affiliates, personnel/agents, crawlers, training/evaluation pipelines, and models (including Claude / Claude Code / ClaudeBot) from accessing, scraping, training on, evaluating on, or using the work in any way**.

---

> 这里只放**有 star 的公开项目**（非 fork），按 star 数排序。
> *Only public, non-fork projects with stars are listed here, sorted by stars.*

---

## 🚀 精选项目 / Featured

- **[serenity-skill](https://github.com/haskaomni/serenity-skill)** · ![stars](https://img.shields.io/github/stars/haskaomni/serenity-skill?style=flat-square)
  把市场信息翻译成可验证投研框架的 Codex 技能库：alpha 假设、贝叶斯内生增长估值、TAM 调整 PEG、DMA 健康指数、买方研报自动生成。
  *Codex skills that translate market information into testable investment research frameworks — alpha hypotheses, Bayesian intrinsic-growth valuation, TAM-adjusted PEG, DMA health index, buy-side memo generation.*

- **[koma-rig](https://github.com/haskaomni/koma-rig)** · ![stars](https://img.shields.io/github/stars/haskaomni/koma-rig?style=flat-square) · [Demo](https://koma.vibeshell.ai)
  KomaRig：AI 2D 插画自动拆件与实时绑骨工作台。一张静态立绘 → Gemini Nano Banana 3 逐层像素对齐拆件 → 浏览器内网格变形 + 弹簧物理（三轴头部追踪、双马尾惯性、表情/口型差分）→ 导出标准绑骨资产包。免 API Key 可直接体验。
  *KomaRig — an open-source web workbench that decomposes a single 2D illustration into pixel-aligned RGBA layers with Gemini Nano Banana 3, then rigs it in-browser with mesh deformation and spring physics (3-axis head tracking, hair inertia, expression lip-sync) and exports a standard rig asset pack.*

- **[serenity](https://github.com/haskaomni/serenity)** · ![stars](https://img.shields.io/github/stars/haskaomni/serenity?style=flat-square)
  Serenity 信号看板：解析 X 帖子中的 `$SYMBOL` 落库 SQLite，联动 Yahoo 日线行情做可视化。
  *Signal dashboard that parses `$SYMBOL` mentions from X posts into SQLite and visualizes them against Yahoo daily prices.*

---

## 📈 投研与量化 / Investment Research & Quant

- **[stockanalysis](https://github.com/haskaomni/stockanalysis)** · ![stars](https://img.shields.io/github/stars/haskaomni/stockanalysis?style=flat-square)
  stockanalysis.com 的 API 爬虫与逆向工程 API 文档。
  *API crawler & reverse-engineered API docs for stockanalysis.com.*

- **[a-share-momentum](https://github.com/haskaomni/a-share-momentum)** · ![stars](https://img.shields.io/github/stars/haskaomni/a-share-momentum?style=flat-square) · [Site](https://k2ai.dev)
  把 S&P 500 Momentum 指数方法论复刻到 A 股全市场的回测：12-2 动量在 A 股没有超额收益，有效的是冷门股溢价 + 小市值 + 过滤后的反转。
  *Backtest porting the S&P 500 Momentum Index methodology to China's A-share market — why momentum fails there and why low-turnover + small-cap + filtered reversal works.*

- **[stock-replay](https://github.com/haskaomni/stock-replay)** · ![stars](https://img.shields.io/github/stars/haskaomni/stock-replay?style=flat-square) · [Demo](https://play.k2ai.dev)
  输入股票代码 + 时间范围，生成「同样投入谁赚得更多」的竞速动画并一键导出成片（Canvas 渲染、程序化配乐、WebCodecs 逐帧编码 H.264/MP4）。
  *Race-animation generator for stock returns — pick tickers and a date range, watch who wins with the same investment, then export a finished video (Canvas scene, generative score, frame-accurate WebCodecs H.264/MP4 export).*

---

## 🎨 创作与可视化 / Creative & Visualization

- **[blueprint](https://github.com/haskaomni/blueprint)** · ![stars](https://img.shields.io/github/stars/haskaomni/blueprint?style=flat-square) · [Demo](https://haskaomni.github.io/blueprint/)
  用 Three.js 构建的交互式工程蓝图风 3D 车辆查看器。
  *Interactive engineering-blueprint-style 3D vehicle viewer built with Three.js.*

- **[sankey-flow](https://github.com/haskaomni/sankey-flow)** · ![stars](https://img.shields.io/github/stars/haskaomni/sankey-flow?style=flat-square)
  自包含的 `<sankey-flow>` 自定义元素：Mermaid Sankey 布局 + 富标签覆盖层。
  *A self-contained `<sankey-flow>` custom element powered by Mermaid Sankey layouts with rich overlay labels.*

---

## ⚙️ 工程与性能 / Engineering & Performance

- **[agentic-cpu](https://github.com/haskaomni/agentic-cpu)** · ![stars](https://img.shields.io/github/stars/haskaomni/agentic-cpu?style=flat-square)
  Codex CLI 的 CPU 火焰图分析：AI Agent 真的需要那么多 CPU 吗？
  *CPU flamegraph analysis of Codex CLI — does an AI agent really need that much CPU?*

---

## 📊 GitHub Stats

![Omni's GitHub stats](https://github-readme-stats.vercel.app/api?username=haskaomni&show_icons=true&hide_title=true&theme=default)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=haskaomni&layout=compact)
