---
id: 20261213-124059-touch-job-done-0-validate
title: 管长任务：事件主路+轮询兜底，跑完touch job.done，退出码0不算完要validate
tags: agent, 长任务, 异步, 2026-12-13, glm-5.3, 核心
created: 2026-12-13T04:40:59.747Z
updated: 2026-12-13T04:40:59.747Z
---

## 用途
AI agent 怎么管理比自己慢得多的外部长任务（glm-5.3 给）。治「dsh 干等 40 分钟」这个毛病。

## 核心：混合模式
**事件是主路，轮询是兜底。** 因为 SSH 只能发命令、收不到远端主动推——除非远端包一层脚本挂 webhook 打回来。

## 怎么让任务跑完主动叫醒
电脑侧包一层脚本：
- **成功** → `touch job.done`
- **失败** → `echo $ec > job.failed`
- 必要时 `curl` 打到 dsh 能收的入口

**dsh 侧只等 `done` / `failed` 哨兵，不盯进程。**

有 systemd 就用 `Type=notify` + `OnSuccess=` / `OnFailure=` 各挂一个通知 unit。

## 关键补充（最容易错）
> **退出码 0 不算完。** 包装器里还要 **validate**——产物存在、非空、关键行齐。**进程没了 ≠ 成功。**

## 落到 MAA 这条线
MAA 跑完 → 包装脚本写 `job.done` + 产物路径 → dsh 看到哨兵再去取结果，不阻塞等待。

