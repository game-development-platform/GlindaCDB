# Schema exceptions: postharvest, processing and products

Part of the schema exceptions log. Rules, statuses and the full index are in
[`../schema-exceptions.md`](../schema-exceptions.md).

Entries marked "imported" came from earlier private notes kept before this log existed. Their **Seen in**
lists name crops, not checked Glinda docs: the facts have not yet been re-checked against the crop's
Glinda doc, and some of those crops have no Glinda doc yet. When a research run confirms one, replace the
plain name with the cropID, doc and Finding.

## 2 — Storage injury that is worse at a middle temperature than near freezing

- **Status:** OPEN (logged 2026-11-24; imported crops added the same day).
- **What doesn't fit:** "Storage (postharvest)" takes a regime, temperature, humidity and shelf life,
  and implicitly assumes colder is safer down to the freezing point. It has no way to record a danger
  band *above* the optimum where injury is faster than at the optimum itself, with symptoms that only
  show after removal.
- **Seen in:**
  - `peach` (`peach.md`, Finding 5): internal breakdown develops faster at 2-7 °C than at 0 °C or below,
    and shows only on ripening after storage.
  - `nectarine` (`nectarine.md`, Finding 2): the same disorder, with a 2.2-7.8 °C band.
  - `peach_low_chill` (`peach-low-chill.md`, Finding 7): injury can start below about 10 °C and is most
    severe in a 2.2-7.8 °C "killing zone"; storage is 0-1.1 °C; immature fruit are more susceptible and
    ripe fruit less so (a ripeness qualifier).
  - `pear` (`pear.md`, Finding 5): 2.5-10 °C is harmful to some cultivars; 'Bartlett' held there turns
    dry-textured with poor flavour; storage is at −1 °C.
  - Imported, the same band: plum, Japanese plum, apricot; Asian persimmon ('Fuyu' hurt at 2-15 °C, worst
    at 5-7 °C, not at 0 °C).
  - Imported, related shapes that a danger-band field would also need to hold:
    - a time-temperature dose: eggplant (no injury at 10 °C; about 12 days at 7.2 °C, 6-7 days at 5 °C,
      1-2 days at 0 °C); sweet potato (weeks at 10 °C equal 1-2 days at 3-4.4 °C; shows only on cooking);
    - symptoms only after rewarming: pineapple;
    - a threshold that depends on ripeness: pepper, guava, papaya, cantaloupe;
    - a threshold that depends on where the fruit was grown: orange (Florida and Texas fruit stored at
      0-1 °C, California and Arizona fruit chilled below 3-5 °C);
    - a penalty for changing temperature: nectarine (moving from 0 to 5 °C after 1-2 weeks injures as
      badly as 5 °C throughout);
    - a squeeze between two disorders: pomegranate (chilling below 5 °C, husk scald at 7 °C or below
      after 3 months);
    - a deadline after leaving the store: taro (2 days).
- **Possible home:** a storage sub-field for a "danger band" (range, time to injury, delayed-symptom
  flag), separate from the chilling threshold, with optional ripeness, origin and dose qualifiers.

## 41 — Ripening off the plant, or a conditioning step before the product is usable

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Edibility" says what preparation is needed and "Storage" gives a regime. Neither
  records that the harvested product must ripen or be conditioned off the plant, under what conditions,
  for how long, and what happens when that fails.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Agronomic data, Edibility): the fruit is climacteric and
    softens off the tree, but sugar does not rise, so non-melting cultivars are bred to be picked
    tree-ripe.
  - `pear` (`pear.md`, Finding 4): winter cultivars need 15-60 days at −1 °C by cultivar (or ethylene at
    100 µL/L, 20 °C, 2-3 days) before they will ripen, then 4-9 days at 15-24 °C; unchilled fruit shrivel
    without ripening; most fail to soften at 30 °C.
  - `pear_low_chill` (`pear-low-chill.md`, Finding 4): picked hard as it yellows and ripened off the
    tree; Florida ripens it at room temperature, while Oklahoma says hybrids need 2 days to 2 weeks of
    chilling first or they shrivel and rot; the imported 15.5-18 °C window for 'Kieffer' was not re-found
    this pass (request `pear_low_chill--kieffer-ripening`).
  - `satsuma` (`satsuma.md`, Finding 3): late cultivars ('Aoshima') are air-dried after harvest until
    they lose a few percent of their weight — a curing step that firms the rind — before they are placed
    in cool, humid storage.
  - `quince` (`quince.md`, Finding 2): climacteric; picked under-ripe on a ground-colour cue, cold-stored
    a few months, then given a warm room-temperature ripening step before it reaches processing quality.
  - `service_tree` (`service-tree.md`, Finding 1): the sorb fruit is hard and astringent at harvest and
    is edible only after **bletting** (over-softening), which turns it sweet and spiced-pear-like — the
    same inedible-until-bletted pattern as medlar (imported below), and often begun on the tree.
  - Imported: peach, plum, apricot, papaya, guava, kiwifruit (off-plant ripening); avocado (never ripens
    on the tree); banana (scheduled ethylene ripening at 14-18 °C over 4-10 days; fails above about 25
    °C); cantaloupe (softens but gains no sugar off the vine); honeydew (ethylene treatment); durian (the
    husk gives off ethylene); medlar (inedible until bletted, 2-3
    weeks cool or frost on the tree);
     Asian persimmon (astringent types need CO2 or ethanol
    treatment, drying, or freezing); Asian pear (climacteric in some cultivars, not others).
    Counter-cases: pomegranate and sweet cherry don't ripen off the plant.
