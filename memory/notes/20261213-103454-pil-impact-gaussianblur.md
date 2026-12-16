---
id: 20261213-103454-pil-impact-gaussianblur
title: PIL 像素风落地阴影：三圈阶梯 + 压扁 + impact 冲击帧（别用 GaussianBlur）
tags: PIL, 像素风, 阴影, 落地感, 2026-12-13, glm-5.3, 动画
created: 2026-12-13T02:34:54.699Z
updated: 2026-12-13T02:34:54.699Z
---

## 问题
PIL 像素风动画里角色脚下没阴影，整个人像浮在空中；加一个黑椭圆又像地上贴了块黑饼。

## 解法（glm-5.3-flashx 给）：三圈阶梯 + 压扁 + 落地冲击
```python
sx   = 1.3 if impact else 1.0                    # 落地冲击帧横向撑大
rx   = int(char_w * 0.38 * (1 - 0.4 * t) * sx)   # 半宽，t = 离地高度 0~1
ry   = max(2, int(rx / 4 / (1.6 if impact else 1)))  # 永远压扁
fade = 1 - 0.6 * t                               # 越高越淡

# 从外到内画三圈：每圈内圈覆盖外圈，alpha 递增 → 阶梯渐变
for k, a in ((1.00, 30), (0.72, 65), (0.42, 115)):
    w2, h2 = max(2, int(rx * k)), max(1, int(ry * k))
    d.ellipse([cx - w2, cy - h2, cx + w2, cy + h2], fill=SHADOW_RGB + (int(a * fade),))
```

**每帧合成顺序**：阴影在下、角色在上
```python
frame = Image.alpha_composite(bg, shadow_layer((W, H), cx, ground_y, 32, lift))
frame = Image.alpha_composite(frame, character_layer)   # 鞋底像素压住最深的核
```

## 五个坑
1. **PIL 陷阱**：`ImageDraw.Draw(frame).ellipse(fill=(...,115))` 是**写入**不是混合，会把地面 alpha 改没。要么单独图层 + `alpha_composite`（推荐），要么 `ImageDraw.Draw(frame, "RGBA")` 显式开混合。
2. **别用 GaussianBlur**：糊边脱离像素网格，比黑饼更违和。想更柔就把最外圈改成棋盘抖点（隔 1px 画 1px）。
3. **落地感的关键**：鞋底那几行必须重叠在最深的核上 → `cy = 脚底 y`，角色后画。
4. **动画节奏**：跳起时 `lift` 增大 → 阴影留在原地缩到 ~0.6 倍、淡到 ~0.4 倍；**落地瞬间传 `impact=True` 撑大压扁 1~2 帧再弹回**，这个"啪一下"是贴地感的灵魂。
5. 大劈叉等动作帧画**两个小椭圆**（每脚一个）代替整体椭圆，接触感更强。

## 保调色板的不透明色替代法（地面纯色时）
```python
mix = lambda a, b, k: tuple(round(x*(1-k) + y*k) for x, y in zip(a, b))
core, mid, edge = mix(GROUND, SHADOW_RGB, .45), mix(GROUND, SHADOW_RGB, .25), mix(GROUND, SHADOW_RGB, .10)
```

