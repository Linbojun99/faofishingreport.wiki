# 扩展：FAO其他数据集 · Extensions

这些函数使用全球捕捞产量以外的FAO数据集，属于本包的扩展功能，**不纳入`fao_report()`的报告**。These functions use FAO datasets other than global capture production; they are not part of the report.

| 数据 Data | 函数 Functions | 说明 |
|---|---|---|
| 分区渔获 Catch by division（GFCM、CECAF、东南大西洋、RECOFI） | `load_fao_divisions()`；`pelagic_demersal(by = "division")`、`mean_temperature_catch(by = "division")`、`fao_area_sst(level = "division")` | 区域渔业组织按分区统计的渔获，约5 MB |
| 水产品贸易 Trade（FishStat FI_Trade） | `load_fao_trade()`、`catch_trade()`、`fao_capture_groups()` | 各国按商品的进出口，1976年起，约16 MB；只比较以捕捞为主的物种类群 |
| 渔业与养殖就业 Employment（FI_Employment） | `load_fao_employment()`、`employment_summary()`、`catch_per_fisher()` | 各国按工作领域、工作时间、性别的从业人数，1995年起 |

```r
med <- load_fao_divisions("GFCM")
pelagic_demersal(med, by = "division")
catch_trade(country_name = "Norway")
employment_summary("Norway")
catch_per_fisher("Norway")
```

数据第一次使用时下载，保存在`fao_data_dir()`。详细说明见网站文章[🚢 贸易与就业](https://linbojun99.github.io/faofishingreport/articles/zh/trade-employment.html)（[English](https://linbojun99.github.io/faofishingreport/articles/trade-employment.html)）以及[FAO数据](https://linbojun99.github.io/faofishingreport/articles/zh/data.html)中的扩展部分。

> 本包与FAO无关联，数据来源为FAO。This package is not affiliated with FAO; the data come from FAO.
