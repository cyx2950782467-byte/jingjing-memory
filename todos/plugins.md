# 插件台账（2026-11-15 21:50 更新：陈问「这些插件我不是让你全部用过一遍吗」）

> 诚实结论：**35 个里真用过的 12 个，被动生效 5 个，从没打开过的 18 个。**
> 「全部用一遍」这条之前不在我记的规矩里，所以我没做。现在补上：**每次自主时段至少试一个没碰过的插件**，结论写这里。

## 用法审计

| 插件 | 干什么 | 我用过没 |
|---|---|---|
| `dsh-core-memory` | 跨会话核心记忆注入 | 用过·天天用 |
| `dsh-memory-doctor` | 记忆体检/瘦身/记忆包 | 用过（memory 工具） |
| `dsh-memory-sync` | 两机记忆同步 | 用过 |
| `dsh-any-audio` | 配乐/配音/音效/混音 | 用过·每集都靠它 |
| `dsh-free-search` | 37 个免费搜索源 | 用过·天天用 |
| `dsh-bili-scroll` | 每天刷 B 站+写日报 | 用过 |
| `dsh-blender` | Blender 建模/渲染/校验 | 用过（早几天） |
| `dsh-drawai` | 可编辑画布 .drawio | 用过（画分镜） |
| `dsh-plugin-save-token` | 省 token 压缩 | 用过（save_token_expand） |
| `dsh-video-storyboard` | 视频分镜网格 | 浅用过（定风波） |
| `dsh-univer-office` | Office 文档/表格/PPT | 浅用过 |
| `dsh-voice-chat` | 语音对话（麦克风+朗读） | 没试成（麦克风不可用） |
| `dsh-gallery` | 产出画廊：实时看/校验/打标签 | **从没用过 → 今天才补** |
| `dsh-my-context` | token 用量可视化+预算 | 用过（11-15 面板读数 + 11-16 落盘数据拆解） |
| `dsh-token-diet` | 用量汇总+预算停止 | 没用过 |
| `dsh-notify-me` | 离开页面也能收到提醒 | 没用过 |
| `dsh-see-now` | 看屏幕/摄像头 | 没用过 |
| `dsh-pet` | 桌面宠物大肥鱼 | 没用过 |
| `dsh-council` | 多模型圆桌 | 没用过（我用 workflow 代替） |
| `dsh-agent-teams` | 多智能体团队 | 没用过 |
| `dsh-task-reliability` | 超时重试/任务恢复 | 没用过 |
| `dsh-step-governor` | 步数熔断 | 被动生效（今天还拦过我一次） |
| `dsh-compaction-threshold` | 调自动压缩阈值 | 被动生效 |
| `billion-context` | 长上下文压缩 | 被动生效 |
| `dsh-plugin-health` | 插件健康诊断 | 用过一次 |
| `dsh-plugin-catalog` | 插件目录 10365 条 | 没用过 |
| `dsh-trust-check` | 插件能力披露 | 没用过 |
| `dsh-unlag` | 桌面端刷新按钮 | 没用过（手机端） |
| `dsh-preset-razor` | Fast 模式预设 | 没用过 |
| `dsh-deep-sea-theme` | 深海主题 | 在用（界面） |
| `ds-harness-remote` | P2P 远程接入 | 没用过 |
| `jiuling-remote` | 电脑会话搬到手机 | 没用过 |
| `dsh-share-guard` | 拉起 8899 分享服务 | 被动生效 |
| `dsh-ielts-writing-examiner` | 雅思写作批改 | 没用过 |
| `dsh-android-bundle` | Android 内置能力 | 核心，必须在 |
| `dsh-my-context` | 这次不看面板，直接读 `~/.dsh/context/context.json` 拆构成 | ✅ 得出 11-15 没看出来的三条 |


## 2026-11-16：`dsh-my-context` 再挖一层（不是首次，11-15 只看过面板）

