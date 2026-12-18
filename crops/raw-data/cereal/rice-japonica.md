# Japonica rice (*Oryza sativa* subsp. *japonica*)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-japonica.md`
**Researched:** 2026-12-17

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Oryza sativa* L. subsp. *japonica* (Poaceae) — **japonica rice**, the short-to-medium-grain, soft-cooking,
cold-tolerant subspecies of Asian rice, grown in temperate East Asia, the Mediterranean, California and
parts of the tropics [1][2]. This is the `rice_japonica` row, a child of the umbrella **`rice`** row
(`rice.md`). The shared biology (flooded paddy, methane and AWD, the paddy-brown-white chain, drying
limits, weedy rice, arsenic limits, ritual rules) is in `rice.md`; the contrast with the other main
subspecies is in `rice-indica.md`. **This doc covers only what is specific to japonica.**

- **Two subgroups.** Japonica splits into **temperate japonica** (East Asia: China, Japan, Korea,
  Vietnam, Taiwan) and **tropical japonica** (Indonesia, Madagascar and the Americas) [2]. Two linked
  *Wx* single-nucleotide differences separate them, and the intermediate-amylose *Wx^in* allele is
  commoner in tropical japonica and aromatic rice [2]. They differ in grain cadmium and cold
  response (Findings 3 and 5), so they are a real internal split. They are proposed as a row, not
  merged silently (below).
- **Market weight:** one source puts japonica at about **8.8% of world rice area and 14.2% of output**
  (Fang 2005) [3]; UNCTAD (cited in `rice-indica.md`) puts japonica at about 10% of trade. The figures
  differ by year and by whether production or trade is counted, so **roughly 10-14%** is the working
  range, not a measured figure. China is the largest japonica grower; its japonica share of the
  northeast's rice area rose from 11% in 1980 to 29% by 2000 [3].
