# Aus rice (*Oryza sativa*, aus group)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-aus.md`
**Researched:** 2026-12-18

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Oryza sativa* L. (Poaceae), the **aus group**: a cultivated group from the eastern Indian subcontinent (Bangladesh, West
Bengal, Assam, Odisha and neighbouring uplands), separated from indica and japonica by isozyme work in 1987 (Glaszmann's group II)
and by genome-wide data since [1][2]. This is the `rice_aus` row, a child of the umbrella **`rice`** row (`rice.md`). Shared
biology (flooded paddy, drying limits, weedy rice, arsenic, the paddy-brown-white chain) is in `rice.md`; the subspecies
contrasts are in `rice-indica.md` and `rice-japonica.md`. **This doc covers only what is specific to aus.**

- **Distinctiveness check (gate): PASSED (2026-12-18).** The row was `PROPOSED`. Compared with `rice_indica` (its parent
  row in the table), `rice_aromatic` and the umbrella:
  - **Taxonomy:** strongest axis. A reanalysis of the 3,000-genome set found indica, japonica and aus to be three statistically
    distinct groups [1]. One line of work gives aus its own domestication from a distinct population of the wild annual
    *O. nivara* [1]; another source says no unique wild sister population had been identified [2], so the origin story is
    **contested** (Finding 1). Either way it is a lineage, not a trait class.
  - **Range:** eastern South Asia only, centred on Bangladesh, Assam, West Bengal and Odisha (Findings 1 and 2) [1][2][3].
  - **Farming system:** a pre-monsoon, short-duration, mostly rainfed or partly irrigated crop, the third of three Bangladeshi
    rice seasons, sown in March-May and cut in July-August [4]. This differs from ordinary lowland indica paddy.
  - **Harvest and use:** the harvest falls in the monsoon gap before the main crop (Finding 2). Use is still food rice, so this is the weakest axis.
  - **Breeding role:** the group is the donor of several stress traits (phosphorus-poor soil, heat at flowering, drought, submergence)
    that modern irrigated varieties largely lack (Finding 4) [5][6].
  - The gate passes on taxonomy, range, farming system and breeding role. Use is not different.
- **Name collision, flagged.** "Aus" names **both** a genetic group and a **season** (the pre-monsoon crop). A Bangladeshi
  study of about 500 landraces found that group II holds the aus ecotype **and** some boro (dry-season) ecotype rice, and
  that cultivars grown in the aus or boro season are not all genetically aus [2]. The reverse also holds: modern BRRI releases
  sold for the aus season (Finding 3) were not shown here to be aus-group. This doc covers the **genetic group**, and reports
  season figures under the label "aus season" (Schema exception 81).
- **Relatives considered:**
  - **`rice_boro`** (now researched, `rice-boro.md`): the dry-season (winter, irrigated) Bangladeshi and Assamese rice, which overlaps aus
    genetically [2]. A season and ecotype row; not covered here.
  - **`rice_aromatic`** (researched): the nearest genetic relative, a hybrid of local wild rice and japonica that sits closer to aus than to indica [1].
    A fragrant aus type exists in north-east India (a population-genetics paper on north-east Indian landraces argues for a separate origin of aroma in aus) [7];
    not followed up.
  - **Named cultivars** (N22, Kasalath, Dular, BRRI dhan lines): cultivars, in "Agronomic data".
  - **Aman:** the main wet-season crop of Bangladesh; not proposed here, left for the umbrella.
- **Cross-links:** `rice`, `rice_indica`, `rice_aromatic`, `rice_boro`, `rice_upland`, `rice_floating`.

## Research findings

**Finding 1 — aus is its own lineage, but where it came from is disputed.** The group was first assigned to south and west
Asia (Glaszmann 1987), and genomic data have since moved its origin to **central India or Bangladesh** [1]. One sequencing
study traces aus to a distinct population of the wild annual *Oryza nivara* in Bangladesh, northern Myanmar and
north-east India (Kim et al. 2016) and reads it as a third, separate domestication [1]. Another source says indica and aus may have separate origins but that **no unique wild
sister population had been identified** at the time of writing [2]. An Odisha rice-history document names western
Odisha, Jharkhand and Chhattisgarh as the centre of origin of the aus ecotypes [3], and one Indian synthesis argues for an independent
origin in the south-eastern Indian highlands [1]. These are **kept side by side, not reconciled**. The aromatic group has an aus-linked hybrid origin
(see `rice-aromatic.md`) [1].

**Finding 2 — aus is a calendar: the pre-monsoon crop that Bangladesh has largely given up.** The FAO table lists aus planting in
**April-May** and harvest in **July-August**, against aman (planted April-May, cut November-December) and boro (planted
December-February, cut April-May) [4]. Another source gives March or April for the aus seed [4]. The two
are different descriptions (seed bed against field) and are not reconciled here. Reported national areas: about **1.14 Mha** for aus against 5.88 Mha aman
and 4.75 Mha boro in one year, and **9.68 lakh ha (0.97 Mha)** in FY 2015-16 [4][8]. Over 1971-2015 aus area fell about **3.4% a year**
while boro rose about 4.29% a year, and between 1988 and 2013 aus fell from **22% to 6%** of gross cropped area [8]. Aus had been the second-biggest season after aman until the mid-1980s
and lost out as farmers moved to higher-yielding boro [8]. Aus is also proposed as a **less groundwater-intensive
substitute** for boro [4]. The calendar is set by the monsoon gap rather than by day length (photoperiod: Not sourced).

**Finding 3 — yields are low and uncertain, and the sources disagree on the average.** National average aus-season yield:
**2.51 t/ha** (BBS, 2019), against 2.55 for aman and 4.08 for boro [4]; FAOSTAT is quoted at **3.15 t/ha** as dehusked yield [4];
a 2006-2012 yield-gap dataset gives **1.81 t/ha** against 2.13 for aman and 3.80 for boro [4]. The sources do not agree on year, paddy versus
dehusked basis or definition, so **no single figure is chosen** (see Estimates). Aus yield grew about 2.13% a year over 1971-2015 [8].
Released aus-season varieties do much better in trials: BRRI dhan55 about **4.49 t/ha** and BRRI dhan48 about **4.48 t/ha**
(113.7 days, the longest of six tested) [9]; BRRI dhan82 about 4.33 t/ha [9]; in a weeding trial BRRI dhan48 4.07, 'Pariza' 3.84 and BRRI dhan27 3.53 t/ha [9]. A broadcast
trial gave BRRI dhan43 (the check) only about **1.64 t/ha** at Kushtia, with a candidate of similar duration (about 104 days)
about 1.0 t/ha higher [9]. Trial figures are plot results and ceilings, not farm averages.

**Finding 4 — the group is a stress-trait donor, and each trait has a named cultivar.** (a) **Phosphorus-poor soil:** the *Pup1* locus,
whose gene *PSTOL1* boosts early root growth and so phosphorus uptake, was found in the traditional aus cultivar **Kasalath** [6].
'Dular' is the tolerant check and carries the Kasalath allele at all *Pup1* markers, while N22 and Sadabahar carry a partial set; *Pup1* is in more than 80% of drought-tolerant breeding
lines and largely **absent from irrigated varieties** [6]. (b) **Heat at flowering:** N22 ('Nagina 22') is a deep-rooted, drought- and heat-tolerant aus
cultivar [10]. In a 2013 study pollen viability and spikelet fertility were not significantly reduced in N22 under heat, against a loss of about **20%** in IR64 [10]; a
2024 Laos study put N22 at about **76%** spikelet fertility under heat (a drop of 11%) [10]. Its own yield per plant still fell more than a mutant's
[10]. N22 has poor agronomic traits, so it is used as a **donor parent**, not as a variety [10]. (c) **Submergence:** the *SUB1A* gene comes from an aus-type donor [6]; the named
accession (FR13A) was **not confirmed** in this pass. (d) Both aus ecotypes were traditionally selected for a short life cycle and tolerance to
drought, cold and heat [1]. This is the group's main value in breeding, and it is the reason a "stress-donor"
role belongs in the schema (Schema exception 82).

**Finding 5 — nearly all aus seed is farmers' own.** A 1986 study found that farmers' own seed met about **95%** of Bangladesh's aus seed
requirement, and that farmers were strong at harvesting, cleaning, drying and storing aus seed but weak at seed-crop management
(fertilising, rouging) [11]. A newer, secondhand figure attributes **85%** of all rice seed to farmers [11]. The aus figure is old data, and the two figures are not
like-for-like. Hybrid seed is promoted by policy and is reported to have a 15-20% yield advantage in Bangladesh (2026 study; snippet) [11].

## Agronomic data

- **Life form / season:** annual grass; pre-monsoon rainfed or partly irrigated crop, planted March-May, cut July-August in Bangladesh [4].
- **Harvest pattern:** single harvest at grain maturity [4].
- **Days to first bearing:** about **104 days** (trial lines) to about **114 days** (BRRI dhan48) [9]. Landrace duration Not sourced.
- **Climate zones:** hot, humid summer lowlands and uplands of eastern South Asia; the group is described as heat- and drought-tolerant [1][10]. Elevation Not sourced.
- **Composition:** Not sourced for aus specifically (a search on grain quality returned only general amylose-and-texture reviews: above 25% amylose gives firm, dry rice,
  below 25% soft, sticky rice, with 19-25% the preferred band in one panel study; these are not aus data). **Structural trait:** Not sourced.
- **Edibility:** cooked grain (assumed from use as food rice; no aus-specific source).
- **Pollination:** self-pollinated; isolation distance Not sourced.
- **Photoperiod sensitivity:** Not sourced.
- **Yield:** see Finding 3: **1.81-3.15 t/ha** national averages by source; **4.1-4.5 t/ha** in trials of released varieties. Conflict kept visible, not averaged.
- **Water use:** Not sourced. Aus is rainfed or partly irrigated and cited as less water-demanding than boro [4].
- **Propagation:** seed; farmer-saved seed dominates (Finding 5) [11]; pure-line varieties from BRRI.
- **Labor:** Not sourced. Direct seeding (broadcast or dry-seeded) is the method in the trials above, and a review reports **35-57%** input-water savings for dry direct-seeded rice on non-puddled
  soil compared with puddled (general, not aus-specific) [12].
- **Soil:** *Pup1* donors are bred for **low-phosphorus** soils [6]. pH and salinity Not sourced.
- **Storage (postharvest):** Not sourced for aus.
- **Establishment:** broadcast or direct seeding in the trials found [9]; transplanting share Not sourced.
- **Cultivars:**
  - **Donors:** Kasalath (*Pup1*), N22 (heat, drought), Dular (drought, low phosphorus) [6][10].
  - **BRRI aus-season releases:** dhan27, dhan43, dhan48, dhan55, dhan82 [9]; group membership not checked.
  - **Landraces:** the Bengal and Assam Aus Panel (about 500 landraces, 384 SNPs) [2]; a 2026 *Euphytica* GWAS grew it in Pakistan under full and half nitrogen (results not read) [13].
  - **Odisha:** CR Dhan 801 is listed as drought-tolerant for Odisha and West Bengal, but the table does not say it is aus [12]; not counted.
- **Weather response:** heat at flowering: N22 holds fertility (Finding 4); drought and cold tolerance described for the ecotypes [1]. A dose-response table was not found.
- **Water regime:** rainfed upland and lowland with partial irrigation; standing-water depth Not sourced.
- **Harvest stages / windows:** one window, July-August [4]. **Trade-off:** the aus harvest clears the field for the aman crop, and a longer-duration aus cultivar (about 114 days against about 104) pushes the later crop back; this was **not sourced as a quantified trade-off**.
- **Soil biology:** Not sourced.
- **Invasiveness / biosecurity:** native to the Indian subcontinent [1]. No invasive listing found in this pass. Weedy-rice issues are in `rice.md`.
- **Controlled environment:** Not sourced.

## Hazards

- **Drought, heat and weed pressure** in a rainfed pre-monsoon crop; weeds and machine access are cited as limits on direct seeding in the review [12]. Aus-specific outbreak data Not sourced.
- **Low yield and farmer abandonment** (area fell from 22% to 6% of cropped area) [8]. This is an economic, not a toxic, risk.
- **Inorganic arsenic and cadmium:** covered in `rice.md`; no aus-specific figure found. TO BE ADDRESSED with the parent's write-up.

## Uses and processing

- **Chain:** paddy → drying and storage → dehulling to brown rice → milling to white rice (generic yields in `rice.md`; aus-specific milling yield **not sourced**, request filed) → cooked grain.
  Parboiling, puffing and flattening are common South Asian rice products, but **no aus-specific source** was found (the search returned none), so they are not asserted here.
- **Breeding use:** donor parent for *Pup1*, heat tolerance and submergence tolerance (Finding 4). This is the group's main non-food use [6][10].
- **Not otherwise detailed here:** straw, bran, husk (see `rice.md`); aus-season rice as feed.

### Religious / ritual use

Not sourced. No aus-specific ritual use was found; the Bengal offering rice Gobindobhog is aromatic and is in `rice-aromatic.md`.

## Open research questions

- **Origin:** whether aus has its own wild sister (Finding 1); the Kim et al. 2016 and Civáň et al. 2015 papers were read at snippet depth only. Request filed.
- **Aus national area and yield** by year, with paddy versus dehusked basis (Finding 3). Request filed.
- **Group membership of modern aus-season releases** (BRRI dhan lines): genetic group versus season (Naming and scope).
- **Grain quality, amylose, milling yield and products** for aus landraces. Request filed.
- **Photoperiod response, labour, water use, storage** for aus: Not sourced.
- **FR13A as the *SUB1A* donor:** named in practice but not confirmed in this pass.
- **Search-depth caveat:** every source here was read at **search-snippet depth**; no full paper was opened.

## Estimates and derivations

**Aus national yield, about 1.8-3.2 t/ha.** [4]: the range is the lowest (1.81, yield-gap dataset, 2006-2012) and highest (3.15, FAOSTAT dehusked) of three published values, with
2.51 (BBS 2019) between. Paddy and dehusked bases differ; a dehusked figure is typically 65-70% of paddy (our assumption, not from these sources), so 3.15 dehusked would be roughly 4.5-4.8 paddy, which would
exceed the trial figures. This suggests the 3.15 figure is not dehusked-on-paddy-basis as quoted, or is for a different year. Not resolved; replace with the BBS series.

**Aus area share, 1.14 Mha of about 11.8 Mha, about 10%.** [4][8]: 1.14 / (1.14 + 5.88 + 4.75) = 9.7% of the three-season total; the 0.97 Mha FY 2015-16 figure over 11.8 Mha is 8.2%. Years differ.
Range 8-10%; the 6% gross-cropped-area figure is on a different base [8].

## Sources

All accessed 2026-12-18. All at search-snippet depth.

[1] Aus origin and traits: PMC10963711, PMC4667538, PMC6129953, PMC6427689 and PMC4900444 (genome-wide studies and the aromatic-origin paper), a University of Manchester news item, *Rice* (s12284-011-9079-6), the IISc eprint (anc_asi_9_2018), and Frontiers in Plant Science 2018 (10.3389/fpls.2018.01223): Glaszmann 1987 assignment, Civáň 2015 central India or Bangladesh, Kim 2016 *O. nivara* population, stress-selected ecotypes, the independent-origin synthesis.
[2] Rice 8:35 (2015), "Assessing the genetic diversity of rice originating from Bangladesh, Assam and West Bengal" (s12284-015-0068-z; PMC4667538): about 500 landraces, 384 SNPs, aus-1 and boro overlap, Ali et al. 2011 origin; plus a search note that no unique wild sister of aus had been identified (PMC5916314, PMC6817564).
[3] Odisha rice-history document (found via a direct-seeding search; irri.org and CGIAR Odisha pages): western Odisha, Jharkhand and Chhattisgarh as centre of origin of aus ecotypes.
[4] Season and yield: FAO (fao.org/3/y4347e/y4347e08.htm) seasonal table; Wikipedia "Rice production in Bangladesh"; ageconsearch records 209738 and 357944 (areas 1.14, 5.88, 4.75 Mha; yields 2.51, 2.55, 4.08 t/ha; FAOSTAT 3.15); WUR yield-gap site (1.81, 2.13, 3.80); core.ac.uk 386336033.
[5] Cambridge *Plant Genetic Resources* aus yield-attributing parameters paper (snippet only; no figures used).
[6] *Pup1*/*PSTOL1* and *SUB1A*: PMC8249610, PMC4538390, PMC4414551, the UK research-outputs records for the *Pstol1* and *Pup1* papers, an Adelaide repository PDF, and the Maloof lab journal-club PDF.
[7] Cambridge *Plant Genetic Resources*, population-genetics analyses of north-east Indian landraces and the "alternate origin of aroma in aus group" (title and snippet only).
[8] Daily Star, "Farmers shift from aus rice to other crops for higher profits"; PMC10942088, PMC8664192 (area shares 1988 and 2013, growth rates 1971-2015, 9.68 lakh ha).
[9] BRRI variety trials: *Bangladesh Rice Journal* (banglajol BRJ 37360, 48243, 48246, 41839), BRRI 2022 report PDF, ageconsearch weeding trial, PMC11617962: BRRI dhan27, 43, 48, 55, 82 yields and durations.
[10] N22 heat tolerance: PMC4883711 (2013 N22 and NH219), a 2024 Laos study, a 2025 Springer summary (s44372-025-00243-y), PMC9240181, PMC9777623, the HAL INRAE document, and *Rice* 6:36.
[11] Seed: a 1986 farmers'-aus-seed study (found via CGSpace and agris), IATP (secondhand 85% figure), CGIAR Bangladesh seed-preferences item, TBS News, a 2026 hybrid-seed study. Old and secondhand.
[12] Direct-seeded rice: IRRI Odisha trial pages, ICAR *Indian Farming* tables, a Frontiers in Sustainable Food Systems 2025 review (water savings 35-57%). General, not aus-specific.
[13] 2026 *Euphytica* GWAS on the Bengal and Assam Aus Panel under full and half nitrogen (via search; PMC10248605 and neighbours); abstract-level only, results not used.