- **Possible home:** a "Ripening / conditioning" line under "Storage" (required or not, regime, days,
  failure band, prerequisite cold).

## 42 — Quality or composition that changes in store or in the ground

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Storage" gives shelf life as a single end point. Many products change in value
  or composition while they keep: sugars convert, starch or sugar is respired away, a compound needed by
  a processor falls below a threshold, the product keeps growing, or cooking quality declines.
- **Seen in:**
  - `pear` (`pear.md`, Finding 5): two storage groups. Slow-senescing cultivars ('d'Anjou', 'Packham's
    Triumph') keep their ripening capacity but scald after removal; fast-senescing ones ('Bartlett',
    'Bosc', 'Comice') lose the ability to ripen after long storage and develop senescent scald.
  - `satsuma` (`satsuma.md`, Finding 3): stored late-season fruit mellows in the storehouse as acidity
    gradually falls over the winter, which is the point of the storage rather than a side effect.
  - Imported: potato (cold sweetening, reversed by warm reconditioning; light raises glycoalkaloids, see
    entry 63); sugar beet (piled roots respire about 0.25 kg of sugar per tonne per day, 0.55 if
    bruised); Jerusalem artichoke, salsify, scorzonera (inulin converts to sugars; canneries need
    scorzonera inulin at or below about 7%); jicama (starch to sugar in store); Chinese water chestnut
    and parsnip (sweetening; parsnip gets the same from 2 weeks at 0-1 °C as from 2 months of field
    frost); arrowroot (about 59% of extractable starch lost in 30 days); konjac (mannan falls once buds
    move in spring); common bean (hard-to-cook defect develops in storage); asparagus (keeps growing and
    bends in store); chayote (sprouts in store); sweet potato and rutabaga (grading or waxing resets
    storage life).
  - `rice_glutinous` (`rice-glutinous.md`, Finding 2 and Storage): cooked glutinous rice and pounded mochi **harden
    as they cool and age**, at a rate set by amylopectin chain length; fresh mochi keeps only days (3-5 d fresh,
    months frozen; blog-grade figures).
  - `rice_aromatic` (`rice-aromatic.md`, Finding 4): grain aroma (2AP) falls in store, fast in the first five weeks and by about 40-50% in three months at
    30 °C, while cold storage (4 °C) preserves it.
  - `maize_sweet` (`maize-sweet.md`, Finding 3): kernel sugar converts to starch after picking, half lost within
    24 h above 86 °F against 8% a day near freezing (Utah State); *se* and *sh2* types hold sweetness longer.
- **Possible home:** a "Change in store" line under "Storage" (what changes, rate, threshold, reversible
  or not).

## 43 — Product that improves with age

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Storage" assumes quality only declines.
- **Seen in (imported):** dried mandarin peel, *chenpi* (value rises with years of ageing); lemon
  (curing improves keeping and quality); persimmon tannin, *kakishibu* (aged 1-3 years).
  - `rice_aromatic` (`rice-aromatic.md`, Finding 4): **aged basmati** elongates more on cooking and is the trade grade; the same months of
    storage lower aroma, so ageing raises one quality and lowers another; the commercial ageing period was not sourced.
  - `rice_risotto` (`rice-risotto.md`, Finding 6): Carnaroli and other risotto rice is sold **aged** 12 months to
    several years in silos, said to make the grain hold shape and absorb more liquid; all claims are from sellers,
    with no independent measurement (snippet only).
