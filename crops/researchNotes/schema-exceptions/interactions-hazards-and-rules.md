# Schema exceptions: interactions with other crops, hazards and rules

Part of the schema exceptions log. Rules, statuses and the full index are in
[`../schema-exceptions.md`](../schema-exceptions.md).

Entries marked "imported" came from earlier private notes kept before this log existed. Their **Seen in**
lists name crops, not checked Glinda docs: the facts have not yet been re-checked against the crop's
Glinda doc, and some of those crops have no Glinda doc yet. When a research run confirms one, replace the
plain name with the cropID, doc and Finding.

## 53 — Crop that hosts another crop's disease

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Invasiveness / biosecurity" covers the crop spreading. It doesn't cover a crop
  that is an alternate host or reservoir for a disease of *other* plants, with setback distances, bans or
  certified-stock rules as a result, or a crop harmed through a host plant growing nearby.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Invasiveness / biosecurity): wild plum thickets carry brown
    rot, so orchards are sited at least ¼ mile (about 400 m) away.
  - `red_currant` (`red-currant.md`, Hazards and Finding 5): alternate host of white pine blister rust
    (*Cronartium ribicola*), which needs a five-needle pine; some North American jurisdictions restrict
    or ban *Ribes* with a ~305 m setback from pines, though red and white currants are often exempted
    where black currant is not. Less susceptible than the black-fruited sibling.
  - `quince` (`quince.md`, Soil biology and Disease/pest profile): host of a *Gymnosporangium* rust that
    needs a nearby juniper to complete its life cycle, giving an "avoid planting near junipers" site rule;
    also a regulated host of fire blight (see entry 55).
  - Imported: blackcurrant, golden currant, gooseberry (white pine blister rust; setbacks
    around 300 m and state bans); Meyer lemon (tristeza reservoir; certified stock required).
- **Possible home:** a "Host for other crops' diseases" line under "Invasiveness / biosecurity".

## 54 — Disease shared with neighbouring or nursery crops

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** diseases are recorded for the crop alone. Some are shared with a particular
  neighbour or nursery companion, which sets where the crop can sit.
- **Seen in:**
  - `red_currant` (`red-currant.md`, Finding 5): *Eutypa lata*, the Dutch cane-death fungus, is a
    wide-host-range woody pathogen best known as one of the most destructive grapevine diseases, so it
    cannot be cleared from a mixed-fruit region where grape (and other woody hosts) grow nearby.
  - Imported: rutabaga (Phoma dry rot; keep away from oilseed rape); rosemary and lavender
    (one *Phytophthora* in container nurseries); peppermint, cornmint and oregano (the same mint rust).
- **Possible home:** a "Shared diseases" line naming the other crops.

