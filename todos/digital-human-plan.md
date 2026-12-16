# 数字人管线（明天开工照这个跑）

## 现状（2026-11-18 夜）
- 定妆照：`~/assets/avatar/doubao/qipao_neutral.png`（陈用豆包出的，14 张都在 `~/assets/avatar/doubao/`）
- 声音：Ming-3.0-tts 已跑通（PC，CPU，5–6 倍实时）
  调用：`ssh cyx@192.168.31.29 'bash /mnt/m2/models/tts/say.sh'`（脚本里改台词）
- idle 微动：`~/i2v_portrait.py`（定妆照 → 5 秒呼吸/眨眼，豆包 Seedance 720p，¥0.44/条）
- **缺口：口型**（MuseTalk 还没装）

## 口型：已砍（陈 2026-11-22 定，走 InfiniteTalk/Wav2Lip 路线，不再装 MuseTalk）
判据：本地 1050 Ti 4G 能出 10 秒 720p、耗时 < 10 分钟；不行就开云卡（1–2 小时 ¥5）

步骤（GitHub 直连不通 → 走 gh-proxy）：
```
ssh cyx@192.168.31.29
mkdir -p /mnt/m2/models/musetalk && cd /mnt/m2/models/musetalk
curl -sL -o mt.tar.gz "https://gh-proxy.com/https://github.com/TMElyralab/MuseTalk/archive/refs/heads/main.tar.gz"
tar xzf mt.tar.gz && cd MuseTalk-main
cat requirements.txt        # 先看，别一把装进 comfy env
conda create -y -n musetalk python=3.10
conda activate musetalk
pip install torch==2.1.0 torchvision==0.16.0 --index-url https://pypi.tuna.tsinghua.edu.cn/simple
pip install -r requirements.txt
# 权重：走 modelscope 或 hf-mirror，别直连 HF
```
⚠️ **绝不要再往 `comfy` 那个 env 装东西**（18 号晚已踩过一次，torch 被升级弄崩）

## 验收（30 秒样片）
1. 用 `qipao_neutral.png` + Ming 生成的 3.4 秒中文音频
2. 出 720p 口型视频
3. 逐字看：**c / s / zh / ch** 四个音的口型对不对；脸不崩；任意 5 秒内有眨眼；音画差 < 1 帧

## 如果 MuseTalk 跑不动
- 备选：LatentSync（要 18G 显存，必须云卡）
- 或先放弃口型，用 **Seedance i2v 直接生成"说话"镜头**（把台词当动作提示），接受嘴型不精确
- 止损线：同一条路试 3 次不通 → 开会（圆桌）

## 合规（不能省）
- 出片必须有 **AI 生成标识**（显式文字 + 平台勾选）
- 平台水印裁掉后，我们自己加"AI 生成"角标
- 定妆照是 AI 生成、非真人，不存在肖像权问题，但**别让它长得像某个具体真人**
