# Durum wheat (*Triticum durum*)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/wheat-durum.md`
**Researched:** 2026-11-28 (updated 2026-12-07 against the current template:
added a structured Religious / ritual use block, the durum semolina-extraction
yield, and the green-harvest (freekeh) harvest-stage trade-off, and mapped the
crop's uses and operations to `crops/metadata/use-types.json` and
`crops/metadata/activities.json`.)

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Triticum durum* Desf. (= *T. turgidum* subsp. *durum*; Poaceae): **durum** /
**pasta wheat** — the **tetraploid (AABB), free-threshing** wheat, the **hardest**
wheat and **~5% of the world crop** (the second wheat after hexaploid bread wheat)
[1][4]. This is the `wheat_durum` row, a child of the genus-level **`wheat`** row
(`wheat.md`), which holds the biology shared across all *Triticum*; **this doc
covers only what is specific to durum**, citing the shared material to `wheat.md`
[4].

- **Related wheat rows:** **`wheat_durum_spring`** (the spring-durum row — most
  North American durum is spring-sown; see Finding 3), **`wheat_bread`**
  (*T. aestivum*, the hexaploid bread pole it contrasts with), and the other
  species rows [1][4].
- **Key genetic difference from bread wheat:** durum is **tetraploid and lacks the
  D genome**, so it does *not* have bread wheat's *Glu-D1* bread-making gluten —
  the reason durum is a **pasta**, not a leavened-bread, wheat (Finding 1)
  [2][4].

No new rows are proposed from this pass.

## Research findings

**Finding 1 — hard, vitreous and yellow: the semolina-and-pasta wheat.** Durum's
grain is the **hardest and most vitreous** of the wheats, with a **yellow
endosperm** (from **carotenoid pigments**, chiefly lutein) [2]. It is milled not
to fine flour but to coarse **semolina**, and its **strong gluten, yellow colour
and firmness** make it the wheat for **pasta, couscous, bulgur and freekeh**, plus
dense Mediterranean/North-African **durum breads** [1][2]. Because it is
tetraploid and **lacks the D genome**, it makes **poor leavened bread** compared
with `wheat_bread` — a different end-use pole of the same hardness/gluten axis the
genus logs at schema Entry 52 (hard, strong, vitreous → pasta) [2][4].

**Finding 2 — for pasta, protein content matters more than gluten strength.**
Contrary to the common assumption, a Canadian Grain Commission study found
**protein content has a much greater effect on cooked-pasta firmness than gluten
strength**, with gluten strength helping mainly at commercial protein levels
(~13-15%) and little at very low (~11%) or very high (~17%) protein [2]. Gluten
strength also matters **less for high-temperature-dried pasta** than for low-
temperature drying [2]. Two further quality traits are durum-specific: the
**yellow pigment** (carotenoids), degraded by **lipoxygenase and peroxidase**
during processing, and **gluten-strength marker types** (LMW-glutenin / γ-gliadin
genotypes) whose link to cooking quality is **debated** and secondary to protein
[2].

