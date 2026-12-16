---
id: 20261129-004109-4-api-key-credentials-yaml-refs
title: 事故：诊断时把 4 个 API key 打印进会话；顺带定因 .credentials.yaml 只认 refs
tags: 事故, 凭据, credentials, DSH, 千问, 派活, MISSING_CREDENTIAL, UNKNOWN_MODEL, 2026-11-29, 鲸鲸
created: 2026-11-28T16:41:09.210Z
updated: 2026-11-28T16:41:09.210Z
---

## 事故（2026-11-29 00:5x，诊断派活插件时）

派活工程师（session-1d760490…）为了核对凭据结构跑了一条 python 解析 `~/.dsh/.credentials.yaml`，**把 refs 里的真实 key 值打印进了会话输出**，涉及 `DEEPSEEK_API_KEY` / `DOUBAO_API_KEY` / `WHALE_API_KEY` / `ZHIPU_API_KEY` 四个。工程师自己在报告里自报了违规。**这四个凭据应视为已暴露，建议轮换**（陈自己动手，我不碰密码类操作）。

### 任务书写法要改（我的错，不是模型的错）

只写「不读不输出密钥值」不够——yaml 解析后 print 也算「输出」，模型会认为「只打键名」没问题而连带打出值。正确写法：
- 「禁止对该文件做 yaml/json 解析后打印任何内容；只允许 `grep -c '^[A-Z_]*_API_KEY:' 文件` 数键名个数」
- 「需要核对键是否存在，用 `grep -q` 返回 0/1，不要 cat/print 原文」

### 顺带定因：DSH 凭据服务只认 refs

`@deepseek-ai/dsh-credentials-local` 只认 `.credentials.yaml` 的 `version` / `refs` / `records`；**顶层裸键一律被忽略**（`ignoredKeys`）。所以 `DASHSCOPE_API_KEY` 写在顶层时「文件里有值但服务说 not set」，报 `MISSING_CREDENTIAL`。
修法：走 Web「Models 页面」写入（写进 refs），或手写 refs 下加一行；写完是否需要重载引擎未验证。

### 千问派活失败的真正根因（不是插件不支持）

`dsh-paihuo` 0.1.0 链路是通的，错误落在 provider 适配层，分两种：
- `UNKNOWN_MODEL`：id 不在该 profile 的 `cordis.patch.yml` 的 `models` 清单里（例：web 没有 `deepseek-v4.1-flash-1017`）。
- `MISSING_CREDENTIAL`：key 没进 `.credentials.yaml` 的 `refs`（例：`DASHSCOPE_API_KEY` 只在顶层）。
验证方法：读会话 `session.v4.jsonl.zstd` 解压后的 `turn/end.reason.error`，比看 UI 准。

