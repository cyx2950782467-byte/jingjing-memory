---
id: 20261127-100501-spa-open-read-canvas-runninghub
title: 教训：SPA 站点 open 后立刻 read 会误判成“登录失效/canvas 不可读” + RunningHub 两套钱 + 记忆小模型待试（2026-11-28）
tags: browser, SPA, 读太早, 误判, RunningHub, 积分与钱包, 记忆小模型, Qwen3.5-4B-Memory-V2, 2026-11-28, 鲸鲸
created: 2026-11-27T02:05:01.585Z
updated: 2026-11-27T02:05:01.585Z
---

两个教训/结论，2026-11-28 实测：

## 1. DSH browser 对 SPA 站点，open 后不能立刻 read
RunningHub（runninghub.cn）是 Nuxt SPA。`browser open` 之后立刻 `read`，DOM 还是空的，read 返回「0 个可交互元素，可能是 canvas 渲染」。我之前据此判定「网页 canvas 读不了 + 登录态过期」，**判断错了**。
做法：`open` 之后先 `wait`（等页面里一句关键文本，如「快速模板」）再 `read`。等到了之后页面完全可读：导航、工作流列表、福利卡片、按钮全在，登录也一直是有效的。
推论：对任何 SPA 站点，先判断「是没渲染完」还是「真的读不到」，别急着下结论说登录失效/接口不通。

## 2. RunningHub 两套钱，别混
- **网页通道**（AI 应用 / Runow 生图）：扣**积分**（remainPoint）。实测能用，点了 Seedream 5.5 生成一张，积分 1116.87 → 1073.87，扣 **43 积分**（标价旁边写 13 积分/张，实际扣 43，差异原因未确认）。
- **openapi 通道**（`/task/openapi/create`，脚本 `~/rh_workflow.py`、`~/rh.py`）：扣**钱包**（remainCoins / remainMoney）。账号 `remainCoins=0`、钱包 ¥0 → 永远返回 `605 NOT_ENOUGH_BALANCE`。
- 所以「API 跑不了」≠「积分不能用」。网页端照样能用积分生图，只是我没法用脚本批量调。

## 3. 陈让我记的：记忆小模型可以拿来试
Qwen3.5-4B-Memory-V2（Q4_K_M 2.71G）已经放在电脑 `/home/cyx/llm/qwen35mem-Q4KM.gguf`，`~/llm/switch.sh mem|base` 切换（4G 显存二选一，不能同时常驻）。实测抽取 JSON 3/3 合规、3–10 秒/次；缺陷是相对日期不推算、指令句被降级成「建议」。陈说下次记得试它——适合先用来做批量事实抽取/写入前预检，裁决仍要大模型。

## 4. 顺带确认
陈的 RunningHub 账号 `user_eufqdrxa` / ID 2119152517735862274，账号里有 2 个工作流「infinitetalk单人」（2026-11-08）。要真正可用的 workflowId，用他自己这两个，不用抓别人的公开应用。

