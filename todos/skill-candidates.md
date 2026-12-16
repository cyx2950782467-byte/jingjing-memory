# 该考虑沉淀成 skill 的重复活

> 生成时间：2026-11-28 21:38｜扫描 151 个文件（episode + outputs，最近 30 天）｜阈值：出现 ≥3 次
>
> **这只是提示，不是命令。** 按 AGENTS.md 的 `dsh-skill-trigger` 三条判：
> ① 同类活做过 3 次以上 ② 卡过 3 轮以上 ③ 必须固定步骤顺序。三条都不满足就不写。

| 关键词 | 出现次数 | 出现位置（前 3 个） |
|---|---|---|
| `便利店` | 13 | 2026-11-17.md、第6集-名字-剧本分镜.md、ep3-分镜.md |
| `worker` | 9 | ADR-001-SDK控制面与Detached-Worker-Broker.md、cospan-可迁移清单.md、WS-P3-A-Broker生命周期与IPC接口设计.md |
| `实现报告` | 8 | WS-P3-BC-实现报告.md、WS-P3-D-实现报告.md、WS-P3-E3-实现报告.md |
| `调研` | 7 | StepMem-调研.md、CLI-Anything-调研.md、MaaPilot-调研.md |
| `adapter` | 6 | WS-P1-001-3082通道与Supervisor接入可行性.md、WS-P3-C2-WorkerAdapter接口与状态映射设计.md、WS-P3-C2-R1-接口契约修订报告.md |
| `更新` | 6 | AI便利店-第7集-更新-剧本.md、第7集成片-技术体检.md、README.md |
| `自主时间块` | 6 | 2026-11-12.md、2026-11-28-2.md、2026-11-28-3.md |
| `broker` | 5 | ADR-001-SDK控制面与Detached-Worker-Broker.md、cospan-可迁移清单.md、WS-P3-A-Broker生命周期与IPC接口设计.md |
| `supervisor` | 5 | 第二轮调查-dsh-xdpool作为GPTSupervisor通信基础.md、WS-P1-001-3082通道与Supervisor接入可行性.md、Whale-Supervisor-设计增量-V1.1.md |
| `报告` | 5 | WS-P2-初始化与通信原型报告.md、WS-P3-C1-E-受控实验报告.md、WS-P3-C2-R1-接口契约修订报告.md |
| `agent` | 4 | WS-P1-001-3082通道与Supervisor接入可行性.md、WS-P1-001-补充-任务闭环六问.md、supervisor-pattern-研究.md |
| `ws-p3-a` | 4 | WS-P3-A-Broker生命周期与IPC接口设计.md、WS-P3-A-修订四-架构审查补充.md、WS-P3-A-修订四补丁.md |
| `ws-p3-b2` | 4 | WS-P3-B2-设计.md、WS-P3-B2-修订一-契约核对.md、WS-P3-B2-修订二-broker_net整合.md |
| `删掉` | 4 | 第8集-说话病台词草稿.md、AI便利店-第8集-删掉-剧本.md、第8集v2-制作与验收记录.md |
| `cgroup` | 3 | WS-P3-F1-补充-cgroup实测.md、p3f1-cgroup-experiment.md、p3f3-restart-reclaim-experiment.md |
| `dispatcher` | 3 | WS-P3-E3-RequestDispatcher-设计.md、WS-P3-E3-实现报告.md、WS-P3-B2-实现报告.md |
| `dsh` | 3 | DSH电脑端三模块只读调查报告.md、电脑DSH目录结构.md、第二轮调查-dsh-xdpool作为GPTSupervisor通信基础.md |
| `unit` | 3 | p3f1-cgroup-experiment.md、p3f3-restart-reclaim-experiment.md、p3f4-kill-aba-实验报告.md |
| `ws-p3-c2-r2` | 3 | WS-P3-C2-R2-设计补充与架构闭环.md、WS-P3-C2-R2.1-持久化与租约补充.md、WS-P3-C2-R2.2-提交水位与启动意图.md |
| `ws-p3-e` | 3 | WS-P3-E-实现报告.md、WS-P3-E-接口补充说明.md、WS-P3-E-实施设计.md |
| `修订二` | 3 | Whale-Supervisor-设计增量-V1.1.md、WS-P3-E3-RequestDispatcher-设计.md、WS-P3-B2-修订二-broker_net整合.md |
| `修订四` | 3 | WS-P3-A-修订四-架构审查补充.md、WS-P3-A-修订四补丁.md、WS-P3-A-修订四补充说明.md |
| `图生` | 3 | WorkBuddy-图生3D-需求.md、JJ_qipao-交付说明.md、豆包-图生视频草稿.md |
| `实验` | 3 | p3f3-restart-reclaim-experiment.md、WS-P3-G-归属认领与取消代际安全.md、p3f4-kill-aba-实验报告.md |
| `评估` | 3 | dsh-orb-评估.md、小米反诈模块-影响评估.md、手机变AI与短信转发-评估.md |

---

**下一步（我自己判断，不是自动做）**：
1. 挑出现次数最高、且我确实又重写了一遍流程的那个
2. 问自己：下次遇到同样的事，我会忘掉哪一步？
3. 写 `~/.dsh/skills/<名字>/SKILL.md`，只写那一步 + 关键命令
4. 写完从这张表里划掉，别重复沉淀
