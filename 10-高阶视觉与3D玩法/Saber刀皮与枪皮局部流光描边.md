---
category: 高阶视觉与3D玩法
plugin:
  - Saber
  - Deep Glow
  - AE自带
status: 未练
tags:
  - Saber
  - 流光
  - 刀皮特效
---

# Saber 刀皮与枪皮局部流光描边

## 🎯 适用场景
- 慢动作检视掠夺爪、冠军蝴蝶刀、异星猎人或大狙枪身时，让一束电弧/能量火焰顺着武器轮廓游走一圈，视觉帅度拉满。

---

## 🛠️ 做法 A：免费神级插件 `Video Copilot Saber`（首选）
1. 新建一个纯黑**纯色层（`Ctrl + Y`）**放在视频上方，图层混合模式直接改成 **`屏幕（Screen）` 或 `相加（Add）`**（自动去黑底）。
2. 用**钢笔工具**顺着刀刃或枪身轮廓画一条路径蒙版（慢动作镜头如果武器微动，给 `蒙版路径` 打两三个关键帧跟一下）。
3. 加上 `Video Copilot > Saber`：
   - **`Customize Core` → `Core Type`**：从 `Saber` 改成 **`Layer Masks`**（让光效顺着你画的蒙版跑！）
   - **`Preset`（顶部预设）**：选 `Arc Reactor`（电弧）、`Neon`（霓虹）或 `Energy`（能量火）
   - **`Glow Intensity`**：压低到 `20% ~ 40%`，`Core Size` 调细到 `1.5 ~ 3.0`（细线条才精致，太粗像光剑）
   - **让流光跑起来**：把 `End Offset` 设为 `30%`（只亮一小截），然后给 **`Mask Evolution`** 打关键帧转一圈，流光就会顺着刀刃飞速游走！

---

## 🛠️ 做法 B：不装 Saber 的平替（AE 自带 `Vegas` + `Deep Glow`）
1. 同样在透明/纯黑层上用钢笔顺着刀刃画蒙版。
2. 加 AE 自带 **`效果 > 生成 > 勾画（Vegas）`**：
   - `描边（Stroke）` 选 **`蒙版/路径`**，选你刚画的 Mask 1；
   - `片段（Segments）` 设为 `1` ~ `2`，调细 `宽度`，转 **`旋转（Rotation）`** 让线条游走。
3. 下面叠一个 **`Deep Glow`** 上色发光，照样超帅！

## 🔗 相关笔记
- [[切枪与人物抠像遮罩转场（Mask_Transition）]]
- [[高阈值常驻Deep_Glow氛围光]]
