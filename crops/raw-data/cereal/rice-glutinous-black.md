# Black glutinous rice (*Oryza sativa*, black/pigmented glutinous types)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-glutinous-black.md`
**Researched:** 2026-12-18

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Oryza sativa* L. (Poaceae), **black glutinous rice**: waxy (null *Wx*) rice whose **pericarp (bran layer) is
anthocyanin-pigmented**, so the whole grain is purple-black. Local names include *khao niao dam* / *khao kam*
(Thailand), *ketan hitam* and *pulut hitam* (Indonesia, Malaysia), *nep cam* (Vietnam), *hei nuo mi* (China) and
"sweet black rice" in trade. This is the `rice_glutinous_black` row, a child of **`rice`** (`rice.md`) and of
**`rice_glutinous`** (`rice-glutinous.md`, which holds the waxy-starch biology, the mochi/steamed-rice chains,
the seed-purity finding and the *Wx* genetics). **This doc covers only what the pigment adds to a waxy rice.**

- **Distinctiveness gate (run 2026-12-18): PASSED.** The proposal came from a single cultivar mention in the
  parent doc. Checked against the gate's five tests:
  - *Taxonomy:* same species, and no separate lineage: the row sits across subspecies, as `rice_glutinous` does.
    Not by itself enough.
  - *Range:* partly different from white glutinous rice. Black types are a minority in the same Southeast Asian
    core, with their own named landraces and Thai highland and lowland groups (Findings 3, 6).
  - *Farming system:* the same (rainfed or paddy, inbred seed). Not different.
  - *Harvest and product:* **different.** The product is **whole-grain only**: polishing removes the pigment, so the
    white-rice milling chain does not apply (Finding 2). Cooking and soaking destroy most of the pigment, and the
    soak that glutinous rice needs conflicts with keeping it (Finding 3). Yield is reported lower than for white
    rice (Finding 5).
  - *Uses:* **different.** Dessert porridges, fermented tape and wine, a Chinese imperial-tribute history, pigment
    extraction, and ritual foods that are black (some by dye, some by grain, Finding 7), alongside the shared
    glutinous uses.
  Two traits that differ and two that do not is enough: the product class, its processing limits and its markets
  are distinct, and the project's rule is to model every real difference and, when in doubt, keep the row.
