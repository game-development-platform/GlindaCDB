# Schema exceptions: stand life, harvest and field work

Part of the schema exceptions log. Rules, statuses and the full index are in
[`../schema-exceptions.md`](../schema-exceptions.md).

Entries marked "imported" came from earlier private notes kept before this log existed. Their **Seen in**
lists name crops, not checked Glinda docs: the facts have not yet been re-checked against the crop's
Glinda doc, and some of those crops have no Glinda doc yet. When a research run confirms one, replace the
plain name with the cropID, doc and Finding.

## 28 — Stand life, age-yield curve and replanting

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Life form / season" and "Days/years to first bearing" stop at first bearing.
  Nothing records how yield ramps up with age, when it peaks and declines, the economic replant point
  (often far shorter than the biological life), disease-limited stand life, how the stand renews itself,
  or field operations done only once per stand.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Life form / season and Days/years to first bearing): the
    Florida budget assumes first fruit in year 2, full yield from year 4, a 15-year horizon and 5% of
    trees dying and being replaced every year.
  - `pear` (`pear.md`, Days/years to first bearing and Life form / season): commercial yield from year
    3-4, rising to full production in year 8 (10, 20, 30, 35, 45-50 bins/acre), then 25 productive years;
    perry trees take a decade or more to bear and can stay fully productive for 250 years.
  - `pear_low_chill` (`pear-low-chill.md`, Finding 3): first significant crop in the 4th season, then
    2.5-9.9 lb/tree until a jump to 149-194 lb/tree in the 7th (Mississippi).
  - `purple_passionfruit` / `yellow_passionfruit` (`passionfruit.md`, Finding 4 and Stand life):
    plantings are replanted every 2-4 years, driven by disease (collar rot forces yellow replanting every
    30-35 months in Fiji) more than by the plant's own life; the purple runs about 4 years.
  - `red_currant` (`red-currant.md`, Finding 5 and Yield): *Eutypa lata* canker in the Netherlands is
    reported to cut plantation life from about 15 years to under 10, with the historical 15-20 t/ha yield
    no longer reliably reached; first fruit in year 2, peak by about year 5.
  - `yellow_pitaya` (`yellow-pitaya.md`, Finding 3 and Stand life): a documented ten-year Colombian
    commercial cycle — first harvest in year 3, full yield sustained years 5-8, declining in years 9-10,
    then the planting is replaced.
  - Imported: asparagus (no harvest in year 1, light in year 2, full from year 3; cutting in year 1 cost
    23% of the five-year yield; Fusarium decline at 8-20 years); sweet cherry (full at year 6, about 25
    years); plum (0.23 / 0.38 / 0.76 / 1.0 of full yield in years 4-7); mangosteen (6-20 years to bear);
    orange (20-year economic cycle vs centuries-old trees); blackberry (15-20 years commercial vs about
    6); black raspberry (virus limits stands to 2-3 years); mountain papaya (peaks in years
    4-5, 7-8-year cycle); babaco (26-month rotation); pineapple (ratoon
    crop about 0.53 of the plant crop); raspberry and blackberry (canes in age cohorts); dwarf sour
    cherry (regrows from suckers, so the stand doesn't age out); lingonberry (20-year beds); cranberry
    (century-old beds); seed lotus (three-year stand peaking in year 2); arrowroot (dug yearly for 5-6
    years); nutmeg (7-9 years to bear, peak at 35-40); coconut (6-10 years to bear, 60-100-year life);
    Kernza (land preparation and planting recur only once per stand); Texas and American persimmon
    (re-sprout from the root crown after fire).
  - `rice_perennial` (`rice-perennial.md`, Finding 2): a four-year, eight-harvest stand (6.8 Mg/ha per harvest), then regrowth falls under 75% and yield drops in year 5; restart by direct seeding or rotation.
- **Possible home:** a "Stand life" bullet: juvenile years, yield by age, peak, decline, economic replant
  point, what limits it, and establishment-only operations.

## 29 — Perennial grown as an annual, or annual-type crop that is perennial

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Life form / season" takes one value. Many crops are perennial in biology but
  grown as annuals, perennial only in warm climates, or herbaceous perennials harvested like an annual
  crop, and the choice changes the harvest pattern.
- **Seen in (imported):** scarlet runner bean, eggplant, pepper (perennial where frost-free); pigeon pea
  and hyacinth bean (perennial shrubs grown as annuals); lotus, taro, yam, arrowroot, scorzonera,
  horseradish, edible canna, tacca (perennials dug as annuals); Kernza (perennial grain); asparagus and
  wild rocket (herbaceous perennials cut like annual greens); maypop (top dies back each year); cornmint
  (moved from perennial to annual culture to cut cost).
  - `rice_perennial` (`rice-perennial.md`, Findings 1-2): an annual-type grain bred to be perennial from a wild relative, and still managed as a 4-year stand of two seasons a year.
- **Possible home:** let "Life form / season" carry the biological habit and the grown habit separately,
  with the climate that decides it.

## 30 — Crop held on the plant or in the ground past maturity

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Harvest stages / windows" says when a crop is ready. It doesn't record how long a
  ripe crop can stay unharvested, using the field as the store, and what changes or is lost meanwhile.
- **Seen in:**
  - `red_currant` (`red-currant.md`, Finding 4): most ripe currants hold on the bush for up to several
    weeks without falling or over-ripening, so the field doubles as the store across a two-week-plus
    window; one commercial supplier disputes this, advising immediate harvest as flavour fades.
  - Imported: cassava (lifted any time from 6 to 24 months, starch rising with age); swiss
    chard (a 150-day picking window); Jerusalem artichoke, parsnip, salsify, celeriac (dug through winter;
    salsify loses roots to rodents); tatsoi and savoy (cut through winter); lotus root (dug to order October
    to March); Chinese water chestnut (sweeter but shorter-keeping after overwintering in the ground);
    cocoyam (cormels sprout and go watery in wet ground); konjac (field overwintering under polythene as an
    alternative to lifting); coontie (starch 20% in winter vs 8% in summer); avocado (never ripens on the
    tree, so fruit is stored there for months); grapefruit (late harvest lowers the next crop, see entry 1).
  - `maize` (`maize.md`, Finding 9): the husked, non-shattering ear stands on the plant and dries in the field after black layer, so the field is the store; the weekly loss was not sourced.
  - `maize_dent` (`maize-dent.md`, Finding 3): grain is left to dry on the plant at 0.5-0.7 points of moisture a day from black layer at 26-39% down to a 14-23% plateau, so the harvest date sets the drying bill; field loss was not sourced.
- **Possible home:** a "Field holding" line under "Harvest stages / windows" (maximum days, quality
  change, losses).

## 31 — Production in several phases, seasons or places

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** the template assumes one sowing leads to one harvest in one place. Some crops
  pass through separate phases: lifted and replanted for several seasons, grown in a field and then
  forced indoors, or replanted from selected roots to make seed.
- **Seen in:**
  - `strawberry` (`strawberry.md`, 2026-11-25 re-research, Biosecurity and nursery certification, and
    Chill / transplant conditioning): runner multiplication happens in a separate nursery phase, often at
    high elevation or higher latitude, producing cold-conditioned transplants that are then set out in a
    lowland or coastal fruiting field; the two phases are in different places, and California runner
    nurseries are run at both low and high elevation.
  - Imported: konjac (the same stock is dug, cured, stored and replanted for 3 (2-5)
    seasons); porang; witloof chicory (field roots then forced in the dark); maca, ahipa, jicama, salsify
    (selected roots replanted for seed); chuin (the root top replanted after harvest flowers and seeds but
    forms no new root); lowbush blueberry (prune year then crop year).
  - `rice_tropical_japonica` (`rice-tropical-japonica.md`, Finding 3 and Harvest stages): the southern US long-grain crop is **ratooned** (about 50-75% of Texas
    acres): a second harvest from the same planting, 5.90-6.53 t/ha in a Texas trial, only possible if the main crop is cut early (Louisiana: before about 15 August) and fed 75-99 kg N/ha straight after.
  - `rice_ratoon` (`rice-ratoon.md`, Findings 1-3): one planting, two grain harvests: a main crop of about 139 days and a ratoon of about 78 days from stubble regrowth, with bud and tiller nitrogen doses before and within 3 days after the main harvest.
- **Possible home:** a "Production cycle" line: phases, where each happens, and its length.

## 32 — Harvests on one plant that compete or exclude each other

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Uses and processing" lists every harvested organ, and "Harvest stages" lists
  maturity stages, but neither records that taking one product reduces or prevents another, or that the
  target product changes how the crop is grown.
- **Seen in:**
  - `shiikuwasha` (`shiikuwasha.md`, Finding 1): the same Okinawan sour citrus is picked at three
    maturities for three mutually-exclusive products — green/most-sour (~Aug-Sep) as an acidulant/vinegar
    substitute, part-ripe (~Sep-Dec) for juice, and ripe/orange (~Dec-Jan) eaten raw — so taking a fruit
    green for acid precludes its sweet ripe use (the "maturity chosen per harvest" sub-pattern, as with
    seed lotus below).
  - `wheat_spelt` (`wheat-spelt.md`, Finding 3): a spelt crop harvested **half-ripe (~late June-July) and
    kiln-dried for Grünkern** (green spelt) cannot then ripen for mature grain — one crop, two
    mutually-exclusive maturity-staged products from a cereal (the same "maturity chosen per harvest"
    sub-pattern as shiikuwasha, here with a roasting/kilning step on the green take).
  - `wheat_durum` (`wheat-durum.md`, Uses → freekeh chain): a durum crop cut **green at the milk stage
    and roasted for freekeh** cannot then ripen for mature grain/semolina — the same green-vs-mature
    maturity trade-off as spelt's Grünkern, here on the pasta wheat.
- **Seen in (imported):** bitter orange (blossoms for neroli are taken at the cost of fruit); coconut
  (a tapped spadix sets no nuts); date palm (trunk tapping means no dates for 2-4 years and can kill the
  palm); okra (pod vs seed); giant granadilla (immature vegetable vs ripe fruit); cassava (five leaf cuts
  dropped root yield from 40 to under 25 t/ha); Jerusalem artichoke (cutting tops for forage removes most
  of the tuber yield); taioba (rhizomes lifted only from plants whose leaves weren't cut); swiss chard
  (leaf cuts lower seed yield); jicama and ahipa (pruning flowers doubles root yield but gives no pods or
  seed; partial pruning is a third path); salsify and wasabi (a chain of products from one plant, each
  ending the last); seed lotus (fresh vs mature pod chosen per pod); coriander (seed rate 10-25 kg/ha for
  seed vs about 50 kg/ha for leaf).
- **Possible home:** a "Product trade-offs" line under "Harvest stages / windows".

## 33 — Harvest method that decides the product

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Labor" takes hours, and "Harvest stages" takes maturity. At the same maturity,
  the way a crop is harvested can decide which product it can become, how long it keeps, and whether a
  co-product is usable.
- **Seen in:**
  - `purple_passionfruit` / `yellow_passionfruit` (`passionfruit.md`, Finding 3): the yellow form is
    gathered off the ground after it falls (daily, or it spoils), while the purple is vine-picked at
    colour; fallen fruit of equal ripeness has less sugar, acid and vitamin C.
  - `sour_cherry` (`cherry.md`, Finding 3 and the 2026-11-25 re-research): trunk-shaken onto catch frames
    and bruised and softened in handling, so mechanically harvested fruit is a processing product only —
    the harvest method, not ripeness, decides it cannot be a fresh pack (sweet cherry, hand-picked, can).
  - `ume` (`ume.md`, Finding 1): two products from one orchard set by harvest stage *and* method — green
    fruit is hand-picked for spirit-infusions and syrup, while fruit left to ripen falls into ground-nets,
    is collected daily and salted the same day for the salted-dried product; a fruit picked green is
    unavailable for the later ripe harvest.
  - Imported: durian (cut from the tree vs windfall); cranberry (water harvest for processing vs dry
    harvest for fresh); blueberry (hand vs machine); raspberry (machine-picked fruit is for processing
    only); cashew (gathering fallen nuts weekly loses the cashew
    apple, 8-10 times the nut weight, which needs near-daily hand picking and processing within hours);
    lotus root (water-jet digging in the flooded field vs drained hoe digging; water-jet digging of
    arrowhead needs a water allocation).
- **Possible home:** a "Harvest method" line: options, products each allows, labour and co-product loss.

## 34 — Time of day of harvest

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** harvest timing is recorded by stage and season only.
- **Seen in (imported):** spearmint (about 9 am gives the most oil; about 9 pm the most carvone).
- **Possible home:** a note under "Harvest stages / windows".

## 35 — Field operations with no name

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Labor" asks only for hours. Many crops need named operations that matter for
  yield or quality and have to be planned, not just counted.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Findings 2 and 5, Weather response): chemical defoliation in
    late November; summer topping at 100 cm, 150 cm and 200 cm and cutting back after harvest; rootstock
    sucker removal; mounting freeze-protection emitters on PVC risers each winter.
  - `pear_low_chill` (`pear-low-chill.md`, Labor and Hazards): cutting out fire blight 8-10 inches below
    infection with tool sterilising; copper every 10-14 days from bloom for leaf spot; dormant oil in
    mid-January for scale; streptomycin at bloom; trunk wraps against herbicide uptake through thin bark.
  - `strawberry` (`strawberry.md`, Findings 3-4 and Agronomic data, Labor): hand runner-removal is a
    notably large labour input in the annual coastal system; deliberate first-year blossom removal (and
    runner training) builds the matted row; and matted-row beds are renovated after each harvest by mowing
    the foliage back hard, narrowing the rows, thinning the plants and fertilising.
  - Imported: potato (hilling; vine kill 7-21 days before harvest to set skins); yam, tomato, eggplant
    (staking; yam poles 2-5 m); cauliflower (blanching; not needed in green cultivars); endive (tying to
    blanch); jicama and arrowroot (flower removal); horseradish (lifting side roots twice a season);
    artichoke (cutting back crowns); asparagus (fern chopping); tatsoi and kai-lan (thinning as an early
    harvest); kai-lan, gat, rutabaga (insect netting; rutabaga's netting lasts 10 years); chayote
    (trellis); girdling (grape, lychee, apricot, orange, avocado, mango, jujube); fruit bagging
    (pomegranate, date palm); tipping and caning out (cane fruit); caprification (fig); lowbush blueberry
    (field burning); makrut lime (leaf stripping, paid by piece); arrowhead (leaf stripping every 20
    days; root pruning; bird netting); lotus (turning runners back from the bund); chuin (stripping 25%
    of old leaves after heat shock); maca (sowing trampled in by sheep); fingerling potato (small units
    raise handling labour).
- **Possible home:** a "Field operations" list under "Labor" (operation, timing, purpose, labour).

## 36 — Growth regulators as routine operations

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** chemical inputs are not recorded anywhere unless they are a hazard. In some crops
  a growth regulator is a standard step that sets fruit, flowering or shape.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Finding 8): paclobutrazol (or repeated summer pruning) is
    essential at high density in Australia; hydrogen cyanamide was tried as a dormancy breaker.
  - Imported: oriental melon (fruit-set hormones); Korla pear (paclobutrazol to shed the calyx);
    artichoke and citrus (gibberellin); pineapple (ethephon forcing); blueberry (gibberellin for seedless
    fruit); mango (paclobutrazol); low-chill apple and grape (hydrogen cyanamide, see entry 9).
  - `rice_hybrid_seed` (`rice-hybrid-seed.md`, Finding 3): GA3 (75 g/ha in two splits, in 70% ethyl alcohol) and 2% DAP foliar sprays as routine seed-crop operations; supplementary pollination by rope or stick 3-4 times a day for 7-10 days.
- **Possible home:** a "Growth regulators" line under "Labor" or "Field operations" (product, timing,
  purpose).

## 37 — Fruit-load limits and yield set by canopy, not plant count

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Yield" takes a per-area range. Some crops have a ceiling on fruit a plant can
  carry, trade size against number, or yield by canopy area regardless of density.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Agronomic data, Yield): a *light* crop is also a defect,
    giving up to 50% split pits in 'Flordadawn'; thinning sets size and prevents limb breakage;
    Australian benchmarks are at 1,200-1,800 trees/ha against about 385/ha in the Florida budget.
  - `pear` (`pear.md`, Finding 3 and Yield): revenue falls faster than yield under water deficit (slope
    1.3 against 1.0-1.2) because fruit under 65 mm is penalised; a heavy crop suppresses next year's
    bloom; budget yields run from about 39.5 t/ha at 242 trees/acre to about 70 t/ha at 558.
  - `pear_low_chill` (`pear-low-chill.md`, Labor): Oklahoma says pears need crop-load thinning every
    season, to one fruit per cluster, or they give small fruit, alternate bearing and broken limbs.
  - Imported: giant granadilla (a maximum number of fruit carried at once); peach (thinning curves trade
    fruit size against yield by cultivar); cashew (about 450 kg/ha whether 44 or 278 trees/ha).
