---
id: 20261129-085556-whale-supervisor-broker-2026-11
title: Whale Supervisor broker 已做成电脑常驻服务（2026-11-29）
tags: supervisor, 常驻服务, systemd, 电脑, broker, 落地, 2026-11-29, 鲸鲸
created: 2026-11-29T00:55:56.764Z
updated: 2026-11-29T00:55:56.764Z
---

## 落地状态（2026-11-29 09:00，电脑 cyx@100.112.77.54）

Whale Supervisor 的 broker 已经是**电脑上的 systemd --user 常驻服务**，跑住了。

### 服务
- unit：`~/.config/systemd/user/whale-supervisor.service`
- `ExecStart=/usr/bin/python3 %h/.dsh/supervisor/p3/broker_main.py --root %h/.dsh/supervisor --log-dir %h/.dsh/supervisor/logs`
- `Restart=on-failure` / `RestartSec=5`，stdout+stderr append 到 `%h/.dsh/supervisor/logs/stdout.log`
- 状态：`active (running)`，`is-enabled` = `enabled`，`Linger=yes`（开机会拉起）

### 运行时产物（`~/.dsh/supervisor/`）
- `broker.sock` — UDS，权限 `srw-------`（0600）
- `broker.pid` — pid + starttime + boot_id + socket inode
- `broker.lock/` — 目录锁，单实例保证
- `logs/broker-YYYYMMDD.jsonl` — 每次开关机 5 行：`broker_boot → broker_ready → signal_received → broker_stopping → broker_stopped`

### 补进去的文件（原本缺）
`~/.dsh/supervisor/p3/` 原本是 15 个 py 平铺，**没有 `broker_main.py`、没有 `p3-base/` 目录**，直接跑会 ImportError。已从手机 `~/jingjing-tools/supervisor/p3-merged/` 拷入：
- `broker_main.py`（6670B，可执行入口 + 信号处理）
- `logging_setup.py`（5265B）
- `p3-base/`（28 个文件）

只拷文件，**未改任何源码**。

### 常用命令
```bash
systemctl --user status whale-supervisor --no-pager
systemctl --user restart whale-supervisor
systemctl --user stop whale-supervisor
journalctl --user -u whale-supervisor -n 30 --no-pager
tail -20 ~/.dsh/supervisor/logs/broker-$(date +%Y%m%d).jsonl
```

### 重要：目前没有客户端接入
服务起来了、socket 在，但**插件还没有连它**——它现在是空转的常驻进程。真正"用它"要等下一步把插件接到 broker.sock 上（陈的原话：「好用的话再加自启 broker」，指的就是这个）。

### 手机侧
手机上的 `p3-merged` 只当测试副本（219 passed 是纯逻辑层测试），**不能在手机上执行任何真实任务**——手机没有 `systemd-run` 执行权限、没有 cgroup 委托。

