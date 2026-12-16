---
id: 20261213-124115-windows-ubuntu-mbr-gpt-grub
title: 双系统：先装Windows再装Ubuntu；MBR不能直接拷进GPT盘；毁grub黑名单
tags: 双系统, 引导, grub, Windows, Ubuntu, 2026-12-13, glm-5.3
created: 2026-12-13T04:41:15.449Z
updated: 2026-12-13T04:41:15.449Z
---

## 用途
把 Windows 从 MBR 外挂盘挪到 GPT 内置盘做双系统，怎么不把引导搞坏（glm-5.3 给的）。

## 硬前提（最容易忽略）
**现在的 Windows 是 BIOS/MBR，不能直接拷进 GPT 盘。**
要么 **UEFI 重装**（推荐），要么 `mbr2gpt` 转换后再迁移。

## 安装顺序
**先装 Windows，再装 Ubuntu。**
这样 Ubuntu 会把 grub 写进现有 ESP，**并自动把 Windows 加进菜单**。反过来也能用，但要多一步手动修启动项。

## 毁 grub 的黑名单（一条都别碰）
- 安装器选错盘 / 选 "Erase entire disk"
- **格式化或删除 ESP**
- 在磁盘管理里对系统盘「转换成 MBR/GPT」
- 在 ESP 上跑 `bootrec /fixboot`、`/rebuildbcd`、强写 `bcdedit`
- `dd` 整盘、`wipefs`、`sgdisk --zap-all`、`blkdiscard`
- GParted 动 ESP / 分区表
- **BIOS 恢复默认或清 CMOS**（NVRAM 启动项全丢）
- Windows 大版本更新抢回第一启动位（非破坏，调回来即可）

