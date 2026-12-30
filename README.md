# 我的博客

基于 **Hexo 8 + Butterfly 主题** 的个人博客，使用 **pnpm** 管理依赖，通过 **GitHub Actions** 自动部署到 **GitHub Pages**，并接入 **Pages CMS** 作为可视化编辑器。

## 本地开发

需要 Node.js 22+ 和 pnpm。

```bash
pnpm install
pnpm dev        # 启动预览：http://localhost:4000
pnpm build      # 生成静态站点到 public/
```

## 写文章

### 方式一：Pages CMS 可视化编辑（推荐）

1. 打开 <https://app.pagescms.org> 并用 GitHub 登录
2. 按提示安装 GitHub App 并选择本仓库
3. 左侧「文章」集合里新建 / 编辑文章，保存时会自动 commit 到仓库
4. GitHub Actions 收到提交后自动重新构建并发布

内容结构定义在根目录的 `.pages.yml` 中：标题、日期、摘要、标签、分类、封面图、正文（富文本 / Markdown 双模式）。

上传的图片存放在 `source/images/`，正文中引用路径为 `/images/文件名`。

### 方式二：直接写 Markdown

在 `source/_posts/` 下新建 `.md` 文件：

```markdown
---
title: 文章标题
date: 2026-12-28 10:00:00
tags: [标签1, 标签2]
categories: [分类]
description: 文章摘要
---

正文内容……
```

## 自定义

| 想改什么 | 改哪里 |
|---|---|
| 站点标题、副标题、作者、语言、url / root | `_config.yml` |
| 主题外观、导航菜单、搜索、公告、作者卡片 | `_config.butterfly.yml` |
| 关于页 | `source/about/index.md` |
| 文章 | `source/_posts/` |
| 图片 | `source/images/` |
| 首页横幅（logo、背景、标题排版） | `source/css/custom.css` |
| 可视化编辑器字段 | `.pages.yml` |

> 如果仓库名不是 `<用户名>.github.io`（即站点部署在 `https://<用户名>.github.io/<仓库名>/`），需要把 `_config.yml` 里的 `root` 改成 `/<仓库名>/`。

## 部署

仓库已包含 `.github/workflows/deploy.yml`：推送到 `main` 分支后自动用 pnpm 安装依赖、构建并发布到 GitHub Pages。

首次使用需要在 GitHub 仓库的 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。

## 目录结构

```
.
├── .github/workflows/deploy.yml   # GitHub Actions 自动部署
├── .pages.yml                     # Pages CMS 可视化编辑器配置
├── _config.yml                    # Hexo 站点配置
├── _config.butterfly.yml          # Butterfly 主题配置
├── pnpm-workspace.yaml            # pnpm 构建脚本白名单
├── source/
│   ├── _posts/                    # 文章（Markdown）
│   ├── images/                    # 图片资源（头像、logo）
│   ├── css/custom.css             # 首页横幅自定义样式
│   ├── about/                     # 关于页
│   ├── tags/                      # 标签页
│   └── categories/                # 分类页
└── package.json
```
