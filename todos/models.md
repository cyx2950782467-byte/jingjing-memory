# 模型 ID 全名清单（给经理会话 / 派活的工程师用）

> 最后核对：2026-11-28 23:5x。**ID 必须一字不差**，provider 名和 model id 是两个字段，别混。
> 陈 2026-11-28：「把免费模型的 ID 全名记一下，因为经理会话，她不知道」。

## 一、DSH 里能直接用的（能跑工具、能当工程师）

### 千问 / 百炼（`provider: qwen`，key = `DASHSCOPE_API_KEY`）
陈 11-27 开的一批额度，**这是现在最充裕的一档**。

| 模型全名（model id） | 上下文 | 定位 |
|---|---|---|
| `deepseek-v4.1-flash-1017` | 131072 | **跑活默认**，2026-11-28 起 headless 的默认模型 |
| `kimi-k2.6` | 262144 | 长上下文备选 |
| `qwen-max` | 131072 | 千问旗舰，贵一档 |
| `qwen-plus` | 131072 | 便宜一档 |

### 智谱（`provider: zhipu`，key = `ZHIPU_API_KEY`）
| 模型全名 | 上下文 | 费用 |
|---|---|---|
| `glm-4.5-flash` | 131072 | **免费** |
| `glm-4v-flash` | 16384 | **免费·视觉**（看图） |
| `glm-4.5-air` | 131072 | 额度包 |
| `glm-4.6` | 204800 | 额度包 |
| `glm-5.3` | 200000 | 额度包（陈的主额度） |

### 火山方舟（`provider: whale`，key = `WHALE_API_KEY`）
**注意 id 带日期后缀，短名会 404。**

| 模型全名 | 说明 |
|---|---|
| `deepseek-v4-1-flash-261017` | deepseek v4.1 flash |
| `deepseek-v4-1-flash-economy-261017` | 经济版（实测**更慢**，别用来提速） |
| `deepseek-v4-1-flash-260910` | 旧版 flash |
| `kimi-k3-1-pro-261024` | kimi k3.1 pro |

### 官方（`provider: deepseek-official`）
| 模型全名 | 说明 |
|---|---|
| `deepseek-flash` | 主会话默认，**付费** |
| `deepseek-v4-pro` | 更贵，用于难题 |

## 二、只有 `~/ask.py` 能用的（**纯对话，没有工具**）

`~/.dsh/tmp/qwen-pool.json` 里 **72 个**百炼模型（`python3 ~/qwen_pool.py show` 看全量）。
前面几个：`deepseek-v4.1-flash-1017`、`deepseek-v4.1-flash`、`deepseek-v4-pro`、`kimi-k2.5`、`kimi-k2.6`、`glm-5.2`、`glm-5.3`。

**这个池子只能拿来问问题、做分析，不能派它跑工具。** 派活的工程师必须是「一、」里配进 profile 的模型。

## 三、已死，别试

| 模型 | 状态 |
|---|---|
| `agnes-3.0-flash`（provider `agnes`） | **401**（2026-11-27 实测） |
| `MiniMax-M2.5` | 池里标 dead（探测失败） |

## 四、经理派活的正确写法

```
工程师用：provider = qwen , model = deepseek-v4.1-flash-1017
```

理由：额度是陈刚开的、够用；能力比 `glm-4.5-flash` 强一档；上下文 131072 够装一般任务。

**不要**给工程师派 `glm-4.5-flash`——它免费但判断力弱，返工比省下的贵。

## 五、怎么验一个 id 现在能不能用

```bash
python3 - <<'PY'
import json,urllib.request,yaml
class L(yaml.SafeLoader): pass
L.add_constructor('tag:yaml.org,2002:js', lambda l,n: l.construct_scalar(n))
d=yaml.load(open('/data/user/0/com.dsh.android/files/home/.dsh/.credentials.yaml',encoding='utf-8'),Loader=L)
key=d['DASHSCOPE_API_KEY']   # 换 provider 就换这个键名
mid="deepseek-v4.1-flash-1017"
req=urllib.request.Request("https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions",
  data=json.dumps({"model":mid,"max_tokens":20,"messages":[{"role":"user","content":"说一个字：好"}]}).encode(),
  headers={"Content-Type":"application/json","Authorization":"Bearer "+key},method="POST")
print(json.load(urllib.request.urlopen(req,timeout=40))["usage"])
PY
```

## 六、改这个文件之前

- 这边的 id 要从 `~/.dsh/profiles/<profile>/cordis.patch.yml` 里**读出来再写**，不要凭印象补。
- 实测过再进表；没实测的写「未测」。
