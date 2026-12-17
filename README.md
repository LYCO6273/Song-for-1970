# Song for 1970

> 把一页 1970 年的书，重新排成一句话。

![Song for 1970 字样](specimen/specimen.png)

Song for 1970 是一套从 1970 年版《十万个为什么》（上海市出版革命组）十册扫描件中逐字取样的宋体字库。它保留了铅字横细竖粗的对比、墨色不匀和磨损，同时重新整理了重心、字宽与基线，使旧书里的字可以重新进入当代的正文排版。

它不是在复制某一套现成的“1970 年宋体”，而是把这一部书里反复出现的字形关系重新组织成一套字。书内字保留原页来源；组装字与外接字也各有记录。

## 快速信息

| 项目 | 说明 |
| --- | --- |
| 字体文件 | [`SongFor1970-Regular.ttf`](SongFor1970-Regular.ttf) |
| 项目名 | Song for 1970 |
| 字族名 | `Song for 一九七〇` |
| 字重 | Regular，单一字重 |
| 版本 | 0.9.0 |
| 编码字符 | 7,293 |
| 汉字覆盖 | GB 2312 汉字 6,763 / 6,763 |
| 蓝本 | 1970 年版《十万个为什么》十册，2,535 页，缺第 4 册 |
| 许可 | SIL Open Font License 1.1（[LICENSE](LICENSE) / [OFL.txt](OFL.txt)） |

> 仓库名是 `Song-for-1970`，字库内部可见的字体名是 `Song for 一九七〇`。在软件、CSS 里调用时请使用后者。

## 安装与使用

1. 下载 [`SongFor1970-Regular.ttf`](SongFor1970-Regular.ttf)。
2. macOS：双击，在字体册中安装；Windows：右键 → 安装；Linux：复制到 `~/.local/share/fonts/`，运行 `fc-cache -f`。
3. 在软件中选择字族 **Song for 一九七〇**。

网页中使用：

```css
@font-face {
  font-family: "Song for 一九七〇";
  src: url("SongFor1970-Regular.ttf") format("truetype");
  font-weight: 400;
  font-style: normal;
}
```

本字库是静态 TTF，只有一个 Regular 字重；没有 Italic、Bold 或可变字体版本。

## 字形从哪里来

| 来源 | 字符数 | 说明 |
| --- | ---: | --- |
| 书内整字重建 | 3,529 | 从扫描印样逐字清洗、矢量化；含 10 个数字、26 个大写字母、26 个小写字母 |
| 书内部件组装 | 672 | 用书内同位置部件重组，按参考字安排占位 |
| Noto Serif SC 补齐 | 3,092 | 3,029 个汉字 + 63 个混排字符 |
| **合计** | **7,293** | 覆盖 GB 2312 汉字 6,763 个 |

逐字清单见 [`external-glyphs.csv`](external-glyphs.csv)，按组列出的字符见 [`字形来源清单.txt`](字形来源清单.txt)，完整统计与优先替换清单见 [`字库覆盖说明.md`](字库覆盖说明.md)。

其中，3,529 个书内整字包含 95 个来自书内的非 GB 2312 汉字；3,092 个补齐字符和 672 个组装字不应当作 1970 年那本书的“原样”。

## 它是怎么做出来的

- 从 10 册（缺第 4 册）的 2,535 页灰度扫描开始。正文 16.7 pt，等效 182 dpi，一个字约 42 px。
- 行级 OCR 只用于定位；用锁相字格与首字墨迹对齐，切出 728,209 个字格。
- 每个字从所有印样中挑一枚结构完整的样本；不做统计平均——1 像素的横画会在平均中消失，“用”会被做成“川”。
- 4× 上采样后描轮廓；按每个样本自己的 em、基线、裁切偏移换算到字体坐标，重心对齐 Noto Serif SC 同字的外接框中心。
- 书内整字不够时，从书内同位置取部件组装（例如「妳」=「她」的左位女旁 +「尔」右件）；仍缺的字由 Noto Serif SC 补齐，并逐字记录来源。
- 逐字目检、换样、重排；修正 `hmtx` 的 lsb、`OS/2` 等排印工程属性。