- **Newly proposed rows (not researched this pass):**
  - **`rice_tropical_japonica`** — the tropical subgroup, with its own geography, *Wx* allele
    and lower grain cadmium than temperate japonica [2][8]. **Promoted and researched 2026-12-18** (gate passed): see
    `rice-tropical-japonica.md`. The two groups differ in more than cadmium: the tropical group is the southern US long-grain crop and the upland type.
  - **`rice_sake`** — brewing rice (*shuzo kotekimai*, e.g. Yamada Nishiki): a cultivar class with large
    kernels, a heavy polishing ratio, its own grade law and a fermented-beverage chain (Finding 6). Only
    about 1% of Japan's rice is sake rice [7]. **Promoted and researched 2026-12-18** (gate passed): see
    `rice-sake.md`.
  - **`rice_risotto`** — Italian risotto types (Arborio, Carnaroli). Italian trade classes them as
    long-grain "A" risotto types [9]; **whether they sit inside japonica was not confirmed here**, so this
    is a flag, not a claim. **Promoted and researched 2026-12-18** (gate passed): see `rice-risotto.md`. It
    places them in japonica (subgroup still inferred) and defines the class by a white-belly grain.
  - **`rice_bomba`** — Spanish pearled white-core paella rice (Bomba), a traditional cultivar of temperate japonica
    (the sources' own label). **Proposed in `rice-risotto.md`, researched 2026-12-18** (gate passed): see `rice-bomba.md`. It yields
    about 3 t/ha against about 7.5 t/ha for other Spanish japonica and is the most blast-susceptible Ebro Delta cultivar.
- **Cross-links:** `rice_glutinous` (the waxy *wx* allele; many glutinous cultivars are japonica-type),
  `rice_aromatic` (genome studies trace it to a japonica cross, see `rice-indica.md`), `rice_upland`
  (tropical japonica is a common upland type; not sourced here) and `rice_indica` are sibling rows and
  are not repeated.

## Research findings

**Finding 1 — the structural trait: moderate amylose, soft and sticky when cooked, set by the
*Wx^b* allele.** The *Waxy* gene's alleles split rice starch: *Wx^a* gives high amylose (22-29%), *Wx^b*
gives low-to-moderate (12-19%), and the null allele *wx* gives almost none (glutinous) [2]. *Wx^b* is the
main japonica allele, giving about **15-18% amylose** [2]. Lower amylose and more amylopectin give a soft,
sticky, glossy cooked grain, the opposite of the firm, dry indica texture (`rice-indica.md` Finding 2).
Very low amylose (8-12%) is generally soft and sticky [10]. This is a **structural-trait** effect of
the Entry 52 kind: the amylose class, not a composition amount, decides how the product cooks and what it is
sold for. The figures are from genetic reviews and Chinese field studies, not a grade table.

**Finding 2 — the grain's eating quality is lost by nitrogen and by heat, not only by variety.** In
Chinese japonica trials, **more nitrogen raised grain protein and lowered taste value**: hardness rose
while appearance, stickiness and balance fell, and top-dressed nitrogen also cut amylose, gel
consistency and pasting viscosity [10]. Protein is negatively correlated with eating quality in the
reviews cited, though one review calls the nitrogen result inconsistent across studies [10]. Heat at
grain filling does the same job on appearance: in Japan, brown-rice value is set by the share of
**chalky grains** (white-back, basal-white, milky-white, white-core and white-belly) [4]. Chalk rose
with mean daily temperature during the days after heading (the tightest link was days 8-27 after
heading in Fukushima fields) and a Kyoto study reports markedly more chalky grain above about **26 °C
daily** during filling [4]. **Koshihikari** was more prone than **Hitomebore** under the same
temperatures, and shading the panicles in a Niigata study cut dorsal- and basal-white grains [4]. A
thermo-responsive *Sus3* allele is the gene behind the heat-tolerance QTL *Apq1* [4]. So the quality
grade is a weather- and nitrogen-set outcome, which links field management to the price.

**Finding 3 — japonica is the chilling-tolerant subspecies; the danger is cool weather at booting.**
Indica is chilling-sensitive and japonica generally tolerant, tied to the *COLD1* locus (`rice-indica.md`
Finding 4); a genome study of tropical japonica and aus reports that cold tolerance in each is
polygenic, with many small-effect genes [5]. Tolerant does not mean immune: sterility is worst when it
is cool at **booting** (pollen formation). One Japanese study put the critical water temperature at
**15-17 °C for 'Hayayuki' and 17-19 °C for 'Norin 20'**, so the threshold is cultivar-set [6]. The
standard countermeasure is **deep-water irrigation**: a simulation study found that a **20 cm** flood
during the cool spell would protect rice from severe sterility in most of Japan, and warmer water before
the critical stage raised tolerance by raising the number of engorged pollen grains per anther [6]. In
Hokkaido, cool-summer sterility hit early cultivars in 1986 and medium and late ones in 1987, and grain
protein rose with sterility in cool-water-irrigated fields, lowering eating quality [6]. In 1993
the Tohoku average yield was **44% below normal** [6]. One Hokkaido study found cool-summer
sterility stays the same or worsens under warming at the transplanting dates tested [6]. The cold
limit is therefore a **stage-specific, water-managed** threshold (Entry 10), and the cold-water
quality penalty is a product-quality effect (Entry 11).

**Finding 4 — one cultivar family dominates Japan, and the national crop is policy-managed.**
Koshihikari was **33.9% of Japan's planted area in 2019** (NARO), about 36.2% in 2016 (~535,000 ha) in another
source, with Hitomebore, Hinohikari, Akita Komachi and Nanatsuboshi next; five varieties make up about
two-thirds of the area, and the sources describe all five as Koshihikari relatives [11]. The share
has been slipping: the four-variety group fell below 60% from 2018 [11]. Genetic narrowness here is a
**monoculture risk**, but no outbreak data were sourced. Japan's rice area has been limited by an
**acreage-reduction policy since about 1970-71** to hold the price [12]. In summer 2024 shelves emptied and
the rice consumer price index was **48% above** the year before in September 2024; sources disagree on
the cause (a policy-caused supply squeeze against market rigidity) and the 2024 crop was reported as about
180,000 t larger than 2023 [12]. USDA lists Japan's 2025/26 yield at **3.54 t/ha** (10-year mean 3.34) on about
**1.5 Mha** [3]. The actual table-rice area expected was 1.31-1.43 Mha [12]. The yield basis (paddy
or milled) was not stated in the snippet.

**Finding 5 — grain cadmium is lower than indica's, and falls again from temperate to tropical
japonica.** Japonica accumulated significantly less cadmium than indica in the studies found (p < 0.001), and
grain Cd fell from indica to temperate japonica to tropical japonica [8]. The *OsNramp5* transporter is the
strongest lever: knock-out lines kept grain Cd under **0.05 mg/kg** while the wild-type indica parent
reached **0.33-2.90 mg/kg** [8]. A genome-wide study found no common QTL for Cd between indica and
japonica, and *OsHMA3*, *OsNRAMP1* and *OsCd1* also contribute, so the picture is polygenic [8]. The
direction matches arsenic (`rice-indica.md` Finding 6, lower in japonica), so japonica is the
**lower-metal subspecies** on average. Effect sizes come from single populations; no Codex or EU
cadmium limit for rice was sourced here. This sits with Entry 62.

**Finding 6 — sake rice is a processing grade, set by how much of the kernel is removed.** Sake brewers
use over 100 varieties, with **Yamada Nishiki** the favourite; its large kernel polishes well [7]. Polishing for sake
removes on average **33% of kernel weight** (National Tax Agency) against about **8% for table rice**; by
label, *ginjo* requires **at least 40%** and *daiginjo* **at least 50%** removed, and an NTA document puts
ginjo rice reduced by nearly 65% [7]. The polishing ratio (*seimai buai*) is quoted as polished weight over brown-rice
weight, so a lower figure means more polishing; it differs from the *ineffective* ratio, which
counts loss to cracking [7]. The brewing chain is **koji** (mould on steamed rice, about 36-45 hours),
**starter** (2-4 weeks), and the **main mash** built in three additions over 4 days then fermented
**18-32 days**, slowest and coldest for the most fragrant styles [13]. A yield of sake per kg of rice, and
a paddy yield for sake cultivars, were **not sourced** (requests filed). Whether the
polishing is two-sided (a floor set by law and an over-polish loss) is Entry 70's question.

**Finding 7 — japonica holds its grain on the plant; indica does not.** Japonica grains are hard to shed
because they form **no obvious abscission layer**, while indica forms a full or partial one and sheds
easily; one SNP explained **68.6%** of the shattering difference between indica and temperate japonica
[14]. The *qSH1* mutation removes the abscission layer almost entirely in temperate japonica, though
some japonica lines are moderate shatterers (Taipei 309) [14]. Holding the grain implies lower field loss and a wider harvest window than indica (an inference; no loss
figure sourced). Seed dormancy and pre-harvest sprouting in japonica were **not
sourced** (request filed).

**Finding 8 — a high-yield irrigated system outside Asia: California medium-grain.** About **95% of
California rice** is grown in the Sacramento Valley (Colusa, Sutter, Butte and Glenn dominant), and in
2023 over **94% of acreage was medium grain**; the Calrose japonica type was about 85% of the crop in an older
article [15]. The 2023 statewide yield estimate was **8,590 lb/acre** (2022: 8,770), above 10,000 lb/acre
is possible, and a yield-contest top figure was about 13,250 lb/acre [15]. That is about **9.6 t/ha** for the
statewide average (see Estimates), well above Japan's ~3.5 t/ha. The two are different measures (field
paddy against a national figure of unstated basis), so the gap is indicative only.

