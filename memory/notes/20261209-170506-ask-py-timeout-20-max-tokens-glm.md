---
id: 20261209-170506-ask-py-timeout-20-max-tokens-glm
title: ask.py 开会失败的真因：timeout=20 太短 + max_tokens 被 glm-5.3 推理吃光（2026-12-09 修复）
tags: ask.py, glm-5.3, 开会, 圆桌, 工具修复, 2026-12-09, 已解决
created: 2026-12-09T09:05:06.102Z
updated: 2026-12-09T09:05:06.102Z
---

## 症状
`python3 ~/ask.py --who glm --q "..."` 报 `请求失败 The read operation timed out`，或者返回内容只有几个字符（`**(` `**` 这种）。

## 真因（两个叠加，都不是额度问题）
1. `ask.py` 里 `urllib.request.urlopen(req, timeout=20)` —— **只有 20 秒**。glm-5.3 是推理模型，稍复杂的问题思考就超过 20 秒。
2. `--max-tokens` 的命令行 default 是 **1800**，而 glm-5.3 把 1800 全用在 `reasoning_content` 里（实测 reasoning_tokens: 1997），`content` 只剩 3 个字符，`finish_reason: length`。

## 修复（2026-12-09 已改，备份 ask.py.bak-timeout-20261209）
- `timeout=20` → `timeout=180`
- `call_one` / `call` 的 `max_tokens` 默认 1800 → 8000
- `ap.add_argument("--max-tokens", type=int, default=1800)` → `default=8000`（**这一行才是实际生效的，改函数默认值没用**）

改完实测：8000 token 下 glm-5.3 用 749 reasoning + 58 content，正常返回。

## 判据
以后 glm-5.3 答不出来，先看 `usage.completion_tokens_details.reasoning_tokens` 是不是把 max_tokens 吃满了，别急着怀疑 key 或额度。