## 55 — Disease that decides where a crop can be grown

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Climate zones" reads as purely climatic. In some regions a disease, not climate,
  rules a crop out, or a disease is triggered by a specific weather pattern.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Finding 6): the endemic nematode *Meloidogyne floridensis*
    overcomes every rootstock used elsewhere in the US, so Florida peach depends on one rootstock, which
    some populations now break.
  - `pear` (`pear.md`, Climate zones and Hazards): fire blight, with insufficient chill, limits expansion
    into warm regions; a few active cankers per acre can defeat a spray programme, and streptomycin
    resistance is widespread in California.
  - `pear_low_chill` (`pear-low-chill.md`, Findings 1 and 2): fire-blight tolerance, with chill, decides
    which pears can be grown in the US South; the European 'Moonglow' was dead within five years in a
    Mississippi trial while the hybrids survived; the imported bloom-warmth-and-wetting forecast was not
    re-sourced this pass.
  - `quince` (`quince.md`, Finding 3 and Invasiveness / biosecurity): fire blight (EPPO A2) is the single
    factor that most limits where quince can be grown commercially — it rules the crop out of warm,
    humid-summer regions and reportedly devastated one Eastern European country's industry for two decades
    until resistant selections on a specific rootstock were bred.
  - `sweet_granadilla` (`sweet-granadilla.md`, Finding 6): soil-borne *Fusarium
    solani* f. sp. *passiflorae* ("secadera") causes losses above 90% in Colombia, the leading producer,
    with the crop rated extremely susceptible (96% incidence, death in 10-30 days); the emerging rescue is
    grafting the scion onto a tolerant relative (*P. alata*, ~8% incidence) — a disease-limits-range case
    answered by a rootstock, exactly as for `peach_low_chill` and `quince`.
  - Imported: grape (Pierce's disease makes European grapes uneconomic in the US Southeast, where
    muscadine is resistant);
    taro (leaf blight destroyed Samoa's crop in 1993; recovery by breeding).
  - `rice_bomba` (`rice-bomba.md`, Finding 3): a **cultivar-level** case: Bomba is the most blast-susceptible of six Ebro Delta
    cultivars (52-74% failed panicles untreated; 0.5-4.8 t/ha against 6-10 t/ha), only a synthetic fungicide protected it, and press
    reports link the Valencian crop's survival to the few fungicides approved (a preprint; the EU-rules news item was not readable).
- **Possible home:** a "Disease limits on range" note under "Climate zones" or "Weather response".

## 56 — Crop that persists as a weed of the next crop

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Invasiveness" covers escape into the wild. It doesn't cover tubers or corms left
  in the field that cut the yield of the following crop, or a crop that becomes a resistant weed of its
  rotation partner.
- **Seen in (imported):** Jerusalem artichoke (left tubers cut the next maize crop by 81% and sugar beet
  by 91%; 2-3 years of control); arrowhead (volunteers in rice, with herbicide-resistant strains);
  horseradish (left roots spread); tacca.
  - `rice_african` (`rice-african.md`, Finding 2): displaced *O. glaberrima* lingers in most places **only as a
    weed in fields of Asian rice**; no yield-loss figure sourced.
  - `rice_weedy` (`rice-weedy.md`, Findings 3-4): a rice-like weed that sheds seed before harvest and keeps a seed bank of over 1,000 seeds per m²; losses under 5% to 100% by place. The whole row is this trait (no sown crop).
- **Possible home:** a "Volunteer persistence" line under "Invasiveness / biosecurity" (effect on the
  next crop, years to clear).

## 57 — Rotation, fallow and effects on the next crop

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Soil biology" covers replant disease. Nothing records required fallow, rotation
  intervals, nitrogen or soil-structure benefits passed to the next crop, or a crop grown only to be
  ploughed in.
- **Seen in:**
  - `rye` (`rye.md`, Finding 6): grown as a leading cool-season **cover crop / green manure** — often sown
    only to be **terminated and ploughed in**, protecting soil, scavenging residual nitrogen, and
    suppressing the following crop's weeds through **benzoxazinoid (DIBOA/BOA) allelopathy** that can carry
    over to that crop (promoted from the imported "winter rye" plain name below).
  - `rice_upland` (`rice-upland.md`, Finding 6): swidden rice on **fallowed forest or scrub**: fallow of 2-20 years
    (mean 8.8 in one Lao village) with shorter fallow raising weeds and labour; a planted stylo fallow gave up to
    0.6 t/ha more rice and 60% less weed biomass in one study, and none in another (northern Laos only).
- **Seen in (imported):** maca (long fallow, historically 10-30 years); Andean potato (communal fallow,
  about 3 years cropped to 9 fallow); scorzonera (a non-host rotation cuts root-knot nematodes by 80%);
  konjac, celery; field pea and jicama (nitrogen left for the next crop; jicama fixes 175-199 kg N/ha but
  nets far less after root export); salsify (a cover crop ploughed in first raised yield about 45%);
  radish (deep-rooted "tillage" types used to break compacted subsoil); vetch, cowpea, field pea, faba
  bean, lupin, oats, buckwheat, sorghum-sudangrass, sunn hemp, annual ryegrass (cover crops
  or green manures).
  - `rice_pigmented` (`rice-pigmented.md`, Finding 4): the red pericarp that defines the crop also marks weedy red rice, with yield losses of 16-88% by country in white-rice crops; a deliberately grown pigmented crop is itself a contaminant of nearby white rice (Camargue red rice arose from a white x weedy red cross).
  - `maize_dent` (`maize-dent.md`, Finding 4): corn after corn costs **2-27%** by study (4.3% over 748,374 records, 14% Iowa eight-year mean), the penalty grows for about 3 years then levels off, and corn rootworm builds up in continuous corn though it has adapted to rotation.
- **Possible home:** a "Rotation" bullet: fallow or interval needed, effect on the next crop, cover-crop
  use.

## 58 — Intercropping, relay cropping and agroforestry

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** the template describes a crop alone in its field.
- **Seen in:**
  - `ume` (`ume.md`, Finding 2): a UNESCO-recognised integrated agroforestry system — coppice forest is
    deliberately kept on the ridges around the orchards, giving slope protection and water retention,
    a prized hardwood charcoal on a ~decade cycle, and habitat for the native bees that pollinate the
    orchard, while the orchard's early bloom feeds those same bees before other forage; regional yields
    there run roughly double other districts.
  - `rice` (`rice.md`, Agronomic data "Soil biology"): rice-duck, rice-fish and azolla systems share the
    paddy — azolla supplies nitrogen, ducks and fish control pests and weeds; one trial halved N
    fertiliser with +12-20% yield, but results are inconsistent across sites.
  - `rice_upland` (`rice-upland.md`, Finding 8): Cerrado upland rice intercropped with forage grass to
    **establish pasture**; rice yield falls about 11% (4.0 to 3.7 and 3.5 t/ha) while land equivalent ratio reaches
    1.96, and green-manure intercrops cost 0-58% of rice yield by species.
- **Seen in (imported):** maize and pigeon pea (widely intercropped); grass pea (sown into a standing rice
  crop, *utera*); konjac, arrowroot, elephant foot yam, tacca (under trees); coyo (shade tree in coffee);
  grape (religious rules on what may be sown in a vineyard, see entry 65).
- **Possible home:** an "Intercropping" line under "Establishment" (partners, arrangement, shade).

## 59 — Effects on the land and neighbours beyond the crop

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** nothing records services or harms the crop causes beyond its own yield.
- **Seen in:**
  - `pear_low_chill` (`pear-low-chill.md`, Finding 5): its standard rootstock, *P. calleryana*, is an
    invasive spread by birds, with suckers and wild seedlings that grow into thorny forms; reported
    outside cultivation in 152 counties in 25 US states.
  - Imported: moth bean (binds sand); Kernza (perennial roots cut nitrate leaching); jujube (windbreak
    rows protect neighbouring fields; its nectar harms managed bees); lotus root (paddy runoff of
    nitrogen, phosphorus and organic load; heavy-metal uptake used for clean-up); American lotus (can
    take over a pond and harm fishing and boating).
  - `rice_floating` (`rice-floating.md`, Finding 7): the habitat is shrinking, not the crop's harm: dams, dykes and
    irrigation cut Bangladeshi deepwater area from 2.09 to 0.85 million ha and Thai area from 0.81 to 0.16 million ha
    (1977-1998), putting thousands of landraces at risk.
- **Possible home:** an "Environmental effects" line (services and harms).

## 60 — Crop that supports another farm enterprise

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** "Uses and processing" lists products of the crop itself. Some crops matter as
  forage or hosts for another enterprise.
- **Seen in (imported):** red and white clover (beekeepers place hives for clover honey); Indian jujube
  (host for lac insects; pruning is timed to inoculation).
  - `rice_floating` (`rice-floating.md`, Finding 8): floating rice fields give fish and other aquatic species
    breeding habitat in the flood season; aus rice is mixed in at sowing. Yields not sourced.
- **Possible home:** a note under "Uses and processing".

## 61 — Hazards outside the toxin, allergen and ergot classes

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Hazards" is built around toxins, allergens and ergot in the eaten product.
  Other hazard kinds have no obvious slot.
- **Seen in:**
  - `peach_low_chill` (`peach-low-chill.md`, Hazards): worker and chemical hazards from routine
    operations, namely corrosive zinc sulphate defoliant, pre-plant soil fumigants, and hydrogen cyanamide
    in trials.
  - `pear_low_chill` (`pear-low-chill.md`, Hazards): hydrogen cyanamide, used as a dormancy breaker, is
    EPA toxicity category I; it causes a disulfiram-like reaction with alcohol, and labels bar alcohol
    for 24 hours after handling (snippet only).
  - `satsuma` (`satsuma.md`, Finding 5 and Hazards): a food-drug interaction in the *opposite* direction
    from grapefruit — dried/immature satsuma peel *induces* CYP3A and P-glycoprotein via PXR, rather than
    inhibiting the pathway as grapefruit does.
  - `rice_glutinous` (`rice-glutinous.md`, Hazards): **choking on mochi** — recurring New Year deaths in Japan
    (482 hospitalisations in Tokyo over five years in one report); the hazard comes from the product's texture and
    the eater's age, not a toxin (news-report depth).
- **Seen in (imported):**
  - food-drug interactions: grapefruit; cranberry (warfarin, disputed); durian with alcohol;
  - microbes on the rind: cantaloupe;
  - worker hazards: thorns (date palm, pickers of thorny fruit); dust from seed hairs (canary seed);
    contact irritation from raw sap (taro, cocoyam, velvet bean); phototoxic sap (parsnip, celeriac);
    farm chemicals (potassium chlorate in longan, hydrogen cyanamide); smoke from burning prunings (mango);
  - plant safe but its concentrated oil hazardous, with different audiences: rosemary (pets), sage
    (people), thyme (both);
  - hazard in what the crop is served with: coriander (onion and garlic in the dish);
  - adulteration: star anise (toxic Japanese star anise in the supply chain); maca (wheat flour,
    sildenafil);
  - sprout products: radish (pathogens in sprouted seed).
- **Possible home:** widen "Hazards" with these classes: interaction, contamination, worker, concentrate,
  adulteration.

## 62 — Contamination taken up from the growing water or soil

- **Status:** OPEN (imported 2026-11-24).
- **What doesn't fit:** hazards are recorded as properties of the crop. These come from the site.
- **Seen in:**
  - `wheat_durum` (`wheat-durum.md`, Finding 4): durum takes up **cadmium** from the soil into the grain
    more than bread wheat does, enough to be a food-safety concern; a single locus (*Cdu1* on 5B) controls
    ~80-90% of the variation via root-to-shoot transport, so low-cadmium cultivars are the main management
    route — a site-sourced contaminant, varietally managed, concentrated in the edible grain.
  - `rice` (`rice.md`, Finding 6 and Hazards): inorganic arsenic taken up from the growing soil and water
    concentrates in the bran, so Codex sets 0.2 mg/kg for polished and 0.35 mg/kg for husked rice (EU
    0.15 / 0.25); the conditions that raise it were not sourced this pass.
  - `rice_indica` (`rice-indica.md`, Finding 6): grain arsenic varies 3-34 fold by cultivar and is
    lower in japonica than indica on average; continuous flooding raises it and aerobic or
    intermittent irrigation cuts it by 10-98% at a drought-risk cost, so the water regime sets the
    contaminant level; parboil-and-discard cooking removes up to ~83%.
  - `rice_japonica` (`rice-japonica.md`, Finding 5): grain cadmium is lower in japonica than indica and
    falls again from temperate to tropical japonica; knocking out the *OsNramp5* transporter keeps grain
    under 0.05 mg/kg against 0.33-2.90 mg/kg in the wild type (snippet only; no limit sourced).
  - `rice_upland` (`rice-upland.md`, Finding 9): non-flooded growth **lowers arsenic and raises cadmium** in grain
    (62% less arsenic in one aerobic study), so the water regime trades one contaminant for the other; not
    compared upland against paddy directly.
- **Seen in (imported):** Chinese water chestnut, lotus root, water spinach, watercress (fluke cysts from
  the water; pigs and manure close the loop); water spinach (heavy metals); mustard greens and brown
  mustard (cadmium uptake); arrowroot (lead arsenate left in the soil from past spraying).
  - `rice_aromatic` (`rice-aromatic.md`, Finding 7): white basmati from California, India and Pakistan had about half the inorganic arsenic of most
    other rice in one 2014 US survey (brown basmati about a third less); the explanation offered was soil, not the cultivar.
  - `rice_tropical_japonica` (`rice-tropical-japonica.md`, Hazards): South Central US long-grain rice carried more arsenic (about 41% more than California in a 2007 survey) and Texas the most cadmium; flooding lowers cadmium and raises arsenic. Region and grain type are confounded, so the subspecies effect is not isolated (snippet only).
- **Possible home:** a "Site contamination" line under "Hazards" or "Soil".

## 63 — Growing or storage conditions that raise a toxin

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Hazards" gives a toxin's presence. It doesn't give the conditions that raise it.
- **Seen in:**
  - `purple_passionfruit` / `yellow_passionfruit` (`passionfruit.md`, Finding 5): the cyanogenic
    glycoside is highest in very young unripe fruit and falls to insignificance in ripe, fallen fruit, so
    ripeness, not a growing condition, sets the level (a toxin *lowered* by maturation).
  - `seed_watermelon` (`watermelon.md`, Finding 7 and Hazards): aflatoxin B1 in egusi (*C.
    mucosospermus*) seed is a post-harvest, storage-driven toxin — undetected for the first months but
    rising from about the fourth week in poorly dried or humidly stored seed (worst in jute sacks),
    while prompt two-stage drying and dry storage hold it down (a toxin *raised* by storage conditions,
    not the growing crop).
  - Imported: potato (light raises glycoalkaloids from 12-20 to 250-280 mg/kg); cassava (drought raises
    cyanogens); taioba (sun and heat raise oxalate; also higher in the dry season); celeriac (pink rot
    raises psoralens); sweet potato (mouldy roots form a lung toxin).
  - `maize` (`maize.md`, Hazards): damaged or stressed ears and warm, moist storage raise aflatoxin and fumonisin; the grain limits found conflict by source and are dated.
- **Possible home:** a "Raised by" field on each hazard.

## 64 — Legal limits on the product or the harvest

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Invasiveness / biosecurity" covers biosecurity rules, and entry 4 covers
  licences and IP. Other legal limits apply to the product or the harvest: content limits, pre-harvest
  intervals, quarantine movement, protected-origin caps, collecting permits and export bans.
- **Seen in:**
  - `rice_weedy` (`rice-weedy.md`, Finding 8): US federal noxious-weed rule lists red rice *Oryza* species and a no-tolerance seed list (current text not confirmed); EU, Italy and Malaysia not found.
  - `pear` (`pear.md`, Finding 7 and Hazards): protected-origin composition rules (Poiré Domfront at
    least 40% 'Plant de Blanc'; Herefordshire Perry up to 25% cider apple juice, chaptalisation to about
    9.5% potential alcohol); the US and EU 50 µg/kg patulin limits found are written for apple products,
    and no pear-specific limit was found (snippet only).
  - `pear_low_chill` (`pear-low-chill.md`, Finding 5): South Carolina banned nursery sales of pears grown
    on Callery rootstock from 1 October 2024 (snippet only); Ohio, Pennsylvania and Massachusetts ban
    Callery pear itself, and Missouri from 2029. A ban on a rootstock restricts the crop's planting stock
    (compare entry 4).
  - `ume` (`ume.md`, Finding 7): plum pox virus (sharka, EPPO A2) is under eradication on this crop in
    Japan — a 2010 ordinance set demarcated regulated areas with mandatory destruction of infested trees
    and bans on moving host plant material; nationwide emergency control ended 31 March 2021 but movement
    restrictions still apply in the target areas.
  - `wheat_durum` (`wheat-durum.md`, Finding 4): a **content limit** on the grain — the EU maximum for
    **cadmium in durum grain is 0.18 mg/kg** (fresh weight), a product limit that drives the low-cadmium
    breeding above.
  - `wheat_emmer` (`wheat-emmer.md`, Finding 4): a **protected-origin yield cap** — the Farro della
    Garfagnana PGI permits a maximum of **2,500 kg/ha of dressed farro**, a limit on the harvest itself
    (compare bergamot's 40 t/ha origin cap), alongside its place-of-origin rules (Entry 66).
  - Imported: mustard oil (erucic-acid limits); head mustard (fertilizer and pesticide intervals before
    harvest); wild rocket (EU leaf nitrate limit); makrut lime (leaf movement under a citrus-greening
    quarantine); bergamot (protected-origin yield cap of 40 t/ha); maypop (pharmacopoeia marker limit);
    coontie (wild-digging permit); American lotus (collecting limits where it is endangered or
    threatened); maca (export ban on propagation material); arrowhead (a related species is a US federal
    noxious weed; corms move only under permit).
  - `rice_wild` (`rice-wild.md`, Hazards): a **harvest-season and method law** for natural stands: Minnesota allows
    15 August-30 September, 9 a.m.-3 p.m., hand-held wooden flails of at most 30 in and 1 lb, boats of at most 18 ft or
    36 in wide, no mechanical harvest, no unripe (green) harvest, licensed, tribal members exempt, fine up to $1,000;
    plus the **10 mg/L sulfate water standard** and the EPPO and US FWS listings of *Z. latifolia*.
  - `rice_aromatic` (`rice-aromatic.md`, Findings 5, 6 and 8): a **residue limit** (EU tricyclazole cut from 1.0 to 0.01 mg/kg, against 3 mg/kg in
    Codex and India) that reshaped basmati trade; a **name-use law** (basmati GI for seven Indian states, disputed with Pakistan at the EU);
    and a **legal planting calendar** (Punjab's 2009 Subsoil Water Act bars nursery sowing and transplanting before notified dates, 5 July for
    basmati in a 2014 notice). A dated sowing rule is a new shape of limit, alongside the harvest-season law in `rice_wild`.
  - `maize` (`maize.md`, Hazards): **content limits** on the grain, EU fumonisin 4,000 / 1,000 / 800 ppb by end use and aflatoxin limits that differ by source, plus a non-binding US fumonisin guidance on the sum of B1+B2+B3; current text not confirmed.
- **Possible home:** a "Legal limits" line, separate from biosecurity and IP.

## 65 — Religious and cultural rules and uses

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** the template has no place for religious or cultural requirements on growing or
  using the crop, or ritual products.
- **Seen in:**
  - `pear` (`pear.md`, Uses and processing): under Jewish law most commercial pear trees are grafted in a
    forbidden way, and quince is listed among forbidden pear stocks (snippet only).
  - `pear_low_chill` (`pear-low-chill.md`, Uses and processing): whether a hybrid grafted on Callery or
    *P. betulifolia* (all *Pyrus*) counts as a forbidden graft under *kilei ilan* was not found.
  - `satsuma` (`satsuma.md`, Finding 6): a satsuma (or plastic imitation) is placed atop the stacked
    *kagami mochi* New Year offering in place of the traditional *daidai* bitter orange, on the household
    Shinto altar or alcove, and eaten in the *kagami biraki* ritual in mid-January.
  - `tachibana` (`tachibana.md`, Finding 3): Japan's native citrus is a longevity/eternity symbol planted
    at shrines since the Heian period and before the Imperial Palace Shishinden (the "Ukon no tachibana"),
    which inspired the Order of Culture medal; it bears family crests, is the Hinamatsuri doll-set tree,
    appears on the ¥500 coin, and was historically burned as incense.
  - `yuzu` (`yuzu.md`, Finding 3): in the *yuzuyu* winter-solstice (*Tōji*) bath, whole yuzu fruits are
    floated in hot water (often in a cloth bag) for their aroma — a custom dating to at least the early
    18th century, believed to ward off colds and bad luck.
  - `rice` (`rice.md`, Finding 7 and Religious block): Hindu *akshata* must be unbroken grain and is
    offered in puja and life-cycle rites; rice is the central Shinto offering to the kami; and on Passover
    rice is kitniyot — not chametz, but avoided by Ashkenazi custom and largely not by Sephardi.
  - Imported: citron (etrog, with rules on grafting and quality); fruit trees generally (no fruit in the
    first three years; no grafting between species, such as apple on quince); grape (rules on what may be
    sown in a vineyard); date palm (closed fronds for ritual use); horseradish (Passover bitter herb);
    ahipa (a ritual cup carved from the root); radish (oversized roots carved for a December festival in
    Oaxaca); yam (no new yams eaten before the festival).
  - `rice_glutinous` (`rice-glutinous.md`, Religious block): Japanese **kagami mochi** offered to Shinto and Buddhist
    deities at New Year and broken and eaten on 11 January (*kagami biraki*); the offering is made from glutinous rice.
  - `rice_upland` (`rice-upland.md`, Religious block): swidden rice held **sacred** by Khmu, Lanten, Rmeet and Akha
    groups, with ritual specialists, sacrifice, gift exchange at sowing and harvest and annual village-path gates;
    no stated rule on the crop itself was found.
  - `rice_african` (`rice-african.md`, Religious block): Jola (*Awasena*) hold African rice **sacred**, a gift of
    Emitai, with the rule that the species must **always be planted**; Suriname Maroons use the unmilled grain in
    baths, ancestor offerings, **sprinkled on newly cut fields before burning**, and cooked at funerals.
  - `rice_wild` (`rice-wild.md`, Religious block): Anishinaabe hold *manoomin* **sacred**, the "food that grows on water"
    of the westward prophecy, with a ceremonial meal on the first harvest day, rice dancing, return to the same bed each
    year and reciprocal re-seeding of beds; specific rules not sourced.
  - `rice_aromatic` (`rice-aromatic.md`, Religious block): the Bengal aromatic Gobindobhog is named for the offering (*bhog*) prepared for a family deity
    in Kolkata, a customary offering rice; rules not sourced (snippet depth).
  - `rice_glutinous_black` (`rice-glutinous-black.md`, Finding 7 and Religious block): ritual foods that are black
    **by dye or ash, not by the grain** (Zhuang *wumi fan* at Sanyuesan and Qingming; Tay Lunar New Year cake), so a
    ritual use can attach to the colour and not to the crop; Indonesian *tape ketan hitam* at ceremonies uses the real
    pigmented grain; rules not sourced.
  - `rice_pigmented` (`rice-pigmented.md`, Uses): Shinto shrine red rice (customary), Meitei Chak-hao kheer at weddings and harvest (customary), Sri Lankan Pachchaperumal named for the Buddha's colour. Rules not sourced for any.
  - `maize` (`maize.md`, Religious block): Maya Maize God, Aztec Centeōtl and Chicomecōātl with cobs before images, and Andean chicha de jora as a ritual beverage; required or customary and rules not sourced.
  - `maize_flour` (`maize-flour.md`, Finding 5): blue maize is used in Hopi ritual and in *piki* bread; the practice of keeping two to five years of seed and grain is also cultural.
- **Possible home:** a "Religious and cultural use" line under "Uses and processing", with any production
  rules noted under the bullet they affect.

## 66 — Quality tied to a named place

- **Status:** OPEN (imported 2026-11-24; first Glinda doc added the same day).
- **What doesn't fit:** "Climate zones" describes where a crop grows, not a protected origin whose
  product commands a price only from that place.
- **Seen in:**
  - `pear` (`pear.md`, Finding 7): Poiré Domfront AOC/PDO (at least 40% 'Plant de Blanc');
    Gloucestershire, Herefordshire and Worcestershire perry PGIs (Herefordshire: local perry pears only,
    up to 25% cider apple juice).
  - `wheat_durum_spring` (`wheat-durum-spring.md`, Finding 3): **Desert Durum**, a certification-marked
    spring durum limited to irrigated low-desert valleys of Arizona and southern California, whose
    consistent bright-yellow, high-protein, strong-gluten quality is tied to that desert growing
    environment and commands an export premium (Italy the top buyer); the mark is held jointly by the
    Arizona and California grain bodies.
  - `wheat_emmer` (`wheat-emmer.md`, Finding 4): **Farro della Garfagnana**, emmer with a protected
    geographical indication (PGI/IGP) for the Garfagnana area of Tuscany, run by a growers' consortium —
    a place-tied protected product (its yield cap is at Entry 64).
  - `rice_japonica` (`rice-japonica.md`, Finding 6): Japanese sake grades carry a legal floor on polishing
    — *ginjo* at least 40% and *daiginjo* at least 50% of the kernel removed — so a label sets how much of
    the grain must be milled away (snippet only).
  - `rice_sake` (`rice-sake.md`, Findings 4 and 5): brewing brown rice is inspected and graded as its own class;
    Hyogo is the home district of Yamada Nishiki and Omachi is about 95% Okayama-grown, with a brewer-reported
    price premium (30% or more) for top-grade rice; a district grade ("Special A") was not found (snippet only).
  - `rice_risotto` (`rice-risotto.md`, Finding 7): the Delta del Po PGI lists Arborio, Carnaroli and Baldo groups
    and their newer cultivars; the Baraggia PDO is tied to a named Piedmont plain (snippet only).
  - `rice_bomba` (`rice-bomba.md`, Finding 6): one cultivar sits under three Spanish protected names with different farming systems:
    the **Calasparra DO** (1,036.89 ha of terraced river paddy at 341-500 m, hand-broadcast, a two-year rotation, first declared a
    rice reserve by decree in 1908), the **Valencia DO** (Albufera, aerial and centrifugal seeding) and the Ebro Delta DO; the DO limits the
    name to the variety.
  - Imported: bergamot (protected origin; microclimate); arrowhead (a geographic indication, with intact
    sprouts as a grade).
  - `rice_aromatic` (`rice-aromatic.md`, Finding 5): basmati (Indian GI since 2016 for seven states; EU PGI applications by India and Pakistan, disputed)
    and **Khao Hom Mali Thung Kula Rong-Hai** (EU PGI, light-sensitive paddy rice of 'KDML105' and 'RD15'), plus Bengal GIs for Gobindobhog,
    Tulaipanji and Kalonunia; Thung Kula Rong-Hai's poor, sandy, mildly saline soil is praised for aroma.
  - `rice_njavara` (`rice-njavara.md`, Finding 6): GI "Navara Rice", proprietor the Navara Rice Farmers Society, Palakkad (registered, 2008 report; certificate details not found).
  - `rice_pigmented` (`rice-pigmented.md`, Finding 5): Chak-hao (GI No. 602), Palakkadan Matta, Njavara, Sang Yod (Phatthalung) and the Camargue IGP; the Bhutan GI is being sought. GI inclusion of red rice in the Camargue IGP not confirmed.
- **Possible home:** a "Protected origin" note under "Uses and processing".

## 71 — A crop blended into another crop's product as a quality or processing additive

- **Status:** OPEN (2026-11-27; first Glinda doc the same day).
- **What doesn't fit:** "Uses and processing" lists the crop's own products. Some crops matter mainly as a
  minor additive **fermented or blended into a *different* crop's processed product** — for tannin,
  acidity, clarification or preservation — rather than as a product in their own right. This differs from
  a rootstock link (Entry 25) and from forage/host support (Entry 60): here it is the crop's *harvested
  fruit* that goes into another crop's product. (It also differs from Entry 66's protected-origin blends,
  where the mix stays within one product family.)
- **Seen in:**
  - `service_tree` (`service-tree.md`, Finding 2 and Uses): the astringent, high-tannin sorb fruit is
    **fermented together with apple juice** to make a regional German apple-wine/cider variant
    (Speierling Apfelwein), the tannins clarifying and preserving the apple wine; reported at ~3:1–3:2
    service:apple historically and ~5-15% today. Its notable commercial role is as this additive to
    another crop's product, not as a fresh fruit.
- **Possible home:** a "Blended into another crop's product" note under "Uses and processing" (target
  product, proportion, function).

## 73 — A private trademark or single protected variety defines the marketable crop and dictates its production

- **Status:** OPEN (2026-11-28; first Glinda doc the same day).
- **What doesn't fit:** "Cultivars" lists varieties and "Uses and processing" lists products, but neither
  records that a crop's entire commercial trade can be governed by a **private trademark / protected
  variety** that fixes a **single cultivar**, mandates a **growing method** (e.g. certified organic) and
  sets **compositional/purity specs** as the condition of sale — a control that is **not tied to a place**
  (so it is distinct from Entry 66's geographic protected origins) and is a production-and-market regime,
  not mere naming.
- **Seen in:**
  - `wheat_khorasan` (`wheat-khorasan.md`, Finding 2): almost all commercial khorasan is sold as
    **KAMUT®**, a trademark guaranteeing a single unhybridised cultivar (khorasan **QK-77**, USDA 1990,
    once Plant-Variety-Protection-certified), grown **only on certified-organic farms**, **≥99%** free of
    contaminating modern wheat, **≥98%** free of disease signs and within a **12-18% protein** range, under
    a licensee agreement — so the marketable product is defined by the mark, independent of geography (the
    place-tied marks are at Entry 66).
- **Possible home:** a "Trademark / protected-variety regime" note under "Cultivars" or "Uses and
  processing" (controlling body, mandated cultivar, growing method, purity/composition specs).

## 88 — A weed that is a row in its own right, not a crop

- **Status:** OPEN (logged 2026-12-18).
- **What doesn't fit:** every template bullet assumes a plant that is sown, tended and harvested. Here nothing is planted: the
  plant arrives in the seed lot or the seed bank, rides the host crop's calendar, sheds before harvest, and its "yield" is a
  **loss to another crop** and its "uses" are mostly none. Establishment, harvest, yield and storage have no honest values.
  Wanted: host crop(s), loss range by method, spread routes, seed-bank behaviour, control methods with their trade-offs.
- **Seen in:**
  - `rice_weedy` (`rice-weedy.md`, Findings 2-6): the whole row.
- **Possible home:** a separate weed template, or a "Weed behaviour" block (host, emergence match, shattering, dormancy,
  seed-bank life, loss range, control options).

## 89 — Trait gene passes from the tolerant crop to a weedy relative

- **Status:** OPEN (logged 2026-12-18).
- **What doesn't fit:** "Pollination" and "Propagation" record the crop's own breeding system. They have no place for the rate
  at which a **herbicide-tolerance or other crop gene crosses into a weedy relative** and what that does to control.
- **Seen in:**
  - `rice_weedy` (`rice-weedy.md`, Finding 5): imidazolinone tolerance crossing from Clearfield rice to red rice at
    0.003-0.25% per generation, higher at 54% relative humidity or more; resistant weeds carrying crop ALS haplotypes.
  - `maize` (`maize.md`, Invasiveness): transgenes and traits reaching Mexican landraces and teosinte; Mexico's moratorium dates from 1998 and the 2001 Oaxaca report is disputed.
- **Possible home:** a "Gene flow to relatives" line under "Pollination" (rate, conditions, consequence).

## 90 — The harvested crop is applied to the body, not eaten

- **Status:** OPEN (logged 2026-12-18).
- **What doesn't fit:** "Uses and processing" assumes a food, drink, material or supplement. Njavara rice is **cooked and tied into hot
  boluses applied to the skin** in a treatment (Navarakizhi); the rice is a therapy medium, and what is wanted is the amount per
  treatment, the form (dehusked, unpolished), the cooking and the fate of the spent rice.
- **Seen in:**
  - `rice_njavara` (`rice-njavara.md`, Finding 5): four boluses in linen bags; quantity not sourced.
- **Possible home:** a "Therapeutic application" block under "Uses and processing" (treatment, form, quantity, spent product).