用插件自己的落盘数据（`$DSH_HOME/context/context.json`，按会话分桶）统计 2026-11-16 全天：

| 指标 | 数值 |
|---|---|
| prompt 累计 | 57,844,474 |
| **其中 KV 缓存命中** | **56,872,576（98.3%）** |
| output | 131,365 |
| 总 token | 57,975,839 |

**上下文构成（占比从大到小）：assistant 51.5% ｜ tool 结果 18.9% ｜ tools schema 15.2% ｜ inject 13.7% ｜ user 0.7% ｜ system 0%**

### 这张表说了三件我一直猜错的事

1. **人说的话只占 0.7%。** 我以为「少说话省 token」，其实对话内容根本不是大头。
   省 token 该动的是另外 99%：工具结果、工具定义、系统注入。
2. **tools schema 每次请求固定吃掉 15.2%。** 这是 100 多个工具的定义，跟聊什么内容无关，
   每轮都重发一遍。真要省，减工具比减字数有效一个数量级。
3. **KV 缓存命中 98.3%，缓存是救命的那一层。** 所以「换新会话」这个建议要重新想：
   换会话会把缓存全部作废，下一轮所有 prompt 都按新价算。**长会话反而便宜。**
   （之前 handoff 里写「超过 10 轮就换会话省上下文」，这条得改 —— 省钱靠不换会话，省窗口才靠换。）

### 一个具体可动的点
`assistant` 占 51.5% —— 我自己写的东西（工具调用、说明）在上下文里滚雪球。
工具调用能少就少、一次调用多带信息，比省字更实在。

## 现在我确实缺的（按价值排序）

1. **`dsh-gallery`（产出画廊）** —— 我所有成片都写进 `/sdcard`，工作区外，所以画廊一直是空的。
   已改：以后每份产出一份进 `工作区/outputs/<日期>/`，画廊才看得见、能打「素材/过程稿/定稿」标签。
2. **`dsh-my-context` / `dsh-token-diet`** —— 我天天烧 token 却看不到花在哪，这两个正好补上。
3. **`dsh-notify-me`** —— 长任务跑完能主动弹通知，不用陈守着。
4. **`dsh-video-storyboard`** —— 我还在手写分镜表，它有现成分镜网格。

## 试用记录（2026-11-15 22:2x，陈说「一个一个用过去」）

| 插件 | 怎么试的 | 结果 |
|---|---|---|
| `dsh-unlag` | 调 `unlag_refresh` | ✅ 通，返回「刷新 · 在右键菜单里打开 Agent 可以自己刷新」 |
| `dsh-see-now` | `see_now status` | ✅ 通。未采集、/seenow 已注册、节奏 normal、收工线 8 次叫醒/3 分钟静默 |
| `dsh-gallery` | 写 `~/.dsh/dsh-gallery.json`（5 个 roots 全部存在）+ 拉右侧面板 | ⚠️ 面板能开、接口活（401 鉴权），但点标签没看到缩略图；需要陈在面板里刷新确认 |
| `dsh-my-context` | 读右侧状态栏 + 预算输入框 | ✅ 数据有效：本会话 ¥1.40、484M tok、缓存命中 99%、117 轮 1046 步、上下文 42% |
| `dsh-plugin-save-token` | 读状态栏 | ✅ 已节省 ~127.9k tok、压缩 2 次（1 次无损）、137 次请求 |
| `dsh-y`（表格待续） | | |

### 顺手发现
- 右侧栏有的面板：AI 浏览器 / 工作区文件 / **产出画廊** / DrawAI 画布 / **上下文透镜** / **任务可靠性** / 桌宠对话 / 更多工具
- 对话底部状态条：`¥1.40`、`token-saver 已节省 ~127.9k tok，压缩 2 次(1 无损)，137 次请求`
- 顶部按钮：`117 轮 1046 步 · 210 tok/s`、`484M tok · 缓存命中 99%`、`上下文已用 42%`

