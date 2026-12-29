# Jale 的记录站

[访问网站](https://ljl0509.github.io/) · [最新版本](https://github.com/LJL0509/LJL0509.github.io/releases/latest)

你好，我是 Jale。这里记着我想过怎样的生活，也记着我在学习、做项目和跟朋友出去玩时，慢慢想明白的事。

> 让自己开心是美好生活的答案。

## v1.0.0 · 给自己的重要启发

[想赢就会兴奋，怕输才会紧张。](https://ljl0509.github.io/about.html#want-to-win)

这句话放在「关于我」的座右铭下方。两行毛笔字在屏幕中央展开，朱红色标出「想赢」和「怕输」。

![给自己的重要启发](docs/screenshots/site-check-2.png)

## 站内导航

| 页面 | 编辑文件 | 内容 |
| --- | --- | --- |
| [首页](https://ljl0509.github.io/) | `index.html` | 网站定位和栏目入口 |
| [关于我](https://ljl0509.github.io/about.html) | `about.html` | 自我介绍、座右铭、重要启发、时间观、目标和联系方式 |
| [成长记录](https://ljl0509.github.io/efforts.html) | `efforts.html` | 做过的项目、生活节奏和自己的变化 |
| [方法记录](https://ljl0509.github.io/results.html) | `results.html` | AI 协作、研究写作和项目推进方法 |
| [生活碎片](https://ljl0509.github.io/fragments.html) | `fragments.html` | 旅行照片、日记和随想 |

## 本地预览与发布

1. 克隆仓库或下载 Release 源码并解压，直接打开根目录的 `index.html`。本站使用 HTML、CSS 和原生 JavaScript，无需安装依赖。
2. 修改上表对应的 HTML。新增照片放入 `assets/fragments/`，用相对路径引用。全站导航和页脚在 `js/site.js`，样式在 `css/styles.css`。
3. 在电脑和手机宽度下预览。修改共享文件后，更新页面中对应的 `?v=` 版本号，让浏览器加载新文件。
4. 在 GitHub Desktop 检查变更，提交到 `main` 并点击 **Push origin**。GitHub Pages 部署完成后，打开线上页面核对。

毛笔字使用 Ma Shan Zheng 的本地字体子集，仅包含当前引文用字。换句子时需同步更新 `assets/fonts/` 中的字体文件。参见 [SIL Open Font License](assets/fonts/OFL.txt)。

更多说明：[维护指南](docs/MAINTENANCE.md) · [站点规划](docs/SITE-PLAN.md)
