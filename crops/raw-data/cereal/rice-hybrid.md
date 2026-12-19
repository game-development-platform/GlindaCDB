# Hybrid rice (*Oryza sativa*, F1 hybrid seed class)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-hybrid.md`
**Researched:** 2026-12-18

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Oryza sativa* L. (Poaceae), grown from **F1 hybrid seed**: the first-generation seed of a cross between two genetically different
parents, made fresh each season and sown as the commercial crop. This is the `rice_hybrid` row, a child of the umbrella **`rice`** row
(`rice.md`) and of `rice_indica` (`rice-indica.md`), whose Finding 5 already gives the headline yield and seed-chain figures. Shared biology
(flooded paddy, drying limits, weedy rice, arsenic, the paddy-brown-white chain) is in `rice.md`. **This doc covers only what is specific
to hybrid rice**, and goes deeper than the indica doc on the seed-production crop, the hazards of the male-sterility systems, seed storage and the
adoption record outside China.

- **Distinctiveness check (gate): PASSED (2026-12-18).** The row was `PROPOSED`. Compared with `rice_indica` (the parent the row was split from),
  the umbrella and `rice_aus`:
  - **Taxonomy:** **fails.** Hybrid rice is not a subspecies or genetic group. Most commercial hybrids are indica-indica, with indica-japonica
    and japonica types also made (see the cytoplasm note under Finding 3). The row is a **seed class**, not a lineage.
  - **Farming system and propagation:** strongest axis. The commercial crop cannot be re-sown from its own grain without segregation losses
    (Finding 1), so a **separate, labour-heavy seed-production crop** with a female and a male parent, staggered sowing, growth-regulator spray and
    isolation distances is a second crop that someone must grow every season (Finding 2). No other rice row has this.
  - **Range:** concentrated. China has about 17 Mha of hybrid rice against under 10% of area in most other Asian producers (Finding 4).
  - **Hazards:** the seed-production crop has its own failure modes (cool-weather reversion of the two-line sterility, heat at flowering, single-cytoplasm
    dependence), none of which hits inbred rice (Finding 3).
  - **Harvest and use:** the commercial paddy is used as ordinary food rice, so this axis is not different. Hybrid seed is a second harvested product (`propagation`).
  - The gate passes on farming system, propagation, range and hazards. Taxonomy and use do not support it.
- **Relatives considered:**
  - **`rice_hybrid_seed`** (gate run 2026-12-19: PASSED; now `rice-hybrid-seed.md`): the **seed-production crop** (A-line female and R-line male, harvested for F1 seed). It has different yield,
    labour, calendar and hazards from the commercial crop. This doc keeps the seed-crop findings already made (Findings 2, 3 and 6); the separate doc adds the seed standards, flowering-time and grower-contract findings.
  - **`rice_ratoon`** (gate run 2026-12-19: PASSED; now `rice-ratoon.md`): ratoon (second-harvest) rice. The ratoon figure found here is for hybrids (Finding 6), but the practice applies to inbreds too, so it
    is a harvest-system row, not a hybrid one.
  - **China's "super hybrid" lines** and named hybrids: cultivars, in "Agronomic data".
  - **`rice_aromatic`, `rice_aus`:** no hybrid basmati was sourced; hybrid seed is promoted in Bangladesh against an aus-season background (`rice-aus.md`).
- **Cross-links:** `rice`, `rice_indica`, `rice_aus`, `rice_aromatic`, `rice_japonica`, `rice_boro`.

## Research findings

