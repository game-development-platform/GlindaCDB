# cereal crop status

Cereal progress as of 2026-12-19: **the wheat group (9 rows), maize (umbrella, dent, sweet, flint, flour and popcorn rows), barley, rye, triticale and the whole rice group (29 rows) are researched** (46 rows `RESEARCHED`; the rice group has 28 researched rows plus `rice_a_line_multiplication`, which is `REJECTED` and folded into `rice-hybrid-seed.md`). No rice row is `PROPOSED`. The remaining 20 `OUT-OF-DATE` rows (maize, sorghum, oats, millets, teff, amaranth, buckwheat, quinoa, canary seed, kernza and others) are sourced from the private source project's crop-tracking index, whose research was done under a legacy, pre-repo format and has never been transcribed into a public-ready file, so they are marked `OUT-OF-DATE` rather than `LISTED`.

| cropID | Scientific name | Raw data file name | Related crops | Date of last update | Status |
|---|---|---|---|---|---|
| wheat | *Triticum spp.* | wheat.md | `wheat_bread`, `wheat_durum`, `wheat_einkorn`, `wheat_emmer`, `wheat_spelt`, `wheat_khorasan`, `wheat_club`, `triticale` | 2026-11-30 | RESEARCHED |
| wheat_bread | *Triticum aestivum* | wheat-bread.md | `wheat`, `wheat_durum`, `wheat_club`, `wheat_spelt` | 2026-12-07 | RESEARCHED |
| wheat_durum | *Triticum durum* | wheat-durum.md | `wheat`, `wheat_durum_spring`, `wheat_bread` | 2026-12-07 | RESEARCHED |
| wheat_durum_spring | *Triticum durum* | wheat-durum-spring.md | `wheat_durum`, `wheat` | 2026-12-07 | RESEARCHED |
| wheat_einkorn | *Triticum monococcum* | wheat-einkorn.md | `wheat`, `wheat_emmer`, `wheat_spelt` | 2026-12-07 | RESEARCHED |
| wheat_emmer | *Triticum dicoccum* | wheat-emmer.md | `wheat`, `wheat_einkorn`, `wheat_spelt`, `wheat_durum` | 2026-12-07 | RESEARCHED |
| wheat_spelt | *Triticum spelta* | wheat-spelt.md | `wheat`, `wheat_bread`, `wheat_emmer`, `wheat_einkorn` | 2026-12-07 | RESEARCHED |
| wheat_khorasan | *Triticum turanicum* | wheat-khorasan.md | `wheat`, `wheat_durum` | 2026-12-07 | RESEARCHED |
| wheat_club | *Triticum compactum* | wheat-club.md | `wheat`, `wheat_bread`, `wheat_spelt` | 2026-12-08 | RESEARCHED |
| rice | *Oryza sativa* | rice.md | `rice_indica`, `rice_japonica`, `rice_glutinous`, `rice_upland`, `rice_african`, `rice_floating`, `rice_wild`, `rice_aromatic`, `rice_pigmented`, `rice_aus`, `rice_hybrid`, `rice_tropical_japonica`, `rice_sake`, `rice_risotto`, `rice_bomba`, `rice_weedy`, `rice_njavara`, `rice_highland_cold`, `rice_boro`, `rice_hybrid_seed`, `rice_ratoon`, `rice_perennial`, `rice_rojo` | 2026-12-19 | RESEARCHED |
| rice_indica | *Oryza sativa indica* | rice-indica.md | `rice`, `rice_japonica`, `rice_aus`, `rice_hybrid`, `rice_aromatic` | 2026-12-17 | RESEARCHED |
| rice_japonica | *Oryza sativa japonica* | rice-japonica.md | `rice`, `rice_indica`, `rice_tropical_japonica`, `rice_sake`, `rice_risotto`, `rice_bomba`, `rice_glutinous`, `rice_aromatic` | 2026-12-17 | RESEARCHED |
| rice_glutinous | *Oryza sativa var. glutinosa* | rice-glutinous.md | `rice`, `rice_japonica`, `rice_indica`, `rice_upland`, `rice_aromatic`, `rice_glutinous_black` | 2026-12-17 | RESEARCHED |
| rice_upland | *Oryza sativa* (rainfed upland culture) | rice-upland.md | `rice`, `rice_glutinous`, `rice_japonica`, `rice_african` | 2026-12-17 | RESEARCHED |
| rice_african | *Oryza glaberrima* | rice-african.md | `rice`, `rice_upland`, `rice_japonica`, `rice_floating` | 2026-12-17 | RESEARCHED |
| rice_floating | *Oryza sativa* and *O. glaberrima* (deepwater and floating culture) | rice-floating.md | `rice`, `rice_african`, `rice_indica`, `rice_upland` | 2026-12-17 | RESEARCHED |
| rice_wild | *Zizania palustris* (grain); *Zizania* spp. | rice-wild.md | `rice`, `rice_african`, `rice_upland`, `rice_wild_water_bamboo` | 2026-12-17 | RESEARCHED |
| rice_wild_water_bamboo | *Zizania latifolia* (jiaobai, gall vegetable) | rice-wild-water-bamboo.md | `rice_wild`, `rice`, `rice_wild_water_bamboo_single_season`, `rice_wild_water_bamboo_double_season` | 2026-12-17 | RESEARCHED |
| rice_wild_water_bamboo_single_season | *Zizania latifolia* (single-season, strict short-day ecotype) | rice-wild-water-bamboo-single-season.md | `rice_wild_water_bamboo`, `rice_wild_water_bamboo_double_season` | 2026-12-18 | RESEARCHED |
| rice_wild_water_bamboo_double_season | *Zizania latifolia* (double-season, light-insensitive ecotype, rice rotation) | rice-wild-water-bamboo-double-season.md | `rice_wild_water_bamboo`, `rice_wild_water_bamboo_single_season` | 2026-12-18 | RESEARCHED |
| rice_aromatic | *Oryza sativa* (aromatic group: basmati/jasmine types) | rice-aromatic.md | `rice`, `rice_indica`, `rice_japonica`, `rice_glutinous`, `rice_aus` | 2026-12-18 | RESEARCHED |
| rice_aus | *Oryza sativa* (aus group) | rice-aus.md | `rice`, `rice_indica`, `rice_aromatic`, `rice_boro`, `rice_upland`, `rice_floating` | 2026-12-18 | RESEARCHED |
| rice_hybrid | *Oryza sativa* (F1 hybrid rice) | rice-hybrid.md | `rice`, `rice_indica`, `rice_aus`, `rice_hybrid_seed`, `rice_ratoon` | 2026-12-18 | RESEARCHED |
| rice_tropical_japonica | *Oryza sativa* subsp. *japonica* (tropical group) | rice-tropical-japonica.md | `rice`, `rice_japonica`, `rice_upland`, `rice_glutinous`, `rice_aromatic`, `rice_ratoon`, `rice_rojo` | 2026-12-18 | RESEARCHED |
| rice_sake | *Oryza sativa* subsp. *japonica* (sake-brewing cultivars, *shuzo kotekimai*) | rice-sake.md | `rice`, `rice_japonica`, `rice_glutinous`, `rice_bomba` | 2026-12-18 | RESEARCHED |
| rice_risotto | *Oryza sativa* (Italian long-A risotto types: Arborio, Carnaroli; japonica, subgroup inferred) | rice-risotto.md | `rice`, `rice_japonica`, `rice_sake`, `rice_bomba` | 2026-12-18 | RESEARCHED |
| rice_bomba | *Oryza sativa* (Spanish pearled white-core paella rice: Bomba; temperate japonica per source) | rice-bomba.md | `rice`, `rice_japonica`, `rice_risotto`, `rice_sake` | 2026-12-18 | RESEARCHED |
| rice_glutinous_black | *Oryza sativa* (black/pigmented glutinous types) | rice-glutinous-black.md | `rice`, `rice_glutinous`, `rice_pigmented`, `rice_japonica`, `rice_tropical_japonica` | 2026-12-18 | RESEARCHED |
| rice_pigmented | *Oryza sativa* (red/black bran) | rice-pigmented.md | `rice`, `rice_glutinous_black`, `rice_tropical_japonica`, `rice_japonica`, `rice_aromatic`, `rice_weedy`, `rice_njavara`, `rice_highland_cold` | 2026-12-18 | RESEARCHED |
| rice_weedy | *Oryza sativa* f. *spontanea* and other weedy rice (red-pericarp weed of rice crops; a weed, not a crop) | rice-weedy.md | `rice_pigmented`, `rice`, `rice_indica`, `rice_japonica`, `rice_tropical_japonica`, `rice_hybrid`, `rice_aus`, `rice_african` | 2026-12-18 | RESEARCHED |
| rice_njavara | *Oryza sativa* (Njavara, Kerala medicinal landrace of 60-90 days, GI-registered; red grain per one snippet) | rice-njavara.md | `rice_pigmented`, `rice`, `rice_aus`, `rice_indica`, `rice_highland_cold` | 2026-12-18 | RESEARCHED |
| rice_highland_cold | *Oryza sativa* (highland cold-water terrace rice: Jumli Marshi of Nepal to about 3,050 m, Bhutan maap/kaap rice to about 2,600 m, Ifugao Tinawon lower) | rice-highland-cold.md | `rice_pigmented`, `rice_japonica`, `rice_upland`, `rice_njavara`, `rice_tropical_japonica` | 2026-12-19 | RESEARCHED |
| rice_boro | *Oryza sativa* (boro season rice: irrigated dry-season crop of Bangladesh, Assam and West Bengal; a season and farming system, mostly aus-1 genetically) | rice-boro.md | `rice`, `rice_aus`, `rice_indica`, `rice_hybrid`, `rice_japonica` | 2026-12-19 | RESEARCHED |
| rice_hybrid_seed | *Oryza sativa* (F1 hybrid seed-production crop: A-line female and R-line male) | rice-hybrid-seed.md | `rice`, `rice_hybrid`, `rice_indica`, `rice_a_line_multiplication` | 2026-12-19 | RESEARCHED |
| rice_ratoon | *Oryza sativa* (ratoon / second-harvest rice from the stubble of the main crop; a harvest system, not a genetic group) | rice-ratoon.md | `rice`, `rice_hybrid`, `rice_tropical_japonica`, `rice_perennial` | 2026-12-19 | RESEARCHED |
| rice_perennial | *Oryza sativa* × *O. longistaminata* (perennial rice: eight harvests from one planting, irrigated, frost-free) | rice-perennial.md | `rice_ratoon`, `rice`, `rice_hybrid`, `rice_indica`, `rice_upland` | 2026-12-19 | RESEARCHED |
| rice_a_line_multiplication | *Oryza sativa* (multiplication of the male-sterile A line against its maintainer B line, the tier above hybrid seed production) | rice-hybrid-seed.md | `rice_hybrid_seed`, `rice_hybrid`, `rice_indica` | 2026-12-19 | REJECTED |
| rice_rojo | *Oryza sativa* (Rojo group of Madagascar; atypical group from indica-aus × bulu japonica recombination) | rice-rojo.md | `rice`, `rice_tropical_japonica`, `rice_japonica`, `rice_indica`, `rice_aus`, `rice_upland`, `rice_highland_cold` | 2026-12-19 | RESEARCHED |
| maize | *Zea mays* | maize.md | `maize_dent`, `maize_sweet`, `maize_flint`, `maize_flour`, `maize_popcorn`, `maize_waxy`, `maize_pigmented`, `maize_qpm`, `maize_silage`, `maize_baby_corn`, `teosinte` | 2026-12-19 | RESEARCHED |
| maize_dent | *Zea mays indentata* | maize-dent.md | `maize`, `maize_qpm`, `maize_silage`, `maize_flint`, `maize_flour` | 2026-12-19 | RESEARCHED |
| maize_sweet | *Zea mays saccharata* | maize-sweet.md | `maize`, `maize_dent`, `maize_baby_corn`, `maize_flint`, `maize_popcorn` | 2026-12-19 | RESEARCHED |
| maize_flint | *Zea mays indurata* | maize-flint.md | `maize`, `maize_dent`, `maize_flour`, `maize_popcorn`, `maize_pigmented` | 2026-12-19 | RESEARCHED |
| maize_flour | *Zea mays amylacea* | maize-flour.md | `maize`, `maize_dent`, `maize_flint`, `maize_pigmented` | 2026-12-19 | RESEARCHED |
| maize_popcorn | *Zea mays everta* | maize-popcorn.md | `maize`, `maize_flint`, `maize_sweet` | 2026-12-19 | RESEARCHED |
| maize_waxy | *Zea mays ceratina* |  | `maize` |  | OUT-OF-DATE |
| maize_choclo | *Zea mays amylacea* (fresh immature Andean ears) |  | `maize`, `maize_flour`, `maize_sweet` |  | PROPOSED |
| maize_pigmented | *Zea mays* (blue, purple and red anthocyanin maize) |  | `maize`, `maize_flour` |  | PROPOSED |
| maize_qpm | *Zea mays* (quality protein maize, opaque-2 with hard-kernel modifiers) |  | `maize`, `maize_dent` |  | PROPOSED |
| maize_silage | *Zea mays* (whole-plant forage harvested at 30-35% dry matter) |  | `maize`, `maize_dent` |  | PROPOSED |
| maize_baby_corn | *Zea mays* (immature ear sold as a vegetable) |  | `maize`, `maize_sweet` |  | PROPOSED |
| teosinte | *Zea mays* subsp. *parviglumis* and subsp. *mexicana* (wild relative) |  | `maize` |  | PROPOSED |
| barley | *Hordeum vulgare* | barley.md | `wheat`, `rye`, `triticale` | 2026-12-08 | RESEARCHED |
| sorghum | *Sorghum bicolor* |  |  |  | OUT-OF-DATE |
| sorghum_grain | *Sorghum bicolor* |  | `sorghum` |  | OUT-OF-DATE |
| sorghum_sweet | *Sorghum bicolor var.* |  | `sorghum` |  | OUT-OF-DATE |
| sorghum_forage | *Sorghum bicolor x S. sudanense* |  | `sorghum` |  | OUT-OF-DATE |
| sorghum_broom | *Sorghum bicolor technicum* |  | `sorghum` |  | OUT-OF-DATE |
| oats | *Avena sativa* |  |  |  | OUT-OF-DATE |
| rye | *Secale cereale* | rye.md | `triticale`, `wheat`, `barley` | 2026-12-08 | RESEARCHED |
| millet |  |  |  |  | OUT-OF-DATE |
| millet_pearl | *Pennisetum glaucum* |  | `millet` |  | OUT-OF-DATE |
| millet_finger | *Eleusine coracana* |  | `millet` |  | OUT-OF-DATE |
| millet_foxtail | *Setaria italica* |  | `millet` |  | OUT-OF-DATE |
| millet_proso | *Panicum miliaceum* |  | `millet` |  | OUT-OF-DATE |
| millet_fonio | *Digitaria exilis* |  | `millet` |  | OUT-OF-DATE |
| teff | *Eragrostis tef* |  |  |  | OUT-OF-DATE |
| amaranth | *Amaranthus spp.* |  |  |  | OUT-OF-DATE |
| buckwheat | *Fagopyrum esculentum* |  |  |  | OUT-OF-DATE |
| quinoa | *Chenopodium quinoa* |  |  |  | OUT-OF-DATE |
| triticale | ×*Triticosecale* | triticale.md | `wheat`, `rye`, `wheat_durum` | 2026-12-08 | RESEARCHED |
| canary_seed | *Phalaris canariensis* |  |  |  | OUT-OF-DATE |
| kernza | *Thinopyrum intermedium* |  |  |  | OUT-OF-DATE |
