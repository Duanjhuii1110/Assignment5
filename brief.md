# 任务书（Brief）

## 题目

设计并制作自己的个人网站。

## 内容

「个人简历 + 作品集」——用一个站点承载个人信息与本学期代表作。

## 要求拆解

| 类别 | 要求 | 本作品对应 |
|---|---|---|
| 数据 | 简历信息（info.md + photo） | `info.md` 完整收录；`photo` 为占位说明，页面首屏用「段」字字标头像（未放真人照片） |
| 数据 | 4 次 assignment 或 4 个代表作（链接） | 收录 7 件作品及各自线上链接，超出最低要求 |
| 项目文档 | 说明书 / 任务书 / PRD | `README.md` / `brief.md` / `prd.md` |
| 项目文档 | 项目计划 Plan.md | `plan.md` |
| 项目文档 | 设计规范 Design.md / 技能 Skills.md | `design.md` / `skills.md` |
| 项目文档 | Agent 行为准则 Agent.md | `agent.md` |
| 项目文档 | 交接说明 Handoff.md | `handoff.md` |
| 部署 | GitHub Pages / Cloudflare | GitHub Pages（GitHub Actions 构建） |
| 网站结构 | 首页 index.html + 二级页面 index01…index0N | 首页 `index.html` 单页滚动 + 两个静态二级页面 `index01.html`（个人简历）/ `index02.html`（课程作品），配 `images/`、`other/` 目录 |
| 注意事项 | 一人一题（站） | 独立站点，独立仓库 |
| 注意事项 | 交互 / 动效 | 详见 `prd.md`「交互清单」 |
| 注意事项 | 内容审核 / 合规 | 作品 04 为孙小果案新闻档案，题材敏感，课堂展示前需确认口径；不涉及个人隐私外泄 |
| 展示 | 第 17~18 周课堂汇报作品展示 | 附两份讲稿（本地，不上传仓库） |

## 关于结构的说明

按课程示例结构，首页 `index.html` 用**单页滚动**承载完整交互（四段内容连续滚动 + 锚点导航，作品详情以浮层呈现，强调一气呵成的浏览体验与统一银白视觉）；同时另做 `index01.html`（个人简历）与 `index02.html`（课程作品）两个静态二级页面，共用 `other/course.css`，与首页顶部导航互跳。图片归 `images/`，补充样式归 `other/`，PWA 图标归 `assets/`，目录形态与课程结构图对齐。

## 工具说明

课程给出的工具链（deepseek v4.1 flash、workbuddy / 豆包工作 / codex / ds harness、three.js / React / Vue 等）为建议项，非交付硬性要求。本作品实际使用 workbuddy 作为协作 Agent，网站本体采用原生 HTML / CSS / JavaScript 实现，零框架依赖。

## 交付状态

- 网站已上线并验证：https://duanjhuii1110.github.io/Assignment5/
- 本套项目文档齐备
- 待补：`photo` 真人照片（如需）
