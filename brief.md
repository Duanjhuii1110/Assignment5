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
| 项目文档 | 说明书 / 任务书 / PRD | `readme.md` / `brief.md` / `prd.md` |
| 项目文档 | 项目计划 Plan.md | `plan.md` |
| 项目文档 | 设计规范 Design.md / 技能 Skills.md | `design.md` / `skills.md` |
| 项目文档 | Agent 行为准则 Agent.md | `agent.md` |
| 项目文档 | 交接说明 Handoff.md | `handoff.md` |
| 部署 | GitHub Pages / Cloudflare | GitHub Pages（GitHub Actions 构建） |
| 网站结构 | 首页 index.html + 二级页面 index01…index0N | 采用单页滚动结构，四段叙事在一个 `index.html` 内完成；未拆二级页面（见下） |
| 注意事项 | 一人一题（站） | 独立站点，独立仓库 |
| 注意事项 | 交互 / 动效 | 详见 `prd.md`「交互清单」 |
| 注意事项 | 内容审核 / 合规 | 作品 04 为孙小果案新闻档案，题材敏感，课堂展示前需确认口径；不涉及个人隐私外泄 |
| 展示 | 第 17~18 周课堂汇报作品展示 | 附两份讲稿（本地，不上传仓库） |

## 关于结构的说明

课程示例结构给出「首页 + 若干二级页面」的目录树，但本作品选择**单页滚动**而非多页跳转：四段内容（我是谁 / 我能做什么 / 我做了什么 / 如何找到我）用连续滚动 + 锚点导航串起，作品的「二级内容」以浮层详情呈现，而非另开 `index01.html`。理由是：作品集强调一气呵成的浏览体验与统一的银白视觉，多页会打断节奏、增加重复样式。若教师明确要求二级页面形式，可在 `handoff.md` 的扩展方向里按此拆分。

## 工具说明

课程给出的工具链（deepseek v4.1 flash、workbuddy / 豆包工作 / codex / ds harness、three.js / React / Vue 等）为建议项，非交付硬性要求。本作品实际使用 workbuddy 作为协作 Agent，网站本体采用原生 HTML / CSS / JavaScript 实现，零框架依赖。

## 交付状态

- 网站已上线并验证：https://duanjhuii1110.github.io/Assignment5/
- 本套项目文档齐备
- 待补：`photo` 真人照片（如需）