- **Two independent trait axes in one row.** Pigment and waxiness are set by separate loci: pericarp colour by the
  complementary *Pp* and *Pb* genes in one account, by *Kala4*/*Rc*-type regulators in another (Finding 1), and
  glutinousness by *Wx*. A breeding report crossed black rice with the aromatic cultivar Mentik Wangi and found all
  F6 lines had waxy pigmented potential, which is consistent with the two being independent, but **no direct
  segregation test was found** [17]. The row is therefore an **intersection class**, like `rice_glutinous` itself, not
  a lineage.
- **`rice_pigmented` (researched, see `rice-pigmented.md`) is the broader row** (red and black bran, waxy or not). Non-glutinous
  black rice ("forbidden rice", Riceberry of Thailand, Italian Venere and Artemide types) belongs there, not here.
  Where a figure below comes from a non-glutinous black rice it is marked as such, because the waxy trait changes how
  the grain cooks and how the pigment behaves (Finding 3). **Red** bran (proanthocyanidin) is a different pigment
  chemistry from the black anthocyanin and is also left to `rice_pigmented` [2].
- **Name conflict: "black glutinous rice" is sometimes dyed, not pigmented.** Zhuang (Guangxi) *wumi fan* is white
  glutinous rice **dyed** with plant juice (maple or bilberry leaf), and Tay (Vietnam) black cake is white
  glutinous rice **blackened with plant ash** [11][12]. These are ritual foods that look black but are not this crop.
  They are covered in Finding 7 and not as a separate row, because the grain is ordinary glutinous rice.
- **Not a crop row:** anthocyanin extract and black-rice bran as a commodity (Uses).
- **Cross-links:** `rice_glutinous` (parent), `rice_pigmented`, `rice`, `rice_japonica` and `rice_tropical_japonica`
  (the black trait arose in tropical japonica, Finding 1), `rice_upland` (Southeast Asian highland types),
  `rice_aromatic` (Mentik Wangi parent in the breeding report).
- **Newly proposed rows:** none. Riceberry-type non-glutinous purple rice is already covered by `rice_pigmented`.

## Research findings

**Finding 1 — the pigment is a gene-regulation event, born once in tropical japonica and spread by crossing.** Most
cultivated rice is white because of a defective *Rc* gene (a bHLH regulator) [2]. The black grain trait comes from
a **rearrangement in the promoter of *Kala4*** (a bHLH gene, a rice homolog of the maize *R/B* gene), which makes it
switch on in the pericarp where it is normally silent; *OsKala3* (an R2R3 MYB) is a common partner [2]. The 2015 *Plant Cell*
analysis reported that the trait **first occurred in tropical japonica** and was then moved into other groups by
introgression, and popular reports add that black rice moved out of China over about 2,000 years [2][16]. Another
account has pericarp purple controlled by the complementary genes *Pp* and *Pb* [17]; the two descriptions are probably
different names and loci of one pathway and are **not reconciled here**. The trait is separate from *Wx* (Naming), so a
black glutinous line is a **stack of two events**, and a seed lot can drift from either one (Finding 5).

**Finding 2 — the pigment lives in the bran, so the product cannot be polished, and this removes the white-rice chain.**
Anthocyanin is concentrated in the bran layer and falls from the outer to the inner layers [6]. A milling study found
the loss not significant at about **2% degree of milling**, **57-90%** at 4-7% and **almost 100% at 9%** [6].
Whole-grain ("brown") black glutinous rice is therefore the product, and the polish step (`polish_grain` in the
activities vocabulary) is a **destroyer of the product's defining trait**, where for white rice it is the main
value-adding step. The composition is **dominated by cyanidin-3-glucoside** (about 572 µg/g, **91% of total
anthocyanins**, with peonidin-3-glucoside about 30 µg/g or 5% in one study; see Estimates) and total content varies over a wide
range, one review quoting **about 200 to 2,570 mg per 100 g** for cyanidin-3-glucoside across pigmented cultivars [3].
These are mostly non-glutinous black rices, but the composition is a pigment property and is carried here as
indicative. This extends Entry 52 (structural-trait effect on the product) with a pigment, and Finding 3 with the
processing limit.

**Finding 3 — cooking destroys most of the pigment, and glutinous rice's compulsory soak makes it worse.** Heat
degrades anthocyanin; it is not just washed out. In one comparison, cyanidin-3-glucoside fell **79.8%** under pressure
cooking, **74.2%** in an electric rice cooker and **65.4%** on a gas range, while protocatechuic acid (a breakdown
product) **rose 2.7-3.4 times** [4]. In a black rice cooking study, wet cooking and soaking before wet cooking
removed **almost all** anthocyanin and antioxidant capacity, and the loss was **greater in non-glutinous than in
glutinous genotypes** [4], so the waxy trait is somewhat protective, for reasons not found. Microwave cooking kept
**2.0-3.2 times** more anthocyanin than steaming in one report [4]. Presoaking for 3 h did not change anthocyanin in
an earlier report, but another found soaking plus cooking worse than soaking alone, and the soak **water** is a likely
loss route [4]. This matters because glutinous rice is normally soaked **4-8 h or overnight** before steaming
(`rice-glutinous.md` Finding 2) [1]: the step that makes the texture works against the colour. A 2026 Indonesian study of
**non-glutinous** black rice found cooking cut anthocyanin by **63.84%** and prolonged storage of the cooked rice took the
cumulative loss to **97.63%** (see Estimates), though antioxidant activity stayed high [5]. Cooked black glutinous
rice therefore has a pigment shelf life as well as a spoilage one; the soak-and-steam figures for this exact product
were **not sourced**. The cooked dish also **turns dark purple, not black** (Finding 7) [13].

**Finding 4 — heat at grain filling and pigment: effect not read.** A 2019 *Antioxidants* study of a black-kernel
mutant examined high-temperature exposure during grain filling, anthocyanin accumulation and oxidative stress
(PMC6912731), but only snippet-level text was retrieved and the **direction and size of the effect were not read** [7].
The waxy parent doc already records that heat during grain filling raises chalk and hardening speed
(`rice-glutinous.md` Findings 2, 6). Whether heat also lowers pigment in black glutinous rice is **not sourced**.
A Thai study of non-glutinous Riceberry reported that altitude and magnesium spray were linked to anthocyanin content [8],
so site and nutrition can move the pigment independently of yield.

**Finding 5 — yield is reported lower than white rice, but the figures are indirect and conflict.** No direct
black-versus-white glutinous field yield in t/ha was read. What exists:
- A multi-year trial of **25 black glutinous and 2 white glutinous genotypes** in 8 Thai farmers' fields (2011-2012)
  measured grain yield and gamma-oryzanol; its text notes **low yields** for black glutinous rice in earlier work; the
  yield table itself was **not read** [8].
- Non-glutinous Thai breeding lines for anthocyanin per area gave **3,550-3,842 kg/ha** against **1,996 kg/ha** for the
  parent, with the small, black, three-grains-per-spikelet idea behind it [8].
- Non-glutinous Thai Riceberry gave **6.23-6.95 t/ha** at one site and **3.89-4.43 t/ha** at another [8].
- Indonesian non-glutinous black accessions gave **6.16-8.81 t/ha** dry unhulled grain [8].
- An unsourced review sentence says black rice yields **3.2 t per acre** against **4.5 t** for white [8]; that converts to
  about 7.9 against 11.1 t/ha (see Estimates), far above the other figures, so it is treated as weak.
- Chinese Yunnan data show coloured rice yield, quality and anthocyanin all vary with site, with higher yield at Fumin
  than at Baoshan and Weishan; absolute figures were not in the retrieved text [10]. The Yunnan **all-cereal** average,
  4,694 kg/ha (2024), is the only provincial anchor [10].
The sources therefore **disagree by a factor of two or more** and are mostly non-glutinous; no single figure is
adopted. The only consistent claim is "lower than white", at a ratio not sourced.

**Finding 6 — Thailand has a named, graded, small market.** A Taiwan (FFTC) review put the market for **Kam Luem Pua**
(a black glutinous) at about **2,000 t per year**, and other black glutinous rice at **5,000-6,000 t per year** [9].
Black glutinous cultivars include **Khao Kam Luem Pua** (a highland type; sources conflict on its home, Tak in one
table and Phetchabun in a GI-rice article) and **Khao Kam Doi Saket** (a lowland type, Chiang Mai) [9]. A comparison
described the two as not significantly different in a trait the snippet did not name [9]. Thai GI listings treat black
types as place-named products [9], which touches Entry 66 (quality tied to a named place). China is reported by one
source to produce about **62%** of world black rice, from a single weak aggregator mention [16]; a Chinese
regional example is the black rice of Yang County, Hanzhong, Shaanxi [10]. No global area or production figure for
*glutinous* black rice was found.

**Finding 7 — real black rice, dyed "black" rice and ash-blackened rice are all ritual foods, so the ritual use does not
prove the crop.** See the Religious block. In **Zhuang** Guangxi, glutinous rice is dyed black with maple-leaf (or
bilberry-leaf) juice to make *wumi fan* for **Sanyuesan** and **Qingming**, and the five-colour version carries wishes for
a good harvest [11]. In **Bac Ha** (Lao Cai), **Tay** black glutinous cake takes its colour from **burnt plant ash**
and is an essential dish at Lunar New Year [12]. In **Indonesia**, black glutinous rice is the genuine pigmented grain:
*bubur ketan hitam* (porridge with coconut milk and palm sugar, often with mung bean), said in one account to go back
to the Majapahit era, and *tape ketan hitam* (fermented rice) paired with *uli* at ceremonies in southern Jakarta
(Uses) [13]. In **China** black rice was reportedly reserved for emperors as a tribute food, with no source saying
that *growing* it was banned [16]. So the cultural weight of "black glutinous rice" sits partly on **non-pigmented**
rice, and a game or reader must not equate colour with the crop.

## Agronomic data

- **Life form / season:** Annual grass, same as `rice_glutinous` (`rice-glutinous.md`); season and ratooning
  **Not sourced** for black types.
- **Harvest pattern:** **Single grain harvest** (see `rice.md`).
- **Days/years to first bearing:** One season; cultivar maturity **Not sourced.** A 2024 Chinese bulletin study on sowing
  date and black rice grain filling exists but was **not read** [10].
- **Climate zones:** Core Southeast Asian uplands and plains (Thailand, Laos, Vietnam, Indonesia) and southern China
  (Yunnan, Guangxi, Shaanxi) [9][10][11][12][13]. Elevation: Luem Pua is called a **highland** type and Doi Saket a
  **lowland** one [9]; limits **Not sourced.**
- **Composition:** Cyanidin-3-glucoside about 91% of anthocyanins (about 572 µg/g in one sample); range about
  **200-2,570 mg/100 g** across pigmented cultivars [3]. Amylose below 2% as for all waxy rice (`rice-glutinous.md`
  Finding 1); amylose of black glutinous lines **Not sourced.** **Structural trait:** the pigment is **in the bran, not
  the endosperm** (Finding 2). Bran is about **10%** of black rice milled mass, with about **14% broken** and **20% husk**
  in one report [15] (fractions in Estimates; basis not stated).
- **Edibility:** Soaked and steamed (or boiled to porridge); not raw. Whole-grain, never polished (Finding 2). Cooked
  colour is dark purple [13].
- **Pollination:** Self-pollinating; outcrossing from non-waxy and non-black neighbours applies twice, to waxy and to
  colour (`rice-glutinous.md` Finding 5). Weedy-rice outcrossing in the US was **under 1%** historically and 0.4-11.7%
  across populations [17]; **pigment dominance in F1 seed was not found**, so which off-type shows is **Not sourced.**
- **Photoperiod sensitivity:** **Not sourced** for black glutinous types.
- **Yield:** Reported lower than white rice; figures conflict (Finding 5); a Thai black-glutinous trial exists but its
  table was not read [8].
- **Water use:** **Not sourced** (flooded or rainfed as for the parent).
- **Propagation:** **Seed**, inbred. Purity needs isolation from both white and non-waxy rice. Seed system **Not sourced.**
- **Labor:** **Not sourced.**
- **Soil:** **Not sourced.** Magnesium spray and altitude were linked to pigment in non-glutinous Riceberry [8].
- **Storage (postharvest):** Paddy as for `rice.md`; bran-on keeping against polished keeping and any figure for black
  glutinous were **not sourced**. Cooked product loses pigment in store (Finding 3) [5].
- **Establishment:** **Not sourced.**
- **Cultivars:** **Khao Niew Dam** (Thai; named in the parent doc) [`rice-glutinous.md` source 5]; **Khao Kam Luem Pua**
  (highland) and **Khao Kam Doi Saket** (lowland) [9]; Indonesian *ketan hitam* landraces and Vietnamese *nep cam*
  (named only as dishes, no cultivar sourced) [12][13]; a Yunnan coloured-rice set across sites [10]; Mentik Wangi x black
  rice breeding lines [17]. Non-glutinous Riceberry, Venere and Artemide belong to `rice_pigmented`.
- **Weather response:** Heat at grain filling: direction on pigment **not read** (Finding 4) [7]. Cold, drought,
  waterlogging **Not sourced.** Frost as a quality event: Not applicable.
- **Water regime:** **Not sourced** (as parent).
- **Harvest stages / windows:** A single grain window; no competing organ.
- **Soil biology:** **Not sourced.**
- **Invasiveness / biosecurity:** Cultivated crop; **weedy-rice relevance:** dark off-colour grain contaminates white
  harvests (US weedy rice, "blackhull" red rice) [17]. Black glutinous rice in a white-rice field is a contaminant of
  the same kind. No invasive listing or import restriction found for the crop.
- **Controlled environment:** **Not sourced.**

## Hazards

- **Seed contamination in both directions.** A black glutinous line grown near white or non-waxy rice can lose purity
  twice over; pigment or waxiness dominance not found [17]. A quality hazard, not a safety one.
- **Loss of the defining pigment through milling, soaking and storage** (Findings 2, 3): a processing hazard to product
  value, **TO BE ADDRESSED** under Entry 52 / the new Entry 86.
- **Blast and bacterial blight on RD6 and others:** carried from `rice-glutinous.md`; black-type resistance **Not sourced.**
- **Arsenic, cadmium, methane:** carried from `rice.md` (inorganic arsenic is regulated in rice there). Whether
  bran-on black rice carries more arsenic than polished rice was **not sourced** in this pass, and it is flagged
  because the product is by definition bran-on.
- **Choking on mochi-type cake:** carried from `rice-glutinous.md` Hazards; not shown for black rice.

## Uses and processing

- **Chain (steamed whole-grain, Thai/Lao style):** paddy → hulled (**not polished**) → soaked → steamed → eaten with
  coconut milk or sweet toppings. Soak time and steaming time for black types, **yield and spoilage deadline not
  sourced** (request filed). Pigment retention: Finding 3.
- **Chain (bubur ketan hitam):** whole-grain black glutinous rice → soaked → simmered with coconut milk and palm sugar
  into porridge, often with mung beans; the rice turns dark purple [13]. Yield not sourced.
- **Chain (tape ketan hitam):** black glutinous rice → soaked **24 h** → steamed → inoculated with *ragi* starter →
  fermented about **48 h** (white glutinous about 36 h), one vendor's account; the tape microbiology study read was on
  white glutinous rice (*Amylomyces rouxii* dominant) [13]. Mass yield not sourced.
- **Chain (wine/liquor):** black glutinous rice → rice wine. A Thai Luem Pua wine was made from **6 kg** of rice (final
  volume not given) [14]; a Japanese study found **uncooked-grain** black rice wine kept more anthocyanin (**118-131 µg/mL**)
  than cooked-grain wine [14]; a Philippine black rice *tapuy* reached **16.07% alcohol** against **18.58%** for white [14]
  (not glutinous specific). Vietnamese *ruou nep cam* is a thick rice-wine pudding or drink [12]. Volume per kg not sourced.
- **Chain (anthocyanin extraction):** black rice bran → solvent or ultrasound-assisted extraction → purified extract
  for colourant and nutraceutical research (the 2024 PMC study tested anti-glycaemic and cytoprotective effects in
  vitro; no health claim is made here) [15]. Bran about 10% of milled mass; a lab extraction yield of **about 1.25%**
  appears in a secondary review with an unstated basis [15]. Colourant yield per kg of bran **not sourced.**
- **Chain (seed):** inbred seed, isolated from white and non-waxy rice (parent Finding 5).
- **Not otherwise detailed here:** Chinese black-rice congee and tonic foods, Korean *heukmi* mixes with white rice,
  black glutinous rice as a Thai dessert base (mango sticky rice variants), cakes and *uli* (Indonesia). Real end uses
  with no sourced process data.

### Religious / ritual use

- **Zhuang (Guangxi), *wumi fan* / five-colour sticky rice, customary:** black-dyed glutinous rice for **Sanyuesan
  (third day of the third lunar month)** and **Qingming**, with prayers for good fortune and a bumper harvest. Rules: the
  black is **dyed with maple (or bilberry) leaf juice**, not grain pigment; every household cooks it in Wuming for guests
  at Qingming or the Song Festival; a Taoist origin is claimed in one source [11]. A white glutinous rice, not this crop.
- **Tay (Bac Ha, Lao Cai, Vietnam), black glutinous cake, customary and "indispensable" at Lunar New Year:** the colour
  comes from **burnt plant ash** (*nuc nac* and local plants) mixed into the rice [12]. Not this crop.
- **Northern Vietnamese five-colour sticky rice:** a ritual dish of northern mountain peoples with symbolic colours
  (unity, abundance, luck) [12]; the black layer is not shown to be grain pigment.
- **Indonesia (Java, Jakarta), *tape ketan hitam* and *uli* at traditional ceremonies, customary:** the pair is served at
  ceremonies in southern Jakarta [13]. This one uses the pigmented grain. Specific ceremony and rules **Not sourced.**
- **Imperial China, tribute food:** reserved for emperors in popular accounts; it is history, not a continuing ritual,
  and a cultivation ban is **not shown** [16].
- **Other traditions:** Thai, Lao, Hmong and Korean ritual use likely but **not sourced.**

## Open research questions

- **Direct black versus white glutinous yield** in t/ha, and the Thai 25-genotype trial's table (identified, not yet
  read) [8]. Request filed.
- **Pigment dominance and its segregation with *Wx*** (does a black glutinous line keep both traits in F2, and which
  off-type shows in outcrossed seed). Request filed.
- **Pigment retention per processing step for black *glutinous* rice**: soak (water discarded or kept), steam time, cooked
  storage. The figures read are on non-glutinous rice [4][5]. Request filed.
- **Heat at grain filling and pigment** (PMC6912731), identified, not yet read [7].
- **Processing mass balances:** black glutinous cooked yield, wine volume per kg, tape yield, bran extraction yield
  and spoilage deadlines. Request filed.
- **Area and production** of black glutinous rice by country; the 62%-of-world claim is one weak source [16].
- **Origin of Luem Pua** (Tak or Phetchabun) [9]; and the *Kala4* against *Pp*/*Pb* naming [2][17].
- **Whether the waxy trait protects pigment** (Finding 3 glutinous versus non-glutinous) and by what mechanism.
- **Decisions needed:** none; the `rice_pigmented` row is the natural neighbour and has now passed its own gate (`rice-pigmented.md`). Its heat result (25.0-27.4 °C optimum, snippet-read) answers Finding 4's open heat question, and it flags a conflict with the 62% China share in Finding 6 (a 2025 review gives about 39%).
- **Source conflicts:** yield figures (Finding 5); Luem Pua origin [9]; *Kala4* against *Pp*/*Pb* [2][17]; all unresolved.

## Estimates and derivations

**Anthocyanin composition check, total about 628 µg/g.** Inputs: cyanidin-3-glucoside 572.47 µg/g at 91.13% of total
and peonidin-3-glucoside 29.78 µg/g at 4.74% [3]. 572.47 / 0.9113 = 628.2 µg/g; 29.78 / 0.0474 = 628.3 µg/g, so the
two shares agree on a total of about **628 µg/g** (0.063 g/100 g). This is far below the **200-2,570 mg/100 g** range
quoted elsewhere for cyanidin-3-glucoside [3]; the units or sample bases evidently differ (one is per gram of grain
or extract, the other per 100 g of something not stated), **so the two are not reconciled**.

**Cooked-pigment retention.** Inputs: cooking losses of 79.8%, 74.2% and 65.4% [4]. Retained fractions are 20.2%, 25.8%
and 34.6%. For the Indonesian study [5]: cooking left 100 - 63.84 = 36.16%; the cumulative loss after storage of
97.63% left 2.37%. Storage alone then removed 1 - (2.37 / 36.16) = **93.4%** of the cooked pigment. Non-glutinous rice;
the waxy protective effect [4] suggests black glutinous values are somewhat smaller losses, size not known.

**Unit conversion of the weak yield claim.** 1 acre = 0.4047 ha, so 3.2 t/acre = 3.2 / 0.4047 = **7.9 t/ha** and
4.5 t/acre = **11.1 t/ha**; ratio 3.2 / 4.5 = **0.71** (black about 71% of white) [8]. The ratio is the only usable part;
the absolute values are not credible for paddy and the source gives no cultivar or place. Range for a black-to-white
yield ratio from the other figures: Thai lines at 3.6-3.8 t/ha against a 2.0 t/ha parent show a case where the black line
is *higher*, so the ratio is **not** stable across populations.

**Milled fractions of black rice (basis not stated), bran 10%, broken 14%, husk 20%.** From one report [15]. These sum to
44%, leaving about **56%** for head rice, which is plausible against `rice.md` milling figures but unverified, because the
report did not say whether the masses are on paddy or milled-rice basis.

## Sources

[1] Carried from `rice-glutinous.md` (its sources [1]-[24]): *Wx* gene and amylose classes, waxy origin, soak and steam
times, outcrossing distance and heading-date rules, mochi and hazards, kagami mochi ritual, Khao Niew Dam. Not re-read
in this pass.

[2] Black-grain genetics and origin: Oikawa et al. 2015, "The birth of a black rice gene and its local spread by
introgression," *Plant Cell* (via EurekAlert news release 463315 and ScienceDaily, 2015); PMC4815089 (*Kala4*); PMC8585765
(*OsKala3*/*OsKala4* partners); PMC10237452 and Frontiers in Plant Science 2023 (doi 10.3389/fpls.2023.1211326); PMC4065320
and PMC10236093. Supplied: *Rc* defect in white rice, *Kala4* promoter rearrangement and ectopic expression, *OsKala3*
MYB partner, black trait first in tropical japonica then introgressed, wild red pericarp as proanthocyanidin. Accessed
2026-12-18, search snippets only.

