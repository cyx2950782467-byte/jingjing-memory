---
id: 20261129-001048-gitee-runninghub
title: 规矩：有意义的产出进 Gitee 主仓库 + 工具路线（硅基流动退役，豆包/RunningHub 为主）
tags: Gitee, 主仓库, 入库规矩, SILICONFLOW, RunningHub, 豆包, 2026-11-29, 鲸鲸
created: 2026-11-28T16:10:48.269Z
updated: 2026-11-28T16:10:48.269Z
---

## 规矩（陈 2026-11-29 定）
1. **主仓库 Gitee**：`git@gitee.com:cyxcxyyxc/jingjing-tools.git`（本地 `~/jingjing-tools`）。GitHub 只留旧记忆镜像，密钥易过期、连接慢——新东西不往 GitHub 推。
2. **什么进库**：有意义的产出都进——脚本（`scripts/`）、文档（`docs/`）、记忆库快照（`memory/`）、技能（`skills/`）、笔记/台账/研究（`notes/`）、小项目代码（`projects/`）、封面图（`assets/covers/`，<1MB）。
3. **什么不进库**：mp4/mkv/wav/mp3/apk/zip、node_modules、`__pycache__`、`.pytest_cache`、`.credentials*`、cookie、`.env`、`*.log`（`.gitignore` 已挡）。
4. **入库前必做**：扫真实凭据特征 `sk-[A-Za-z0-9]{20,}` / `ark-` / `ghp_` / `SESSDATA=` / `bili_jct=`；命中先脱敏（改 `os.environ.get("X_API_KEY","")`，key 本体放 `~/.dsh/.credentials.yaml` 顶层）。
5. **大文件落地**：视频/图只走 `outputs/<日期>/` → `bash ~/deliver.sh`（Download+Movies+DCIM）→ 相册；不进 git。
6. **提交习惯**：`git add -A` → 写清来源/改动的 commit → `git push origin main` → `git fetch && git ls-tree -r --name-only origin/main | wc -l` 验证远端。

## 工具路线变更（陈 2026-11-29）
- **硅基流动基本不用了**（`SILICONFLOW_API_KEY` 那批脚本留作历史，key 换不换随缘）。
- **生图/生视频主走：豆包 + RunningHub**。RunningHub 用**网页积分**生成（免费额度，约 43 分/张）；API 通道仍卡 `remainCoins=0`，充值后才走 `~/rh_workflow.py run 2125940842224513025`。
- 当前在做：RunningHub 积分生成视频的探索（先确认能出、再批量）。

