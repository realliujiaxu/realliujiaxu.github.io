---
title: "Step5 Preview-B 的 96GB HBM 容量测算"
date: 2027-01-01T09:00:00+08:00
draft: false
tags: [推理系统, KV Cache, AgentX]
categories: [技术]
description: "从 AgentX 稳态采样出发，估算最忙的 Prefill 实例需要多少显存，并对照 1M 上下文下的 HiSparse 容量。"
summary: "420 个并发会话下，三个 Prefill 实例的稳态活跃 KV 采样峰值占合计预算的 72.4%。调整负载分布，观察单卡显存余量如何变化。"
---

[打开交互式容量模型](/notes/step5-preview-agentx-hbm.html)

在 56 卡 3P1D 配置下，420 个 AgentX 会话的活跃 KV 采样峰值为 104,078 块，占三个 P 实例合计预算的 72.4%。这个比例能说明总量有余，单个实例是否够用还取决于路由分布。

假设最忙的 P 实例比均分多承担 20% 的活跃块，其瓶颈卡按模型需要 81.28 GiB，距离 85.33 GiB 的预算还剩 4.05 GiB。这个偏高比例是用来检验余量的假设，实际分布需要逐实例采样验证。

模型提供三个视角。

- [调整会话数和负载分布](/notes/step5-preview-agentx-hbm.html#ch1)，估算最忙 P 的显存余量。
- [核对稳态采样口径](/notes/step5-preview-agentx-hbm.html#ch2)，比较轮询与会话亲和的活跃块峰值。
- [查看 1M 满长对照](/notes/step5-preview-agentx-hbm.html#ch3)，比较全量 KV 与 HiSparse 分层存储。

采样来自第 10 至 25 分钟，每 10 秒取一次。模型只估算显存容量，满足时延和吞吐要求的并发上限需另行验证。