- **Possible home:** a note under "Storage" or the processing chain (ageing period and value change).

## 44 — Very long keeping without cold storage

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** the counter-case to processing deadlines: products that keep for months without a
  cold store or processing, which changes how they can be traded and stockpiled.
- **Seen in (imported):** lingonberry (self-preserving fruit); tacca (tubers keep 6 months in pits);
  pickling melon (months at ambient, hung in rope).
- **Possible home:** an explicit "no deadline" value for the processing time limit, plus the ambient
  keeping period under "Storage".

## 45 — Ethylene sensitivity and incompatible storage mates

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Storage" covers one product at a time. Some products are damaged by very low
  ethylene, or give off enough to damage what is stored beside them.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Finding 5): ethylene released during dormant pruning aborts
    flower buds in 'UFO', so it is pruned only in summer (a field, not storage, ethylene sensitivity).
  - `pear` (`pear.md`, Finding 4): 'Bartlett' is the most ethylene-sensitive, 'd'Anjou' the least; stored
    pears are kept away from ethylene-producing produce; ethylene at harvest is under 0.1 µL/kg·h,
    peaking at 80-200 in 'Bartlett'.
  - `purple_passionfruit` / `yellow_passionfruit` (`passionfruit.md`, Finding 3): among the highest
    ethylene producers of any fruit (160-370 µL/kg·h at the climacteric peak), so it would over-ripen
    ethylene-sensitive produce stored with it; the yellow form is also force-ripened off-vine with 100
    ppm ethylene for 1-2 days.
  - `quince` (`quince.md`, Finding 2): gives off a strong scent and ethylene as it ripens, so it is
    stored apart from pears and apples to avoid tainting them and hastening their ripening.
  - `watermelon` (`watermelon.md`, Finding 2 and dessert Storage): dessert watermelon is a
    non-climacteric fruit that is nonetheless extremely sensitive to ethylene — even a very low
    concentration (~5 µL/L) causes softening, rind thinning and flesh-colour fading, so it is kept away
    from ethylene-producing produce.
  - Imported: kiwifruit (5-10 ppb softens fruit); kai-lan (1 ppm cuts shelf life
    about 30%); carrot (bitter from under 1 ppm; apples and pears are bad storage mates); celeriac
    (ethylene toughens roots).
- **Possible home:** "Ethylene: sensitivity and production" and "Do not store with" lines under
  "Storage".

## 46 — Processing capacity that limits harvest

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** the processing time limit is per lot. Where the processor can only take so much
  a day, that capacity sets how much can be harvested, or the harvest queues for a processing campaign.
- **Seen in (imported):** sugar beet (factories run about 90 days a year; roots queue in piles);
  arrowroot (a 48-hour limit after digging caps how much can be dug a day).
- **Possible home:** a "Processing capacity" note in "Uses and processing".

## 47 — Processing that depends on the weather

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** processing steps are recorded as fixed. Some need particular weather to work.
- **Seen in (imported):** maca (9-10 weeks of open-air drying with night freezes and day thaws forms its
  active compounds); ahipa (sun-sweetening of roots before market).
- **Possible home:** a weather condition on the processing step.

## 48 — Storage pests

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Storage" records regime and disorders but not insects that attack the stored
  product, or resistance to them.
- **Seen in (imported):** pigeon pea (bruchids and weevils); rice bean (resistant); chuin (seed beetle
  controlled by smoke, camphor and harvest timing).
  - `maize_flour` (`maize-flour.md`, Finding 4): whether soft kernels are more weevil-prone is unresolved across studies; no Andean or Hopi flour race was tested.
- **Possible home:** a "Storage pests" line under "Storage".

## 49 — Product eaten in grams

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Composition" assumes the product is food eaten by the plateful. For condiments
  and supplements, energy per kilogram hardly matters; what matters is pungency, active content or
  dose.
- **Seen in (imported):** horseradish, wasabi, maca.
- **Possible home:** a "Use intensity" note under "Composition".

## 50 — A living plant as the product

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Uses and processing" lists harvested organs. Sometimes the whole living plant is
  sold.
- **Seen in:**
  - `chinese_quince` (`chinese-quince.md`, Finding 3, Uses): a fruit tree grown across much of its
    introduced range as an ornamental and **bonsai** subject for its exfoliating patchwork bark, flowers
    and autumn colour — the living tree, not the fruit, is effectively the product.
  - `tachibana` (`tachibana.md`, Finding 3, Uses): Japan's native wild mandarin, whose near-inedible
    fruit is incidental — it is grown as a **shrine/palace/garden ornamental** and as the **miniature
    tree** in the Hinamatsuri doll display, so the living (often potted/miniature) plant is the product.
