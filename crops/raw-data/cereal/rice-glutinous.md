# Glutinous rice (*Oryza sativa* var. *glutinosa*)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-glutinous.md`
**Researched:** 2026-12-17

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Oryza sativa* L. var. *glutinosa* (Poaceae) — **glutinous rice**, also called **sticky rice**, **waxy rice**,
*mochigome* (Japan) and *khao niao* (Thailand, Laos). "Glutinous" refers to the glue-like texture, not to gluten:
the grain has none. This is the `rice_glutinous` row, a child of the umbrella **`rice`** row (`rice.md`). The
shared biology (flooded paddy, drying limits, weedy rice, arsenic, the paddy-brown-white chain) is in `rice.md`;
the two subspecies contrasts are in `rice-indica.md` and `rice-japonica.md`. **This doc covers only what is
specific to the glutinous (waxy) type.**

- **It is a trait class, not a subspecies.** Glutinous is set by one gene, *Waxy* (*Wx*), and occurs inside
  temperate japonica, tropical japonica and indica [1][2]. The row is therefore a cross-cutting
  **starch-type** row, and its cultivars sit in other rows' subspecies as well. This overlap is the reason
  to keep it as one row (a product class with its own end uses, geography and seed rules), and is flagged
  here, not resolved.
- **Genetic origin.** A study of 105 landraces found the splice-site mutation has a **single origin**, probably
  in **Southeast Asia** (upland mainland Southeast Asia), and then spread [3]. Another account says it arose in
  temperate japonica, where it is far more common, and moved into tropical japonica and indica by gene flow [3];
  a 2,108-accession study agrees on japonica first, then introgression into indica [4]. The two accounts
  conflict on the starting population and are left unresolved. Glutinous rice is strongly tied to the
  upland farming of the **Kra-Dai-speaking peoples** of mainland Southeast Asia [3].
- **Two different causal mutations are quoted.** Some sources give a **23-bp insertion in exon 2** that ends
  translation early [1][2]; Olsen and Purugganan describe an **intron-1 splice-donor** mutation [3]. They are
  probably different alleles in different germplasm; not reconciled here.
- **Not covered:** `rice_aromatic` (some aromatic rices are also waxy, e.g. Thai RD6, below; overlap flagged
  in `rice-indica.md`), `rice_pigmented` (non-waxy red and black bran; black glutinous rice is `rice_glutinous_black`, `rice-glutinous-black.md`), `rice_sake`
  (some sake brewing uses glutinous rice for specific steps; not sourced) and **Job's tears** (*Coix*), which
  also has waxy forms (a different genus, not a rice row).
- **Newly proposed rows (not researched this pass):**
  - **`rice_glutinous_black`** — pigmented waxy rice (e.g. Khao Niew Dam, a Thai black glutinous rice named
    in a Chiang Mai highland-lowland study [5]); gate passed and researched 2026-12-18 in
    `rice-glutinous-black.md` (whole-grain-only product, pigment lost in milling and cooking, own markets).
  - **`mochi`/`glutinous_rice_flour` as a commodity** is *not* a crop row; it is a product (see Uses).
- **Cross-links:** `rice_japonica` (many Japanese and Chinese glutinous cultivars are japonica-type),
  `rice_indica`, `rice_upland` (glutinous rice is a major upland type in Laos and northern Thailand [6]),
  `rice_aromatic`.

## Research findings

**Finding 1 — the structural trait: a null *Wx* allele removes amylose, leaving almost pure amylopectin.**
*Wx* encodes **granule-bound starch synthase I (GBSSI)**, the enzyme that makes amylose in the endosperm [1].
The *wx* null allele gives non-functional GBSSI and apparent amylose below **2%**, so the starch is almost
entirely amylopectin [1][2]. Compare the *Wx^a* (high, ~25-30%, common in indica) and *Wx^b* (lower, typical
japonica) classes in `rice-japonica.md` Finding 1 [1]. Classes by amylose are glutinous (<2%), low, intermediate
and high (>25%) [1]. These are **apparent** amylose values, measured colorimetrically; one Thai waxy
starch was measured at **6.5%** by the Juliano method, so "0%" is an idealisation [7]. This is an Entry 52
**structural-trait** effect: the starch class, not an amount, decides what the grain is for. CRISPR
knock-out of *Wx* has turned two non-glutinous varieties into glutinous ones, and base editing of *Wx* has made
lines at about **1.4% amylose** and lines at intermediate values [1].