## Agronomic data

- **Life form / season:** Annual grass; temperate japonica is a single summer-season crop in the
  temperate zone and in California [15]; tropical japonica grows in the tropics (Finding 3) [2].
  Ratoon behaviour **Not sourced.**
- **Harvest pattern:** **Single grain harvest** (see `rice.md`); the grain stays on the plant better than
  indica's (Finding 7) [14].
- **Days/years to first bearing:** One season; a duration by cultivar group was **Not sourced.**
- **Climate zones:** The cool-temperate-to-subtropical rice subspecies, from Hokkaido and
  northeast China to California and the Mediterranean (Findings 3, 4, 8) [3][6][15]. A latitude or
  elevation limit and a minimum temperature figure beyond the booting-stage values were **Not sourced.**
- **Composition:** No japonica-specific proximate figures sourced (raw white rice record in `rice.md`).
  The distinguishing property is **structural**: *Wx^b* amylose of about 15-18%, soft sticky
  cooked texture (Finding 1) [2]; protein rises with nitrogen and lowers eating quality (Finding 2) [10].
- **Edibility:** Not raw; cooked after hulling and milling. Cooking-water guidance for Japanese
  short-grain is about **1:1.1-1.2 by volume** (a cooking-blog range, not a standard), with **5-10%
  less water for new-crop rice**; Wikipedia's looser 5:4 ratio disagrees; treat as weak [16].
