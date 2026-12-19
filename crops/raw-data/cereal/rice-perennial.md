# Perennial rice (*Oryza sativa* × *O. longistaminata*, several grain harvests from one planting)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-perennial.md`
**Researched:** 2026-12-19

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

Perennial rice (PR) is **irrigated Asian rice with a minority of genome from the wild African perennial *Oryza longistaminata*** (Poaceae), bred so that the stubble regrows from the crown and short rhizomes for many grain harvests from one planting. The released cultivars are **PR23** (released in China in 2018), **PR25** (released as Yunda25, 2020), **PR107** (released as Yunda107 in China, 2020, and as NARORICE-1 in Uganda, 2021), and the lines PR24 and PR101 [1]. This is the `rice_perennial` row. Shared rice biology is in `rice.md`; the one-regrowth system is in `rice-ratoon.md`. **This doc adds the pedigree, the stand-life curve, the cold limit on regrowth, the economics per regrowth cycle, the soil effects and the regrowth-stage hazards.**

- **Distinctiveness gate (run 2026-12-19): PASSED.** The row was `PROPOSED` in `rice-ratoon.md`. Tests:
  - *Taxonomy:* **different.** A wild-relative introgression: PR23 is 16.16% *O. longistaminata* by sequencing, from a 1996 embryo-rescue cross with the Thai indica RD23 [1]. The interspecific cross is hard (an F1 with partial pollen fertility; 7,200 F2 plants screened to find one usable plant) [1]. It is one species group, not a separate species.
  - *Farming system:* **different.** One planting is harvested for 8 seasons over 4 years, with stubble cut to 10 cm and no tillage or transplanting between harvests [1]. Annual *O. sativa* can be ratooned at most once, with a large yield drop [1]. `rice_ratoon` is one extra harvest.
  - *Harvest and product:* **different.** Eight harvests, and a yield curve that falls in year 5 [1].
  - *Range:* **different.** It is limited by cold: regrowth is likely above 75% only where the coldest month averages at least 13.5 °C and daily means under 4 °C last under five days [1]. Grown in southern China (Yunnan), with trials in Laos and release in Uganda [1][2].
  - *Hazards:* **different.** Stubble carries pests, disease and virus between harvests, weeds build up over cycles, and the stand has to be removed in year 5 [1].
  - *Uses:* **same** (food rice). The use test does not support a split. Five of six tests differ, so the row is kept.
- **A stand-life system with a genetic core.** Unlike `rice_ratoon` and `rice_boro`, which are practices on ordinary cultivars, perennial rice depends on specific cultivars.
- **Relatives considered:**
  - **`rice_ratoon`:** one regrowth crop from ordinary cultivars (separate row, already researched).
  - **Pure *O. longistaminata*:** the wild African parent, a rhizomatous perennial with strong rhizomes (17 per plant in the F1 against 4 in the F9 [1]). Not a crop; not proposed.
  - **Rainfed-lowland and upland perennial rice:** under breeding, not released (the authors say so [1]); Lao trials of early derivatives survived with supplementary irrigation [2]. Noted here, not proposed.
  - **Perennial rice from other programmes (for example a *O. rufipogon* line):** **Not sourced.**
- **Cross-links:** `rice_ratoon`, `rice`, `rice_hybrid`, `rice_indica`, `rice_upland`.

## Research findings

**Finding 1 — pedigree: a rare recombinant from a hard wide cross.** An embryo-rescued F1 from RD23 (female) × *O. longistaminata* (male, from Nigeria) in 1996 had strong rhizomes and partial pollen fertility [1]. Of 7,200 F2 plants, one (36-1, chosen 2007) combined pollen fertility above 85%, seed set above 60% and moderate rhizome production [1]. Repeated self-pollination with one chosen plant per generation brought rhizomes from **17 per plant and 9.3 cm (F1) to 4 and 3.4 cm (F9)** while grain traits moved toward annual rice [1]. PR23 is **16.16% *O. longistaminata*** [1]. A second route, backcrossing a perennial line three times to the elite indica Dianrui 449, gave PR107 [1]. Broad-sense heritability was **0.87-0.94 for yield and 0.88-0.96 for regrowth rate** across ten locations in Yunnan and Laos [1]. **Short rhizomes were selected on purpose** so the crop would not become a weed, at the price of some winter survival [1].

