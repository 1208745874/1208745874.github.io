# 构建说明

> 在线地址：<https://1208745874.github.io>
> 源码仓库：<https://github.com/1208745874/1208745874.github.io>

## 一、我是怎么做的

这个博客不是一次性写出来的，而是按「先原型、后工程化」的思路分三步完成的：

1. **先构想页面**：在动手之前，先把网站大致长什么样想清楚——固定头部、头像、首页四宫格、文章卡片、亮/暗主题、回到顶部等，确定视觉风格和交互清单。
2. **用 DeepSeek 网页端做出前端三件套**：把构想说给 DeepSeek，一边问一边改，逐步得到写好的 `HTML + CSS + JavaScript` 静态原型。这个阶段只关心页面长什么样、点了会怎样，文章数据先硬编码，优点是改得快、看得见。
3. **交给 DeepSeek Harness 适配成 Hexo 主题**：把能跑的三件套交给 Harness，让它把单页原型重构成 Hexo 主题 `PierceTheme`——拆模板、抽配置、接 Hexo 数据、补自动生成页面和测试，最后本地验证并发布。

一句话总结分工：**DeepSeek 网页端负责“长什么样、怎么交互”，Harness 负责“如何变成可维护、可部署的博客主题”。**

## 二、最终形态

- 博客框架：Hexo 8（EJS 模板 + Markdown 渲染）
- 主题：`themes/PierceTheme/`，不用前端框架、不用打包器，主题自身没有额外的 npm 依赖
- 文章：放在 `source/_posts/`，用 Markdown + front-matter 编写
- 部署：`hexo-deployer-git` 发布到 GitHub Pages（`main` 分支）

```text
Blog/
├── _config.yml                 # 站点配置：标题、URL、主题、部署仓库
├── package.json                # 依赖与脚本
├── source/
│   └── _posts/*.md             # 文章
└── themes/PierceTheme/
    ├── _config.yml             # 主题文案与功能开关
    ├── layout/                 # EJS 模板（首页、列表、详情、归档……）
    ├── scripts/                # Hexo 辅助函数 + 自动页面生成
    ├── source/css/main.css     # 样式
    ├── source/js/core.js       # 纯函数（时间、转义、搜索等）
    ├── source/js/main.js       # 页面交互
    └── test/core.test.js       # 单元测试
```

## 三、从三件套到 Hexo 主题做了哪些改造

| 静态原型 | 迁移后的实现 |
| --- | --- |
| `index.html` | `layout/index.ejs`，首页四宫格（你好 / 关于 / 找到我 / 最新文章） |
| 硬编码文章数组 | Hexo 的 `site.posts`，读取 `source/_posts/` 里的 Markdown |
| `post.html?id=N` 详情页 | Hexo 为每篇文章生成独立页面，正文由 Markdown 渲染 |
| 首页文章列表 | 首页展示最新文章，文章卡片输出标题、日期、摘要、标签、阅读量 |
| 文章列表页 | 主题自动生成 `/posts/`，提供搜索、排序、标签筛选、只看收藏 |
| `style.css` | `source/css/main.css`，颜色统一改用 CSS 变量 |
| `main.js` | 拆成 `core.js`（纯函数，可单测）+ `main.js`（交互与 DOM） |
| 页面写死的文案 | 收敛到 `themes/PierceTheme/_config.yml`，改文案不用动模板 |
| 手写 `about.html` / 联系页 / 404 | 主题脚本自动生成，也可在 `source/` 下自建同名页面覆盖 |

Harness 在迁移时重点保证了几件事：

- **服务端渲染**：文章列表、正文、标签等都由 Hexo 在构建时输出 HTML，禁用 JavaScript 时仍能阅读；
- **状态不丢**：主题、收藏、动画相位等交互状态仍保存在 `localStorage` / `sessionStorage`；
- **视觉不走样**：保留原型的亮/暗配色、卡片悬停、过渡动画和响应式断点；
- **可测试**：把日期解析、相对时间、转义、搜索高亮等逻辑抽成纯函数，用 `node --test` 覆盖。

## 四、功能实现对照