- **Pollination:** Self-pollinating (see `rice.md`).
- **Photoperiod sensitivity:** **Not sourced** for japonica specifically (see `rice-indica.md`
  Finding 7 for the phase structure).
- **Yield:** Japan **3.54 t/ha** (2025/26, 10-year mean 3.34) [3]; California **8,590 lb/ac (~9.6 t/ha)**
  in 2023, ~8,000 lb/ac in a cool wet year, up to ~13,250 lb/ac in contest plots [15]; northeast China
  and world japonica t/ha **Not sourced.**
- **Water use:** Flooded paddy (see `rice.md` Finding 1); a japonica-specific figure was **Not sourced.**
- **Propagation:** **Seed**, inbred varieties. Nursery versus direct seeding **Not sourced** in detail.
- **Labor:** **Not sourced.**
- **Soil:** pH and salinity tolerance **Not sourced** for japonica (see `rice-indica.md` for the
  species-level salinity thresholds).
- **Storage (postharvest):** Dry grain at ~12-14% (see `rice.md` Finding 3). New-crop (*shinmai*) rice
  has softer tissue, absorbs water faster and needs less cooking water [16].
- **Establishment:** Carried from `rice.md`; **Not sourced** in detail.
- **Cultivars:** **Koshihikari** (Japan's leading cultivar, ~34% of area; heat-chalk-prone) and its
  relatives Hitomebore, Hinohikari, Akita Komachi, Nanatsuboshi [4][11]; **Hayayuki** and **Norin 20**
  (older Japanese cultivars with different booting-stage cold thresholds) [6]; **Nipponbare** (the
  reference genome japonica, no abscission layer) [14]; **Taipei 309** (moderate shatterer) [14];
  **Yamada Nishiki** (sake rice) [7]; **Calrose**-type medium grains in California [15]; current Hokkaido cultivars (e.g. Kirara397, Yumepirika) were **not researched**.
- **Weather response:** **Cold:** tolerant, but booting-stage sterility, with a 15-19 °C cultivar-set
  critical water temperature and deep-water protection (Finding 3) [6]. **Heat:** chalky grain above about
  26 °C daily in filling (Finding 2) [4]. **Frost as a quality event:** Not applicable. Drought: **Not
  sourced.**
- **Water regime:** **Flooded/paddy** (see `rice.md`), with **20 cm deep-water irrigation** as a cold-snap
  protection (Finding 3) [6].
- **Harvest stages / windows:** A single grain window (see `rice.md`); no competing organ sourced.
- **Soil biology:** Carried from `rice.md`.
- **Invasiveness / biosecurity:** Cultivated crop, not listed as invasive in this pass; weedy rice is
  the same species (`rice.md` Finding 5). Seed-import and quarantine rules were **Not sourced.**
- **Controlled environment:** **Not sourced.**

## Hazards

- **Chilling sterility at booting.** The main yield hazard of the cool-temperate zone (Finding 3) [6].
- **Heat chalk.** A quality, not a safety, hazard that cuts brown-rice grade (Finding 2) [4].
- **Cadmium.** Lower than indica on average but real in contaminated paddies; *OsNramp5* knock-out
  lowers it (Finding 5) [8]. No limit sourced.
- **Inorganic arsenic.** Lower than indica on average (`rice-indica.md` Finding 6); limits in `rice.md`.
- **Weedy rice, storage moulds, blast, methane.** Carried from `rice.md`; no japonica-specific severity
  data sourced.
- **Monoculture.** Most of Japan's crop traces to one cultivar (Finding 4) [11]; no outbreak data sourced.

## Uses and processing

- **Chain (table rice):** paddy → **dried** to ~14% (`rice.md` Finding 3) → **hulled** → **polished**
  (about **8%** of the kernel removed for table rice) [7] → **cooked** at about 1:1.1-1.2 water by volume [16].
  Generic milling fractions are in `rice.md` and `rice-indica.md`; **no japonica-specific head-rice or
  milled-rice yield was sourced.**
- **Chain (sake):** paddy → hulled → **polished** (33% removed on average; at least 40% for *ginjo*,
  50% for *daiginjo*) [7] → washed and **steamed** (about an hour in a *koshiki*) → **koji** (36-45 h) and
  starter (2-4 weeks) → **main mash** (4-day three-stage build, then 18-32 days) [13] → pressed sake. Mass
  yield and spoilage deadline per step were **not sourced** (request filed).
- **Chain (seed):** inbred seed held back from harvest; details **Not sourced.**
- **Not otherwise detailed here:** rice bran and oil, husk and straw, flour, rice vinegar, *mirin*,
  rice cakes (*mochi* is from glutinous rice, see `rice_glutinous`), distilled rice spirit, noodles, feed.

### Religious / ritual use

- **Shinto — rice as the central offering to the *kami*, customary:** japonica is the Japanese crop, and
  the offering and *sake* libation are tied to it (see `rice.md` Religious block and its source 12). That
  the offering requires the japonica type specifically was **not sourced.**
- **Other traditions:** Hindu *akshata* and Passover *kitniyot* are carried at species level in
  `rice.md`; no japonica-specific rule found.

## Open research questions

- **Japonica yield and area by region** (northeast China, Korea, Japan by basis), and the FAOSTAT
  series. Only Japan, California and a 2005 share were found. Request filed.
- **Sake-rice agronomy and brewing mass balance**: paddy yield, sake per kg of rice, and the spoilage limits for
  soaked and steamed rice. Request filed.
- **Cold tolerance numbers for current cultivars** (Kirara397, Yumepirika) and a current deep-water
  recommendation; the booting thresholds found are for older cultivars. Request filed.
- **Whether Arborio and Carnaroli belong to japonica**, and Italian area and yield by class. Not
  confirmed; Italian trade data only reached snippet depth.
- **Seed dormancy and pre-harvest sprouting** in japonica were not found.
- **Cadmium limits for rice** (Codex, EU, China, Japan) and how they apply by subspecies. Not sourced.
- **Photoperiod, duration, salinity and pH** for japonica were not sourced.
- **Decisions needed:** (none open: `rice_tropical_japonica`, `rice_sake`, `rice_risotto` and `rice_bomba` are now researched).
- **Source conflicts:** japonica's world share (8.8% area / 14.2% output [3] against ~10% of trade in
  `rice-indica.md`), and cooking-water ratio (1:1.1-1.2 against 5:4) [16]; both unresolved.