- **Seen in (imported):** Buddha's hand (sold as a potted plant).
- **Possible home:** an "Ornamental / living plant" use in "Uses and processing".

## 51 — Product made without growing the plant in a field

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** the template assumes a planted crop. Some plant products come from engineered
  crops producing a pharmaceutical, or from plant cells grown in bioreactors.
- **Seen in (imported):** transgenic carrot and tobacco cell culture (an approved enzyme drug); *Taxus*
  cell culture (paclitaxel).
- **Possible home:** a note under "Controlled environment", or a separate production-mode field. Not
  urgent.

## 52 — Product behaviour set by a structural trait

- **Status:** PROMOTED 2026-11-28 — became a Step 3 checklist angle and a note under the template's
  "Composition" bullet; see `checklist-additions.md`'s "2026-11-28 — product behaviour set by a structural
  trait" entry. (Imported 2026-11-24; "Seen in" list retained below as the evidence it was promoted on.)
- **What doesn't fit:** "Composition" gives amounts, not structure. Starch granule size changes how a
  starch settles and gels, and so what it is used for.
- **Seen in:**
  - `rice_risotto` (`rice-risotto.md`, Finding 1): the class is set by a **white-belly** opacity on one lateral
    face of the kernel (against the white **core** of Spanish pearled and sake rice), tied to creaminess and to
    breakage in milling (snippet only).
  - `rice_bomba` (`rice-bomba.md`, Finding 1): a **small white core** (about 19.5% of grain area, the smallest of the pearled cultivars
    tested, against 44.3% for white-belly Carnaroli) in a hard round grain sets the cooking class (long cooking, large length gain, high
    absorption) and brings a milling-breakage cost (partly verified; the table was an image).
  - `wheat` (`wheat.md`, Finding 4): the end-use class is set by **structural** grain traits, not the
    composition figure — **grain hardness** and **gluten (gliadin+glutenin) strength**, not protein
    percentage alone, decide whether a wheat becomes bread flour (hard, strong gluten), pasta semolina
    (durum, hardest) or cake/pastry flour (soft, weak gluten); the elastic gluten network is itself a
    structural property no "amount" captures.
  - `wheat_bread` (`wheat-bread.md`, Finding 1): the mechanistic instance — bread wheat's D-genome
    **HMW glutenin subunits at *Glu-D1*** (allele structure, e.g. Dx5+Dy10 vs Dx2+Dy12) set dough
    strength and loaf volume, and large loaves need an elasticity/extensibility *balance* rather than
    maximum strength; the glutenin-subunit composition, a structural/genetic trait, is the quality
    determinant, not the protein amount.
  - `wheat_durum` (`wheat-durum.md`, Finding 1): the hard/pasta pole — durum's **hard, vitreous grain
    structure** (milled to coarse semolina, not fine flour) and its gluten make it the pasta wheat, where
    bread wheat's softer, D-genome gluten makes the bread; the yellow carotenoid pigment is a further
    structural/quality trait no composition amount captures.
  - `wheat_einkorn` (`wheat-einkorn.md`, Finding 3): the weak-gluten pole — einkorn's **gliadin-over-
    glutenin gluten structure** gives a very low gluten index, so despite high protein it makes sticky,
    poorly-rising dough and is confined to cookies, unleavened foods and dry pasta rather than leavened
    bread; the glutenin/gliadin ratio, not the protein amount, is the determinant.
  - `wheat_emmer` (`wheat-emmer.md`, Finding 4): the intermediate point — emmer's gluten strength sits
    **below bread wheat but above einkorn**, bakeable but giving poorer leavened loaves than modern wheat;
    the gluten structure, not the amount, again sets the baking quality (completing the wheat spectrum
    bread > durum > emmer > einkorn).
  - `wheat_spelt` (`wheat-spelt.md`, Finding 4): the ploidy-doesn't-decide case — spelt shares bread
    wheat's **hexaploid AABBDD genome** yet bakes worse, because it carries **more gliadin and lacks key
    glutenin bands**, giving weaker, more extensible dough and lower loaf volume (so it also suits
    crackers/cookies); higher protein than bread wheat does not rescue the structure.
  - `wheat_club` (`wheat-club.md`, Finding 2): the soft/pastry pole — club is a **hexaploid bread-wheat
    subspecies** whose **soft, low-protein, uniformly weak gluten** makes it the classic **cake and
    pastry** wheat (blended into the Western White export grade), not a bread wheat; same genome as bread
    wheat, opposite end-use, set by the soft/weak-gluten endosperm, not the ploidy.
  - `rice_glutinous` (`rice-glutinous.md`, Findings 1-2): the null *Wx* allele (apparent amylose <2%) makes the whole
    class — sticky, cohesive, steamed rather than boiled, made into mochi — and the amylopectin chain-length profile
    sets a second axis, the hardening rate.
