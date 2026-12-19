# Weedy rice (*Oryza sativa* f. *spontanea* and other weedy *Oryza*)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/rice-weedy.md`
**Researched:** 2026-12-18

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

**Weedy rice** (also **red rice**, **padi angin** in Malaysia, **riso crodo** in Italy, *O. sativa* f.
*spontanea*; the Italian weed is also filed as *O. sativa* var. *sylvatica*): a rice-like grass of the genus *Oryza* (Poaceae) that
grows **as a weed inside rice crops**, sheds its seed before the crop is harvested and persists in the soil [1][4]. This is the
`rice_weedy` row, proposed from `rice-pigmented.md` (Finding 4). **It is a weed, not a crop: nothing is sown, tended or harvested
on purpose.** It is in this project because it is the main biological hazard of every rice row, and because a farming
simulation needs it as a field-level actor, not a footnote.

- **Distinctiveness gate (run 2026-12-18): PASSED.** Checked against the gate's five tests:
  - *Taxonomy:* **different.** It is not one lineage. It is a **complex** of independent origins: wild *Oryza* adapting to fields
    (the older view of De Wet and Harlan, 1975), crop rice reverting to wild traits (**de-domestication**), crop-by-wild and
    crop-by-crop hybrids, and, where no wild *Oryza* grows (Brazil, Italy), contaminated seed stock [1]. A 2020 genomic study of
    524 accessions found weedy rice evolved **repeatedly and independently from cultivated ancestors**, mostly through loci that
    are not the domestication loci [3]. The scientific name itself is disputed [4].
  - *Range:* **different.** It follows rice cultivation worldwide, at its worst where fields are direct-seeded: Malaysia,
    Vietnam's Mekong Delta, Thailand, India, Sri Lanka, the Philippines, China, Italy, Japan, Brazil and the US [1][5].
  - *Farming system:* **different.** There is no sowing, spacing or season of its own: it rides on the host crop's calendar, and
    the system is **control** (stale seedbed, herbicide, rotation, seed hygiene), not culture [10].
  - *Harvest and product:* **different.** It is not harvested for sale. It **shatters before harvest** and is a **contaminant** of
    milled rice (colour-sorted out, with dockage charged to the grower) (`rice-pigmented.md` Finding 4).
  - *Uses:* **partly different.** No food or feed use was found; its use is as a **donor of stress traits** to breeders [8].
  Four of five tests differ, and the project rule is to keep a row when in doubt. Whether a game wants weeds in its crop
  list is a modelling decision for later; the research is complete either way.
- **Not a crop, not one species.** The row holds *Oryza* weeds of rice fields. Wild species that are weeds elsewhere (the US
  federal list names *O. longistaminata*, *O. punctata* and *O. rufipogon* as "red rice", snippet only [7]) are named, not
  separately researched.
