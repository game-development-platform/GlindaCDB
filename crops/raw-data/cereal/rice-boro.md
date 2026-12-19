# Boro rice (*Oryza sativa*, dry-season irrigated rice of Bangladesh and eastern India)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-boro.md`
**Researched:** 2026-12-19

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Oryza sativa* L. (Poaceae), **boro rice**: rice grown in the **dry, cool winter-spring season** (about December to May) in Bangladesh, Assam and
West Bengal. In Bangladesh it is the biggest of the three rice seasons (aus, aman, boro) [1][2]. "Boro" names **a season and the cultivars grown in it**,
not a botanical group: a genetic study says plainly that cultivars grown in the boro or aus seasons "may not all be genetically aus", and that rice named
by ecotype or season is not always of similar genotype [3]. This is the `rice_boro` row, proposed from `rice-aus.md`. The parent is **`rice`** (`rice.md`).

- **Distinctiveness gate (run 2026-12-19): PASSED.** Checked against the gate's five tests:
  - *Taxonomy:* **partly different.** Same species and no clean lineage: 60 cultivars with "boro" in the name were mostly **aus-1** (34), then japonica (13),
    indica (6) and others, and more than half of Bangladesh's aus-1 cultivars carry the name [3]. Aus-1 is "the genetic type of aus suited to production
    during the boro season" [3]. Overlap with `rice_aus` is real and is why this row was proposed. Not enough alone.
  - *Range:* **different.** Bangladesh (the haor basins, the north-west), Assam's Brahmaputra and Barak valleys and West Bengal [1][4][5]. Boro is a
    named season in these places and nowhere else.
  - *Farming system:* **different.** **Irrigated** (95% of boro area in 2010-11, mostly groundwater tubewells), transplanted from a **cold-protected
    seedbed** in winter, harvested in April and May just before the pre-monsoon floods [1][6][7]. Water is the largest paid input (Finding 3). Aus and aman are
    rainfed or part-irrigated; boro is not.
  - *Harvest and product:* **different.** The harvest is a **flood race**: haor boro is lost to flash floods at maturity every few years [7]. It is also the
    **highest-yielding** Bangladeshi season, about 3.8 to 4.1 t/ha against 1.8 to 2.6 for aus and aman [2][8].
  - *Uses:* **not different.** Staple food rice. Boro supplies 55% of Bangladesh's rice [6]; no distinct end use was found.
  Four of five tests differ, and the project rule is to keep a row when in doubt.
- **A season and a farming system, not a lineage.** The row covers every rice grown in the boro season. Modern boro is mostly BRRI inbred varieties (dhan28, dhan29)
  and hybrids [6]; the traditional landrace boro of Assam's swamps is the older layer [4][5].
- **Name conflicts, none of them this crop:**
  - **Boro II** is a hybrid-rice male-sterile cytoplasm type (`rice-hybrid.md`, Finding on cytoplasm diversification), not the season. The name's link to the boro
    season was **not** established here.
  - **Bora rice** (glutinous rice of Assam, spelled *bora*) is a starch type, not a season; a genetic study of it exists (snippet) [5]. Not covered here; belongs with `rice_glutinous`.
  - **Aus** is the earlier, rain-fed season (`rice-aus.md`) and a genetic group; the two overlap but are not the same.
  - **Bao rice** appears in the sources only as a deep-water cropping pattern that follows boro in some Assam systems [5]. Not researched.
- **Cross-links:** `rice` (parent), `rice_aus` (genetic overlap), `rice_indica`, `rice_hybrid` (hybrids are a large share of modern boro), `rice_japonica` (13 of 60 "boro" cultivars),
  `rice_glutinous` and `rice_upland` and `rice_floating` (neighbouring Assam systems).
- **Newly proposed rows:** none. The haor (flash-flood-basin) boro system was considered and **not** proposed; it is a site-specific system covered under Findings 4 and 5.

## Research findings

**Finding 1 — boro is a season, and the genetics behind it are mostly aus-1.** In Bangladesh and Assam boro runs roughly December to May [3]. Among 511 cultivars
from Bangladesh, Assam and West Bengal, 60 had "boro" in the name (all but 9 from Bangladesh): **34 aus-1, 13 japonica, 6 indica, 4 admixed, 2 aus-admixed and 1 aus-2** [3]. The authors read this
as season selection splitting aus-1 from aus-2, and note the aus-1 and aus-2 labels were chosen arbitrarily [3]. For a model it means **boro cannot be a genetic row**: the crop is defined by
**when and how it is grown**. The study is a 384-marker SNP array (326 used), and the sample counts in the paper's panel list do not add up to the stated 511 (529), unexplained there [3].