[3] Anthocyanin composition: PMC12605397, a black-rice study (Hiemori et al. 2009, UC Davis host), PMC8001509,
PMC10887987, PMC11011668, PMC2815309 and PMC5891023 plus a Frontiers in Nutrition 2025 article. Supplied: cyanidin-3-glucoside
dominance (91.13%, 572.47 µg/g; peonidin-3-glucoside 29.78 µg/g, 4.74%), the 203-2,569 mg/100 g cultivar range, and a Thai
black rice (Khao Hom Nin) with cyanidin-3-glucoside as main pigment. Accessed 2026-12-18, search snippets only; the
variety behind the 572 µg/g figure and the basis of the range were not shown.

[4] Cooking effects: PMC7020258, PMC5031796 (thermal cooking and black rice phenolics), a Murdoch University cooking paper,
*Rice Science* (September 2018, via DOAJ), PubMed 33920178 (Artemide black rice), an AGRIS record on cooking black rice
(japonica SBR) and a *Jurnal Teknologi* (UTM) paper. Supplied: wet cooking and soaking losses, smaller loss in glutinous
than non-glutinous genotypes, 79.8/74.2/65.4% cyanidin-3-glucoside losses and the protocatechuic acid rise, microwave against
steaming, and soak-water loss. Accessed 2026-12-18, search snippets only; the one-comparison attributions are
not tied to individual papers.

