---
id: 20261129-091814-observe-subscribe-dispatcher-202
title: observe 是拉语义、推是 subscribe；dispatcher 一问一答（2026-11-29）
tags: supervisor, broker, observe, subscribe, 拉推, dispatcher, 长连接, 2026-11-29, 鲸鲸
created: 2026-11-29T01:18:14.563Z
updated: 2026-11-29T01:18:14.563Z
---

## 结论（2026-11-29，229 passed）

### observe 是「拉」，不是「推」
文档原文（`docs/ADR-001-SDK控制面与Detached-Worker-Broker.md`）：
```
{"op":"observe","task_id":"...","max_bytes":8192}   // 只读日志尾，bounded
```
`WS-P3-A-...md:232` 写明「幂等：status/observe/list 天然幂等」——幂等 + 只读当前 = 拉。

**推是另一个 op**：`{"op":"subscribe","params":{"task_id":"…","from_seq":17}}`，断线从 `from_seq` 续读。

已实现并部署：`OBSERVE_MAX_BYTES=8192`，从尾部 seek 读 ≤8KiB，起点非 0 时丢弃可能截断的首行。返回 `{ok, invocation_id, state, evidence, events, truncated}`。

### 关键限制：dispatcher 只能一问一答
`dispatcher.py` 是严格单入口状态机：`RECEIVED → RUNNING → DONE/ERROR/CANCELLED`，DONE 时 `_respond` 只调一次（`response_count ≤ 1`），`_release` 立刻回收名额，handler 返回即失联。

**要加推送必须改协议层**——新增「订阅式请求」生命周期（不因首帧响应就进终态）。不是加个 op 能解决的。

### observe 的 events 恒为空（既有缺口）
`launcher.spawn` **不创建 JobStore 的 job 目录**，所以 `<invocation_id>/transitions.jsonl` 不存在。`jobs/` 下实际只有 ownership record `<inv>.json` + `intents.jsonl`。
要补得改 `job_runtime` / `launcher` 的落盘路径。

### ssh 转发的 UDS 支持长连接（好消息）
实测空闲 **35 秒**不发送任何字节，连接仍存活；随后同一连接发 `ping` 正常收到响应。
**所以以后做流式推送，传输层不是障碍，障碍只在 dispatcher 状态机。**

### 当前 op 实现状态（2026-11-29）
- 已实现：`status` / `ping` / `create` / `cancel` / `list` / `observe`
- 仍是 stub：`approve` / `answer` / `resume` / `acquire`
- 未实现：`subscribe`（推式，需要改协议层）