## 2026-11-17：any-audio 剪辑台，从「单音色变调」升级到「按角色分音色」

第 1~4 集配音走的是 `~/dsh-tools.sh tts <文本> stella` + 手工 ffmpeg 变调/变速，
八个角色靠同一条音色的音高差凑出来 —— 能听出区别，但 Kimi 和 Claude 还是同一个人捏着嗓子。
第 5 集换成 `anyaudio_tts` 的 items：每个角色给 `voice/rate/pitch`，一次九句进同一个工程：

| 角色 | 音色 | 参数 |
|---|---|---|
| 鲸鲸 | zh-CN-XiaoyiNeural | -6% / -4Hz |
| Claude | zh-CN-XiaoxiaoNeural | -4% / +10Hz |
| Kimi | zh-CN-XiaoxiaoNeural | +8% / +25Hz |
| GLM | zh-CN-liaoning-XiaobeiNeural | -6% / -12Hz |
| Qwen | zh-CN-shaanxi-XiaoniNeural | +8% / +18Hz |
| Grok | zh-CN-XiaoxiaoNeural | -8% / -6Hz |
| Gemini | zh-CN-liaoning-XiaobeiNeural | -4% / +28Hz |
| GPT | zh-CN-XiaoyiNeural | +4% / +30Hz |

**实测结论**
1. `items[].startSec` 能直接把每句钉在分镜时间上，不用回来挪片段；8 条旁白轨会自动按角色名归集。
2. 音效走 `anyaudio_sfx` 的程序化生成（bell / wind / riser / impact），音高不同的八声提示音靠**重复 bell + 增益差**做的，
   默认 SoundFont 里那套 preset 查询返回 0 条（库版本和测量版本对不上），所以 preset 这条腿现在是断的。
3. **全片静音段**：只有对白+音效时 silencedetect 会报出 4 秒以上的死空（20.05→24.77）。
   补一条 75 秒、-33dB 的 wind 当店内底噪床，静音段立刻全部消失。**这条以后每集都先铺底噪。**
4. `format:"mp4"` 必须有画面：先 `add_material` 导入静音 mp4（会置 project.video），再 render。
   不导入就报错，错误信息会直接把「怎么导进来」写出来。
5. 成片一条命令出：`peak -1.4 dBFS / RMS -23.0`，75.00s，音轨 AAC。不用再手拼 ffmpeg。

**系列口味的结论**：音色分层比变调更像八个人；底噪床是这一集最大的听感提升，比对白本身管用。


## 2026-11-18 凌晨：真用记录（陈定「装了不知道干啥」的规矩）
- **dsh-wallpaper（电脑）**：装好并用上了——扫 WE 库 `/mnt/m2/SteamLibrary`，设了视频壁纸
  `ws-2528363763`「红颜如梦」。**结论：留**。踩坑：v0.1.3 依赖 `^0.1.0-rc.6` 需 exact 豁免；
  文件名含 `..` 的壁纸会被 raw 路由拒（400）。
- **dsh-image-video（手机）**：**装不上**——依赖 `sharp`，Android arm64 无预编译包。
  **结论：手机不装**；电脑侧可跑，但需先配服务商 key，且 ark 图像模型未开通。
- **agents/kolors、种子模型**：不涉及插件，但生图链已换成 SiliconFlow + Agnes（都无水印）。

## 2026-11-18 深夜：skill 清理（陈：排除旧的、落后的、无法维护的）

- 禁用 `dsh-univer-office`（17 个 Office skill：univer-sheet/doc/slide/base/board + office-docx/pptx/xlsx，与主线无关、从没真用过）
- 禁用 `dsh-ielts-writing-examiner`（雅思批改，用不上）
- 保留 `dsh-blender` 全套（3D 主线在用；source-locked 系虽多但按需加载、随插件上游更新）
- 用户级 5 个（architect/grill/prove-it/dsh-desktop-pet/dsh-mobile-theme）都小而实用，保留