[5] Cooked-rice storage: an AIMS Agriculture and Food 2026 paper, 11(4):053 (Indonesian black and red pigmented rice).
Supplied: 63.84% loss on cooking in the black variety, 97.63% cumulative loss after storage, antioxidant activity
staying high. Accessed 2026-12-18, search snippet only; non-glutinous.

[6] Milling: PMC9743149, MDPI *Foods* 14(9):1630 and 13(21):3453, an AGRIS record on black rice processing treatments and
a SciELO *Ciencia e Tecnologia de Alimentos* paper. Supplied: loss against degree of milling (not significant at about
2%, 57-90% at 4-7%, about 100% at 9%) and the bran-layer concentration of anthocyanin. Accessed 2026-12-18, search
snippets only.

[7] Heat at grain filling: PMC6912731, *Antioxidants* 8(11):510 (2019), black-kernel mutant rice. Supplied: that the study
exists and examines high temperature at filling, anthocyanin and oxidative stress. Accessed 2026-12-18, search snippet only;
the result was **not read**.

[8] Yield and field trials: a Thai agricultural journal paper (li01.tci-thaijo.org, 251288) and a Turkish journal paper
(dergipark 158980) on 25 black and 2 white glutinous genotypes in 8 Thai fields; PMC11479078 (anthocyanin yield per area,
Thai breeding lines, 3,550-3,842 against 1,996 kg/ha); PMC12605397 (Riceberry, 6.23-6.95 and 3.89-4.43 t/ha, altitude and
magnesium); an Indonesian field evaluation (6.16-8.81 t/ha); and a review giving 3.2 against 4.5 t/acre. Accessed 2026-12-18,
search snippets only; mostly non-glutinous, and the review figure has no stated source.