- **Seen in (imported):** edible canna (30-100 µm granules, among the largest known; fast settling, clear
  firm gels for glass noodles) vs arrowroot (fine granules).
  - `maize` (`maize.md`, Finding 5): kernel endosperm type (dent, flint, flour, waxy) and the *opaque-2* soft kernel against the hard-kernel QPM modifiers decide milling, cooking, nutrition and survival through harvest and storage.
  - `maize_dent` (`maize-dent.md`, Findings 1 and 2): the horny-to-floury endosperm ratio, read as test weight, density or floating kernels, sets dry-milling yield and breakage, and the grade table prices the lot on test weight, damage and BCFM.
  - `maize_sweet` (`maize-sweet.md`, Findings 1-3): the *su1*/*se*/*sh2* endosperm genotype sets sugar level and how fast
    it is lost after picking.
  - `maize_flint` (`maize-flint.md`, Findings 1 and 3): the hard vitreous endosperm sets milling behaviour (large grits, polenta, hominy) and
    costs 10-20% of yield against dent; screen retention is the milling measure and nitrogen shortage lowers it.
  - `maize_flour` (`maize-flour.md`, Findings 4 and 5): soft floury starch is the type's defining trait (against flint's hard shell); it is said to set grinding ease and storage-pest exposure, but only the pest evidence was found, and it conflicts (soft opaque-2 line more susceptible in one study, hardness unrelated in another).
- **Possible home:** a note under "Composition".

## 69 — A luxury product defined by extreme hand-processing labour

- **Status:** OPEN (first Glinda doc 2026-11-24).
- **What doesn't fit:** "Uses and processing" records the steps and any yield fraction, and "Labor"
  records field and harvest hours. Neither captures a processing step whose sheer manual labour per unit
  of finished product is the defining fact — the thing that makes the product rare, slow and expensive —
  rather than an ordinary cost line.
- **Seen in:**
  - `red_currant` (`red-currant.md`, Finding 6): Bar-le-Duc jelly is made by hand-seeding each whole
    berry with a sharpened goose quill (the *épépineuses*), ~7 seeds flicked from each of ~200 berries per
    85 g jar, with the whole run done in a single day; output is only ~5,000-20,000 jars a year and a
    worker manages "several kg/day". The labour, not any agronomic trait, is what defines the product.
- **Possible home:** a "Processing labour intensity" note under "Uses and processing" for steps whose
  per-unit hand labour defines the product.

## 70 — A processing step bounded on both sides, with an over-processing defect

- **Status:** OPEN (first Glinda doc 2026-11-25).
- **What doesn't fit:** the "Uses and processing" time limit records a minimum delay or a spoilage
  deadline (and minimum soak times are already judged covered there). It has no place for a processing
  step with a hard *ceiling* as well as a floor, where going too long causes a named quality defect
  rather than ordinary spoilage.
- **Seen in:**
  - `sour_cherry` (`cherry.md`, Finding 3): the post-harvest cold-water soak must run at least 4 but no
    more than 8 hours — under 4 h the fruit is too soft to machine-pit, over 8 h it bleaches and develops
    the "scald" defect — so the step has both a floor and a ceiling.
- **Possible home:** let the processing time limit carry a maximum as well as a minimum, with the defect
  that over-processing causes.

## 74 — A harvested product that must stay alive to be usable

- **Status:** OPEN (first Glinda doc 2026-12-08).
- **What doesn't fit:** "Storage" takes a regime, moisture and shelf life, and Entry 20 covers the
  viability of **propagation seed**. Neither holds a case where the **harvested product itself** — not
  planting stock — must remain **alive and able to germinate** to be usable for its **main processing
  route**, so that germination capacity becomes a graded quality spec and drives harvest timing, drying
  temperature and dormancy management in ways an ordinary dead-storable commodity does not.