**Finding 1 — the crop is made again each season, and saved grain is not a substitute.** The parents are inbred lines, so the F1 plant is uniform and
high-yielding, but its own grain segregates. Sources give the reason farmers re-buy seed (they lose control of the seed once the cross is made, so they depend on seed companies) [1], and
describe the F2 segregation as the "major disadvantage" that stops hybrids being used beyond the F1 [2]. **How much yield an F2 crop loses was not
sourced** (request filed); one research proposal (so-called "mimics" that would let hybrid seed breed true) shows the problem is still considered open [2]. This is the opposite of the
saved-seed norm for inbred rice (`rice-aus.md`, Finding 5, where farmers' own seed meets about 95% of need).

**Finding 2 — the seed-production crop is a second, fragile, labour-heavy crop.** Under the three-line system, a **male-sterile A line** is pollinated by a
**restorer R line**, and the A line is itself multiplied with a maintainer B line (see `rice-indica.md`, Finding 5, for the 1:50:6,000 area ratio and the 2.3 t/ha national F1 seed yield) [3]. Field practice
reported:
(a) **Flowering must overlap.** Male parent is sown in three or four staggered sowings so pollen lasts until the female finishes; one Indian study found perfect synchrony when the A line was sown 3 days
before the second B-line sowing [4]. (b) **Row ratio and gibberellic acid (GA3).** In a Bangladeshi trial (BRRI hybrid dhan2) seed yield peaked at **2.90 t/ha** with GA3 at **250 g/ha** and a **2 R : 12 A** row ratio, and fell to
**0.95 t/ha** with no GA3 at 2 R : 16 A [5]. Egyptian trials found optima of **2.5 t/ha** (250 g GA3/ha, 3 R : 10 A) and **2.88-2.95 t/ha** (300 g GA3/ha, 2 R : 14 A) [5]. The optimum differs by trial and parent, so **no single dose or ratio is chosen**. One review splits the GA3
into three sprays (25%, 50%, 25%) from 5% heading [5]. Female outcrossing ability varies a good deal between male-sterile lines, while outcrossing between fertile plants is almost always under 1% [5].
(c) **Isolation.** Certified hybrid seed fields: **100 m** from other rice, foundation fields **200 m**; time isolation of **25 days** or a **30 m** barrier is allowed, and one source allows 50 m with at least ten border rows of the pollen parent [4]. Rice pollen is reported viable for only **3-5 minutes** but can drift about 100 m [4].
(d) **Labour.** One FAO paper puts seed production at about **30% more labour than hybrid cultivation, about 300 man-days/ha**, and 400-500 man-days/ha in northern Vietnam; an Indian bulletin gives about 100-105 **extra** man-days/ha, and the sources do not agree on base or year [6]. Growers' labour need fell with experience [6].
The seed grower's field is therefore a different crop from the commercial one (Schema exception 23).

**Finding 3 — the male-sterility systems have their own failure modes, and none are weather-proof.** (a) **Two-line cold reversion.** Thermo-sensitive genic male sterile (TGMS) lines are sterile when warm and **regain fertility when cool**, so a cold spell
makes the female self-pollinate and the seed lot contains false hybrids [7]. Cool events have caused seed-production failures in China; one study found that the daily mean can stay above the line's critical temperature and
the line can still revert, and proposed that the **cumulative effective low temperature** decides it [7]. Wide adoption needs lines with a critical temperature **below about 24 °C**, which are scarce [7]. Photoperiod-sensitive (PGMS)
lines respond to day length, which is why TGMS is preferred in the tropics, where day-length differences are small [7]. (b) **Heat at flowering.** Heat at or above about **35 °C** at anthesis stops sterile-line spikelets opening normally; two severe heat events in China about a decade apart each cut seed production by **60-80%** [8].
Sterile lines are more heat-sensitive than restorers (one trial: heat cut spikelets per panicle in both sterile lines and not in the restorer) [8]. (c) **Single-cytoplasm dependence.** Chinese three-line production has used
the **wild-abortive (WA) cytoplasm**, derived from a male-sterile *O. rufipogon* plant, for most of its history (1983-2018), with HongLian and Boro II types as the main alternatives; the long-standing argument for diversifying is the **vulnerability of one sterile cytoplasm** [9].
The share of each cytoplasm in current A lines was **not sourced**. Disease response of hybrids against inbreds was not found in this pass.

**Finding 4 — hybrid rice is a China-centred system, and elsewhere the record is mixed.** China: about **18.5 Mha, 63% of rice area, in 2008** (one paper); **12.8 Mha, 41.4%** (a 2016 FAO meeting report); **16.7 Mha** (a 2020 statement by the programme's founder); **more than 17 Mha a year** (a 2023 news report).
These disagree in year, definition and source type, and a review says hybrid area fell about **25% (about 5 Mha) since 1995** and kept falling after 2008, so **no single figure is chosen** [10]. Elsewhere: India about **1.4 Mha (3.2%)** and Bangladesh about **735,000 ha (7.6%)** in a Durand-Morat table of unstated year; India, Vietnam, Indonesia, Bangladesh, the Philippines, Pakistan and Myanmar together about **4.5 Mha**,
and **6.3 Mha** outside China in 2014; most of these countries under 10%, Vietnam a little over [10]. In Bangladesh, more than 65 hybrids are grown but **over 75% of seed is imported**; hybrid seed costs **over four times** a popular inbred in one study, yet hybrid paddy sells for less because of poorer grain quality;
the claimed yield gain is **15-20%** in one source and "not substantially higher" than the elite inbred BRRI dhan29 in another; limited seed supply, doubtful seed quality, poor market demand and pest risk are the reasons given for slow uptake [11]. Seed is cited as about **10%** of total cost by a seed-company executive [11]. In the United States, conventional hybrids (RiceTec) showed a **clear
yield advantage of about 20%** over inbreds in a Mississippi variety trial, and an economics study estimated about **32 bu/ac** more than inbreds; the figures are 10-20 years old and one trial warned the hybrid was not fertilised to the company's recommendation [12].

**Finding 5 — the yield premium is real but smaller and less certain than the headlines.** A review puts hybrids about **10%** above inbreds [10]; the country figures in `rice-indica.md` (6.7 against 5.2 t/ha in China; 0.6-1.4 t/ha in Indian trials) are the other anchors. The ceiling is far higher: Chinese "super hybrid" demonstration yields are reported to have risen from about **10.5 to 16.5 t/ha** (2000-2017), and a single 2020 plot at nearly **23 t/ha** [10]. Those are plot results, not farm averages, and **the source of both was a news-level summary** (request filed).
Nitrogen response is **contested**: one study found inbreds outperformed hybrids on N uptake and recovery under dense planting and reduced N, another found hybrids about **10%** higher in internal N-use efficiency after heading [13]. Hybrids out-yielded inbreds with a longer total duration and faster crop growth in one 2022 study [13]. Water use and heat tolerance at flowering for the commercial crop, hybrid against inbred: **Not sourced**.

**Finding 6 — hybrid seed is costly to establish and short-lived in store.** Seed rates: about **20 kg/ha** for conventionally transplanted hybrid rice against **7-8 kg/ha** for single-seedling planting, which is recommended for hybrids because seed is expensive [14]. In mechanised demonstrations single-seedling planting raised yield by about **10%**, cut seed use by about **75%** and lengthened seedling age by about 10 days [14]. Storage: hybrid seed germination can fall **below 70% after a year** in southern China and **within 6 months** in the humid tropics; drying to **8-9%** moisture in double-layer polyethylene kept germination and vigour acceptable for about **3 months** in one Iranian trial; the **restorer parent's genotype** changes storability; cold rooms are used for valuable TGMS parent seed [15].
A second harvest is possible: a four-genotype ratoon preprint reported hybrids at **9.67 t/ha** main crop and **3.51 t/ha** ratoon, about 17% above inbreds (2017-2020, preprint, small sample) [16].

**Finding 7 — grain quality has a reputation problem that is only partly true.** A 635-variety Chinese comparison found that **indica hybrids had higher head-rice rates and lower chalkiness degree than indica inbreds**, while **japonica hybrids and inbreds did not differ** [17]. The study notes the long-held view that hybrid rice yields well but has poor quality, which its data
partly contradict [17]. A company patent for a US hybrid claims lower whole-milling yield than the check variety (applicant's own claim) [12]. Bangladesh market evidence agrees with the poor-quality view (hybrid paddy sells cheaper) [11]. Whole-milling comparison across matched lines: **Not sourced** (request filed).

## Agronomic data

- **Life form / season:** annual grass; commercial and seed-production crops follow the lowland-rice calendars in `rice.md`. Seed-production sowing is staggered by parent (Finding 2) [4].
- **Harvest pattern:** single harvest at grain maturity; a ratoon harvest is possible (Finding 6) [16].
- **Days to first bearing:** hybrids **110-140 days** by maturity group (early 110-120, mid-early 121-130, medium 131-140), from `rice-indica.md` [3]. Seed-production crop duration: Not sourced.
- **Climate zones:** the same as lowland rice for the commercial crop. The seed crop adds two limits: a **cool** limit (TGMS critical temperature, below about 24 °C needed) and a **hot** limit (35 °C at anthesis) (Finding 3) [7][8].
- **Composition:** Not sourced for hybrids as a class. **Structural trait:** indica hybrids had higher head-rice rates and lower chalkiness degree than indica inbreds in one dataset (Finding 7) [17].
- **Edibility:** cooked grain (assumed from use as food rice).
- **Pollination:** the commercial crop is self-pollinated; the **seed-production crop is cross-pollinated** by wind from the male parent, with the female outcrossing rate depending on the line (Finding 2) [5]. Isolation: **100 m** certified, **200 m** foundation [4].
- **Photoperiod sensitivity:** Not sourced for the commercial crop. PGMS parent lines are day-length controlled (Finding 3) [7].
- **Yield:** commercial crop: see Finding 5 and `rice-indica.md`; about 10% above inbreds in a review [10]. **Seed crop:** national average F1 about **2.3 t/ha** [3]; trials **0.95-2.95 t/ha** by GA3 and row ratio [5].
- **Water use:** Not sourced for hybrids.
- **Propagation:** **F1 seed, bought each season** (Finding 1) [1][11]; seed lot is made by a three-line or two-line system (Findings 2, 3) [3][7].
- **Labor:** commercial crop, Not sourced. **Seed crop** about **100-500 man-days/ha** depending on source (Finding 2) [6].
- **Soil:** Not sourced for hybrids.
- **Storage (postharvest):** hybrid seed loses germination quickly (Finding 6) [15]. Paddy storage: see `rice.md`.
- **Establishment:** transplanting at about 20 kg/ha seed, or single-seedling at 7-8 kg/ha; 20-25-day seedlings at 20×10 or 25×10 cm in one extension source [14].
- **Cultivars:**
  - **Chinese lines:** "super hybrid" series (Finding 5) [10]; Longping lines: names Not sourced in this pass.
  - **Bangladesh:** BRRI hybrid dhan2 (seed-production trial parent) [5]; more than 65 hybrids grown [11].
  - **United States:** RiceTec XL723 (conventional long-grain hybrid; Clearfield hybrids exist) [12].
  - **Parent lines:** IR69625A (CMS line, Egypt trial); Jing 4155S (TGMS, critical temperature 23.5 °C); Guanghui122 (storage-resistant restorer) [5][7][15].
- **Weather response:** two-line seed crop: cold reverses sterility, heat at flowering cuts seed set (Finding 3) [7][8]. Commercial crop: see `rice.md`.
- **Water regime:** same as lowland rice; hybrid-specific figures Not sourced.
- **Harvest stages / windows:** one grain harvest. **Trade-off:** a ratoon cut after the main harvest gives about 3.5 t/ha but delays any following crop (preprint; not quantified for the rotation) [16]. Which rows are cut first and what the male parent's grain is worth: **Not sourced**.
- **Soil biology:** Not sourced.
- **Invasiveness / biosecurity:** same as the umbrella (`rice.md`). Hybrid seed is imported in bulk in some countries (Bangladesh, over 75% imported) [11]; any phytosanitary rule on the imports was **not sourced**.
- **Controlled environment:** Not sourced.

## Hazards

- **Seed-lot contamination by selfed female (false hybrids):** from cold-triggered fertility in two-line systems (Finding 3) [7]; and contamination of three-line seed by pollen from other rice (isolation, Finding 2) [4].
- **Heat at flowering in the seed crop:** 60-80% seed yield loss in severe events (Finding 3) [8].
- **Single-cytoplasm dependence** in three-line hybrids [9]; the disease or pest consequence of this was **not found**; a request is filed.
- **Disease and pest risk of hybrids** is named as a farmer concern in Bangladesh, but no hybrid-versus-inbred disease figure was found [11].
- **Low-quality grain** and the price discount it brings (Finding 7) [11][17]. This is an economic hazard.
- **Weedy rice, arsenic and cadmium:** covered in `rice.md`; no hybrid-specific figure. TO BE ADDRESSED with the parent's write-up.

## Uses and processing

- **Chain (commercial paddy):** paddy → drying → dehulling → milling, as for any rice (see `rice.md`); hybrid-specific milling yield **not sourced** (request filed).
- **Chain (hybrid seed):** A-line and B-line multiplication → hybrid seed production (about 2.3 t/ha) → seed drying to 8-9% → packing → sale for the next crop [3][15]. Yield per step beyond the seed yield and area ratio **not sourced**. Spoilage deadline: germination below 70% after 6-12 months (Finding 6) [15]. Mass yield of drying and cleaning: **not sourced** (request filed).
- **Chain (colour-sorted recycling):** a 2020 trial of mixed direct seeding of both parents, then colour sorting to recover the hybrid seed, was reported as promising for cutting seed-field labour; the sorting yield was not read [6].
- **Not otherwise detailed here:** straw, bran, husk (see `rice.md`).

### Religious / ritual use

Not sourced. No hybrid-specific ritual use was found; see `rice.md` for the umbrella.

## Open research questions

- **Yield loss in F2 grain** when farmers re-sow a hybrid crop (Finding 1). Request filed.
- **Cytoplasm shares of China's A lines** and the actual disease record of hybrids against inbreds (Finding 3). Request filed.
- **Current hybrid area by country**, from official series (Finding 4): the figures here disagree by up to a factor of 1.5 for China. Request filed.
- **Source of the super-hybrid yield series** and the 23 t/ha plot (Finding 5): news-level only.
- **Milling yield and head-rice recovery** of hybrid paddy against matched inbreds (Finding 7). Request filed.
- **Seed-crop drying, cleaning and packing yield fractions** and the seed-crop duration. Request filed.
- **Labour in the seed crop** with a consistent base (100-500 man-days/ha, Finding 2).
- **Pre-harvest sprouting and dormancy** of F1 seed: no result found.
- **Proposed rows:** `rice_hybrid_seed` was promoted and researched on 2026-12-19 (`rice-hybrid-seed.md`). `rice_ratoon` was promoted and researched on 2026-12-19 (`rice-ratoon.md`).
- **Search-depth caveat:** every source here was read at **search-snippet depth**; no full paper was opened.

## Estimates and derivations

**Hybrid seed price against inbred, over 4x.** [11]: stated directly by one Bangladeshi study; not computed here. Base year and price per kg **not sourced**.

**Seed-rate saving from single-seedling planting, about 60-65% against conventional hybrid planting.** Inputs: 20 kg/ha conventional hybrid, 7-8 kg/ha single seedling [14]. 7 ÷ 20 = 0.35 and 8 ÷ 20 = 0.40, so the saving is **60-65%**. The IRRI mechanised figure is a separate **75%** [14]; the two compare different baselines (extension rate against mechanised blanket seedling). Range 60-75%. A trial reporting both on one field would replace it.

**Seed-crop yield gap, about 3x.** Inputs: highest trial seed yield 2.90 t/ha and lowest 0.95 t/ha in the same Bangladeshi trial [5]. 2.90 ÷ 0.95 = **3.05**. This is a gap between best and worst management in one trial, not an average.

**Seed crop labour, 100-500 man-days/ha.** [6]: the low end is "extra" labour over a commercial crop (Indian bulletin), the high end total labour in northern Vietnam. The 300 man-days/ha FAO figure is the middle. The bases differ, so **no single figure is chosen**; a survey with a consistent base would replace it.

## Sources

All accessed 2026-12-18. All at search-snippet depth.

[1] Planta and Wikipedia "Hybrid rice" snippets (seed re-buy, loss of breeders' rights); a Frontiers 2025 snippet on F2 segregation. Supplied: why farmers re-buy; the F2 segregation problem. Weak sources.
[2] A Planta 2021 paper (s00425-021-03700-6) on "mimics" that overcome F2 segregation: the statement of the problem and the proposal.
[3] FAO W8595T chapters 2 and 3 ("Hybrid rice development and use") and its source list (`rice-indica.md` sources 9 and 10): three-line and two-line systems, 2.3 t/ha F1 seed yield, 1:50:6,000 area ratio, maturity groups. Reused from the parent doc; not re-opened.
[4] TNAU seed certification page for hybrid rice and Vikaspedia "hybrid rice production", plus two US patents and an Indian phenology study (Sahyadri 3): isolation distances, staggered sowing, flowering synchrony, pollen life.
[5] Hybrid seed production trials: *Bangladesh J. Agril. Res.* (BRRI hybrid dhan2), an Egyptian Kafr El-Sheikh study (2016), an IR69625A / Giza 178R study (2021), an Abo-Youssef et al. 2017 trial, an ICAR IJAgS study and a 2002 review (GA3 splits, outcrossing under 1% between fertile plants). Supplied: GA3 doses, row ratios, seed yields 0.95-2.95 t/ha.
[6] FAO y3544e03 and y3544e04 chapters (about 300 man-days/ha, 400-500 in northern Vietnam), an ICAR-NRRI bulletin (100-105 extra man-days/ha), a Karimnagar seed-grower study, and a *Plant Production Science* 2020 trial (mixed direct seeding with colour sorting).
[7] Two-line systems: *Rice* 2021 (s12284-021-00514-8), a 2025 EGMS review (s12284-025-00881-6), *Plant Growth Regulation* 2019 (s10725-019-00560-9), PMC8333178 (H93S), a Springer chapter (10.1007/978-3-030-66530-2_4): cold reversion, critical temperature below about 24 °C, cumulative effective low temperature, tropical preference for TGMS.
[8] Heat in hybrid seed production: PMC5214948, PMC7010791, PMC5253138, *Rice* 2017 (s12284-017-0142-9), *Sci. Rep.* 2020 (s41598-020-59183-0), Frontiers 2021 (634959), and an MDPI 2025 paper: 35 °C threshold, 60-80% losses, sterile lines more sensitive than restorers.
[9] CMS types: *Cell Research* 2016 (cr2016158, cr2016115), *Nat. Commun.* 2023 (s41467-023-43009-4), PMC4246779 and neighbours, and an AGRIS record on diversification: WA dominance 1983-2018, HL and BT types, vulnerability of a single cytoplasm.
[10] Area and yield: FAO W8595T chapter 3; AgEcon Search "Hybrid rice in Asia" (18.5 Mha, 63%, 2008) and Durand-Morat et al. (India 1.4 Mha, Bangladesh 735,000 ha); an FAO 2016 meeting report (12.8 Mha, 41.4%); *Food Security* 2022 (s12571-021-01199-z), China Daily 2020 and 2023 reports, an Asia News Network piece (16.7 Mha, over 17 Mha, 25% decline, 10% advantage, super-hybrid series, 23 t/ha plot).
[11] Bangladesh: *Financial Express* "Why hybrid rice is not gaining popularity", a Daily Star series, an AGRIS "Hybrid rice in Bangladesh: current status and prospects" record, CGSpace items, a BRAC University socio-economic assessment and a BRRI report: more than 65 hybrids, over 75% imported seed, over four times the inbred seed price, 15-20% claimed yield gain against "not substantially higher", constraints.
[12] United States: Mississippi State bulletins (IB 0447, 0453, 0466, 0472, 0481) and variety trial reports, the XL723 patent, and an AgEcon Search study (Nalley and Tack): about 20% yield advantage, 32.43 bu/ac, 2012-2013 share figures, lower whole milling in the patent.
[13] Hybrid N and duration: *Sci. Rep.* 2020 (s41598-020-65574-0; PMC7260172), Frontiers 2024 (1433402), *Agronomy* 2022 (12/10/2299) and a SciELO paper: contested N-use results, longer duration.
[14] Seed rate and single seedling: TNAU agritech rice pages, IRRI Rice Today (ricetoday.irri.org ?p=21583), *Experimental Agriculture* (Cambridge) single-seedling paper, Frontiers 2024 (1427972) and PMC11196801: 20 against 7-8 kg/ha, 75% seed saving, about 10% yield gain.
[15] Hybrid seed storage: PMC8795261, an AGRIS record on F1 hybrid seed processing and storage, *Rice* 2022 (s12284-022-00552-w), a DOAJ storability review and an AGRIS parental-line storage record: germination below 70%, 8-9% moisture, restorer effect, cold storage.
[16] Ratoon hybrid rice: Research Square preprint rs-645672 (9.67 and 3.51 t/ha, 2017-2020, four cultivars).
[17] Grain quality: Frontiers in Plant Science 2017 (10.3389/fpls.2017.01863; PMC5671604), an *Agronomy* 2023 milling case study (13/2/407; conclusions not read).