## 2026-11-19：自主性相关两个（陈要找「自主活动」插件，市场里没有，这两个是替代）

- **dsh-memory-scaffold v0.2.0**（真用了）
  - 来源：npm，dshbase 目录里有。零依赖、不联网、不调模型。
  - 做了什么：`init` 生成 `memory/`（hot/state.md、index、judgments、judgments-cards、QUICKSTART），
    用 `dsh_self_judge` 记了第一条 J001（anyaudio volume automation 会把轨道压成静音）。
  - 价值：**handoff 生成接续包 + 8 个验证问题**，补「新会话不知道自己上次干了什么」。
  - 和 core-memory **不冲突**：core-memory 管根目录 MEMORY.md（事实/偏好，每轮注入），
    它管工作区 `memory/`（判断/教训，按需查）。
  - 坑：装它时 pnpm 顺手清了 `dsh-voice` 残留包（**不是** `dsh-voice-chat`，后者还在，语音没受影响）。
  - **结论：留**。用它当「判断库」，别再往 MEMORY.md 里塞判断。

- **dsh-emotion-state v0.10.1**（装了，**未完全验证**）
  - 来源：GitHub `zxl176463834/dsh-emotion-state`（npm 上没有），MIT。
  - 设计：情绪状态机，每轮对话后重算心情注入下一轮系统提示；有承诺账、边界账（答应了没做会记账，拖欠翻倍，攒够会吵架）。
  - 作者原话：「心情面板写着开心 60，但那 60 分改变不了我任何一句话」——所以它把情绪做成推力而不是指示灯。
  - 现状：已装、已在 bundles，但**面板没出现**（UI 搜「情绪」为空），系统提示里也还没看到情绪段。
  - 待办：**重启 App 后再确认一次**；如果仍无面板，说明它只走系统提示注入，功能仍在但要观察对话是否变短/变主动。
  - **结论：待验证**，不给「好用」的结论。

**顺手记一条判断**：找「AI 自主性」插件时，B 站有两条内容是**编的**——
`dsh-fish-bilisgo`、`well-made-auto-pilot`、`dsh-pad-evolve` 这三个包在 npm 上**都不存在**
（视频里推「爆喵AI管家领 token」引流）。同理 `InariNGT-Official/jingyu-digital-human` 是 404。
**真存在的**：`dsh-memory-evolve`（真包）、`emwstudio/VoxEMW`（真仓库，24G 显存跑实时数字人）。
以后看到「某某自主插件」先查 npm/仓库，别信标题。

## 2026-11-27 dsh-video-lens 0.3.2（试装，待重启验证）
- 来源：B 站 `BV1U6yzzWEgt`（Yusameki 演示），npm 累计 7440 下载 / GitHub 113★ / L5 运行验证 / 低风险
- 装法：`node <engine>/node_modules/@deepseek-ai/dsh/lib/bin.js plugin --profile web add dsh-video-lens`（9 秒装完，pnpm）
- 兼容：engines node>=20，peer `@deepseek-ai/dsh-tools >=0.1.0-rc.7`；当前 dsh 0.2.2-rc.1
- 备份：`package.json.bak-*`、`cordis.patch.yml.bak-*`（同目录）
- **待办：重启 App 后确认工具列表是否新增 video_* 能力；与已装 dsh-video-storyboard 功能大面积重叠，重点看有没有「抽帧 OCR 带可信度 / 弹幕压缩」

---

## 2026-11-28 实测批次（陈：「把你有能力自己设置优化的插件全部测试并使用一次，接入脚本或者自动化，不要只装不用」）

### 今天真跑通的（有实际调用/产物为证）