**Finding 3 — a hot, dry-zone crop: concentrated, drought-exposed and volatile.**
Durum is grown largely in **risky, drought-prone zones** — **North America
dominates supply** (Canada typically ~**7.8 Mt**, about **three times US +
Mexico**; within the US, **North Dakota + Montana = 93%** of the crop), with
**Italy** (Canada's largest customer) and **North Africa** the other major regions
[1]. Most North American durum is a **spring wheat** (sown ~May, harvested ~Sept),
putting it in the **hot, dry summer window** that drives its losses; **drought and
heat are the primary yield limiters**, production swings hugely year to year (a
2021 western-Canada drought cut output ~53%), and climate change is projected to
worsen this [1]. (The winter/spring developmental machinery itself is genus-
shared; see `wheat.md` [4].)

**Finding 4 — durum accumulates cadmium: a species-specific food-safety trait
managed by cultivar.** Durum takes up more **cadmium** into the grain than bread
wheat, enough to be a food-safety concern and a breeding target [3]. A single
locus, **Cdu1 on chromosome 5B**, explains roughly **80-90% of the variation** in
grain cadmium, acting mainly through **root-to-shoot transport** (not whole-plant
uptake); **low-cadmium cultivars** are bred using markers (e.g. *usw47*,
*ScOPC20*), **high-cadmium alleles give ~2.4× higher seed cadmium**, and the **EU
limit for durum grain is 0.18 mg/kg** [3]. This is a **site-sourced contaminant
taken up into the edible grain** (schema Entry 62) and a **legal content limit on
the product** (schema Entry 64) — a hazard bread wheat shares far less, and one
whose mechanism is actually **less well mapped in durum** than in bread wheat [3].

## Agronomic data

Values below are durum-specific; items uniform across *Triticum* are stated
briefly and cited to `wheat.md` [4].

- **Life form / season:** Annual grass; **mostly spring-sown** in North America,
  **winter durum** in the Mediterranean (Finding 3) [1][4].
- **Harvest pattern:** **Single annual harvest** at grain maturity, combine-cut
  [4].
- **Days/years to first bearing:** One season; precise days-to-maturity **Not
  sourced** [1].
- **Climate zones:** **Hot, dry (semi-arid/Mediterranean) adapted**; less cold-
  hardy than bread wheat, hence spring culture in cold-winter zones; drought/heat-
  exposed (Finding 3) [1].
- **Composition:** Hard, **vitreous, high-protein, yellow** (carotenoid)
  endosperm; durum pasta quality rises with **protein (~commercially 13-15%)**
  (Finding 2) [2]. Whole-grain macronutrients are close to the genus figure
  (~340 kcal/100 g); a clean durum-specific per-100 g set was **Not sourced** [4].
- **Edibility:** Not raw-palatable; **milled to semolina and cooked** (pasta,
  couscous); free-threshing (no dehulling) (Finding 1) [2][4].
- **Pollination:** **Self-pollinating** — genus-shared [4].
- **Photoperiod sensitivity:** **Long-day** — genus-shared [4].
- **Yield:** **Lower and more variable than bread wheat**, being in drought-prone
  zones (e.g. ~53% Canadian drop in 2021); no stable per-ha durum figure sourced,
  but it sits at the low, volatile end of the genus spread (Finding 3) [1][4].
- **Water use:** Genus-shared (~450-650 mm ETc), but durum is grown where that
  water is often **not met**, so it is frequently **drought-stressed** (Finding 3)
  [1][4].
- **Propagation:** **Seed**, pure-line varieties; semidwarf backgrounds; durum
  breeding targets **gluten strength, yellow pigment, low cadmium and disease**
  (Findings 2, 4) [2][3].
- **Labor:** Fully mechanised; no labour-hour figure sourced. **Not sourced.**
- **Soil:** pH ~6.0-7.5 (genus-shared). Durum is **reportedly more salt-sensitive
  than bread wheat** (which carries D-genome Na-exclusion), but this was **Not
  sourced** this pass and is flagged as an open question [4].
- **Storage (postharvest):** **Dry grain**, as for the genus; the durum-specific
  storage concern is carrying **cadmium** and mycotoxins into product (Finding 4)
  [3][4].
- **Establishment:** **Drilled** dense stand; no nursery stage [4].
- **Cultivars:** Durum cultivars selected for **strong gluten, high/stable yellow
  pigment, low grain cadmium (Cdu1 low allele), and rust/FHB resistance**; named
  North American and Mediterranean lines exist (not enumerated here) [2][3].
- **Weather response:** **Drought and heat at grain-fill are the dominant stresses**
  (more limiting than for bread wheat given where durum grows); frost a hazard,
  not a quality event (Finding 3) [1][4].
- **Water regime:** **Rainfed/irrigated**, not paddy [4].
- **Harvest stages / windows:** Normally a **single** uniform-ripening grain stage
  [4]; the genus grain-vs-forage trade-off and harvest index (~0.5) are in
  `wheat.md` [4]. Durum-specific trade-off: the crop can instead be cut **green at
  the milk stage for freekeh** (roasted green wheat), which forecloses the mature
  semolina/pasta harvest of that portion (see Uses) [6].
- **Soil biology:** Rotation cereal; **volunteer durum** a disease green bridge
  (genus-shared) [4].
- **Invasiveness / biosecurity:** Not a serious invasive; jointed-goatgrass gene
  flow and **Ug99** stem-rust quarantine apply (genus-shared); FHB/DON is a durum
  concern with a **higher EU DON limit (1,750 ppb) than common wheat** [4].
- **Controlled environment:** Not sourced; a field crop [1].

## Hazards

- **Cadmium (durum-specific).** Durum accumulates more grain **cadmium** than
  bread wheat; managed by **low-cadmium cultivars** (Cdu1 locus) and capped by the
  **EU durum-grain limit of 0.18 mg/kg** (Finding 4; schema Entries 62, 64) [3].
- **Genus-shared hazards (see `wheat.md`):** **ergot** (*Claviceps purpurea*),
  **Fusarium head blight DON** (EU limit **1,750 ppb** for unprocessed durum, vs
  1,250 for common wheat), the **rusts** (incl. **Ug99**), and **gluten-related
  disorders** (durum contains gluten and is unsafe in coeliac disease) [4].

## Uses and processing

- **Chain (the defining use — pasta):** grain → **milled to semolina** (coarse,
  not fine flour; **~62-66% semolina**, ~70-75% total milling yield, higher from
  larger, more-vitreous kernels) → **extruded/shaped and dried** → **pasta**; also
  **couscous** (rolled, steamed semolina granules) and **bulgur** (parboiled, dried
  and cracked wheat) (Finding 1) [1][2][5].
- **Chain (freekeh — green, roasted):** durum cut **green, at the milk stage** →
  briefly dried → **burned/roasted until the glumes char** (the smoky flavour) →
  **rubbed** to strip the chaff (Arabic *farīk*, "to rub") → sun-dried for storage →
  optionally **cracked**. Harvesting green for freekeh **forecloses the mature
  semolina/pasta harvest** of that portion (a durum harvest-stage trade-off) [6].
- **Chain (bread):** semolina/flour → dense **Mediterranean & North-African durum
  breads** (durum makes poorer *leavened* loaves than bread wheat) [1][2].
- **Chain (byproducts):** **bran/middlings** from milling → feed; **straw** a
  co-product (genus-shared) [4].
- **Not otherwise detailed here:** pasta-drying specifications and pigment-retention
  figures were not chased down this pass [2]; the semolina-extraction yield is now
  sourced (~62-66% semolina) [5].

### Religious / ritual use

The genus rule that **wheat** is the required grain for the Eucharist and Passover
matzah is in `wheat.md` [4]; durum has **no durum-specific religious requirement**.
As a wheat it is valid for the **unleavened** ritual uses that accept any wheat
(the Latin-Rite host, Passover matzah) [4], but it is **excluded from the leavened
ritual breads** (Jewish challah, Orthodox prosphora): lacking the D genome, durum
cannot form the gas-trapping gluten those risen loaves need (Finding 1) [2][4].

## Open research questions

- **Durum's salinity sensitivity vs bread wheat** (the expected D-genome Na-
  exclusion difference) was **not sourced** this pass — flagged under Soil [4].
