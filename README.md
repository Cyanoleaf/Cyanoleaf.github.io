# CyanoLeaf

CyanoLeaf 的个人博客，基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod)，部署在 GitHub Pages。

## 目录

- `content/posts/<slug>/index.md`：文章，图片与 `index.md` 同目录，用相对路径引用
- `assets/css/extended/custom.css`：全站样式（壁纸、毛玻璃卡片、主题色）
- `layouts/_partials/extend_head.html`：Cloudflare Web Analytics 注入
- `themes/PaperMod/`：主题源码，随仓库提交，无需子模块
- `hugo.yaml`：站点配置

## 本地预览

需要 Hugo extended 0.173.1（`hugo version` 确认）：

```bash
hugo server -D          # 本地预览（含草稿）
hugo --gc --minify      # 生产构建，输出到 public/
hugo new content posts/<slug>/index.md
```

## 写作约定

- Front matter 使用 YAML：`title / date / draft / categories / summary`
- 新文章默认 `draft: true`，发布前改为 `false`；`date` 不要晚于当前时间
- 只使用 `categories`，未启用 `tags`

## 部署

push 到 `main` 后，`.github/workflows/hugo.yml` 自动构建并发布到 GitHub Pages：<https://cyanoleaf.github.io/>

- 仓库：`Cyanoleaf/Cyanoleaf.github.io`（Public），Pages Source 为 GitHub Actions
- 统计：在 `hugo.yaml` 的 `params.cloudflareAnalyticsToken` 填入 Cloudflare Web Analytics 的 token 后自动生效