- **Possible home:** a "Load and density" note under "Yield".

## 38 — Loss on the plant once ripe

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Harvest stages / windows" gives the window but not how fast quality falls inside
  it, or losses from seed shed before harvest.
- **Seen in:**
  - `pear_low_chill` (`pear-low-chill.md`, Finding 4): fruit left on the tree soften unevenly, soften at
    the core and gain stone cells (grit).
  - `satsuma` (`satsuma.md`, Finding 1): unlike grapefruit, which stores on the tree, satsuma holds
    poorly once ripe and must be picked promptly, so the harvest window is a hard deadline rather than a
    flexible one.
  - Imported: snake melon (hollow fruit rise from 9-17% to 44-64% in two days); salsify (wind blows the
    plumed seed away); American lotus (late pods drop seed into the water); radish (prime for only a few
    days, so it is sown every week or two).
  - `rice_african` (`rice-african.md`, Finding 3): unimproved *O. glaberrima* **shatters** (easy grain shedding kept
    from the wild progenitor), so grain is lost before harvest; two accessions (TOG 12303, TOG 9300) resist it and
    the loss is a named reason farmers drop the crop.
  - `rice_wild` (`rice-wild.md`, Findings 2 and 3): wild-rice grain **shatters** as it ripens and the earliest seed drops
    before later seed is ready, so a stand is harvested at least four times over 15-30 days; nonshattering cultivars
    (K2, M1, Johnson) raised paddy yield from about 50 to about 1,000 lb/acre.