**Finding 2 — boro is the biggest rice season in Bangladesh and was built by irrigation.** Boro is 61% of the cropped area in the rabi season and gives about **55% of national rice
production** (PLOS ONE, 2021) [6]. A 2010-11 yield-gap dataset gives **4.65 Mha** of boro at **3.80 t/ha**, against 2.13 for aman and 1.81 for aus [2]; BBS 2019 gave boro **4.08 t/ha** [8]. The other season
figures in `rice-aus.md` (boro area rising about 4.29% a year over 1971-2015 while aus fell about 3.4%) show it **displaced** aus as farmers moved to the higher-yielding crop [8]. About **95% of boro area (4.58 Mha)** was
irrigated in 2010-11, mostly from groundwater by shallow and deep tubewells [2]. The north-west region produces over a third of national rice from 23.5% of the land and has 40% of the irrigated area [6].

**Finding 3 — water is the single biggest input cost, and it is groundwater that is falling.** Irrigation water was **the highest input cost, 20 to 25% of production cost**, in a 420-field study in north-west
Bangladesh over 2015-17 [6]. Pump owners are paid by several systems: a fixed rate per hectare (about Tk 14,280/ha at one site), an hourly charge (Tk 110/hour for a deep tubewell), a smart-card scheme, or a **share of the crop
(25% at one site)** [6]. Water use is commonly planned as about **1,000 mm** a season, though one cited range for the crop itself is 500 to 3,000 mm (Estimates E2) [9]. Groundwater is falling by **0.01 to 0.5 m a year** where boro is
intensive, because withdrawals exceed recharge [2]. Aus is proposed in `rice-aus.md` as a less groundwater-intensive substitute. Number of irrigations and depth per irrigation: **not sourced** for this system (the 2021 paper did not report them).

**Finding 4 — cold is the other limit: cold snaps at the seedbed and at pollen formation.** Boro seedlings are raised in the coldest weeks, so seedbed cold is routine. The Department of
Agricultural Extension advice (snippet level) is to cover seedbeds with **transparent polythene** from about 10 am to evening in a cold spell and day and night if it lasts, with the sides partly open [7]. A 2022 *Bangladesh Rice Journal* trial
found a day-and-night cover with side openings gave the tallest seedlings and **cut growth duration by 2 to 3 days** [7]; another study found about **20% more seedlings** at transplanting under polythene [7]. For the crop in the haor basins,
BRRI scientists name **low temperature at the reproductive stage** and **flash flood at maturity** as the two main threats [7]. The microspore stage is particularly cold-sensitive (a 2024 study, snippet level) [7]. BRRI dhan67 showed some cold resistance but
is not recommended for cold-prone areas because its reproductive-stage tolerance is weak [7]. See `rice-japonica.md` Finding 3 for the general booting-stage cold mechanism.

**Finding 5 — in the haor basins boro is a gamble on the date of the flood.** Boro is the main food crop of the haor region and flash floods are said to affect around **80% of yield** in a bad year; in April 2017 a sudden flood submerged more
than **0.2 Mha** of mature boro [7]. Farmers treat the crop as a chance harvest, with floods hitting at maturity every few years [7]. Breeding responses are early-duration and cold-tolerant varieties (not sourced further here). The
**harvest-date trade-off** is the real decision: a longer-duration, higher-yielding variety (dhan29, 160 to 165 days) ripens later and is exposed to the flood; a shorter one (about 140 days, dhan28) escapes it at a yield cost (Finding 6).

**Finding 6 — yield and duration trade off between the main varieties.** In 420 north-west fields **BRRI dhan29 and hybrids gave 6.0 to 7.5 t/ha** and the field mean was 6.16 t/ha (2015-16) and 5.75 t/ha (2016-17) [6]. By cultivar, 2015-16: hybrid 7.39,
dhan29 6.72, dhan28 6.14, Minikit 5.09, Jirashail 5.04, Kajallata 4.87 t/ha; 2016-17: dhan29 6.81, hybrid 6.06, Minikit 5.18, dhan28 5.33 [6]. Attainable yields were 6.0 (dhan28) and 7.5 t/ha (dhan29) [6]. Duration: dhan29 and hybrids **160 to 165 days**, the others
**about 140 days** [6] (a review gives about 140 and 160 for dhan28 and dhan29) [10]. Trial results from single sites reach higher (dhan89 about 9.11 t/ha at Khulna; dhan58 6.59 t/ha at Mymensingh) but are one-site trials [10]. The traditional
varieties (Minikit, Jirashail, Kajallata) yield about 1 t/ha less [6]. The hybrid had the **widest downside**: a more than 15% chance of negative net income against about 2% for dhan29 (summary of the paper, not verified) [6].

