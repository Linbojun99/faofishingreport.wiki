# 教程：西北太平洋（FAO 61区）从零到报告 · Tutorial: FAO area 61 from zero to a report

网站上的这篇教程用一个完整的例子讲解本包能做的所有事情：从空白的R会话开始，获取FAO数据，对西北太平洋（FAO 61区）逐步完成全部分析，**讲解每张图怎么看、说明了什么**，找到本包保存的文件，最后输出Word、LaTeX和PDF格式的评估报告。

This tutorial on the website walks through a complete assessment of the Northwest Pacific (FAO area 61), explaining **how to read every chart and what it shows**.

- 中文：[🎓 教程：西北太平洋（FAO 61区）从零到报告](https://linbojun99.github.io/faofishingreport/articles/zh/tutorial-61.html)
- English: [🎓 Tutorial: the Northwest Pacific (FAO area 61) from zero to a report](https://linbojun99.github.io/faofishingreport/articles/tutorial-61.html)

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
| 12 | Word、LaTeX、PDF报告 | `fao_report()` |
| 13 | 文件保存在哪里、如何重新读取 | |

61区的几个要点 · Highlights：渔获量在1990年代达到约2400万t的峰值；“未分类的海洋鱼类”（Marine fishes nei）是最大的条目，约四分之一的渔获只鉴定到目或更高分类阶元；中国约占近五年渔获量的58%；拟沙丁鱼经历了典型的兴衰。文中所有数字都在构建网站时由数据计算。
