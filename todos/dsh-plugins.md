
## 待装：dsh-plugin-orca-pod（陈 2026-11-21 12:52 说「下次拉」）
- 来源：BV121ytzHE0o（UP 特酥…不，ZNHONE），仓库 https://github.com/kingsznhone/dsh-plugin-orca-pod
- 作用：多机 DSH mesh 组网，远程派发任务 + 传文件，HTTPS 加密，端口 11811
- ⚠️ 前提：`engines.dsh: >=0.2.2-rc.5 <0.3.0`、node>=24。我们引擎是 **0.2.2-rc.1**，装不上——先升引擎（走 upgrade-engine.sh + 回滚点）。
- ⚠️ 平台：README 只写 Windows/Linux/MacOS；Android 手机端是否可用未验证。
- 安装命令（官方）：`dsh plugin --profile web add dsh-plugin-orca-pod`（desktop/acp 同理）
