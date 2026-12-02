# A 部分问答 · 中英对照（10 问）

> 2026-12-02 展示日版｜责任人：A（YANG Linyu）
> 数值唯一来源：`numbers_frozen.md`（G2 已冻结）
> **用法**：上台前 10 分钟只看「一页急救卡」；被提问时先找到题号，读英文段，中文段是同一句的意思。

---

## 一页急救卡（上台前 10 分钟只背这个）

| 数字 | 含义 | Meaning |
|---|---|---|
| **997 / 951** | 研究区格网数 / 其中有人口的 | study cells / populated |
| **14.72 M（84.4%）** | 研究区人口 | residents in study area |
| **1,583 / 23,034** | 区内站点 / 桩数 | stations / charging piles |
| **6 cells · 11,869** | 3 km 内无站的格与人 | no station within 3 km |
| **190 cells · 2,102,601（14.28%）** | 相对低可达 | lowest-access quintile |
| **Gini 0.294** | 人口加权基尼（3 km） | population-weighted Gini |
| **0.52 vs 1.57（33%）** | 最低 20% 群体 vs 全体均值 | bottom-20% vs overall mean |
| **6.6%** | 最低 20% 人口占可达性总份额 | their share of total accessibility |

**三句话必须能脱口而出 / Three sentences you must be able to say:**

1. 荒漠的主体不是「没桩」，而是「桩不在人住的地方」——完全无覆盖只有 6 格、1.2 万人；相对低可达有 190 格、210 万人。
   *The deserts are not places without stations; they are places where stations are not where people live. Only 6 cells (11.9k residents) have no station within 3 km, while 190 cells (2.10 million) are in the lowest-access quintile.*

2. 我们先把站点投影到人口栅格的坐标系，再用 1 km 格网做共同索引；每格人口是 10×10 个 100 m 像元求和，每格桩数是落格站点之和。
   *We reproject stations into the raster CRS and join both on a 1 km grid: each cell sums 10×10 population pixels, and its supply is the sum of piles of the stations falling inside.*

3. 半径从 3 km 改到 1 或 5 km，不平等程度会变（Gini 0.58 / 0.29 / 0.23），但「最低 20% 明显低于平均」这个方向不变。
   *Changing the catchment from 3 km to 1 or 5 km changes the level of inequality (Gini 0.58 / 0.29 / 0.23) but not its direction.*

---

## Q1 分析单元：为什么不用 TAZ？

**EN** — Why do you use a 1 km grid instead of the 275 traffic analysis zones?

> Because the dataset gives only TAZ **centroids, areas and perimeters — no polygons**. Without boundaries we cannot aggregate the 100 m census grid into zones, so TAZ-level population and accessibility are simply not computable. A 1 km grid needs no administrative boundary and aligns exactly with the 100 m pixels.

**CN** — 因为数据集只提供小区的质心、面积和周长，**没有多边形**。没有边界就无法把 100 m 人口栅格聚合到小区，TAZ 级人口与可达性都无法计算。1 km 格网不依赖任何行政边界，且与 100 m 像元严格对齐。

**Numbers**: 275 zones（1 with missing centroid）｜997 cells
**Follow-up**：*Does the grid hide administrative differences?* — Yes; the study area is a centroid-buffer approximation, declared as a limitation.
**Red line**：不要说“TAZ 数据质量差” / Do **not** say “the TAZ data was of poor quality”; say **the polygons are not distributed**.

---

## Q2 997 个格网怎么来？1.4 km 依据？

**EN** — Where do the 997 cells come from, and why 1.4 km?

> Three nested extents: 6,370 candidate cells inside the clipped window, 2,127 inside the city boundary, and 997 in the study area. The 1.4 km radius is calibrated, not chosen: the 274 valid TAZs sum to 982.5 km², and the radius is set so that the union of buffers contains that many 1 km cells. The final study area is 997 km², 1.5% above the target.

**CN** — 三个层层收缩的范围：裁剪窗口内 6,370 个候选格、市界内 2,127 个、研究区 997 个。1.4 km 是标定出来的：274 个有效小区面积合计 982.5 km²，取使缓冲区并集覆盖同样多格网的半径。最终 997 km²，与目标差 1.5%。