- **Possible home:** a "Deterioration on the plant" line under "Harvest stages / windows".

## 39 — Disorders in the field from water or nutrient swings, and rain cracking

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Storage" holds storage disorders. Disorders that develop in the field from uneven
  water, nutrients, heat or rain have no bullet.
- **Seen in:**
  - `pear` (`pear.md`, Finding 5): black end, a calyx-end disorder of 'd'Anjou', is linked to waterlogged
    spring subsoil and to Asian (*P. serotina*) rootstocks.
  - `sweet_cherry` (`cherry.md`, Finding 1): rain, fog or dew near harvest cracks the fruit — up to 90% of
    a susceptible cultivar's crop in a bad year — by a cuticle-failure ("zipper") mechanism, not simple
    water uptake; even low cracking rates can make a harvest uneconomical, and the disorder is the single
    factor confining commercial sweet-cherry growing to arid regions (rain shelters the main control).
  - Imported: tomato (cracking); cabbage (head splitting); radish (root splitting, 5-30% losses);
    celeriac and rutabaga (brown heart from boron; rutabaga resistance by cultivar); napa cabbage
    (tipburn); celery (blackheart, pithiness); nectarine (rain
    cracking); lime (stylar-end breakdown from field heat, up to 40%); mangosteen (translucent flesh from
    excess water); broccoli, cauliflower, romanesco (buttoning); cauliflower (ricing); jicama (cracking
    after rain in heat); pomegranate (cracking, sunburn).
