# Story line · 中英对照 / Bilingual narrative

> 用途：展示叙述主线（对应 8 页幻灯片）｜2026-12-02
> 数值唯一来源：`numbers_frozen.md`（G2 已冻结，11/16 21:02）
> 结构：每节先英文（可直接讲），后中文（同义对照）。方括号内为页面编号。

---

## 0. 一句话主张 / Thesis

**EN** — Shenzhen does not lack charging piles; the piles are not where the people are. We measure "where" as population-weighted accessibility, not as a facility count.

**CN** — 深圳不缺桩，缺的是「桩在人住的地方」。这里的「在哪」用人均可达性衡量，而不是用设施总数衡量。

---

## 1. 问题与三个研究问题 [p1]

**EN** — Between September 2022 and February 2023 Shenzhen had 1,682 public charging stations and 24,798 piles. That number says nothing about whether residents can actually reach capacity, nor about who is left behind. We therefore ask three questions. RQ1: how is public charging accessibility distributed across the city? RQ2: where are the charging deserts, and how many residents live there? RQ3: do those answers survive a different service radius and a different threshold?

**CN** — 2022 年 9 月至 2023 年 2 月，深圳有 1,682 个公共充电站、24,798 根桩。这个总数既不能说明居民是否真的能用到容量，也不能说明谁被落下。因此我们提三个问题。RQ1：公共充电可达性在城市中如何分布？RQ2：充电荒漠在哪里、住着多少人？RQ3：换一个服务半径、换一个阈值，结论还成立吗？

---

## 2. 数据与研究区 [p2]

**EN** — We combine three sources whose geometry and units differ. The UrbanEV station table gives points in WGS-84 degrees (1,682 stations, 24,798 piles, observed 2022-09 to 2023-02). The 2020 census gives a 100 m population grid in an Albers equal-area projection in metres, with pixel values in persons per cell. The city boundary comes from an administrative GeoJSON.
The dataset documents its 275 traffic analysis zones only by centroid, area and perimeter — **no polygons**. Without boundaries, zone-level population cannot be computed, so demand units are a 1 km grid. After clipping and filtering we obtain 6,370 candidate cells, 2,127 inside the city, and 997 in the study area, holding 14.72 million residents (84.4% of the city) and 1,583 stations with 23,034 piles. A total-population check lands within 0.6% of the census, which confirms the "persons per cell" reading of the raster.

**CN** — 我们合并三份几何与单位都不同的数据。UrbanEV 站点表给出 WGS-84 经纬度的点（1,682 站、24,798 桩，观测期 2022-09 至 2023-02）。2020 年人口普查给出 Albers 等积投影、100 m 分辨率的米制栅格，像元值为「人/像元」。市界来自行政边界 GeoJSON。
数据集对其 275 个交通小区**只提供质心、面积和周长，没有多边形**。没有边界就无法计算小区级人口，因此需求单元改为 1 km 格网。裁剪与筛选后得到：候选格 6,370 个、市界内 2,127 个、研究区 997 个，容纳 1,472 万人（占市域 84.4%）、1,583 个站、23,034 根桩。人口总量校验与普查相差 0.6%，确认栅格语义为「人/像元」。

---

## 3. 方法 [p3]

**EN** — Accessibility is measured with a Gaussian two-step floating catchment area method at a primary catchment of 3 km, with 1 km and 5 km as sensitivity cases. Step one: each station's pile count is divided by the distance-weighted population inside its catchment, producing a supply-to-demand ratio. Step two: each grid cell sums the ratios of all stations inside its catchment, again with a Gaussian distance decay, giving Aᵢ — expected piles reachable per person. Supply is pile count, never station count; distance is straight-line in the projected plane, not network distance.
Two deserts are then defined separately: **no observed coverage** (population above zero and no station within 3 km) and **relatively low accessibility** (the lowest 20% of Aᵢ among populated cells). Affected population is the union of the two, de-duplicated. Equity is summarised with a population-weighted mean, the Gini coefficient, a Lorenz curve, and the bottom-20% group's level and share.

**CN** — 可达性用高斯两步移动搜索法（2SFCA）测算，主服务半径 3 km，另以 1 km 与 5 km 作敏感性。第一步：每个站的桩数除以其服务半径内按距离加权的人口，得到供需比。第二步：每个格网把其半径内所有站的供需比按高斯距离衰减求和，得到 Aᵢ，即人均可获得的桩数。供给一律用桩数而非站数；距离为投影平面直线距离，不是路网距离。
随后分别定义两类荒漠：**无观测覆盖**（人口大于零且 3 km 内无站）与**相对低可达**（有人口格中 Aᵢ 最低 20%）。受影响人口为两者并集去重。公平性用人口加权均值、基尼系数、洛伦兹曲线，以及最低 20% 群体的人均水平与份额来刻画。

