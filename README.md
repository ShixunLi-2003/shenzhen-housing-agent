# Shenzhen Housing Agent

[中文版](#中文版) · [English only](README.en.md) · [Evaluation](#evaluation) · [Architecture](#architecture)

Select a district on the map and ask what a price represents. The agent carries the location and time filters into a read-only query, checks the evidence, and explains which conclusions the data supports.

**Python · DeepSeek tool calling · BM25 · SQLite · DuckDB · Parquet**

![District map with synthetic weekly asking prices and changes](assets/market.png)

District height encodes the median asking price per square metre. Colour shows the change from the previous comparable week. The map also supports transaction counts and floor area. Both screenshots use the actual interface with synthetic dates, samples and prices.

## Following a question through the system

The second view drills into Bagualing in Futian. A local check displays the selected observation without calling a language model.

![Neighbourhood view of Futian and a local evidence check on synthetic data](assets/local-check.png)

An illustrative follow-up uses the same synthetic observation.

> **Did all 13 homes sell for ¥86,900 per square metre?**
>
> The 13 observations are valid listings. ¥86,900 per square metre is their median asking price. The available government records give transaction counts and floor area. Without transaction amounts, they cannot establish the sale price.

The deployed application can also use DeepSeek to select read-only tools. The backend checks each response against evidence retrieved in the current turn. Missing observations remain missing.

## Architecture

```mermaid
flowchart TB
    A["Weekly listings and official releases"] --> B["Parquet partitions and DuckDB aggregates"]
    C["Government documents"] --> D["Source integrity checks and SQLite review history"]
    D --> E["Chinese BM25 passage retrieval"]
    B --> F["Nine read-only tools"]
    E --> F
    G["Map filters and question"] --> H["DeepSeek tool and argument selection"]
    H --> F
    F --> I["Check quantities, sources and review status"]
    I --> J["Answer with source excerpts and coverage limits"]
```

- **Repeated listings.** Preserve weekly snapshots. For longer periods, keep each listing's last valid observation before computing the median.
- **Policy evidence.** Rank Chinese character bigrams, titles and reviewed passages. Retain a link and a verifiable span in the original document. Track extraction, review and training eligibility separately.
- **Answer checks.** Compare values, units and source identities with tool results. Rebuild an answer from available evidence or withhold unsupported claims when a check fails.
- **Forecast research.** Evaluate historical decisions with observations available at each cutoff. Insufficient history leaves the system in baseline-only mode.

## Evaluation

The first live run used 50 new questions, including 22 policy questions and 28 market or forecast-boundary questions. A separate set covered 11 existing regression cases.

| Live check | New cases | Regression |
| --- | ---: | ---: |
| Exact tool selection | 50/50 | 11/11 |
| Required parameters | 43/50 | 11/11 |
| Target evidence retrieved | 46/50 | 11/11 |
| Required quantities and units | 25/26 | 8/8 |
| Model draft passed all applicable checks | 37/50 | 9/11 |
| Delivered answer passed all applicable checks | **36/50** | **10/11** |

**Where the verifier made things worse.** The model correctly warned that a missing record could not establish zero transactions. The verifier missed the negation and replaced the answer. The grader then failed to recognise the replacement's wording. That cost one case on the new set.

**Where retrieval fell short.** The first result matched the intended document in 17 of 20 positive policy searches. Only 8 of 14 questions requiring a specific supporting quote passed. In one case, the top passage was an attachment menu. The revised ranker downweights navigation and repeated titles and gives additional weight to verified evidence spans.

Replaying the saved calls and drafts locally after fixes passed all 61 known cases. The model did not generate new answers. Those cases now belong to the regression set, and fresh held-out questions are needed to estimate generalisation. An isolated checkout also passed 181 Python tests and the map interaction checks. These measures cover software behaviour and question answering. They do not measure forecast accuracy.

## Scope and attribution

This showcase contains design notes, synthetic UI examples and aggregate results. The implementation, datasets, model traces and service endpoints remain private.

Map geometry comes from [DataV GeoAtlas](https://geo.datav.aliyun.com/areas_v3/bound/440300_full.json). The Dapeng boundary and neighbourhood reference points are based on © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Locations are approximate.

---

# 中文版

**深小房 · 深圳住房市场 AI Agent**

[返回英文版](#shenzhen-housing-agent)　·　[评测与失败分析](#评测与失败分析)　·　[系统架构](#系统架构)

在地图上选中一个片区，问「这里本周的挂牌中位价是多少，能当成成交价吗？」深小房会沿用当前地区和时间筛选，查询有效房源，再说明数字来自哪里、能支持什么结论。

**Python · DeepSeek Tool Calling · BM25 · SQLite · DuckDB · Parquet**

![深圳住房地图演示。各区域高度表示挂牌样本中位数，颜色表示相邻周变化。](assets/market.png)

地图以行政区轮廓为底面，高度表示挂牌单价中位数，红绿表示涨跌。可以切换至政府二手房成交套数或成交面积。**截图来自项目界面，日期、样本和价格均为模拟数据。**

## 从地图到一条可核对的回答

下图演示从全市进入福田区，再选中八卦岭。点击「本地核对」即可查看当前筛选的统计值，这条路径无需模型请求。

![福田区下钻视图与深小房的本地核对结果，使用模拟数据](assets/local-check.png)

同一筛选下，用户还可以在本地部署的应用中向 Agent 追问。以下对话使用图中的模拟数据。

> **问**　这 13 套房都以每平方米 86,900 元成交了吗？
>
> **答**　这里统计了 13 套有效挂牌，每平方米 86,900 元是挂牌单价的中位数。现有政府数据只提供成交套数和面积，缺少成交金额，无法据此还原成交单价。

这是说明口径的示例。实际对话由模型选择工具，后端核对该轮返回的证据。查不到记录时保留缺失状态，不用其他周期的数据代填。

## 系统架构

```mermaid
flowchart TB
    A["每周挂牌快照与官方统计"] --> B["Parquet 分区存储与 DuckDB 聚合"]
    C["政府政策原文"] --> D["原文核验与 SQLite 审核记录"]
    D --> E["中文 BM25 段落检索"]
    B --> F["九个只读工具"]
    E --> F
    G["地图筛选与用户问题"] --> H["DeepSeek 选择工具和参数"]
    H --> F
    F --> I["核对数字、来源和政策状态"]
    I --> J["答案、原文节选与覆盖说明"]
```

| 工程问题 | 实现 |
| --- | --- |
| 同一套房每周重复出现 | 保留原始快照，月、季、年聚合时按房源去重，保留期内最后一次有效报价。 |
| 政策标题相近，正文含义不同 | 结合中文双字检索、标题和审核证据排序。返回原文链接、连续节选和核验状态。 |
| 把待审材料说成已生效政策 | 区分已抽取、已审核、当前训练资格。仅审核通过及背景资料可以展示正文片段。 |
| 答案里有正确的数字，却用了错误单位 | 根据当轮工具结果比对区域、指标、单位与来源。发现冲突时重建可核对的回答或停止输出。 |
| 历史预测使用未来信息 | 按当时可用的数据版本做滚动验证。训练历史不足时只提供研究基线。 |

## 评测与失败分析

首次在线运行包含 **50 道新题**，其中 22 道政策题、28 道市场查询与预测边界题。另有 11 道回归题，单独统计。

| 在线检查项 | 新题 | 原有回归题 |
| --- | ---: | ---: |
| 工具组合正确 | 50/50 | 11/11 |
| 查询参数符合要求 | 43/50 | 11/11 |
| 取到目标证据 | 46/50 | 11/11 |
| 必答数字和单位匹配 | 25/26 | 8/8 |
| 模型原答通过全部适用检查 | 37/50 | 9/11 |
| 用户看到的最终回答通过全部适用检查 | **36/50** | **10/11** |

最值得复盘的是核验器引入的错误。模型原本说「不能说当天零成交」，核验器把否定句判成了肯定句，评分器又没识别替代答复中的缺失说明。新题的最终得分因此少了一题。

另一个问题发生在检索阶段。20 道有目标文档的政策题中，17 道首条命中了目标文件。但在要求提供指定原句的 14 题中，只有 8 题通过。一次检索选中了附件目录，标题正确，正文却没有回答问题。修复时降低了导航和重复标题的权重，并优先定位审核过的连续原句。

**修复后验证**　用已保存的工具参数和模型原答离线回放，50 道新题和 11 道原题均通过。模型没有重新作答，这批问题已用于调试，后续要用新题估计泛化能力。另有 181 项 Python 自动化测试和地图交互检查通过。上述指标仅评估问答和软件行为，不能解释为房价预测准确率。

## 展示范围与地图来源

这里公开项目设计、模拟界面和汇总评测。完整实现、原始数据、模型调用记录与在线服务均保留在私有环境中。

地图用于空间示意。行政区域素材来自 [DataV GeoAtlas](https://geo.datav.aliyun.com/areas_v3/bound/440300_full.json)，大鹏新区边界与片区地名点来自 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，遵循 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。片区点位只用于展示近似位置。
