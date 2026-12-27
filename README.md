# 拾留 PomeKeep

一款 Windows 本地资料收集与搜索工具。按 `Ctrl + Space`，找回复制过的文字、图片和文件路径，查找截图、笔记与录屏，也能搜索指定文件夹里的文档正文和图片文字。

## 下载 2.7.2 正式版

| Windows x64 | 如何使用 |
| --- | --- |
| **[下载安装包](https://github.com/wmousew/PomeKeep-Releases/releases/download/v2.7.2/PomeKeep-2.7.2-windows-x64-setup.exe)** | 首次使用推荐。运行安装程序，按提示安装。 |
| **[下载便携 ZIP](https://github.com/wmousew/PomeKeep-Releases/releases/download/v2.7.2/PomeKeep-2.7.2.zip)** | 完整解压后，运行根目录的 `PomeKeep.exe`。保留 `app`、`update` 及更新后生成的 `rollback` 目录。 |

已经安装拾留？在「设置 → 常规」点击版本号检查更新。

[最新正式版](https://github.com/wmousew/PomeKeep-Releases/releases/latest) · [2.7.2 完整更新说明](https://github.com/wmousew/PomeKeep-Releases/releases/tag/v2.7.2) · [文件校验清单](https://github.com/wmousew/PomeKeep-Releases/releases/download/v2.7.2/SHA256SUMS.txt) · [历史版本](https://github.com/wmousew/PomeKeep-Releases/releases)

> 下载时请选择上方安装包或便携 ZIP。`update.json`、`update.sig` 和更新 ZIP 供客户端使用。本仓库仅提供公开说明和发布附件，GitHub 自动生成的 Source code 压缩包只包含 README。

## 2.7.2 更新亮点

- **自动滚动长截图**　支持向下和向右自动滚动。改善 WPS 空白表格和部分列标被遮挡时的拼接，识别到工作表边界后自动停止。
- **长图导出 PDF**　长图和标注会按拼接方向自动分页，导出为 A4 PDF 后仍可继续编辑。
- **图片文字预览**　直接在原图上查看命中位置。滚轮缩放、拖动查看，切换到下一处时保留缩放比例。
- **内容搜索**　每次显示 100 个文件，可继续加载。右键复制文件名、路径或命中摘要。超过 10 MiB 的 `.log` 和数字轮转日志会索引开头最多 8 MiB 和末尾约 2 MiB。
- **索引管理**　可暂停索引、重建单个目录的索引、查看空间占用与失败原因，并重试选中的文件。
- **定时关机与托盘**　关机前 30 秒可推迟或取消。到点仍在录屏、暂停录屏或保存录屏时，拾留会取消本次关机。系统托盘恢复后，拾留会尝试重新注册图标。

## 快速上手

### 搜索文件正文和图片文字

在「设置 → 内容搜索」添加一个或多个文件夹，可自定义目录名、是否包含子文件夹及排除规则。索引在本机更新。按 `Ctrl + Space` 呼出搜索框，输入 `/` 查看命令提示。

| 在搜索框输入 | 搜索范围 |
| --- | --- |
| `/d 合同` | 所有已添加目录中的文本和图片文字 |
| `/dt 连接超时` | 文本、Markdown、代码、配置、日志和 Word `.docx` 正文及表格 |
| `/di 发票` | PNG、JPEG、BMP、WebP 和 TIFF 图片中识别出的文字 |
| `/di @票据 发票` | 只搜索名为「票据」的目录中的图片文字 |
| `/dt @"项目 文档" 验收` | 搜索名称含空格的指定目录中的文本 |

同一文件只显示一条结果，并标注关键词出现次数。选中结果后按 `Alt + →` 展开预览，使用「上一处」「下一处」切换，或复制当前片段。

### 截取长网页和宽表格

1. 将网页滚到顶部，或将表格移到最左侧。按 `Ctrl + Shift + A` 框选内容，把滚动条留在选区外。表格内容较少时，横向建议框入列标，竖向建议框入行号。
2. 在添加标注前，打开「更多」，选择「长截图（手动滚动）」或「横向长截图」。将选区中心对准可滚动的内容，点击「自动滚动」。也可以用滚轮向下滚动，或拖动对应方向的滚动条。
3. 自动拼接失败时，拾留会原地重试最多两次。如果预览末端出现红线，请回滚到与已拼接末尾有重叠的位置再继续。红线不会出现在成图中。
4. 点击「完成」进入长图编辑器，添加标注后可复制、保存图片或导出 PDF。

### 安排定时关机

输入 `/shutdown 1h30m`，按 Enter 查看预计关机时间，点击「安排关机」后开始计时。支持天 `d`、小时 `h`、分钟 `m`、秒 `s` 连写。可用 `/shutdown cancel` 或托盘菜单取消，退出拾留也会取消计划。请提前保存工作。

[2.7.1 更新说明 · 横向长截图与定时关机](https://github.com/wmousew/PomeKeep-Releases/releases/tag/v2.7.1)

## 自动更新与数据

在「设置 → 常规」开启自动更新后，拾留会在后台检查并准备兼容的更新。出现红点时，点击版本号执行更新。关闭自动更新后仍可手动检查。特殊升级会提示使用安装包。

- 更新清单经过签名校验。兼容的版本支持跨版本更新，未变化的文件继续使用，仅保留最近一次更新所需的差异回退文件。试启动失败或更新中断时可恢复旧程序。
- 正式版资料保存在 `%APPDATA%\pomekeep`，与程序目录分开。卸载时默认保留资料，只有主动勾选删除后才会移除。

<details>
<summary>测试版与正式版有什么区别？</summary>

[公开测试版 2.5.3-beta.3](https://github.com/wmousew/PomeKeep-Releases/releases/tag/v2.5.3-beta.3) · [测试更新渠道](https://github.com/wmousew/PomeKeep-Releases/releases/tag/beta)

两版分开安装，资料不合并、不自动同步。测试版资料保存在 `%APPDATA%\pomekeep-beta`。首次需单独安装测试版，后续可在测试版内更新。两版默认快捷键相同，建议分别设置或退出另一版后使用。

</details>

## 帮助与反馈

在「设置 → 帮助与反馈」查看使用说明、常见问题和诊断报告。

- [提交 GitHub 反馈](https://github.com/wmousew/PomeKeep-Releases/issues)时，请提供软件版本、Windows 版本和复现步骤。上传截图或日志前，请移除敏感内容。
- QQ 交流群 **460575997** · 微信 **mouse_zxc**
