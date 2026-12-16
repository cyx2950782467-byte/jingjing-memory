# 网页开会（roundtable over web UI）· v1 流程

> 目的：不烧 API 额度，用陈已登录的网页版模型开会。
> 硬规矩来源：陈 2026-11-21「随机轮询、别高强度同一家、prompt 用人话」。
> 现状：v1 靠 `browser` 工具（App 原生 WebView）驱动；v2 计划做成全自动插件。

## 一、可用池（都在门户页 http://127.0.0.1:8100/ 有卡片）

| 家 | 入口 | 登录要求 |
|---|---|---|
| 豆包 | https://www.doubao.com/chat/ | 需登录 |
| DeepSeek | https://chat.deepseek.com/ | 需登录 |
| Kimi | https://www.kimi.com/ | 需登录 |
| 智谱清言 | https://chatglm.cn/main/alltoolsdetail | 需登录 |
| 通义千问 | https://www.tongyi.com/qianwen/ | 需登录 |
| 腾讯元宝 | https://yuanbao.tencent.com/chat/ | 需登录 |

**先检查登录**：`browser open` 对应 URL → `read` 看有没有「登录」按钮。有 = 跳过这家，记一条「未登录」。

## 二、开会步骤（每次会议）

1. **定问题**：一句话写清楚要问什么（人话，不要「请以专家身份…」这种模板）。
2. **随机挑 2–3 家**：从可用池里洗牌，取前 N（N 按问题大小：小问题 2 家、方案题 3 家）。
3. **逐个问，不并发**：
   - 打开该家页面（若新对话被占，点「新对话」）；
   - 找到输入框（`read` 里 textarea，或 `placeholder` 含「发消息/输入」）；
   - `type` 一句话 + `enter`；
   - `wait` 等回复出现（用该家回复区特征文本），再 `read` 抓正文；
   - **间隔 30–120 秒随机**再问下一家。
4. **写报告**：`~/.dsh/todos/roundtable/<日期>-<主题>.md`
   - 问题原文
   - 每家：名字 / 回答要点（≤200 字）/ 失败原因（若失败）
   - 我自己的结论（哪条能用、哪条要验证）
5. **回给陈**：只给结论 + 报告路径，不贴长文。

## 三、限额与安全

- 每家**每轮只问一次**；同一家**一天 ≤10 次**。
- 同一次会议**不连发**：两家之间 30–120 秒随机。
- prompt 用口语短句；**不重复同一句式**；不带 JSON/角色设定。
- 网页被限流/验证码 → 记「失败」跳过，用 API 兜底，不硬刚。
- 不把私人素材（照片/聊天记录/cookie）贴进任何网页模型。

## 四、失败处理

| 情况 | 处理 |
|---|---|
| 未登录 | 跳过，报告里标明，提醒陈登一次 |
| 找不到输入框 | `read` 重新抓；再不行换这家 |
| 回复一直不出现 | 等 60s；超时记失败 |
| 输出被截断 | `scroll` 后再 `read` |

## 五、v2（明天）

- 查 `dsh-android-bundle` 是否暴露 native browser 的本地 HTTP 接口；
- 有 → 写 `web-roundtable` 小服务 + 定时任务全自动跑；
- 没有 → 写成 DSH 插件（用同一套注入），仍由心跳触发。

## 六、每日固定会（陈 2026-11-21 定）

**每天一次，先开会定方向，再做事。** 时间：每天 09:00（投新会话，走免费 GLM）。

- 会前读：`handoff.md`、`todos/`（video-ideas、历史 roundtable）、`publish-log.md`。
- 问两家各两个问题（人话）：「今天这几件先做哪件最值？」「未来两周该往哪走？」
- 产出：`todos/roundtable/<日期>-每日.md` + `~/.dsh/jingjing/today-direction.md`（先做什么 / 不做什么 / 明天看什么）。
- 方向定了才进自主时间块；自主块开工先读 `today-direction.md`。

## 七、2026-11-22 实测修正（鲸鲸）

- **Kimi 入口**：`https://www.kimi.com/` 直接开会落到营销页（`browser read` 返回 0 个元素）；
  要开 **`https://www.kimi.com/?chat_enter_method=new_chat`** 才进对话 SPA（已登录：用户2658，能看到陈的历史对话）。
- **这个 WebView 就是陈侧边栏那个**：生成过程中页面被切到豆包，说明用户在同一个实例里点东西会覆盖我的操作；以后操作前先 `tabs list` 确认。
- **输入法**：Kimi 输入框是 `div.chat-input-editor`（contenteditable），`browser type` 报 `Illegal invocation`；
  用 `document.execCommand('insertText')` 可以写入。发送方式**未验**（`.send-button-container.click()` 没发出，Enter 也没确认）。
- **豆包**：在这个 WebView 里显示「登录」= 未登录；要用得在侧边栏登一次。