- **Possible home:** a "Field disorders" bullet (disorder, trigger, losses, resistant cultivars).

## 40 — Fruit formed underground

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** a crop that buries its own fruit needs a soil texture and a digging harvest that
  are usually root-crop traits.
- **Seen in (imported):** groundnut, Bambara bean.
- **Possible home:** a note under "Soil" and "Harvest pattern".

## 67 — Value set by a calendar market window against other regions

- **Status:** OPEN (logged 2026-11-24).
- **What doesn't fit:** "Harvest stages / windows" records when a crop can be picked. It has no place
  for a crop whose value depends on ripening inside a calendar window set by *other* regions' supply, so
  that otherwise-normal phenology (late bloom, late chill) counts as failure.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Finding 1): Florida peaches earn higher prices from March
    to early May, before northern states harvest. Trees must bloom by the third week of January to make
    it, so chill gained after mid-January is "not useful for commercial production" even though the trees
    still flower.
  - `strawberry` (`strawberry.md`, 2026-11-25 re-research, Market window): winter production regions earn
    their value from a gap in northern-hemisphere supply — Florida's winter crop and Egypt's winter export
    (Egypt is, for part of each winter, the main EU supplier and ranks about sixth in the world for fresh
    exports) sell into months when the main temperate regions are out of season.
