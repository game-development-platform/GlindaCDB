# Bread wheat (*Triticum aestivum*)

**Category:** Cereal · **Path:** `crops/raw-data/cereal/wheat-bread.md`
**Researched:** 2026-11-28 (updated 2026-12-07 against the current template:
added a structured Religious / ritual use block, carried milling yield fractions
and the grain-vs-forage harvest trade-off from the updated `wheat.md`, and mapped
the crop's uses and operations to `crops/metadata/use-types.json` and
`crops/metadata/activities.json`.)

This file is original research synthesis, compiled from the public sources
listed at the end of the document, with citations tracking each sourced
claim. The sources retain their own copyright/license; this synthesis is
licensed under this project's MIT license (see repository `LICENSE`).

## Naming and scope

*Triticum aestivum* L. (Poaceae): **bread wheat** / **common wheat** — the
**hexaploid (AABBDD), free-threshing** wheat that is **~95% of the world wheat
crop** and the grain meant by "wheat" in most food contexts [1]. This is the
`wheat_bread` row, a child of the genus-level **`wheat`** row (`wheat.md`), which
holds the biology shared across all *Triticum* — vernalization and the winter/
spring split, the long-day photoperiod response, predominant self-pollination,
water and salinity needs, the fungal-toxin and gluten hazards, and the order-of-
magnitude yield spread [5]. **This doc covers only what is specific to bread
wheat**; the shared material is not repeated and is cited to `wheat.md` [5].

- **Within *T. aestivum*:** subsp. *aestivum* proper is the bread wheat here;
  the **club** (compact-eared, soft) and **spelt** (hulled) forms are sometimes
  treated as subspecies of *T. aestivum* but have **their own rows**
  (`wheat_club`, `wheat_spelt`). Minor hexaploid forms (macha, vavilovii,
  Indian dwarf) are not covered [1].
- **Not this row:** tetraploid **durum** (`wheat_durum`, pasta wheat) and the
  diploid/tetraploid **hulled** wheats (`wheat_einkorn`, `wheat_emmer`,
  `wheat_khorasan`) — all distinct species rows [1][5].

No new rows are proposed from this pass.

## Research findings

**Finding 1 — the D genome is what makes bread.** Bread wheat is the only wheat
with the **D genome** (contributed by *Aegilops tauschii* in the hexaploidisation
that made *T. aestivum*), and the D genome carries the **high-molecular-weight
glutenin subunits at the *Glu-D1* locus** that give dough the **strong-yet-
extensible gluten** needed to trap gas and rise into a **leavened loaf** [1][2].
This is the concrete reason bread wheat, not tetraploid **durum**, is the bread
grain: introducing bread-wheat *Glu-D1* alleles *into* durum measurably raises its
dough strength, and the *Glu-D1* alleles are among the strongest genetic
determinants of baking quality — **Dx5+Dy10 (allele *Glu-D1d*)** gives stronger
dough than **Dx2+Dy12 (*Glu-D1a*)**, though extreme strength can over-stiffen
dough, so **large loaf volume needs a balance of elasticity and extensibility**,
not raw strength [2]. (That a *structural* grain trait, not the protein figure,
sets the product is logged for the genus at schema Entry 52 [5].)

**Finding 2 — the crop is traded and used as market classes, not as one grain.**
Bread wheat is sorted into **commercial classes** defined by **grain hardness ×
bran colour × season**, each with its own protein level and end use [3]:
- **Hard red winter (HRW)** — the largest US class; ~10-13.5% protein; **bread,
  rolls, all-purpose flour, Asian noodles, flatbread** [3].
- **Hard red spring (HRS)** — the **highest-protein** class (~12-16.5%); **yeast
  breads, hearth breads**, and a **blending improver** for weaker flour [3].
- **Soft red winter (SRW)** — low protein (~8.5-10.5%), weak gluten; **cakes,
  cookies, crackers, pastries, pretzels** [3].
- **Soft white (SW)** — low protein, white bran; **noodles, crackers, cakes,
  pastries, confectionery** [3].
- **Hard white (HW)** — the newest class, hard like red but white-branned;
  **noodles and bread-type products** [3].
The split tracks the gluten/hardness logic of Finding 1: **hard, high-protein,
strong-gluten → bread; soft, low-protein, weak-gluten → cake/pastry** [3].

**Finding 3 — the dominant food grain, and the main dietary vehicle for gluten.**
At ~95% of all wheat, bread wheat is the single most important source of **leavened
bread, most flour, many noodles and much of the world's wheat calories** [1]. It
is therefore also the principal dietary source of **gluten**, so the gluten-
related disorders described for the genus (coeliac disease ~1%, wheat allergy,
non-coeliac sensitivity) fall mostly on bread-wheat foods [5].

## Agronomic data

Values below are bread wheat specifically; items that are uniform across *Triticum*
are stated briefly and cited to `wheat.md` [5].

- **Life form / season:** Annual grass, **winter or spring** habit (the
  vernalization split is genus-shared) [5].