## Estimates and derivations

**California statewide yield, ~9.6 t/ha.** Input: 8,590 lb/acre [15]. 8,590 × 0.45359 kg/lb = 3,896 kg per
acre; ÷ 0.404686 ha/acre = **9,628 kg/ha ≈ 9.6 t/ha**. The 8,000 lb/acre cool-year figure converts the same
way to ≈ 8.97 t/ha, and the 13,250 lb/acre contest figure to ≈ 14.9 t/ha. The basis (paddy at standard moisture) was assumed from
extension usage, not stated in the snippet.

**Sake polishing ratio from the "removed" figures, 67% / 92% / 60% / 50%.** Inputs: 33% removed on average
for sake rice and 8% for table rice [7]; ginjo ≥ 40% and daiginjo ≥ 50% removed [7]. Polishing ratio = 100 −
percent removed, so the average sake ratio is **67%**, table rice **92%**, ginjo at most **60%**, and
daiginjo at most **50%**. The NTA's "nearly 65% removed" for ginjo rice would be ~35% remaining and is
read as an extreme example, not the legal floor (the two NTA statements are not reconciled).

## Sources

[1] Taxonomy and scope: the `rice.md` sources (FAO-based production lists, genomic studies) and the Wikipedia
"Japonica rice" entry. Supplied: placement as an *O. sativa* subspecies, short-to-medium grain, temperate
and tropical range. Accessed 2026-12-17, search snippets only.

