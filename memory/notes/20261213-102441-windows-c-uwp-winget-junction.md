---
id: 20261213-102441-windows-c-uwp-winget-junction
title: Windows 让新软件不落 C 盘的四招（注册表/UWP/WinGet/Junction）
tags: Windows, C盘, 磁盘管理, Junction, 2026-12-13, glm-5.3, 环境
created: 2026-12-13T02:24:41.517Z
updated: 2026-12-13T02:24:41.517Z
---

## 背景
陈的 Windows 笔记本 C 盘只有 60GB（系统盘），上面跑 SolidWorks、MuMu 模拟器、Python/Node 开发工具，**已经爆满两次到 0 字节**。这是根治手段（glm-5.3-flashx 给）。

## 1. 系统级改默认安装目录（注册表）
```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion
    ProgramFilesDir       = D:\Program Files
    ProgramFilesDir (x86) = D:\Program Files (x86)
    ProgramW6432Dir       = D:\Program Files
```
- 32 位安装器读 `HKLM\SOFTWARE\Wow6432Node\...\CurrentVersion\ProgramFilesDir`
- ⚠️ **微软不官方支持此改法**，个别系统更新可能报错，自担风险

## 2. 商店 / UWP 应用
设置 → 系统 → 存储 → 高级存储设置 → 「新内容保存位置」→ 新应用保存到 **D:**
或 PowerShell（管理员）：
```
Add-AppxVolume -Path D:\WindowsApps
Set-AppxDefaultVolume
```

## 3. WinGet 装的便携包
`winget settings` 里配：
```json
"installBehavior": { "portablePackageMachineRoot": "D:\\Tools",
                     "portablePackageUserRoot": "D:\\Tools" }
```

## 4. Junction 兜底（对付硬编码 C: 的安装器）
装完把目录搬到 D，再：
```cmd
mklink /J "C:\Program Files\某软件" "D:\Program Files\某软件"
```
装进用户目录的软件可整体转移：
```cmd
mklink /J "%LocalAppData%\Programs" "D:\LocalPrograms"
```

## 关键判断
**改注册表只对「老老实实读环境变量」的安装器有效**，不少安装器仍默认 C —— **第 4 条 Junction 是最后手段，也是最通用的**。