**Finding 2 — eight harvests at the annual level, then a fall in year 5.** In large plots (1-13 ha) at Mengzhe, Menglian and Xinping (Yunnan, 2016-2020), PR23 averaged **6.8 Mg/ha per harvest over eight seasons in four years against 6.7 for annual cultivars replanted every season** [1]. At Mengzhe the first-season yields by year were **10.9, 8.7, 8.2, 8.1 and 5.3 Mg/ha**, and the second (cooler) season **6.6, 6.4, 6.2, 6.0 and 3.1 Mg/ha** [1]. In year 5 (seasons 9-10) yield fell significantly because **regrowth rate fell below 75%** and panicle and spikelet numbers dropped, so the stand must be resown in year 5 or rotated to a legume pasture, pulse or brassica [1]. In Xinping the first regrowth season was damaged by planthoppers and rats, then recovered to **6.0 Mg/ha** and later stayed lower but stable [1]. PR25 and PR107 held yields comparable to PR23 for two years and four seasons [1]. A secondary source quotes a **15 t/ha per year** figure; it is consistent with two seasons per year at about 7 Mg/ha, and with the trial data it is a total per year, not per harvest (Estimates E1) [3].

**Finding 3 — the same lines fail without irrigation: Laos.** Thirteen genotypes (12 PR derivatives and RD23) were tested at three Lao sites over 2011-2012 [2]. Mean yield was **2.35 t/ha in the first wet season and 0.43 t/ha from regrowth in the second**, so regrowth gave about **18% of the first-year crop** [2]. The annual RD23 could not ratoon and was re-sown [2]. Survival of the derivatives depended on lifesaving irrigation through the dry season, and **flowering did not occur in the dry season**, so grain came from the wet season only [2]. The authors judged these derivatives early in breeding, not selected for rainfed lowland, and recommended rainfed and upland targets [2]. Environment explained 60.2% of yield variance, genotype 29.0% and their interaction 10.8% [2].

**Finding 4 — a hard cold limit on regrowth.** Regrowth rate was a quadratic function of January mean temperature across 16 field sites (R² = 0.73), and the fitted equation puts the **coldest-month mean needed for at least 75% regrowth at 13.5 °C** [1]. In a growth chamber regrowth fell from **92.2% to 55.4% after 7 days at 4 °C**, and to **82.8% after 5 days and 22.4% after 7 days at 0 °C** [1]. The authors conclude daily means under 4 °C must last under five days, and that 2,659 of 25,049 weather stations qualify, a band roughly between 40° N and 40° S [1]. Heat at flowering is a second limit that the zoning left out: sterility starts at about 29-31 °C [1].

**Finding 5 — each regrowth season saves nearly half the cost and about 70 labour days.** In the first season annual and perennial costs were similar (labour US$1,926-2,012/ha, other inputs US$515-787/ha) [1]. In each later season PR needs no nursery, ploughing or transplanting, saving **US$1,177-1,401/ha (46.8-51% of annual-rice cost)** and **68-77 labour days/ha** [1]. Headline figures are **58.1% less labour and 49.2% less input cost** per regrowth cycle [1]. PR needed **1-2 more herbicide sprays** than transplanted annual rice (about **US$74/ha** extra for weed control in Mengzhe and Menglian, a further US$82/ha for pest control in Xinping) [1]. Net return was **17-161% above annual rice by site**, even at Xinping where yield was lower [1]. Grain sold at US$0.48/kg against US$0.55/kg for annual rice (2021 prices), and net gain was five times more sensitive to yield in a regrowth cycle (about US$2,308 per extra t/ha) than in transplanted annual rice (US$436) [1].

**Finding 6 — adoption is fast and soil improves.** PR23 covered **over 8,400 ha by 2020** (3,818 ha commercially, over 11,000 farms) and the area rose to **15,333 ha (abstract) or 15,533 ha (text) on 44,752 farms in 2021** [1]. The two figures in the same paper disagree and both are kept here. Over four years soil organic carbon in the top 40 cm rose **0.95 Mg/ha/yr**, nitrogen **0.11 Mg/ha/yr**, pH by **0.3-0.4** and plant-available water capacity by **7.2 mm** [1]. Lack of ploughing is said to lower methane, but intermittent flooding may raise nitrous oxide, and the net warming effect is unresolved [1].

