# 函数一览 · Function index

全部62个函数，按网站“函数参考”的分组排列。每个函数都有中文说明页（每一部分附英文原文对照）和英文帮助页；在R中可以用`?函数名`查看英文帮助。

All 62 functions, grouped as on the website. Each function has a Chinese page (with the English original of each part) and the English help page (`?name` in R).

## 💾 FAO数据 · FAO data

Check for, download and load FAO Global Capture Production releases.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `check_fao_update()` | [检查FAO全球捕捞产量数据的最新版本](https://linbojun99.github.io/faofishingreport/articles/zh/reference/check_fao_update.html) | [Check for the Latest FAO Global Capture Production Release](https://linbojun99.github.io/faofishingreport/reference/check_fao_update.html) |
| `download_fao_data()` | [下载FAO全球捕捞产量数据的某个版本](https://linbojun99.github.io/faofishingreport/articles/zh/reference/download_fao_data.html) | [Download an FAO Global Capture Production Release](https://linbojun99.github.io/faofishingreport/reference/download_fao_data.html) |
| `load_fao_data()` | [读取FAO全球捕捞产量数据](https://linbojun99.github.io/faofishingreport/articles/zh/reference/load_fao_data.html) | [Load FAO Global Capture Production Data](https://linbojun99.github.io/faofishingreport/reference/load_fao_data.html) |
| `fao_data_info()` | [所用FAO数据的信息](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_data_info.html) | [Information on the FAO Data Used](https://linbojun99.github.io/faofishingreport/reference/fao_data_info.html) |
| `fao_data_dir()` | [下载的FAO数据的保存目录](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_data_dir.html) | [Directory for Downloaded FAO Data](https://linbojun99.github.io/faofishingreport/reference/fao_data_dir.html) |

## 🌊 渔区分析 · Fishing areas

Total catch, main species and main countries of an FAO fishing area.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `fao_areas()` | [FAO主要渔区](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_areas.html) | [FAO Major Fishing Areas](https://linbojun99.github.io/faofishingreport/reference/fao_areas.html) |
| `fishing_area_map()` | [FAO主要渔区及其分区地图](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fishing_area_map.html) | [Map of an FAO Major Fishing Area and Its Subareas](https://linbojun99.github.io/faofishingreport/reference/fishing_area_map.html) |
| `fishing_area_data()` | [提取指定渔区的数据并绘图（可选）](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fishing_area_data.html) | [Extract Data for a Specified Fishing Area and Optionally Generate Plots](https://linbojun99.github.io/faofishingreport/reference/fishing_area_data.html) |
| `fishing_area_species()` | [渔区主要物种分析](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fishing_area_species.html) | [Fishing Area Species Analysis](https://linbojun99.github.io/faofishingreport/reference/fishing_area_species.html) |
| `fishing_area_country()` | [渔区主要国家分析](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fishing_area_country.html) | [Fishing Area Country Analysis](https://linbojun99.github.io/faofishingreport/reference/fishing_area_country.html) |

## 🐟 物种与国家 · Species and countries

Who catches a species, what a country catches, and a country's global catch.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `species_country()` | [按国家产量排名分析指定物种并绘图](https://linbojun99.github.io/faofishingreport/articles/zh/reference/species_country.html) | [Analyze and Plot Specified Species Data Ranked by Country Production](https://linbojun99.github.io/faofishingreport/reference/species_country.html) |
| `country_species()` | [分析并绘制某个国家在渔区内的主要捕捞物种](https://linbojun99.github.io/faofishingreport/articles/zh/reference/country_species.html) | [Analyze and Plot the Main Species Caught by a Country in a Fishing Area](https://linbojun99.github.io/faofishingreport/reference/country_species.html) |
| `country_analysis()` | [分析并绘制某个国家的全球渔获量](https://linbojun99.github.io/faofishingreport/articles/zh/reference/country_analysis.html) | [Analyze and Plot the Global Catch of a Country](https://linbojun99.github.io/faofishingreport/reference/country_analysis.html) |

## 📊 汇总分析 · Summary analyses

Composition, stock status, trends, data quality, diversity and fleets.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `species_group_composition()` | [按物种类群的渔获量组成](https://linbojun99.github.io/faofishingreport/articles/zh/reference/species_group_composition.html) | [Catch Composition by Species Group](https://linbojun99.github.io/faofishingreport/reference/species_group_composition.html) |
| `stock_status()` | [资源状态图](https://linbojun99.github.io/faofishingreport/articles/zh/reference/stock_status.html) | [Stock Status Plots](https://linbojun99.github.io/faofishingreport/reference/stock_status.html) |
| `peak_trend()` | [峰值渔获量与近期趋势](https://linbojun99.github.io/faofishingreport/articles/zh/reference/peak_trend.html) | [Peak Catch and Recent Trend](https://linbojun99.github.io/faofishingreport/reference/peak_trend.html) |
| `area_overview()` | [全部FAO海洋渔区概览](https://linbojun99.github.io/faofishingreport/articles/zh/reference/area_overview.html) | [Overview of All FAO Marine Fishing Areas](https://linbojun99.github.io/faofishingreport/reference/area_overview.html) |
| `data_quality()` | [捕捞产量统计的数据质量](https://linbojun99.github.io/faofishingreport/articles/zh/reference/data_quality.html) | [Data Quality of the Catch Statistics](https://linbojun99.github.io/faofishingreport/reference/data_quality.html) |
| `diversity_concentration()` | [渔获量的多样性与集中度](https://linbojun99.github.io/faofishingreport/articles/zh/reference/diversity_concentration.html) | [Diversity and Concentration of the Catch](https://linbojun99.github.io/faofishingreport/reference/diversity_concentration.html) |
| `country_group_summary()` | [按国家分组的渔获量](https://linbojun99.github.io/faofishingreport/articles/zh/reference/country_group_summary.html) | [Catch by Country Group](https://linbojun99.github.io/faofishingreport/reference/country_group_summary.html) |
| `regime_shift()` | [主要物种渔获量的同步突变点](https://linbojun99.github.io/faofishingreport/articles/zh/reference/regime_shift.html) | [Synchronous Breakpoints in the Catch of the Main Species](https://linbojun99.github.io/faofishingreport/reference/regime_shift.html) |
| `coastal_distant()` | [沿岸国与远洋捕捞国的渔获量](https://linbojun99.github.io/faofishingreport/articles/zh/reference/coastal_distant.html) | [Catch by Coastal Countries and Distant-Water Fleets](https://linbojun99.github.io/faofishingreport/reference/coastal_distant.html) |

## 🔬 文献方法分析 · Literature-based analyses

Analyses that follow published methods, each citing its sources.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `catch_shocks()` | [渔获骤变](https://linbojun99.github.io/faofishingreport/articles/zh/reference/catch_shocks.html) | [Catch Shocks](https://linbojun99.github.io/faofishingreport/reference/catch_shocks.html) |
| `collapse_analysis()` | [渔业崩溃](https://linbojun99.github.io/faofishingreport/articles/zh/reference/collapse_analysis.html) | [Fishery Collapses](https://linbojun99.github.io/faofishingreport/reference/collapse_analysis.html) |
| `catch_synchrony()` | [渔获量的同步性与稳定性](https://linbojun99.github.io/faofishingreport/articles/zh/reference/catch_synchrony.html) | [Synchrony and Stability of the Catch](https://linbojun99.github.io/faofishingreport/reference/catch_synchrony.html) |
| `distant_water_profile()` | [一个国家的远洋捕捞概况](https://linbojun99.github.io/faofishingreport/articles/zh/reference/distant_water_profile.html) | [Distant-Water Profile of a Country](https://linbojun99.github.io/faofishingreport/reference/distant_water_profile.html) |
| `compare_releases()` | [比较两个FAO数据版本](https://linbojun99.github.io/faofishingreport/articles/zh/reference/compare_releases.html) | [Compare Two FAO Data Releases](https://linbojun99.github.io/faofishingreport/reference/compare_releases.html) |
| `pelagic_demersal()` | [中上层/底层渔获比](https://linbojun99.github.io/faofishingreport/articles/zh/reference/pelagic_demersal.html) | [Pelagic/Demersal Catch Ratio](https://linbojun99.github.io/faofishingreport/reference/pelagic_demersal.html) |
| `fao_pd_groups()` | [中上层与底层物种类群](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_pd_groups.html) | [Pelagic and Demersal Species Groups](https://linbojun99.github.io/faofishingreport/reference/fao_pd_groups.html) |

## 🌡️ FishBase与温度 · FishBase and temperature

Species traits from FishBase and SeaLifeBase, sea surface temperature, and the mean temperature of the catch.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `check_fishbase_update()` | [检查FishBase和SeaLifeBase的最新版本](https://linbojun99.github.io/faofishingreport/articles/zh/reference/check_fishbase_update.html) | [Check for the Latest FishBase and SeaLifeBase Releases](https://linbojun99.github.io/faofishingreport/reference/check_fishbase_update.html) |
| `download_fishbase_data()` | [下载FishBase和SeaLifeBase数据表](https://linbojun99.github.io/faofishingreport/articles/zh/reference/download_fishbase_data.html) | [Download FishBase and SeaLifeBase Data](https://linbojun99.github.io/faofishingreport/reference/download_fishbase_data.html) |
| `fishbase_table()` | [读取FishBase或SeaLifeBase数据表](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fishbase_table.html) | [Read a FishBase or SeaLifeBase Table](https://linbojun99.github.io/faofishingreport/reference/fishbase_table.html) |
| `fishbase_match()` | [将FAO物种条目与FishBase、SeaLifeBase匹配](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fishbase_match.html) | [Match FAO Species Items to FishBase and SeaLifeBase](https://linbojun99.github.io/faofishingreport/reference/fishbase_match.html) |
| `fishbase_sources()` | [FishBase数据的来源、许可协议和匹配规则](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fishbase_sources.html) | [Sources, Licences and Matching Rules of the FishBase Data](https://linbojun99.github.io/faofishingreport/reference/fishbase_sources.html) |
| `fao_sst_products()` | [海表温度数据产品](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_sst_products.html) | [Sea Surface Temperature Products](https://linbojun99.github.io/faofishingreport/reference/fao_sst_products.html) |
| `download_sst_data()` | [下载海表温度数据产品](https://linbojun99.github.io/faofishingreport/articles/zh/reference/download_sst_data.html) | [Download a Sea Surface Temperature Product](https://linbojun99.github.io/faofishingreport/reference/download_sst_data.html) |
| `fao_area_sst()` | [FAO主要渔区的海表温度](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_area_sst.html) | [Sea Surface Temperature of the FAO Major Fishing Areas](https://linbojun99.github.io/faofishingreport/reference/fao_area_sst.html) |
| `mean_temperature_catch()` | [渔获平均温度](https://linbojun99.github.io/faofishingreport/articles/zh/reference/mean_temperature_catch.html) | [Mean Temperature of the Catch](https://linbojun99.github.io/faofishingreport/reference/mean_temperature_catch.html) |

## 📉 CMSY++资源评估 · CMSY++ stock assessment

Catch-only stock assessment with the bundled CMSY++ code, FishBase priors and JAGS set up for the operating system.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `cmsy_area()` | [一次完成某个渔区主要物种的CMSY++评估](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_area.html) | [Run CMSY++ for the Main Species of a Fishing Area](https://linbojun99.github.io/faofishingreport/reference/cmsy_area.html) |
| `cmsy_system()` | [检查本机的CMSY++运行环境并选择相应设置](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_system.html) | [Check the Computer for CMSY++ and Choose the Settings for It](https://linbojun99.github.io/faofishingreport/reference/cmsy_system.html) |
| `cmsy_setup()` | [安装JAGS和CMSY++所需的R包](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_setup.html) | [Install JAGS and the R Packages Needed by CMSY++](https://linbojun99.github.io/faofishingreport/reference/cmsy_setup.html) |
| `cmsy_jags_versions()` | [各R版本对应的JAGS和rjags版本](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_jags_versions.html) | [Which JAGS Version Goes with Which R Version](https://linbojun99.github.io/faofishingreport/reference/cmsy_jags_versions.html) |
| `cmsy_download_jags()` | [下载适合本机的JAGS安装程序](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_download_jags.html) | [Download the JAGS Installer that Matches This Computer](https://linbojun99.github.io/faofishingreport/reference/cmsy_download_jags.html) |
| `cmsy_install_jags()` | [下载并打开JAGS安装程序](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_install_jags.html) | [Download and Open the JAGS Installer](https://linbojun99.github.io/faofishingreport/reference/cmsy_install_jags.html) |
| `cmsy_sources()` | [CMSY++及其所需软件的来源](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_sources.html) | [Sources of CMSY++ and the Software It Needs](https://linbojun99.github.io/faofishingreport/reference/cmsy_sources.html) |
| `cmsy_priors()` | [来自FishBase和SeaLifeBase的CMSY++先验](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_priors.html) | [FishBase and SeaLifeBase Priors for CMSY++](https://linbojun99.github.io/faofishingreport/reference/cmsy_priors.html) |
| `cmsy_input()` | [将FAO渔获数据转换为CMSY++输入文件](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_input.html) | [Prepare FAO Catch Data for CMSY++](https://linbojun99.github.io/faofishingreport/reference/cmsy_input.html) |
| `cmsy_defaults()` | [CMSY++设置及其默认值](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_defaults.html) | [Settings of CMSY++ and Their Defaults](https://linbojun99.github.io/faofishingreport/reference/cmsy_defaults.html) |
| `cmsy_run()` | [用FAO渔获数据运行CMSY++](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_run.html) | [Run CMSY++ on FAO Catch Data](https://linbojun99.github.io/faofishingreport/reference/cmsy_run.html) |
| `cmsy_plot()` | [CMSY++结果图表](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_plot.html) | [Charts of CMSY++ Results](https://linbojun99.github.io/faofishingreport/reference/cmsy_plot.html) |
| `cmsy_mcmc()` | [CMSY++运行的MCMC设置与收敛诊断](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_mcmc.html) | [MCMC Settings and Convergence of CMSY++ Runs](https://linbojun99.github.io/faofishingreport/reference/cmsy_mcmc.html) |
| `cmsy_forecast()` | [不同捕捞情景下的CMSY++预测](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_forecast.html) | [Project CMSY++ Results under Fishing Scenarios](https://linbojun99.github.io/faofishingreport/reference/cmsy_forecast.html) |
| `cmsy_compare()` | [比较多次CMSY++运行结果，或与其他评估比较](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_compare.html) | [Compare CMSY++ Runs, or CMSY++ with Other Assessments](https://linbojun99.github.io/faofishingreport/reference/cmsy_compare.html) |
| `cmsy_tables()` | [报告用的CMSY++先验参数表和结果表](https://linbojun99.github.io/faofishingreport/articles/zh/reference/cmsy_tables.html) | [Tables of CMSY++ Priors and Results for Reports](https://linbojun99.github.io/faofishingreport/reference/cmsy_tables.html) |

## 📝 报告 · Reports

A Word report of a fishing area, in Chinese or English, written from the results.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `fao_report()` | [FAO渔区评估报告](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_report.html) | [Assessment Report of an FAO Fishing Area](https://linbojun99.github.io/faofishingreport/reference/fao_report.html) |

## 🧩 Extensions: other FAO datasets · Extensions: other FAO datasets

>

| 函数 Function | 中文说明 | English |
|---|---|---|
| `load_fao_divisions()` | [按分区的渔获量：区域渔业组织的FAO数据](https://linbojun99.github.io/faofishingreport/articles/zh/reference/load_fao_divisions.html) | [Catch by Division: FAO Data of the Regional Fishery Bodies](https://linbojun99.github.io/faofishingreport/reference/load_fao_divisions.html) |
| `load_fao_trade()` | [水产品贸易：FAO数据](https://linbojun99.github.io/faofishingreport/articles/zh/reference/load_fao_trade.html) | [Trade of Aquatic Products: FAO Data](https://linbojun99.github.io/faofishingreport/reference/load_fao_trade.html) |
| `catch_trade()` | [以捕捞为主的物种类群的渔获量与贸易](https://linbojun99.github.io/faofishingreport/articles/zh/reference/catch_trade.html) | [Catch and Trade of the Species Groups Mostly Caught](https://linbojun99.github.io/faofishingreport/reference/catch_trade.html) |
| `fao_capture_groups()` | [以捕捞为主（而非养殖）的物种类群](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_capture_groups.html) | [Species Groups Mostly Caught, Not Farmed](https://linbojun99.github.io/faofishingreport/reference/fao_capture_groups.html) |
| `load_fao_employment()` | [渔业与水产养殖就业：FAO数据](https://linbojun99.github.io/faofishingreport/articles/zh/reference/load_fao_employment.html) | [Employment in Fisheries and Aquaculture: FAO Data](https://linbojun99.github.io/faofishingreport/reference/load_fao_employment.html) |
| `employment_summary()` | [渔业与水产养殖逐年就业情况](https://linbojun99.github.io/faofishingreport/articles/zh/reference/employment_summary.html) | [Employment in Fisheries and Aquaculture by Year](https://linbojun99.github.io/faofishingreport/reference/employment_summary.html) |
| `catch_per_fisher()` | [人均渔获](https://linbojun99.github.io/faofishingreport/articles/zh/reference/catch_per_fisher.html) | [Catch per Fisher](https://linbojun99.github.io/faofishingreport/reference/catch_per_fisher.html) |

## 🎨 设置与语言 · Settings and language

Chart style, map projection, colours, fonts and Chinese names.

| 函数 Function | 中文说明 | English |
|---|---|---|
| `fao_settings()` | [图表、地图和输出的设置](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_settings.html) | [Settings for Charts, Maps and Output](https://linbojun99.github.io/faofishingreport/reference/fao_settings.html) |
| `fao_font()` | [图表文字的字体](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_font.html) | [Font Used for Chart Text](https://linbojun99.github.io/faofishingreport/reference/fao_font.html) |
| `fao_translate()` | [翻译FAO的国家、物种或渔区名称](https://linbojun99.github.io/faofishingreport/articles/zh/reference/fao_translate.html) | [Translate FAO Country, Species or Fishing Area Names](https://linbojun99.github.io/faofishingreport/reference/fao_translate.html) |
