# Sake-brewing rice (*Oryza sativa* subsp. *japonica*, *shuzo kotekimai* cultivars)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-sake.md`
**Researched:** 2026-12-18

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Oryza sativa* L. subsp. *japonica* (Poaceae), **sake-brewing rice**: Japanese *shuzo kotekimai* ("rice suited to
brewing"), also *sakamai* ("sake rice") in English trade writing [1][2]. This is the `rice_sake` row, a child of
`rice_japonica` (`rice-japonica.md`) and of the umbrella `rice` row (`rice.md`). Shared biology (flooded paddy,
drying limits, weedy rice, arsenic, the generic paddy-brown-white chain) is in `rice.md`; the *Wx^b* eating-quality
story, Koshihikari, heat chalk and the first outline of sake polishing and brewing are in `rice-japonica.md`
(Finding 6). **This doc covers only what is specific to the brewing class.** It is a **cultivar class, not a
botanical group**: it is not a subspecies or a genetic cluster of its own.

- **Distinctiveness check (gate): PASSED (2026-12-18).** The row was `PROPOSED`. Compared with `rice_japonica`:
  - **Taxonomy:** **fails on its own** (same subspecies; the brewing cultivars are bred from japonica parents and
    landraces such as Omachi) [3][4]. This is expected for a cultivar class, and the other tests carry it.
  - **Plant and grain type:** **passes.** Brewing cultivars have a larger grain than table rice, low protein, high
    water absorption and an opaque **white core** (*shinpaku*) at the grain centre [3][5]. Yamada Nishiki typically
    reaches 100 cm or more against 70-90 cm for a typical table cultivar, so lodging is its recurring problem [5][6].
    The white-core rate has its own mapped QTL, *qWCE6*, from Yamada Nishiki [5].
  - **Farming system:** **passes.** The crop is grown under contract to brewers and cooperatives, inspected as a
    separate class (*jōzō genmai*, brewing brown rice), and priced per 60 kg bag at well above table rice (Finding 5)
    [7][8]. The management goal differs (low protein, a controlled heading date, lodging control), as does the
    trade chain.
  - **Range:** **partial.** Production is Japanese, spread over 33 prefectures (Hyogo, Niigata, Nagano, Okayama
    and others) [2][9], with a small, growing crop in Arkansas [10]. The range follows the cultivar's
    adaptation, not a separate climate.
  - **Harvest and use:** **passes.** The harvested product is milled far harder than any table rice (about 33% of
    the kernel removed on average against 8%, `rice-japonica.md` Finding 6) and goes to a fermented-beverage chain
    with its own legal grades.
  - Passes on plant and grain type, farming system and product use. The shared harvested organ (the white rice
    grain) is why it stays a child row and not a separate chain.
- **Name conflict.** *Sakamai* ("sake rice") is the common English trade term; *shuzo kotekimai* is the
  designation Japan's government gave in 1951 [2]. **Not every rice used to brew sake is a designated sake cultivar**:
  ordinary table cultivars (*ippanmai*) are also used (Finding 4), so "sake rice" has two meanings, the legal
  cultivar class (this row) and "whatever rice goes into sake".
- **Newly proposed rows (not researched this pass):**
  - **`rice_sake_yamada_nishiki`** is **not** proposed: Yamada Nishiki is the leading cultivar, and cultivar
    differences are cultivar notes in this doc (Cultivars line). The same goes for Omachi and Gohyakumangoku.
  - **`sake_lees`** (*sake kasu*, the pressed solids) and **`sake`** itself are products, not crops, and are
    flagged only (Uses and processing). No row is added.
- **Considered and not proposed:** US-grown brewing rice (Arkansas) and California Calrose used for brewing: they
  are the same cultivars in a different region, so the row is the cultivar class [10].
- **Cross-links:** `rice`, `rice_japonica`, `rice_glutinous` (steamed rice for sake shares steaming with mochi rice),
  `rice_tropical_japonica` (not a parent of the brewing class).

## Research findings

**Finding 1 — the structural trait is the white core, and it cuts two ways.** Brewing cultivars have large kernels
and an opaque centre (*shinpaku*) of loosely packed starch granules [3][5]. The white core is what lets koji mould
and enzymes penetrate the steamed grain and dissolve it in the mash: sake from Omachi is described as dissolving
easily [9]. The cost is fragility: **large white cores make a grain more fragile and harder to mill for ginjo and
daiginjo**, so brewers aim for a core that is present but small [5]. The white-core expression rate (WCE) is
partly genetic: a QTL on chromosome 6 (*qWCE6*) from Yamada Nishiki, with insertion-deletion markers for selection,
and grain-size QTLs from Yamada Nishiki on chromosomes 4, 5 and 11 [5]. This is a **structural-trait** effect of the
Entry 52 kind: grain structure, not a composition amount, decides what the harvest is for. The white core is also
heat-sensitive in the field; that link was **not sourced**.

**Finding 2 — low protein is a breeding and management target, and polishing is what removes the rest.** Sake rice
has less protein and fat than table rice, and these are said to harm the flavour and aroma of sake [11]. Protein
sits mostly in the outer layers of the grain, so polishing removes much of it: a review notes that the protein left
after a 70% polish is a small share of the original [12]. A 2024 *Rice* study found the glutelin-to-prolamin ratio
inside sake rice varies with variety, polishing level and extraction method [12]. This runs **opposite to table
rice**, where protein is lowered to improve eating quality (`rice-japonica.md` Finding 2). A direct link from
residual protein to a specific off-flavour was **not found** in this pass; one source links iron and a koji-made
amino acid to off flavour and colour [12].

**Finding 3 — the plant is tall and lodges; the cultivar is the lodging control.** Yamada Nishiki grows to 100 cm or
more against 70-90 cm for a typical table cultivar [6]. A Yamaguchi extension paper notes that farmers avoid
Yamada Nishiki because it lodges easily and is thought difficult to grow, and sets a target of **420 kg per 10 a**
(4.2 t/ha) at grade 1 [13]. Omachi's culm is 18-26% longer than Koshihikari's, and Omachi has the thickest basal
culm among 135 temperate japonica accessions studied, giving resistance to breaking-type lodging but vulnerability to
bending-type lodging [14]. Breeding answers: **Ginginga** (Iwate) resists lodging better than Miyamanishiki, and
**Saitonoshizuku** (Yamaguchi) is 20 cm shorter than Yamada Nishiki with better lodging resistance [6]. Omachi alleles
of culm-strength QTLs (*qCD3*, *qCD7-1*, *qCD7-2*) are useful for breeding [14]. So lodging is a stage-linked
field hazard (Entry 72's kind) managed by cultivar choice and, in Hyogo, by delaying the heading date.

**Finding 4 — most of the sake rice supply is a thin, shrinking, inspected class inside a larger input.** In fiscal
2014, **29,577 t** of designated sake rice was inspected across **33 prefectures** and **102 varieties**, with
Yamada Nishiki **33.3%** of the total, Gohyakumangoku **24.7%** (mainly Niigata) and Miyama Nishiki **8.7%** (mainly
Nagano) [2]. Omachi is about 95% Okayama-grown and is in the ancestry of roughly 60% of all sake rice [9]. A 2024
inspection summary lists **28.5 kt** of brewing brown rice (preliminary, 30 September 2024) [8]. Separately, a MAFF
demand chart shows total rice used for sake at about **240-250 kt** in the mid-2010s and **180-200 kt** from 2018 [8].
The two series differ about six- to eight-fold. **An inference (not sourced) is that the demand series counts
ordinary table rice used in sake as well as designated cultivars**, so only the smaller figure is the designated
class (see Estimates). Planted area in hectares was **not sourced**.

**Finding 5 — price and place: a contract crop with a premium and a favoured district.** A brewer's notice puts the top-grade
Hyogo Yamada Nishiki cooperative price at **26,790 yen per 60 kg** (undated, before a rise of 650 yen, about 11%),
and the same brewer pays **35,000 yen per 60 kg**, which it says is **30% or more** above the general purchase
price [7]. The same notice says the market price for special top-grade Hyogo Yamada Nishiki was 31,000 yen in
1993 [7]. These are one interested buyer's figures (a brewer), not market statistics. Hyogo is the home district;
a "Special A" district grade for Hyogo was **not found** in the sources read. Hyogo's research service
publishes an online **planting-date map** because heat at grain filling cuts grade and head-rice yield, and advises
delaying heading to avoid it (about one week later transplanting than in the past) [15]. This is a **place-tied
quality** effect (Entry 66's kind) and a heat-quality effect (Entry 11's kind), and it matches the chalk finding for
table rice in `rice-japonica.md` Finding 2.

**Finding 6 — the brewing chain starts with an inspected, graded grain and has no single sourced yield.** Brewing
brown rice is inspected and graded as its own class by MAFF [8]. The brewing chain in `rice-japonica.md` Finding 6
(polish, wash and steam, koji for 36-45 h, starter 2-4 weeks, three-addition mash over 4 days, 18-32 days of
fermentation) is not repeated. What this pass added is the **koji share**: about **20% of the rice** is soaked,
steamed and cultured into koji, and the rest is steamed and added to the mash [16]. A Kobe University example uses
steamed rice 90 kg, fermented rice 90 kg and 440 L of water in one stage [16]. A home-scale report gives about 24 US
gallons from 125 lb of rice and about 19 gallons from 100 lb, near **158-160 L per 100 kg** of rice (see
Estimates) [17]. A patent-style source gives, for Yamada Nishiki at 40% polishing, a **sake-residue ratio near 50%**
and **280-290 L of pure alcohol per tonne** of rice [17]. Those two figures are not on the same basis and are not
reconciled here (see Open questions).

**Finding 7 — brewing is a winter, cold-controlled step, and the rice year is the brewing year.** *Kanzukuri*
(winter brewing) was formalised in the Edo period; in 1673 the shogunate banned brewing outside the winter season
because of a rice shortage [18]. The cold held the mash at stable, low temperatures before refrigeration, which is
why the slowest, coldest mashes make the most fragrant sake (`rice-japonica.md` Finding 6) [18]. The harvest comes
in autumn and the brewing in winter, so the rice is held dry between them (dry storage details are in `rice.md`).
Sake spoils on a different clock from the rice: no deadline for steamed rice or koji was **sourced**.

**Finding 8 — outside Japan, the crop is a niche, and the cultivar does not carry its terroir.** The first farm
outside Japan to grow sake rice, Isbell Farms in Arkansas, grows Yamada Nishiki, Omachi, Wataribune and
Gohyakumangoku at about the latitude of Hyogo; growers say the Arkansas rice is **not a copy** of the Japanese crop
[10]. Calrose (California, 1948) and table cultivars are the cheaper brewing alternatives [10]. Yamada Nishiki is
reported as neither easy to grow nor high-yielding against modern hybrids [10], which fits Finding 3.

## Agronomic data

- **Life form / season:** Annual grass; a single summer paddy season, as other temperate japonica (`rice-japonica.md`)
  [15]. Heading is deliberately delayed in Hyogo to avoid heat at grain filling [15]. Ratoon: **Not sourced.**
- **Harvest pattern:** **Single grain harvest.** Autumn harvest; dates by cultivar **Not sourced.**
- **Days/years to first bearing:** One season; days to heading or maturity by cultivar **Not sourced.**
- **Climate zones:** Temperate Japan from Iwate and Akita (Miyama Nishiki, higher altitude) to Hyogo and Okayama
  [9][15]; Arkansas at about Hyogo's latitude [10]. A minimum or maximum temperature figure **Not sourced** beyond
  the heat-at-filling effect [15].
- **Composition:** No proximate figures sourced. The distinguishing properties are **structural**: large kernel,
  high white-core rate, low protein, high water absorption (Findings 1 and 2) [3][5][11]. Polishing ratios are in
  `rice-japonica.md` (33% removed on average for sake rice, about 8% for table).
- **Edibility:** Edible, but grown for brewing. A cooking figure for sake rice **Not sourced.**
- **Pollination:** Self-pollinating (see `rice.md`).
- **Photoperiod sensitivity:** **Not sourced** for sake cultivars. Heading date is managed by transplant timing
  (Finding 5) [15].
- **Yield:** Yamaguchi extension target **420 kg/10 a** (4.2 t/ha), grade 1, for Yamada Nishiki [13]; a Hiroshima
  breeding goal compares a new cultivar with Hattan-nishiki at **530 kg/10 a** (5.3 t/ha) [19]; a national or
  Hyogo average **Not sourced.** Yamada Nishiki is described as the highest-yielding brewing cultivar in Japan in one
  genetics paper [6], and as not high-yielding against modern hybrids in a trade article [10]; the two statements
  are on different comparison bases and are both kept.
- **Water use:** Flooded paddy (see `rice.md`); a figure for sake cultivars **Not sourced.**
- **Propagation:** **Seed**, inbred cultivars (Omachi is a landrace found in 1859; Yamada Nishiki a bred cultivar)
  [9][4]. Seed supply, certification and seed-to-contract rules **Not sourced.**
- **Labor:** **Not sourced.**
- **Soil:** pH, salinity and the fertiliser regime for low protein **Not sourced** in detail; the Yamaguchi paper
  is a cultivation method paper and was read at snippet depth only [13].
- **Storage (postharvest):** Dry grain as in `rice.md`; sake-rice specific storage **Not sourced.**
- **Establishment:** Transplanted paddy; a transplant date about **10 June** is optimal in a Yamaguchi trial, later
  planting gave too many spikelets and poor ripening [13]. Hyogo's map advises a date about a week later than
  growers formerly used [15].
- **Cultivars:** **Yamada Nishiki** (leading cultivar; large kernel; tall, lodges; Hyogo) [2][5][6]; **Gohyakumangoku**
  (Niigata, second in volume) [2]; **Miyama Nishiki** (Nagano and other cool, higher-altitude districts; bred for
  cold) [2][9]; **Omachi** (Okayama landrace from 1859; large soft grain; tall; parent of many cultivars) [9][14];
  **Ginginga** (Iwate, lodging-resistant) and **Saitonoshizuku** (Yamaguchi, short culm) [6]; **Koshikagura**
  (Hokuriku; yield about Nipponbare's) [6]; **Hattan-nishiki** (Hiroshima) [19]; **Wataribune** (grown in Arkansas)
  [10]; **Kameji** is a related landrace to Omachi in a genome panel [4].
- **Weather response:** **Heat at filling:** grade and head-rice yield fall with daily mean temperature [15]. **Cold:**
  as japonica (`rice-japonica.md` Finding 3); Miyama Nishiki is the cold-district cultivar [2][9]. **Frost as a
  quality event:** Not applicable. Drought: **Not sourced.**
- **Water regime:** **Flooded/paddy** (see `rice.md`).
- **Harvest stages / windows:** A single grain window; no competing organ sourced. The **trade-off** is within the
  grain: the same harvest can go to brewing (a high price, strict grade) or to the ordinary table market if it fails
  grade (an inference; no sourced downgrade rule).
- **Soil biology:** Carried from `rice.md`.
- **Invasiveness / biosecurity:** Cultivated crop; not listed as invasive in this pass; weedy rice is the same
  species (`rice.md` Finding 5). Seed-export or variety-protection limits on Yamada Nishiki and others were **Not
  sourced.**
- **Controlled environment:** **Not sourced.**

## Hazards

- **Lodging.** The main field hazard for the tall cultivars (Finding 3) [6][13][14].
- **Heat at grain filling.** A quality hazard that cuts grade and head-rice yield (Finding 5) [15].
- **Chilling sterility.** As for other japonica (`rice-japonica.md` Finding 3); no sake-specific figure.
- **Cadmium and arsenic.** As japonica (`rice-japonica.md` Findings 5 and 6); no brewing-specific figure; a
  fraction of the metal is removed by polishing is **an inference, not sourced**.
- **Brewing off-flavours.** Iron and a koji-made amino acid are reported to give off flavour and colour [12]; this is a
  processing hazard, not a safety one.
- **Alcohol.** The product is an alcoholic beverage; legal and health notes are for a separate write-up.
  **TO BE ADDRESSED.**

## Uses and processing

- **Chain (sake):** paddy → dried and hulled → **brown rice inspected and graded** [8] → **polished** (33% removed
  on average, *ginjo* at least 40%, *daiginjo* at least 50%; `rice-japonica.md` Finding 6) → washed and soaked →
  **steamed** (about an hour) → about **20% made into koji** (36-45 h) [16] and the rest added as steamed rice to
  the mash (three additions over 4 days, then 18-32 days) → pressed → **sake** and **sake lees** (*sake kasu*).
  Home-scale sake volume about 158-160 L per 100 kg of rice [17]; one patent-style source gives a residue ratio near
  50% for Yamada Nishiki at 40% polishing [17]; **sake yield per step, the spoilage deadlines for soaked, steamed and
  koji rice, and the polishing by-product mass are not sourced** (requests filed).
- **Byproducts:** the polishing by-product (bran, fine rice flour, *nuka*) is a real stream of 8-60% of the input by
  grade, **uses not sourced**; **sake lees** (a residue near half the input by one source [17]); uses **not sourced**.
- **Not otherwise detailed here:** distilled *shochu* and spirits from lees, *mirin*, rice vinegar, *amazake*, the
  grade labels (*junmai*, *honjozo*), dilution and alcohol addition, pasteurisation and maturation.

### Religious / ritual use

- **Shinto — *omiki* (sake offered to the *kami*), customary:** sake is offered daily to the *kami* and shared
  with worshippers after rituals and festivals; breweries donate barrels to shrines, and the *omiki* is meant to
  commune with the gods and ask for a good harvest the following year [20]. The brewers also offer a prayer at a
  Shinto altar before brewing starts [18]. That the offering requires a designated sake cultivar was **not sourced**.
- **Other traditions:** none found in this pass.

## Open research questions

- **Sake-rice yield by region** (Hyogo, Niigata, Okayama and national), and planted area in hectares by cultivar.
  Only a target (420 kg/10 a) and a breeding comparison (530 kg/10 a) were found. Request filed.
- **Sake mass balance per step**: sake litres per 100 kg of polished rice by grade, the sake lees fraction, the
  polishing by-product mass, and the spoilage limits for soaked, steamed and koji rice. Two figures were found and
  are on different bases. Request filed (`rice_japonica--sake-rice-agronomy` is the earlier request).
- **The legal inspection grade rules** for brewing brown rice, the "specified rice" status, and any Hyogo
  district grading (a "Special A" district). Not found. Request filed.
- **Source conflict: designated sake rice (about 29-30 kt inspected) against total rice used for sake (180-250 kt).**
  The reading in Finding 4 is an inference. Request filed.
- **Shinpaku and heat**: how heat at filling changes the white-core rate, and the size window brewers want.
- **Seed supply, variety protection and export limits** for Yamada Nishiki and other cultivars.
- **Pedigree** of the main cultivars (Yamada Nishiki, Gohyakumangoku, Miyama Nishiki) was **not found**; a claim that
  Omachi is in the ancestry of about 60% of sake rice is from a single trade source [9].
- **Low-protein management**: nitrogen rates and timing for brewing cultivars; the field recipe was not read.
- **Decisions needed:** none new; the gate passed.

## Estimates and derivations

**Share of sake-class rice relative to the demand series, about 12-16% (inference).** Inputs: 29,577 t inspected in
fiscal 2014 [2] and 28.5 kt in the 2024 inspection summary [8]; demand about 240-250 kt (mid-2010s) and 180-200 kt
(from 2018) [8]. Arithmetic: 29.6 ÷ 245 = **12%**; 28.5 ÷ 190 = **15%**. The two series are not the same measure and
the years differ, so the ratio is indicative only. A MAFF table giving both on one basis would replace it.

**Home-scale sake volume, about 158-160 L per 100 kg of rice.** Inputs: 24 US gal from 125 lb and 19 US gal from
100 lb [17]. 24 gal × 3.785 L = 90.8 L; 125 lb × 0.4536 = 56.7 kg; 90.8 ÷ 56.7 = **1.60 L/kg**. 19 gal × 3.785 =
71.9 L; 100 lb = 45.4 kg; 71.9 ÷ 45.4 = **1.58 L/kg**. Range about 158-160 L per 100 kg. It is an informal home-brew
report, at an unstated polishing ratio and alcohol content, so it is a weak upper bound for commercial
yield, not a figure to use for a graded sake. A separate snippet quoted about 120 L per tonne for *honjozo*; that is
an order of magnitude lower, is probably a misreading, and is **not used**.

**Polishing share, 67% retained on average.** From 33% removed [`rice-japonica.md`, source 7]: 100 − 33 = 67%.

## Sources

[1] Taxonomy and the designation: Japanese government feature material and the Sake Times "sake rice" page.
Supplied: *shuzo kotekimai* as the legal term and sake rice as a cultivar class. Accessed 2026-12-18, search
snippets only.

[2] Shares and designation: nippon.com "Yamadanishiki reigns supreme" (29,577 t in fiscal 2014; 33 prefectures; 102
varieties; Yamada Nishiki 33.3%, Gohyakumangoku 24.7%, Miyama Nishiki 8.7%; government recognition in 1951). Accessed
2026-12-18, search snippets only; figures are for fiscal 2014.

[3] Brewing-cultivar traits: PMC3897683, PMC3037082 and PMC9883377 (Omachi and Yamadanishiki sequencing; large grain
and white core as sake-cultivar traits; GWAS panel of 150 cultivars). Supplied: the grain traits and genome notes.
Accessed 2026-12-18, search snippets only.

[4] Genomes of brewing cultivars: a whole-genome study of Yamadanishiki, Gohyakumangoku, Omachi, Kameji,
Koshihikari, Norin 8 and Moroberekan, and a 2011 Omachi sequencing paper (132,462 SNPs against Nipponbare). Supplied:
Omachi as a landrace and a source of modern cultivars, and Kameji as a relative. Accessed 2026-12-18, search
snippets only.

[5] White core and grain size: a *Breeding Science* 2018 paper (*jsbbs* 68(2) 210-218, *qWCE6*), a brewing-rice
trait article (PMC5982188, PMC6776145) and a GuildSomm sake-rice article. Supplied: white-core expression rate, the
*qWCE6* QTL, grain-size QTLs on chromosomes 4, 5 and 11, and the fragility of large white cores in milling.
Accessed 2026-12-18, search snippets only.

[6] Plant height, lodging and cultivars: GuildSomm sake-rice article (Yamada Nishiki 100 cm or more against 70-90
cm), AGRIS abstracts of Koshikagura, Saitonoshizuku and Ginginga papers, and a genetics paper calling Yamadanishiki
the highest-yielding brewing cultivar. Supplied: stature, lodging comparisons, culm length differences (-20 cm,
-30 cm). Accessed 2026-12-18, search snippets only.

[7] Prices: Dassai (brewer) notices on Yamada Nishiki purchase prices (26,790 yen per 60 kg; +650 yen; 35,000 yen;
31,000 yen in 1993). Supplied: the price figures and the premium. Accessed 2026-12-18, search snippets only; an
interested buyer's own accounts, undated in part.

[8] Inspection and demand: MAFF brewing-rice inspection results (28.5 kt, 2024 preliminary), MAFF survey of
sake-brewing rice demand and its chart summaries (240-250 kt, then 180-200 kt). Accessed 2026-12-18, search snippets
only; the chart extraction was garbled, so the series is approximate.

[9] Omachi and districts: Highlighting Japan (April 2025) (Okayama 95% of Omachi; Omachi found in 1859), Sake World
"A Closer Look at Omachi Rice" (in the ancestry of about 60% of sake rice; fourth in volume), the Japan gene bank
record (landrace from Okayama). Supplied: districts, the 1859 origin and the share. Accessed 2026-12-18, search
snippets only.

[10] Sake rice outside Japan: Decanter, Ambrook, SevenFifty Daily, the Hustle, Fortune and trade-press articles on
Isbell Farms (Arkansas) and Calrose. Supplied: the first farm outside Japan, the four cultivars, latitude match, and
"not a copy". Accessed 2026-12-18, search snippets only; trade press.

[11] Low protein and fat: JETRO sake overview. Supplied: sake rice has low protein and fat which would spoil flavour
and aroma. Accessed 2026-12-18, search snippet only.

[12] Protein and polishing: *Rice* 2024 (s12284-024-00708-w, Takahashi et al.), PMC4777507 and PMC7382144.
Supplied: protein concentrated in the outer layers, the glutelin-to-prolamin ratio by variety and polish, and the
iron and amino-acid off-flavour note. Accessed 2026-12-18, search snippets only.

[13] Yamaguchi cultivation method: a Yamaguchi Prefecture extension paper (420 kg/10 a, grade 1, optimal transplant
about 10 June, Yamada Nishiki seen as difficult to grow). Accessed 2026-12-18, search snippet only; Japanese.

[14] Omachi culm strength: *Rice* 2023 (s12284-023-00621-8). Supplied: Omachi's culm length (+18% and +26% against
Koshihikari), the thickest basal culm among 135 accessions, and QTLs *qCD3*, *qCD7-1*, *qCD7-2*. Accessed
2026-12-18, search snippets only.

[15] Heat and planting date: a Hyogo climate-change adaptation case study (A-PLAT) and *Japanese Journal of Crop
Science* papers. Supplied: delay heading to avoid heat, the online planting-date map, a transplant about a week later
than before, and grade and head-rice yield falling with daily mean temperature. Accessed 2026-12-18, search
snippets only.

[16] Koji share and mash: a Kobe University symposium document and a brewing review. Supplied: about 20% of the rice
made into koji; an example three-addition mash using 90 kg, 90 kg and 440 L. Accessed 2026-12-18, search snippets
only.

[17] Sake volume and residue: a home-brew report (24 gal from 125 lb; 19 gal from 100 lb), a patent-style source
(Yamada Nishiki at 40% polishing, residue ratio near 50%, 280-290 L pure alcohol per tonne) and a Japan Times
article on how milling affects yield. Supplied: the yield figures used in Finding 6 and Estimates. Accessed
2026-12-18, search snippets only; informal and patent sources, not reconciled.

[18] Winter brewing: Kanzukuri entries (Japanese culture wiki corpus), a Japan Times article on brewing and a Niigata
brewing page. Supplied: the Edo-period formalisation, the 1673 ban on off-season brewing, the cold-control reason,
and the prayer at a Shinto altar before brewing. Accessed 2026-12-18, search snippets only.

[19] Hiroshima breeding goal: a Hiroshima Prefecture new-cultivar development paper (goal 530 kg/10 a, the Hattan-nishiki
comparison). Accessed 2026-12-18, search snippet only; Japanese.

[20] *Omiki*: Wikipedia "Omiki", the Encyclopedia of Shinto and a Nara Prefecture page. Supplied: sake offered daily
to the *kami*, shared after rituals and festivals, and barrel donations by breweries. Accessed 2026-12-18, search
snippets only.
