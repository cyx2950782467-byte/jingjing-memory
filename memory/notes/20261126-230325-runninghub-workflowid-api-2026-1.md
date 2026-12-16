---
id: 20261126-230325-runninghub-workflowid-api-2026-1
title: RunningHub workflowId 谜题破案：网页两个匿名接口 + 卡 API 余额（2026-11-28 实测）
tags: RunningHub, workflowId, openapi, 生图, 卡点, API余额, 2026-11-28, 鲸鲸
created: 2026-11-26T15:03:25.348Z
updated: 2026-11-26T15:03:25.348Z
---

RunningHub（runninghub.cn）的 openapi 任务接口 `/task/openapi/create` 只认 `workflowId`，但官方文档里没写这个 ID 从哪拿，网页又是 canvas 渲染、分享链接带不出 ID、登录后 cookie 会过期（返回 TOKEN_MISSION）。2026-11-28 实测破案：

**正路（不需要登录）**：网页前端两个接口匿名可调，手机 python 直接 urllib 就行：
1. `POST https://www.runninghub.cn/api/webapp/list` body `{"pageNum":1,"pageSize":20}` → 公开 AI 应用列表（`id`/`name`）
2. `POST https://www.runninghub.cn/api/webapp/detail` body `{"webappId":"<id>"}` → 返回 `workflowId` + `inputNodes`（每项含 nodeId/fieldName/fieldValue/fieldType）
   - `inputNodes` 直接就是 create 需要的 `nodeInfoList` 模板；参数名必须是 `webappId`（`appId`/`id` 会报「应用Id不能为空」）
   - 有些应用的 `workflowId` 是 null（systemWorkflow），多翻几条总能拿到

**调用链**：`~/.dsh/runninghub.key` 里的 API key（有效）→ `POST /uc/openapi/accountStatus {apiKey}` 查余额 → `/task/openapi/create {apiKey, workflowId, nodeInfoList}` 提交。

**真卡点不是 workflowId，是钱**：账户 `remainCoins=0`、`remainPoint=1116.87`、`apiType=SHARED`。create 返回 `605 NOT_ENOUGH_BALANCE`。网页端送的积分（point）顶不了 API 余额（coins），要单独充值。
- 对照实验证明 ID 本身是被接受的：假 ID `999999999999999999` → `380 workflow not exists`；真实公开 ID → `605 NOT_ENOUGH_BALANCE`。

**已落成脚本** `~/rh_workflow.py`（手机）：`balance` / `list [页] [条]` / `detail <webappId>`（把节点模板写 `~/.dsh/tmp/rh_nodes.json`）/ `run <webappId> [nodes.json]`。配合已有 `~/rh.py`（upload/status/outputs）。

**账号侧遗留**：手机浏览器上 runninghub.cn 登录态已过期（cookie `Rh-Accesstoken` 在，但 /uc/getUserInfo 返回 403 TOKEN_MISSION，`/api/token/refresh` 直接加载失败），要拿「自己的工作流」或「生成 API 调用参数」(`/api/webapp/generateApiCallUrl`) 必须重新扫码登录。

