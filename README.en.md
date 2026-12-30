# Shenzhen Housing Agent

[中文版](README.md#中文版) · [Evaluation](#evaluation) · [Architecture](#architecture)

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