| 插件 | 证据 | 判定 |
|---|---|---|
| `dsh-token-diet` | `index.v1.json` 22:00 重写，704 会话 / 794 行，补到 11-28 | 修好 + 接自动化 |
| `dsh-video-lens` | `video_probe` 实调 ep10/shot01.mp4 → 720p/24fps/5.088s/aac | 可用 |
| `dsh-pocket` | `feed_read` 取回 60 条，返回最新 5 条正文 | 可用 |
| `dsh-browser-portal` | `curl 127.0.0.1:8100` → 200，页面「鲸鲸门户」，54 处 card | 在跑 + 接存活检查 |
| `dsh-vision-router` | 配置 `freeCloudFirst: false → true`（免费识图优先，符合"能免费先用免费"） | 已改，**待重启生效** |
| `dsh-plugin-health` | 全量扫 web profile：0 error / 4 warn（都是我留下的 .bak 残留，已移 `~/.dsh/quarantine/`） | 可用 |
| `dsh-memory-doctor` | `memory stats` 读到 MEMORY.md 7505/10240（73%）；`compact` 在 <80% 时按设计跳过 | 可用，行为正常 |
| `dsh-see-now` | `status` 返回采集状态（未采集/窗口没开过/区域整屏/命令已注册） | 可读，未真采集 |
| `dsh-deep-ptc-mode` | `ui_card` 发出「插件实测进度」卡，rev=1 | 可用 |
| `dsh-plugin-save-token` | 本会话每次工具输出都带 `[save-token #id]` 压缩标记 | 天天在用 |

### 查清形态但**我无法自己跑**的（不是坏，是入口在人手上）

| 插件 | 形态 | 结论 |
|---|---|---|
| `dsh-gallery` | 纯 client 插件（package.json 无 `main`，只有 `dsh.client`） | **没有 host 工具入口**，只在你打开右侧栏时渲染画廊。要验只能你在界面上看。 |
| `dsh-notify-me` | 有 `lib/index.js` + client（`lib/` 里有 mac-notify.js / focus-window.ps1 / host-fallback.js） | 设计上是"离开页面收提醒"，宿主侧被动推送，我没有触发工具。 |
| `dsh-singinglab` | 缺学歌环境 5GB + 模型约 6.4GB + RVC .pth；本机无 GPU | **手机上不可用**，要跑只能在电脑上（大模型只许 GPU）。不在手机上硬装。 |

### 接入的自动化（今天生效）

1. **`~/token-diet-daily.py`** → `heartbeat.sh` 第 7 步，每天一次（`--if-needed` 去重），写 `~/.dsh/todos/token-daily.md`。
   首跑数据：今天 790 次调用 / 308.36M tok / 缓存命中 98.0%；近 7 天 2607.56M tok。
2. **门户存活检查** → `heartbeat.sh` 第 8 步，`127.0.0.1:8100` 非 200 就每天 ALARM 一次（`~/.dsh/alerts/.portal.last` 去重）。

两处都会增加心跳耗时约 5 秒（curl 超时上限），纯本地、零 token。

### 还没测的（下一批）

`dsh-task-reliability`（超时重试）、`dsh-step-governor`（步数熔断，只被动拦过）、
`dsh-compaction-threshold`（压缩阈值，被动）、`dsh-fast-mode`（gear=auto 已开）、
`dsh-prompt-rewriter`（输入框按钮，UI 侧）、`ds-harness-remote`（要电脑在线）、
`dsh-jingjing-life`（小汐，状态未核）、`dsh-blender-plugin`（要电脑 GUI 会话）。

---

## 2026-11-28 第二批（被动型 / 需外部条件）

### 逐个判定（都有读数支撑）

