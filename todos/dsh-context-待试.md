# 待办：试装 dsh-context（等它上架且 peer 补齐）

> 起因：陈 2026-11-24 看了 B站 `BV1bn4K6TEEV`（UP 主 博文博文，DeepSeek 官方推荐），
> 问「和我们现在用的 context 差别多大、哪个更好、换过去什么代价」。当时结论是**先不换**，记成待办。

## 它是什么
`dsh-context`（npm latest **0.87.1**，GitHub `bowenliang123/dsh-context`，4.9k star / 100w+ 下载）
——上下文**洞察与管理**插件：context dashboard + `/context` 命令，看清上下文由什么组成、怎么演进，
含多 Agent Team 的细节。

## 我们现在用的（三个不是同类，别混）
| 插件 | 版本 | 职能 |
|---|---|---|
| `billion-context` | 0.1.213 | **压缩**：长会话压小、省 token、支持月级长会话 |
| `dsh-my-context` | 0.1.9 | **透镜+预算**：每次请求上下文构成、KV 缓存命中率、每轮/每会话预算拦截 |
| `dsh-context`（未装） | — | **洞察**：结构 + 演进的 dashboard |

- dsh-context 和 **dsh-my-context** 功能重叠（都在看构成）；`billion-context` 要留着（它真压缩，dsh-context 不压）。

## 2026-11-24 核查的障碍（装之前要重新核这几条）
1. **本地市场快照没有它**：`~/.dsh/market/dsh-android-market/lib/seed.json` 搜 `dsh-context` 命中 0 条。
2. **本机没有 npm**：`/data/user/0/com.dsh.android/files/termux/usr/bin/npm` 不存在，只能靠 App 插件管理器装。
3. **peer 差一个**：
   - 宿主 `@deepseek-ai/dsh` **0.2.2-rc.1**（正好卡在它要求的最低版 `>=0.2.2-rc.1`）
   - `@deepseek-ai/cordis` 4.1.0 ✅（要求 ^4.0.4）
   - `@deepseek-ai/dsh-session` 0.2.2-rc.1 ✅（要求 >=0.2.2-rc.1）
   - **`@deepseek-ai/dsh-client-ui-primitives` 缺** ❌（要求 >=0.2.2-rc.1）
   - `react` / `react-dom` 不在 `engine/node_modules` ❌（要求 ^18.3.1）
   - profile 侧只有 `schemastery 3.18.5` + `zod 3.25.76`，其余 peer 由宿主提供
4. **装插件有历史雷**：2026-11-18 因为 node_modules 残余进过救援模式，替换要挑不影响视频产出的时间。

## 什么条件下再动手
- 本地市场快照里出现 `dsh-context`（或 App 插件管理器能搜到）
- `dsh-client-ui-primitives` 在宿主里有了
- 不在赶集（第 8 集/第 9 集制作期间不折腾）
- 装之前先备份：`~/.dsh/profiles/web/{package.json,cordis.patch.yml}` + 记下当前插件清单；
  装失败要清 node_modules 残余（救援模式那次就是余孽）

## 装成功之后要验
- `/context` 命令能出
- dashboard 能开、不白屏
- 和 `dsh-my-context` 不抢同一个面板（两个都开就先停一个）
- token 用量有没有变化（对比装前一轮的 sessionStats）
