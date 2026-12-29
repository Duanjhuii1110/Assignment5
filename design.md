# 设计规范（Design）

## 1. 视觉基调

银白杂志风，超大字。用中性色统一七件风格冲突的作品，不改造作品本身。

## 2. 配色（CSS 变量，`index.html` `:root`）

| 变量 | 色值 | 用途 |
|---|---|---|
| `--bg` | `#191B1D` | 深炭灰主背景 |
| `--bg2` | `#202326` | 次级面板背景（简历盒等） |
| `--card` | `#232629` | 卡片底色 |
| `--silver` | `#E6E8E9` | 主文字、亮银、强调 |
| `--mist` | `#A8ADB2` | 次级文字、说明 |
| `--dim` | `#8C9297` | 更弱文字 |
| `--line` | `#3A3E42` | 分隔线、描边 |

- 主视觉：亮银实心 `DUAN` + 暗银描边 `JIAHUI` 叠加（`-webkit-text-stroke`）。
- 不用粉色、不用高饱和荧光色；封面主题色仅作低饱和点缀。

## 3. 字体与字号

- 无衬线为主（`--sans`），超大标题用特粗字重（`--black`）。
- 首屏超大字随视口缩放；正文 `clamp(14px,1.6vw,17px)`；小标签 11~13px、字距拉开 `letter-spacing`。
- 数字块用 900 字重、`clamp(30px,4vw,46px)`。

## 4. 版式

四段各以 `band-in`（英文大标 + 中文编号段名）分隔，1px 细线贯穿，杂志分栏感：

- `01 / WHO I AM` — 首屏
- `02 / WHAT I CAN DO` — 能力
- `03 / WHAT I'VE DONE · 07 件作品` — 作品墙
- `04 / FIND ME` — 联系

作品卡竖版海报比例 `600 / 800`（`aspect-ratio:600/800`），统一 `cover1.svg`～`cover7.svg`：深灰渐变 + 顶部编号 + 中部主题图形 + 大标题 + 英文 + 分类行。

## 5. 动效规范

- **入场三段式**（`playWorksIntro`，`requestAnimationFrame` 逐帧）：
  - 第一段收紧快转（半径 `startR`，卡片缩到 `smallScale`）；
  - 第二段慢转撑开成环（半径到 `targetR`，卡片仍小）；
  - 第三段旋转停稳后卡片放大回弹（`easeOutBack` 过冲到 `cardScale=1`）。
  - 收紧半径 `startR = max(58, targetR*0.34)`，环半径 `ringRadius = max(185, (w/2)/tan(π/m)*1.3)`（m=可见作品数）。
- **切换**：环形 `rotateX(-9deg) rotateY(spin - visPos(active)*stepAngle)`，`stepAngle = 360/可见数`。
- **缓动**：`cubic-bezier(.76,0,.24,1)` 用于浮层/面板大位移；`easeOutCubic` / `easeInOut` / `easeOutBack` 用于入场分段。
- **降级**：`prefers-reduced-motion: reduce` 时跳过入场动画、直接终态；浮层与滚动淡入也收敛。

## 6. 响应式

- 主断点 `@media(max-width:720px)`：单列、缩小间距、标题上下排、名片卡与简历盒重排。
- 矮屏 `@media(max-height:620px)`：压缩竖向留白与卡片尺寸，防止溢出。
- 卡片宽度 `clamp(198px,20vw,244px)` 基础，入场放大到最终尺寸；窄屏/矮屏另行收窄防溢出。

## 7. 交互反馈

- 焦点可见：`:focus-visible` 银色 2px 描边。
- 悬停：按钮反色（银底深字）、圆点伸长、联系行箭头位移、关闭键旋转 90°。
- 筛选：选中标签银底深字，其余描边透明底。
