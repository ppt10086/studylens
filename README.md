# StudyLens

**个人英语词汇学习系统 · Personal English Vocabulary Learning System**

将词汇学习与复习放在同一个简洁界面中。浏览器访问，无需安装桌面客户端。
A browser-based workspace for vocabulary learning and review.

[访问网站 · Open app](https://ppt10086.github.io/studylens/)

## 仓库定位 · Repository scope

这里保存网站部署产物，包括单文件页面、应用图标与 Web App Manifest。源码开发与版本备份由独立私有仓库维护。
This repository contains the published static site. Development sources and backups are maintained separately.

## 文件导航 · Files

| 路径 / Path | 用途 / Purpose |
| --- | --- |
| `index.html` | 网站入口 / Application entry |
| `manifest.webmanifest` | Web App 元数据 / Web app metadata |
| `icon-*.png`、`favicon*` | 应用与浏览器图标 / App and browser icons |

## 预览与维护 · Preview and maintenance

安装 Python 后，在仓库目录运行： / With Python installed, run:

```bash
python -m http.server 8000
```

访问 http://localhost:8000 。本地预览仍可能依赖线上服务及网络资源。
Open http://localhost:8000. Online services and external resources may still require network access.

部署时保留入口文件、图标与 manifest 的相对路径。修改应优先在源项目完成后重新发布。
Preserve relative asset paths. Make changes in the source project and republish the site.