- **Name conflicts, none of them this crop:**
  - **Cultivated red rice** (Bhutan, Camargue, Sri Lanka) is a crop with the same red pericarp: `rice_pigmented`. Colour does not
    decide which is weedy: some weeds are not red and some crops are [`rice-pigmented.md`, Finding 4].
  - **Wild rice** in North America (*Zizania*) is a different genus: `rice_wild`.
  - **Volunteer crop rice** (a cultivar that regrows from last year's lost grain) is a crop plant out of place, not the weed
    complex. Not separately sourced.
  - **Barnyardgrass** (*Echinochloa* spp.), the other great weed of rice, is a different genus that mimics rice at the seedling
    stage; not covered here [9].
- **Cross-links:** `rice_pigmented` (the pericarp marker and the contaminant story), `rice` (parent), `rice_indica`,
  `rice_japonica`, `rice_tropical_japonica` (the crop lineages weeds descend from), `rice_hybrid` (a crop-by-weed cross is the
  concern for herbicide-tolerant varieties), `rice_aus`, `rice_african` (displaced *O. glaberrima* is a weed of Asian rice).
- **Newly proposed rows:** none. Region-specific weed types (Italian *crodo*, Malaysian *padi angin*, the US strawhull and blackhull
  groups) are covered here as cultivar-level notes; a split by region was considered and not proposed.

## Research findings

**Finding 1 — weedy rice is a de-domesticated crop plant, not a foreign invader, so it can never be told apart by looking at
the field.** The 2016 California study argues the weed derives from crop rice that reverted to weedy traits (awns, more tillers,
pigmented pericarp), under the title "Escape to Ferality" [2]. The 2020 genome study of 524 accessions found repeated, independent
origins from cultivated ancestors, and weedy adaptation mostly through genes that are **not** domestication targets, so
"reversion" is not one gene flipping back [3]. US weedy red rice was already shown **not** to arise by simple reversion of the
*rc* white-pericarp allele (`rice-pigmented.md`, Finding 4). The origin question is **settled as "often crop-derived" and
unsettled as "always"** [1][3]. For a model it means each infestation has its own genetic history and its own traits.

**Finding 2 — it wins by mimicry at emergence and by escape at harvest.** In direct-seeded rice there is no flood when the crop
emerges, so weedy and crop seedlings come up together and cannot be told apart [9]. Weedy dormancy varies between biotypes, and
germination is higher and from deeper than for cultivars [9]. Modern weeds can be shorter and awnless, so that in Taiwan they
were hard to tell from the cultivar [9]. At the other end, **shattering** and **dormancy** are named the two most important
weediness traits: the seed falls before harvest and escapes removal [5].

**Finding 3 — losses range from negligible to total, and the number depends on seeding method.** Competition losses reported
range from **under 5% to 100%** [5]; up to **74%** in Malaysia [5]; and for China about **3 million ha infested and about
3.4 million t lost per year** [5] (about 1.1 t per infested ha, Estimates E1). The project's other figures are in
`rice-pigmented.md` (Finding 4): 16% (Vietnam), 50% (Italy), 46-58% (Greece), 27-45% (US), up to 88% (one Arkansas case),
with field abandonment at heavy infestation. Malaysian infestation became severe after **direct seeding** arrived in the late
1980s; Italy, Japan and Malaysia all saw infestation rise with direct seeding [1][5]. Transplanting is the older practice; that it gives the crop a head start is an inference, not sourced. The yield-loss figures conflict by method and place, so **no single loss rate is adopted**.

**Finding 4 — the seed bank is large and is as much a burial question as a persistence one.** Seed loads can exceed **1,000
seeds per m²**, and a heavy seed load gives a persistent seed bank that raises infestation over many years [5]. One burial
study found emergence of about **51% from the surface against about 13% at 10 cm** [5]; the project's earlier snippet
reported viability falling to about 6% after one year of ploughed burial (`rice-pigmented.md`, Finding 4, wording ambiguous).
How many years seeds last in the field was **not sourced** as a number; the claim "longevity in soil" is made in a review only
in general terms [5]. Deep ploughing buries seed, but the burial depth figures are for emergence, not for longevity.

**Finding 5 — herbicide-tolerant crop rice turned the weed into a resistance carrier.** Clearfield rice carries an
imidazolinone-tolerant ALS gene, which let growers spray imazethapyr, imazamox and imazapic over the crop against red rice, and
gave the cleanest fields in the southern US [6]. But rice is mostly self-pollinated, and crop-to-weed gene flow is **low and real**:
reports range **0.003% to 0.25%**, and in one Weed Science study outcrossing was **0.12% at relative humidity below 54%** against
**0.38% at 54% or above** [6]. In Arkansas, the resistance gene was shown to pass from Clearfield rice to strawhull red rice by
sequencing, and field weeds that resist imidazolinones tend to carry **crop haplotypes** around the ALS gene on chromosome 2 [6].
In Malaysia, imidazolinone-resistant weedy rice is widely distributed across the granaries; a Brazilian review attributes
resistant weedy rice mainly to gene flow from resistant cultivars, spread by seed movement [6]. Risk is higher in the tropics
with up to three crops a year [6]. Rates are small per season and compound over many seasons. Comparable data for other
herbicide-tolerant traits were **not sourced**.

**Finding 6 — control is cultural and is a timing game.** Stale seedbed: flush the field to germinate weed seed, kill it with
a non-selective herbicide or tillage, then plant. It depends on keeping the bed moist and giving enough time for emergence, and it
**delays planting**, which shortens the season and can cut yield [10]. Water seeding blocks many cultural methods and limits the
herbicides; **drill seeding** and stale seedbeds let a different herbicide mode of action be used, and alternating water seeding
with other establishment methods is recommended in rice-only rotations [10]. A California study combined a stale seedbed with drill
seeding and suggested higher-vigour cultivars or higher seeding rates would help [10]. Specific competitive cultivars and cost figures
were **not sourced**. The main FAO finding is that the principal cause of spread is **contaminated seed** [5].

**Finding 7 — it is a useful gene bank.** Being the same species as the crop, weedy rice crosses with it, and reviewers propose
its traits for breeding: stronger **salt tolerance** at germination and seedling stage in some strains, through control of the
Na⁺/K⁺ ratio; a broad resistance spectrum to the blast fungus (*Magnaporthe oryzae*) in US weeds; and, in a 2021 screen, heat and
submergence tolerance among a weedy mini-germplasm [8]. This is a donor role (compare Entry 82 in the schema log). No variety bred
from it was sourced.

**Finding 8 — legal status is a patchwork and mostly not found.** The US federal noxious-weed rules (7 CFR Part 360) list *Oryza*
species described as red rice, and the seed rules (Part 361) carry a no-tolerance list of noxious weed seed; the snippet did not
confirm whether red rice is on the current §361.6 list [7]. For Italy, the EU and Malaysia no listing or seed tolerance was found,
and the earlier request for it (`rice_pigmented--weedy-rice-legal-status`) stays open.

## Agronomic data

- **Life form / season:** Annual grass, rides the host rice crop's season. Ratoon or perennial behaviour of any weedy type:
  **Not sourced.**
- **Harvest pattern:** Not harvested. Seed **shatters before crop harvest** [5].
- **Days/years to first bearing:** One season; heading date is close to the crop's in transplanted systems, and
  panicle-to-heading time was the most variable trait compared, with awn length the least [9].
- **Climate zones:** Wherever rice is grown, tropical to temperate, including Mediterranean Europe, the southern US, California,
  Japan and northeastern China [1][5]. Elevation: Bhutan sampling to below 2,620 m (`rice-pigmented.md`, Finding 5).
- **Composition:** Not sourced. Many types have a red pericarp (`rice-pigmented.md` Finding 4); non-red types exist.
- **Edibility:** Not eaten on purpose in anything read. Red kernels spoil the look of milled rice and are colour-sorted out (`rice-pigmented.md` Finding 4).
- **Pollination:** Mostly self-pollinating like the crop; outcrossing with the crop **0.003-0.25%** [6].
- **Photoperiod sensitivity:** Heading-date and flowering-time divergence between weedy groups reported; photoperiod response
  itself: **Not sourced** [9].
- **Yield:** Weed seed yield per plant is lower than a crop plant's (`rice-pigmented.md` [3]); no per-ha figure. Yield **loss**
  to the host crop: Finding 3.
- **Water use:** Not sourced; takes the crop's.
- **Propagation:** Seed. Spread by contaminated seed, machinery and water (FAO) [5]; machinery and water routes **Not sourced.**
- **Labor:** Rogueing and hand weeding labour: Not sourced.
- **Soil:** Not sourced; loam burial study only [5].
- **Storage (postharvest):** Seed is shed; stored-seed dormancy outlasts storage in some red phenotypes and breaks sooner in others [5].
- **Establishment:** None. Emerges with the crop in direct seeding; deeper emergence than cultivars [9].
- **Cultivars:** Not cultivars: biotype groups. US **strawhull** and **blackhull** red rice [6]; Italian *crodo* (*sylvatica*) [1];
  Malaysian *padi angin* (imidazolinone-resistant populations [6]); Taiwanese weedy rice, shorter and awnless [9];
  Californian weeds with pigmented pericarp and awns [2].
- **Weather response:** Not sourced.
- **Water regime:** Establishes without flood in direct seeding; early deep flood suppresses weeds in barnyardgrass trials, but a
  direct test on weedy rice was **not found** [9].
- **Harvest stages / windows:** Not applicable; the weed's trade-off is for the farmer: shattered seed refills the bank.
- **Soil biology:** Not sourced.
- **Invasiveness / biosecurity:** Introduced and weedy in every rice region. US federal noxious-weed listing of *Oryza* red rice
  species [7]; EU, Italy and Malaysia listings not found (Finding 8). The seed is a notifiable contaminant of seed lots (FAO
  guidance that spread is by contaminated seed) [5].
- **Controlled environment:** Not applicable.

## Hazards

- **Yield loss and field abandonment** (Finding 3) [5]; mitigation: clean seed, stale seedbed, rotation, transplanting.
- **Herbicide-resistance transfer** from tolerant crop to weed, giving weeds the resistance gene (Finding 5) [6]; mitigation:
  rotate herbicide modes of action and establishment methods [10], and stewardship rules for tolerant varieties.
- **Quality downgrade of the milled crop:** red kernels colour-sorted out, dockage to grower (`rice-pigmented.md` Finding 4).
- **Cross to a deliberately pigmented crop:** white rice grown near a coloured crop can be contaminated the same way; the
  Camargue red rice is reported to have arisen from a white rice crossing a red weed (`rice-pigmented.md`, Finding 4).
- No toxin, allergen or ergot hazard was found for the plant itself.

## Uses and processing

- **Chain:** none for the weed as such. Contaminant stream: harvested paddy with weedy grain → hulling and milling → **colour-sorting**
  of red kernels from white → rejects (reject stream, destination and yield **not sourced**) (`rice-pigmented.md` Finding 4). Seed-lot
  cleaning cannot remove it: the seeds germinate with the crop (`rice-pigmented.md` Finding 4).
- **Breeding donor:** salt, blast, heat and submergence traits (Finding 7) [8].
- **Not otherwise detailed here:** use as feed or food: no information found. Used as a forage or green manure: Not sourced.

### Religious / ritual use

Not sourced. None found.

## Open research questions

1. **Legal status** in Italy, the EU, Malaysia and the US (current 7 CFR §361.6): the same gap as `rice_pigmented--weedy-rice-legal-status`.
2. **Seed longevity in soil as years** and the burial depth that matters: only emergence figures read (Finding 4).
3. **Colour-sorting yield fraction and what is done with rejects** (Uses): not sourced; request filed.
4. **Weed height, tillering, seed shed per plant and shattering timing** relative to the crop: qualitative only.
5. **Resistance to other herbicide-tolerant traits** and spread of resistance by gene flow outside the imidazolinones.
6. **Per-region cost of control** and competitive cultivars: not sourced.
7. **Regional split** (US, Italy, Malaysia, China) as separate rows: not proposed; reconsider if a later pass needs per-region traits.

## Estimates and derivations

**E1. China weedy-rice loss per infested hectare, about 1.1 t/ha.** Inputs: about 3 million ha infested and about 3.4 million t
lost per year [5]. Arithmetic: 3.4 / 3.0 = 1.13 t per infested ha. Range: the two figures come from one summary and may not
share a year or basis, so treat as 0.8-1.5 t/ha. A national paper giving loss per infested hectare would replace it.

## Sources

All read at search-snippet depth only; none was opened in full. Accessed 2026-12-18.

[1] Review of weedy rice biology and management, *Agronomy for Sustainable Development* (2017, doi 10.1007/s13593-017-0456-4):
worldwide weed, origin hypotheses (De Wet and Harlan 1975; seed-stock contamination in Brazil and Italy), spread with direct
seeding, beneficial traits, Italian classification.
[2] "Escape to Ferality: The Endoferal Origin of Weedy Rice from Crop Rice through De-Domestication," *PLOS ONE* (2016), PMC5035073:
Californian weeds from crop rice, awns, tillering and pigmented pericarp.
[3] Whole-genome study of 524 weedy and cultivated accessions, *Genome Biology* (2020, doi 10.1186/s13059-020-01980-x): repeated
independent origins, weedy adaptation at loci other than domestication targets.
[4] "Weedy rice (*Oryza* spp.): what's in a name," *Weed Science*: naming and classification dispute.
[5] FAO red-rice monograph (a1023e); the Agronomy (June 2024) review; a soil-burial study on weedy rice seed survival; an
Asian weedy-rice economics paper (agecon search record 164498) and associated search summaries: yield losses, shattering and
dormancy, seed load, burial emergence, China area and loss, Malaysia direct-seeding history, contaminated seed as the main
spread route.
[6] Reviews and trials on Clearfield rice and weedy rice (PMC4226343, PMC4947146; *Weed Science* papers on outcrossing and the ALS
mutations; the Malaysian imidazolinone-resistance review in *Weed Science*): outcrossing rates, Arkansas introgression,
Malaysian and Brazilian resistant populations, tropical risk.
[7] US 7 CFR Part 360 and Part 361 (eCFR and govinfo copies, Federal Register 2009 notice): red rice species as federal noxious
weeds; seed no-tolerance list; current §361.6 content not confirmed. An EU regulation (2022/1372) turned up on a rice nematode
and is not about weedy rice.
[8] Reviews on weedy-rice beneficial traits (*Frontiers in Agronomy* 2021, doi 10.3389/fagro.2021.642335; PMC7797629): salt
tolerance, blast resistance, heat and submergence screening.
[9] Studies on crop mimicry and emergence in weedy rice (PMC3689802, PMC5555466, PMC6265439, PMC4829852; Taiwan weedy-rice
paper; an Agronomy 2025 paper; a barnyardgrass seed-biology paper in *Weed Science*): mimicry traits, emergence timing, depth,
dormancy, shorter awnless forms.
[10] UC IPM rice weed-management pages, UC Davis integrated weed management in rice (2023), and a California stale-seedbed
germinability study in *Weed Technology*: stale seedbed, water seeding, drill seeding, rotation of methods.