- **Harvest pattern:** **Single annual harvest** at grain maturity, combine-cut
  [5].
- **Days/years to first bearing:** One season (~4-5 months spring; ~8-10 months
  winter incl. over-wintering). Precise range **Not sourced** [5].
- **Climate zones:** The most widely grown and adaptable wheat — temperate core,
  into subtropics and high elevation; **vernalization** for winter types [1][5].
- **Composition:** Whole-grain per 100 g ≈ **340 kcal, 72 g carbohydrate, 13.2 g
  protein, 10.7 g fibre, 2.5 g fat** (genus-shared figure) [4]. **Protein by
  class:** ~8.5-10.5% (soft) up to ~16.5% (hard red spring) (Finding 2) [3].
- **Edibility:** Not raw-palatable; **milled to flour and baked/cooked**;
  free-threshing, so **no dehulling** step (unlike einkorn/emmer/spelt) [1][5].
- **Pollination:** **Self-pollinating** (~0.1-5.6% outcross) — genus-shared [5].
- **Photoperiod sensitivity:** **Long-day** for flowering (PPD-1); genus-shared;
  not a tuber/bulb crop [5].
- **Yield:** Follows the genus spread — world avg **~3.6 t/ha**, intensive **~9+
  t/ha**, rainfed **~1.3 t/ha**; bread wheat is the crop those figures mostly
  describe [5].
- **Water use:** **~450-650 mm** ETc for high yield; stage Kc ~0.3-0.4 → 1.05-1.2
  → 0.2-0.25 (genus-shared) [5].
- **Propagation:** **Seed**, true-breeding pure-line varieties; semidwarf **Rht
  (Norin 10)** backgrounds dominate modern bread wheat; hybrid bread wheat is
  minor [5].
- **Labor:** Fully mechanised; no labour-hour figure sourced. **Not sourced.**
- **Soil:** pH ~6.0-7.5; **moderately salt-tolerant** (ECe ~6 dS/m for 0% loss),
  genus-shared [5].
- **Storage (postharvest):** **Dry grain** at ≤13-14% moisture keeps for years;
  storage insects/fungi and carried-in mycotoxins are the risks [5].
- **Establishment:** **Drilled** as a dense stand; no nursery/transplant stage
  [5].
- **Cultivars:** Thousands, grouped by **class** (HRW, HRS, SRW, SW, HW; Finding
  2) and **semidwarf Rht** background [3][5]. *Glu-1* glutenin alleles (e.g.
  *Glu-D1d* 5+10) are used as **baking-quality markers** (Finding 1) [2].
- **Weather response:** **Winterkill** (winter types), **frost sterility** at
  flowering, **heat/drought at grain-fill** shrivel grain; frost is a hazard, not
  a quality event (genus-shared) [5].
- **Water regime:** **Rainfed/irrigated**, not paddy [5].
- **Harvest stages / windows:** **Single** uniform-ripening grain stage; the genus
  grain-vs-forage trade-off and harvest index (~0.5) are covered in `wheat.md` [5].
  Bread-wheat specific: it is the **main dual-purpose wheat** — autumn-sown **hard
  red winter** is the classic **graze-and-grain** crop (grazed through winter, then
  left to grain) [5].
- **Soil biology:** Rotation cereal; **volunteer bread wheat** is a disease green
  bridge (genus-shared) [5].
- **Invasiveness / biosecurity:** Not a serious invasive; **jointed goatgrass**
  gene flow and **Ug99 stem rust** quarantine apply to bread wheat as the main
  host (genus-shared) [5].
- **Controlled environment:** Dwarf bread-wheat lines have been studied for
  closed/space life-support systems; no specific trial figure sourced here.
  **Not sourced.**

## Hazards

Bread wheat's hazards are the genus set (see `wheat.md`): **ergot** (*Claviceps
purpurea*, regulated alkaloids), **Fusarium head blight DON** (regulated
mycotoxin), the **rusts** (incl. **Ug99** stem rust), and **gluten-related
disorders** [5]. The one bread-wheat emphasis is that, as the dominant gluten
food, it is the **main dietary exposure** for coeliac disease (~1% of people) and
wheat allergy [5]. No bread-wheat-specific hazard beyond the genus set was found
this pass.

## Uses and processing

- **Chain (the defining use — leavened baking):** grain → **milled** to white or
  whole flour (at the genus extraction fractions — ~72-76% white, ~100% wholemeal,
  with ~12-14% bran and ~2.5% germ removed for white; see `wheat.md`) → **kneaded
  and fermented** (the D-genome gluten network traps CO₂) → **risen bread, rolls,
  buns** (Finding 1) [1][2][5].
- **Chain (other food):** flour → **noodles, flatbreads, cakes/pastries/biscuits**
  (soft classes), **couscous/bulgur**, breakfast cereals; **bran and germ** are
  milling byproducts (germ → wheat-germ oil) [3][5].
- **Chain (non-bread):** grain → **malted, fermented** (beer, spirits), **vital
  wheat gluten/seitan**, industrial **starch**; **straw** is a major co-product
  [5].