**Finding 7 — groundwater irrigation carries arsenic into the field and the grain, and water management can reduce it.** Where groundwater is arsenic-contaminated, irrigated boro is the main route by which arsenic enters the soil: at 100 µg/L in 1,000 mm of water the
load is about **1 kg arsenic per hectare** a season (Estimates E3), and a review range is 1.36 to 5.5 kg/ha/year [9]. A field study found grain arsenic correlates with groundwater arsenic, **more strongly for boro than for aman** [9]. In a three-season study with 419 µg/L groundwater, **alternate wetting and drying** cut grain arsenic by about **38%** and straw by about 77% against continuous standing water on the same groundwater [9]. Rice arsenic is a hazard (below) and water saving is a second benefit, which links this finding to the groundwater problem in Finding 3.

**Finding 8 — in Assam boro is the swamp rice, and irrigation has spread it to dry land.** Traditional boro was grown in **swampy, flood-prone** areas on residual moisture; irrigation has since expanded it onto flood-free land [5]. It is concentrated in the central Brahmaputra, lower Brahmaputra and Barak valleys [5].
In one Nagaon and Marigaon survey, 90% of farmers in rainfed swampy areas grew boro as a **monocrop** and 10% followed it with deep-water rice [5]. A study of 24 indigenous varieties including boro types found much variation within them and none in improved varieties [5].
Assam yield, area and cultivar figures: **not sourced** here.

## Agronomic data

- **Life form / season:** Annual grass, one dry-season crop. Seedbed from about **November to January**, transplanting **late December to end of February** (80.5% between 16 Jan and 15 Feb in 2015-16; 93% mid-Jan to mid-Feb in 2016-17), harvest **April to May** [6][2]. Older FAO table: plant December to February, harvest April to May [2].
- **Harvest pattern:** Single grain harvest. Ratoon: Not sourced.
- **Days/years to first bearing:** One season, about **140 to 165 days** from sowing by variety (Finding 6) [6]. Seedling age at transplanting: **35 to 45 days** in trials (35 days in one 2021 BRRI trial, 45 days for dhan29 in a 2007 one); not sourced per variety [10].
- **Climate zones:** Subtropical monsoon plains, dry cool winter; Bangladesh, Assam, West Bengal. Elevation: lowland. Chill-hours: Not applicable; cold is a hazard, not a requirement.
- **Composition:** Not sourced for boro as a class. **Structural trait:** none specific found.
- **Edibility:** Cooked rice, as `rice.md`.
- **Pollination:** Self-pollinating as `rice.md`; cold at the microspore stage is the weak point (Finding 4) [7].
- **Photoperiod sensitivity:** Not sourced. The season is set by temperature and water, not day length, in the sources read.
- **Yield:** About **3.8 to 4.1 t/ha** national average; **5.75 to 6.16 t/ha** field mean in the north-west; 6.0 to 7.5 t/ha for the best varieties (Findings 2, 6) [2][6][8].
- **Water use:** About **1,000 mm** per season planning figure; up to 1 to 1.5 m in another source; wider range 500 to 3,000 mm quoted (Finding 3; E2) [9]. FAO-56 coefficients: Not sourced.
- **Propagation:** Seed; transplanted rice from a seedbed; hybrid F1 seed bought each season (`rice-hybrid.md`). Seed system for inbred varieties: Not sourced.
- **Labor:** Not sourced.
- **Soil:** Not sourced for boro. Irrigation water cost, groundwater arsenic and fertilizer are the sourced inputs; fertilizer is 16 to 17% of paid-out cost (summary, unverified) [6].
- **Storage (postharvest):** Not sourced. The April to May harvest meets heat and humidity (general; not sourced).
- **Establishment:** Transplanted, usually 25 × 15 cm in the one trial that gave spacing, 3 seedlings per hill in another [10]; seedbed protected with polythene (Finding 4) [7].
- **Cultivars:** **BRRI dhan28** (about 140 days, attainable 6.0 t/ha) and **BRRI dhan29** (160-165 days, 7.5 t/ha), the two most adopted; **BRRI dhan58**, **dhan89**, **dhan67** (some cold resistance, weak at reproductive stage); hybrids **Hera**, **Tej Gold**, **BRRI Hybrid dhan2**; traditional **Minikit**, **Jirashail**, **Kajallata** (Finding 6) [6][7][10]. Assam: traditional boro landraces (not named in sources read) [5].
- **Weather response:** Cold at seedbed and microspore stage; flash flood at maturity; seedbed polythene as the mitigation (Findings 4, 5) [7]. Frost as a quality event: Not applicable. Heat at flowering in April: Not sourced.
- **Water regime:** Irrigated paddy; **95%** of area irrigated; groundwater by tubewell; AWD is the water-saving alternative (Findings 3, 7) [2][9]. Standing-water depth: Not sourced.
- **Harvest stages / windows:** One window, April to May; the trade-off is **variety duration against flood risk** (Finding 5). Trade-off between organs: Not applicable.
- **Soil biology:** Not sourced.
- **Invasiveness / biosecurity:** Cultivated crop of long standing; no invasive listing found in this pass. Weedy-rice contamination as for any rice (`rice-weedy.md`). Legal restrictions on groundwater abstraction for irrigation: Not sourced.
- **Controlled environment:** Polythene-covered seedbeds act as small greenhouses (Finding 4) [7]. Full controlled-environment viability: Not sourced.

