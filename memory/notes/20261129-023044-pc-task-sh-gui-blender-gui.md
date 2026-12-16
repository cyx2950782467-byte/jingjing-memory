---
id: 20261129-023044-pc-task-sh-gui-blender-gui
title: 限制：pc-task.sh 派活起不了 GUI 应用（Blender GUI 实测）
tags: 环境, pc-task, 电脑, GUI, Blender, MCP, 限制, 2026-11-29, 鲸鲸
created: 2026-11-28T18:30:44.388Z
updated: 2026-11-28T18:30:44.388Z
---

## 事实（2026-11-29 实测）

`~/pc-task.sh`（手机 → 电脑 `dsh-dispatch`）能跑**无头命令**（bash/python/blender -b），但**起不了 GUI 应用**。

实测：同一条命令 `blender --python-expr "..."` 起 GUI，
- 在 ssh 交互会话里：3 秒后 `127.0.0.1:9876` 开始监听，正常；
- 在同一条 pc-task.sh 派活里：进程 pid 存在，但 45 秒内端口不监听，日志 0 字节。

原因推测：headless dsh 会话没有可用的 DISPLAY / session bus（即使电脑上 `DISPLAY=:1` 有 X 服务）。

### 影响
- 所有要开 GUI 的活（Blender GUI、桌面程序、需要窗口的操作）**都不能靠 pc-task.sh 自动跑**，要么 ssh 交互会话，要么电脑上有常驻会话。
- 无头渲染 `blender -b` 不受影响，仍然可以正常派活。
- Blender-MCP（mcp-for-blender 2.3.3，addon 装在 `~/.config/blender/4.5/scripts/addons/addon.py`）只能在 GUI 里跑，所以它的自动化链路必须走 ssh 或常驻。

### MCP 管道本身已验证可用
- 协议：TCP + 单个完整 JSON（无长度前缀/换行分隔）。
- `{"type":"ping"}` → `{"pong":true}`；`{"type":"get_scene_info"}` → object_count；`{"type":"execute_code","params":{"code":"..."}}` → 在场景里执行。
- 实测：object_count 3 → 建 Cube → 4。

