# 技能清单（Skills）

本作品实际用到的技术与对应能力，与 `info.md` 简历技能栏一致。

## 前端实现

- **HTML5 / CSS3**：语义化结构、CSS 变量主题、Grid / Flex 布局、`clamp()` 流式排版、`aspect-ratio`、`:focus-visible`、媒体查询。
- **JavaScript（原生 ES6+）**：DOM 生成、事件绑定、`IntersectionObserver` 滚动入场、`requestAnimationFrame` 逐帧动画、`matchMedia` 降级判断、本地存储（作品存档相关）。
- **CSS 3D**：`perspective`、`transform-style: preserve-3d`、`rotateY()` / `rotateX()`、`translateZ()` 搭出环形 3D 作品墙；`rotateY + translateZ` 按可见作品数均分。

## 可视化与动效

- **Canvas 2D**：动态银河粒子、鼠标视差、点击爆发加速。
- **SVG**：6 张统一竖版封面 `cover*.svg`、图标 `icon.svg`，纯矢量、体积小。
- **缓动与过冲**：`easeOutBack` / `easeOutCubic` / `easeInOut` 与自定义 cubic-bezier 分段驱动。

## 工程与部署

- **PWA**：`manifest.webmanifest` + `sw.js` + 图标，支持添加到主屏幕全屏打开。
- **GitHub Pages + GitHub Actions**：`.github/workflows/deploy.yml` 自动构建部署；通过 GitHub REST API（contents PUT + workflow_dispatch）更新文件。
- **性能**：图片压缩为 JPG、封面用 SVG、`loading="lazy"`；单文件零外部依赖。

## 内容与工具

- **数据新闻 / 信息图表**：ECharts（作品 05「四站之遥」13 张交互图表）。
- **设计与剪辑**：Canva、剪映（作品 01 名著介绍视频）、公众号排版、Word / Excel / PPT。
- **语言**：CET-4。

## 课程工具链对照

课程建议的 deepseek v4.1 flash、豆包工作 / codex / ds harness、three.js / React / Vue 为可选工具。本作品实际以 workbuddy 为协作 Agent、原生 HTML/CSS/JS 实现；作品 03 用到 Three.js（作为作品内容而非本作品集本体）。
