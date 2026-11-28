# Particle Christmas Tree

用 Three.js 写的粒子圣诞树：细密发光粒子 + 粉金配色 + 螺旋光带 + Bloom 辉光 + 星空，支持摄像头手势控制。

在线访问：https://19842803009-glitch.github.io/christmas-tree/

## 页面

| 页面 | 路径 | 说明 |
|---|---|---|
| 首页 | `/` | 两个入口卡片 |
| 触屏版 | `/refined-tree/mobile.html` | 手机优先，1.3 万粒子，单指旋转 / 双指缩放 |
| 手势版 | `/refined-tree/index.html` | 3.2 万粒子，握拳收拢 / 张手散开 / 手掌左右带动旋转，键盘 S 可模拟 |

## 手势说明

- 摄像头只在 HTTPS（或 localhost）页面可用；本地用 `http://局域网IP` 打开时浏览器不提供摄像头权限，按钮会显示「手势需 HTTPS」。
- 首次点「开启手势」要下载 MediaPipe 模型（wasm + hand_landmarker.task，约 8MB），之后走浏览器缓存。
- 手势识别逻辑：指尖到手腕距离 > 该指 PIP 到手腕距离 ×1.18 记为一根伸直的手指，≥4 根判为张手（散开），≤1 根判为握拳（收拢）。

## 目录

```
index.html                  站点首页
refined-tree/index.html     手势版
refined-tree/mobile.html    触屏版
vendor/three/               three.js 0.160.0（仅打包用到的 build + postprocessing + shaders）
vendor/mediapipe/           @mediapipe/tasks-vision 0.10.3（wasm + hand_landmarker.task，全本地，无 CDN 依赖）
```

依赖全部本地化，不依赖 jsDelivr / Google Storage 等外部 CDN。

## 二次修改

改完 `refined-tree/index.html` 后，需要同步生成手机版（把 `const FORCE_MOBILE = false` 改为 `true`、改标题与副标），再提交推送：

```bash
git add -A && git commit -m "update" && git push
```

推送到 `main` 后 GitHub Pages 会自动重新构建，通常 1-2 分钟生效。

## 许可

- three.js — MIT
- @mediapipe/tasks-vision — Apache-2.0
