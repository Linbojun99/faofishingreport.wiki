# 教程：东北太平洋（FAO 67区）从零到报告 · Tutorial: FAO area 67 from zero to a report

网站上的这篇教程用一个完整的例子讲解本包能做的所有事情：从空白的R会话开始，获取FAO数据，对东北太平洋（FAO 67区：白令海东部、阿拉斯加湾、加拿大和美国西海岸）逐步完成全部分析，**讲解每张图怎么看、说明了什么**，找到本包保存的文件，最后输出Word、LaTeX和PDF格式的评估报告（包括安装TinyTeX以生成PDF）。

This tutorial on the website walks through a complete assessment of the Northeast Pacific (FAO area 67: the eastern Bering Sea, the Gulf of Alaska and the coasts of Canada and the United States), explaining **how to read every chart and what it shows**, and ends with the report as Word, LaTeX and PDF (with TinyTeX for the PDF).

- 中文：[🎓 教程：东北太平洋（FAO 67区）从零到报告](https://linbojun99.github.io/faofishingreport/articles/zh/tutorial-67.html)
- English: [🎓 Tutorial: the Northeast Pacific (FAO area 67) from zero to a report](https://linbojun99.github.io/faofishingreport/articles/tutorial-67.html)

| 步骤 Step | 内容 | 函数 Functions |
|---|---|---|
| 1 | 准备：项目文件夹、设置 | `fao_settings()`、`fao_font()` |
| 2 | 获取数据、记录版本、保存副本 | `check_fao_update()`、`download_fao_data()`、`load_fao_data()`、`fao_data_info()` |
| 3 | 渔区总产量、阶段、占全球比例 | `fishing_area_data()` |
| 4–6 | 主要物种、主要国家、单个物种与国家 | `fishing_area_species()`、`fishing_area_country()`、`species_country()`、`country_species()`、`country_analysis()` |
| 7 | 类群结构、资源状态、趋势、突变 | `species_group_composition()`、`stock_status()`、`peak_trend()`、`regime_shift()`、`area_overview()` |
| 8 | 数据质量、多样性、船队 | `data_quality()`、`diversity_concentration()`、`country_group_summary()`、`coastal_distant()` |
| 9 | 文献方法 | `catch_shocks()`、`collapse_analysis()`、`catch_synchrony()`、`pelagic_demersal()`、`distant_water_profile()` |
| 10 | 物种特征与温度 | `fishbase_match()`、`fao_area_sst()`、`mean_temperature_catch()` |
| 11 | CMSY++资源评估 | `cmsy_setup()`、`cmsy_area()` |
| 12 | Word、LaTeX、PDF报告；安装TinyTeX | `fao_report()`、`tinytex::install_tinytex()` |
| 13 | 文件保存在哪里、如何重新读取 | |

67区的几个要点 · Highlights：渔获量在1987年达到约340万t的峰值，近四十年稳定在约290万t；狭鳕占1950年以来全部渔获的43.5%；1960–1970年代日本和苏联的远洋船队捕走了大部分渔获（远洋捕捞国的份额在1981年达到59%），1977年美国和加拿大设立200海里渔业管辖区后，渔获转到美国船队，近五年美国约占95%；约96%的渔获鉴定到种，数据质量很好。文中所有数字都在构建网站时由数据计算。

Highlights: the catch peaked at about 3.4 million t in 1987 and has stayed near 2.9 million t for four decades; the Alaska pollock gave 43.5% of all the catch since 1950; the distant-water fleets of Japan and the USSR took most of the catch in the 1960s and 1970s (distant-water countries up to 59% in 1981) until the 200-mile fishery zones of 1977, and the United States now takes about 95%; about 96% of the catch is identified to species.

> 0.5.0版的教程以西北太平洋（FAO 61区）为例；0.6.0起改为67区，旧链接会自动跳转到新教程。The 0.5.0 tutorial used area 61; its old links now open the area 67 tutorial.