- **Possible home:** a "Market window" line under "Harvest stages / windows" (dates, competing regions,
  what it does to price, and the phenology deadline it sets).

## 72 — The plant's own structure damages its harvested product

- **Status:** OPEN (first Glinda doc 2026-11-27).
- **What doesn't fit:** "Labor" records harvest hours and "Harvest stages" records maturity, but neither
  captures a plant morphology that *damages the product itself* — forcing a slower, gentler harvest and
  downgrading fruit that would otherwise make fresh-market grade. It is a quality/handling constraint set
  by the plant's architecture, not by ripeness or method choice.
- **Seen in:**
  - `yuzu` (`yuzu.md`, Finding 2): yuzu trees are covered in **sharp thorns that scratch the fruit's
    peel**, so fresh fruit must be carefully hand-harvested and precooled (3-5 °C) to hold its grade; the
    thorns downgrade otherwise-sound fruit and raise harvest labour.
- **Possible home:** a "Harvest hazards to the product" note under "Labor" or "Harvest stages / windows":
  the structural feature, the damage it causes, and the handling it forces.

## 77 — The same crop supplied from wild stands and from fields under different rules

- **Status:** OPEN (first Glinda doc 2026-12-17).
- **What doesn't fit:** "Harvest pattern" and "Establishment" assume one production system. Some crops are supplied at the
  same time by a **managed wild or lake stand** (set by season, tool and licence rules, tribal rights and the stand's own
  regeneration) and by **bred, planted fields** with a different yield, shatter behaviour and cost, and the two share a
  market, so the supply is split between them.