- **A clean durum-specific per-100 g composition** and a **stable per-ha yield**
  figure were not sourced [1][4].
- **Days-to-maturity and labour-hours** were not sourced [1][2].
  (The semolina-extraction yield is now sourced [5].)
- **The γ-gliadin / LMW-glutenin cooking-quality link** is debated in the sources
  (protein content dominates) and not resolved (Finding 2) [2].
- Shared-biology gaps (FAOSTAT 2023 table, Karnal bunt/wheat blast, hybrid-seed
  methods) are tracked under the `wheat` row's requests, not duplicated here [4].

## Sources

[1] Production, geography and taxonomy sources (USDA FAS and U.S. Wheat Associates
durum outlooks, trade reports, and the durum-share/ploidy material compiled for
the genus doc). Supplied: durum as the tetraploid (AABB) pasta wheat, ~5% of the
world crop; North American dominance (Canada ~7.8 Mt, ~3× US + Mexico; ND + MT =
93% of US durum), Italy and North Africa as the other major regions; spring-sown
timing; and drought/heat as the primary, climate-amplified yield limiters (incl.
the ~53% 2021 Canadian drop). Accessed 2026-11-28, search snippets only; trade
figures are year-specific.

[2] Pasta- and semolina-quality literature (Canadian Grain Commission durum
breeding/quality pages and pasta-quality studies). Supplied: the hard, vitreous,
yellow (carotenoid) endosperm milled to semolina; that protein content affects
cooked-pasta firmness more than gluten strength (and strength matters less for
high-temperature drying); lipoxygenase/peroxidase degradation of yellow pigment;
and that LMW-glutenin / γ-gliadin cooking-quality links are debated. Accessed
2026-11-28, search snippets only.

[3] Cadmium literature (PMC articles on durum grain-cadmium genetics, an AGRIS/FAO
marker-panel record, an NDSU low-uptake-QTL study, and a 2026 IJMS review).
Supplied: durum's higher grain-cadmium accumulation; the Cdu1 locus on 5B
explaining ~80-90% of variation via root-to-shoot transport; low-cadmium cultivars
and markers (usw47, ScOPC20); ~2.4× higher seed cadmium from high-cadmium alleles;
the EU durum-grain limit of 0.18 mg/kg; and that cadmium is less well mapped in
durum than in bread wheat. Accessed 2026-11-28, abstracts/snippets only.

[4] Internal project reference — `wheat.md`, the genus-level `wheat` (*Triticum*
spp.) row, and `wheat-bread.md` (*T. aestivum*) — cited for the biology shared
across wheats and not repeated here (vernalization and the winter/spring split,
long-day photoperiod, self-pollination, water/salinity baseline, the fungal-toxin
and gluten hazards with their EU DON limits, the rust/biosecurity complex, and the
yield spread) and for the D-genome bread-making contrast, the genus-level religious rule, the
grain-vs-forage harvest trade-off and the harvest index. Accessed 2026-11-28; the
genus-shared additions read 2026-12-07.

[5] Durum milling / semolina-yield sources (U.S. Wheat Associates San Joaquin
durum crop-quality reports and Canadian Grain Commission durum harvest-quality
data, plus a durum grain-tissue milling study). Supplied: semolina extraction
~62-66% of cleaned grain with ~70-75% total milling yield, higher from larger,
more-vitreous kernels, and that ash/colour rise sharply above ~65% extraction.
Accessed 2026-12-07, search snippets only; figures come from different test mills
and are not directly interchangeable.

[6] Freekeh-process sources (Wikipedia "Freekeh"; ancient-grain and baking-trade
descriptions). Supplied: that freekeh is durum cut **green at the milk stage**,
briefly dried, then **burned/roasted until the glumes char** (the smoky flavour),
**rubbed** to strip the chaff (Arabic *farīk*, "to rub"), sun-dried for storage,
and optionally cracked. Accessed 2026-12-07, search snippets only; the
accidental-fire origin story is anecdotal.