**Finding 2 — the cooked grain is cohesive and sticky, and it hardens quickly when it cools.** Glutinous
rice is steamed, not boiled in a pot, after a **soak**: Thai-style guidance is **at least 4 hours and up to 8 hours**
at room temperature (one recipe says at least 8 or overnight), then steaming for about **15 minutes, then
15-20 minutes more** until translucent (another source says 20-30 minutes in all) [8]. The traditional Thai
route is a bamboo basket after an overnight soak [8]. Pounding the steamed grain makes **mochi** (Japan),
and the rice is chosen for tensile strength and compressibility [9]. Cooled mochi **hardens**: the
rate is set by the **amylopectin chain-length profile**. Slow-hardening types have more short chains
(lower gelatinisation temperature, slower cake hardening); in a 2023 study fast-hardening waxy accessions had
fewer short A chains (DP 6-12) and more long B3 chains (DP 37 or more) [10]. Hardening also rose with
**warmer grain-filling temperature**, and Hokkaido glutinous types from the coldest zone harden slowly and suit
sweets and *okowa* (steamed rice) [11]. So a waxy rice has **an internal quality axis (hardening rate)** set by
fine starch structure and by the growing season, even though all waxy types share near-zero amylose. Waxy
starch retrogrades less than non-waxy starch in general, but some waxy varieties retrograde faster than
expected, for reasons not settled [10]. A figure for the cooked-to-raw mass ratio was **not sourced**.

**Finding 3 — the staple of a region, not a niche: Laos and the Thai northeast.** Laos and Thailand are
the only countries where glutinous rice is the **main staple** [12]. In Laos it is **about 79% of milled rice
output** in 2013-era data, and other sources say **more than 90%** or **about 85%** [6][12]; Lao intake is about
**171 kg per person per year**, the highest reported, and 125-155 kg in northern and northeast Thailand [12].
Thailand grew glutinous rice on about **3.17 Mha** with **7-7.5 Mt** output and exported about **7%** of it;
the **Northeast is ~84% of the area**, the North ~15%, and Northeast glutinous rice is largely **rainfed** with
poor soil and subsistence farming keeping yield low [12][13]. **Yield:** Thailand **2.32 t/ha**, Laos **~3.5 t/ha**
(2013-era presentation figures, paddy basis not stated) [13]. Elsewhere glutinous rice is a minority crop;
UNCTAD (cited in `rice-indica.md`) puts it at about **10% of trade**. Figures are dated (about 2013) and
partly from slide decks, so treat them as indicative.

**Finding 4 — the grain has a market built on feed-the-brewery demand.** Glutinous rice is traded mostly as an
**input to alcohol**: China is the major importer from Thailand and Vietnam, mainly for liquor and rice-wine
production [12]. Vietnam is the largest exporter to China, which takes **more than 60%** of its exports (a 2022
report), and a February 2026 S&P Global item says Myanmar, Vietnam and Thailand lead China's supply and that
Chinese buyers want more Vietnamese **glutinous broken rice** [14]. Broken grain does not matter for brewing
as it does for table rice, so the trade splits the same crop into **whole-grain table** and **broken-grain
brewing** grades (inferred from the broken-rice demand; the grading rule was not sourced). Indicative
wholesale prices were about 0.68 USD/kg (Thailand), 0.86 (China) and 2.76 (South Korea) in October 2025 from
a trade aggregator [14]. Zongzi, *tteok* and mochi demand figures were **not sourced**.

