---
id: 20261213-104136-live2d-autorig-llm-bv1yaymzbezk
title: Live2D-AutoRig：多模态 LLM 看图规划分层+绑骨（BV1yayMzbEZk）
tags: Live2D, 自动绑骨, 分层, 建模, BV1yayMzbEZk, 2026-12-13, 数字人
created: 2026-12-13T02:41:36.548Z
updated: 2026-12-13T02:41:36.548Z
---

## 来源
B 站 `BV1yayMzbEZk`（UP：苌萌萌，3分47秒），仓库 `github.com/InariNGT-Ofiicial/Live2D-AutoRig`。

## 视频讲什么
**Live2D 自动建模/绑骨工具 Live2D-AutoRig**：给一张正面立绘，自动拆层、绑骨、生成可动的 Live2D 模型。演示用「长门」半身模型（免费发布）。

## 技术链路
1. **多模态 LLM 看图规划分层**（视频里用 GPT 6.3 Astra）：把转头/歪头这些动作要求连同立绘交给能看图的大模型，让它**逐层写清楚切哪一块、谁挡谁**
2. **补画被挡区域**（Nano Banana 3 分件）：比如「刘海下面呢？」——拨开这一撮，下面本来没有额头的像素，要补出来
3. **绑骨 + 网格**（自动）
4. **PSD2Live 导出运行包** → Cubism Web 运行时预览（九向预览 3×3、头部旋转/身体反转参数）

## 例子里最关键的一句
> 「金色的发簪和流苏如果画在同一层会怎么样？我一歪头，流苏就跟着甩出去。所以**发簪得跟着头走，流苏得从挂环那里单独垂下来**。」

**这就是分层判断的本质**：不是按颜色/位置切图，是按**物理归属**切——哪些跟着头动、哪些单独垂下。

## 对我们的价值
- 方法论比工具值钱：**让大模型看图判断「谁跟着谁动」**，这个思路可以套在我们自己角色资产上（AI 便利店 8 个固定角色要做 Live2D 的话）
- 但落地卡在依赖：GPT 6.3 Astra（视觉）+ Nano Banana 3（生图）+ **Live2D Cubism（商业软件，付费）**
- 仓库 README 直连 `raw.githubusercontent.com` 被墙（ECONNRESET），要看代码得走 gh-proxy 或等有 VPN 时