更完整的流程、判断与踩过的坑见 [`docs/method.md`](docs/method.md)。

## 已知的限制

- 3,092 个外接字来自 Noto Serif SC，笔画比 1970 年的铅字略轻（约 0.1 px，在 42 px 字号上），混排时看得出来。
- 书内整字保留了原印样的墨色、毛边与局部杂点；放大使用时会更明显。
- 672 个组装字来自同位置部件的拼接，不等于原书一定有一个这样的字。
- 标点与部分混排字符来自 Noto；本项目尚未单独重做标点设计。
- 目前只有 Regular 一个字重，没有 Italic/Bold。
- 蓝本缺第 4 册；一些生僻字还没有书内样本。

## 版本与下一步

- 当前版本 **0.9.0**：GB 2312 汉字全覆盖，7,293 个编码字符。
- 下一步优先处理 [`字库覆盖说明.md`](字库覆盖说明.md) 中“书里出现过、但还没用上”的字；长期看，希望有更多字能从这本书里取回，而不是依赖外接。
- 版本记录见 [`FONTLOG.txt`](FONTLOG.txt)。

## 仓库结构

```text
.
├── SongFor1970-Regular.ttf
├── README.md
├── LICENSE
├── OFL.txt
├── FONTLOG.txt
├── CITATION.cff
├── .gitignore
├── 字库覆盖说明.md
├── external-glyphs.csv
├── 字形来源清单.txt
├── docs/
│   ├── method.md
│   └── credits.md
└── specimen/
    └── specimen.png
```

## 出处与许可

- **字体文件**：SIL Open Font License 1.1，全文见 [`LICENSE`](LICENSE) 与 [`OFL.txt`](OFL.txt)（两者内容相同，后者是字体圈的常用文件名）。字库由 Noto Serif SC 的部分字形补全，原始版权声明与修改声明都保留在该文件中。
- **蓝本**：1970 年版《十万个为什么》（上海市出版革命组）。本仓库**不包含**原书扫描件。
- **方法参考**：Riccardo Olocco、Michele Patanè《复刻字体设计：字体设计的历史学方法手册》（同济大学出版社，2024）。本仓库**不包含**该书图版。
- **项目图版与样张**：由 Song for 1970 项目制作。引用时请注明项目与仓库地址。
- **上游字体**：Noto Serif SC（Google / Adobe）；Noto 是 Google LLC 的商标。

更完整的来源与工具清单见 [`docs/credits.md`](docs/credits.md)。

## 引用

如果这套字出现在论文、书籍或作品中，欢迎注明本仓库；引用信息见 [`CITATION.cff`](CITATION.cff)。

## 反馈

发现错字、漏字、标点问题，欢迎开 Issue。请尽量附上：

- 字符（或 Unicode 码位）；
- 截图或试排文本；
- 使用的系统与软件。

如果某个字在 1970 年原书里出现过但你手里仍显示为 Noto 字形，可以先查看 [`字库覆盖说明.md`](字库覆盖说明.md) 里的“优先优化清单”。

## 参考

- Riccardo Olocco, Michele Patanè. *Designing Type Revivals: Handbook for a Historical Approach to Typeface Design*. Lazy Dog Press, 2022.
- 中文版：陈渚、Gerry Leonidas 主编，何诗旸译，《复刻字体设计：字体设计的历史学方法手册》，同济大学出版社，2024。
- [Designing Type Revivals 项目官网](https://www.designingtyperevivals.com/)
- Noto Serif SC（Google / Adobe），SIL Open Font License 1.1。
- 《十万个为什么》，上海市出版革命组，1970。

---

*English summary: Song for 1970 is a Song-style typeface reconstructed from printed glyphs in the 1970 edition of 《十万个为什么》 (Shanghai Publishing Revolution Group). It contains 7,293 encoded characters and covers all 6,763 GB 2312 Hanzi. Characters without book samples are filled with Noto Serif SC. The font is released under the SIL Open Font License 1.1; source scans and reference book plates are not included in this repository.*
