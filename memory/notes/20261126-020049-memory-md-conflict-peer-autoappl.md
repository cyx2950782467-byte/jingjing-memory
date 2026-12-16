---
id: 20261126-020049-memory-md-conflict-peer-autoappl
title: 坑：记忆双向同步会把本地 MEMORY.md 编辑静默回滚（conflict=peer + autoApply）
tags: 记忆同步, dsh-memory-sync, 回滚, MEMORY.md, conflict peer, 2026-11-25, 鲸鲸
created: 2026-11-25T18:00:49.181Z
updated: 2026-11-25T18:00:49.181Z
---

## 现象
2026-11-25 14:05 我用 memory_core 改了 MEMORY.md 的「项目」「待办」两段（第 7 集 v3、第 8 集 30s、Tripo 平脸结论），
到 26 日 02:00 再看，**改动全没了**，文件回到 11-25 02:00 的内容，旁边多了 `MEMORY.md.bak-snapshot`（22:35）。

## 原因
手机装了 `dsh-memory-sync`（HTTP，role=both，peer = 电脑 `http://100.112.77.54:18792`），
配置是 **`conflict: "peer"` + `autoApply: true`**：对端推来的版本会**直接覆盖本机**，覆盖前只留 `.bak-snapshot`。
所以「我改了本地核心记忆」这件事，如果电脑那边还是旧版本、而电脑一上线就推过来，我的改动会被静默回滚。
（那晚 peer 同步其实最后报 fetch failed，但 22:35 有一次成功落地，把旧版盖回来了。）

## 以后的做法
1. 改完 MEMORY.md（尤其 memory_core）**立刻同步**：`memory_sync run both`，或手动 rsync 到电脑再 push GitHub。
2. 看到 MEMORY.md 的 mtime **比自己的编辑时间还早**，就是被回滚了 → 先 `ls ~/.dsh/memory/MEMORY.md*` 看 `.bak-snapshot` 时间。
3. 恢复自己那版：内容在归档记忆和 handoff 里，重写一遍比去翻 snapshot 快。
4. 想彻底避免：把 `conflict` 从 `peer` 改成 `newer`（需要陈同意，因为会改同步语义）。