**Numbers**: 6,370 → 2,127 → 997｜982.5 km²｜+48 cells by hole filling
**Follow-up**：*Why 2,127 for computation but 997 for statistics?* — Because a station's catchment crosses the study boundary; using only 997 cells as the denominator inflates station-level supply ratios. Statistics are limited to 997 because there is no reliable station observation outside.
**Red line**：计算用 2,127、统计用 997，不能混用 / Compute on 2,127, report on 997.

---

## Q3 两份数据怎么对上？坐标系与单位？

**EN** — How are stations and population aligned, and what are their coordinate systems and units?

> Stations are points in **WGS-84 degrees**; population is a 100 m raster in an **Albers equal-area projection in metres**, whose pixel value means *persons per cell*. We reproject stations into the raster CRS with pyproj, clip the national raster to Shenzhen (980 × 655 pixels), and join both on a 1 km grid. Each cell therefore sums exactly 10 × 10 pixels — no resampling and no area weighting.

**CN** — 站点是 **WGS-84 经纬度（度）** 的点；人口是 **Albers 等积投影（米）** 的 100 m 栅格，像元值是“人/像元”。我们用 pyproj 把站点投影到栅格坐标系，把全国栅格裁到深圳（980×655 像素），再在 1 km 格网上连接。因此每格恰好求和 10×10 个像元——**没有重采样，也不需要面积权重**。

**Numbers**: 投影误差 **0.72%**（1,295.27 m vs 1,304.72 m）｜市域人口求和 17,446,224 vs 官方 1,756 万（**0.6%**）
**Follow-up**：*Is the population a density?* — No; a density would require multiplying by area and would differ by four orders of magnitude. Confirmed by the 0.6% total check.
**Red line**：不能说“重采样” / Do **not** say “resampled”.

---

## Q4 2SFCA 是什么？为什么不用桩数÷人口？

**EN** — What is 2SFCA, and why not simply piles divided by population?

> 2SFCA is the two-step floating catchment area method. Step one, from the supply side: each station's piles are divided by the population within 3 km, weighted by distance, giving a supply-to-demand ratio. Step two, from the demand side: each cell sums the ratios of all stations within 3 km, again distance-weighted. That yields Aᵢ, expected piles per person.
> A simple ratio fails twice: it ignores stations in neighbouring cells — people do not only use the station in their own cell — and it ignores competition, since one station may serve tens of thousands of residents.

**CN** — 两步移动搜索法。第一步从供给出发：每个站的桩数除以它 3 km 内按距离加权的人口，得到供需比。第二步从需求出发：每个格把 3 km 内所有站的供需比按距离加权求和，得到 Aᵢ，即人均可获得的桩数。
简单的“桩数÷人口”有两个问题：忽略邻格的站（人不会只用本格的站），也忽略竞争（一个站可能被数万人共享）。

**Numbers**: 截断高斯核（g(0)=1、g(d₀)=0）｜主半径 3 km
**Follow-up**：*Why subtract exp(−0.5) in the kernel?* — So that the weight reaches zero smoothly at d₀ instead of jumping from 0.6 to 0.
**Red line**：Aᵢ 是相对供给密度，不含排队、价格、开放时间 / It is **not** a service-quality measure.

---

## Q5 为什么 3 km？换半径结论会变吗？

**EN** — Why 3 km, and does the conclusion survive a different radius?

> 3 km is a research setting, not an official Shenzhen standard: the 2SFCA literature commonly uses 2–5 km at city scale, and 3 km is roughly a sub-district in Shenzhen. We therefore also ran 1 km and 5 km as sensitivity cases. The level of inequality changes — Gini 0.576 at 1 km, 0.294 at 3 km, 0.234 at 5 km — because a larger catchment smooths accessibility. But the direction does not: the bottom quintile is clearly below the mean at every radius.

**CN** — 3 km 是研究设定，不是深圳的官方标准：城市尺度 2SFCA 常用 2–5 km，3 km 约等于深圳一个街道尺度。因此另跑 1 km 与 5 km 做敏感性。不平等程度会变（Gini 0.576 / 0.294 / 0.234，半径越大越平缓），但方向不变：每个半径下最低 20% 都明显低于平均。

