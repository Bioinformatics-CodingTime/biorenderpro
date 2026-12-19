# SciSVG Library

SciSVG Library is an open-source tool for finding scientific SVG icons, developed and maintained by Bioinformatics-CodingTime. The project includes an offline search interface, a categorized icon index, and a record of each icon's source, creator, and license.

[Open the library](https://bioinformatics-codingtime.github.io/biorenderpro/) · [Download the offline library](https://github.com/Bioinformatics-CodingTime/biorenderpro/releases/latest/download/biorenderpro-svg.zip) · [SHA-256 checksum](https://github.com/Bioinformatics-CodingTime/biorenderpro/releases/latest/download/biorenderpro-svg.zip.sha256)

![Monocyte search results in SciSVG Library, with icon previews and source links](gallery-preview.png)

The screenshot shows monocyte icons created by [Servier Medical Art](https://smart.servier.com/), listed in Bioicons, and licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

Extract the offline ZIP and open `index.html`. If you have set up the local launcher, run `biorenderpro`.

## Sources and licenses

The project's original software code is licensed under the [MIT License](LICENSE). Third-party icons and upstream materials retain their own licenses. Each icon card shows the credit, source, and license.

The library includes 26,407 SVGs with verified sources and license records. Of the original 47,200 unique icons, 20,793 had too little evidence to include in the gallery or public download. Their original files were archived. [Source list](COVERAGE.md) · [Review records](notices/license-audit/report.json)

## Build from source

The GitHub source ZIP does not contain the SVGs. Extract the offline library and run the following commands from its folder to rebuild the index, run the tests, and package the library. The build includes only icons listed in the [reviewed catalog](notices/license-audit/approved-records.json).

```sh
python3 build_library.py
node test_gallery.cjs
python3 package_library.py
```