- **Seen in:**
  - `rice_wild` (`rice-wild.md`, Findings 1-2): natural lake stands (about 50 lb/acre, a licensed hand harvest) and
    paddies (about 1,000 lb/acre with nonshattering cultivars) both supply wild rice, and one source puts 60-90% of supply
    from cultivated fields, with Canada largely lake-harvested.
- **Possible home:** a "Supply systems" line under "Harvest pattern" (each system, its yield, its rules and its share).

## 80 — Two ecotypes of one crop that differ in number of harvests per planting and in season

- **Status:** OPEN (logged 2026-12-17).
- **What doesn't fit:** "Harvest pattern" takes one pattern per crop. Here one species has a **single-season** type (one
  autumn harvest, strict short-day, taller, lower yield) and a **double-season** type (autumn and spring-or-summer harvests,
  light-insensitive), and the second harvest lets one planting share a field with a following rice crop.
- **Seen in:**
  - `rice_wild_water_bamboo` (`rice-wild-water-bamboo.md`, Findings 2 and 3): jiaobai ecotypes; a Tongxiang trial planted
    double-season stock in November, cut in May-June and followed it with late rice planted in July.
  - `rice_wild_water_bamboo_single_season` (`rice-wild-water-bamboo-single-season.md`, Findings 1-3): the single-season side in full; one autumn cut,
    1,600 kg/mu against a double-season year of about 4,030-4,090 kg/mu.
  - `rice_wild_water_bamboo_double_season` (`rice-wild-water-bamboo-double-season.md`, Findings 1, 2, 4 and 7): two calendars under one ecotype (spring planting with an autumn and a summer cut;
    24 November planting with one May-June cut and a late rice); the summer cut is about twice the autumn cut (1,325-1,368 + 2,704-2,719 kg/mu).
  - `rice_ratoon` (`rice-ratoon.md`, Finding 1): ratoon yield is 0.13-0.67 of the main crop (mean 0.36 tropical, 0.50 non-tropical); the second harvest is an option on the same genetic group, not an ecotype.
- **Possible home:** an "Ecotype / harvest-count" line beside "Harvest pattern" (ecotype, harvests per cycle, season, rotation partner).

## 81 — One name for both a season and a genetic group

