# faofishingreport Wiki

<img src="https://raw.githubusercontent.com/Linbojun99/faofishingreport/main/man/figures/logo.png" align="right" height="120" alt="faofishingreport logo" />

**faofishingreport**把FAO全球捕捞产量统计（Global Capture Production）整理成报告用的图表、地图和表格，可按渔区、国家和物种分析，图表可用中文、英文或中英双语，并能一键生成Word评估报告。

**faofishingreport** turns the FAO Global Capture Production statistics into charts, maps and tables for reports, by fishing area, country and species, in Chinese, English or both, and writes a Word assessment report in one call.

当前版本 Current version：**0.8.0**（[更新日志 Changelog](https://linbojun99.github.io/faofishingreport/news/index.html)）

## 📚 文档 · Documentation

| | 中文 | English |
|---|---|---|
| 网站首页 Website | [中文首页](https://linbojun99.github.io/faofishingreport/articles/zh/index.html) | [Home](https://linbojun99.github.io/faofishingreport/) |
| 🎓 教程 Tutorial（FAO 67区） | [从零到报告](https://linbojun99.github.io/faofishingreport/articles/zh/tutorial-67.html) | [From zero to a report](https://linbojun99.github.io/faofishingreport/articles/tutorial-67.html) |
| 快速入门 Get started | [快速入门](https://linbojun99.github.io/faofishingreport/articles/zh/get-started.html) | [Get started](https://linbojun99.github.io/faofishingreport/articles/get-started.html) |
| 函数参考 Reference | [中文函数参考](https://linbojun99.github.io/faofishingreport/articles/zh/reference/index.html) | [Reference](https://linbojun99.github.io/faofishingreport/reference/index.html) |
| 全部文章 Articles | [中文文档](https://linbojun99.github.io/faofishingreport/articles/index.html) | [Guides](https://linbojun99.github.io/faofishingreport/articles/index.html) |

网站右上角的“中文 / English”按钮可以在中英文页面之间切换。The “中文 / English” button at the top right of the website switches language.

## 🧭 本Wiki · In this wiki

- [[安装与配置 · Installation|Installation]]：安装、依赖包、JAGS、字体和数据文件夹
- [[教程：FAO 67区从零到报告 · Tutorial|Tutorial-67]]：一个完整示例（东北太平洋），讲解每张图怎么看
- [[快速入门 · Quick start|Quick-start]]：从数据到图表、分析和报告的完整流程
- [[函数一览 · Function index|Function-index]]：全部62个函数，链接到中英文说明
- [[数据与版本 · Data and versions|Data-and-versions]]：FAO数据、FishBase和海表温度的版本、更新与引用
- [[评估报告 · Report (Word, LaTeX, PDF)|Word-report]]：`fao_report()`的输出格式、章节开关和带前缀的设置
- [[扩展：FAO其他数据集 · Extensions|Extensions]]：分区渔获、贸易与就业（不纳入报告）
- [[CMSY++资源评估 · CMSY++|CMSY]]：JAGS安装、一键评估和结果
- [[常见问题 · FAQ|FAQ]]：中文显示、PowerPoint、离线使用等问题
- [[开发说明 · Development|Development]]：代码结构、文档生成、测试和发布流程

## ✨ 主要功能 · Features

- 💾 **最新数据**：一条命令检查并下载FAO新版本，比较版本之间的修订。Latest FAO releases, with revisions between releases.
- 🌊 **渔区分析**：总产量及突变点、占全球海洋捕捞产量的比例、主要物种和国家、地图。Fishing areas.
- 🐟 **物种与国家**：某物种由哪些国家捕捞、某国家捕捞什么、在哪里捕捞。Species and countries.
- 📊 **汇总分析**：类群结构、资源状态图、峰值与趋势、数据质量、多样性、沿岸国与远洋船队等。Summary analyses.
- 🔬 **文献方法**：渔获骤变、渔业崩溃、同步性与组合效应、中上层/底层比、远洋捕捞概况。Methods from the literature.
- 🌡️ **FishBase与温度**：物种特征匹配、各渔区海表温度、渔获平均温度（MTC）。FishBase traits, SST and MTC.
- 📉 **CMSY++资源评估**：主要物种的仅基于渔获量的资源评估。Catch-only stock assessment.
- 📝 **评估报告**：中文或英文，输出Word、LaTeX或PDF，每项分析都可以开关。Report in Chinese or English, as Word, LaTeX or PDF.
- 🧩 **扩展**：区域渔业组织的分区渔获、水产品贸易和渔业就业（不纳入报告）。Extensions: catch by division, trade and employment.

## 📊 数据来源 · Data sources

[FAO](https://www.fao.org/home/zh) · [FAOSTAT](https://www.fao.org/faostat/zh/#data) · [全球捕捞产量 Global Capture Production](https://www.fao.org/fishery/collection/capture/en) · [FAO渔业数据文件 data files](https://www.fao.org/fishery/static/Data/)

> 本包与FAO无关联，数据来源为FAO。This package is not affiliated with FAO; the data come from FAO.

## 📖 引用 · Citation

在R中运行 `citation("faofishingreport")`；所用FAO数据的引用格式见 `fao_data_info()$citation`。Run `citation("faofishingreport")` in R; the citation of the FAO data used is `fao_data_info()$citation`.
