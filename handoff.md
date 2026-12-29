# 交接说明（Handoff）

## 1. 仓库与线上

- 仓库：`https://github.com/Duanjhuii1110/Assignment5`（分支 `main`）
- 线上：`https://duanjhuii1110.github.io/Assignment5/`
- 部署方式：GitHub Actions（`.github/workflows/deploy.yml`）→ GitHub Pages；本地在网络受限时用 REST API 直传文件并手动触发 workflow。

## 2. 目录结构

```
assignment5/
├─ index.html              # 首页（单页四段叙事，含样式与脚本）
├─ manifest.webmanifest    # PWA 清单
├─ sw.js                   # Service Worker
├─ info.md                 # 简历信息数据源
├─ readme.md / brief.md / prd.md / plan.md
├─ design.md / skills.md / agent.md / handoff.md
├─ .github/workflows/deploy.yml
└─ assets/
   ├─ cover1.svg ~ cover6.svg   # 6 张竖版银白封面
   ├─ work1.jpg ~ work6.jpg     # 6 张作品详情图
   ├─ icon.png / icon.svg       # PWA 图标
   └─ photo.jpg                 # 待补：真人照片（可选）
```

> 说明：课程示例结构含 `images/`、`other/` 与 `index01.html…index0N.html` 二级页面；本作品把图片统一放 `assets/`、二级内容用详情浮层 + 单页锚点实现，未拆多页。若后续需要二级页面，按 `prd.md` 四段拆成独立 html 并复用同一套 CSS 变量即可。

## 3. 如何维护

### 改简历
先改 `info.md`，再同步 `index.html` 中首屏名片卡（`#rcFace`）、展开简历（`#rcCv`）、02「我能做什么」、04「如何找到我」四处；保持邮箱、学号、数字口径一致。

### 加 / 改作品
`index.html` 的 `WORKS`、`CONTRIB`、`CAT` 三个数组按同一顺序对应：
- `WORKS`：编号、中英文标题、meta、简介、标签、详情图 `img`、封面 `cover`、原网址 `url`。
- `CONTRIB`：每件作品「我做了什么 / 一句话价值」两行。
- `CAT`：分类键（`video` / `web` / `3d` / `data` / `game`），与筛选按钮 `data-cat` 对应。
- 环形按 `WORKS.length` 自动均分，入场动画、圆点、拖动、筛选无需改逻辑；但全站写死的数量（首屏数字块、03 段标题、简历、讲稿）要一起改。

### 加封面 / 详情图
按 `design.md` 的 `600×800` 竖版规格加 `coverN.svg`，详情图压成 JPG（≤ 100KB）放 `assets/`。

## 4. 部署流程（网络受限时）

本地 `git push` 经 Watt 代理常卡死，可靠替代是直接走 GitHub REST API：

1. 读 token：`gh_token.tmp`（本地，勿上传、勿外传）。
2. 对每个要改的文件：先 GET `contents/<path>` 取 `sha`（新建文件无 sha），再 PUT base64 内容 + `sha` + `message` + `branch: main`。
3. 触发部署：`POST /actions/workflows/deploy.yml/dispatches`，body `{"ref":"main"}`。
4. 等约 20~40 秒，拉线上真实内容核对关键字与资源字节数；Watt 对 github.io 偶发缓存空响应（200 但 size=0），加 `?v=<随机数>` 或 `Cache-Control: no-cache` 绕开。

## 5. 已知坑

- **代理诊断**：`curl` 走 Watt 本地代理可能持续返回 000 造成误判，用 Python `urllib` 通道交叉验证；Watt 会换代理端口，长后台任务可能因端口失效。
- **入口动画**：转速与半径分两段控制，卡片放大在旋转停稳之后；`prefers-reduced-motion` 直接终态。
- **变量重名**：作品墙的 `visible` 数组与银河动画的可见标志曾重名致脚本崩溃，已改名 `galaxyVisible`，改动时留意作用域。
- **CSS 选择器**：`.dwhy` 后面还有 `.tags`，`:last-of-type` 不按预期命中，改用相邻兄弟选择器加下边框。
- **详情图 / 封面**：卡片用 `w.cover || w.img`（竖版封面），详情浮层用 `w.img`（横图截图）。

## 6. 待办 / 扩展方向

- `photo`：如需真人照片，放 `assets/photo.jpg` 并替换首屏 `.rav` 字标；当前用「段」字头像。
- 若教师要求课程示例的二级页面结构，可按四段拆分为 `index01.html…index04.html`。
- 讲稿（`讲稿_期末展示.md`、`讲稿_作品集口语成稿.md`）在工作区本地，仅供课堂练习，勿上传仓库。