[9] Thai black glutinous market and cultivars: Taiwan FFTC/ASPAC review (ap.fftc.org.tw/node/1756); *Molecules* 26:5234
table (PMC8433650); Time Out Bangkok and Bangkok Post pieces on Thai GI rice. Supplied: Luem Pua about 2,000 t/year, other
black glutinous 5,000-6,000 t/year, Kam Luem Pua (highland, Tak or Phetchabun) and Kam Doi Saket (lowland, Chiang Mai), GI
listing. Accessed 2026-12-18, search snippets only; the origin conflict is between two of these.

[10] China: a Yunnan coloured-rice paper in *China Rice* (yield, quality and anthocyanin by ecological site, opaj.napstic.cn),
a 2024 *Chinese Agricultural Science Bulletin* paper on sowing date and black rice (casb.org.cn, title only), a geodata record
for black rice in Yang County, Hanzhong, and National Bureau of Statistics 2024 bulletins (Yunnan cereal yield 4,694.0 kg/ha,
Shaanxi 4,460.2 kg/ha). Accessed 2026-12-18, search snippets only; no black-glutinous-specific yield.

[11] Zhuang and Qingming: China Daily Guangxi regional pages on Wuming five-colour glutinous rice (2018-2019), China Daily
and EBSCO Qingming pieces and Wikipedia "Qingming". Supplied: dyed black glutinous rice from maple (or bilberry) leaf, Sanyuesan
and Qingming use, household cooking in Wuming, and a Taoist origin claim. Accessed 2026-12-18, search snippets only.