## Hazards

- **Arsenic in irrigation water, soil and grain** (Finding 7) [9]. Mitigated by alternate wetting and drying and by switching to surface water; whether any limit applies to boro grain: Not sourced.
- **Groundwater depletion:** the crop depends on a falling water table (0.01 to 0.5 m a year, Finding 3) [2]. A resource hazard; no model figure for the endpoint.
- **Cold snaps** at seedbed and booting (Finding 4) [7]. Seed rotting in the biting cold was reported in a press item (snippet) [7].
- **Flash flood at maturity** in the haor basins (Finding 5) [7].
- **Blast and other diseases:** Not sourced in this pass.
- **Weedy-rice contamination:** `rice-weedy.md`.

## Uses and processing

- **Chain:** paddy → drying, hulling and milling (as `rice.md`) → white rice. Yield fractions and spoilage deadline for April to May harvest: **not sourced** for boro; request filed.
- **Pump-water service:** irrigation water is itself sold, by hour, by area, by card or for a crop share (Finding 3) [6]. Not a crop use but an input market the downstream model may need.
- **Not otherwise detailed here:** straw, bran and parboiling uses of boro rice: Not sourced.

### Religious / ritual use

Not sourced.

## Open research questions

1. **National boro area and production by year** from the Bangladesh Bureau of Statistics (the 4.65 and 4.75 Mha and 3.80 and 4.08 t/ha figures differ by year and basis; Estimates E1). Request filed.
2. **Number and depth of irrigations** per season and the AWD saving in water, not only in arsenic (Finding 3). Request filed.
3. **Haor boro:** the BRRI review of low-temperature and flash-flood risk, read only at abstract and introduction depth, and the share of haor yield actually lost in an average year (Findings 4, 5). Identified, not yet read.
4. **Assam boro:** area, yield, named landraces and the swamp system (Finding 8). Request filed.
5. **Whether boro grain differs in arsenic or quality from aman** beyond one correlation (Finding 7).
6. **Whether the Boro II hybrid cytoplasm is named for the season or the landrace** (`rice-hybrid.md`). Not sourced.
7. **Days to maturity and seedling age by variety** from BRRI release documents (Finding 6). Request filed.
8. **Whether "Bao" deep-water rice is a separate row** (Finding 8): not proposed; decision needed only if a source shows it is a distinct crop.

## Estimates and derivations

**E1. Boro share of Bangladesh rice, about 55%, area about 4.6 to 4.8 Mha.** Inputs: 55% of production, 61% of rabi cropped area [6]; **4.65 Mha** harvested, 2010-11 [2]; **4.75 Mha** in one year per `rice-aus.md` [8]. Reasoning: the two area figures are different years and sources, within about 2% of each other; take **about 4.7 Mha** as a planning figure. Check with the yield: 4.65 Mha × 3.80 t/ha = **17.7 Mt** of paddy. This is not compared to a national total here (none was read). A BBS table would replace it.

