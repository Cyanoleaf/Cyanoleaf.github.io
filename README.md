# CyanoLeaf

CyanoLeaf 的个人博客，使用 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 构建，部署在 Cloudflare Pages。

## 本地环境

- Hugo extended 0.173.1（Windows 下已安装到 `D:\CyanoLeaf\Tools\hugo`）
- 主题 PaperMod 已直接放在 `themes/PaperMod`（master 快照 `2ede2cd`），随仓库提交，无需初始化子模块

## 常用命令

```bash
# 本地预览（含草稿）
hugo server -D

# 生产构建（输出到 public/）
hugo --gc --minify

# 新建文章（页包形式，图片和 index.md 放同一目录）
hugo new content posts/my-post/index.md
```

## 写作约定

- 文章目录：`content/posts/<slug>/index.md`，图片放在同目录，Markdown 里用相对路径引用
- Front matter 为 YAML：`title / date / draft / tags / categories / summary / cover`
- 新文章默认 `draft: true`，发布前改为 `false`
- 独立页面：`content/search.md`（搜索页）、`content/archives.md`（归档页）

## 配置要点（hugo.yaml）

- `baseURL: https://cyanoleaf.3948526181.workers.dev/`
- 搜索：`outputs.home` 包含 `JSON`，由 PaperMod 内置 Fuse.js 实现
- 统计：`params.cloudflareAnalyticsToken` 填入 Cloudflare Web Analytics 的 token 后，`layouts/_partials/extend_head.html` 会自动注入 beacon 脚本
- 评论：暂未启用

## 部署（Cloudflare Workers Builds 静态资源）

Cloudflare 新版控制台已不再提供 Pages 创建入口，站点改走 Workers 静态资源（`wrangler.jsonc` 指定 `assets.directory = ./public`）。

- 连接 GitHub 仓库 `Cyanoleaf/cyanoleaf-blog`，分支 `main`，Project name：`cyanoleaf`
- 构建命令：`hugo --gc --minify`
- 部署命令：`npx wrangler deploy`（默认）
- 构建环境变量：`HUGO_VERSION = 0.173.1`（镜像默认 0.147.7，低于 PaperMod 要求的 0.158.0）
- 线上地址：`https://cyanoleaf.3948526181.workers.dev/`
