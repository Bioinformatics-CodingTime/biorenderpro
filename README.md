# SciSVG Library

由 Bioinformatics-CodingTime 开发和维护的个人开源项目。我的贡献包括离线检索页面、素材索引与分类，以及逐图整理来源、作者与许可证据。

[在线使用](https://bioinformatics-codingtime.github.io/biorenderpro/) · [下载离线版](https://github.com/Bioinformatics-CodingTime/biorenderpro/releases/latest/download/biorenderpro-svg.zip) · [SHA-256](https://github.com/Bioinformatics-CodingTime/biorenderpro/releases/latest/download/biorenderpro-svg.zip.sha256)

![SciSVG Library 的单核细胞搜索结果，显示图标预览和来源入口](gallery-preview.png)

界面截图节选，展示单核细胞图标。图标由 [Servier Medical Art](https://smart.servier.com/) 创作，经 Bioicons 收录，采用 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。

离线版解压后打开 `index.html`。如果已经在本机配置了启动命令，也可以输入 `biorenderpro`。

## 图标来源与许可

项目原创软件代码采用 [MIT 许可证](LICENSE)。第三方图标及上游材料沿用各自许可。每张图的署名、来源和许可可在页面的「署名与授权依据」中查看。

26,407 个通过本轮来源与许可核查的 SVG。原有 47,200 个去重条目中，20,793 个证据不足的条目已移出检索页和公开下载包，原件归档保留，不作侵权判断。[来源清单](COVERAGE.md) · [核查记录](notices/license-audit/report.json)

## 从源码构建

GitHub 的源码包不含 SVG。拿到离线版素材后，可运行以下命令重建索引、测试和打包。构建脚本只收录[核查清单](notices/license-audit/approved-records.json)里的素材。

```sh
python3 build_library.py
node test_gallery.cjs
python3 package_library.py
```