**Numbers**: Spearman 0.552（1 km）/ 0.799（5 km）｜jaccard 0.301 / 0.557
**Follow-up**：*Why not use 1 km?* — At 1 km, 24.1% of cells have Aᵢ exactly zero, so the lowest-20% threshold collapses to zero and the classification degenerates.
**Red line**：不能说这是市民实际出行半径 / It is **not** an empirical travel distance.

---

## Q6 「核心区人均最低」怎么得出的？

**EN** — How did you define the core, and how did you reach that finding?

> The core is the **population-weighted centroid**, not the area with most stations — otherwise the test would define its own answer. We then grouped cells by distance to that point. Cells within 0–3 km have a median of 0.98 piles per 1,000 residents, while the 10–15 km ring reaches 1.65; the rank correlation between population and per-capita access is only 0.20. So the densest part of the city is the worst served per person — not because stations are few, but because people are more numerous.

**CN** — 核心是**人口加权重心**，不是站点最多的地方——否则等于用答案定义问题。再按到该点的距离分环。0–3 km 环带每千人桩数中位 0.98，10–15 km 环带达 1.65；人口与人均可达性的秩相关仅 0.20。城市最密的地方人均反而最差——不是桩少，是人多。

**Numbers**: 0–3 km：28 格 / 86.2 万人 / **0.98**｜10–15 km：204 格 / 375.6 万人 / **1.65**
**Follow-up**：*Cells with the largest population show higher per-capita access — contradiction?* — No: the rings measure distance to the centroid, the quintiles measure a cell's own density. Use the ring result in the talk and the quintile only as a caveat.
**Red line**：不是因果，只是空间关联 / Association, not causation.

---

## Q7 Gini 与 P10 分别是什么？为什么不能只看 Gini？

**EN** — What do Gini and P10 mean, and why report both?

> Gini measures how unequally accessibility is distributed across people: 0 is perfect equality, 1 total inequality; ours is 0.294 at 3 km. P10 is the accessibility of the worst-off 10% of residents, obtained by sorting people by accessibility and cumulating population to 10% — 0.554 piles per 1,000.
> Gini alone is not enough, because **if everybody is equally badly served, Gini is also low and looks “fair”**. So we always report the weighted mean (1.565), P10, the bottom-20% mean (0.517, i.e. 33% of the mean), and the fact that those 20% of residents hold only **6.6%** of total accessibility.

**CN** — Gini 衡量可达性在人与人之间的分布不均：0 完全均等、1 完全不均，本项目 3 km 下为 0.294。P10 是最差 10% 人口的可达性水平——按可达性排序、累计人口到 10% 处的取值，为 0.554 桩/千人。
只看 Gini 不够，因为**如果所有人都一样差，Gini 也会很低，看起来“很公平”**。所以我们同时报加权均值 1.565、P10、最低 20% 群体均值 0.517（为均值 33%），以及这 20% 人口只占可达性总量 **6.6%**。

**Numbers**: Gini 0.294（1 km 0.576、5 km 0.234）｜均值 1.565｜P10 0.554｜bottom-20% 0.517（33%）｜占总量 6.6%
**Follow-up**：*How is Gini computed?* — Population-weighted: ΣΣwᵢwⱼ|aᵢ−aⱼ| ÷ (2·ā_w·(Σw)²), implemented in O(n) via sorting and prefix sums.
**Red line**：不能说“Gini 越低越公平” / A low Gini can hide universal deprivation.

---

## Q8 无覆盖只有 6 格，问题严重吗？

**EN** — Only 6 cells have no station within 3 km. Does that mean the problem is small?

> On the contrary — that distinction is the core of the study. “No observed coverage” affects 6 cells and 11,869 residents. But “relatively low accessibility” — the lowest quintile — affects 190 cells and 2.10 million residents, 14.28% of the study population. All six uncovered cells fall inside that quintile, so the union is still 190 cells. Counting only fully uncovered areas would understate the problem by two orders of magnitude.

**CN** — 恰恰相反，这个区分正是本研究的核心。“无观测覆盖”只影响 6 个格、1.19 万人；但“相对低可达”（最低 20%）影响 190 个格、210 万人，占统计人口的 14.28%。6 个无覆盖格全部落在这 190 格之内，所以并集仍是 190 格。只统计“完全无站”会把问题低估两个数量级。