| 要求 | 实现位置 |
| --- | --- |
| 首页文章卡片（标题、日期、摘要、标签） | `layout/_partial/article-card.ejs`，数据来自 Hexo |
| 独立文章详情页 | Hexo 文章页 + `layout/post.ejs`，Markdown 经 `hexo-renderer-marked` 渲染 |
| 响应式三端（<768 / 768–1024 / >1024px） | `source/css/main.css` 的媒体查询，卡片 1 → 2 → 3 列 |
| 卡片悬停/过渡动画 | `source/css/main.css` 的 hover 与 transition |
| 深/浅色切换（0.3s 过渡） | CSS 变量 + `js/main.js` 的 `setTheme`，记忆在 `localStorage.theme` |
| 导航切换页面 | `layout/_partial/header.ejs` + 各 EJS 页面 |
| 回到顶部（滚动超过阈值渐显） | `js/main.js` 的 `initBackToTop`，阈值由主题配置 `backToTop.threshold` 控制 |
| 收藏 / 只看收藏 | `js/main.js` 的收藏同步逻辑，存 `localStorage.blog_favorites` |
| 相对时间（刚刚 / N 分钟前…） | `js/core.js` 的 `relativeTime`，首页与详情页共用 |
| 搜索关键词高亮 | `js/main.js` 的 `highlightText`，用 DOM 节点替换、保留结构 |
| 标签云 / 标签筛选（`?tag=xxx`） | 标签字号按文章数量分 5 档，筛选状态同步到 URL |
| 文章排序（最新 / 阅读量 / 标题） | `js/main.js` 的 `applySort`，排序状态写入 URL |
| Markdown 渲染 | `hexo-renderer-marked`（根目录 `_config.yml` 中配置） |
| GitHub Pages 部署 | `hexo-deployer-git`，`npm run deploy` 一键发布 |

## 五、本地构建与预览

环境要求：Node.js 18+（建议 20+），Git。

```bash
# 1. 安装依赖
npm install

# 2. 清理旧的生成结果
npm run clean

# 3. 生成静态页面到 public/
npm run build

# 4. 本地预览（默认 http://localhost:4000）
npm run server
```

对应的 Hexo 命令是 `hexo clean` / `hexo generate` / `hexo server`。

### 写一篇新文章

在 `source/_posts/` 下新建 Markdown 文件，例如 `hello-world.md`：

```markdown
---
title: Hello World
date: 2026-12-18 10:00:00
tags:
  - 随笔
categories:
  - 生活
description: 列表页摘要，不写时自动截取正文
views: 1200
---

正文从这里开始……
```

`views` 只是 front-matter 里的静态数字，用来演示“阅读量最高”排序，不做真实统计。

## 六、部署到 GitHub Pages

站点配置在根目录 `_config.yml`：

```yaml
url: https://1208745874.github.io
deploy:
  type: git
  repo: https://github.com/1208745874/1208745874.github.io.git
  branch: main
```

发布流程：

```bash
npm run clean
npm run build
npm run deploy
```

`hexo-deployer-git` 会把生成的 `public/` 提交到 GitHub Pages 仓库的 `main` 分支，稍等片刻即可在 <https://1208745874.github.io> 访问。GitHub 仓库的 Pages 设置需选择 `main` 分支作为发布源。

自定义域名（可选）：在仓库的 Settings → Pages 中填写域名，并在 `source/` 下放一个名为 `CNAME` 的文件（内容为域名），同时把 `_config.yml` 的 `url` 改为新域名即可。

## 七、测试

```bash
# 纯函数单元测试（Node 内置 test runner，无需额外依赖）
node --test themes/PierceTheme/test/core.test.js

# 语法检查
node --check themes/PierceTheme/source/js/core.js
node --check themes/PierceTheme/source/js/main.js
node --check themes/PierceTheme/scripts/helpers.js
node --check themes/PierceTheme/scripts/generators.js
```

## 八、已知限制

- `/posts/` 一次性输出全部文章，文章规模很大时页面会变重；
- 阅读量 `views` 是静态数据，不是真实访问统计；
- 首页固定展示 `home.postsCount`（默认 6）篇，不参与分页；归档、标签、分类页仍然分页；
- 收藏键使用文章源文件路径，重命名 Markdown 文件会丢失该文章的收藏记录。