**E2. Boro irrigation need, about 1,000 mm, range 500 to 3,000 mm.** Inputs: a planning figure of **1,000 mm** a cycle [9]; 150 to 200 mm for land preparation rising to 900 mm, and 500 to 3,000 mm for crop growth (Meharg and Rahman, 2003, as cited) [9]; 1 to 1.5 m in another source [9]. Reasoning: 1,000 mm = 10,000 m³/ha. The wide range is real: it depends on percolation and on whether the field is puddled. The 1,000 mm figure is a common planning value, not a measured mean. A measured per-season irrigation record (the 2021 paper did not report one) would replace it.

**E3. Arsenic loading from irrigation, about 1 kg/ha a season at 100 µg/L.** Inputs: water at 100 µg/L (ppb) and 1,000 mm of irrigation [9]. Arithmetic: 1,000 mm = 10,000 m³/ha = 10,000,000 L/ha; × 100 µg/L = 1×10⁹ µg = 1,000,000 mg = **1 kg**. Matches the source's estimate [9]. At 419 µg/L the same water would give about **4.2 kg/ha**, inside the review range of 1.36 to 5.5 kg/ha/year [9]. It is a load, not what stays in the soil or grain.

## Sources

Accessed 2026-12-19. Unless stated, read at **search-snippet depth**.

[1] FAO rice country information tables for Bangladesh ("General Information", fao.org y4347e): season names, aus, aman and boro planting and harvest windows.
[2] Bangladesh yield-gap and irrigation datasets (Wageningen yield-gap atlas, Bangladesh; a 2010-11 irrigation dataset in a USQ-hosted PLOS ONE paper): 4.65 Mha, 3.80 t/ha, 4.58 Mha (95%) irrigated, tubewells, groundwater decline 0.01 to 0.5 m a year, Dec to Feb planting and Apr to May harvest.
[3] Travis AJ and others (2015), "Assessing the genetic diversity of rice originating from Bangladesh, Assam and West Bengal," *Rice* 8:35 (PMC4667538), **opened** (first part verbatim, the rest through a model summary): 60 "boro" cultivars by group, aus-1 link, boro as season versus genotype, sample counts.
[4] Search results on boro in Assam and West Bengal (SSR genetic diversity of indigenous Assam boro, a springerplus indigenous varieties paper, a *J. Biosciences* paper): variation among indigenous boro types, monomorphic improved varieties.
[5] FAO document by Pathak and others on Assam rice ecosystems (fao.org x2243t07), and a RAPD study of bora (glutinous) rice of Assam: boro zones, swampy flood-prone traditional boro, 90% monocrop, 10% followed by deep-water rice, bora as a separate (glutinous) topic.
[6] Mainuddin M and others (2021), "Yield, profitability, and prospects of irrigated Boro rice cultivation in the North-West region of Bangladesh," *PLoS ONE* 16(4):e0250897 (PMC8084226), **opened** (first part verbatim, the rest through a model summary): 420 fields, yields by cultivar, duration, irrigation 20 to 25% of cost, pump pricing, transplanting dates, 61% and 55% shares; profit and fertilizer figures are from the summary part.
[7] Cold, seedbed and flood sources (search-snippet level): *Bangladesh Rice Journal* seedbed polythene trials (2022), a DAE cold-wave advisory, BAMIS bulletin, a 2024 *Sustainability* review of haor boro, a 2017 BRRI review (abstract and introduction only), a 2024 BINA study and a TBS News item on seed rotting in cold.
[8] Figures quoted in `rice-aus.md` from BBS and a 1971-2015 trend study (4.75 Mha, 4.08 t/ha, boro +4.29% a year), cited here by cross-reference.
[9] Water and arsenic sources (snippet level): FAO irrigation documents (ag105e, ap102e), Meharg and Rahman (2003) as cited, an arsenic-fate paper (Ali and others, Dhaka 2003), Huhmann and others (2019, *Environ. Sci. Technol.*), a three-season AWD arsenic study. Supplied: 1,000 mm, 500 to 3,000 mm, 1 kg per ha, 1.36 to 5.5 kg/ha/yr, boro versus aman correlation, 38% and 77% AWD reductions.
[10] Variety sources (snippet level): a review of BRRI dhan28 and dhan29 (about 140 and 160 days), multi-variety boro trials (dhan29 6.11, dhan28 5.50 t/ha), Mymensingh nitrogen trial (dhan58 6.59 t/ha), a Khulna trial (dhan89 9.11 t/ha), seedling-age trials (35 and 45 days), spacing 25 × 15 cm.
