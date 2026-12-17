本博客是在 https://github.com/leopardpan/leopardpan.github.io.git 做的修改

## 项目简介

这是基于 Jekyll 的个人博客与作品展示站点，线上地址为 <https://woshizhouqiang.github.io>。站点包含博客文章、归档、标签、关于页面，以及转轮、SVG 动画等独立作品页面。

## 技术栈

- Jekyll 3.3.1 与 Liquid 模板
- Markdown / HTML 文章与页面
- jekyll-paginate 分页、redcarpet Markdown 渲染
- CSS、JavaScript 和静态图片、音频资源
- GitHub Pages 托管与自动部署

## 本地开发

### 环境准备

安装 Ruby、RubyGems 和 Bundler，然后克隆仓库并安装依赖：

```bash
git clone https://github.com/woshizhouqiang/woshizhouqiang.github.io.git
cd woshizhouqiang.github.io
gem install bundler
bundle install
```

依赖版本记录在 `Gemfile.lock` 中，请不要在仅修改内容时更新该文件。

### 启动预览

```bash
bundle exec jekyll serve --watch
```

也可以使用 Rakefile 中的预览任务：

```bash
rake preview
```

启动后访问 <http://127.0.0.1:4000>。修改文章、页面或样式后，Jekyll 会监听变更并重新生成站点。

### 构建

```bash
bundle exec jekyll build
```

构建结果输出到 `_site/` 目录；该目录由命令生成，无需手动修改或提交。

## 发布文章

文章放在 `_posts/` 目录，文件名格式为 `YYYY-MM-DD-标题.md`，也支持 `.html`，例如 `2026-12-18-my-first-post.md`。文件顶部的 front matter 至少应包含 `layout` 和 `title`，可按需添加摘要、分类和标签：

```yaml
---
layout: post
title: "我的第一篇文章"
description: "文章摘要"
category: "技术"
tags: [Jekyll, GitHub Pages]
---

{% include JB/setup %}

正文从这里开始。
```

也可以使用 Rakefile 创建带 front matter 的文章模板：

```bash
rake post title="My First Post" date="2026-12-18" tags="[jekyll]"
```

文章日期由文件名决定。保存并提交到部署分支后，文章会按照 `_config.yml` 中的 `permalink` 规则生成访问地址。

## 静态页面与资源

- `about.md`、`archive.html`、`tags.html` 等页面放在仓库根目录，通过 front matter 指定布局；也可在子目录中放置独立 HTML 页面。
- 图片、样式、脚本和音频分别放在 `images/`、`css/`、`js/`、`music/` 等目录，文章中使用 `/images/example.jpg` 这样的根路径引用。
- `_layouts/` 和 `_includes/` 分别保存布局与可复用模板片段；`_config.yml` 保存站点配置。
- `_posts/` 中需要完全独立 HTML 结构的作品页面可设置 `layout: none`，现有作品页面可作为参考。

## 部署

GitHub Pages 已配置为从 `master` 分支根目录发布站点。将更改合并或推送到 `master` 后，GitHub Pages 会自动使用 Jekyll 构建并部署，无需手动上传 `_site/` 或执行额外部署命令。

日常修改建议在分支上完成并提交 Pull Request；合并到 `master` 后，在仓库的 Actions 或 Pages 部署记录中查看发布状态。