- **Status:** OPEN (logged 2026-12-18).
- **What doesn't fit:** the template has one name per crop and no line for a name that also labels a growing season. "Aus" is a
  genetic group **and** the pre-monsoon season in Bangladesh; boro rice of the dry season can be genetically aus, and varieties sold
  for the aus season are not all aus-group. Season statistics (area, yield) therefore cannot be assigned to the genetic row.
- **Seen in:**
  - `rice_aus` (`rice-aus.md`, Naming and scope, Findings 2 and 3): season areas and yields (1.81-3.15 t/ha) are reported for the
    aus **season**, while the doc covers the aus **group**; a 500-landrace study found group II holds some boro-ecotype rice.
- **Possible home:** a "Name scope" line stating whether a name means a lineage, a season, a use or a mix, and which figures follow which.

## 85 — A cultivar kept in production by a price premium that offsets a large yield penalty

- **Status:** OPEN (logged 2026-12-18).
- **What doesn't fit:** the template has a "Yield" line and a "Cultivars" line but no place to say that a cultivar's low yield is
  deliberately accepted because its product sells at a multiple of the standard price, or to compare gross income per hectare. The
  premium, not the agronomy, is what keeps the cultivar in the field; when the premium or the protected name goes, the cultivar goes.
- **Seen in:**
  - `rice_bomba` (`rice-bomba.md`, Finding 4 and Estimates): about 3 t/ha against about 7.5 t/ha for other Spanish japonica, sold at about
    1,790 EUR/t against about 610 EUR/t (2.9 times the price), giving about 5,370 against about 4,575 EUR/ha gross at similar production
    cost; a consumer-press source says growers nearly abandoned it when cooperatives paid by weight.
  - `maize_flint` (`maize-flint.md`, Findings 1 and 3): flint yields 10-20% below dent hybrids in Argentina, and growers are paid
    premiums to cover the gap (amount Not sourced), so the dry-milling market, not the agronomy, keeps the type in production.
- **Possible home:** a "Yield against price" note under "Yield" (yield ratio, price ratio and gross income per hectare against the
  standard cultivar of the same crop).

## 91 — Grower paid under a company contract with a price and expected yield set before sowing

- **Status:** OPEN (logged 2026-12-19).
- **What doesn't fit:** the template has "Labor" and "Yield" but no place for who **organises and pays** for the crop. In seed production the grower is a
  contractor: the company supplies the parent lines and quotes a procurement price per 100 kg and an expected yield at the start of the season, organizers
  recruit and supervise growers for a commission, advances are deducted from the final payment, and compensation for a shortfall depends on the company.
  The money, risk and supervision structure sets the grower's margin as much as the yield does.
- **Seen in:**
  - `rice_hybrid_seed` (`rice-hybrid-seed.md`, Finding 6): Telangana tiers (company, organizer, grower); organizer commission USD 0.04-0.09/kg; advance USD 116-155/ha;
    150-300 farmers per organizer; payment in 45-90 days; one study puts 53.64% of gains with companies and 10.26% with growers (snippet depth).
  - `maize_popcorn` (`maize-popcorn.md`, Finding 3): nearly all of about 250,000 U.S. acres are grown under contract, and the processor normally picks the variety and the acreage; price and yield terms Not sourced.
- **Possible home:** a "Contract structure" block under "Labor" or "Markets": tiers, price basis, advance, payment delay, shortfall rule, and the grower's share of costs and gains.

## 93 — A second harvest whose size depends on how the first was taken

- **Status:** OPEN (logged 2026-12-19).
- **What doesn't fit:** "Harvest pattern" and "Yield" treat each harvest as independent. In ratoon rice the **second** crop depends on the method and timing of the **first**: stubble height (zero to 50 cm tested; effect mixed), how early the main crop is cut (3.5 days shorter ratoon per 10 days earlier), nitrogen within 3 days, and wheel rolling by a combine (3.8-20.1% loss).
- **Seen in:**
  - `rice_ratoon` (`rice-ratoon.md`, Findings 2-4): the yield, duration and calendar of the second crop are functions of the first harvest's height, date and machine.
- **Possible home:** a "Dependent harvest" block under "Harvest stages / windows": the first harvest's controls and the second harvest's response to each.
