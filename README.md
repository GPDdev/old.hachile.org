# Hachile 旧版个人主页

<div align="center">
<img alt="HTML、CSS 和 JavaScript" src="https://img.shields.io/badge/HTML%20%2F%20CSS%20%2F%20JavaScript-static-blue">
<a href="LICENSE"><img alt="Apache License 2.0" src="https://img.shields.io/badge/License-Apache--2.0-green"></a>
</div>

[页面入口](#页面入口) / [本地预览](#本地预览) / [维护与许可](#维护与许可)

[old.hachile.org](https://old.hachile.org/) 保留了 Hachile 个人主页的纯静态版本。首页可以选择两种身份，也能进入博客、科研、开发和画廊。

## 页面入口

| 页面 | 内容 |
| --- | --- |
| [首页](index.html) | 选择身份，浏览其他站点 |
| [Gunpowder](gunpowder/index.html) | 学习、开发、社交账号和交流群 |
| [Pegasus Bluie](skyblue/index.html) | 天蓝晨风的小马身份、社交账号和社群 |

其他主页入口包括 [gpddev.github.io](https://gpddev.github.io/) 和 [www.hachile.org](https://www.hachile.org/)。

## 本地预览

仓库中已包含页面和静态资源，无需构建。在装有 Python 3 的电脑上，从仓库根目录启动本地服务器。

```bash
python -m http.server 8000 --bind 127.0.0.1
```

打开 <http://127.0.0.1:8000/>，点击两张身份卡片，检查子页面和返回链接。用 `Ctrl+C` 停止服务。

## 维护与许可

页面内容分别写在三个 HTML 文件中。共用样式位于 [assets/style.css](assets/style.css)，复制按钮和提示由 [assets/app.js](assets/app.js) 处理。提交样式改动前，请在窄屏和桌面宽度下分别检查两页的图片、导航和复制按钮。

站点代码采用 [Apache License 2.0](LICENSE)。