[2] *Wx* alleles and subgroups: PMC10935340, PMC4785008, a *Theoretical and Applied Genetics* 2025 paper, a
*Breeding Science* study, a *Rice* 2017 article (Hokkaido University repository) and PMC5328889, PMC8252478,
PMC5902675. Supplied: *Wx^a*/*Wx^b*/*wx* amylose classes, *Wx^b* at 15-18% in japonica, two SNPs separating temperate
and tropical japonica, *Wx^in* in aromatic and tropical japonica, geographic split, and the cold-tolerant
japonica group against cold-sensitive indica. Accessed 2026-12-17, search snippets only.

[3] Share, China and Japan figures: a corpora-hosted government document (Fang 2005 shares; Crook et al.
northeast China area), FAO Y4347E and T0567E, USDA FAS "Production - Japan" (yield 3.54 t/ha, 10-year mean 3.34,
~1.5 Mha) and the Wikipedia "Rice production in Japan" entry. Accessed 2026-12-17, search snippets only; the
share figure is from 2005 and one of the sources is undated.

[4] Heat and chalk: *Japanese Journal of Crop Science* papers (Fukushima Koshihikari/Hitomebore, Niigata 2023
shading), PMC6081304 (*Breeding Science*, *Sus3* and *Apq1*), a Kyoto University *flo11-2* paper and a NARO
FFTC report. Supplied: chalk types, the days-8-27 window, the ~26 °C filling threshold, Koshihikari against
Hitomebore, and the shading result. Accessed 2026-12-17, search snippets only.

[5] Cold genetics: a 2025/26 PMC study on cold stress in aus and tropical japonica (PMC12819804) and the
Frontiers and *Rice* cold-tolerance papers in the same search. Supplied: polygenic cold tolerance with
small-effect genes. Accessed 2026-12-17, search snippets only.

[6] Cool-summer sterility: *Japanese Journal of Crop Science* and *JARQ* papers (booting-stage water
temperature, deep water, Hokkaido 1986-87 sterility and protein, 1993 Tohoku loss), a JIRCAS proceedings
paper and an Iwate University paper. Supplied: 15-17 °C and 17-19 °C critical temperatures for two cultivars,
the 20 cm deep-water result, pollen mechanism, the 44% yield fall and "accelerated cool summer damage".
Accessed 2026-12-17, search snippets only; mostly older papers on older cultivars.

[7] Sake rice: nippon.com articles (Yamada Nishiki; 33% against 8% polishing), the Nada-ken *seimai buai*
definition, Sake Times, GuildSomm and an NTA brewing document. Supplied: the polishing figures, *ginjo* and
*daiginjo* floors, Yamada Nishiki's role, and that ~1% of Japan's rice is sake rice. Accessed 2026-12-17,
search snippets only; no yield per hectare found.