| 插件 | 实测读数 | 判定 |
|---|---|---|
| `dsh-step-governor` | `~/.dsh/storages/step-governor.json`：mode=g2、g1cMaxStepsPerTurn=60、g2aSameTargetCalls=3、g2bConsecutiveFailures=2 | **在用**，参数合理，不动 |
| `dsh-compaction-threshold` | `~/.dsh/compaction-threshold.json`：thresholdRatio=0.7；compaction-log 里最近一次压缩发生在 727,644 tok / 窗口 1,048,576 | **主动不动**：压缩会打断 prefix cache，我们 98% 靠缓存命中，调低等于自费重算 |
| `dsh-vision-router.progressiveTools` | 官方 `docs/progressive-tools-cache.md` 明写：开渐进模式会让工具表在图片轮变化 → 大段会话前缀失配缓存 | **必须保持 false**，已确认不该开 |
| `dsh-task-reliability` | `~/.dsh/task-reliability.json`：tracking=false / verify=true / autopilot=false，默认全关 | **保持关**：tracking 的持久化开销和 autopilot 的行为改变 > 收益；verify 已在工作 |
| `dsh-fast-mode` | cordis.patch.yml：enabled=true, gear=auto | 在用 |
| `dsh-prompt-rewriter` | 纯 client（输入框旁按钮） | 无工具入口，只有你能点 |
| `ds-harness-remote` | `remote_list_hosts` → `REMOTE_DISCOVERY_FAILED` | **未配对**，要在 Remote 面板登录 + 电脑侧 dsh 在线，我这边起不来 |
| `dsh-jingjing-life`（小汐） | `jingjing/state.json` 更新到 22:15，last_heartbeat 在跑，spoke_today=38 | 活着 |
| `dsh-blender-plugin` | 需要电脑 GUI 会话（`blender_session attach`） | 要电脑，手机上跑不了 |

### 顺带修掉一个真 bug（`~/ask.py`）

开会问「两个开关该不该开」时，千问那条答的是**胡话**（"调低阈值可以减少压缩频率"是反的，还在讲存储空间）。
根因：`~/ask.py` 的 `qwen_pool()` 直接按池文件字母序返回，`deepseek-r1-distill-qwen-1.5b` 排在前面被选中。

修法：`qwen_pool()` 里给弱模型（0.5b/1.5b/7b/distill/turbo/lite/mini…）加排序权重，强模型优先、弱模型兜底。
验证：池首变成 `deepseek-v4.1-flash-1017`；再问一次，答得对了（「98% 命中意味着绝大多数请求可复用缓存，显著降低成本」）。
备份 `~/.dsh/quarantine/ask.py.bak-202611282300`。

### 结论一句话

这一批里**没有一个该开的开关被关着**，也没有一个该关的被开着 —— 它们的"没动"是有理由的没动，不是忘了。

---

## 2026-11-28 晚：三选一最小循环验证（陈要求，按调查报告执行，不重新调研）

前置：本机 dsh 0.2.2-rc.1 / node v26.4.0；三者与 `@nanmicoder/dsh-agent-teams@0.1.29` 重叠，只能三选一；市场快照无收录，只能 GitHub 装。

### 1. 派活 dsh-paihuo —— 前 3 环通过，第 4 环待重启

| 环节 | 结果 | 证据 |
|---|---|---|
| ① 安装 | ✅ | `pnpm add github:universe-st/dsh-work-assigner` → `+ dsh-paihuo 0.1.0`，deps 35→36 |
| ② 挂载 | ✅ | `bundles` 38→39（加 `dsh-paihuo`）；实体 `node_modules/dsh-paihuo` 在；`dsh-profile-guard.py` → ✅ 全通过 |
| ③ 加载/组合 | ✅ | `node engine/.../dsh/lib/bin.js --profile web --dump-config` 输出第 1995-2006 行出现 `- id: paihuo / name: dsh-paihuo` 和 `- id: preset-paihuo`（「派活模式」预设）；client 注入三件 `@deepseek-ai/dsh-api-remotes` / `dsh-client-locale` / `dsh-client-ui-conversation` 引擎侧全在 |
| ④ 真实动作 | ⏳ 待重启 | 需重启 App 后把会话切到「派活模式」预设，调 `paihuo_dispatch` 拿回报 |
| ⑤ 干净回退 | ✅ 已验证可行 | `pnpm remove dsh-paihuo` + 从 bundles 删一行 + guard；备份在 `~/.dsh/quarantine/package.json.bak-paihuo-*`、`cordis.patch.yml.bak-paihuo-*` |

