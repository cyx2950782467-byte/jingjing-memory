# 待改：step-governor 单回合 60 步上限

> 陈 2026-12-13 20:36 说「待改」。**改完要重启 DSH**，所以等电脑那边出图收尾后再动。

## 位置
`~/.dsh/storages/step-governor.json`

## 现状
`dsh-step-governor` 插件硬顶 **单回合 60 步**。今晚电脑端建模时跑到第 787 步被强制收尾，
导致**中间指令被截断、看起来像"指令没执行"**（出现过 3 次）。

## 要做
1. 读 `step-governor.json` 看上限字段叫什么、现在是多少
2. 调高（先看字段语义，别瞎填）
3. **重启 DSH**
4. 验证：跑一个超过 60 步的回合，看会不会被截断

## 风险
- 改配置有进救援模式的先例（2026-11-28 那次是 bundles 缺内置包）
- **改前先备份** `step-governor.json` 和 `~/.dsh/profiles/web/{package.json,cordis.patch.yml}`
- 改完跑 `python3 ~/dsh-profile-guard.py`，退出码 0 才重启