**Finding 5 — seed purity: an outcrossed non-waxy grain shows up in the waxy crop.** Non-waxy endosperm is
dominant over waxy, so a grain on a glutinous plant fertilised by a non-glutinous neighbour is a visible
off-type in the next generation, and a mixed lot loses its glutinous identity [15][16]. In Japanese
field trials, glutinous rice planted downwind of non-glutinous rice at 2-600 m showed outcrossing of **1.136%,
0.529%, 0.068% and 0.024%** in 2006 and **0.084, 0.023, 0.012, 0.035%** in 2007 (distance order: nearest
first), falling with distance but not strictly; higher outcrossing went with sterile plants after cool
booting [15]. A five-year purple-grain/glutinous study found outcrossing when donor and recipient heading dates
differed by **11 days or less**, and none at **13 days or more** [16]. So the controls are **distance and
flowering date**. No official **isolation distance** for waxy seed, and no purity threshold, was found. An
analogous waxy crop (Job's tears) crossed at 25-35% in rows 70 cm apart, showing how strongly spacing matters
[15]. This is the "isolation between rows" of Entry 23, here set by a *recessive* product trait.

**Finding 6 — grain quality: milling and chalk respond to *Waxy*, and heat worsens it.** *Waxy* alters
starch-granule structure and how the grain swells with moisture, and is an important factor in **grain
fissure resistance and head-rice yield** [17]. High grain-filling temperature increases chalkiness and cuts
milling quality and yield, and the effect of the *Wx* genotype on chalkiness depends on the environment and on
shading [17][18]. No direct head-rice comparison between glutinous and non-glutinous lines was found; one
CRISPR study treats *SD1* as the main yield-potential gene and *Wx* as the main quality gene, and edited both
in a glutinous cultivar to combine a short plant with a glutinous grain [19].

**Finding 7 — breeding history: Thailand's RD6 and its blast problem.** **RD6**, the most popular Thai and
Lao glutinous rice, was made by **radiation (mutation) breeding from Khao Dawk Mali 105** (a non-glutinous
jasmine-type rice), is grown mostly in the Northeast, and is valued for soft sticky texture and fragrance, but is
**susceptible to blast and bacterial blight**; disease-resistant near-isogenic lines have been bred [5][20].
Farmers often **grow glutinous rice for the household and Hom Mali (jasmine) for cash** side by side [5].
In Laos, traditional **tropical japonica glutinous** types are preferred on fertile upland soil; one study of
22 traditional glutinous varieties across nine sites found well-adapted, high-yielding lowland types, and
**87%** (inside the main plains) and **67%** (outside) of surveyed farmers grew improved glutinous
varieties [6]. Upland yields in Laos range from **nothing to 4 t/ha**, with drought, sandy infertile soil, flash
floods, blast, leaf blight and brown spot as the constraints [6].

**Finding 8 — Japan's Hokkaido cold-tolerant glutinous types.** Hokkaido breeds glutinous cultivars with strong
**cool-weather tolerance at booting and flowering** (e.g. 'Kitafuku mochi', 'Kitayuki mochi') and low
hardening speed [11][21]. This carries the booting-stage chilling issue in `rice-japonica.md` Finding 3 into the
glutinous class; the cultivar thresholds were **not sourced**.

## Agronomic data

- **Life form / season:** Annual grass; wet-season rainfed crop in the Thai Northeast and Laos, irrigated or
  upland elsewhere [6][13]. Ratoon behaviour **Not sourced.**
- **Harvest pattern:** **Single grain harvest** (see `rice.md`).
- **Days/years to first bearing:** One season; maturity by cultivar **Not sourced.**
- **Climate zones:** From Hokkaido (cool-tolerant glutinous cultivars) to tropical upland and lowland
  Southeast Asia (Findings 3, 7, 8) [6][11]. Elevation and temperature limits beyond booting-stage cold
  were **Not sourced.**
- **Composition:** Apparent amylose **below 2%** in glutinous types (6.5% by one method for a Thai waxy
  starch), essentially all amylopectin; the **structural** property is the null *Wx* allele and the
  amylopectin chain-length profile that sets hardening speed (Findings 1, 2) [1][7][10]. Proximate figures
  (protein, kcal) **Not sourced** for glutinous types; the raw-rice record in `rice.md` is the nearest value.
- **Edibility:** Not raw; **soaked and steamed** (Finding 2), or pounded into cake, or milled to flour [8][9].
- **Pollination:** Self-pollinating, but outcrossing from non-waxy neighbours happens at 0.02-1.1% over 2-600 m
  and is a **purity** problem (Finding 5) [15][16].
- **Photoperiod sensitivity:** **Not sourced** for glutinous types (see `rice-indica.md` Finding 7).
- **Yield:** Thailand **2.32 t/ha**, Laos **~3.5 t/ha** (2013-era, basis not stated) [13]; Lao upland **0-4 t/ha**
  [6]. Japan and China glutinous yields **Not sourced.**
- **Water use:** Flooded paddy in lowlands, rainfed upland in Laos and northern Thailand (see `rice.md`); a
  glutinous-specific figure **Not sourced.**
- **Propagation:** **Seed**, inbred. Seed purity depends on isolation distance and heading date (Finding 5)
  [15][16]. Nursery versus direct seeding **Not sourced.**
- **Labor:** **Not sourced.** Mochi pounding is hand-intensive in tradition, but no labour figure was found.
- **Soil:** Upland Lao conditions are sandy and infertile [6]; pH and salinity **Not sourced.**
- **Storage (postharvest):** Paddy at ~12-14% (see `rice.md`). The **cooked product** perishes: homemade
  mochi keeps about **3-5 days** fresh or 7-10 days refrigerated, and freezing extends life to months; these
  are commercial blogs, so weak [22]. Flour storage and freeze-thaw behaviour **not sourced.**
- **Establishment:** Carried from `rice.md`; **Not sourced** in detail.
- **Cultivars:** **RD6** (Thailand; mutation from KDML105; blast-susceptible) [5][20]; **Khao Niew Dam**
  (Thai black glutinous) [5]; traditional tropical japonica glutinous types of Laos [6]; **Himenomochi** (Japan,
  recipient in the outcrossing study) [16]; Hokkaido **Kitafuku mochi** and **Kitayuki mochi** [21]. A Hong
  Kong or Chinese cultivar list was **not researched.**
- **Weather response:** **Cold:** booting-stage tolerance bred into Hokkaido types (Finding 8) [21]. **Heat:**
  raises chalk and hardening speed (Findings 2, 6) [11][17]. Drought is the main upland constraint in Laos
  (Finding 7) [6]. **Frost as a quality event:** Not applicable.
- **Water regime:** Both **flooded lowland** and **rainfed upland** are used (Findings 3, 7) [6][13].
- **Harvest stages / windows:** A single grain window; no competing organ sourced.
- **Soil biology:** Carried from `rice.md`; **Not sourced.**
- **Invasiveness / biosecurity:** Cultivated crop, not listed as invasive in this pass; weedy rice is the same
  species (`rice.md` Finding 5). Seed-import rules **Not sourced.**
- **Controlled environment:** **Not sourced.**

## Hazards

- **Choking on mochi (a product-form hazard, not a toxin).** Mochi deaths recur every New Year in Japan;
  reports describe elderly victims, a Tokyo series of **482 hospitalisations over five years**, and fire and
  police advice to cut the cake very small and eat in company [23]. The cause is the cohesive, elastic cake
  texture (Finding 2) plus age-related low saliva; this is an inference from news reports, not a medical source.
  It sits with Entry 61 (hazards outside the toxin classes).
- **Mould on fresh cooked product.** Fresh mochi spoils in days (Storage) [22]; no water-activity or pH data.
- **Blast and bacterial blight on RD6** (Finding 7) [20]; no severity data.
- **Seed contamination by non-waxy pollen** (Finding 5) [15][16]; a quality, not a safety, hazard.
- **Arsenic, cadmium, weedy rice, methane:** carried from `rice.md`, `rice-indica.md`, `rice-japonica.md`; no
  glutinous-specific figures sourced.

## Uses and processing

- **Chain (steamed sticky rice):** paddy → hulled and milled (`rice.md`) → **soaked** 4-8 h (up to overnight) →
  **steamed** about 30-50 min (15 + 15-20 min, or 20-30 min in all) → eaten as-is or shaped [8]. Cooked yield and
  spoilage deadline were **not sourced** (request filed).
- **Chain (mochi):** polished glutinous rice → soaked overnight → steamed → **pounded** (*mochitsuki*) →
  shaped; filled types (*daifuku*) exist [9][23]. Pounded cake keeps 3-5 days fresh, frozen for months [22]. Mass
  yield **not sourced.**
- **Chain (flour):** *mochiko* and *shiratamako* are milled from *mochigome* [9]. Milling yield and freeze-thaw
  performance **not sourced** (the search found no syneresis or freeze-thaw data).
- **Chain (brewing):** whole and broken grain → rice wine and liquor; **China is the main importer** for this
  [12][14]. A mass yield per kg of grain, and the specific wines (huangjiu, *makgeolli*), were **not sourced.**
  Koji and sake steps are in `rice-japonica.md`.
- **Chain (seed):** inbred seed held back, kept pure by isolation (Finding 5) [15][16].
- **Not otherwise detailed here:** Chinese *zongzi*, Korean *tteok*, Thai mango sticky rice, Lao
  *khao niao* eating customs, Burmese *htamane*, and use as a thickener or binder; real end uses with no
  sourced process data.

### Religious / ritual use

- **Shinto and Buddhist offering, Japan — *kagami mochi*, customary:** a round, flat stacked rice cake is offered to
  Shinto and Buddhist deities at the **New Year**, and the ritual breaking and eating of it, **kagami biraki**, is
  held on **11 January** [24]. It is made from glutinous rice, so the ritual requires the waxy type (the
  requirement is the cake's material, not a stated rule). Mochi pounding is a New Year custom (*mochitsuki*) [9][24].
- **Thailand — Tenth Lunar Month festival (*Sat Duean Sip*):** a south-Thai Buddhist merit festival; a glutinous
  rice link was **not sourced** in this pass (the search returned only the festival name) [24].
- **Other traditions:** Lao, Hmong, Chinese and Korean festival use is likely but **not sourced**; the
  Laotian Buddhist legend of the origin of glutinous rice (about 1,100 years ago) and Chinese folklore (over 2,000
  years) are origin stories, not rules [3].

## Open research questions

- **Glutinous yield and area by country** (China, Japan, Korea, Vietnam, Myanmar) and a current Thai/Lao
  series; the Thai and Lao figures are about 2013. Request filed.
- **Processing mass balances:** cooked-to-raw ratio, mochi and flour yields, and brewing yield per kg;
  plus spoilage deadlines. Request filed.
- **Seed isolation standard** for waxy rice (distance, purity limit). Request filed.
- **Waxy flour behaviour:** freeze-thaw stability and syneresis. Not found.
- **Which causal allele(s)** (23-bp exon-2 insertion against intron-1 splice-donor) apply to which
  germplasm, and whether origin was Southeast Asian uplands or temperate japonica. Unresolved [3][4].
- **Share of the world's glutinous crop in each subspecies** and whether `rice_glutinous` should overlap them.
- **Hardening-rate classes** and a standard test; the chain-length studies are cultivar-level [10].
- **Thai Tenth Lunar Month and Chinese/Korean festival use** of glutinous rice not sourced.
- **Decisions needed:** none; `rice_glutinous_black` is researched (`rice-glutinous-black.md`).
- **Source conflicts:** Laos's glutinous share (79%, ~85%, >90%) [6][12]; the two mutation descriptions [1][3];
  mochi shelf life (3-5 days against 7-10 days) [22]; all unresolved.

## Estimates and derivations

**Glutinous share of Thai milled output, ~16%.** Not derived by us: quoted from a 2013-era presentation (15.7%)
[13]. It is a share of milled output, not of area. The area figure (3.17 Mha) is a separate source [12]; the
two are not reconciled. A current Office of Agricultural Economics series would replace it.

**Thai glutinous output cross-check, 3.17 Mha × 2.32 t/ha ≈ 7.35 Mt.** Inputs: area 3.17 Mha [12] and yield
2.32 t/ha [13]. 3.17 × 2.32 = 7.35 Mt, inside the quoted **7-7.5 Mt** [12], so the three figures agree on a
paddy basis (assumed, not stated). Range 7.0-7.5 Mt.

## Sources

[1] *Wx* gene and amylose classes: PMC5938116, PMC7769246 (base editing of *Wx*), PMC8056923, PMC5902675,
PMC8252478, PMC8727654, PMC11171567 and PubMed 31181338 (the *Wx^lv* ancestral allele). Supplied: GBSSI makes amylose,
the glutinous allele *wx* with a 23-bp exon-2 insertion, amylose <2%, class thresholds, *Wx^a* at 25-30%, *Wx^b*
in japonica, the CRISPR and base-editing results (down to ~1.4%). Accessed 2026-12-17, search snippets only.

[2] *Wx* alleles and subspecies distribution: the same PMC set plus a 2025 *Theoretical and Applied Genetics*
paper cited in `rice-japonica.md` source 2. Supplied: waxy alleles occurring in japonica and indica. Accessed
2026-12-17, search snippets only.

[3] Origin: Olsen and Purugganan 2002, *Genetics* (PMC1462305), a Wikipedia "Glutinous rice" entry, an NC State
press release (ScienceDaily and EurekAlert copies), a Fuller and Castillo UCL draft chapter and Newswise. Supplied:
single origin of the splice-donor mutation, Southeast Asian upland origin, the competing temperate-japonica
account, the Kra-Dai association, and the Lao and Chinese origin legends. Accessed 2026-12-17, search snippets only.

[4] Genome-wide origin study: PMC9066796 and PubMed 35508973 (2,108 accessions). Supplied: waxy haplotypes arose
in japonica or from wild rice, then introgressed into indica. Accessed 2026-12-17, search snippets only.

[5] Thai cultivars: BIOTEC RD6 page, a Thai agricultural research paper (li01.tci-thaijo.org), the Chiang Mai
highland and lowland rice study, and Thai Agricultural Research items. Supplied: RD6 origin, popularity, blast and
blight susceptibility, Khao Niew Dam, and household-glutinous versus cash-jasmine growing. Accessed 2026-12-17,
search snippets only.

[6] Laos: an ACIAR report, a southern-Laos upland adaptation study (Adelaide digital library), FAO Y4347E, a
Cambridge Core paper, IRRI Rice Today, JIRCAS JARQ 51(4) and a Kasetsart journal paper. Supplied: >90% / ~85%
glutinous share, tropical japonica glutinous preference, 22 varieties across nine sites, 87% and 67% improved-variety
use, upland yields 0-4 t/ha, and the upland constraints. Accessed 2026-12-17, search snippets only.

[7] Waxy starch amylose measurement: a Thai waxy starch paper (Juliano method, 6.49 g/100 g) and the Thai
glutinous-rice texture evaluation (Kasetsart). Supplied: the non-zero measured value. Accessed 2026-12-17, search
snippets only.

[8] Cooking: America's Test Kitchen Thai-style sticky rice, Food Network Kitchen, SBS, a spice-blog page, and a Korean
food-science paper (koreascience.kr). Supplied: 4-8 h and overnight soaks, 15 + 15-20 min and 20-30 min
steaming, bamboo basket. Accessed 2026-12-17, search snippets only; mostly recipe sites, so weak.

[9] Mochi: a mochi shelf-life and processing set (Bokksu, The Daily Meal and others), Wikipedia "Duek" and a
Japanese refrigeration journal (*Trans. JSRAE* 35(3)). Supplied: *mochitsuki*, soak and steam, *mochiko* and
*shiratamako* from *mochigome*, and rice chosen for tensile strength. Accessed 2026-12-17, search snippets only.

[10] Hardening and chain length: *Plant Production Science* 5(1):45, a *Cereal Chemistry* 2002 paper, a 2023 *Int. J. Food
Properties* paper, PMC6392851, PMC4745534 (waxy starch gel near Tg) and a CiNii record. Supplied: short-chain
share and hardening rate, A and B3 chain results, exterior chain length and retrogradation, and waxy starch
retrogradation caveats. Accessed 2026-12-17, search snippets only.

[11] Hokkaido glutinous quality: a 2022 *Liang you shipin ke-ji* item (DOAJ), *Japanese Journal of Crop Science*
78(1):50 and AGRIS "Breeding for High Quality Glutinous Rice in Hokkaido". Supplied: slow hardening in the coldest
zone, suitability for sweets and *okowa*, and higher hardenability with warmer grain filling. Accessed 2026-12-17,
search snippets only.

[12] Production, consumption and trade: Open Access Government, the Kyoto University repository and Mekong Journal
(TCI-Thaijo) papers, FAO Y4347E and Tridge. Supplied: Laos and Thailand as staple users, 171 kg per person, 125-155
kg in the Thai north and northeast, 3.17 Mha and 7-7.5 Mt, 7% exported, and China's import for alcohol. Accessed
2026-12-17, search snippets only.

[13] Thai and Lao statistics: two Somporn Isvilanonda slide decks (2013 and 2015) and the Kasetsart "Chasing
climate-ready glutinous rice" article. Supplied: the 84% Northeast and 15% North area split, 2.32 t/ha
(Thailand), ~3.5 t/ha and 0.86 Mha, 3.02 Mt and 78.7% share (Laos), 15.7% of Thai milled output, and rainfed
Northeast culture. Accessed 2026-12-17, search snippets only; dated and from presentations.

[14] Trade: S&P Global (April 2025 and February 2026 items), VietnamPlus and Vietnam Chamber-of-commerce news reports
on glutinous exports to China, Tridge price pages and USDA ERS trade pages. Supplied:
Vietnam's >60% China share, Myanmar/Vietnam/Thailand supply lead, demand for glutinous broken rice, and the
October 2025 indicative prices. Accessed 2026-12-17, search snippets only; aggregator prices are weak.

[15] Outcrossing distance: Tanno et al., *Japanese Journal of Crop Science* 80(1):49, PMC5010311, a Hokkaido
University series and a *Breeding Science* 2023 Job's-tears paper (73(4)). Supplied: the 2-600 m outcrossing
rates, the link to cool-booting sterility, and the Job's tears 25-35% analogue and dominance logic. Accessed
2026-12-17, search snippets only.

[16] Heading-date window: *Breeding Science* 59(2):195 (Okunomurasaki and Himenomochi). Supplied: outcrossing at 11
days or less of heading difference and none at 13 days or more, and the wind and overlap link. Accessed 2026-12-17,
search snippets only.

[17] *Waxy* and milling: PMC9629786 (GWAS for fissure resistance and head-rice yield), PMC9355397 and PubMed 36964899.
Supplied: *Waxy*'s effect on head-rice yield through granule structure, heat increasing chalk and cutting milling
quality, and environment-dependent *Wx* effects on chalk. Accessed 2026-12-17, search snippets only; indica-heavy
evidence.

[18] Shading and *Wx* alleles: PubMed 36964899 and the same PMC9355397 item. Supplied: different alleles respond
differently to shading. Accessed 2026-12-17, search snippets only.

[19] SD1 and Wx editing: PMC10904601. Supplied: a glutinous cultivar edited for a short plant, with *SD1* as the yield
gene and *Wx* the quality gene. Accessed 2026-12-17, search snippets only.

[20] RD6 disease resistance: an NSTDA open-archive paper on RD6 near-isogenic lines under Northeast field infection
and *Rice* s12284-018-0212-7. Supplied: blast and blight susceptibility and bred resistant lines. Accessed
2026-12-17, search snippets only.

[21] Hokkaido cultivars: AGRIS records for 'Kitafuku mochi' and 'Kitayuki mochi'. Supplied: strong cool-weather
tolerance at booting and flowering. Accessed 2026-12-17, search snippets only.

[22] Mochi shelf life: Bokksu, The Daily Meal, Mashed, Kimecopak, Food52 and related blogs. Supplied: 3-5 days fresh
or 7-10 days refrigerated, months frozen, and the mould risk. Accessed 2026-12-17, search snippets only; commercial
blogs, so weak and conflicting.

[23] Choking: CBS News, TIME, UPI, Global News and AOL reports (2015-2026). Supplied: recurring New Year deaths, a
Tokyo count of 482 hospitalisations over five years, and cut-small and eat-in-company advice. Accessed 2026-12-17,
search snippets only; news reports, not medical data.

[24] Ritual: Kokugakuin University encyclopaedia, Green Shinto, Wikipedia-derived *kagami mochi* pages, Just One
Cookbook, a Mekong Journal paper and an OpenWA anthology on Thai New Year. Supplied: *kagami mochi* as a New Year
offering to Shinto and Buddhist deities, *kagami biraki* on 11 January, and the Thai Tenth Lunar Month festival name.
Accessed 2026-12-17, search snippets only; Thai glutinous link not found.