[12] Vietnam: VietnamNet pieces on the Tay black glutinous cake of Bac Ha (ash-coloured, Lunar New Year), Wikipedia "Ruou nep"
and Vietnam tourism pages on five-colour sticky rice. Supplied: ash colouring, the Lunar New Year role, *ruou nep cam*, and
five-colour symbolism. Accessed 2026-12-18, search snippets only; the Wikipedia entry has no inline citations.

[13] Indonesia: Wikipedia "Bubur ketan hitam", *The Jakarta Post* (4 July 2010, "Symbolic glutinous rice"), Wikibooks
tapai ketan, and an AGRIS record on the microbiology of *tape ketan*. Supplied: the porridge and its Majapahit-era claim,
the dark purple cooked colour, the 24 h soak and 48 h (against 36 h for white) fermentation, the ceremonial *tape* and *uli*
pairing, and *Amylomyces rouxii* dominance (white glutinous). Accessed 2026-12-18, search snippets only; the fermentation
times are one vendor's.

[14] Wine: an AGRIS record on traditional black rice wine antioxidant and fermentation traits (Japanese study, uncooked
against cooked grain, 118-131 µg/mL), a Walailak University paper on Luem Pua wine (tis.wu.ac.th, 6 kg of rice) and a
Philippine *tapuy* study (16.07% against 18.58% alcohol). Accessed 2026-12-18, search snippets only; volumes per kg not given.

