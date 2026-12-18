# Pierce's Blog

基于 Hexo 的个人博客，文章用 Markdown 编写，发布到 GitHub Pages。

## 环境要求

- Node.js >= 20.19.0（Hexo 8 的要求，Node 18 不够）
- npm
- Git

## 本地运行

```bash
npm install
npm run clean
npm run build
npm run server
```

打开 <http://localhost:4000> 预览。

## 写文章

```bash
npx hexo new "文章标题"
```

然后编辑 `source/_posts/` 下生成的 Markdown 文件。文件顶部保留 front-matter：

```yaml
---
title: 文章标题
date: 2026-12-18 10:00:00
tags:
  - 随笔
description: 文章摘要
views: 0
---
```

`views` 只是用来演示排序的静态数字，不是真实访问量。

## 修改配置

- 站点地址、部署仓库、发布分支：根目录 `_config.yml`
- 主题文案和功能开关：`themes/PierceTheme/_config.yml`

本项目目前不需要 `.env`，也没有读取环境变量的逻辑；部署认证使用本机 Git 凭据（HTTPS 凭据管理器或 SSH）。如果以后加入密钥等环境配置，请创建 `.env`，同时把它加入 `.gitignore`，不要提交到仓库。

## 构建与部署

```bash
npm run clean
npm run build
npm run deploy
```

`npm run deploy` 只执行 `hexo deploy`，不会自动重新生成页面。发布前务必先 `npm run build`，否则可能把旧的 `public/` 发上去。首次部署前确认本机 Git 已登录有推送权限的 GitHub 账号。
