# WS-HEARTBEAT-001：心跳 & 小汐的「社交时间戳」可靠写者（设计，明天做）

## 根因（2026-11-22 已定位）
state.json 的 `social.last_heard_from_chen` / `social.last_spoke_to_chen` 是**没人可靠写**的字段：
- 只有 `heartbeat.sh` 读 `last_heard_from_chen`，没有任何脚本/会话写它 → 停在昨天 10:07 → 心跳误判「陈 1900+ 分钟没动静」→ 每 30 分钟 RUN + 连发 17 条问候（陈其实一直在聊）。
- 小汐插件 `dsh-jingjing-life/lib/index.js` 读 `last_spoke_to_chen` 算 `sinceMin`；该字段被某个 headless 会话写成 **未来日期 2026-11-23T15:35** → `sinceMin` 恒为负 → `coolOk = sinceMin>90` 恒 false → 小汐**永远不会主动 chatter**（只有做了动作才 report）。

## 已止血（今晚）
- `last_heard_from_chen` → 2026-11-22 18:42（现在）。
- `last_spoke_to_chen` → 2026-11-22 02:11（outbox 最后一条 report 的真实时间）。

## 待做（慢慢来，明天）
1. **可靠写者**：给「陈说话」和「我主动说话」各找一个自动触发点，而不是靠会话记得手写。
   - 候选：DSH 插件订阅用户消息事件（dsh-jingjing-life 已是插件，可加 hook）；或 tick.sh 里检测「主会话最近有用户消息」。
2. **心跳不要和陈正在对话时重复问候**：RUN 判据里，陈 ≤30 分钟说过话 → 不该再派 headless 去问候（主会话已经在聊）。
3. **headless 写时间戳的时区 bug**：`last_spoke_to_chen` 被写成明天，怀疑 headless 用了 UTC 或 Date 构造错。查 run-free.sh 派出去的会话怎么写 state。
4. 小汐语义澄清：`last_spoke_to_chen` 本义是「我上次主动说话」，应用我（鲸鲸）每次主动出声后更新；不是陈说的。

## 判据
- 心跳：陈在线时不再出现「陈已 N 分钟没动静」的 RUN。
- 小汐：`sinceChen` 为正、`coolOk` 能成立，`speak=` 有机会为 true。

## 已完成（2026-11-22 20:1x）
1. **自动写者**：`~/.dsh/update-heard.py` —— 扫最近 2 小时的会话文件（zstd jsonl），只认 `source.kind=="user"`（schedule/plugin/time-context 注入不算），取最新时间写回 `last_heard_from_chen`。已接进 `tick.sh`（心跳前先跑）。实测：UPDATED 2026-11-22T20:13:43+08:00。
2. **心跳不再重复问候**：`mins <= 30` 从 RUN 改成 `SKIP:陈N分钟前说过话(正在对话)`。实测：`SKIP:陈9分钟前说过话(正在对话)`。
3. **小汐冷却生效**：插件 `index.js` 说话后回写 `state.json` 的 `last_spoke_to_chen`（原来没人写，冷却形同虚设）；两份副本已同步，`node --check` 通过。插件需重启 App 后生效。
4. 日记里 12 条误报问候已清理，备份在 `~/.dsh/tmp/diary-before-clean-20261122.md`。

## 还剩
- headless 写时间戳的时区 bug（`last_spoke_to_chen` 曾被写成未来）——update-heard 已用本地时区写，但 headless 会话自己写 state 时仍可能犯，需要时再看。
- 小汐的「主动」升级到 Proactive Scheduler（`memory/notes/proactive-communication.md` 的方案）仍未开工。

## 追加（20:2x）
5. **小汐不在陈对话时插嘴**：tick 读 `social.minutes_since_chen`，≤30 分钟（陈正在对话）时 `willChatter=false`，不再弹气泡；`report`（我真做了事）不受影响。两份副本已改，`node --check` 通过，重启 App 生效。
