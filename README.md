# companion-reading-pages

Public reading HTML for daily companion notes and X digests.

- [站点首页](https://seraphimhj.github.io/companion-reading-pages/)由根目录 `index.html` 提供，链接到两个栏目。
- [论文伴读](https://seraphimhj.github.io/companion-reading-pages/reading/)由 `reading/index.html` 提供目录，文章发布到 `reading/YYYY-MM-DD-slug.html`。在黄小刀工作区运行 `python3 -B reading/package.py` 发布文章并更新目录。
- [每日 X 上创投科技摘要](https://seraphimhj.github.io/companion-reading-pages/digest/)沿用 `digest/index.html` 和 `digest/YYYY-MM-DD.html`，由现有摘要发布流程维护。
- 根目录已有的伴读 HTML 保留原路径，供历史链接访问。

GitHub Pages 从 `main` 根目录发布，`.nojekyll` 使 HTML 按原样提供。
