# 第三方库清单（Third-Party Notices）

本项目（本地工具箱）自有代码以 MIT License 开源。页面运行时通过公共 CDN（jsDelivr / cdnjs）加载以下第三方开源库，均未修改、未打包进本仓库。它们保留各自的许可证，不受本项目 MIT 许可证覆盖。

核查日期：2026-12-19（中午矢量版新增 fontkit 与 Noto Sans SC 两项）。

| 库 | 版本 | 用途 | 许可证 | 可商用/再分发 |
|---|---|---|---|---|
| pdf-lib | 1.17.1 | PDF 合并、提取、水印、压缩、签名、生成 | MIT | 是，保留版权声明即可 |
| PDF.js (pdfjs-dist) | 3.11.174 | PDF 预览、逐页渲染转图片（含 worker） | Apache-2.0 | 是，保留声明与 NOTICE |
| Tesseract.js | 5.0.5 | 中文 OCR 提取文字（运行时另下载引擎与语言数据，同为 Apache-2.0） | Apache-2.0 | 是，保留声明与 NOTICE |
| mammoth.js | 1.8.0 | Word docx 读取转换 | BSD-2-Clause | 是，保留版权声明即可 |
| SheetJS (xlsx) | 0.18.5 | Excel xlsx/xls/csv 读写转换 | Apache-2.0 | 是。注意：0.18.5 是最后一个 Apache-2.0 社区版，后续版本为专有许可，升级前须重新核查，不要直接升版 |
| marked | 12.0.2 | Markdown 转 HTML | MIT | 是，保留版权声明即可 |
| turndown | 7.2.0 | HTML 转 Markdown | MIT | 是，保留版权声明即可 |
| html2canvas | 1.4.1 | 页面/文档渲染为图片 | MIT | 是，保留版权声明即可 |
| JSZip | 3.10.1 | docx 等 ZIP 结构打包生成 | MIT 或 GPL-3.0 双许可，本项目选用 MIT | 是（按 MIT 条款） |
| lamejs | 1.2.1 | 音频转 MP3 编码 | **LGPL-3.0** | 可商用，但有弱著佐权条件，见下 |
| heic2any | 0.0.4 | HEIC 照片解码（按需动态加载） | 包装层 MIT，**内含 libheif / libde265 为 LGPL-3.0** | 可商用，但有弱著佐权条件，见下 |
| @pdf-lib/fontkit | 1.1.1 | CAD 转 PDF 时生成中文字体子集并嵌入（按需动态加载） | MIT | 是，保留版权声明即可 |
| Noto Sans SC（经 @fontsource/noto-sans-sc 分发） | 5.2.5 | CAD 中文标注的字体子集来源，首次转换按需下载字体分片 | SIL Open Font License 1.1（OFL-1.1） | 是，可商用与再分发，须保留许可证与版权声明，字体本身不得单独出售 |

## LGPL 组件说明（lamejs、libheif）

- 这两个组件为 LGPL-3.0 弱著佐权许可：允许商用与再分发，但要求保留其许可证与版权声明、提供对应源码的获取方式，并允许用户替换该组件。
- 本项目的处理方式：不修改、不打包进仓库，以独立文件形式从公共 CDN 原样加载，用户可通过修改 `index.html` 中的 CDN 地址替换为其他版本；源码分别见其上游项目（zhuker/lamejs、alexcorvi/heic2any、strukturag/libheif）。
- 若将来把这两个库打包进仓库或离线版分发，须同时附带 LGPL-3.0 许可证全文与对应源码（或源码获取方式），且不得对替换行为加技术限制。若不愿承担该义务，可移除音频转 MP3 与 HEIC 解码两个功能，其余功能不受影响。
- 本项目自有代码不因引用 LGPL 组件而变为 LGPL；MIT 许可范围仅限自有代码。

## 其他说明

- CDN 地址写死在 `index.html` 头部与动态加载代码中，版本已固定，不会自动升级。
- 各库的完整许可证文本见其上游仓库与 npm 包内 LICENSE 文件；Apache-2.0 组件如附带 NOTICE 文件，再分发时须一并保留。
- 本清单为发布前人工核查结果，不构成法律意见；商用分发前建议再复核一遍上游许可证。
