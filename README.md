# SciSVG Library

我是 WangShibo。我把 Bioicons、PhyloPic 等来源的科研图标整理到一个页面里，方便画图时找细胞、器官和实验设备。可以按关键词、来源或许可证筛选，也可以直接下载 SVG。

[在线使用](https://bioinformatics-codingtime.github.io/biorenderpro/) · [下载离线版](https://github.com/Bioinformatics-CodingTime/biorenderpro/releases/latest/download/biorenderpro-svg.zip) · [SHA-256](https://github.com/Bioinformatics-CodingTime/biorenderpro/releases/latest/download/biorenderpro-svg.zip.sha256)

离线版解压后打开 `index.html`。如果已经在本机配置了启动命令，也可以输入 `biorenderpro`。

## 图标来源与许可

目前收录 26,407 个 SVG。每张图下方都能查到原作者、出处和使用条件。用于论文或公开发布前，请看该图的许可证和署名要求。[来源清单](COVERAGE.md) · [核查记录](notices/license-audit/report.json)

我写的代码采用 [MIT 许可证](LICENSE)。图标沿用各自的原许可。项目与 BioRender 无关联。

## 从源码构建

GitHub 的源码包不含 SVG。拿到离线版素材后，可运行以下命令重建索引、测试和打包。构建脚本只收录[核查清单](notices/license-audit/approved-records.json)里的素材。

```sh
python3 build_library.py
node test_gallery.cjs
python3 package_library.py
```