**Finding 7 — grain type depends on the cultivar.** PR23, PR24 and PR25 have japonica-like grain (length/width **2.13**), while PR101 resembles its indica parent (**3.57**) [1]. The authors note this suits most markets except Tanzania, Ethiopia and Laos, which have specific grain requirements [1]. Amylose, protein and milling quality: **Not sourced.**

## Agronomic data

- **Life form / season:** a perennial grass managed as a **4-year stand of two seasons a year** in Yunnan (a warm first season and a cooler second) [1]. Strictly an irrigated crop in the released form.
- **Harvest pattern:** **eight consecutive harvests over four years** from one planting, then removal or rotation in year 5 [1].
- **Days/years to first bearing:** the first crop is transplanted like annual rice; regrowth durations per cycle were recorded but **the figures were not read** [1].
- **Climate zones:** frost-free, with a coldest-month mean of at least 13.5 °C, between about 40° N and 40° S [1]. Elevation: Mengzhe at 1,255 m, Menglian 980 m [1]; the Lao sites at 148-186 m [2].
- **Composition:** grain length/width and cultivar type in Finding 7. Nutrients: **Not sourced.**
- **Edibility:** food rice, as in `rice.md`.
- **Pollination:** self-pollinated; hybrid sterility was overcome during breeding (pollen fertility above 85% in the selected F2) [1].
- **Photoperiod sensitivity:** the Lao derivatives did not flower in the dry season [2]; mechanism **not sourced**.
- **Yield:** **6.8 Mg/ha per harvest, 8 harvests** (range 3.1-10.9 Mg/ha by season at Mengzhe) [1]; Lao rainfed trial **0.17-2.72 t/ha** (mean 1.58) [2].
- **Water use:** irrigated, bunded paddy [1]. A water figure in m³/ha: **Not sourced.**
- **Propagation:** the first crop is **nursery-raised and transplanted**; later crops are from the crown and short rhizomes [1]. Restarting is by direct seeding with minimum or zero tillage [1]. Seed production and seed price: **Not sourced.**
- **Labor:** **68-77 days/ha saved per regrowth season** (Finding 5) [1].
- **Soil:** pH rose into the 5.0-6.5 band [1]; no tillage after the first crop. Salinity: **Not sourced.**
- **Storage (postharvest):** as paddy in `rice.md`; no difference sourced.
- **Establishment:** nursery and transplant in the first season; stubble cut to 10 cm after each harvest [1]; a split dressing of 72 kg N/ha at boot stage in one experiment [1]. Spacing: **not read.**
- **Cultivars:** PR23, PR24, PR25 (Yunda25), PR101, PR107 (Yunda107 or NARORICE-1) [1]; Lao entries were coded lines (Lines 11-248) [2].
- **Weather response:** cold (Finding 4); heat at flowering (about 31 °C) [1]; drought and high summer heat can kill or reduce regrowth [1]; the Lao dry season required irrigation to keep plants alive [2].
- **Water regime:** shallow-flooded irrigated paddy; PR was bred for it and has not yet been bred for rainfed lowland or upland [1].
- **Harvest stages / windows:** each harvest is a full grain crop. **Trade-off:** each cut at 10 cm sets the next crop's start, so stand life (resow after year 4) is the lever, not harvest stage [1]. Straw may need removal for machine passage [1].
- **Soil biology:** SOC and pH change above [1]; replant or allelopathic effects: **Not sourced.**
- **Invasiveness / biosecurity:** short rhizomes were selected so PR is not weedy [1]; the wild parent is a rhizomatous perennial weed-like grass in Africa (**not read**). Gene flow to weedy or wild rice and any legal restriction: **Not sourced.**
- **Controlled environment:** Not applicable.

## Hazards