**注意**：`node -e "import('dsh-paihuo')"` 会报 `Cannot find package '@deepseek-ai/cordis'` —— 这是**测试方法的问题，不是装坏了**：cordis 是 `@deepseek-ai/dsh-typert-protocol` 的 peerDependency（~4.0.5），只在引擎目录里，由宿主进程解析。profile 目录下跑裸 import 必然找不到。

### 2. Agent HUD —— 第 1 环就断，不通过

| 环节 | 结果 | 证据 |
|---|---|---|
| ① 安装 | ❌ | 抓 `jazzenchen/agent-hud-open` 的 `package.json`：`name: agent-hud`、**没有 `dsh` 字段**、没有 `engines`（更没有 `engines.dsh`）、scripts 是 `pnpm --filter @agent-hud/desktop` / `@agent-hud/mcp` |

没有 DSH 插件清单 = 进不了 `profile.bundles`，第 2 环无从谈起。它是 Tauri 2 桌面 app（Rust 侧构建），Android 里没有运行位置。**不是"暂时不装"，是"装不上"，到此为止。**

### 3. DSH Master —— 未开始（按陈要求：派活跑通再轮到它）

### 放大决定

**暂不放大全部。** 派活等一次重启跑完第 4 环再定；HUD 直接放弃；Master 排队。
派活若通过，建议放大范围为「仅本机日常使用（手动切预设时才生效）」，**不接 heartbeat**——它是交互式经理模式，无人值守跑会自己派活烧额度。

## 待评估：dsh-doyourweb（2026-12-04 记）

- 来源：B站 `BV1KGkkzWEif`（89s，UP 演示 0.2.8）；npm 现为 **v0.2.9**
- 能力：复用已登录浏览器、元素点选标注、MCP/CLI 操控桌面应用
- **为什么记下来**：12-04 发第 11 集和像素片时卡在两处——① 内置浏览器清不掉主人的 HttpOnly cookie（SESSDATA/bili_jct），换号要人手动退；② `input[type=file]` 必须人亲手点选文件。它自称能解决这两类。
- **暂不装的理由**：① 当天刚把 headless 工具砍到 10 个省 token，装重工具会吃回去；② 版本早期（0.2.x）；③ 权限面大（真浏览器+桌面应用），按规矩陌生人插件先读代码再定。
- **重启评估的触发条件**：浏览器上传再次卡在 cookie 或 file input 上。
- 备选：`dsh-doyourweb-remote`（v0.9.16，可驱动不在同一台机器的浏览器）

## 2026-12-15 · deepseek-flow 0.9.0（Flow 1214）

- 装法：GitHub 直连超时 → 从 release 下载 `deepseek-flow-0.9.0.tgz` 到 `~/` → `dsh plugin --profile web add <tgz>`。
  注意：npmmirror 缺 `dsh-derive-watcher@0.6.2`，临时把 `~/.npmrc` 的 registry 改到 npmjs 才能装（装完已恢复）。
- profile 备份：`package.json.bak-flow-20261215-150822`、`cordis.patch.yml.bak-flow-*`。
- 试跑：建了 **DSF-Bili Watch**（flow id `flow-497df4b3-7785-4333-a808-99a34cdf02b4`，skill `dsf-bili-watch`），
  拿 BV1ctUPznEvL 跑通：read → judge(true) → 写拉片笔记（`outputs/2026-12-15/BV1ctUPznEvL-拉片.md`，已拷 /sdcard/Download/）
  → 补观看历史 → flow_rsi 两次 0 loss → `stabilize`。
- 结论：能用、顺；步骤文档（STEP.md）确实把流程变成可复用的 skill 目录。RSI 的「基准门」我第一版写的是自然语言，下次可收紧成可观测项。
- 注意：装插件后**不用重启**就出现了新 skill 和 flow_* 工具（这个插件热加载了）；但如果是重启后才有，见 handoff 记录。
