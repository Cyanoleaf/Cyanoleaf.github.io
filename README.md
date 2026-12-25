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
- Front matter 为 YAML：`title / date / draft / categories / summary / cover`（标签体系已关闭，不再使用 `tags`）
- 新文章默认 `draft: true`，发布前改为 `false`
- 独立页面：`content/search.md`（搜索页）、`content/archives.md`（归档页）

## 配置要点（hugo.yaml）

- `baseURL: https://cyanoleaf.github.io/`
- 搜索：`outputs.home` 包含 `JSON`，由 PaperMod 内置 Fuse.js 实现
- 统计：`params.cloudflareAnalyticsToken` 填入 Cloudflare Web Analytics 的 token 后，`layouts/_partials/extend_head.html` 会自动注入 beacon 脚本
- 评论：暂未启用

## 部署（GitHub Pages）

仓库需为 **Public**，并改名为 `Cyanoleaf.github.io`（用户站点，地址 `https://cyanoleaf.github.io/`）。GitHub Actions 工作流 `.github/workflows/hugo.yml` 在 push 到 `main` 时自动安装 Hugo extended 0.173.1、构建并发布到 GitHub Pages。

- 连接 GitHub 仓库 `Cyanoleaf/Cyanoleaf.github.io`，分支 `main`
- GitHub 仓库 Settings → Pages → Build and deployment → Source：**GitHub Actions**
- 工作流中固定 `HUGO_VERSION = 0.173.1`，构建命令 `hugo --gc --minify --baseURL <pages base_url>/`
- 线上地址：`https://cyanoleaf.github.io/`