---

## 4. 结果一：可达性的空间格局 [p4]

**EN** — Across the 951 populated cells the median is 1.33 piles per 1,000 residents, with the interquartile range 0.79 to 1.99. The pattern is not the one a facility map suggests. Measured from the population-weighted centroid, cells within 3 km have a median of only **0.98** piles per 1,000 residents, while the 10–15 km ring reaches **1.65**; the rank correlation between population and per-capita access is just 0.20.
So the densest part of the city is the worst served per person — not because stations are few there, but because residents are far more numerous. Facility density and per-capita accessibility are two different quantities, and only the second one speaks to equity.

**CN** — 在 951 个有人口格中，中位数为每千人 1.33 根桩，四分位区间 0.79–1.99。这个格局与设施地图给出的印象并不一致。以人口加权重心为参照，3 km 内的格每千人仅 **0.98** 根，而 10–15 km 环带达 **1.65**；人口与人均可达性的秩相关只有 0.20。
也就是说，城市最密集的地方人均服务最差——不是因为那里桩少，而是因为人更多。设施密度与人均可达性是两个不同的量，只有后者与公平性相关。

---

## 5. 结果二：荒漠与公平性 [p5]

**EN** — The two desert definitions give very different magnitudes, and that difference is the central finding. **No observed coverage** affects only 6 cells and 11,869 residents. **Relatively low accessibility** affects 190 cells and 2.10 million residents, or 14.28% of the study population. All six uncovered cells fall inside the low-access set, so the de-duplicated union is 190 cells and 2,102,601 residents.
Equity confirms the same asymmetry. The population-weighted mean is 1.565 piles per 1,000 residents and the Gini coefficient is 0.294. The bottom 20% of residents have 0.517 piles per 1,000 — 33% of the mean — and hold only **6.6%** of total accessibility. In short: the desert is not "no piles", it is "piles not where people live".

**CN** — 两类荒漠的数量级差别极大，而这个差别正是核心发现。**无观测覆盖**只涉及 6 个格、11,869 人。**相对低可达**涉及 190 个格、210 万人，占统计人口的 14.28%。6 个无覆盖格全部落在低可达集合之内，因此去重后的并集是 190 个格、2,102,601 人。
公平性指标印证了同一种不对称：人口加权均值 1.565 根/千人，基尼系数 0.294；最低 20% 的居民人均 0.517 根，仅为均值的 33%，却只占可达性总量的 **6.6%**。一句话：荒漠不是「没有桩」，而是「桩不在人住的地方」。

---

## 6. 稳健性 [p6]

**EN** — We vary the two parameters that could drive the result. Across radii, the level of inequality changes markedly — Gini 0.576 at 1 km, 0.294 at 3 km, 0.234 at 5 km — because a larger catchment smooths accessibility; the rank correlation between the 3 km and 5 km results is 0.80, and the affected-cell sets overlap with a Jaccard index of 0.56. At 1 km, 24.1% of cells have accessibility exactly zero, so the lowest-20% rule degenerates and that radius is used only as a diagnostic.
Across thresholds, the affected population grows monotonically: 95 cells (886,042 residents) at the 10th percentile, 190 cells (2,102,601) at the 20th, and 285 cells (3,441,326) at the 30th. The direction never reverses.

**CN** — 我们变动两个可能主导结论的参数。半径维度上，不平等程度变化明显——基尼在 1 km 为 0.576、3 km 为 0.294、5 km 为 0.234，因为更大的服务范围会平滑可达性；3 km 与 5 km 结果的秩相关为 0.80，受影响格集合的 Jaccard 重合度为 0.56。在 1 km 下，24.1% 的格可达性恰为零，最低 20% 规则退化，故该半径只作诊断参考。
阈值维度上，受影响人口单调增长：第 10 百分位为 95 格（886,042 人），第 20 百分位为 190 格（2,102,601 人），第 30 百分位为 285 格（3,441,326 人）。方向从未反转。

---

## 7. 政策含义与局限 [p7]