- **Seen in:**
  - `barley` (`barley.md`, Finding 4 and Storage): **malting** barley must germinate on demand, so it is
    dried gently, held at controlled moisture, and allowed to **after-ripen past dormancy**; **pre-harvest
    sprouting ruins it**; and germination percentage is one of the malting-grade specs that, if unmet,
    downgrades the grain to feed — yet the grain is a **processing input, not seed for the next crop**.
- **Possible home:** a "Must remain viable" flag under "Storage" / the processing chain (the germination
  requirement, its grade threshold, and the handling it forces), distinct from propagation-seed viability
  (Entry 20). Would also cover other malting grains and any crop whose processing use needs live tissue.

## 76 — A product that exists only because the plant carries a fungal infection

- **Status:** OPEN (first Glinda doc 2026-12-17).
- **What doesn't fit:** "Soil biology" takes symbiont dependence and "Hazards" takes disease, but nothing holds a case
  where the **harvested product is itself a disease structure**: no infection means no product, the infection type sets
  quality (edible or spore-filled), and the harvest must be timed before the fungus sporulates.
- **Seen in:**
  - `rice_wild` (`rice-wild.md`, Finding 4): *Zizania latifolia* (jiaobai) forms its edible stem gall only when infected
    by the smut *Ustilago esculenta*; uninfected male plants flower and give no gall, the **mycelium type** gives the
    white gall and the **teliospore type** a dark spore-filled one, and the gall is cut before sporulation (about
    120-170 days after planting, weak).
  - `rice_wild_water_bamboo` (`rice-wild-water-bamboo.md`, Finding 1): the same gall in full; the fungus is carried in the perennial
    rhizome, stock must carry it, thick-walled spores make "black heart" and end market value, and a fungicide can advance the gall.
  - `rice_wild_water_bamboo_single_season` (`rice-wild-water-bamboo-single-season.md`, Hazards): inherits the gall and its black-heart deadline; the autumn window is the only cut.
  - `rice_wild_water_bamboo_double_season` (`rice-wild-water-bamboo-double-season.md`, Finding 5): the fungal load makes the stock drift, so seedlings are re-selected through a
    second nursery and cultivars come from elite variants; a bad generation can lose the gall.
- **Possible home:** a "Required symbiont or infection" line under "Soil biology", with the infection type, how stock is
  kept infected, and the harvest deadline.

## 86 — A processing step that destroys the trait that defines the product

- **Status:** OPEN (first Glinda doc 2026-12-18).
- **What doesn't fit:** Entry 52 records a structural trait that sets what the product is for, and Entry 70 a step
  bounded on both sides. Neither holds a case where the **ordinary processing for the parent crop removes the product's
  defining trait**, so the crop must be taken through a restricted route (whole-grain only, a gentler cook, no discarded
  soak water) and the trait has a measurable loss curve against each step.
- **Seen in:**
  - `rice_glutinous_black` (`rice-glutinous-black.md`, Findings 2 and 3): the anthocyanin pigment sits in the bran, so
    polishing removes it (loss not significant at about 2% degree of milling, 57-90% at 4-7%, about 100% at 9%); cooking
    cuts cyanidin-3-glucoside by 65-80% by method; and the 4-8 h soak that glutinous rice needs is itself a loss route.
  - `rice_pigmented` (`rice-pigmented.md`, Findings 2, 3 and 10): the red or black bran carries the pigment, so polishing removes the defining trait; Bhutan sells it semi-milled and Venere whole-grain. Bran-on rice keeps less well and cooks about 35-40 min. Parboiled Matta shows the reverse: a processing step (parboiling) supplies the colour. No red-bran milling curve sourced.
- **Possible home:** a "Trait retention by step" note under "Uses and processing", giving the retained fraction of the
  defining trait after each step.

## 96 — Quality set by a target moisture band, not by drier-is-safer

- **Status:** OPEN (logged 2026-12-19).
- **What doesn't fit:** "Storage" assumes the safe direction is drier. For popcorn, popping volume peaks in a band (12-14.5% across sources, 14.0% in one study), so the target is a band to hold, drying too fast cracks the endosperm, and a store in dry air can lose half a point in a day. The template has no field for a target moisture and a drying rate limit.
- **Seen in:**
  - `maize_popcorn` (`maize-popcorn.md`, Finding 1): target 13-14.5%; combine harvest at 14-18% and hand harvest at 18-20% so a drying step is required; store at 32-40°F with humidity control; whether going below the band ruins popping was not confirmed.
- **Possible home:** a "Target moisture band" line under Storage (band, harvest moisture, and the drying rate or humidity that keeps it).