- **Not otherwise detailed here:** class-by-class utilisation shares (bread vs
  pastry vs export) were not sourced [3]; milling-extraction fractions are carried
  from `wheat.md` [5].

### Religious / ritual use

The rule that makes **wheat** the required grain for the Eucharist and for Passover
matzah is genus-level and is set out in `wheat.md` [5]. What is specific to **bread
wheat** is **leavening**: a risen ritual loaf depends on the strong, gas-trapping
**D-genome gluten** that defines bread wheat (Finding 1), so the **leavened**
sacramental and ritual breads are bread wheat in particular.

- **Eastern Christianity (prosphora):** the Orthodox and Byzantine-Catholic
  Eucharist uses a small **leavened** loaf of wheat flour, yeast, water and
  (usually) salt [6].
- **Judaism (challah):** the Sabbath / festival **challah** is a yeast-**leavened**
  wheat bread [6]. Passover **matzah** is the opposite case — deliberately
  *unleavened* — so it does not need bread wheat's gluten strength and is a
  genus-level wheat use, not a bread-wheat-specific one [5].
- **Western Christianity:** the Latin-Rite host is **unleavened** and so is a
  genus-level wheat use [5]; where a tradition uses **leavened** communion bread,
  that is again specifically a bread-wheat product (Finding 1).

## Open research questions

- **A direct hexaploid-vs-durum baking comparison** with *Glu-D1* 5+10 held
  constant in both backgrounds was not found — the evidence is from durum
  introgression and separate bread-wheat near-isogenic lines, which conflict
  somewhat (Finding 1) [2].
- **National utilisation shares by class/end use** (bread vs pastry vs export)
  were not sourced — only qualitative class uses (Finding 2) [3].
- **Days-to-maturity and labour-hours** were not sourced [3][5].
  (Milling-extraction fractions are now carried from `wheat.md` [5].)
- Shared-biology gaps (FAOSTAT 2023 table, Karnal bunt/wheat blast, hybrid-seed
  methods) are tracked under the `wheat` row's requests, not duplicated here [5].

## Sources

[1] Taxonomy, ploidy and crop-share sources (wheat-evolution reviews and genome
literature, as compiled for the genus doc). Supplied: *T. aestivum* as the
hexaploid (AABBDD) free-threshing common wheat, the D genome from *Aegilops
tauschii*, bread wheat as ~95% of the world crop, and the subspecies/club/spelt/
durum delineations. Accessed 2026-11-28, search snippets/abstracts only.

[2] Glutenin-subunit and dough-quality literature (a D-genome durum-introgression
study and Chinese/Indian *Glu-D1* near-isogenic studies, via journal and AGRIS
abstracts). Supplied: the D genome's HMW glutenin (*Glu-D1*) basis for bread-
making; that bread-wheat *Glu-D1* alleles raise durum dough strength; the
Dx5+Dy10 (*Glu-D1d*) vs Dx2+Dy12 (*Glu-D1a*) strength ranking; and that large loaf
volume needs an elasticity/extensibility balance rather than maximum strength.
Accessed 2026-11-28, abstracts/snippets only; the hexaploid and durum results
conflict somewhat.

[3] US wheat-class references (U.S. Wheat Associates, university extension wheat-
class guides, and the USDA grain standards). Supplied: the six US classes (HRW,
HRS, SRW, SW, HW, plus durum as the non-bread class), their approximate protein
ranges, and their end uses; and that US output skews winter/red/hard. Accessed
2026-11-28, search snippets only; national utilisation shares not found.

[4] Composition sources (a PMC composition table and flour-nutrition databases, as
for the genus doc). Supplied: the whole-grain per-100 g figures used here.
Accessed 2026-11-28, search snippets only.

[5] Internal project reference — `wheat.md`, the genus-level `wheat` (*Triticum*
spp.) row — cited for all biology shared across wheats and not repeated here:
vernalization and the winter/spring split, the long-day photoperiod response,
predominant self-pollination and isolation distances, water/salinity needs, the
fungal-toxin (ergot, Fusarium DON) and gluten hazards, the rust/biosecurity
complex, the semidwarf Rht breeding history, the yield spread, the milling-yield
fractions, the grain-vs-forage harvest trade-off and harvest index, and the
genus-level religious rule that wheat is the required grain (with the unleavened
matzah / Latin-host cases). Accessed 2026-11-28; the genus-shared additions read
2026-12-07.

[6] Sacramental / ritual leavened-bread sources (Wikipedia "Prosphora" and
"Sacramental bread"; challah bread references). Supplied: that the Eastern
Orthodox / Byzantine-Catholic Eucharist uses a small **leavened** wheat-flour loaf
(prosphora, with yeast, water and usually salt), and that the Jewish Sabbath /
festival challah is a yeast-**leavened** wheat bread — the leavened ritual breads
that, by Finding 1, require bread wheat's D-genome gluten. Accessed 2026-12-07,
search snippets only.