[15] Bran and extraction: PMC10887987 (ultrasound-assisted extraction, anti-glycaemic and cytoprotective effects), a SciELO
paper and a secondary review (1.249% extraction yield; bran 10%, broken 14%, husk 20%). Accessed 2026-12-18, search snippets
only; fractions and extraction yield have no stated basis.

[16] History and market: NPR (5 October 2015) and its station copies, Tasting Table, Cook's Info, a Lotus Foods blog (a
seller, so marketing copy) and a ScienceDaily item. Supplied: reserved for emperors as tribute, spread out of China over about
2,000 years, notoriously low yield, no source on a ban on growing it, and a single claim of about 62% of world black rice from
China. Accessed 2026-12-18, search snippets only; popular press, so weak.

[17] Pericarp genetics and outcrossing: PMC3020953, PMC5144979, PMC2921015, PMC10943583, a *Journal of Heredity* paper
(110(5):601), an NSF record (par.nsf.gov 10586081), a *Weed Science* paper on blackhull red rice and indica outcrossing, a
*Weed Technology* paper on red rice crosses, FAO a1023e, an Indonesian journal (jurnal.ugm.ac.id jip 61867) and *Journal
of Integrative Agriculture* (2015) records. Supplied: *Rc* as the main pericarp gene, weedy-rice outcrossing under 1%
historically and 0.4-11.7% across populations, the *Pp*/*Pb* complementary-gene account of purple pericarp, and the black x
Mentik Wangi F6 lines with waxy pigmented potential. Accessed 2026-12-18, search snippets only; nothing on dominance of
pigment in F1 seed.