[8] Cadmium: PMC6249348 (GWAS), PMC5663754, a *Scientific Reports* 2017 paper, a *Rice* 2018 paper, PMC6561962
and PMC3192999. Supplied: lower Cd in japonica than indica, the indica > temperate japonica > tropical
japonica ordering, the *OsNramp5* knock-out result (<0.05 against 0.33-2.90 mg/kg) and the other genes.
Accessed 2026-12-17, search snippets only; single-population studies.

[9] Italian rice: the Ente Risi *RiceNews* of January 2026, Il Sole 24 Ore reports, an S&P Global report,
PMC10796725 (variety table) and FAO Y4347E. Supplied: Arborio and Carnaroli as long-A risotto types and recent
area trends. Accessed 2026-12-17, search snippets only; subspecies placement not confirmed.

[10] Nitrogen, protein and taste: a *Rice* 2022 paper (s12284-022-00561-9), PMC7760565, PMC8622839,
PMC9407410, MDPI *Agronomy* and *Plants* papers and a Frontiers 2025 paper. Supplied: nitrogen raising protein
and lowering taste and amylose, and the low-amylose (8-12%) softness. Accessed 2026-12-17, search snippets
only; Chinese field studies, and the review notes conflicting results.

[11] Koshihikari share: NARO 2019 data, a *Rice* 2018 article (s12284-018-0207-4), Wikipedia "Koshihikari", a
Japan Government Online feature and nippon.com. Supplied: 33.9% (2019) and ~36.2% (2016) of area, the five
Koshihikari-related varieties, and the post-2005 decline. Accessed 2026-12-17, search snippets only.

[12] Japan's rice policy and 2024 shortage: RIETI, the Crawford School (ANU), East Asia Forum, nippon.com, CSIS
and Asia Pacific Foundation analyses. Supplied: the acreage-reduction policy since 1970-71, the +48% price
index for September 2024, the contested causes, and the 1.31-1.43 Mha area range. Accessed 2026-12-17, search
snippets only; analyses, not statistics.

[13] Sake brewing process: a Ministry of Land (MLIT) sake-brewing document, the NTA brewing manual, the
Difford's Guide and Sake World process pages and a Japan government feature. Supplied: koji 36-45 h, starter 2-4
weeks, the three-addition mash over 4 days, main mash 18-32 days, steaming about an hour. Accessed 2026-12-17,
search snippets only; no mass yield found.

[14] Shattering: PMC6918406, PMC11769592, PMC3336138, PMC4154608, PMC6211083, PMC10689197, a *Genes & Genetic
Systems* paper and a *Breeding Science* paper. Supplied: no abscission layer in japonica against a full or
partial one in indica, the *sh4* and *qSH1* roles, the 68.6% SNP result, and Taipei 309 as an exception.
Accessed 2026-12-17, search snippets only; one study disputes the *sh4* story.

[15] California rice: UC Rice agronomy site (2023 progress report, yield contest), a CDFA fertilization guideline,
UC ANR blog posts, USDA NASS county estimates and Farm Progress. Supplied: 95% Sacramento Valley, the leading
counties, >94% medium grain in 2023, Calrose ~85% in an older article, 8,590 and 8,770 lb/acre, ~8,000 in a
cool wet year, 13,250 lb/acre top contest figure. Accessed 2026-12-17, search snippets only.

[16] Cooking: Just One Cookbook, Tiger Corporation, mai-rice.com, a DPI NSW Koshihikari growing guide, an AGRIS
water-ratio study and Wikipedia "Japanese rice". Supplied: 1:1.1-1.2 volume ratios, new-crop rice needing less
water, and the conflicting 5:4 ratio. Accessed 2026-12-17, search snippets only; mostly cooking blogs, so weak.