- **Year-5 decline** when regrowth falls under 75%, with fewer panicles and spikelets [1].
- **Cold and heat** at regrowth and flowering (Finding 4) [1].
- **Pest and disease carry-over:** planthopper and rat damage at Xinping cut the first regrowth crop; the authors warn about high-nitrogen pests, rust and blast pustules on stubble and viruses (tungro, rice yellow mottle) persisting in crowns; PR107 resists rice yellow mottle virus through its wild parent [1].
- **Weed build-up** needs 1-2 extra sprays, and glyphosate may be needed [1].
- **Livestock** trampled one Lao site, so it was dropped [2].
- **Removal and rotation:** tillage may be needed to expose crowns and kill the stand; post-rice crops on puddled soil may do poorly [1].
- **Gas emissions:** methane against nitrous oxide trade-off (Finding 6) [1].
- **Heat, arsenic, cadmium:** see `rice.md`.

## Uses and processing

- **Chain:** harvested paddy → drying, milling and storage as in `rice.md`. **Yield fractions and spoilage for PR paddy: not sourced.**
- **Straw:** cut to 10 cm after harvest and removed if machines need to pass [1]; grazing by livestock after harvest was named as weed control [1]. The authors also say perennial systems can be managed for grain and forage together [1].
- **Use:** food rice.

### Religious / ritual use

Not sourced. See `rice.md`.

## Open research questions

- **Seed production and regrowth costs** (seed price, direct-seeding stand). Request filed.
- **Per-cycle durations, spacing and nitrogen schedule** (supplement tables not read). Request filed.
- **Grain quality of PR cultivars** (amylose, protein, milling). Request filed.
- **Rainfed and upland PR** (breeding stage; Lao and Ugandan results). Request filed.
- **The 2023 *Rice* paper and Uganda trial results** (not opened; login-gated). Request filed.
- **Disease, virus and weed carry-over data** in multi-year stands. Request filed.
- **The 15,333 vs 15,533 ha figures** in one paper (Finding 6).
- **Search-depth caveat:** the Nature Sustainability paper [1] was **opened and read in the main text and methods; supplementary tables were not read**. The Lao paper [2] was **opened; part is a summary of an extracted page**. The 15 t/ha and Uganda items are at snippet depth [3].

## Estimates and derivations

**E1. The "15 t/ha per year" figure.** Two seasons a year at about 6.8-7.5 Mg/ha gives 13.6-15 Mg/ha per year, so the figure reads as a yearly total for a two-season site [1][3]. It would be replaced by a statement in the source. Not independent evidence.

**E2. Lao regrowth share.** 0.43 ÷ 2.35 = **0.18** (the second-year crop is about 18% of the first), matching the paper's 18.4% [2].

**E3. Saving per regrowth season.** US$1,177-1,401/ha at 46.8-51% of annual-rice cost implies a full annual-rice cost of about US$2,500-2,750/ha (1,177 ÷ 0.468 = 2,515; 1,401 ÷ 0.51 = 2,747) [1]. Consistent with the labour and non-labour costs in Finding 5.

**E4. Lifetime harvest count.** 8 harvests × 6.8 Mg/ha = **54.4 Mg/ha** over four years, against 8 replanted crops at 6.7 = 53.6 Mg/ha [1].

## Sources

Accessed 2026-12-19. "Opened" means the page was fetched and read as text; "snippet" means only a search-result summary.

[1] Zhang S, Huang G, Zhang Y, Lv X et al. (2023), "Sustained productivity and agronomic potential of perennial rice," *Nature Sustainability* 6:28-38, doi:10.1038/s41893-022-00997-3. **Opened (author-posted PDF), main text and methods read; supplementary tables not read.** Supplied: pedigree, genome share, yields by season, year-5 decline, cold limits, economics, soil, adoption, hazards.
[2] Samson BK, Voradeth S, Zhang S et al. (2018), "Performance and survival of perennial rice derivatives (*Oryza sativa* L./*Oryza longistaminata*) in Lao PDR," *Experimental Agriculture* 54(4):592-603, doi:10.1017/S0014479717000266. **Opened, in part.** Supplied: Lao rainfed yields, survival, irrigation dependence, G×E shares.
[3] Search snippets only: FAO and university or news summaries of the Yunnan and Uganda results, including a 15 t/ha per year figure and farmer and area counts. **Snippet depth.**
