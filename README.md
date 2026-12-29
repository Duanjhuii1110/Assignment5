# 段佳慧 · 个人简历与作品集（Assignment5）

《新媒体交互设计》期末大作业。一份可滚动的银白超大字视觉作品集：电脑上是单页网站，手机上可添加到主屏幕、全屏打开（PWA）。

- 线上地址：https://duanjhuii1110.github.io/Assignment5/
- 源码仓库：https://github.com/Duanjhuii1110/Assignment5
- 作者：段佳慧 · 2025106079 · 西北大学新闻传播学院智能传播专业

## 网站结构

四段叙事，对应「我是谁 / 我能做什么 / 我做了什么 / 如何找到我」：

除首页 `index.html`（单页滚动 + 详情浮层）外，另有两个静态二级页面，与课程结构图对齐：

- `index01.html`：个人简历页（完整简历的独立印刷版）
- `index02.html`：课程作品页（七件作品的卡片网格与线上链接）

两者共用 `other/course.css`，顶部导航可互相跳转、返回首页；首页顶部导航也加了「简历页 / 作品页」入口。

四段叙事，对应「我是谁 / 我能做什么 / 我做了什么 / 如何找到我」：

1. **01 WHO I AM（首屏）**：动态银河背景 + 超大字 `DUAN JIAHUI` + 可点击展开的玻璃名片卡（点开即完整简历）。下方两个数字：01 全国一等奖、07 件在线作品。
2. **02 WHAT I CAN DO**：自述、正在做（NOW）、工具箱（TOOLBOX）与两个数字。
3. **03 WHAT I'VE DONE（作品墙）**：7 件作品围成 3D 环形，入场时收紧小圆柱快转 → 慢转撑开成环 → 停稳后卡片放大回弹；支持箭头 / 圆点 / 拖动 / 键盘四种切换，以及按类型筛选（全部 / 视频 / 网页 / 3D 交互 / 数据新闻 / 小游戏）；点中间卡片弹出详情，含简介、「我做了什么 / 一句话价值」两行与原网址跳转。
4. **04 FIND ME**：邮箱、GitHub 等联系方式，逐行大字悬停反馈。

七件作品：

| 编号 | 作品 | 类型 | 线上链接 |
|---|---|---|---|
| 01 | 老人与海 · 名著介绍视频 | 视频 | https://duanjhuii1110.github.io/2025106079%E6%AE%B5%E4%BD%B3%E6%85%A7/Assignment1/ |
| 02 | 放映手册 · 个人电影博客 | 网页 | https://duanjhuii1110.github.io/Assignment2/ |
| 03 | 沉默的螺旋 · 意见气候广场 | 3D 交互 | https://duanjhuii1110.github.io/assignment3/ |
| 04 | 一个判了死刑的人，又活了二十年 | 数据叙事 | https://duanjhuii1110.github.io/Assignment4/ |
| 05 | 四站之遥 · 老年人出行调查 | 数据新闻 | https://duanjhuii1110.github.io/sizhan-zhiyao/ |
| 06 | 糯糯的小屋 · 宠物互动小游戏 | 小游戏 | https://duanjhuii1110.github.io/puppy-studio/ |
| 07 | 绒绒海岛乐园 · 会动的毛毡小世界 | 3D 交互 | https://romy-826.github.io/wool-island-park/ |

## 交互与动效

- **真交互**（用户操作 → 反馈 → 状态改变）：名片卡展开/收起简历、作品墙四种切换、分类筛选、详情浮层开合、银河背景随鼠标视差与点击爆发。
- **动效**：Canvas 银河自转、滚动入场淡入、作品墙三段入场动画（含 `prefers-reduced-motion` 降级）。

## 技术

- 单文件 `index.html`，零外部依赖；原生 CSS 变量做配色，CSS 3D 做环形，`IntersectionObserver` 做滚动入场，`requestAnimationFrame` 逐帧驱动入场动画。
- PWA：`manifest.webmanifest` + `sw.js` + `assets/icon.png`，支持「添加到主屏幕」全屏打开。
- 图片统一放 `images/`，作品竖版封面 `cover1.svg`～`cover7.svg`，详情图 `work1.jpg`～`work7.jpg`（压缩为 JPG 控制体积）；PWA 图标放 `assets/`。
- 部署：GitHub Actions（`.github/workflows/deploy.yml`）→ GitHub Pages。

## 项目文档

| 文件 | 说明 |
|---|---|
| `README.md` | 说明书：项目概览、网站结构、作品清单与设计原则（本文件） |
| `brief.md` | 任务书：课程要求拆解与交付清单 |
| `prd.md` | 产品需求文档：用户、功能、验收标准 |
| `plan.md` | 项目计划与迭代记录 |
| `design.md` | 设计规范：配色、字体、版式、动效、响应式 |
| `skills.md` | 技能清单：本作品用到的技术与对应能力 |
| `agent.md` | Agent 行为准则：人机协作约定 |
| `handoff.md` | 交接说明：目录、部署流程、维护与已知坑 |
| `info.md` | 简历信息数据源（含 `photo` 占位说明） |

## 设计原则

七件作品视觉差异极大（黑红档案 / 米白博客 / 3D 实验 / 数据图表 / 视频 / 奶油色小游戏 / 毛毡粉乐园），故用中性的银白外壳统一，而非改造作品本身。创新不在技术堆砌，而在体验：统一入口、扫码即看、简历可控制阅读深度、作品可按类型快速筛选。
