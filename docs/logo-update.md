# 门户 Logo 更新

## 2026-12-17：显示尺寸调整

- 桌面 Logo 调整为 64 × 64，手机为 48 × 48；桌面导航栏最小高度为 90px。
- 本次发布保留线上“慧预测”卡片并新增“慧种菜”，共九个产品入口。

## 2026-11-23：神农慧种品牌 Logo

- 页眉改用 `assets/shennong-huizhong-logo.png`，原图为 600 × 600 PNG。
- 图片已包含“神农慧种”文字，因此移除页眉中重复的独立品牌文案。
- 原机器人 Logo 素材 `brand-robot-original.gif`、`brand-robot-still.png`、`brand-robot-ring.png` 均保留，便于后续恢复或复用。
- 桌面显示尺寸为 96 × 96，手机显示尺寸为 72 × 72。

## 2026-10-20：机器人 Logo

- 原始页面：https://smart.hongyantu.com/guidePage
- 机器人：https://smart.hongyantu.com/assets/img1.eaaec847.gif
- 圆形背景：https://smart.hongyantu.com/assets/img31.c11b53bf.png
- 原始 GIF 原样保留：600 × 600，124 帧，循环播放，约 6.6 MiB。没有额外 CSS 浮动或旋转。
- 原页面的“慧种稻”是独立文本，未引入门户；无需裁切机器人。
- 静态 PNG 为原 GIF 第一帧，用于减少动态效果偏好以及 GIF 加载失败时回退。
- 桌面占位 64 × 64，手机 48 × 48；原有右侧品牌文案保留。
- 验证：JavaScript 语法；Chromium 1920、1440、768、390、320px 无横向溢出；动画资源加载；减少动态效果静态切换；模拟 GIF 请求失败回退。
- 截图：screenshots/logo-1440.png、screenshots/logo-390.png。
- 这是无构建的静态门户，未部署线上。