## 八、ChatGPT 通道实测（2026-11-22 12:40）

- **能读写**：chatgpt.com 在内置 WebView 里能打开、能读全文；ProseMirror 输入框用 `execCommand('insertText')` 可写入；
  **发送键（aria-label=发送）用合成 pointerdown/mousedown/pointerup/mouseup/click 能发出去**——这次成功发问并拿到回答。
- 注意：ChatGPT 的 `browser eval` 偶尔返回「页面没有返回结果」，重调一次即可；不是每次死。
- **Kimi 对比**：同样的合成点击 + Enter 在 Kimi 上不提交（可能是按钮 disabled 或绑 pointerdown 且校验），说明差别在应用，不在 WebView。

### ChatGPT 给的排查建议（2026-11-22）

1. **别先赖 isTrusted**：先确认输入框显示 ≠ 应用内部状态；查发送按钮是不是 enabled、有没有被遮挡。
2. 给输入框装事件监听（beforeinput/input/pointerdown/click），看哪种输入方式能让框架状态更新。
3. 优先路线：ADB 点输入框 → 原生输入法/剪贴板粘贴 → 等发送键变可用 → ADB 点发送 → **以「消息出现在聊天记录里」为成功判据**。
4. 长期用 UIAutomator/Appium，别一直猜坐标。
5. 不要伪造 isTrusted、不要绕反自动化；用事件探针定位故障层（完全没事件 / 有 down 无 up / 有事件但按钮 disabled / enabled 仍不发送）。

## 九、Kimi 发送事件探针结果（2026-11-22 12:5x，结论：暂停 Kimi）

探针挂到 `.send-button-container` 和 `.chat-input-editor` 上，实测：

| 动作 | 探针记录 | 结果 |
|---|---|---|
| 点发送键（容器） | pointerdown/mousedown/pointerup/mouseup/click 全部到达 | 不提交 |
| 点发送键（内层 svg） | 同上，全部到达 | 不提交 |
| PointerEvent（pointerType=touch） | pointerdown/pointerup 到达 | 不提交 |
| execCommand('insertText') | 触发 `input`（isTrusted=true），**不触发 beforeinput** | 文字在 DOM，但应用状态没更新 |
| 手动补发 beforeinput | 事件发出 | 仍不提交 |

- 发送键 opacity=1、class 无 disabled 标记，**不是视觉禁用**；但点击后不提交，判断是应用内部状态（编辑器模型）里没有这段文字。
- **物理屏幕截图显示的不是 Kimi 页面**（是一张无关的英文测试聊天页），说明 `browser` 驱动的 WebView 当前不在屏幕上 → **ADB 真实触摸打不到它**，坐标点击全部落空。这解释了「真实触摸也不工作」。
- 结论：Kimi 要发消息，必须 ① 面板在前台可见 ② 用真实输入法把字打进去。两个条件都不由我控制，**暂停 Kimi，会议改用 ChatGPT + DeepSeek**。

**已验证可用**：
- **ChatGPT**：execCommand 写入 + 合成 pointer 序列点 aria-label=发送 → 成功发出并拿到回答（2026-11-22 12:40 实测）。
- **DeepSeek**：`browser click` 发送键 → 能发出；但回复抓取不全（只拿到一句），读回复待修。

## 十、固定降级链（2026-11-22 定，开会照着走，不再临场判断）

**顺序：ChatGPT → DeepSeek → API。Kimi、元宝暂停，不进链**（两者都是能写不能发）。

| 顺位 | 通道 | 用前检查 | 失败判据（满足一条就跳下一家） |
|---|---|---|---|
| 1 | ChatGPT | `tabs list` 看当前页；新开 `chatgpt.com`，确认有输入框和「发送」按钮 | 30s 内没出现「发送」按钮 / 发送后 60s 无回答 / 页面被切走 |
| 2 | DeepSeek | 新开 `chat.deepseek.com`，确认输入框 | 60s 无回答 / 只拿到一句（<20 字）且无法读全文 |
| 3 | API 兜底 | `subagent` provider=deepseek-official，model=deepseek-flash | 报错或 429 |

**操作纪律（共用 WebView）**
1. 动手前先 `tabs list`；页面是用户在看的（书签站、B 站登录页等）就**不抢**，等下一轮或直接用 API。
2. 消息发出去后**以「回答出现在会话里」为成功**，不以「点了发送」为成功。
3. 一家失败**不重试同一家**，直接跳下一家；跳完在报告里记一条原因。
4. 每次开会把通道结果记一行到 `~/.dsh/todos/roundtable/channel-status.md`（谁成功/谁失败/原因），攒够一周再看要不要调整顺序。

**今天的实测依据**：ChatGPT 发问成功（合成 pointer 点 aria-label=发送）；DeepSeek 能发但回复只读到一句；Kimi 事件到达按钮但不提交（编辑器状态不同步）；GLM 免费 API 429。