**EN** — The policy implication is directional rather than prescriptive: capacity should be judged per resident, and priority should follow cells where dense population meets low per-capita access, not where the facility map looks empty. Four limitations bound the claim. Population is from 2020 while stations were observed in 2022–2023. Distance is straight-line in a projected plane, with a 0.72% projection error, not network distance. The data cover 275 filtered zones, and the study area is approximated by centroid buffers, so nothing here extrapolates to the whole city. And Aᵢ is a static relative supply measure that excludes queuing, price and opening hours, so it supports no causal reading.

**CN** — 政策含义是方向性的，而非处方性的：容量应当按「人均」来判断，优先顺序应落在「人口密集 × 人均可达低」的格网上，而不是落在设施地图看起来空白的地方。四条局限界定了结论的边界：人口为 2020 年数据，而站点观测期为 2022–2023 年；距离为投影平面直线距离、投影误差 0.72%，不是路网距离；数据仅覆盖筛选后的 275 个小区，研究区由质心缓冲近似，不能外推到全市；Aᵢ 是静态相对供给指标，不含排队、价格与开放时间，不支持因果解读。

---

## 8. 三个问题的回答 [p8]

**EN** — RQ1: accessibility is uneven and inverted relative to intuition — 1.33 piles per 1,000 residents at the median, and the lowest values sit in the densest part of the city (0.98 within 3 km of the population centroid versus 1.65 at 10–15 km).
RQ2: the deserts are mostly relative rather than absolute — 6 cells and 11,869 residents have no station within 3 km, while 190 cells and 2.10 million residents fall in the lowest-access quintile; the union is 190 cells and 2,102,601 residents, with a Gini of 0.294 and a bottom-20% share of 6.6% of total accessibility.
RQ3: the direction is robust to radius and threshold, though the level of inequality is not — Gini runs from 0.576 to 0.234 across 1–5 km, and the affected population from 886 thousand to 3.44 million across the 10th–30th percentile.

**CN** — RQ1：可达性分布不均，且与直觉相反——中位为每千人 1.33 根桩，最低值出现在城市最密集处（距人口重心 3 km 内为 0.98，10–15 km 环带为 1.65）。
RQ2：荒漠主要是「相对」而非「绝对」——6 个格、11,869 人 3 km 内无站；190 个格、210 万人处于最低 20% 可达性；并集为 190 个格、2,102,601 人，基尼 0.294，最低 20% 群体仅占可达性总量 6.6%。
RQ3：方向对半径与阈值稳健，但不平等的程度不稳健——1–5 km 之间基尼从 0.576 到 0.234；第 10–30 百分位之间受影响人口从 88.6 万到 344 万。

---

## 9. 我们主张什么、不主张什么 / What we do and do not claim

| 主张 / We claim | 不主张 / We do not claim |
|---|---|
| 在 1 km 格网尺度上，人均可达性存在显著且系统性的空间不均 | 不主张这是全市普查结果（数据仅覆盖 275 个筛选小区） |
| 荒漠主体是「相对低可达」，而非「完全无站」 | 不主张任何因果机制（如"人多导致桩少"） |
| 结论方向对半径与阈值稳健 | 不主张 3 km 是官方服务标准或居民实际出行距离 |
| 数据与算法经过三重独立复算 | 不主张 Aᵢ 反映服务品质（不含排队、价格、开放时间） |

---

## 10. 30 秒版 / 30-second version

**EN** — Shenzhen had 1,682 public charging stations and 24,798 piles in 2022–23, but totals do not answer who can reach capacity. Because the dataset publishes traffic zones only as centroids, we build a 1 km grid: 997 cells, 14.72 million residents, 1,583 stations. A Gaussian 2SFCA at 3 km gives a median of 1.33 piles per 1,000 residents, and the pattern is inverted: the densest part of the city has the lowest per-capita access, 0.98 against 1.65 at 10–15 km. Only 6 cells have no station within 3 km, but 190 cells holding 2.10 million residents fall in the lowest-access quintile, with a Gini of 0.294 and a bottom-20% share of 6.6%. The deserts are not empty of piles; they are piles in the wrong places.

**CN** — 2022–23 年深圳有 1,682 个公共充电站、24,798 根桩，但总数回答不了「谁能用到容量」。由于数据集只公布交通小区质心，我们建立 1 km 格网：997 个格、1,472 万人、1,583 个站。3 km 高斯 2SFCA 给出每千人 1.33 根的中位水平，且格局是反的：城市最密处人均最低，0.98 对 10–15 km 的 1.65。只有 6 个格 3 km 内无站，但有 190 个格、210 万人处于最低 20%，基尼 0.294，最低 20% 仅占 6.6%。荒漠不是没有桩，而是桩在错的地方。
