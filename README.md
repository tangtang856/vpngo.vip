# vpngo.vip — 机场节点知识库（纯 HTML + 原生 CSS 版）

围绕「首选机场VPN推荐」构建的纯静态机场节点知识库。**零构建器、零外部框架依赖、严格使用标准相对路径**，支持本地直接双击 `index.html`（`file://` 协议）浏览，也可直接上传至任意静态托管平台或服务器部署到 `https://vpngo.vip`。

## 目录结构

- `index.html` — 首页
- `knowledge/` — 知识库栏目及条目
- `recommendations/` — 机场推荐栏目及条目
- `rankings/` — 机场排行栏目及条目
- `reviews/` — 机场测评栏目及条目
- `tutorials/` — 使用教程栏目及条目
- `blog/` — 博客文章栏目及条目
- `search.html` & `js/search-data.js` — 纯本地离线可用的站内搜索
- `about.html` / `contact.html` / `privacy.html` / `404.html` — 辅助页面
- `css/style.css` — 原生 CSS 样式表
- `images/` & `favicon.svg` — 轻量化 SVG 配图与图标
- `content-templates/article-template.html` — 新增文章 HTML 模板
- `robots.txt` & `sitemap.xml` — 搜索引擎爬虫引导与站点地图

## 本地预览与上线部署

1. **本地直接双击打开**：在文件管理器中直接双击根目录的 `index.html`，所有样式、图片、站内跳转与站内搜索均可正常运行。
2. **上线部署到 `vpngo.vip`**：将整个目录直接上传至 Cloudflare Pages、Vercel、GitHub Pages、Nginx 或 Caddy 的站点根目录，无需执行任何构建命令。