**Numbers**: 6 / 11,869｜190 / 2,102,601（14.28%）｜overlap 6 → union 190
**Follow-up**：*How were the 190 selected?* — Among 951 populated cells, those strictly below the 20th percentile of Aᵢ (threshold 0.6885 piles per 1,000).
**Red line**：绝不说“大量荒漠”而不给定义 / Never say “large deserts” without the definition.

---

## Q9 你怎么证明结果可信？

**EN** — How do you show the results are trustworthy?

> Three layers. First, data checks: the raster sums to 17.45 million, within 0.6% of the official census; all 1,682 stations fall inside the city boundary with no zero coordinates, which rules out a GCJ-02 shift. Second, an algorithmic identity: the population-weighted recovery ratio equals 1.0000 exactly, so any implementation bug would show up immediately. Third, three independent recomputations — B's own script, my re-implementation from the exported tables without reading B's code (21 of 21 items identical, Gini agreeing to 1e-16), and C re-running B's code on my hand-off package.

**CN** — 三层。第一层数据校验：栅格人口求和 1,745 万，与官方普查差 0.6%；1,682 个站全部落在市界内、无零坐标，可排除 GCJ-02 偏移。第二层算法恒等：人口加权回收比恰为 1.0000，实现若有 bug 会立刻暴露。第三层三次独立复算：B 自己的脚本；我不读 B 的代码、用导出的表重新实现（21 项逐项相等、Gini 差 1e-16）；C 用 B 的代码在我的交接包上独立重跑。

**Numbers**: 0.6%｜recovery 1.0000｜21/21｜Gini Δ 1e-16
**Follow-up**：*Why does your bottom-20% differ from B's by 0.1%?* — Different definitions: whole cells (20.03% of population) versus splitting the last cell to reach exactly 20%. B's is stricter; the report adopts it.
**Red line**：这些是内部一致性检验，不是外部精度验证 / Internal consistency, not external accuracy validation.

---

## Q10 最大的局限是什么？

**EN** — What is the main limitation?

> Four. First, temporal mismatch: population is from the 2020 census while stations were observed in 2022–2023. Second, distance is straight-line in a projected plane, not network distance, so we never phrase it as driving time. Third, the data cover only 275 filtered zones, and the study area is approximated by centroid buffers, so results cannot be extrapolated to the whole city. Fourth, Aᵢ is a static relative supply measure that excludes queuing, price and opening hours, and supports no causal claim.

**CN** — 四条。第一，时间错位：人口是 2020 年普查，站点观测期是 2022–2023。第二，距离是投影平面直线距离而非路网距离，所以绝不表述为驾车时间。第三，数据只覆盖筛选后的 275 个小区，研究区由质心缓冲近似，不能外推到全市。第四，Aᵢ 是静态相对供给指标，不含排队、价格与开放时间，也不支持因果推断。

**Numbers**: 2020 vs 2022–2023｜0.72% projection error｜275 zones
**Follow-up**：*If you could fix one thing?* — Replace straight-line with network distance; it changes absolute Aᵢ and may reorder some peripheral cells.
**Red line**：不要说“数据所限”了事 / Each limitation must say which conclusion it affects and in which direction.

---

## 三条禁语（中英）

| 不要说 / Don't say | 改成 / Say instead |
|---|---|
| “深圳有大量充电荒漠” | “无覆盖 6 格；相对低可达 190 格、210 万人” |
| “3 km 是市民的出行半径” | “3 km 是研究设定，依据是文献常用区间，并做了 1/5 km 敏感性” |
| “可达性高说明服务好” | “可达性衡量的是人均可获得的桩数，不含排队、价格与开放时间” |

## 听不清或不会答时（中英）

**EN** — *Could you repeat the question, please?* / *Let me restate it to be sure: you are asking whether …*
**CN** — 先复述确认（“您问的是……对吗？”），争取 3–5 秒思考时间。

**确实没做时 / If we did not do it:**
> We did not do that, because the scope was frozen to M1–M5 on 6 November. If we extended it, the next step would be X, which would affect Y and require roughly Z.
> 这一点我们没做，因为 11/06 就把范围冻结为 M1–M5。若要补，下一步是 X，会影响 Y，代价约 Z。

**绝不要临场编数字 / Never improvise a number**：所有数字必须能在 `numbers_frozen.md` 找到。
