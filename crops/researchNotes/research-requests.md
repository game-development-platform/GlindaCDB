# Research requests: outstanding

Works the crop research wants to read but couldn't get by script. Filled
requests move to [research-requests-satisfied.md](research-requests-satisfied.md).
Outstanding requests never hold up research on other crops. When one is
filled, the crop it belongs to is reopened and its doc updated.

## How to fill a request

Anyone can work on these, from any device. The fetched documents themselves
are never committed: this project keeps citations and findings only.

1. Pick an open request. Each is tagged by how findable its source is, and a
   tag may only be used when its condition holds:
   - **Online** — a specific document, or a specific web site identified as a
     likely source, is named for the item, and it is reachable on the open
     web but blocks automated access (HTTP 403, Cloudflare or reCAPTCHA
     pages, redirect loops). The `Where:` line gives that document or site.
   - **Library** — a specific document is identified that is not available
     from any accessible online source (paywalled, print-only or otherwise
     needing institutional access: books, chapters, theses, proceedings,
     older bulletins). The `Where:` line names the work.
   - **Open** — in any other case: no specific document and no specific
     likely site has been identified, only a fact the research still needs.
     An Open request carries a `Keywords:` line to search on and a separate
     detailed explanation (`Needs:`) of what is wanted and why. Filling it
     begins with finding a source: once a likely site or a specific work
     turns up, retag the request Online or Library and add its `Where:`.
2. Find the work from its citation, URL, `Where:` site or `Keywords:`, and
   check the title, year and edition match.
3. Save the document itself, not a landing page:
   - **PDF:** download the PDF, or scan the pages needed for a print work.
   - **Excel or other data files:** download the original file (`.xlsx`,
     `.csv`).
   - **HTML article:** use File → Save Page As → "Web Page, HTML Only", or
     print to PDF if the page builds its text with scripts.
4. Name it `<crop-id>--<short-name>.<ext>`, using the short name given in
   the request, for example `mango--litz-2009.pdf`.
5. Get it to whoever runs the research: in a working copy of this project,
   save it to the git-ignored `StepPlans/ManualFetch/` folder; otherwise send
   it to the researcher directly. Never add it to the repository.
6. Note in the request if what you found differs (a different edition or
   year, an abstract only, only some chapters), or if it can't be had at all.
   Ticking the box is optional; the researcher moves the entry to
   `research-requests-satisfied.md` once the file is read.

## Outstanding requests

### rice_ratoon (2026-12-19)

First research of `rice-ratoon.md`, promoted from PROPOSED after the distinctiveness check passed. The tropics review, the China review and the central-China energy paper were opened in part; mechanisation, stubble-height, nitrogen-timing, Indian and area items were read at search-snippet depth only.

- [ ] **`rice_ratoon--saito-2024-fcr-tables`** (Online): the data tables and figures of the 68-study review in *Field Crops Research* 314:109414.
  - **Where:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11203393/ (tables and supplementary data).
  - **Needed for:** Finding 1: main and ratoon yields by study, so ratios can be recomputed.
- [ ] **`rice_ratoon--stubble-height-trials`** (Library): the Cambridge *Experimental Agriculture* paper on early harvesting and stubble height, and the Korean stubble-height study.
  - **Needed for:** Finding 3: the conflicting optimum heights.
- [ ] **`rice_ratoon--mechanised-ratoon-loss`** (Online): *Journal of Integrative Agriculture* 2024 and *Agronomy* trials on combine rolling and stubble righting.
  - **Needed for:** Finding 4: the 3.8-20.1% loss range by machine type.
- [ ] **`rice_ratoon--china-ratoon-area-series`** (Open): ratoon rice area by province and year (1.0, 1.1 and 1.24 Mha reported).
  - **Keywords:** ratoon rice planting area China 2020 2022 hectares province.
  - **Needs:** Finding 6.
- [ ] **`rice_ratoon--indian-farming-icar`** (Online): the ICAR *Indian Farming* article on ratoon rice.
  - **Where:** epubs.icar.org.in (IndFarm article 105778).
  - **Needed for:** the 50-60% labour saving, the 19 of 43 Mha figure and the flood-loss claim (Finding 5).
- [ ] **`rice_ratoon--grain-quality`** (Open): milling, amylose and protein of ratoon against main-crop grain.
  - **Needs:** Agronomic data (Composition).
- [ ] **`rice_ratoon--labour-water-pests`** (Open): man-days, water m³/ha, and pest and weedy-rice carry-over in ratoon systems.
  - **Needs:** Agronomic data and Hazards (Not sourced).

### rice_hybrid_seed (2026-12-19)

First research of `rice-hybrid-seed.md`, promoted from PROPOSED after the distinctiveness check passed. The TNAU standard, the Rice Today article, the USDA report and four PMC papers were opened; the Telangana economics, province shares, panicle rot, sprouting and Hainan items were read at search-snippet depth only.

- [ ] **`rice_hybrid_seed--kaviraju-2025-oryza`** (Online): full text of the *ORYZA* 62(1):92-103 (2025) study of hybrid seed growers, organizers and companies in Telangana.
  - **Where:** the journal site or the ICAR e-pubs record.
  - **Needed for:** Finding 6: yields, prices, costs and the 53.64% / 10.26% benefit shares.
- [ ] **`rice_hybrid_seed--china-seed-base-statistics`** (Open): hybrid seed area and output by province and the Hainan winter-season calendar.
  - **Keywords:** hybrid rice seed production base area province Hainan Hunan Fujian; two-line seed production suitable period Hainan.
  - **Needs:** Finding 5 and the seed-crop calendar (currently the 70% share is snippet depth).
- [ ] **`rice_hybrid_seed--ga3-dose-reconciliation`** (Open): trials comparing 75 g/ha with 250-300 g/ha of GA3 on one line.
  - **Keywords:** GA3 dose hybrid rice seed production female parent yield; gibberellic acid 75 g/ha.
  - **Needs:** Finding 3 and E5.
- [ ] **`rice_hybrid_seed--a-line-multiplication-yield`** (Open): yield, labour and calendar of A-line multiplication against the maintainer line.
  - **Keywords:** male sterile line multiplication yield maintainer rice; A line seed yield t/ha.
  - **Needs:** the foundation tier of `rice_hybrid_seed` (the row `rice_a_line_multiplication` was rejected at the gate, 2026-12-19).
- [ ] **`rice_hybrid_seed--seed-crop-labour-water-duration`** (Open): man-days, irrigation water and days to harvest of the seed crop on a consistent base.
  - **Needs:** Agronomic data (labour, water use, duration: not sourced).
- [ ] **`rice_hybrid_seed--male-parent-grain-fate`** (Open): what happens to the male parent's grain after it is harvested and removed, and its value.
  - **Needs:** Harvest stages and the Uses chain.
- [ ] **`rice_hybrid_seed--seed-processing-fractions`** (Open): mass lost in drying, grading and packing hybrid seed beyond the 90-92% grading recovery.
  - **Needs:** Uses and processing (yield fractions).
- [ ] **`rice_hybrid_seed--gm-maintainer-regulation`** (Open): legal status of third-generation (transgenic maintainer) hybrid seed systems and seed phytosanitary rules by country.
  - **Needs:** Finding 7 and Invasiveness / biosecurity.

### rice_njavara (2026-12-18)

First research of `rice-njavara.md`, promoted from PROPOSED after the distinctiveness check passed. Every source was read at search-snippet depth only.

- [ ] **`rice_njavara--frontiers-2018-shashtika`** (Online): full text of "The Prehistoric Indian Ayurvedic Rice Shashtika Is an Extant Early Domesticate With a Distinct Selection History," *Frontiers in Plant Science* 2018.
  - **Where:** https://pmc.ncbi.nlm.nih.gov/articles/PMC6102419/ (PMC shows scripts a challenge).
  - **Needed for:** Finding 1: nearest subgroup, clade placement, origin evidence.
- [ ] **`rice_njavara--kau-thesis-inputs`** (Online): the Kerala Agricultural University thesis on inputs, productivity and quality in njavara.
  - **Where:** krishikosh.egranth.ac.in item 5810155567.
  - **Needed for:** Finding 3 and E1: yields by sowing date, biotype and land type, days to maturity.
- [ ] **`rice_njavara--deepa-2007-food-chemistry`** (Library): Deepa, Singh and Nidhi, "Quality evaluation of medicinal rice cv. Njavara," *Food Chemistry* (2007/2008).
  - **Where:** the journal, with an ICAR copy listed on krishikosh.
  - **Needed for:** Finding 4: composition figures and cooking time.
- [ ] **`rice_njavara--gi-registry-record`** (Online): the GI certificate for Navara Rice (number, dates, rules of the GI).
  - **Where:** IP India GI public search, application record for Navara Rice (ipindia.gov.in).
  - **Needed for:** Finding 6.
- [ ] **`rice_njavara--season-duration-and-sowing`** (Open): primary field figures for days to maturity and sowing season.
  - **Keywords:** Njavara days to maturity; Njavara duration 60 days field trial; Shashtika sali.
  - **Needs:** Finding 2: the 60, 70-75 and 90-day claims conflict.
- [ ] **`rice_njavara--navarakizhi-rice-quantity`** (Library): rice quantity per bolus and per course in Navarakizhi, from an Ayurvedic clinical text.
  - **Keywords:** Njavarakizhi shashtika shali pinda sweda quantity; Panchakarma rice bolus.
  - **Needs:** Finding 5 and the treatment chain.
- [ ] **`rice_njavara--dehusking-yield-storage`** (Open): husk fraction, shelf life of dehusked Njavara, and authenticity testing.
  - **Keywords:** Njavara shelf life; Njavara husk percentage; Navara adulteration SSR test.
  - **Needs:** the food chain, Storage line and Hazards.

### rice_weedy (2026-12-18)

First research of `rice-weedy.md`, promoted from PROPOSED after the distinctiveness check passed. Every source was read at search-snippet depth only.

- [ ] **`rice_weedy--us-cfr-361-seed-list`** (Online): current text of 7 CFR 361.6 and Part 360, to confirm whether red rice is a no-tolerance seed and a federal noxious weed.
  - **Where:** eCFR, Title 7 Part 361 section 361.6 and Part 360 section 360.200 (ecfr.gov; blocks scripts).
  - **Needed for:** Finding 8 and the invasiveness line.
- [ ] **`rice_weedy--fao-red-rice-monograph`** (Online): full FAO red rice monograph (publication a1023e).
  - **Where:** https://www.fao.org/docrep/pdf/010/a1023e/a1023e.pdf (only fragments read).
  - **Needed for:** Findings 3, 4 and 6: losses by country, seed-bank life, spread routes.
- [ ] **`rice_weedy--seed-longevity-years`** (Open): years weedy rice seed stays viable in soil by depth and climate.
  - **Keywords:** weedy rice seed longevity soil years; red rice seedbank half-life.
  - **Needs:** a persistence figure in years for the seed bank (Finding 4); only emergence by depth was read.
- [ ] **`rice_weedy--colour-sorting-yield`** (Open): mass fraction removed and the fate of rejects when mills colour-sort red kernels.
  - **Keywords:** colour sorter red rice reject milled rice dockage percentage.
  - **Needs:** the yield fraction of the contaminant stream (Uses).
- [ ] **`rice_weedy--control-cost-and-cultivars`** (Open): cost of stale seedbed, drill seeding and rotation, and competitive cultivars.
  - **Keywords:** weedy rice control cost per hectare; competitive rice cultivars weedy rice.
  - **Needs:** Finding 6.
- [ ] **`rice_weedy--outcrossing-non-imi-traits`** (Library): gene-flow data for herbicide-tolerance traits other than imidazolinone.
  - **Keywords:** glufosinate glyphosate tolerant rice weedy rice gene flow.
  - **Needs:** Finding 5.

### rice_tropical_japonica (2026-12-18)

First research of `rice-tropical-japonica.md`, promoted from PROPOSED after the distinctiveness check passed. Every source was read at search-snippet depth only.

- [ ] **`rice_tropical_japonica--area-and-yield-by-country`** (Open): area, share and yield of tropical japonica in the US, Indonesia, Brazil, Madagascar and Africa.
  - **Keywords:** tropical japonica share of rice area world; bulu javanica area Indonesia; Latin America tropical japonica upland irrigated share.
  - **Needs:** a world or regional share and non-US yields (Open research questions; Findings 1, 6 and 10).
- [ ] **`rice_tropical_japonica--us-long-grain-amylose`** (Online): apparent-amylose range and gel-consistency figures for US long-grain cultivars by *Waxy* allele.
  - **Where:** Ayres et al. 1997, *Crop Science* (US *Waxy* microsatellite pedigree study); USDA-ARS Dale Bumpers National Rice Research Center publications; sites that block scripts.
  - **Needed for:** Finding 4, where the FAO survey contradicts itself.
- [ ] **`rice_tropical_japonica--ratoon-ratio-and-main-crop`** (Online): main-crop and ratoon yields from the same Texas and Louisiana trials.
  - **Where:** Eagle Lake, Texas ratoon study, *Journal of Integrative Agriculture* 2021; LSU AgCenter Rice Research Station annual reports (2009 and later).
  - **Needed for:** Finding 3; the ratio of ratoon to main yield and the cutoff dates.
- [ ] **`rice_tropical_japonica--delayed-flood-water-use`** (Library): water applied (inches or m3/ha) in Arkansas and Louisiana delayed-flood rice.
  - **Where:** University of Arkansas Division of Agriculture, *Arkansas Rice Production Handbook* MP192 (water-management chapter); full text.
  - **Needed for:** the Water use line.
- [ ] **`rice_tropical_japonica--bulu-classification`** (Open): whether Indonesian bulu (javanica) varieties are all tropical japonica, with their yield, duration and market.
  - **Keywords:** bulu javanica rice tropical japonica genotyping Indonesia; padi bulu yield duration.
  - **Needs:** the Name-conflict note and Indonesian data (Naming and scope).
- [ ] **`rice_tropical_japonica--booting-cold-and-heat`** (Open): booting-stage cold threshold and heat-chalk response of tropical japonica against temperate japonica.
  - **Keywords:** tropical japonica booting stage cold sterility threshold; tropical japonica heat tolerance chalk.
  - **Needs:** Finding 7 and the Weather response line, now missing for the group.

### rice_hybrid (2026-12-18)

First research of `rice-hybrid.md`, promoted from PROPOSED after the distinctiveness check passed. Every source was read at search-snippet depth only.

- [ ] **`rice_hybrid--f2-yield-loss`** (Open): yield of grain saved from a hybrid rice crop and re-sown (F2) against the F1.
  - **Keywords:** hybrid rice F2 yield reduction farmer saved seed; segregation yield penalty hybrid rice.
  - **Needs:** the size of the loss that makes farmers re-buy seed each season (Finding 1), now unquantified.
- [ ] **`rice_hybrid--china-area-series`** (Online): official hybrid rice area, share and yield by year for China, and for India, Bangladesh, Vietnam and the Philippines.
  - **Where:** China Ministry of Agriculture and Rural Affairs statistical yearbooks; FAO W8595T and later FAO hybrid rice reports; national seed-association sites that block scripts.
  - **Needed for:** reconciling 18.5 Mha (63%), 12.8 Mha (41.4%), 16.7 and over 17 Mha for China (Finding 4).
- [ ] **`rice_hybrid--cytoplasm-and-disease`** (Open): share of China's A lines by sterile cytoplasm (WA, HL, BT), and disease and pest response of hybrids against inbreds.
  - **Keywords:** CMS-WA share hybrid rice A lines registered; hybrid rice cytoplasm diversification bacterial blight blast.
  - **Needs:** Finding 3(c) and the Hazards bullet on single-cytoplasm dependence.
- [ ] **`rice_hybrid--milling-and-seed-processing`** (Open): head-rice and whole-milling recovery of hybrid paddy against matched inbreds; mass yield and loss of drying, cleaning and packing F1 seed; seed-crop duration.
  - **Keywords:** hybrid rice head rice recovery matched inbred; hybrid seed processing recovery percent cleaning grading.
  - **Needs:** Finding 7 and the Uses and processing chain (yield fractions currently not sourced).
- [ ] **`rice_hybrid--super-hybrid-series`** (Library): Chinese national super hybrid rice programme yield reports (about 10.5 to 16.5 t/ha 2000-2017; the 23 t/ha plot).
  - **Where:** a peer-reviewed review or the programme's published yield-trial records; identified as news-level only so far (Finding 5).
- [ ] **`rice_hybrid--seed-price-and-labour`** (Open): hybrid seed price per kg against inbred and seed-crop labour on a consistent base, by country.
  - **Keywords:** hybrid rice seed price per kg Bangladesh India inbred comparison; hybrid seed production man-days per hectare survey.
  - **Needs:** the "over four times" price and the 100-500 man-days/ha range (Finding 2, Estimates).

### rice_aus (2026-12-18)

First research of `rice-aus.md`, promoted from PROPOSED after the distinctiveness check passed. Every source was read at search-snippet depth only.

- [ ] **`rice_aus--civan-2015-origin`** (Online): Civáň, Craig, Cox and Kelly 2015, "Three geographically separate domestications of Asian rice," *Nature Plants* 1:15164, and Choi et al. 2017, "Evolutionary history and origin of aus rice" (*Molecular Biology and Evolution*; check exact citation).
  - **Where:** nature.com and academic.oup.com (script access blocked); PMC copies if present.
  - **Needed for:** Finding 1 (origin, wild sister population, the conflict between the two claims).
- [ ] **`rice_aus--bbs-aus-series`** (Open): Bangladesh aus area, production and yield by year, paddy versus dehusked basis.
  - **Keywords:** BBS Yearbook of Agricultural Statistics aus area production yield; BRRI Annual Report aus.
  - **Needs:** reconcile the 1.81, 2.51 and 3.15 t/ha averages and the 0.97 and 1.14 Mha areas (Finding 3, Estimates).
- [ ] **`rice_aus--grain-quality-milling`** (Open): amylose, grain dimensions, cooking quality, milling and head-rice yield of aus landraces and BRRI aus-season varieties; traditional aus products.
  - **Keywords:** aus rice amylose gel consistency BRRI; aus landrace milling recovery; muri chira aus.
  - **Needs:** Composition, Uses and processing yield fractions, none sourced.
- [ ] **`rice_aus--photoperiod-labour-water`** (Open): aus photoperiod response, labour hours for broadcast or dry-seeded aus, irrigation depth.
  - **Keywords:** aus rice photoperiod insensitive BRRI; aus labour requirement direct seeded Bangladesh.
  - **Needs:** three Agronomic data lines marked Not sourced.

### rice_aromatic (2026-12-18)

First research of `rice-aromatic.md`, promoted from PROPOSED after the distinctiveness check passed. Most basmati, GI, residue and storage
items were read at search-snippet depth only; the requests below are the ones that would settle the weakest lines.

- [ ] **`rice_aromatic--mahajan-2015-basmati-photoperiod`** (Online): Mahajan et al. 2015, "Comparison of photoperiod sensitive and photoperiod insensitive basmati cultivars", *Crop & Pasture Science* 66(8):793-.
  - **Where:** doi 10.1071/CP14297 (publishing.csiro.au / connectsci.au); the publisher page returned 404 and a redirect to automated access.
  - **Needed for:** Yield, Finding 3 (planting-date effect on water productivity, head-rice recovery, cooked kernel length, amylose) and the cultivar yields.
- [ ] **`rice_aromatic--hom-mali-thung-kula-spec`** (Online): the product specification of the EU PGI "Khao Hom Mali Thung Kula Rong-Hai" and Implementing Regulation (EU) 2013/120.
  - **Where:** eur-lex.europa.eu/eli/reg_impl/2013/120/oj (returned an empty response to scripts); UK-republished specification at assets.publishing.service.gov.uk (PDF not text-extractable here).
  - **Needed for:** Finding 5 (provinces: three or five), harvest moisture, milling and ageing rules, grain dimensions, amylose, maximum yield.
- [ ] **`rice_aromatic--vanavichit-2018-tables`** (Online): Vanavichit et al. 2018, *Rice* 11:20, Table 4 and the rest of the paper (PDF).
  - **Where:** doi 10.1186/s12284-018-0212-7 (PDF version; the page read was truncated and the table headings were garbled).
  - **Needed for:** a reliable 'KDML105' yield, duration and amylose, and a planting calendar.
- [ ] **`rice_aromatic--basmati-review-2018`** (Online): the 2018 *Rice* review of basmati breeding, doi 10.1186/s12284-018-0213-6.
  - **Where:** thericejournal.springeropen.com (full text).
  - **Needed for:** Finding 3 and Cultivars (opened only at snippet depth).
- [ ] **`rice_aromatic--ageing-basmati`** (Open): commercial ageing period for basmati, elongation gain by months, 2AP loss by temperature and moisture, and the storage deadline.
  - **Keywords:** basmati ageing storage months kernel elongation 2-acetyl-1-pyrroline loss; aged basmati trade grade.
  - **Needs:** Finding 4's trade-off and the ageing step's yield and spoilage deadline, now only a four-month study and a three-month 2AP figure.
- [ ] **`rice_aromatic--milling-yield-aromatic`** (Open): paddy to brown to white and head-rice fractions for basmati and jasmine, including breakage on aged grain.
  - **Keywords:** basmati milling yield head rice recovery paddy brown rice; Hom Mali milling yield.
  - **Needs:** the processing-chain yield fractions; only 'KDML105' head rice 58-60% was found.
- [ ] **`rice_aromatic--seed-isolation-purity`** (Open): isolation distance, outcrossing rate and rouging standards for aromatic rice seed.
  - **Keywords:** basmati seed certification isolation distance outcrossing rate rice; aromatic rice genetic purity.
  - **Needs:** Pollination and the seed-production line.
- [ ] **`rice_aromatic--basmati-gi-status-eu`** (Open): current outcome of the India and Pakistan EU basmati PGI applications after March 2026, and the current EU tricyclazole limit.
  - **Keywords:** basmati PGI European Commission decision; tricyclazole MRL rice EU 2026.
  - **Needs:** Findings 5 and 6, both dated.
- [ ] **`rice_aromatic--basmati-area-disease`** (Open): basmati area, regional calendar, disease profile (blast, bakanae, bacterial leaf blight) and lodging for Basmati 370 and Taraori.
  - **Keywords:** basmati area hectares India Pakistan; Basmati 370 Taraori bakanae lodging yield.
  - **Needs:** Agronomic data and Hazards; none found for traditional basmati.

### rice_floating (2026-12-17)

First research of `rice-floating.md` (deepwater and floating rice culture), all sources read at search-snippet depth.
Weak on yield, cultivar timing, harvest method, fish and the Thai and Niger calendars.

- [ ] **`rice_floating--kende-1998`** (Library): Kende, van der Knaap and Cho, "Deepwater rice: a model plant to study
  stem elongation," *Plant Physiology* 118(4): 1105-1110 (1998).
  - **Where:** the journal, via a library or institutional access.
  - **Needed for:** the elongation rate in cm per day and the internode mechanism (Finding 1).
- [ ] **`rice_floating--dwivedi-irri`** (Online): Dwivedi and co-workers, the IRRI submergence-tank study on elongation
  by water depth and seedling age (core.ac.uk record).
  - **Where:** core.ac.uk full text (file not read past the snippet).
  - **Needed for:** exact year, authors and depth-by-age results (Finding 2).
- [ ] **`rice_floating--bhuiyan-2004`** (Library): Bhuiyan and colleagues, IRRI work on the flood-prone rice ecosystem
  and deepwater area.
  - **Where:** IRRI publications or a library.
  - **Needed for:** a deepwater-only global area (Finding 5, Open questions).
- [ ] **`rice_floating--bangladesh-survey-1988`** (Library): "Deepwater rice in selected districts of Bangladesh"
  (1988), AGRIS record 6471d3a02a40512c710e745e.
  - **Where:** a national agricultural library.
  - **Needed for:** the full yield, cultivar and practice tables (Findings 5, 7).
- [ ] **`rice_floating--jircas-landraces`** (Online): JIRCAS technical report tars11 (pp. 101-108) on Bangladeshi
  deepwater landraces.
  - **Where:** jircas.go.jp (PDF).
  - **Needed for:** per-cultivar vegetative and photoperiod phase days (Finding 4).
- [ ] **`rice_floating--molle-2021`** (Online): Molle and others, *Southeast Asian Studies* 10(1): 141-168 (2021), Chao
  Phraya floodplain intensification.
  - **Where:** jstage.jst.go.jp.
  - **Needed for:** the Thai area, calendar and variety detail (Finding 7).
- [ ] **`rice_floating--harvest-boat`** (Open): how floating rice is harvested from deep water, and the labour for it.
  - **Keywords:** deepwater rice harvest boat canoe sickle labour days Bangladesh Thailand Niger.
  - **Needs:** harvest method, person-days per hectare, and threshing and drying after a boat harvest.
- [ ] **`rice_floating--seeding-rate`** (Open): broadcast seeding rate (kg/ha) and the dry-sowing calendar by country.
  - **Keywords:** deepwater rice seed rate kg/ha broadcast dry seeding date Thailand Niger.
  - **Needs:** a rate and sowing date range for Findings 3 and Agronomic data.
- [ ] **`rice_floating--fish-and-aus`** (Open): fish yield and the aus companion crop in deepwater rice fields.
  - **Keywords:** deepwater rice fish capture yield kg/ha floodplain aus mixed sowing.
  - **Needs:** fish yield and what the aus companion adds (Finding 8).
- [ ] **`rice_floating--mekong-yield`** (Online): the Rufford and IUCN project reports on floating rice in the Mekong
  Delta.
  - **Where:** media.rufford.org project reports; iucn.org news.
  - **Needed for:** a t/ha yield and cultivar name for Long An and An Giang (Findings 5, 9).
- [ ] **`rice_floating--ritual`** (Open): any ritual or festival use of deepwater or floating rice.
  - **Keywords:** floating rice ritual Mekong Khmer Bangladesh harvest festival deepwater.
  - **Needs:** tradition-by-tradition rules, if any.

### rice_wild (2026-12-17)

First research of `rice-wild.md` (*Zizania* spp., mainly *Z. palustris*), a row under `rice.md` by common name only.
Strong on the lake and paddy harvest, shatter and asynchronous ripening, seed dormancy, the sulfate limit, the Minnesota
harvest law and the *Z. latifolia* gall. Every source was read at search-snippet depth only; there is no current
production series and no per-step processing yield.

- [ ] **`rice_wild--processing-yield`** (Open): mass fractions for knocking, drying, parching, hulling and winnowing, and the
  spoilage deadline of green rice.
  - **Keywords:** wild rice processing yield green rice finished rice percent; wild rice parching hulling recovery; green
    wild rice storage time.
  - **Needs:** the Uses chain and Finding 9, where only a "shrinks by half" anecdote was found.
- [ ] **`rice_wild--umn-harvest-and-disease`** (Online): the University of Minnesota wild rice breeding and genetics pages
  (harvesting techniques, diseases, nutritional profile).
  - **Where:** wildricebreedingandgenetics.umn.edu (harvesting, diseases and nutrition PDFs).
  - **Needed for:** Findings 8 and 9, the composition bullet and the labour bullet.
- [ ] **`rice_wild--mn-extension-1982`** (Online): the Minnesota extension bulletin on wild rice (legislative library item
  820772) in full.
  - **Where:** lrl.mn.gov/docs/pre2003/other/820772.pdf.
  - **Needed for:** the 50, 150-200 and 1,000 lb/acre yields in Finding 2.
- [ ] **`rice_wild--sask-wild-rice`** (Online): the Saskatchewan Ministry of Agriculture wild rice guide in full.
  - **Where:** saskatchewan.ca, wild rice specialty crop page.
  - **Needed for:** the multi-pass harvest figures (Finding 3) and the 560 lb/acre record.
- [ ] **`rice_wild--xie-2023-zizania-review`** (Online): Xie et al. (2023) review of *Zizania*, *Frontiers in Plant Science*,
  doi 10.3389/fpls.2023.1183739.
  - **Where:** frontiersin.org.
  - **Needed for:** domestication, shattering genetics and *Z. latifolia* yield (Findings 1, 4).
- [ ] **`rice_wild--mcgilp-2020-seed-storage`** (Online): McGilp et al. (2020) on storage conditions for cultivated northern
  wild rice seed, *Seed Science Research*.
  - **Where:** cambridge.org (Seed Science Research).
  - **Needed for:** the 7-week and 20% to 76% figures in Finding 5, now from an abstract.
- [ ] **`rice_wild--pastor-2017-sulfate`** (Online): Pastor et al. (2017), sulfate and sulfide on the life cycle of *Z.
  palustris*, *Ecological Applications*.
  - **Where:** eqb.state.mn.us copy of the paper.
  - **Needed for:** the 250 mg/L result and the conflict with the Saskatchewan 105-575 mg/L growth (Finding 6).
- [ ] **`rice_wild--ziibiwing-ricing`** (Online): the Saginaw Chippewa Ziibiwing Center "Ricing" document.
  - **Where:** scit-nsn.gov/ziibiwing, "Ricing" PDF.
  - **Needed for:** the Anishinaabe ritual block, where no rule beyond the prophecy and ceremonial meal was found.
- [ ] **`rice_wild--fws-erss-manchurian-wildrice-2025`** (Online): US FWS ecological risk screening summary for Manchurian
  wild rice (April 2025), and the EPPO Alert List article.
  - **Where:** fws.gov and gd.eppo.int (article 7456).
  - **Needed for:** Finding 10 and the Invasiveness bullet, read at snippet depth only.
- [ ] **`rice_wild--area-yield-production`** (Open): current area, paddy yield and production of cultivated and lake wild rice
  by region.
  - **Keywords:** wild rice production pounds Minnesota California Saskatchewan NASS; cultivated wild rice yield lb/acre.
  - **Needs:** Findings 1 and 2 and the Yield bullet, all from 1980s-1990s figures.
- [ ] **`rice_wild--contaminants-ergot`** (Open): ergot (*Claviceps zizaniae*) and heavy-metal or arsenic content in harvested
  wild rice grain.
  - **Keywords:** wild rice ergot grain contamination; wild rice cadmium arsenic mercury; Zizania palustris sediment uptake.
  - **Needs:** the Hazards bullets, where neither was found.
- [ ] **`rice_wild--paddy-agronomy`** (Open): pollination, photoperiod, seed rate, spacing, pH, salinity and labour for
  paddy wild rice.
  - **Keywords:** wild rice paddy seeding rate; Zizania palustris photoperiod; wild rice paddy labour hours.
  - **Needs:** the Pollination, Photoperiod, Establishment, Soil and Labor bullets.
- [ ] **`rice_wild--jiaobai-yield-and-harvest`** (Library): Chinese agronomy literature on *jiaobai* (*Z. latifolia*) yield per
  hectare, single- and double-crop systems, and harvest timing.
  - **Where:** Chinese agricultural journals and databases (CNKI); check the title against the citation.
  - **Needed for:** Finding 4, where only a harvest window fragment and one area figure were found.
- [ ] **`rice_wild--anishinaabe-harvest-rules`** (Library): Anishinaabe ricing protocols (offerings, who may harvest, tool and
  ceremony rules).
  - **Where:** the "Those Who Watch Over the Wild Rice" guidebook (Minnesota) and tribal natural-resource office publications.
  - **Needed for:** the Religious block rules.

### rice_wild_water_bamboo (2026-12-17)

First research of `rice-wild-water-bamboo.md` (*Zizania latifolia*, jiaobai), promoted from PROPOSED after the distinctiveness
check passed. Strong on the plant-fungus complex, the two ecotypes and photoperiod gating, the postharvest deadline and the
water-depth rules; every source was read at search-snippet depth only, and there is no per-100 g gall composition, no
national yield series and no trimming yield.

- [ ] **`rice_wild_water_bamboo--gall-composition`** (Open): fresh-gall composition per 100 g (moisture, protein, fibre, sugar,
  vitamins, minerals), by cultivar and season.
  - **Keywords:** jiaobai composition per 100 g; Zizania latifolia swollen culm moisture fibre protein; Chinese food composition table jiaobai.
  - **Needs:** the Composition bullet, where only prose was found.
- [ ] **`rice_wild_water_bamboo--foods-2023-galls`** (Online): *Foods* 13(1):30 (2023) paper on galls by cultivar and growing season.
  - **Where:** mdpi.com/2304-8158/13/1/30.
  - **Needed for:** composition, cultivar groups (spring and autumn) and the Cultivars bullet.
- [ ] **`rice_wild_water_bamboo--wu-2023-review`** (Online): Wu et al. (2023) review of *Z. latifolia* phytochemistry and nutrition,
  *Critical Reviews in Food Science and Nutrition*, doi 10.1080/10408398.2023.2186125.
  - **Where:** tandfonline.com.
  - **Needed for:** composition tables and medicinal claims.
- [ ] **`rice_wild_water_bamboo--xie-2023-zizania-review`** (Online): Xie et al. (2023), *Frontiers in Plant Science*,
  doi 10.3389/fpls.2023.1183739 (also requested under `rice_wild`).
  - **Where:** frontiersin.org.
  - **Needed for:** Findings 1, 2 and 7 at full-text depth.
- [ ] **`rice_wild_water_bamboo--ecotypes-2019`** (Online): *Frontiers in Plant Science* 2019 (doi 10.3389/fpls.2019.01406), the ecotype paper.
  - **Where:** frontiersin.org.
  - **Needed for:** single- versus double-season differences and the second-harvest timing conflict.
- [ ] **`rice_wild_water_bamboo--precooling-2024`** (Online): *Plants* 13(20):2856 (2024) and the pre-cooling study (DOAJ 8afba240).
  - **Where:** mdpi.com/2223-7747/13/20/2856.
  - **Needed for:** Finding 5 and the Storage bullet at full-text depth.
- [ ] **`rice_wild_water_bamboo--taiwan-moa-harvest`** (Online): Taiwan Council of Agriculture jiaobai pages (black heart and harvest timing).
  - **Where:** moa.gov.tw (ws.php?id=2447 and id=17870).
  - **Needed for:** Finding 1 and the harvest deadline.
- [ ] **`rice_wild_water_bamboo--yield-area-china`** (Library): Chinese agronomy literature on jiaobai yield per hectare by ecotype,
  planting density and national or provincial area and production.
  - **Where:** CNKI and provincial agricultural yearbooks; Zhejiang Agricultural Sciences 2024 issue 10, items 008 and 009 in full.
  - **Needed for:** Finding 4 and the Yield bullet.
- [ ] **`rice_wild_water_bamboo--stock-and-degeneration`** (Library): Chinese work on infected seedling stock and nursery practice,
  including the paper on second-nursery seedlings of double-season jiaobai.
  - **Where:** CNKI (search the title in the citation record).
  - **Needed for:** the Propagation bullet and fungal or clonal degeneration.
- [ ] **`rice_wild_water_bamboo--trimming-yield-labour`** (Open): trimmed-gall yield per cut shoot, harvest and trimming labour per mu.
  - **Keywords:** jiaobai trimming yield sheath removal percent; jiaobai harvest labour days per mu.
  - **Needs:** the Uses chain yield fraction and the Labor bullet.
- [ ] **`rice_wild_water_bamboo--contaminants-residue`** (Open): heavy metals in pond-grown aquatic vegetables, and fungicide residue
  rules for fenaminosulf on jiaobai.
  - **Keywords:** jiaobai cadmium lead aquatic vegetable; fenaminosulf residue limit; Zizania latifolia fungicide withdrawal.
  - **Needs:** the Hazards bullets.
- [ ] **`rice_wild_water_bamboo--makomo-ritual`** (Library): Japanese folklore and shrine sources on makomo (Obon mats and horse figures,
  Izumo and Komo shrine uses, the Akita river-floating custom).
  - **Where:** Japanese folklore dictionaries and shrine publications.
  - **Needed for:** the Religious block, now one commercial source.

### rice_wild_water_bamboo_single_season (2026-12-18)

First research of `rice-wild-water-bamboo-single-season.md`, promoted from PROPOSED after the distinctiveness check passed. Species-level gaps
stay under `rice_wild_water_bamboo`.

- [ ] **`rice_wild_water_bamboo_single_season--ecotype-refs`** (Library): Ke (2008) and Guo et al. (2007), the ecotype references cited by the 2019
  *Frontiers in Plant Science* paper (doi 10.3389/fpls.2019.01406).
  - **Where:** the reference list of that paper (frontiersin.org); full citations to be taken from it.
  - **Needed for:** height, rhizome count, range and yield differences between the two ecotypes.
- [ ] **`rice_wild_water_bamboo_single_season--zhenong7-yuyao`** (Online): Yuyao single-season comparison, *Zhejiang Agricultural Sciences* 2024, issue 10, item 008.
  - **Where:** zjnykx.cn or CNKI (record 010zjnykx202410008).
  - **Needed for:** absolute yields and dates for the Cultivars and Yield bullets.
- [ ] **`rice_wild_water_bamboo_single_season--ny-t-2723`** (Library): NY/T 2723, *Jiaobai production technical rules* (China agricultural industry standard).
  - **Where:** Chinese standards libraries.
  - **Needed for:** plain-paddy spacing, fertilizer and water for the single-season crop.
- [ ] **`rice_wild_water_bamboo_single_season--same-site-trial`** (Open): same-site yield trial of single- and double-season jiaobai.
  - **Keywords:** single-season double-season jiaobai yield comparison same site; 单季 双季 茭白 产量 比较.
  - **Needs:** Finding 2's like-for-like yield comparison, which now mixes cultivars and provinces.

### rice_wild_water_bamboo_double_season (2026-12-18)

First research of `rice-wild-water-bamboo-double-season.md`, promoted from PROPOSED after the distinctiveness check passed. Species-level gaps
stay under `rice_wild_water_bamboo`; the same-site ecotype yield trial is filed under `rice_wild_water_bamboo_single_season`.

- [ ] **`rice_wild_water_bamboo_double_season--zhejiao7-yujiao4`** (Online): the two cultivar papers behind the autumn and summer yields, gall temperature and per-gall weights.
  - **Where:** aminer.org records 5c755d74f56def9798a9730e ('Zhejiao 7' breeding) and 604b440b6f90b7f6caf8e851 ('Yujiao 4' characteristics and cultivation points); full text via CNKI.
  - **Needed for:** Yield, Cultivars, Weather response, and whether the per-mu yields are shelled or net (the trimming-yield figure).
- [ ] **`rice_wild_water_bamboo_double_season--tongxiang-jiao-rice`** (Online): *Zhejiang Agricultural Sciences* 2024, 65(10), item 009, "Jiao-rice two crops a year, first trial".
  - **Where:** zjnykx.cn or CNKI (record 010zjnykx202410009).
  - **Needed for:** whether an autumn crop is taken in the rotation, planting density, and the three cultivars' yields.
- [ ] **`rice_wild_water_bamboo_double_season--second-nursery`** (Online): *Yangtze Vegetables* 2020, "Second-round seed-nursery technique for gall-carrying seedlings of double-season jiaobai".
  - **Where:** CNKI or aminer.org record 604b46836f90b7f6ca0dcd40.
  - **Needed for:** Propagation, stock degeneration rates and the nursery steps.
- [ ] **`rice_wild_water_bamboo_double_season--longjiao2-selection`** (Library): the selection record and cultivation notes for 'Longjiao 2'.
  - **Where:** Chinese horticultural journals (CNKI); check the title against the citation.
  - **Needed for:** the Cultivars bullet for the most widely grown line.
- [ ] **`rice_wild_water_bamboo_double_season--overwintering-autumn-cut`** (Open): frost loss of clumps, cut-back date, winter cover, and what a heavy autumn cut costs the summer crop.
  - **Keywords:** 双季茭白 越冬 冻害 割茬 秋茭 夏茭 产量 影响; double-season jiaobai overwintering clump autumn cut summer yield.
  - **Needs:** the Harvest stages trade-off and the Weather response (frost) bullet, now only protection measures at snippet depth.
- [ ] **`rice_wild_water_bamboo_double_season--regional-yield-series`** (Open): provincial area, output and average yield of double-season jiaobai, to set against the cultivar records.
  - **Keywords:** 双季茭白 面积 产量 统计 黄岩 桐乡 缙云; Huangyan double-season jiaobai area output.
  - **Needs:** Finding 3's gap between a regional floor of about 1,500 kg per mu and cultivar records of about 4,000 kg per mu.

### rice_african (2026-12-17)

First research of `rice-african.md` (*Oryza glaberrima*), a child of `rice.md`. Strong on origin, the stress and
resistance traits, the S1 breeding barrier, grain quality and the Jola and Maroon ritual use; every source was read
at search-snippet depth only, and there is no country area or yield series.

- [ ] **`rice_african--teeken-2012`** (Online): the farmer-survey paper behind the reasons for abandoning the crop.
  - **Where:** Teeken B., Nuijten E., Temudo M.P., Okry F., Mokuwa A., Struik P.C., Richards P. (2012) "Maintaining or
    Abandoning African Rice: Lessons for Understanding Processes of Seed Innovation", *Human Ecology* 40(6):879-892,
    doi 10.1007/s10745-012-9528-x.
  - **Needed for:** Finding 2 and the milling conflict in Finding 10, now only a secondary account.
- [ ] **`rice_african--carney-black-rice`** (Library): Carney J.A. (2001) *Black Rice: The African Origins of Rice
  Cultivation in the Americas*, Harvard University Press.
  - **Where:** the book, or a library copy.
  - **Needed for:** Finding 11, now taken from later papers.
- [ ] **`rice_african--davidson-2010`** (Library): Davidson J. (2010) "Cultivating knowledge: Cosmology and ritual in
  Djola rice farming", *American Ethnologist* (Djola of Guinea-Bissau).
  - **Where:** the journal, or a library copy; check the title against the citation.
  - **Needed for:** the Jola ritual block, where no rule beyond "always plant it" was found.
- [ ] **`rice_african--pinas-2025-black-rice`** (Online): the black-rice chapter of the 2025 Wageningen thesis.
  - **Where:** repository.naturalis.nl, "Pinas 2025 More than a grain".
  - **Needed for:** Maroon planting rules and funeral use, none yet sourced.
- [ ] **`rice_african--linares-2002`** (Online): Linares O.F. (2002) "African rice (*Oryza glaberrima*): History and
  future potential", *PNAS* 99:16360-16365, read in full.
  - **Where:** PMC138616.
  - **Needed for:** Findings 1 and 2 and the 20% share.
- [ ] **`rice_african--area-yield-by-country`** (Open): current area, yield and output of *O. glaberrima* by country.
  - **Keywords:** African rice glaberrima area hectares Guinea Sierra Leone Senegal; AfricaRice glaberrima statistics.
  - **Needs:** Findings 2 and 3 have no country series and one unsourced share.
- [ ] **`rice_african--milling-and-processing-yield`** (Open): hulling, milling and parboiling yield for *glaberrima*,
  and whether it is easy or hard to mill.
  - **Keywords:** glaberrima milling recovery head rice; African rice parboiling yield; glaberrima hulling.
  - **Needs:** Finding 10's conflict and the Uses chain, where only an accession-mean machining yield was found.
- [ ] **`rice_african--weeds-labour-seeding`** (Open): weed-loss percentage against *sativa*, labour in person-days,
  and seed rate and spacing for *glaberrima*.
  - **Keywords:** glaberrima weed competition yield loss percent; African rice sowing rate; African rice labour.
  - **Needs:** the Labor and Establishment bullets and Finding 4.

### rice_upland (2026-12-17)

First research of `rice-upland.md` (*Oryza sativa*, rainfed upland culture), a child of `rice.md`. Strong on the
regional split, the 20 mm-in-5-days rule, drought roots, the phosphorus and blast trade-off, northern Laos swidden
results, NERICA, the Cerrado intercrop trials and the arsenic and cadmium trade-off; every source was read at
search-snippet depth only, and none of the swidden work is outside northern Laos.

- [ ] **`rice_upland--area-yield-by-country`** (Online): current upland rice area, yield and output by country.
  - **Where:** AfricaRice and IRRI statistics, CONAB (Brazil), Lao Ministry of Agriculture and Forestry; FAOSTAT
    does not split rice ecologies; Saito et al. 2018 (*Plant Production Science*) read in full.
  - **Needed for:** Findings 1 and 2, currently an 8% against 11% share with no country series.
- [ ] **`rice_upland--weeding-labour-and-seeding-rate`** (Open): weeding labour in person-days per hectare for
  upland and swidden rice, and a seeding rate that agrees with the dibbling spacing.
  - **Keywords:** upland rice weeding person-days per hectare; swidden rice labour calendar; upland rice seed rate
    kg/ha dibbling.
  - **Needs:** the Labor bullet has no weeding figure, and the 50 kg/ha rate disagrees by about tenfold with the
    30 x 12.5 cm, 7-seed spacing (Estimates).
- [ ] **`rice_upland--water-deficit-by-stage`** (Open): seasonal water use and the mm deficit that cuts yield at
  panicle initiation, flowering and grain filling, for rainfed upland types.
  - **Keywords:** upland rice drought stage yield loss percent; panicle initiation water stress rainfed rice mm.
  - **Needs:** Finding 3 has only a 20 mm per 5 days rule from extension handbooks.
- [ ] **`rice_upland--phosphorus-and-blast`** (Online): reconcile "phosphate raises blast" with "P and K
  deficiency raises disease" and give rates.
  - **Where:** PMC9790844 and the PhilRice disease guide, read in full.
  - **Needs:** Finding 5 states both with no resolution.
- [ ] **`rice_upland--swidden-ritual-rules`** (Open): whether swidden rice rites carry rules (sowing date, tabu,
  weeding bans), and Karen and Hmong practice.
  - **Keywords:** swidden rice ritual calendar tabu Karen Hmong Akha sowing ceremony rules.
  - **Needs:** the Religious block names rites but no rule a game could apply.

### rice_glutinous (2026-12-17)

First research of `rice-glutinous.md` (*Oryza sativa* var. *glutinosa*), a child of `rice.md`. Strong on the
*Wx* null allele and amylose class, the amylopectin-chain basis of mochi hardening, Laos and Thai Northeast
dependence, the brewing trade into China, outcrossing and seed purity, RD6 and the choking hazard; every source
was read at search-snippet depth only, and the Thai and Lao figures are about 2013.

- [ ] **`rice_glutinous--faostat-area-yield`** (Online): current glutinous rice area, yield and output for
  Thailand, Laos, Vietnam, Myanmar, China, Japan and Korea, to replace the 2013-era figures.
  - **Where:** Thai Office of Agricultural Economics (oae.go.th) crop statistics; Lao Ministry of Agriculture and
    Forestry statistics; MAFF Japan (mochigome area); FAOSTAT does not split glutinous from other paddy.
  - **Needed for:** Finding 3, the Yield bullet and the Estimates section.
- [ ] **`rice_glutinous--steaming-mochi-mass-balance`** (Open): cooked-to-raw mass ratio for steamed sticky rice,
  mochi and *mochiko* flour yield per kg of milled rice, and the spoilage deadline for soaked and steamed grain.
  - **Keywords:** sticky rice cooked weight ratio water uptake; mochi yield per kg mochigome; mochiko milling
    yield; water activity mochi mould shelf life.
  - **Needs:** the steamed, mochi and flour chains in Uses have no mass yield or deadline, and the shelf-life figures
    are blog-grade.
- [ ] **`rice_glutinous--waxy-seed-isolation`** (Open): an official isolation distance and purity threshold for
  waxy rice seed production, from a seed-certification scheme.
  - **Keywords:** waxy rice seed certification isolation distance; glutinous rice seed purity standard Thailand
    Rice Department; Japan mochigome seed production isolation.
  - **Needs:** Finding 5 has field outcrossing rates but no rule that a seed grower would follow.
- [ ] **`rice_glutinous--brewing-demand`** (Open): how much glutinous rice goes to huangjiu, *makgeolli* and
  liquor, with grain grade (whole against broken) and yield per kg.
  - **Keywords:** glutinous rice huangjiu consumption tonnes; broken glutinous rice liquor; makgeolli
    glutinous rice ratio.
  - **Needs:** Finding 4 shows China imports for alcohol but gives no tonnage, grade rule or conversion.
- [ ] **`rice_glutinous--wx-alleles-and-origin`** (Online): reconcile the 23-bp exon-2 insertion with the
  intron-1 splice-donor allele, and where each occurs.
  - **Where:** Olsen and Purugganan 2002, *Genetics* 162(2) (PMC1462305), and PMC9066796 (2,108-accession GWAS),
    read in full.
  - **Needs:** the Naming section's unresolved allele and origin conflict.

### rice_japonica (2026-12-17)

First research of `rice-japonica.md` (*Oryza sativa* subsp. *japonica*), a child of `rice.md`. Strong on
the *Wx^b* amylose class, nitrogen and heat effects on eating quality, booting-stage chilling and
deep-water protection, Japan's cultivar concentration and policy, grain cadmium and shattering, sake
polishing and California medium grain; every source was read at search-snippet depth only, and
yield by region, sake mass balance and current cold-tolerance figures were not reached.

- [ ] **`rice_japonica--faostat-yield`** (Online): japonica paddy yield (t/ha) and area for Japan, Korea and
  northeast China, to replace the single-country figures.
  - **Where:** FAOSTAT "Crops and livestock products" (Rice, paddy, code 27); MAFF crop statistics.
  - **Needed for:** the Yield bullet and Finding 4; shared with `rice_indica--faostat-yield`.
- [ ] **`rice_japonica--sake-rice-agronomy`** (Open): paddy yield per hectare for sake cultivars, sake produced
  per kg of polished rice, and the spoilage limits for soaked, steamed and koji rice.
  - **Keywords:** Yamada Nishiki yield kg/10a; sake yield per kg rice; koji room time limit; steamed rice
    cooling hold time.
  - **Needs:** the sake chain in Finding 6 and Uses has no mass yield or deadline per step.
- [ ] **`rice_japonica--cool-tolerance-cultivars`** (Open): current cool-tolerant cultivars (Hokkaido, Tohoku)
  with booting-stage critical temperatures and the current deep-water recommendation.
  - **Keywords:** Kirara397 Yumepirika cool tolerance booting; rice sterility critical temperature
    cultivar rating; deep water irrigation depth 15-20 cm.
  - **Needs:** Finding 3 relies on older cultivars ('Hayayuki', 'Norin 20').
- [ ] **`rice_japonica--cadmium-limits`** (Open): Codex, EU, Chinese and Japanese cadmium limits for rice,
  and measured grain Cd by subspecies from a single trial.
  - **Keywords:** Codex cadmium rice 0.4 mg/kg; Japan rice cadmium standard; Norton cadmium arsenic panel.
  - **Needs:** Finding 5 has relative ranking and a knock-out result, no regulatory limit.
- [ ] **`rice_japonica--arborio-subspecies`** (Open): whether Arborio and Carnaroli are japonica, and Italian
  area, yield and classes (Ente Risi).
  - **Keywords:** Arborio japonica; Ente Risi varietà classificazione; Italian rice area by class.
  - **Needs:** the subspecies placement of `rice_risotto` (now researched, `rice-risotto.md`).

### rice_indica (2026-12-17)

First research of `rice-indica.md` (*Oryza sativa* subsp. *indica*), a child of `rice.md`.
Strong on amylose and eating quality, parboiling share, hybrid-rice yield and seed system,
grain arsenic by subspecies and water regime, and heat/chilling response; every source was
read at search-snippet depth only, and indica-specific yield, step-level processing yields and
IRRI agronomy limits were not reached.

- [ ] **`rice_indica--irri-agronomy`** (Online): critical day length, temperature limits,
  standing-water depth and typical duration classes for indica.
  - **Where:** IRRI Rice Knowledge Bank (knowledgebank.irri.org).
  - **Needed for:** Photoperiod sensitivity, Climate zones, Water regime and Finding 7.
- [ ] **`rice_indica--faostat-yield`** (Online): paddy yield (t/ha) and area, to anchor
  the hybrid and regional figures.
  - **Where:** FAOSTAT "Crops and livestock products" (Rice, paddy, code 27).
  - **Needed for:** the Yield bullet; shared with `rice--faostat-yield`.
- [ ] **`rice_indica--norton-2012`** (Online): the full text of Norton et al. 2012, "Variation
  in grain arsenic assessed in a diverse panel of rice (*Oryza sativa*) grown in multiple
  sites", *New Phytologist* (PubMed 22142234), for subpopulation-level inorganic arsenic.
  - **Where:** New Phytologist / Rothamsted repository.
  - **Needed for:** Finding 6, in place of the snippet-depth subspecies ranking.
- [ ] **`rice_indica--parboil-mass-balance`** (Open): mass yield and spoilage deadline for each
  soak, steam, dry, hull and polish step of parboiled indica, with typical head-rice recovery.
  - **Keywords:** parboiled rice mass balance; parboiled head rice yield %; soaked paddy
    fermentation time limit; indica milling recovery by variety.
  - **Needs:** the parboiled chain in Uses and processing has no per-step yield or deadline,
    and the generic rough-rice figures are not indica-specific. Related to `rice--parboil-yields`.
- [ ] **`rice_indica--amylose-grades`** (Open): amylose, gel-consistency and gelatinisation-
  temperature class limits for indica market grades, and how they set cooked texture.
  - **Keywords:** rice amylose classes waxy low intermediate high; gel consistency; alkali
    spreading value indica grades.
  - **Needs:** Finding 2 has Chinese-variety means and one certification range, not the grade
    boundaries a downstream product model would use. Related to `rice--irri-agronomy`.

### rice (2026-12-17)

First research of `rice.md` (*Oryza sativa*), the umbrella rice row. Strong on the
milling chain, arsenic limits and ritual rules; thin on agronomy numbers, which the
searches did not reach.

- [ ] **`rice--faostat-yield`** (Online): paddy yield (t/ha) by country and world, and
  area harvested.
  - **Where:** FAOSTAT "Crops and livestock products" (Rice, paddy, code 27).
  - **Needed for:** the Yield bullet and Finding 1 [1].
- [ ] **`rice--fdc-composition`** (Online): the primary USDA FoodData Central records for
  raw white, brown and parboiled rice.
  - **Where:** USDA FoodData Central (fdc.nal.usda.gov).
  - **Needed for:** the Composition bullet [9].
- [ ] **`rice--irri-agronomy`** (Online): days to maturity, photoperiod, temperature and
  salinity thresholds, and standing-water depths.
  - **Where:** IRRI Rice Knowledge Bank (knowledgebank.irri.org).
  - **Needed for:** Climate zones, Photoperiod, Soil, Weather response and Water regime.
- [ ] **`rice--arsenic-conditions`** (Open): what raises or lowers grain inorganic arsenic
  (flooding, soil, cultivar, processing).
  - **Keywords:** rice grain inorganic arsenic flooding AWD cultivar rinsing parboiling.
  - **Needs:** Finding 6 states the regulatory limits but not the conditions that drive
    the level, which the downstream model needs as a quality effect of water regime.
    No single document identified yet.
- [ ] **`rice--parboil-yields`** (Open): mass yield and time limit for each parboiling,
  hulling and polishing step, and typical milling yields across variety groups.
  - **Keywords:** parboiling mass balance; rice milling recovery by variety; brown rice
    to white rice yield 90% 70%.
  - **Needs:** the Uses chain has one single-cultivar partition and no per-step yield
    or deadline for parboiling.

### wheat_club (2026-11-28)

First research of `wheat-club.md` (*Triticum compactum*), the hexaploid club
wheat, deferring shared *Triticum* biology to `wheat.md`. Strong on the C-gene
genetics and the soft-white/Western White market; thin on absolute yield/
composition and the free-threshing confirmation.

- [ ] **`wheat_club--yield-composition`** (Online): an absolute club yield (t/ha)
  and a clean per-100 g composition / protein range.
  - **Where:** WSU Cereal Variety Testing (varietytesting.wsu.edu) reports
    club-variety yields from PNW trials; USDA FoodData Central and soft-white
    cereal-chemistry literature are the likely source for a per-100 g
    composition and protein range (club is a soft white class, so a
    club-specific figure may not be reported separately).
  - **Needed for:** the Yield and Composition bullets (Findings 1-2) [1][2].
- [ ] **`wheat_club--acreage`** (Online): current club acreage and its share within
  PNW soft white production.
  - **Where:** USDA NASS (Small Grains Annual Summary / Quick Stats) and the
    Washington Grain Commission report soft white and club acreage.
  - **Needed for:** Finding 3 [2].
- [ ] **`wheat_club--free-threshing`** (Open): a direct confirmation of club's
  free-threshing habit and how the 2D free-threshing/compactness loci relate.
  - **Keywords:** Triticum compactum free-threshing; tenacious glume Tg 2D;
    Q gene hexaploid; club wheat compactness C locus; naked vs hulled wheat.
  - **Needs:** Finding 1 currently infers that club wheat threshes free
    (unlike hulled einkorn, emmer and spelt) rather than stating it from a
    source, and the link between the 2D free-threshing/compactness loci and
    the C-gene compact habit is asserted without a direct citation. No single
    authoritative document or obvious host site has been identified; a
    contributor should locate a wheat-domestication or Triticum-genetics
    review that states both plainly, then retag this Online or Library with
    its `Where:`.

### wheat_khorasan (2026-11-28)

First research of `wheat-khorasan.md` (*Triticum turanicum*), the tetraploid
khorasan wheat / KAMUT, deferring shared *Triticum* biology to `wheat.md`. Strong
on the trademark regime and taxonomy; thin on absolute yield/composition and
independent nutrition data. Opened schema Entry 73 (trademark-defined crop).

- [ ] **`wheat_khorasan--yield-composition`** (Online): an absolute khorasan yield
  (t/ha) and a clean per-100 g composition beyond the 12-18% protein spec.
  - **Where:** USDA FoodData Central (khorasan / KAMUT wheat) for the per-100 g
    composition; Kamut International and published organic khorasan-agronomy
    trials for a representative yield.
  - **Needed for:** the Yield and Composition bullets (Findings 1-3) [1][2][3].
- [ ] **`wheat_khorasan--independent-nutrition`** (Open): non-company-funded
  clinical/nutrition studies, the gap the 2017 review called urgent.
  - **Keywords:** khorasan KAMUT clinical trial; non-industry-funded; inflammation
    metabolic markers; PubMed / Europe PMC.
  - **Needs:** Finding 3 leans on company-linked nutrition claims; a contributor
    should search the biomedical databases for independent trials of khorasan on
    inflammatory or metabolic markers and report what does or does not exist. No
    specific paper is identified, so this is a search, not a named document [3].
- [ ] **`wheat_khorasan--trademark-status`** (Online): the current KAMUT trademark/
  licensing status (registration reportedly lapsed) and up-to-date grower/area.
  - **Where:** the USPTO (tmsearch.uspto.gov) and EUIPO (euipo.europa.eu)
    trademark registers for the "KAMUT" mark; Kamut International for licensing
    terms and current grower numbers / area.
  - **Needed for:** Finding 2 and schema Entry 73 [1][2].

### wheat_spelt (2026-11-28)

First research of `wheat-spelt.md` (*Triticum spelta*), the hexaploid hulled
spelt, deferring shared *Triticum* biology to `wheat.md`. Strong on genome/origin,
Grünkern and baking quality; thin on absolute yield/composition and the Grünkern
protected-origin status.

- [ ] **`wheat_spelt--yield-composition`** (Online): an absolute spelt yield (t/ha)
  and a clean per-100 g composition.
  - **Where:** USDA FoodData Central (spelt) for the per-100 g composition;
    German, Austrian and Swiss spelt (Dinkel) variety-trial reports for a
    representative yield.
  - **Needed for:** the Yield and Composition bullets (Finding 4) [2][3].
- [ ] **`wheat_spelt--grunkern-pdo`** (Online): whether Grünkern carries a PGI/PDO
  (e.g. "Fränkischer Grünkern") — if so it is a schema Entry 66 case.
  - **Where:** the EU geographical-indications register (eAmbrosia / GIview on
    ec.europa.eu), searched for "Grünkern" and "Fränkischer Grünkern".
  - **Needed for:** the Grünkern product note (Finding 3) [2].
- [ ] **`wheat_spelt--origin`** (Open): the European-vs-Asian spelt origin
  question (independent secondary hybridisation vs shared bread-wheat ancestry).
  - **Keywords:** Triticum spelta origin; European vs Asian spelt; secondary
    hybridisation hexaploid; free-threshing introgression; spelt phylogeny.
  - **Needs:** Finding 2 states the origin debate without resolving it; a
    contributor should find a spelt-phylogeny / wheat-evolution source that
    weighs the independent-hybridisation and shared-ancestry models. No single
    document is identified, so it is a literature search, not a named work [1].

### wheat_emmer (2026-11-28)

First research of `wheat-emmer.md` (*Triticum dicoccum*), the tetraploid hulled
emmer, deferring shared *Triticum* biology to `wheat.md`. Strong on ancestry,
history and the Garfagnana/Ethiopia niches; thin on quantitative yield/composition
and non-European cultivation.

- [ ] **`wheat_emmer--ethiopia-india`** (Online): emmer cultivation and share in
  Ethiopia (warka/dulse) and India, with production figures.
  - **Where:** the Ethiopian Statistics Service agricultural sample survey and
    FAO country data for the Ethiopian share; ICAR and Indian state-agriculture
    sources for khapli (emmer) in India.
  - **Needed for:** firming the ~7%-of-Ethiopian-wheat figure and the unsourced
    Indian cultivation (Finding 4) [2].
- [ ] **`wheat_emmer--composition-yield`** (Online): a clean emmer per-100 g
  composition and a representative yield figure.
  - **Where:** USDA FoodData Central (emmer / farro) for the per-100 g
    composition; Italian farro (Garfagnana IGP, Monteleone di Spoleto IGP) and
    Ethiopian emmer trials for a representative yield.
  - **Needed for:** the Composition and Yield bullets (Finding 4) [2][3].

### wheat_einkorn (2026-11-28)

First research of `wheat-einkorn.md` (*Triticum monococcum*), the diploid hulled
einkorn, as a focused species doc deferring shared *Triticum* biology to
`wheat.md`. Strong on genome, gluten and the heritage/marginal-land niche; thin on
quantitative yield and dehulling.

- [ ] **`wheat_einkorn--yield`** (Open): an absolute einkorn yield figure (t/ha)
  on marginal vs good land, beyond the "~30-60% below common wheat" relative.
  - **Keywords:** Triticum monococcum einkorn grain yield t/ha; marginal land;
    organic heritage grain trial; hulled wheat yield.
  - **Needs:** Finding 4 gives only a relative yield; a contributor should find an
    einkorn field trial or heritage-grain agronomy report with absolute t/ha on
    both poor and good land. No specific trial is identified [2][3].
- [ ] **`wheat_einkorn--dehulling`** (Open): dehulling yield fractions and
  labour for hulled wheats (shared with emmer/spelt).
  - **Keywords:** einkorn emmer spelt dehulling; hulling yield fraction; spelt
    de-huller kernel recovery; hulled wheat processing labour.
  - **Needs:** the Labor/Uses dehulling detail (Finding 2) wants the share of
    grain recovered after de-hulling and the effort involved; this applies to
    emmer and spelt too. No specific source is identified, so it is a search [1].
- [ ] **`wheat_einkorn--gluten-clinical`** (Open): clinical studies on whether
  einkorn's lower immunostimulatory-peptide content has any safety significance.
  - **Keywords:** einkorn Triticum monococcum coeliac; immunostimulatory gliadin
    33-mer peptide; in vitro toxicity; not safe for coeliac; PubMed.
  - **Needs:** the coeliac honesty note (Finding 3) needs to know whether any
    clinical (not just in-vitro) evidence bears on einkorn safety for coeliacs;
    a contributor should search the biomedical databases. No specific paper is
    identified [2].

### wheat_durum_spring (2026-11-28)

First research of `wheat-durum-spring.md`, the spring-habit durum sub-row,
deferring species biology to `wheat-durum.md`. Covers the spring/winter habit
distinction and Desert Durum; thin on regional sowing calendars and any
spring-vs-winter quality difference.

- [ ] **`wheat_durum_spring--sowing-calendars`** (Online): Canadian-Prairie /
  North-Dakota / Kazakh spring-durum sowing and harvest windows.
  - **Where:** NDSU Extension and Saskatchewan / Alberta provincial crop guides
    for the North American windows, and the FAO crop calendar, searched for
    spring durum.
  - **Needed for:** the Harvest-pattern bullet, where only "spring-planted" and
    the Desert Durum calendar were sourced (Finding 1) [1].
- [ ] **`wheat_durum_spring--habit-quality`** (Open): whether spring vs winter/
  facultative durum differ in grain/pasta quality beyond timing.
  - **Keywords:** spring vs winter durum quality; facultative durum semolina
    protein; growth habit grain quality; Triticum durum vernalization quality.
  - **Needs:** the open question in Finding 1 is whether habit itself (not just
    harvest timing) changes grain or pasta quality; a contributor should find a
    study comparing spring, winter and facultative durum on quality. No specific
    document is identified [1].

### wheat_durum (2026-11-28)

First research of `wheat-durum.md` (*Triticum durum*), the tetraploid pasta wheat,
as a focused species doc deferring shared *Triticum* biology to `wheat.md`. Strong
on pasta quality, geography and the cadmium hazard; thin on durum-specific
composition/yield and the salinity contrast.

- [ ] **`wheat_durum--salinity-vs-bread`** (Open): a comparison of durum vs
  bread-wheat salt tolerance (the D-genome Na-exclusion difference).
  - **Keywords:** durum vs bread wheat salinity; Na+ exclusion Kna1 D-genome;
    Nax1 Nax2 Triticum durum; sodium tolerance tetraploid hexaploid.
  - **Needs:** the Soil bullet expects durum to be more salt-sensitive than bread
    wheat because it lacks the D-genome Kna1 Na-exclusion locus, but this was not
    sourced; a contributor should find a durum-vs-bread-wheat salinity comparison.
    No specific document is identified [4].
- [ ] **`wheat_durum--composition-yield`** (Online): a clean durum-specific
  per-100 g composition and a representative per-ha yield figure.
  - **Where:** USDA FoodData Central (durum wheat) for the per-100 g composition;
    Statistics Canada and Italian / EU durum statistics for a representative
    yield.
  - **Needed for:** the Composition and Yield bullets (Findings 2-3) [1][2].
- [ ] **`wheat_durum--pigment-gluten`** (Open): the γ-gliadin/LMW-glutenin and
  carotenoid-retention pasta-quality literature in full.
  - **Keywords:** durum LMW-glutenin γ-gliadin pasta quality; gluten strength
    cooking quality; carotenoid lutein retention semolina; Glu-B3.
  - **Needs:** Finding 2 leaves the gluten-marker / cooking-quality link debated;
    a contributor should gather the durum pasta-quality literature on the
    LMW-glutenin/γ-gliadin markers and carotenoid retention. This is a literature
    review, with no single document identified [2].

### wheat_bread (2026-11-28)

First research of `wheat-bread.md` (*Triticum aestivum*), the hexaploid common
wheat, as a focused species doc deferring shared *Triticum* biology to `wheat.md`.
Strong on the D-genome/bread-making quality and the market classes; thin on
quantitative utilisation shares.

- [ ] **`wheat_bread--class-utilisation`** (Online): USDA/ERS wheat utilisation
  data by class and end use (bread vs pastry vs export shares).
  - **Where:** USDA ERS Wheat Data (Wheat Yearbook / Wheat Outlook) and
    USDA-NASS for utilisation by class and end use.
  - **Needed for:** turning the qualitative class uses into shares (Finding 2)
    [3].
- [ ] **`wheat_bread--glu-d1-baking`** (Open): a controlled hexaploid-vs-durum
  baking study with *Glu-D1* subunits held constant.
  - **Keywords:** Glu-D1 subunit baking quality; D-genome HMW glutenin loaf
    volume; hexaploid vs durum bread; near-isogenic Glu-D1.
  - **Needs:** Finding 1's D-genome bread-quality claim rests on conflicting
    introgression / near-isogenic abstracts; a contributor should find a
    controlled baking study isolating *Glu-D1*. No specific study is identified,
    so it is a targeted search [2].

### wheat (2026-11-28)

First research of `wheat.md` (*Triticum* spp., the genus-level umbrella row) after
re-researching the OUT-OF-DATE cereal row against the current template. Strong on
biology (vernalization, ploidy, pollination), hazards and the yield spread; thin
on a few quantitative fractions and two quarantine diseases.

- [ ] **`wheat--faostat-2023`** (Online): the FAOSTAT Crops and Livestock
  Products table for wheat, 2023 (world area, production, derived yield).
  - **Where:** FAOSTAT (fao.org/faostat) → Crops and Livestock Products →
    wheat, year 2023.
  - **Needed for:** firming the world area/yield figures, read this pass only
    from secondary summaries (Finding 6) [1].
- [ ] **`wheat--karnal-bunt-blast`** (Online): quarantine status and spread of
  **Karnal bunt** (*Tilletia indica*) and **wheat blast** (*Magnaporthe oryzae*
  Triticum pathotype).
  - **Where:** the EPPO Global Database (gd.eppo.int) and CABI datasheets for
    *Tilletia indica* and *Magnaporthe oryzae* (Triticum pathotype).
  - **Needed for:** the Invasiveness/biosecurity bullet, where both were
    identified but not sourced (Finding 7) [6].
- [ ] **`wheat--hybrid-seed`** (Open): hybrid-wheat seed-production methods
  (cytoplasmic male sterility, chemical hybridising agents).
  - **Keywords:** hybrid wheat seed production; cytoplasmic male sterility
    *Triticum timopheevii*; chemical hybridising agent; why hybrid wheat lags.
  - **Needs:** the Pollination/Propagation note (Finding 5) explains why hybrid
    wheat lags other hybrid crops; a contributor should find a hybrid-wheat
    breeding review covering CMS and chemical hybridising agents. No specific
    document is identified [8].
- [ ] **`wheat--durum-composition`** (Online): a clean per-100 g durum-wheat
  composition breakdown.
  - **Where:** USDA FoodData Central (durum wheat).
  - **Needed for:** the Composition bullet, which lacks a durum-specific set
    (Finding 4) [3].

### mandarin (2026-11-20)

- [ ] **`mandarin--ufifas-mandarin-guide`** (Online): any UF/IFAS EDIS publication
  on growing tangerines and mandarins (home or commercial).
  - **Where:** search EDIS for "tangerine" or "mandarin". The EDIS site
    blocks scripted search.
  - **Needed for:** years to first bearing, spacing, soil pH, yield per
    tree.
  - **Search result (2026-11-20):** no general guide was found. The
    "Tangerine, Mandarin and Tangelo Varieties" topic page
    (ask.ifas.ufl.edu → topics) lists per-cultivar fact sheets instead.
    The requests below replace this one; tick it if they cover the gaps.
- [ ] **`mandarin--ufifas-cross-pollination`** (Online): Cross-Pollination
  Planting Plans, UF/IFAS HS170 (https://edis.ifas.ufl.edu/publication/CH070,
  also on the topic page). Needed for which cultivars need
  pollinators and the row layouts (Finding 2).
- [ ] **`mandarin--ufifas-hs182`** (Online): Futch and Jackson, *Pollination of
  Citrus Hybrids*, UF/IFAS HS182 (cited in the Sunburst sheet).
  - **Where:** https://edis.ifas.ufl.edu/publication/CH082
  - **Needed for:** which hybrids need pollenizers, compatible pairs, and
    seediness effects (Finding 2).
- [ ] **`mandarin--ufifas-robinson`** (Online): Robinson Tangerine fact sheet.
  Needed for pollination, seed count and the 'Orlando' pollen effect.
- [ ] **`mandarin--ufifas-murcott`** (Online): HS174/CH078, Murcott (Honey
  Tangerine). Needed for excessive fruiting and alternate bearing.

### mango (2026-11-20)

- [ ] **`mango--ufifas-hs2`** (Online): Crane, Balerdi and Maguire, *Mango Growing
  in the Florida Home Landscape*, UF/IFAS EDIS HS2 (publication MG216).
  - **Where:** https://edis.ifas.ufl.edu/publication/MG216, or search
    Ask IFAS for "Mango Growing in the Florida Home Landscape". EDIS blocks
    scripts.
  - **Needed for:** cold-damage temperatures for young trees, mature
    trees and flowers; years to bearing; per-tree yield; spacing;
    fertilizer and irrigation; pollinators and fruit set per panicle.

- [ ] **`mango--cabi-datasheet`** (Online): CABI Compendium datasheet,
  *Mangifera indica* (mango): invasive species compendium.
  - **Where:** https://www.cabidigitallibrary.org/doi/10.1079/cabicompendium.32354
    (CABI returns 403 to scripts). The genus article also cites ISC
    datasheet 34505; save whichever is the *M. indica* datasheet.
  - **Needed for:** introduced and naturalized range, invasive listings,
    weediness and dispersal.

#### mango: Library requests (2026-11-22)

- [ ] **`mango--litz-2009`** (Library): Litz, R.E. (ed.), *The Mango:
  Botany, Production and Uses*, 2nd edn. CABI, Wallingford, 2009 (ISBN
  978-1-84593-489-7, to confirm). The standard monograph.
  - **Most wanted chapters:** ecophysiology (cold, waterlogging, salinity),
    the crop-production chapter (spacing, yields, labour, picking rate),
    malformation and other diseases, and postharvest.
  - **Needed for:** cold-damage temperatures; waterlogging and salinity
    thresholds; per-picker harvest rates; soil biology (mycorrhizae);
    whether malformation spreads in scionwood; the floral-induction
    model. Any chapter alone is useful.
- [ ] **`mango--kostermans-bompard-1993`** (Library): Kostermans, A.J.G.H.
  and Bompard, J.-M., *The Mangoes: Their Botany, Nomenclature,
  Horticulture and Utilization*. Academic Press (for IBPGR), London, 1993.
  - **Needed for:** the cultivated *Mangifera* relatives proposed as rows:
    kuini (*M. odorata*), bachang (*M. foetida*), binjai (*M. caesia*) and
    bambangan (*M. pajang*). Uses, toxicity of the sap, range and whether
    any is farmed rather than gathered.
- [ ] **`mango--kumar-1993`** (Library): Kumar, J., Singh, U.S. and
  Beniwal, S.P.S., "Mango malformation: one hundred years of research,"
  *Annual Review of Phytopathology* 31: 217-232 (1993).
  - **Needed for:** the cause of malformation, how it spreads (scionwood,
    mites, soil), yield losses and control.
- [ ] **`mango--schaffer-andersen-1994`** (Library): the mango chapter in
  Schaffer, B. and Andersen, P.C. (eds.), *Handbook of Environmental
  Physiology of Fruit Crops*, Vol. II: Sub-Tropical and Tropical Crops.
  CRC Press, Boca Raton, 1994.
  - **Needed for:** temperature limits for leaves, wood, flowers and fruit;
    flooding and salinity tolerance; light and water relations. A second
    source for the same gaps as Litz.
- [ ] **`mango--azevedo-2003`** (Library): Azevedo, P.V., Silva, B.B. and
  Silva, V.P.R., "Water requirements of irrigated mango orchards in
  northeast Brazil," *Agricultural Water Management* 58(3): 241-254
  (2003), doi:10.1016/S0378-3774(02)00083-5 (cited in the 'Kent' Kc
  paper).
  - **Needed for:** seasonal crop water use and Kc by phase from the same
    region, to check the 'Tommy Atkins' and 'Kent' figures already used.
- [ ] **`mango--hatton-1965`** (Library): Hatton, T.T. Jr., Reeder, W.F.
  and Campbell, C.W., *Ripening and Storage of Florida Mangos*. Marketing
  Research Report 725, USDA, Washington, 1965 (cited in USDA Handbook 66).
  - **Needed for:** cultivar-by-cultivar storage temperatures and chilling
    injury, to settle the 10 °C vs 13 °C threshold conflict.
- [ ] **`mango--mukherjee-1953`** (Library, may be on JSTOR): Mukherjee,
  S.K., "The mango: its botany, cultivation, uses and future
  improvement, especially as observed in India," *Economic Botany* 7(2):
  130-162 (1953).
  - **Needed for:** traditional uses and processing in India, landrace
    groups and the older yield figures.

### ackee (2026-11-22)

- [ ] **`ackee--ekue-2010`** (Online): Ekué, M.R.M., Sinsin, B.,
  Eyog-Matig, O. and Finkeldey, R., "Uses, traditional management,
  perception of variation and preferences in ackee (*Blighia sapida*
  K.D. Koenig) fruit traits in Benin: implications for domestication and
  conservation," *Journal of Ethnobiology and Ethnomedicine* 6: 12 (2010).
  - **Where:** https://ethnobiomed.biomedcentral.com/articles/10.1186/1746-4269-6-12
    (open access, but the PDF link returns a page instead of the file to
    scripts).
  - **Needed for:** West African uses (soap, food, shade, the "myth"
    value), management in farm systems, preferred fruit traits.
- [ ] **`ackee--cabi-datasheet`** (Online): CABI Compendium datasheet,
  *Blighia sapida* (akee).
  - **Where:** search cabidigitallibrary.org for "Blighia sapida
    datasheet" (CABI returns 403 to scripts).
  - **Needed for:** introduced and naturalized range, invasive listings,
    pests and diseases, plant-quarantine rules.
- [ ] **`ackee--bowen-forbes-2011`** (Library): Bowen-Forbes, C.S. and
  Minott, D.A., "Tracking hypoglycins A and B over different maturity
  stages: implications for detoxification of ackee (*Blighia sapida* K.D.
  Koenig) fruits," *J. Agric. Food Chem.* 59(8): 3869-3875 (2011),
  doi:10.1021/jf104623c.
  - **Needed for:** 'Butter' vs 'Cheese' toxin levels, the season effect,
    and whether the 271 mg/kg ripe-aril figure is dry or fresh weight.
- [ ] **`ackee--kean-1975`** (Library): Kean, E.A. (ed.), *Hypoglycin*
  (Academic Press, New York, 1975).
  - **Needed for:** toxin levels by fruit part and stage, the history of
    vomiting sickness, dose data.
- [ ] **`ackee--goldson-barnaby-2016`** (Library): Goldson-Barnaby, A. and
  Bailey, D., "Ackee (*Blighia sapida* K.D. Koenig): a review of its
  economic importance, bioactive components, associated health benefits
  and commercial applications," *International Journal of Fruit Science*
  16(4) (2016).
  - **Needed for:** production and export figures, processing steps and
    yields, product range.
- [ ] **`ackee--sinmisola-2019`** (Library): Sinmisola, A., Oluwasesan,
  B.M. and Chukwuemeka, A.P., "*Blighia sapida* K.D. Koenig: a review on
  its phytochemistry, pharmacological and nutritional properties,"
  *J. Ethnopharmacol.* 235: 446-459 (2019), doi:10.1016/j.jep.2019.01.017.
  - **Needed for:** composition, the cultivar count (up to 48), years to
    bearing from cuttings, ethnomedical uses.

### bachang (2026-11-22)

- [ ] **`bachang--iucn-2021`** (Online): Ganesan, S.K., "*Mangifera
  foetida*," *IUCN Red List of Threatened Species* 2021:
  e.T31392A67735676, doi:10.2305/IUCN.UK.2021-3.RLTS.T31392A67735676.en.
  - **Where:** iucnredlist.org (the page needs JavaScript and returns no
    content to scripts).
  - **Needed for:** population trend, threats (felling, forest loss) and
    the range by country.
- [ ] **`bachang--fshs-2016`** (Online): "Finding a suitable interstock
  for three *Mangifera* species from tropical Asia," *Proceedings of the
  Florida State Horticultural Society* 129 (2016).
  - **Where:** https://journals.flvc.org/fshs/article/view/106017 (the
    PDF host denies automated access).
  - **Needed for:** the graft success rate on the *M. lalijiwa*
    interstock, and cold or soil notes from South Florida.
- [ ] **`bachang--campbell-2004`** (Library): Campbell, R.J., "Graft
  compatibility between *Mangifera* species and *Mangifera indica* L.
  'Turpentine' rootstocks and their subsequent horticultural traits,"
  *Acta Horticulturae* 645 (2004), doi:10.17660/ActaHortic.2004.645.35.
  - **Needed for:** the graft-failure details and any horticultural
    traits recorded in Florida.
- [ ] **`bachang--lim-2012`** (Library): Lim, T.K., "*Mangifera
  foetida*," in *Edible Medicinal and Non-Medicinal Plants*, Vol. 1:
  Fruits, pp. 82-86 (Springer, Dordrecht, 2012).
  - **Needed for:** composition, the irritant's chemistry, medicinal uses,
    and any yield or postharvest data.
- [ ] **`bachang--wong-ong-1993`** (Library): Wong, K.C. and Ong, C.H.,
  "Volatile components of the fruits of bachang (*Mangifera foetida*
  Lour.) and kuini (*Mangifera odorata* Griff.)," *Flavour and Fragrance
  Journal* 8(3): 147-151 (1993).
  - **Needed for:** the compounds behind the turpentine smell.
- [ ] **`bachang--tyug-2010`** (Library): Tyug, T.S., Johar, M.H. and
  Ismail, A., "Antioxidant properties of fresh, powder, and fiber products
  of mango (*Mangifera foetida*) fruit," *International Journal of Food
  Properties* 13(4): 682-691 (2010), doi:10.1080/10942910902741834.
  - **Needed for:** the 56% edible share (seen only in a snippet) and the
    processing of powder and fibre products.
- [ ] **`bachang--davison-1995`** (Library): Davison, J. (ed.), *Fruit of
  Indonesia* (PT Mekar Unggul Sari, Jakarta, 1995), p. 47, ISBN
  981-3018-11-9.
  - **Needed for:** years to bearing, fruit weight and uses (the
    encyclopedia's source).
- [ ] **`bachang--amron-2010`** (Library): Amron, A., Awang, K., Mat Lin,
  R., Idris, S., Hasran, M. and Milan, A.R., "Distribution and diversity
  of *Mangifera* species on farm in Malaysia," *Journal of Tropical
  Agriculture and Food Science* (Malaysia), pp. 89-95 (2010).
  - **Needed for:** tree counts by state and how the trees are kept.
- The genus monograph (Kostermans and Bompard 1993) is already requested
  under mango as `mango--kostermans-bompard-1993`; it serves bachang too.

### bambangan (2026-11-22)

- [ ] **`bambangan--iucn-1998`** (Online): World Conservation Monitoring
  Centre, "*Mangifera pajang*," *IUCN Red List of Threatened Species*
  1998: e.T31394A9625586, doi:10.2305/IUCN.UK.1998.RLTS.T31394A9625586.en.
  - **Where:** iucnredlist.org (the page needs JavaScript).
  - **Needed for:** the basis of the Vulnerable listing and any threats
    named.
- [ ] **`bambangan--ums-proximate-2016`** (Online): Mohd Hafizuddin
  Shaiful Amran, "Analisis proksimat *Mangifera pajang* (buah bambangan)"
  (Universiti Malaysia Sabah, 9 June 2016; in Malay).
  - **Where:** cited by the Wikipedia article "Mangifera pajang"; search
    the UMS site.
  - **Needed for:** fresh-pulp water, energy, protein, fat and sugars.
- [ ] **`bambangan--jahurul-2019`** (Library): Jahurul, M.H.A., Zaidul,
  I.S.M., Beh, L., Sharifudin, M.S., Siddiquee, S., Hasmadi, M., Sahena,
  F., Mansoor, A.H., Lee, J.S. and Jinap, S., "Valuable components of
  bambangan fruit (*Mangifera pajang*) and its co-products: a review,"
  *Food Research International* 115: 105-115 (2019),
  doi:10.1016/j.foodres.2018.08.017.
  - **Needed for:** proximate composition, production and trade figures,
    seed and kernel shares, and the kernel-fat yield basis.
- [ ] **`bambangan--regis-baptist-2012`** (Library): Regis, P. and
  Baptist, J.J., *Food Heritage of Sabah: A Cultural Perspective*
  (Department of National Heritage, Malaysia, 2012), ISBN
  978-983-3862-19-1.
  - **Needed for:** the traditional pickle method and salt ratio, and any
    ritual or festival use.
- [ ] **`bambangan--ibrahim-2013`** (Library): Ibrahim, M., Ismail, A.,
  Al-Sheraji, S.H., Azlan, A. and Hamid, A.A., "Effects of *Mangifera
  pajang* Kostermans juice on plasma antioxidant status and liver and
  kidney function in normocholesterolemic subjects," *Journal of
  Functional Foods* 5(4): 1900-1908 (2013), doi:10.1016/j.jff.2013.09.011.
  - **Needed for:** the juice processing and dose, and any safety
    findings.
- [ ] **`bambangan--prosea-2-1991`** (Library): Verheij, E.W.M. and
  Coronel, R.E. (eds.), *Plant Resources of South-East Asia* No. 2:
  Edible Fruits and Nuts (Pudoc, Wageningen, 1991), the *Mangifera*
  entries by J.M. Bompard.
  - **Needed for:** whether the printed bambangan entry really shares
    bachang's agronomy paragraph (spacing, budding, pests, West Java
    harvest), as the Pl@ntUse copy does.
- The Fairchild graft paper (`bachang--campbell-2004`) and the genus
  monograph (`mango--kostermans-bompard-1993`) serve bambangan too.

### bilberry (2026-11-22)

- [ ] **`bilberry--finland-seasonal-act-2025`** (Online): Finnish Government
  and Ministry for Foreign Affairs notices on wild-berry pickers under the
  Seasonal Workers Act (2025), including "2,600 seasonal work visas
  granted to foreign wild-berry pickers".
  - **Where:** valtioneuvosto.fi and um.fi (the pages return no content to
    scripts).
  - **Needed for:** the permit rules, pay terms and visa numbers.
- [ ] **`bilberry--abo-caesium-2023`** (Online): the 2023 Åbo Akademi study
  of caesium-137 in bilberries picked in 2019, *Journal of Food
  Composition and Analysis* (article S0889157523004970).
  - **Where:** research.abo.fi (the PDF link returns a page to scripts).
  - **Needed for:** current activity levels and the dose estimate.
- [ ] **`bilberry--nestby-2014`** (Online): Nestby, R. and colleagues,
  planted *V. myrtillus* on agricultural land in mid-Norway, *Journal of
  Berry Research* 4(3) (2014), and the NIBIO forest-field trial report
  (NIBIO Brage handle 11250/2499538).
  - **Needed for:** semi-cultivation yields, fertilizer and pruning
    effects, and years to bearing.
- [ ] **`bilberry--herbalgram-2012`** (Online): Foster, S. and Blumenthal,
  M., "The adulteration of commercial bilberry extracts," *HerbalGram* 96
  (2012).
  - **Where:** herbalgram.org (returns a stub page to scripts).
  - **Needed for:** the full adulterant list and test methods.
- [ ] **`bilberry--kardell-eriksson-1995`** (Library): Kardell, L. and
  Eriksson, L., the Swedish 15-year bilberry and lingonberry yield and
  fertilization study (1990 and 1995 reports).
  - **Needed for:** year-by-year yields, the frost link, fertilizer
    response.
- [ ] **`bilberry--turtiainen-2011`** (Library): Turtiainen, M. and
  colleagues (2011), Finnish bilberry and lingonberry yields in poor and
  abundant years and the share picked.
  - **Needed for:** the 92-312 million kg range and the 5-6% share picked.
- [ ] **`bilberry--small-catling-1999`** (Library): Small, E. and Catling,
  P.M., *Canadian Medicinal Crops* (NRC Research Press, Ottawa, 1999),
  the bilberry chapter.
  - **Needed for:** the North American range and the medicinal trade.

### binjai (2026-11-22)

- [ ] **`binjai--iucn-2021`** (Online): Ganesan, S.K., "*Mangifera
  caesia*," *The IUCN Red List of Threatened Species* (2021).
  - **Where:** iucnredlist.org (needs JavaScript).
  - **Needed for:** the current status, native range and threats.
- [ ] **`binjai--cacah-ambuyat-2020`** (Online): Rokiah Mahmud, "Dipping
  into the world of 'cacah ambuyat'," *Borneo Bulletin* (5 June 2020).
  - **Where:** borneobulletin.com.bn (returns no content to scripts).
  - **Needed for:** how the binjai *cacah* is made.
- [ ] **`binjai--maid-2017`** (Online): Maid, M. and colleagues (2017),
  the Dusun medicinal plant survey cited by Tanbuda and colleagues
  (2025).
  - **Needed for:** what the medicinal use of binjai is.
- [ ] **`binjai--kostermans-bompard-1993`** (Library): Kostermans,
  A.J.G.H. and Bompard, J.M., *The Mangoes: Their Botany, Nomenclature,
  Horticulture and Utilization* (Academic Press, London, 1993),
  pp. 149-151.
  - **Needed for:** fruit weight, yield, years to bearing, flood
    tolerance and the native-range question.
- [ ] **`binjai--lim-2012`** (Library): Lim, T.K., "*Mangifera caesia*,"
  in *Edible Medicinal and Non-Medicinal Plants*, Vol. 1: Fruits
  (Springer, Dordrecht, 2012).
  - **Needed for:** composition, the irritant's chemistry, medicinal uses.
- The printed PROSEA entry is already requested as
  `bambangan--prosea-2-1991`.

### clementine (2026-11-22)

- [ ] **`clementine--montalt-2021`** (Online): Montalt, R. and colleagues,
  "Parthenocarpy and self-incompatibility in
  mandarins," *Agronomy* 11(10): 2023 (2021).
  - **Where:** mdpi.com (returns a stub page to scripts).
  - **Needed for:** set and seed counts across clementine cultivars.
- [ ] **`clementine--corse-igp`** (Online): the "Clémentine de Corse" IGP
  specification (INAO, IG/19/01).
  - **Where:** inao.gouv.fr (the extranet PDF did not download).
  - **Needed for:** the exact colour, size, juice, leaf and
    no-degreening rules.
- [ ] **`clementine--morocco-stats`** (Online): Moroccan clementine area,
  production and exports by season (Ministry of Agriculture, Office des
  Changes, or the USDA GAIN Morocco Citrus Annual).
  - **Needed for:** replacing snippet figures that mix clementines with
    other mandarins.
- [ ] **`clementine--spain-area`** (Online): MAPA *Anuario de
  Estadística* or the *Encuesta sobre superficies y rendimientos*,
  clementine area and yield.
  - **Needed for:** yield per hectare.
- [ ] **`clementine--agusti-fruit-set`** (Library): Agustí, M. and
  colleagues on girdling and gibberellic acid for clementine fruit set
  (for example, *Citricultura*, Mundi-Prensa).
  - **Needed for:** practice timings and responses.
- [ ] **`clementine--samaan-1982`** (Library): Samaan, L.G., "Studies on
  the origin of Clementine tangerine," *Euphytica* 31: 167-173 (1982).
  - **Needed for:** the origin debate.

### kasturi (2026-11-22)

- [ ] **`kasturi--iucn-2016`** (Online): Rhodes, L. and Maxted, N.,
  "*Mangifera casturi*," *The IUCN Red List of Threatened Species*
  (2016), doi:10.2305/IUCN.UK.2016-3.RLTS.T32059A61526819.en.
  - **Where:** iucnredlist.org (needs JavaScript).
  - **Needed for:** the assessment's range, threats and population notes.
- [ ] **`kasturi--ayala-silva-2013`** (Online): Ayala-Silva, T., Gubbuk,
  H. and Urbina, C., "Physico-chemical evaluation of 'Casturi' mango,"
  *Proc. Fla. State Hort. Soc.* 126 (2013), full text.
  - **Where:** journals.flvc.org (the PDF link returns a viewer page to
    scripts).
  - **Needed for:** flowering, tree data and the full descriptor set.
- [ ] **`kasturi--pertanian-repository`** (Online): the Ministry of
  Agriculture document on kasturi at repository.pertanian.go.id
  (bitstream 148f1d74-…; the download failed).
  - **Needed for:** confirming the Rp 7,500/kg price and its year, and
    the farmers' reasons for not planting.
- [ ] **`kasturi--gunawan-2024`** (Online): Gunawan and colleagues,
  ethnobotany and conservation of kasturi by the Banjar people,
  *Biodiversitas* (2024).
  - **Needed for:** local uses, harvest practice, any ritual use.
- [ ] **`kasturi--barbosa-gamez-2017`** (Library): Barbosa Gámez, I. and
  colleagues, "Changes in the nutritional quality of five *Mangifera*
  species harvested at two maturity stages," *J. Sci. Food Agric.*
  (2017).
  - **Needed for:** composition values per 100 g.
- [ ] **`kasturi--ledesma-2025`** (Library): Ledesma, N. and Arisandi,
  N., *Acta Horticulturae* 1415: XIII International Mango Symposium
  (2025), doi:10.17660/ActaHortic.2025.1415.22.
  - **Needed for:** accessions in the US and South Kalimantan, bearing
    and propagation.
- Kostermans and Bompard (1993) is already requested as
  `binjai--kostermans-bompard-1993`; its *M. casturi* entry is needed
  too (bearing, embryony, sap).

### kuini (2026-11-23)

- [ ] **`kuini--production-stats`** (Online): kuini area and production
  for any country (Malaysia DOA *Statistik Tanaman Buah*, Indonesia BPS
  *Statistik Hortikultura* "kweni" line, Philippine PSA "huani").
  - **Needed for:** scale, yield per hectare and price.
- [ ] **`kuini--bondad-1982`** (Library): Bondad, N., "Mango and its
  relatives in the Philippines," *Philippine Geographical Journal*
  26(2): 88-100 (1982).
  - **Needed for:** huani and sangay in the Philippines: season, yield,
    uses.
- [ ] **`kuini--ochse-1931`** (Library): Ochse, J.J. and Bakhuizen van den
  Brink, R.C., *Vruchten en vruchtenteelt in Nederlandsch-Indië* (Kolff,
  Batavia, 1931), pp. 15-17.
  - **Needed for:** the Javanese forms, kernel flour preparation, and
    years to bearing.
- Kostermans and Bompard (1993) is already requested as
  `binjai--kostermans-bompard-1993`; its *M. odorata* entry is needed
  too.

### mamoncillo (2026-11-23)

- [ ] **`mamoncillo--bystrom-2009`** (Online): "Phenolics, sugars,
  antimicrobial and free-radical-scavenging activities of *Melicoccus
  bijugatus* Jacq. fruits from the Dominican Republic and Florida"
  (2009), PMID 19444610.
  - **Needed for:** pulp sugars and composition, and its author list.
- [ ] **`mamoncillo--pulp-hga`** (Online): any measurement of hypoglycin
  A in mamoncillo pulp, and in roasted or cooked seeds.
  - **Needed for:** the Hazards section (pulp safety, roasted-seed use).
- [ ] **`mamoncillo--yield`** (Online): yield per tree and years to first
  bearing in Puerto Rico, Florida or Colombia (for example, UF/IFAS or
  the Puerto Rico Agricultural Experiment Station).
  - **Needed for:** Yield and first bearing, both Not sourced.
- [ ] **`mamoncillo--acevedo-monograph`** (Library): Acevedo-Rodríguez,
  P., the monograph on *Talisia* and *Melicoccus* (Flora Neotropica).
  - **Needed for:** taxonomy, sexes and native range.

### mangosteen (2026-11-23)

- [ ] **`mangosteen--thai-flowering-stress`** (Online): the Prince of
  Songkla University studies of soil-moisture stress, irrigation and
  flowering in mangosteen (Sdoodee and colleagues), seen only as search
  snippets. Search hints: Songklanakarin Journal of Science and
  Technology; ISHS Acta Horticulturae articles 575_96 and 975_47
  (https://ishs.org/ishs-article/575_96/, https://ishs.org/ishs-article/975_47/).
  - **Needed for:** Finding 3 (dry-spell length, any overshoot penalty)
    and Finding 4 (the -70 kPa preharvest deficit, gamboge incidence).
- [ ] **`mangosteen--pankasemsuk-1996`** (Online): Pankasemsuk, T.,
  Garner, J.O. Jr., Matta, F.B. and Silver, J.L. (1996), "Translucent
  flesh disorder of mangosteen fruit (*Garcinia mangostana* L.),"
  *HortScience* 31:112-113.
  - **Needed for:** the translucent-flesh cause and its effect on sugars
    and acidity.
- [ ] **`mangosteen--osman-milan-2006`** (Library): Osman, M. bin and
  Milan, A.R. (2006), *Mangosteen: Garcinia mangostana L.* (Fruits for
  the Future 9), Southampton Centre for Underutilised Crops, ISBN
  0854328173.
  - **Needed for:** named types, costs, labour, yields and agronomy.
- [ ] **`mangosteen--yaacob-tindall-1995`** (Library): Yaacob, O. and
  Tindall, H.D. (1995), *Mangosteen Cultivation*, FAO Plant Production
  and Protection Paper 129, FAO, Rome.
  - **Needed for:** spacing, fertilizer, labour and flowering practice.
- [ ] **`mangosteen--richards-1990`** (Library): Richards, A.J. (1990),
  "Studies in *Garcinia*, dioecious tropical fruit trees: the origin of
  the mangosteen (*G. mangostana* L.)," *Botanical Journal of the
  Linnean Society* 103(4):301-308.
  - **Needed for:** the hybrid-origin theory and chromosome counts.
- [ ] **`mangosteen--wong-klemmer-2008`** (Library): Wong, L.P. and
  Klemmer, P.J. (2008), "Severe lactic acidosis associated with juice of
  the mangosteen fruit *Garcinia mangostana*," *American Journal of
  Kidney Diseases* 51(5):829-833, doi:10.1053/j.ajkd.2007.12.043.
  - **Needed for:** the dose and duration in the supplement case.

### marang (2026-11-23)

- [ ] **`marang--primack-1985`** (Library): Primack, R.B. (1985),
  "Comparative studies of fruits in wild and cultivated trees of
  chempedak (*Artocarpus integer*) and terap (*Artocarpus
  odoratissimus*) in Sarawak, East Malaysia, with additional information
  on the reproductive biology of the Moraceae in South-East Asia,"
  *Malayan Nature Journal* 39:1-39.
  - **Needed for:** wild versus cultivated fruit, flowering biology and
    pollination (Finding 4).
- [ ] **`marang--coronel-1986`** (Library): Coronel, R.E. (1986),
  *Promising Fruits of the Philippines*, 2nd ed., College of
  Agriculture, University of the Philippines Los Baños, pp. 500-502.
  - **Needed for:** Philippine agronomy, yield per tree and storage.
- [ ] **`marang--gacus-gomez-2026`** (Online): Gacus, R.B. and Gomez, N.U.
  (2026), "Profitability, efficiency, and productivity of marang
  (*Artocarpus odoratissimus*) in Southern Mindanao, Philippines,"
  *International Journal of Agricultural Technology* 22(1):131-144,
  doi:10.63369/ijat.2026.22.1.131-144
  (https://li04.tci-thaijo.org/index.php/IJAT/article/view/9676).
  - **Needed for:** current Mindanao production, yields, costs and
    seasons.
- [ ] **`marang--alvarado-2023`** (Library): Alvarado, M.C. (2023),
  "Marang fruit (*Artocarpus odoratissimus*) waste: a promising resource
  for food and diverse applications," *Food Bioengineering* 2:350-359.
  - **Needed for:** processing chains and byproducts.
- [ ] **`marang--horticulturae-2023-browning`** (Online): the 2023
  *Horticulturae* study of terap peel browning in storage (DOAJ record
  https://doaj.org/article/7044a1a0aed84db5ae90e01608eabcd9).
  - **Needed for:** storage temperature and shelf life (Finding 3).
- [ ] **`marang--gardner-2022`** (Library): Gardner, E.M. and colleagues
  (2022), *Current Biology* 32(11):R511-R512,
  doi:10.1016/j.cub.2022.04.062, full text.
  - **Needed for:** the traits separating *A. mutabilis* from marang.

### mata_kucing (2026-11-23)

- [ ] **`mata_kucing--wong-1988-isau`** (Online): Wong, K.C., Ibrahim
  Yusof, Pearce, K.G. and Alau Tayan, D. (1988), "ISAU - A potential
  tropical longan (Dihocarpus longan) of Sarawak," 3rd National Biology
  Symposium, 22-24 Nov. 1988, Subang Jaya, Selangor. UPM repository
  record 51601 (http://psasir.upm.edu.my/id/eprint/51601/); also a CORE
  copy (https://core.ac.uk/download/153827606.pdf). Both timed out or
  returned a challenge page.
  - **Needed for:** fruit and aril weights by accession, taste,
    propagation results (Finding 3).
- [ ] **`mata_kucing--doa-fruit-statistics`** (Online): Jabatan Pertanian
  Malaysia (Department of Agriculture), *Statistik Tanaman Buah-Buahan*
  (Fruit Crop Statistics), any recent year, with its mata kucing row.
  doa.gov.my timed out; a 2021 copy is on Scribd (document 696554090).
  - **Needed for:** planted area, harvested area and production by state
    (Finding 2, Yield).
- [ ] **`mata_kucing--unimas-2006-isau-cuttings`** (Online): UNIMAS thesis,
  "Vegetative propagation of Isau (Dimocarpus Longana var. Malesianus
  Leenh.) by cuttings" (2006), https://ir.unimas.my/id/eprint/18089/
  (timed out).
  - **Needed for:** rooting success and the planting-material constraint.
- [ ] **`mata_kucing--jitipari-2024-ihau`** (Online): a 2024 paper in
  *JITIPARI* (Universitas Slamet Riyadi) on Kalimantan local fruits
  including *ihau*,
  https://ejurnal.unisri.ac.id/index.php/jtpr/article/download/10314/5887
  (timed out; authors and title not yet recorded).
  - **Needed for:** proximate composition and vitamin C.
- [ ] **`mata_kucing--lim-2013`** (Library): Lim, T.K. (2013), *Edible
  Medicinal and Non-Medicinal Plants*, Vol. 6, *Fruits*, Springer,
  pp. 30-38 (var. *echinatus*, doi:10.1007/978-94-007-5628-1_5; var.
  *malesianus*, doi:10.1007/978-94-007-5628-1_6).
  - **Needed for:** composition, uses and agronomy for both varieties.
- [ ] **`mata_kucing--wong-2001`** (Library): Wong, K.C. (2001),
  "Variations of local longan in Malaysia," *Acta Horticulturae*
  558:103-106, doi:10.17660/ActaHortic.2001.558.12.
  - **Needed for:** the full fruit and vegetative data for the four groups.
- [ ] **`mata_kucing--wong-gan-1992`** (Library): Wong, K.C. and Gan, Y.Y.
  (1992), "The diversity of Dimocarpus longan ssp. malesianus var.
  malesianus in Sarawak," *Acta Horticulturae* 292:29-39.
  - **Needed for:** the Sarawak race survey.
- [ ] **`mata_kucing--leenhouts-1971`** (Library): Leenhouts, P.W. (1971),
  "A revision of Dimocarpus (Sapindaceae)," *Blumea* 19:113-131.
  - **Needed for:** variety definitions and ranges.
- [ ] **`mata_kucing--van-welzen-1988`** (Library): van Welzen, P.C., Lamb,
  A. and Wong, W.W.W. (1988), "Edible Sapindaceae in Sabah," *Nature
  Malaysiana* 13:10-25.
  - **Needed for:** var. *echinatus* and *kakus* in Sabah.

### medlar (2026-11-23)

- [ ] **`medlar--cristofori-2019`** (Library): Cristofori, V., Silvestri,
  C., Pica, A.L., Bertazza, G. and Bignami, C. (2019), "Evaluation of four
  medlar cultivars: agronomical, pomological and qualitative traits,"
  *European Journal of Horticultural Science* 84(6):350-358,
  doi:10.17660/eJHS.2019/84.6.4.
  - **Needed for:** measured yield per tree and per hectare on quince
    (Yield, Estimates).
- [ ] **`medlar--baird-thieret-1989`** (Library): Baird, J.R. and Thieret,
  J.W. (1989), "The medlar (*Mespilus germanica*, Rosaceae) from antiquity
  to obscurity," *Economic Botany* 43(3):328-372, doi:10.1007/BF02858732.
  - **Needed for:** history, cultivars, uses and any ritual use.
- [ ] **`medlar--glew-2003`** (Library): Glew, R.H., Ayaz, F.A., Sanz, C.,
  VanderJagt, D.J., Huang, H.-S., Chuang, L.-T. and Strnad, M. (2003),
  "Changes in sugars, organic acids and amino acids in medlar (*Mespilus
  germanica* L.) during fruit development and maturation," *Food
  Chemistry* 83(3):363-369.
  - **Needed for:** the sugar-during-bletting conflict (Finding 1).
- [ ] **`medlar--selcuk-erkan-2015`** (Library): Selcuk, N. and Erkan, M.
  (2015), medlar quality during long-term storage in the Palliflex
  controlled-atmosphere system, *Postharvest Biology and Technology*
  100:81-90.
  - **Needed for:** controlled-atmosphere storage life of hard fruit.
- [ ] **`medlar--tuik-series`** (Online): Turkish Statistical Institute,
  crop production statistics, medlar (*muşmula*) tree numbers, area and
  production by year and province (https://data.tuik.gov.tr or
  veriportali.tuik.gov.tr; not reached this pass).
  - **Needed for:** a yield per bearing tree and the trend after 2020
    (Finding 2).
- [ ] **`medlar--eu-2019-2072-consolidated`** (Online): the current
  consolidated text of Commission Implementing Regulation (EU) 2019/2072,
  Annexes III and IX, on EUR-Lex.
  - **Needed for:** confirming the current fire-blight protected zones
    and host-genus wording (Invasiveness / biosecurity).

### meyer_lemon (2026-11-23)

- [ ] **`meyer-lemon--curk-2016`** (Online): Curk et al. (2016), "Phylogenetic origin of limes and lemons revealed by cytoplasmic and nuclear markers," *Annals of Botany* 117(4) (PMC4817432). The PMC OAI service would not return it.
  - **Needed for:** the maternal parent and the first cytoplasm placement.
- [ ] **`meyer-lemon--citrus-nz-stats`** (Online): Citrus New Zealand industry statistics: Meyer area, production, export volume and value.
  - **Needed for:** a Meyer-only area, yield per hectare and the export figure (only all-lemon census area so far).
- [ ] **`meyer-lemon--freshplaza-date`** (Online): the publication date of the FreshPlaza Gisborne citrus report (the date was missing from the extracted page).
  - **Needed for:** dating the 24% Japan sales rise.
- [ ] **`meyer-lemon--postharvest`** (Online): a Meyer-specific storage temperature and storage-life study.
  - **Needed for:** the Storage line; the lemon regime is unsafe given chill sensitivity.
- [ ] **`meyer-lemon--juice-chemistry`** (Online): measured soluble solids, titratable acidity and juice yield for Meyer.
  - **Needed for:** Composition and the "sweeter lemon" claim.
- [ ] **`meyer-lemon--citrus-industry-1967`** (Library): *The Citrus Industry*, Vol. 1 (1967), the Meyer lemon description.
  - **Needed for:** reading the full text that UC Riverside quotes, including the ban and the historical plantings.
- [ ] **`meyer-lemon--te-ara-1966`** (Online): the 1966 New Zealand encyclopedia (Te Ara archive) citrus table.
  - **Needed for:** confirming the snippet-level 58 ha Meyer figure.

### mountain_papaya (2026-11-23)

- [ ] **`mountain-papaya--inia-status-bulletin`** (Online): the INIA (Chile) bulletin on the current status of papayo cultivation used in the 2026-10-03 doc (regional yields, year-4/5 peak, 7-8-year cycle); not re-found this pass.
  - **Needed for:** a sourced yield per hectare and the yield-by-age curve.
- [ ] **`mountain-papaya--nrc-1989`** (Online): National Research Council, *Lost Crops of the Incas* (1989), "Highland Papayas," pp. 252-261, via the free NAP PDF (the online reader serves page images only).
  - **Needed for:** Andean (non-Chilean) cultivation, frost tolerance and yield.
- [ ] **`mountain-papaya--moya-leon-2004`** (Online): Moya-León et al. (2004), *Postharvest Biology and Technology* 34(2): 211-218, full text.
  - **Needed for:** storage temperature and storage life.
- [ ] **`mountain-papaya--mendez-2025`** (Online): Méndez et al. (2025), *Horticulturae* 11: 1165, full text (MDPI blocked automated access).
  - **Needed for:** postharvest temperatures, packaging and 1-MCP practice.
- [ ] **`mountain-papaya--fia-pyt-2014-0033`** (Online): the FIA final report for project PYT-2014-0033.
  - **Needed for:** the replant-barrier cause, the viruses present, planting density and selection yields.
- [ ] **`mountain-papaya--ciren-odepa-area`** (Online): CIREN/ODEPA fruit cadastre series for papayo by region.
  - **Needed for:** reconciling 180 ha (2019), 225 ha and 103 ha (Coquimbo 2024).

### nectarine (2026-11-23)

- [ ] **`nectarine--wen-1995`** (Library): Wen, I.-C., K. E. Koch and W. B. Sherman (1995), "Comparing fruit and tree characteristics of two peaches and their nectarine mutants," *Journal of the American Society for Horticultural Science* 120: 1-3.
  - **Needed for:** measured peach-versus-nectarine differences in fruit size, firmness, colour and tree traits.
- [ ] **`nectarine--weinberger-1975`** (Library): Weinberger, J. H. (1975), *Growing Nectarines*, USDA Agricultural Research Service, Agriculture Information Bulletin 379.
  - **Needed for:** pollination and self-fertility, cracking, disease susceptibility and US practice.
- [ ] **`nectarine--crisosto-1999`** (Online): Crisosto, C. H., F. G. Mitchell and Z. Ju (1999), "Susceptibility to chilling injury of peach, nectarine, and plum cultivars grown in California," *HortScience* 34: 1116-1118.
  - **Needed for:** per-cultivar chilling-injury ratings for nectarines.
- [ ] **`nectarine--gibert-cracks`** (Online): Gibert et al., the INRAE papers on natural cuticular cracks of nectarine, their link to irrigation, and *Monilinia laxa* infection (search hint: HAL record hal-03935451; Gibert et al. 2007 and 2009). HAL served a bot-challenge page.
  - **Needed for:** crack density, timing, the irrigation effect and infection rates.
- [ ] **`nectarine--ufifas-mg374`** (Online): UF/IFAS EDIS MG374, *Florida Peach and Nectarine Varieties* (current revision), https://ask.ifas.ufl.edu/publication/MG374 (redirect loop for scripts).
  - **Needed for:** the current Florida nectarine cultivar table (chill units, fruit development period, flesh type) and settling the 100-200 vs. 200-300 chill-unit conflict.
- [ ] **`nectarine--amygdalin-review`** (Online): the review "Amygdalin: Toxicity, Anticancer Activity and Analytical Procedures for Its Determination in Plant Seeds," *Molecules* (2021), PMC8069783 (reCAPTCHA).
  - **Needed for:** confirming the 196 vs. 710 mg HCN/kg kernel figures and their primary source.
- [ ] **`nectarine--jin-2020`** (Library): Jin, J., et al. (2020), "Selection of Pru p 3 hypoallergenic peach and nectarine varieties," *Allergy* 75(5): 1256-1260, doi:10.1111/all.14102, with its supplementary table.
  - **Needed for:** nectarine Pru p 3 contents by variety and month.
- [ ] **`nectarine--hpwra`** (Online): Hawaii-Pacific Weed Risk Assessment, *Prunus persica*, https://plantpono.org/wp-content/uploads/Prunus-persica.pdf (text not extractable by script).
  - **Needed for:** the score, outcome and naturalisation evidence.
- [ ] **`nectarine--layne-bassi-2008`** (Library): Layne, D. R. and D. Bassi (eds.) (2008), *The Peach: Botany, Production and Uses*, CAB International, Wallingford.
  - **Needed for:** nectarine-specific chapters on world production, cultivars, pollination, elevation and replant.

### olive (2026-11-23)

- [ ] **`olive--ucanr-8267`** (Online): Yada, S. and L. J. Harris (2007), *Olives: Safe Methods for Home Pickling*, UC ANR Publication 8267, doi:10.3733/ucanr.8267, https://escholarship.org/uc/item/55d9628m (bot-challenge page for scripts).
  - **Needed for:** the primary curing recipes and canning times, in place of the county summary.
- [ ] **`olive--cold-review-2022`** (Online): the 2022 *Plants* review "Cold Stress, Freezing Adaptation, Varietal Susceptibility of *Olea europaea* L." (PMC9144808; reCAPTCHA, MDPI access denied).
  - **Needed for:** frost thresholds by organ and stage, cultivar hardiness, frost effects on oil, and any elevation limits.
- [ ] **`olive--saumitou-2017`** (Online): Saumitou-Laprade, P., et al. (2017), "Elucidation of the genetic architecture of self-incompatibility in olive," *Evolutionary Applications* 10(9): 860-880, with the replies in the same issue (PMC5680433, PMC5680419, PMC5680420).
  - **Needed for:** the incompatibility groups of major cultivars and pollinizer planning.
- [ ] **`olive--haberman-2017`** (Library): Haberman, A., et al. (2017), *Plant, Cell and Environment* 40(8), on *FT* genes and olive flower induction.
  - **Needed for:** the winter-cold flowering mechanism and whether photoperiod plays any part.
- [ ] **`olive--fdc-table-olives`** (Online): USDA FoodData Central, SR Legacy "Olives, ripe, canned" and "Olives, pickled, canned or bottled, green" (API rate-limited this pass).
  - **Needed for:** composition per 100 g of cured olives.
- [ ] **`olive--connor-fereres-2005`** (Library): Connor, D. J. and E. Fereres (2005), "The physiology of adaptation and yield expression in olive," *Horticultural Reviews* 31: 155-229.
  - **Needed for:** alternate bearing, chill, cold limits, photoperiod and elevation in one review.
- [ ] **`olive--milling-delay`** (Online): an IOC or university technical note on maximum fruit holding time before milling, and two-phase versus three-phase decanter mass balance.
  - **Needed for:** the oil processing chain dropped this pass.
- [ ] **`olive--el-cultivo-del-olivo`** (Library): Barranco, D., R. Fernández-Escobar and L. Rallo (eds.), *El Cultivo del Olivo* (Mundi-Prensa, latest edition).
  - **Needed for:** propagation, cultivars, alternate bearing, nutrition and replant.

### orange (2026-11-23)

- [ ] **`orange--uc-navel-costs`** (Online): the latest UC Cooperative Extension / UC Agricultural Issues Center sample cost study for navel oranges, San Joaquin Valley (coststudies.ucdavis.edu returned 403).
  - **Needed for:** spacing, years to bearing, yield by age, water, nitrogen, frost protection, labour hours by operation.
- [ ] **`orange--ufifas-production-guide`** (Online): UF/IFAS *Florida Citrus Production Guide*, current edition (HLB, nutrition and irrigation chapters).
  - **Needed for:** HLB management, its yield effect, and nutrient rates.
- [ ] **`orange--faostat-area`** (Online): FAOSTAT Crops and Livestock, "Oranges" (item 0571), area harvested, yield and production for 2023-2024.
  - **Needed for:** world area and yield (FAS gives tonnage only).
- [ ] **`orange--blood-anthocyanin`** (Online): a peer-reviewed paper on temperature and anthocyanin accumulation in blood oranges (e.g. work on 'Tarocco' or 'Moro' in Sicily and the Ruby gene).
  - **Needed for:** the cold-night colour threshold for the blood group.
- [ ] **`orange--hlb-first-detection`** (Online): a primary record of HLB's first US detection (Miami-Dade, 2005) and Florida production since.
  - **Needed for:** dating the HLB decline in Finding 2.

### persimmon (2026-11-23)

- [ ] **`persimmon--faostat-production`** (Online): FAOSTAT Crops and Livestock, "Persimmons" (item 0587), area harvested, yield and production by country for 2023-2024.
  - **Needed for:** world totals (snippets give 5.07 vs. 5.9 Mt), Spain's tonnage, and world yield.
- [ ] **`persimmon--queensland-kit`** (Library): George et al. (2005), *Sweet Persimmon Information Kit*, Queensland DAFF Agrilink Q105102.
  - **Needed for:** labour hours by operation, water use, yields by tree age, and tropical/subtropical climate limits.
- [ ] **`persimmon--rojo-brillante-irrigation`** (Online): Intrigliolo et al. (2012), "Regulated Deficit Irrigation of 'Rojo Brillante' Persimmon," *Acta Horticulturae* 1038: 415-422, or a Spanish (IVIA) persimmon irrigation guide.
  - **Needed for:** seasonal water use and crop coefficients (no FAO-56 row).
- [ ] **`persimmon--bezoar-review`** (Online): full text of Iwata et al. (2015), review of gastrointestinal bezoars, *World J. Gastrointest. Endosc.* (PMC4400622), or another peer-reviewed review of diospyrobezoars.
  - **Needed for:** confirming the snippet-level Hazards entry.
- [ ] **`persimmon--kakishibu`** (Online): a primary or scholarly source on kakishibu (fermented persimmon tannin juice): production, ageing and uses.
  - **Needed for:** a non-food processing chain (old snippet claims were dropped).
- [ ] **`persimmon--japan-research-review`** (Online): Yakushiji and Nakatsuka (2007), "Recent Persimmon Research in Japan," *Japanese Journal of Plant Science* 1(2): 42-62.
  - **Needed for:** Japanese area, yields, dwarfing rootstock performance and photoperiod.

### pomegranate (2026-11-23)

- [ ] **`pomegranate--uc-2010-costs`** (Online): Day, Klonsky and De Moura (2010), UCCE *Sample Costs to Establish and Produce Pomegranates*, southern San Joaquin Valley (the UF/IFAS mirror returned an HTML page), or any newer UC pomegranate cost study.
  - **Needed for:** current yields by age, water, nitrogen and labour hours (the doc uses the 2005 study).
- [ ] **`pomegranate--spanish-rdi`** (Online): Intrigliolo et al. (2013), *Irrigation Science* 31: 959-970, doi:10.1007/s00271-012-0372-y, or the 2012 *Options Méditerranéennes* A 103 paper (CIHEAM refused the download).
  - **Needed for:** crop coefficients, seasonal water use, yield under full and deficit irrigation, and the spring-stress fruit-number effect.
- [ ] **`pomegranate--nrcp-bahar`** (Online): an ICAR-NRCP (National Research Centre on Pomegranate, Solapur) production guide or the 'Bhagwa' status report.
  - **Needed for:** bahar regulation steps, Indian spacing, yields, nutrient rates and the blight schedule.
- [ ] **`pomegranate--production-stats`** (Online): FAOSTAT Pomegranates (if the item exists) or a peer-reviewed world production review, plus NHB area and production for 2023-24.
  - **Needed for:** world and Indian production (snippets conflict).
- [ ] **`pomegranate--cold-chill`** (Online): a research source on pomegranate cold hardiness by cultivar and on chill requirement.
  - **Needed for:** chill (Not sourced) and cultivar cold limits beyond Morton's −11 °C.
- [ ] **`pomegranate--warfarin-review`** (Online): full text of the 2014 warfarin-fruit interaction review (PubMed 25112306) or the Komperda (2009) case report.
  - **Needed for:** confirming the snippet-level Hazards entry.

### persimmon_american (2026-11-23)

- [ ] **`persimmon_american--fdc-composition`** (Online): USDA FoodData Central 169943, "Persimmons, native, raw" (the API was rate-limited).
  - **Needed for:** full composition per 100 g (only energy and a derived vitamin C figure are in the doc).
- [ ] **`persimmon_american--cultivar-ploidy`** (Online/Library): a horticultural source listing named American persimmon cultivars by chromosome race (60 vs. 90), e.g. Reich, *Uncommon Fruits for Every Garden*, or the American Pomological Society's work on northern persimmon cultivars.
  - **Needed for:** which cultivars need a matching pollinizer.
- [ ] **`persimmon_american--wsu-overview`** (Online): Washington State University, *Persimmons: An Over-View of Cultivars, Production, Harvesting, and Marketing* (57 pp), or ATTRA (2010), *Persimmons, Asian and American*.
  - **Needed for:** chill, water use, nutrient rates, yields by age and orchard harvest labour.
- [ ] **`persimmon_american--equine-impaction`** (Online): the Banse et al. retrospective on persimmon impaction in equids, or Cummings et al. (1997), *J. Vet. Diagn. Invest.*
  - **Needed for:** confirming the snippet-level Hazards entry.

### persimmon_dateplum (2026-11-23)

- [ ] **`persimmon_dateplum--floras`** (Online): the Flora of China and Flora of Pakistan treatments of *Diospyros lotus* on eFloras (both refused automated fetches), or Kew's Plants of the World Online entry.
  - **Needed for:** native range, elevation, flowering and fruiting months, local names and uses (e.g. amlok in Pakistan).
- [ ] **`persimmon_dateplum--rootstock-trial`** (Online): the full text of the Turkish (Mustafa Kemal University) *D. lotus* vs. *D. kaki* rootstock and graft trial, and the 2018 Shiraz stratification study.
  - **Needed for:** graft take, seedling growth and germination by stratification time.
- [ ] **`persimmon_dateplum--fruit-production`** (Online/Library): any source on *D. lotus* grown for fruit: bearing age, yield per tree, named varieties (Italy, East Asia), drying.
  - **Needed for:** yield, bearing age and cultivars (all Not sourced).
- [ ] **`persimmon_dateplum--composition`** (Online): *Acta Scientiarum Polonorum Hortorum Cultus* (2020), on *D. lotus* fruits grown in Turkey, or another proximate analysis giving energy and moisture.
  - **Needed for:** composition per 100 g, including energy.
- [ ] **`persimmon_dateplum--kakishibu`** (Online): a source confirming whether *D. lotus* (mamegaki/shinanogaki) is used for kakishibu in Japan.
  - **Needed for:** the old doc's tannin-use claim, now dropped.

### persimmon_texas (2026-11-23)

- [ ] **`persimmon_texas--seed-papers`** (Online): full text of Everitt (1984), *J. Range Manage.* 37(2): 189-192; Vora (1989), *J. Range Manage.* 42(1): 36-40; and Van Auken & Bush (1992), *Texas J. Sci.* 44(2): 167-174 (the Arizona archive blocks automated fetches).
  - **Needed for:** germination by temperature, salinity response, and the 33% vs. >90% conflict.
- [ ] **`persimmon_texas--fna`** (Online): the Flora of North America treatment of *Diospyros texana* (eFloras blocked).
  - **Needed for:** elevation (0-1,800 m vs. 300-1,700 m), phenology and sex system.
- [ ] **`persimmon_texas--composition`** (Online/Library): any proximate analysis of the fruit.
  - **Needed for:** composition and energy (Not sourced).
- [ ] **`persimmon_texas--yield-sex-ratio`** (Online/Library): a population survey of sex ratio, or any fruit-yield figure per tree.
  - **Needed for:** yield (Not sourced) and the anecdotal 10:1 male ratio.
- [ ] **`persimmon_texas--cold`** (Online): a killing temperature or documented freeze event (e.g. February 2021) for this species.
  - **Needed for:** hardiness beyond the 7A-9B zone rating.

### pineapple (2026-11-23)

- [ ] **`pineapple--faostat`** (Online): FAOSTAT item 486 (pineapples), world and top producers, latest year: area harvested, production, yield.
  - **Needed for:** world-average yield (now 26.4-28 t/ha from snippets).
- [ ] **`pineapple--labour`** (Online/Library): an itemised labour study giving hours or person-days per hectare by operation (Costa Rica, Ghana, Nigeria, India or Hawaii).
  - **Needed for:** labour (Not sourced as hours; the NHB budget does not state its area).
- [ ] **`pineapple--costa-rica`** (Online): the full Costa Rica Huetar Norte case study (54,000 plants/ha, 67 t/ha average, 360- and 668-day cycles).
  - **Needed for:** modern 'MD-2' density, yield range and plant-crop/ratoon cycle lengths.
- [ ] **`pineapple--handbook`** (Library): Bartholomew, Paull & Rohrbach (2002), *The Pineapple: Botany, Production and Uses* (CABI).
  - **Needed for:** forcing-to-harvest days, photoperiod response, cold-damage temperatures, nutrient removal per tonne.

### plum (2026-11-23)

- [ ] **`plum--composition`** (Online): FDC 169949 ("Plums, raw") and 168162 ("Plums, dried (prunes), uncooked") directly (the API was rate-limited), or a European-plum-specific composition table.
  - **Needed for:** raw-fruit composition and energy (not confirmed this pass).
- [ ] **`plum--faostat`** (Online): FAOSTAT item 521 (plums and sloes), world and top producers, latest year.
  - **Needed for:** world yield (now 4.8 t/ha from snippets).
- [ ] **`plum--cost-study`** (Online): the current UC prune (dried plum) cost study, and any European fresh-plum or Serbian/Romanian budget with hours.
  - **Needed for:** harvest and thinning hours, orchard life (20 vs. 30 years), fresh-market yields.
- [ ] **`plum--chill-ph`** (Online): University of Tennessee W895F (blocked) or another extension source on European plum chill hours, pH range and self-fertility by cultivar.
  - **Needed for:** chill, pH and pollination (partly snippet-level now).
- [ ] **`plum--harvest-timing`** (Online/Library): bloom-to-harvest days for prune and fresh European plum cultivars.
  - **Needed for:** days to harvest (Not sourced).

### ponderosa_lemon (2026-11-23)

- [ ] **`ponderosa_lemon--parentage`** (Online): the full text of Curk et al. (2016), *Annals of Botany* 117(4): 565-583 (PMC and Europe PMC refused automated fetches), for its Ponderosa genotype.
  - **Needed for:** lemon × citron vs. pummelo × citron (F2) parentage.
- [ ] **`ponderosa_lemon--culture`** (Online/Library): any extension or horticultural source with Ponderosa-specific cold limits, bearing age, yield per tree, soil and water needs, pests (e.g. Pieniążek 1983 on the Skierniewice lemon, or Florida/California extension pages).
  - **Needed for:** nearly every agronomic item (Not sourced).
- [ ] **`ponderosa_lemon--composition`** (Online): juice content, acidity, SSC or proximate composition for Ponderosa fruit.
  - **Needed for:** composition and energy (Not sourced).

### pomelo (2026-11-23)

- [ ] **`pomelo--storage`** (Online/Library): a postharvest-handbook entry or dedicated study giving pummelo storage temperature, RH, storage life and chilling-injury threshold.
  - **Needed for:** storage (12 °C vs. 8-10 °C vs. 5 °C conflict).
- [ ] **`pomelo--cold`** (Online/Library): a pummelo frost or freeze threshold (tree and fruit), e.g. from UC Riverside, USDA or Japanese buntan work.
  - **Needed for:** climate zones and weather response (Not sourced).
- [ ] **`pomelo--production`** (Online): FAOSTAT or national statistics for Vietnam and China separating bearing from total area, plus Thai figures.
  - **Needed for:** yield (12-15 t/ha reported vs. 8.6-9.5 t/ha derived).
- [ ] **`pomelo--pollination`** (Online): full text of the Chinese nine-cultivar hand-pollination study and the 'Guiyou No. 1' paper; any pollinator study.
  - **Needed for:** pollination and seediness (snippets only).
- [ ] **`pomelo--culture`** (Library): Groff, *Culture and Varieties of Siamese Pummelos*, and *The Citrus Industry* Vol. I pummelo section.
  - **Needed for:** bearing age, labour, soil, cultivar seasons (Not sourced).

### pulasan (2026-11-23)

- [ ] **`pulasan--statistics`** (Online): Malaysian Department of Agriculture fruit statistics (or DOSM crop tables) with pulasan planted area, harvested area and production for recent years (the DOA site did not respond).
  - **Needed for:** yield and production scale (Not sourced).
- [ ] **`pulasan--flower-biology`** (Online): full text of Djuita et al. (2016), *Int. J. Plant Biology* 7(1): 6149, and Junaidi et al. (2025), *Jurnal Biodjati* 10(2): 217-228.
  - **Needed for:** bisexual-flower pollen conflict and pollinators.
- [ ] **`pulasan--culture`** (Library/Online): bearing age, yield per tree, storage life and soil needs, e.g. PROSEA Timbers (Uji 1998), Mardaleni et al. (2022) full text, Malaysian or Indonesian extension material.
  - **Needed for:** bearing age, storage, soil, labour (Not sourced).

### rambutan (2026-11-23)

- [ ] **`rambutan--irrigation`** (Online): Northern Territory agnotes 662 and D38 on rambutan irrigation (the NT site refused automated fetches), or any Kc or sap-flow study.
  - **Needed for:** water use, rooting depth, induction soil tension (snippets only).
- [ ] **`rambutan--flowering`** (Online/Library): Kawabata et al. (2005) on Hawaii rambutan phenology and the NAA male-flower work, with induction temperatures and stress duration.
  - **Needed for:** flowering induction and pollen management (snippets only).
- [ ] **`rambutan--storage`** (Online): O'Hare (1995), *Postharvest Biol. Technol.* 6: 189-199, for cultivar chilling floors.
  - **Needed for:** storage conflict (10 °C lowest safe vs. 5 °C for 3 weeks).
- [ ] **`rambutan--composition`** (Online): a raw-rambutan composition table (FoodData Central has only canned).
  - **Needed for:** composition (only Morton's Ceylon analysis).
- [ ] **`rambutan--statistics`** (Online): Thai OAE or NSO rambutan area, production and yield, plus FAOSTAT if listed.
  - **Needed for:** national yields (2014 tonnage only).

### raspberry (2026-11-23)

- [ ] **`raspberry--cost-study`** (Online): a current WSU or OSU red raspberry enterprise budget (establishment and annual operations, machine vs. hand harvest).
  - **Needed for:** non-harvest labour, planting-year yields (Not sourced).
- [ ] **`raspberry--nutrient-removal`** (Online/Library): N-P-K removed per tonne of fruit and prunings.
  - **Needed for:** soil nutrient uptake (Not sourced).
- [ ] **`raspberry--composition`** (Online): FoodData Central 167755 read directly (API was rate-limited).
  - **Needed for:** confirming composition taken via Wikipedia.
- [ ] **`raspberry--pollination`** (Online): self-fertility of commercial red raspberry cultivars and bee contribution to drupelet set.
  - **Needed for:** pollination (hive density only).

### black_raspberry (2026-11-24)

- [ ] **`black_raspberry--nraes35`** (Library/Online): Bushway, Pritts & Handley (2008), NRAES-35 *Raspberry and Blackberry Production Guide*, black raspberry chapters.
  - **Needed for:** stand life, labour, chill, nutrients (all Not sourced).
- [ ] **`black_raspberry--composition`** (Online): proximate composition per 100 g fresh fruit (energy, sugars, fibre, vitamin C), e.g. a USDA or peer-reviewed analysis.
  - **Needed for:** composition (only juice anthocyanins sourced).
- [ ] **`black_raspberry--oregon-history`** (Online): NASS Oregon black raspberry historical series, 1936-2013 (old data.nass.usda.gov URL is dead).
  - **Needed for:** longer yield record.
- [ ] **`black_raspberry--high-tunnel`** (Online): the Cornell high-density high-tunnel black raspberry results (NIFA project 1007702 or its publications).
  - **Needed for:** controlled environment (Not sourced).
- [ ] **`black_raspberry--bokbunja-identity`** (Online/Library): a source on which species Korean commercial bokbunja plantings are.
  - **Needed for:** scope between `black_raspberry` and `bokbunja`.

### blackberry (2026-11-24)

- [ ] **`blackberry--cost-study`** (Online): a current OSU, UC or Arkansas blackberry enterprise budget (trailing machine-harvest and erect/semi-erect fresh), with labour hours by operation and picking rates.
  - **Needed for:** labour (Not sourced).
- [ ] **`blackberry--pollination`** (Online): self-fertility by cane type and recommended hive density.
  - **Needed for:** pollination.
- [ ] **`blackberry--chill-hardiness`** (Online): chill-hour requirements and bud cold hardiness for the main erect and semi-erect cultivars (only 'Marion' sourced).
  - **Needed for:** climate zones.
- [ ] **`blackberry--soil-disease`** (Online): Phytophthora, Verticillium and crown gall susceptibility in blackberry, from an extension or IPM source opened directly.
  - **Needed for:** soil biology.
- [ ] **`blackberry--us-statistics`** (Online): a current US or Oregon blackberry area and yield series (NASS releases read this pass no longer include blackberries; try Census of Agriculture 2022 or Oregon Raspberry and Blackberry Commission).
  - **Needed for:** US yield record.
- [ ] **`blackberry--weed-law`** (Online): NSW WeedWise full page (Weed of National Significance status) and Oregon noxious-weed quarantine rules for *R. armeniacus*.
  - **Needed for:** legal restrictions.

### oriental_melon (2026-11-24)

- [ ] **`oriental_melon--wa-weed-risk.pdf`** (Online): Department of Primary Industries and Regional Development, Western Australia (2022), *Cucumis melo - environmental weed risk assessment 2022*, https://library.dpird.wa.gov.au/bs_wra/25 (the download link returned an HTML page instead of the PDF).
  - **Needed for:** invasiveness (weed risk score for the species).
- [ ] **`oriental_melon--au-import-korea.html`** (Online): Australian Department of Agriculture, Fisheries and Forestry, plant import risk analysis "Melons from Korea", https://www.agriculture.gov.au/biosecurity-trade/policy/risk-analysis/plant/melons-from-korea (timed out to scripts), plus its final report PDF.
  - **Needed for:** biosecurity (quarantine pests and import conditions for fresh oriental melon).
- [ ] **`oriental_melon--food-composition.html`** (Online): Rural Development Administration, *Korean Standard Food Composition Table*, entry "참외, 생것" (raw oriental melon), https://koreanfood.rda.go.kr/.
  - **Needed for:** composition (energy is Not sourced; checks the 132 µg folate figure).
- [ ] **`oriental_melon--income-data.pdf`** (Library): Rural Development Administration (2025), *2024 농축산물 소득자료집* [2024 farm and livestock income data book], protected oriental melon tables.
  - **Needed for:** labour breakdown by task (only the 219 h/10a total is sourced), yields by system.
- [ ] **`oriental_melon--pollination-2005.pdf`** (Online): "Effect of Pollination Method on Fruit Setting and Quality of Oriental Melon (*Cucumis melo* L. var. *makuwa* Makino)", Seongju trial on pumpkin-grafted plants (bees vs. hand vs. growth regulators); AGRIS record https://agris.fao.org/search/en/records/6472466f53aa8c89630472d7.
  - **Needed for:** pollination (bee use, fruit-set rates by method).
- [ ] **`oriental_melon--heat-treatment-2005.pdf`** (Online): "Effects of Postharvest Heat Treatment on Alleviation Chilling Injury and Improvement Storability of Oriental Melon", *Journal of Bio-Environment Control* (2005), KoreaScience JAKO200504840787603.
  - **Needed for:** storage (heat treatment, chilling thresholds).
- [ ] **`oriental_melon--postharvest-2010.pdf`** (Online): oriental melon postharvest-management paper, *Korean Journal of Horticultural Science & Technology* (2010), KoreaScience JAKO201018651619359 (the PDF download timed out).
  - **Needed for:** storage and handling.
- [ ] **`oriental_melon--lim-2012.pdf`** (Library): Lim, T. K. (2012), "Cucumis melo (Makuwa Group)", *Edible Medicinal and Non-Medicinal Plants*, vol. 2, pp. 219-221, Springer, doi:10.1007/978-94-007-1764-0_34, ISBN 978-94-007-1763-3.
  - **Needed for:** the botany and climate figures Wikipedia takes from it, and the drought-tolerance conflict.

### papaya (2026-11-24)

- [ ] **`papaya--faostat.csv`** (Online): FAOSTAT Crops and livestock products (QCL), item "Papayas", world and top-producer harvested area, yield and production, 2015-2024 (the API needs an authorization token; download the CSV from the FAOSTAT web interface).
  - **Needed for:** world area and yield (Not sourced).
- [ ] **`papaya--nakasone-paull-1998.pdf`** (Library): Nakasone, H. Y. and Paull, R. E. (1998), *Tropical Fruits*, CAB International, papaya chapter pp. 239-269, ISBN 0-85199-254-1.
  - **Needed for:** photoperiod, rooting depth, flowering physiology, cultivar groups.
- [ ] **`papaya--migliaccio-2010.pdf`** (Library): Migliaccio, K. W., Schaffer, B., Crane, J. H. and Davies, F. S. (2010), papaya irrigation scheduling (ET vs. soil-water-sensor) in south Florida, *Agricultural Water Management* 97 (search hint: "Plant response to evapotranspiration and soil water sensor irrigation scheduling methods for papaya production in south Florida").
  - **Needed for:** seasonal water use in mm and the source of the Kc values.
- [ ] **`papaya--crane-mossler.pdf`** (Online): Crane, J. H. and Mossler, M. A. (2008), UF/IFAS papaya cultural practices and pest-management guidelines cited by AE540 (search EDIS for "papaya" by Crane).
  - **Needed for:** Florida spacing, fertiliser, pests and labour.
- [ ] **`papaya--seed-storage.html`** (Online): Kew Seed Information Database entry for *Carica papaya* (storage behaviour).
  - **Needed for:** seed-storage class (old "intermediate" claim dropped).
- [ ] **`papaya--hawaii-stats.pdf`** (Online): USDA NASS Hawaii Field Office, latest Hawaii papaya statistics (area, yield, GM share).
  - **Needed for:** a current Hawaii yield series.
- [ ] **`papaya--gm-acceptance.html`** (Online): dates on which Japan, Canada and other markets accepted 'Rainbow'/'SunUp' fruit (for example the Japanese approval announcement).
  - **Needed for:** the GM trade restriction in Finding 4.

### peach (2026-11-24)

Also relevant to peach, already requested under nectarine: `nectarine--crisosto-1999` (per-cultivar chilling-injury ratings) and `nectarine--layne-bassi-2008` (*The Peach*, CABI).

- [ ] **`peach--uc-cost-processing-2011`** (Online): Norton, M., J. Hasey, R. Duncan, K. M. Klonsky and R. L. De Moura (2011), *Sample Costs to Establish and Produce Processing Peaches, Cling and Freestone, Late Harvested Varieties, Sacramento and San Joaquin Valleys*, University of California Cooperative Extension (and the companion extra-early study). Search hint: coststudies.ucdavis.edu or fruitsandnuts.ucdavis.edu (Cloudflare-blocked to scripts).
  - **Needed for:** labour hours by operation, yield curve, water and nitrogen for a California high-chill peach orchard.
- [ ] **`peach--uc-cost-fresh`** (Online): the most recent UC Cooperative Extension sample-cost study for fresh-market peaches, San Joaquin Valley (search hint: coststudies.ucdavis.edu, "peaches fresh market").
  - **Needed for:** fresh-market yield, packout and labour, to set beside the Ontario figures.
- [ ] **`peach--wsu-bud-hardiness`** (Online): Washington State University Extension bulletin EB0914, *Critical Temperatures for Frost Damage on Fruit Trees* (or the 1989 spray guide EB0419), the original 'Elberta' peach bud-stage tables.
  - **Needed for:** the primary source of the 10%/90% kill table and settling the dormant-bud hardiness conflict (−7 to −10 °C against −15 to −25 °C).
- [ ] **`peach--uga-2023-freeze`** (Online): UGA Extension or USDA reports on the 2023 Georgia peach loss (warm winter, chill shortfall and the 11-23 March freezes). Search hint: site.extension.uga.edu climate blog; Georgia Farm Bureau, March 2023.
  - **Needed for:** chill-hour totals for winter 2022/23 and the loss attributed to chill versus freeze.
- [ ] **`peach--aphis-ppv`** (Online): USDA APHIS, "Plum Pox" programme page, https://www.aphis.usda.gov/plant-pests-diseases/plum-pox (access denied to scripts).
  - **Needed for:** US eradication date, regulated articles and certification rules for peach nursery stock.
- [ ] **`peach--crisosto-2004`** (Library): Crisosto, C. H., et al. (2004), the commercial controlled delayed cooling ("preconditioning") study for California and Chilean peach cultivars, *Postharvest Biology and Technology* (volume and pages to confirm).
  - **Needed for:** per-cultivar market-life gains and the delay protocol.

### peach_low_chill (2026-11-24)

Also relevant here, already requested under nectarine and peach: `nectarine--layne-bassi-2008` (*The Peach*, CABI) and `peach--crisosto-2004` (delayed cooling).

- [ ] **`peach_low_chill--jnematol-2022-flordaguard`** (Online): "Susceptibility of Flordaguard peach rootstock to a resistant-breaking population of *Meloidogyne floridensis* and two populations of *Meloidogyne arenaria*," *Journal of Nematology* (2022), https://pmc.ncbi.nlm.nih.gov/articles/PMC8784979/ (bot check blocks scripts).
  - **Needed for:** the authors, galling and reproduction figures, and the orchard survey behind the resistance-breaking claim (Finding 6).
- [ ] **`peach_low_chill--sherman-1991-flordaguard`** (Online): Sherman, W. B., P. M. Lyrene and R. H. Sharpe (1991), "Flordaguard peach rootstock," *HortScience* 26: 427-428, doi:10.21273/HORTSCI.26.4.427.
  - **Needed for:** the release description, parentage, chill and nursery figures from the primary source.
- [ ] **`peach_low_chill--george-nissen-hcn`** (Library): George, A. P., and R. J. Nissen (1993), *Australian Journal of Experimental Agriculture*, CSIRO EA9930787; and George, A. P., J. Lloyd and R. J. Nissen (1992), CSIRO EA9920089 (full texts paywalled).
  - **Needed for:** the hydrogen cyanamide rates, timing, fruit-set and yield results on 'Flordaprince' (Finding 8).
- [ ] **`peach_low_chill--george-1997-acta`** (Library): George, A. P. (1997), "Research and development of temperate fruits in subtropical Australia," *Acta Horticulturae* 441: 115-124, doi:10.17660/ActaHortic.1997.441.14.
  - **Needed for:** the survey method behind the 27 and 51 t/ha benchmarks, densities and labour for subtropical Australia.
- [ ] **`peach_low_chill--nass-florida-peach`** (Online): USDA NASS or Florida Department of Agriculture statistics for Florida peach bearing acres, production and yield, most recent years.
  - **Needed for:** a measured state yield to replace the 2017 estimate (about 3.4 t/ha).
- [ ] **`peach_low_chill--egypt-florida-prince`** (Online): the 2015 *Egyptian Journal of Horticulture* study of 'Florida Prince', 'Early Grand' and 'Desert Red' in the North Delta (journals.ekb.eg, article_1065).
  - **Needed for:** Egyptian bloom, maturity, yield and fruit-quality figures.
- [ ] **`peach_low_chill--tropics-cycling`** (Online): the *Journal of the American Pomological Society* article on peach production in the new-world tropics, and "Temperature in relation to peach culture in the tropics," *Acta Horticulturae* 199 (ISHS 199_12).
  - **Needed for:** the cycle length, crops a year, the forcing method and the yield per cycle in tropical systems.
- [ ] **`peach_low_chill--mexico-low-chill`** (Online): INIFAP (Mexican national agricultural research institute) material on low-chill peach area, production, yield and cultivars by region.
  - **Needed for:** the Mexican system dropped this pass.
- [ ] **`peach_low_chill--hs1223-budget`** (Online): Olmstead, M., and K. Morgan (2013), "Orchard Establishment Budget for Peaches and Nectarines in Florida," UF/IFAS HS1223, doi:10.32473/edis-hs1223-2013 (the EDIS page now returns "Gone"; try the journals.flvc.org archive).
  - **Needed for:** a second Florida yield and cost budget to compare with FE1016.

### pear (2026-11-24)

- [ ] **`pear--orchard-chill`** (Online): a primary study of winter chill requirement for 'Bartlett', 'd'Anjou' and 'Bosc' (UC Davis / UC Cooperative Extension chill work, the López et al. European pear bud-break trial, Mississippi State P3067).
  - **Needed for:** orchard chill hours by cultivar to replace snippet-level figures (Climate zones; Open research questions).
- [ ] **`pear--wsu-rootstocks`** (Online): Washington State University Tree Fruit, pear rootstock pages (site down "temporarily unavailable" on 2026-11-24), or the OSU Hood River OH×F rootstock trial reports.
  - **Needed for:** OH×F selection vigour and yield, quince incompatibility by cultivar, and interstems (Finding 6).
- [ ] **`pear--soil-extension`** (Online): Virginia Cooperative Extension 422-017 and Penn State PlantVillage pear pages, opened directly; plus a pear nutrient guide (e.g. OSU or WSU leaf-analysis standards).
  - **Needed for:** pH, drainage and nutrient figures now at snippet level (Soil).
- [ ] **`pear--linsmith-2019-genome`** (Online): Linsmith et al. (2019), *GigaScience* 8(12): giz138, PMC6901071 or hal-02563877.
  - **Needed for:** confirming the genome figures opened directly (Naming and scope).
- [ ] **`pear--naturalisation`** (Online): Flora of New Zealand vol. IV, the DOC weeds database, VicFlora and FloraBase entries for *Pyrus communis*, opened directly.
  - **Needed for:** naturalisation status now at snippet level (Invasiveness / biosecurity).
- [ ] **`pear--patulin-pear`** (Online): FDA CPG 510.150 and the current EU contaminants regulation (EU 2023/915) text, plus any patulin survey of pear juice or pear products.
  - **Needed for:** whether the 50 µg/kg limits cover pear products, and pear-specific patulin data (Hazards).
- [ ] **`pear--kilayim-table`** (Online): the Torah VeHa'aretz Institute table "Grafting Scion and Rootstock Combinations for Fruit Trees" (2025), opened directly.
  - **Needed for:** confirming the pear-on-quince listing (Uses and processing, religious rules).
- [ ] **`pear--perry-pgi-specs`** (Online): the Gloucestershire Perry and Worcestershire Perry product specifications (assets.publishing.service.gov.uk), and the Poiré Domfront AOP cahier des charges (INAO).
  - **Needed for:** the other protected-name rules, and the Herefordshire sorbitol limit's unit (Finding 7).
- [ ] **`pear--quince-incompatibility`** (Library): a pear propagation or rootstock reference (e.g. Webster & Wertheim, "Apple and pear rootstocks"; or *Pear: Production, Postharvest and Biotechnology*).
  - **Needed for:** which cultivars are quince-incompatible, how soon it shows, and interstem practice.

### pear_low_chill (2026-11-24)

Also relevant here, already requested under pear: `pear--orchard-chill`, `pear--kilayim-table`.

- [ ] **`pear_low_chill--egypt-dormancy`** (Online): Fathi and Hussein (2007), "Better combination of defoliation and dormancy breaking agent for pear orchards," https://journals.ekb.eg/article_220647.html; Samra et al. (2009), https://journals.ekb.eg/article_116620.html (the journal site timed out on 2026-11-24).
  - **Needed for:** the rates, dates, bud-burst and yield figures opened directly (Finding 1).
- [ ] **`pear_low_chill--egypt-rootstock`** (Online): "Effect of some pear rootstocks on growth, fruiting and resistance to fire blight disease of 'Le-Conte' pear cultivar," https://fjard.journals.ekb.eg/article_192988.html; and the 2016 North Middle Nile Delta rootstock study, https://journals.ekb.eg/article_176567.html.
  - **Needed for:** yields by rootstock, the fire-blight and chlorosis results, and salt tolerance (Finding 5).
- [ ] **`pear_low_chill--kieffer-ripening`** (Library): the 1940s Southern horticulture bulletin giving a 15.5-18 °C (60-65 °F) ripening window and 2-3 month cold storage for 'Kieffer' (seen in an earlier pass via a university digital-collections search; title to identify).
  - **Needed for:** the ripening temperature window and whether a chilling step is needed (Finding 4; Open research questions).
- [ ] **`pear_low_chill--uga-c742`** (Online): Krewer, G., and P. Bertrand (2017), *Home Garden Pears*, University of Georgia Extension Circular 742 (the fieldreport.caes.uga.edu link returned 404).
  - **Needed for:** Georgia cultivar, pollination (sterile-pollen cultivars) and blight notes.
- [ ] **`pear_low_chill--texas-pears`** (Online): Lipe, J. A., C. Lyons and L. Stein, "Home Fruit Production—Pears," Texas A&M AgriLife (B-1598; the aggie-horticulture page returned 404, the county copy a bot check).
  - **Needed for:** the Texas zones, chill figures and the 'Kieffer' blight rating opened directly.
- [ ] **`pear_low_chill--sc-callery-rule`** (Online): the South Carolina Department of Plant Industry (Clemson) rule text banning sale of Bradford pear and pears on Callery rootstock from 1 October 2024.
  - **Needed for:** the exact scope of the rootstock ban and what stocks nurseries now use (Finding 5).
- [ ] **`pear_low_chill--cultivar-releases`** (Library): Andrews, C. P., and W. B. Sherman (1979), "Hybrid pear cultivars for Florida," *Proc. Fla. State Hort. Soc.* 92: 266-267; Deyton, D. E., and J. C. Cummins (1991), "History of pear breeding in Tennessee," *Fruit Varieties Journal* 45(3): 143-146.
  - **Needed for:** parentage and release dates of 'Flordahome', 'Hood', 'Orient' and 'Tenn' (Open research questions).
- [ ] **`pear_low_chill--hedrick-pears`** (Online): Hedrick, U. P., *The Pears of New York* (1921), Project Gutenberg 46994 (503 on 2026-11-24), 'Kieffer' and 'Le Conte' entries.
  - **Needed for:** opening the cultivar histories directly (Finding 6).
- [ ] **`pear_low_chill--florida-rootstock-trial`** (Library): the five-year UF/IFAS rootstock study of 'Flordahome' and 'Hood' on *P. calleryana*, *P. betulifolia*, OH×F 51/97/333 and quince cited in HS1393 (authors to identify; probably *Proc. Fla. State Hort. Soc.*).
  - **Needed for:** growth and survival figures by rootstock (Finding 5).

### purple_passionfruit / yellow_passionfruit (2026-11-24)

Covers both forms; the one doc `passionfruit.md` serves both rows. A
same-day yellow-focused deepening pass opened MAFES Bulletin 1153 directly
and added snippet-level ethylene, pollination, CABMV and yellow-juice
figures, so some items below are now partly answered but still want the full
texts.

- [ ] **`passionfruit--usda-hb66`** (Online): the USDA Agriculture Handbook 66 passionfruit chapter (Gross, Wang & Saltveit eds., *The Commercial Storage of Fruits, Vegetables, and Florist and Nursery Stocks*); the archived ba.ars.usda.gov/hb66 path returned 404.
  - **Needed for:** the ethylene output (~160-400 µL/kg·h), respiration, the 7 °C chilling-injury threshold for the yellow form, CA and grading (Finding 3; Open research questions).
- [ ] **`passionfruit--ibge-pam`** (Online): IBGE SIDRA, Produção Agrícola Municipal 2023, maracujá at Brazil level (area, production, yield), and the Embrapa chapter citing it.
  - **Needed for:** a measured national area, output and yield to replace the ~15 t/ha snippet (Yield).
- [ ] **`passionfruit--kc-lysimeter`** (Online): the Piracicaba Irriga Kc study, the USP master's thesis (teses.usp.br 11/11143), and the Botucatu drip lysimeter study, all Brazilian.
  - **Needed for:** opening the stage Kc values and seasonal ETc directly (Water use).
- [ ] **`passionfruit--cyanogens`** (Library): the food-chemistry study identifying and quantifying prunasin and sambunigrin in *P. edulis* by tissue and ripeness (the ~285 mg/kg peel figure seen in an earlier pass).
  - **Needed for:** the glycoside identities and concentrations (Finding 5; Hazards).
- [ ] **`passionfruit--fdc-values`** (Online): USDA FoodData Central SR Legacy 169108 (purple) and any yellow-form record, via the standard FDC API (the portal-data JSON returned null amounts).
  - **Needed for:** the full purple and yellow nutrient profiles (Composition).
- [ ] **`passionfruit--salinity`** (Online): a salt-tolerance source for passionfruit (FAO-61 lists no numeric rating; check Ayers & Westcot FAO-29 or regional trials).
  - **Needed for:** a sourced salinity threshold (Open research questions).
- [ ] **`passionfruit--woodiness-virus`** (Online): a current review of Passion fruit woodiness virus (PWV / CABMV) epidemiology and the breakdown of mild-strain cross-protection.
  - **Needed for:** updating the 1978 Morton account with current virus taxonomy and control (Finding 4).
- [ ] **`passionfruit--rain-pollination`** (Library): the Knight & Winters USDA reports on yellow passionfruit pollination and yield, or a Jaboticabal (São Paulo) pollination study.
  - **Needed for:** the "rain within 1.5 h prevents set" figure still not re-sourced (hand-pollination rates now have the Yamamoto snippet) (Weather response; Pollination).
- [ ] **`passionfruit--taco-yellow`** (Online): the Brazilian TACO food-composition table entry for maracujá-amarelo (yellow) pulp and juice, and any full yellow-form nutrient study.
  - **Needed for:** a full yellow-form composition to sit beside the purple FDC figures (Composition).
- [ ] **`passionfruit--yamamoto-2012`** (Library): Yamamoto et al. (2012), the central-Brazil hand-pollination study giving the 23.3% → 69.8% fruit-set increase, and the *Xylocopa* trap-nest management papers.
  - **Needed for:** opening the fruit-set and carpenter-bee figures directly (Pollination).
- [ ] **`passionfruit--cabmv`** (Online): a Brazilian review of cowpea aphid-borne mosaic virus (CABMV) in passionfruit — the reattribution from PWV, the aphid vectors and the annual-renewal control.
  - **Needed for:** opening the virus taxonomy, vectors and management directly (Finding 4; replaces part of `passionfruit--woodiness-virus`).

### red_currant (2026-11-24)

Re-research of the previously fully-anonymised doc. The crop report (Hummer &
Barney 2002), the Eutypa report, the WFLO storage manual and the Wikipedia
article were opened directly; the items below would upgrade snippet-level
material or close the conflicts flagged in the doc's Open research questions.

- [ ] **`red_currant--hb66-currants`** (Online): the USDA Agriculture Handbook
  66 chapter on currants, gooseberries and elderberries (Prange et al. eds.,
  *The Commercial Storage of Fruits, Vegetables, and Florist and Nursery
  Stocks*), full text — only an excerpt was readable this pass.
  - **Needed for:** the exact red-currant CA set-points and CO₂-injury
    threshold, and the ~2.5-week fresh-storage figure, to reconcile the
    "several days" / "1-2 weeks" / "2.5 weeks" conflict (Finding 1; Storage;
    Open research questions).
- [ ] **`red_currant--eutypa-control`** (Online): Wenneker et al., the ISHS
  *Acta Horticulturae* / research.wur.nl follow-up papers on control of Eutypa
  dieback in red currant (pruning-wound treatments, sanitation, epidemiology).
  - **Needed for:** the stand-life decline figures and the current management
    programme (Finding 5; Stand life).
- [ ] **`red_currant--dutch-ulo`** (Online): the primary Dutch ULO/CA storage
  trial behind the 'Rotet'/'Rondom'/'Rovada' 10/12/12-week figures, and the
  Dutch trade-press source for the historical 15-20 t/ha yield and its
  Eutypa-driven decline.
  - **Needed for:** opening the CA durations and the yield-decline figure
    directly (Finding 1; Yield; Open research questions).
- [ ] **`red_currant--danish-organic-trial`** (Library): the *Journal of the
  American Pomological Society* / DARCOF organic currant cultivar trial
  (Lindhard Pedersen, Aarslev) — the PDF found this pass was image-only.
  - **Needed for:** the red-currant-specific leaf-spot/defoliation ratings and
    per-cultivar yields (Finding 5; Cultivars).
- [ ] **`red_currant--barleduc-rate`** (Library): a Lorraine food-history or
  Maison Dutriez source giving a seeding rate per hour for the Bar-le-Duc
  *épépineuses*.
  - **Needed for:** quantifying the per-worker labour of the goose-quill
    seeding (Finding 6).
- [ ] **`red_currant--poland-stats`** (Online): a red-currant-specific
  Polish/Eurostat area-and-production series (not lumped with black currant).
  - **Needed for:** a clean world-average yield derivation (Yield; Estimates).

### satsuma (2026-11-24)

Re-research of the previously fully-anonymised doc. HS195 (now satisfied), the
Wikipedia entries and Morton were opened directly; the items below would
upgrade snippet-level material or close the Open research questions.

- [ ] **`satsuma--jp-food-composition`** (Online): the Japanese Standard
  Tables of Food Composition entry for *unshū mikan* (温州みかん), fresh.
  - **Needed for:** a satsuma-specific nutrient profile to replace the
    mandarin-group analogy (Composition; Open research questions).
- [ ] **`satsuma--mulch-primary`** (Library): the primary sheet-mulch papers —
  Yakushiji et al. (1996) on osmoregulation, and a prefectural/experiment-
  station マルチ栽培 report giving sugar targets by cultivar group and date and
  the leaf-water-potential → fruit-growth-rate indicator.
  - **Needed for:** opening the deficit-stress thresholds and sugar targets
    directly (Finding 2).
- [ ] **`satsuma--aoshima-storage`** (Online): a Japanese source on stored
  ('Aoshima') satsuma — the air-drying weight-loss target and storehouse
  temperature/humidity by shipping month.
  - **Needed for:** the curing and storage figures, and reconciling the
    storage-temperature conflict (Finding 3; Open research questions).
- [ ] **`satsuma--maff-production`** (Online): MAFF crop statistics
  (作物統計 / 果樹) for unshu production and area by year and prefecture.
  - **Needed for:** a measured national yield and the per-prefecture split
    (Finding 4; Yield).
- [ ] **`satsuma--cyp3a-pxr`** (Library): the pharmacology paper (Xenobiotica
  2019 or related) on satsuma/citrus-peel induction of CYP3A and
  P-glycoprotein via PXR.
  - **Needed for:** confirming the drug-interaction mechanism and clinical
    relevance (Finding 5; Hazards).
- [ ] **`satsuma--gulf-budget`** (Online): a US Gulf Coast satsuma enterprise
  budget (LSU AgCenter, Auburn, or Texas AgriLife).
  - **Needed for:** stand-life years, planting density and itemised grove-care
    labour (Stand life; Labor; Estimates).

### seed_watermelon (2026-11-25)

Re-research of the shared `watermelon.md` seed profile against the current
checklist. Two CGC reports (Zhang & Jiang 1990; Zhang 1996) were opened and
read; the items below would close the remaining gaps.

- [ ] **`seed_watermelon--gansu-production`** (Online): "Watermelon
  Production of Gansu Province in China," Cucurbit Genetics Cooperative
  Report, article cgc25-10 (https://cucurbit.info/wp-content/uploads/2019/03/cgc25-10.pdf).
  - **Where:** the PDF is on the open web but is a Chinese-font scan that
    this pass could not extract to text.
  - **Needed for:** current Gansu edible-seed-watermelon area, output and
    per-hectare seed yield, to reconcile the national ~140,000 ha /
    >200,000 t vs. improved-variety 2,250 kg/ha figures (Finding 4; Yield;
    Open research questions).
- [ ] **`seed_watermelon--chinese-seed-composition`** (Library): a measured
  nutrient/oil profile for the Chinese edible-seed (guazi) kernel
  specifically — a Chinese food-composition table or a Gansu Academy of
  Agricultural Sciences paper.
  - **Needed for:** a Chinese-group composition figure to replace the
    protein-/oil-rich generality (Composition).
- [ ] **`seed_watermelon--egusi-aflatoxin-primary`** (Library): the primary
  Nigerian egusi-aflatoxin papers (Bankole and co-workers, "Fungal
  contamination and aflatoxin B1 of 'egusi' melon seeds in Nigeria" and
  "Storage practices and aflatoxin B1 contamination...").
  - **Needed for:** exact contamination incidence, storage-time thresholds
    and the ogiri-detoxification figures now cited at snippet depth
    (Finding 7; Hazards) [25].

### watermelon (2026-11-25)

Re-research of the shared `watermelon.md` dessert profile against the current
checklist. Photoperiod, a numeric salinity benchmark [30], invasiveness [29],
weather-response, soil-biology and controlled-environment lines were added and
the profile was given full inline citations; the items below would upgrade the
snippet-depth additions.

- [ ] **`watermelon--salinity-primary`** (Library): a primary watermelon
  salinity dose-response study reporting the metric explicitly (irrigation
  water EC vs. soil ECe) — e.g. the Lucena/Martins or Colla et al. (2006)
  papers behind the review figures.
  - **Needed for:** a firm threshold and yield-decline slope to replace the
    ~2.2 dS/m review figure and resolve the EC-vs-ECe ambiguity (Soil
    salinity) [30].
- [ ] **`watermelon--volunteer-weed`** (Online): a regional weed guide or
  risk assessment that evaluates volunteer dessert *C. lanatus* seedlings (from
  discarded fruit/seed) specifically, as distinct from wild/bitter/citron
  forms.
  - **Needed for:** a sourced weed status for the dessert type itself
    (Invasiveness / biosecurity) [29].

### wet_tropics_mangoes (2026-11-25)

Re-research of the grouped `wet-tropics-mangoes.md` entry (four *Mangifera*
species) against the current checklist. The per-species profiles (`kuini.md`,
`bachang.md`, `binjai.md`, `bambangan.md`) were used as internal source [11];
they confirmed the gaps below rather than closing them.

- [ ] **`wet_tropics_mangoes--flowering-induction`** (Library): a pomology
  study of flowering/fruiting induction in *M. odorata/foetida/caesia/pajang*
  (or wet-tropics *Mangifera* generally).
  - **Needed for:** the photoperiod/seasonal-cue bullet, currently only
    inferred (rainy-season fruiting, non-photoperiodic) [11].
- [ ] **`wet_tropics_mangoes--yield-survey`** (Library): any regional
  production/yield survey giving per-tree or per-hectare figures for these
  species.
  - **Needed for:** replacing the spacing-plus-"thousands of fruits" yield
    estimate (Yield; Estimates) [11].

### quince (2026-11-25)

Re-research of the previously fully-anonymised doc against the current
checklist. Production, chill, salinity, fire-blight and virus-certification
material was added at search-snippet depth; the items below would upgrade it.

- [ ] **`quince--ucdavis-rootstock`** (Online): University of California,
  "Quince as Pear Rootstock" (https://fruitsandnuts.ucdavis.edu/quince-pear-rootstock).
  - **Where:** open web; not opened this pass.
  - **Needed for:** the named-clone vigour figures and the delayed
    (reportedly 8-10 year) pear-on-quince incompatibility timing — also the
    quince side of the outstanding `pear--quince-incompatibility` request
    (Finding 1; Propagation).
- [ ] **`quince--fireblight-breeding`** (Library): the Eastern European
  conference article behind source [9] on breeding fire-blight-resistant
  quince selections (two decades of industry damage; a hybrid population on a
  named rootstock; infection-rate figures).
  - **Needed for:** pinning the specific country and the devastation/recovery
    figures now cited only at abstract depth (Finding 3; Open research
    questions).

### sour_cherry (2026-11-25)

Re-research of the shared `cherry.md` sour-cherry profile against the current
checklist. Production, chill, salinity, leaf-spot, plum-pox and melatonin
material was added at search-snippet depth; the items below would upgrade it.

- [ ] **`sour_cherry--faostat-area`** (Online): FAOSTAT sour-cherry
  harvested-area and yield-per-hectare tables by country (recent years).
  - **Where:** the FAOSTAT crops database (blocks scripted queries).
  - **Needed for:** a directly-sourced world-average sour-cherry yield to
    replace the ~5 t/ha estimate, and to reconcile the Russia-led (~1.6 Mt)
    vs. Turkey-led (700-900 kt) production-ranking conflict (Finding 10;
    Yield; Open research questions) [60].
- [ ] **`sour_cherry--chill-extension`** (Library): a university-extension or
  breeding record giving a firm chilling-hour requirement for 'Montmorency'
  and 'North Star'.
  - **Needed for:** replacing the 600-1,000 hour nursery-snippet range with a
    measured figure (chill bullet in the re-research section) [62].

### sweet_cherry (2026-11-25)

Re-research of the shared `cherry.md` sweet-cherry profile against the current
checklist. Production ranking, chill, photoperiod, elevation, virus/certification,
brown-rot disease profile, invasiveness and melatonin material was added at
search-snippet depth; the items below would upgrade it.

- [ ] **`sweet_cherry--faostat-area`** (Online): FAOSTAT sweet-cherry (not
  combined "cherries") harvested-area and yield-per-hectare tables by country
  (recent years).
  - **Where:** the FAOSTAT crops database (blocks scripted queries); most public
    rankings report combined sweet+sour "cherries" rather than sweet alone.
  - **Needed for:** a directly-sourced world-average sweet-cherry yield to
    replace the ~6 t/ha derivation and the ~9 t/ha Türkiye-area-implied
    cross-check (Finding 10; Yield; Open research questions) [66].
- [ ] **`sweet_cherry--melatonin`** (Library): Xia et al. 2020 (*Molecules*) and
  the Hongdeng/Rainier sweet-cherry melatonin-rhythm study, full texts.
  - **Needed for:** firm ripe-fruit melatonin ng/g values for sweet cherry, to
    replace the ~0.1 ng/g review-table snippet and confirm the contrast with
    tart cherry (composition/health bullet) [72].
- [ ] **`sweet_cherry--chill-extension`** (Library): a university-extension or
  breeding record giving a firm chilling-hour requirement for standard
  sweet-cherry cultivars.
  - **Needed for:** replacing the 800-1,200 hour EcoCrop/snippet range and the
    scattered cultivar units with a measured figure (chill bullet) [67].

### sweet_granadilla (2026-11-25)

Re-research of the `sweet-granadilla.md` profile against the current checklist.
Fusarium-wilt/rootstock, photoperiod, salinity, invasiveness and virus material
was added at search-snippet/database depth; the items below would upgrade it.

- [ ] **`sweet_granadilla--alata-rootstock`** (Library): the INIFAP *Revista
  Mexicana de Ciencias Agrícolas* study evaluating *Passiflora alata* as a
  Fusarium-tolerant rootstock for granadilla, full text.
  - **Needed for:** firm incidence/graft-take figures and field (not just
    greenhouse) performance behind the rootstock-grafting management (Finding 6)
    [12].
- [ ] **`sweet_granadilla--virus-survey`** (Online): a *P. ligularis*-specific
  virus survey (woodiness potyvirus, CMV/SMV/CABMV) from a Colombian or Andean
  programme.
  - **Needed for:** confirming the genus-level virus picture for this species
    rather than relying on analogy (disease/pest profile; Finding 7) [14].
- [ ] **`sweet_granadilla--icbf-composition`** (Online): the Colombian ICBF
  *Tabla de Composición de Alimentos* row for granadilla.
  - **Where:** the ICBF food-composition table (not well indexed to scripts).
  - **Needed for:** a species-specific composition figure to replace the
    analogy-based estimate and the conflicting generic snippets (Composition;
    Open research questions) [15].

### sweet_lemon (2026-11-25)

Re-research of the `sweet-lemon.md` profile (*Citrus limetta* / Palestine sweet
lime) against the current checklist. Rootstock virus-decline, photoperiod/chill,
salinity, cold-hardiness and composition material was added at search-snippet
depth; the items below would upgrade it.

- [ ] **`sweet_lemon--iocv-xyloporosis`** (Library): a modern IOCV / UC
  Riverside review of Palestine sweet lime (*C. limettioides*) rootstock virus
  and viroid behaviour (xyloporosis/cachexia, tristeza, exocortis).
  - **Needed for:** replacing the older conference-paper snippets with current
    recommendations behind Finding 4 and the disease/propagation lines [8].
- [ ] **`sweet_lemon--ifct-composition`** (Online): a clean *C. limetta* row
  from the Indian Food Composition Tables or USDA FoodData Central (not the
  "mosambi" sweet-orange entry).
  - **Needed for:** a species-specific composition figure to replace the
    analogy estimate and the conflated mosambi snippets (Composition; Open
    research questions) [12].
- [ ] **`sweet_lemon--cold-killing-temp`** (Library): a measured cold-hardiness
  / killing-temperature figure for *C. limetta* specifically.
  - **Needed for:** replacing the RHS/zone hardiness-rating databases with a
    measured threshold (Weather response; Finding 5) [10].

### ume (2026-11-25)

Re-research of the `ume.md` profile (*Prunus mume*) against the current
checklist. Plum-pox identity/eradication, photoperiod, salinity and
invasiveness material was added at snippet/report depth; the items below would
upgrade it. (A doc-wide inline-citation pass was also done in the same work, so
all 42 sources are now cited inline.)

- [ ] **`ume--ppv-maff-status`** (Online): the current MAFF / plant-protection
  station status and demarcated-area map for plum pox virus on Japanese apricot.
  - **Where:** Japanese government plant-protection pages (often not script-
    accessible).
  - **Needed for:** confirming the post-2021 surveillance status and residual
    movement restrictions behind Finding 7 [39].
- [ ] **`ume--salt-tolerance`** (Library): a systematic *P. mume* salinity /
  rootstock salt-tolerance study.
  - **Needed for:** a species-specific salt-tolerance threshold to replace the
    *Prunus*-genus analogy (Soil salinity bullet) [42].

### strawberry (2026-11-25)

Re-research of the garden-strawberry profile in the shared `strawberry.md`
against the current checklist. Salinity, viral-decline, certification,
methyl-bromide, invasiveness, elevation and market-window material was added at
search-snippet depth; the items below would upgrade it.

- [ ] **`strawberry--fao29-salt-table`** (Online): FAO Irrigation and Drainage
  Paper 29 (Rev. 1), Table A1.1, the strawberry salt-tolerance row.
  - **Where:** the FAO document repository (the salt-tolerance tables are in
    Paper 29, not the FAO-56 evapotranspiration manual already used as [14]).
  - **Needed for:** confirming the ~1.0 dS/m ECe threshold and ~33%/dS/m slope
    from the primary FAO table rather than secondary USDA-ARS/extension sources
    (Salinity bullet in the re-research section; Open research questions) [18].
- [ ] **`strawberry--cdfa-cert-regs`** (Online): California Code of Regulations,
  Title 3, §§3049-3049.5, plus the CDFA Strawberry Registration and
  Certification Program and Foundation Plant Services nursery documents.
  - **Where:** the CDFA Nursery Services and UC Davis FPS sites (PDFs not opened
    in full this pass).
  - **Needed for:** sourcing the certification, virus-testing, phytosanitary and
    high-elevation runner-nursery specifics directly rather than from search
    snippets (Biosecurity and nursery certification bullet; Open research
    questions) [20][21].

### woodland_strawberry (2026-11-25)

Re-research of the woodland/musk profile in the shared `strawberry.md` against
the current checklist. Photoperiod genetics [24] and invasiveness [22] were
added; salinity, soil biology and yield remain by-analogy. The items below would
upgrade it.

- [ ] **`woodland_strawberry--moschata-reproduction`** (Library): a pomology
  source on *Fragaria moschata* sex expression (dioecy/subdioecy), male-plant
  ratio and flowering season.
  - **Needed for:** firming the musk-strawberry pollination requirement, now
    sourced only as "needs separate males" (Reproduction bullet; schema entry 17)
    [8].
- [ ] **`woodland_strawberry--alpine-yield`** (Library): an alpine (*F. vesca* f.
  *semperflorens*) production trial giving per-plant or per-area yield and berry
  weight.
  - **Needed for:** replacing the per-plant-per-week-times-density yield estimate,
    among the weakest in the entry (Yield; Estimates) [12].

### yellow_pitaya (2026-11-25)

Re-research of the `yellow-pitaya.md` profile (*Selenicereus megalanthus*)
against the current checklist. Photoperiod, salinity, weather-response and
invasiveness [10] lines were added and the profile was given full inline
citations; the items below would upgrade the snippet-depth additions.

- [ ] **`yellow_pitaya--plantpono-wra`** (Online): the PlantPono / Hawaii
  Pacific Weed Risk Assessment PDF for *S. megalanthus* (final score not shown in
  the snippet).
  - **Needed for:** a firm weed-risk score to anchor the Invasiveness/biosecurity
    bullet, now resting on "naturalised but not a serious weed" [10].
- [ ] **`yellow_pitaya--cactus-virus`** (Library): a virology source naming the
  cactus virus carried in *S. megalanthus* cutting material (likely cactus virus
  X).
  - **Needed for:** naming the clonal/viral-degeneration pathogen behind the Soil
    biology and Propagation bullets [1].

### artocarpus_mutabilis (2026-11-25)

First research of the wild Bornean sister species of marang (pingan /
tonggom-tonggom), after it passed its gate check. Only snippet/abstract-level
material was readable; the full texts below hold almost all the species-specific
data.

- [ ] **`artocarpus_mutabilis--telopea-2026`** (Online): Ruslan, [N.A.], Gardner,
  E.M. and Ahmad Puad, A.S. (2026), "Comparative leaf anatomy between two sister
  species: *Artocarpus odoratissimus* (Lumok) and *A. mutabilis* (Pingan) in
  Sarawak," *Telopea* 30:25-34 (Sydney Open Journals, openjournals.library.sydney.edu.au/TEL/article/view/21732).
  - **Needed for:** the anatomical measurements, habitat/ecology and any range or
    phenology detail for *A. mutabilis* specifically (Climate zones; Findings 2-3)
    [2].
- [ ] **`artocarpus_mutabilis--gardner-2022`** (Library): Gardner, E.M. and others
  (2022), "Engagement with indigenous people preserves local knowledge and
  biodiversity alike," *Current Biology* 32(11):R511-R512,
  doi:10.1016/j.cub.2022.04.062.
  - **Needed for:** the complete diagnostic character set separating pingan from
    lumok (Finding 3; Naming) [1].

### azarole (2026-11-25)

First research of the `azarole.md` profile (*Crataegus azarolus*, the
"Mediterranean medlar") after it passed its gate check. Only snippet-level
material was readable; the items below would firm up composition, pomology and
propagation, which are the best-sourced parts of a thinly-documented crop.

- [ ] **`azarole--bahri-sahloul-2009`** (Library): Bahri-Sahloul, R. and others
  (2009), "Chemical characterisation of *Crataegus azarolus* L. fruit from 14
  genotypes found in Tunisia," *Journal of Horticultural Science and
  Biotechnology* 84:23-28.
  - **Needed for:** the full fruit-composition dataset (sugars, vitamin C,
    phenols, minerals) behind the Composition bullet [6].
- [ ] **`azarole--bignami-2003`** (Library): Bignami, C. and others (2003),
  evaluation of azarole accessions, *Acta Horticulturae* 597.
  - **Needed for:** the Italian accession pomology and chemistry (GHI4/GHI7,
    sucrose, polyphenols) behind Finding 2 and Cultivars [7].
- [ ] **`azarole--sjar-rootstocks-2022`** (Online): the 2022 *Spanish Journal of
  Agricultural Research* clonal-rootstock study for hawthorn
  (sjar.revistas.csic.es/index.php/sjar/article/view/19567).
  - **Needed for:** rootstock performance (apple/pear/quince clonal stocks) behind
    Finding 3 and Propagation [4].
- [ ] **`azarole--invitro-germination-2025`** (Online): the 2025 in-vitro
  germination study (ojs.uomosul.edu.iq Mesopotamia agricultural journal).
  - **Needed for:** the dormancy-breaking / in-vitro propagation detail behind
    Finding 3 [5].

### button_mangosteen (2026-11-25)

First research of the `button-mangosteen.md` profile (*Garcinia prainiana*,
cherapu) after it passed its gate check. Only snippet-level web material was
readable, and composition, fruiting season and yield are entirely unsourced.

- [ ] **`button_mangosteen--mybis-nparks`** (Online): the full Malaysian
  Biodiversity Information System (MyBIS, mybis.gov.my/art/275) and Singapore
  NParks FloraFaunaWeb (flora/4/2/4211) species pages.
  - **Needed for:** firmer range, altitude, dioecy, hand-pollination and bearing-age
    detail behind Findings 1-2 [3][4].
- [ ] **`button_mangosteen--malaysian-horticulture`** (Library): Malaysian
  forestry / underutilised-fruit horticultural literature on cherapu (*G.
  prainiana*).
  - **Needed for:** the still-missing fruit composition, fruiting season, per-tree
    yield, and any grafting/sex-ratio planting practice (Composition, Yield,
    Open questions).

### charichuelo (2026-11-26)

First research of the `charichuelo.md` profile (*Garcinia madruno*, the New World
mangosteen) after it passed its gate check. Only snippet-level web material was
readable; composition, fruiting season and yield are entirely unsourced, and the
species boundary is itself unsettled.

- [ ] **`charichuelo--madruno-complex-2024`** (Online): the 2024 Brazilian study
  delimiting the *Garcinia madruno* species complex and describing three new
  Amazonian species (SciELO, *Acta Botanica Brasilica*,
  scielo.br/j/abb/a/cGN4RBXZTRHrZP7hQHj6Bgs).
  - **Needed for:** which traits, range and uses belong to *G. madruno* s.s. versus
    the Amazonian segregates (Naming; Finding 2) [5].
- [ ] **`charichuelo--neotropical-horticulture`** (Library): Neotropical
  underutilised-fruit / agroforestry literature on charichuelo / madroño (*G.
  madruno*).
  - **Needed for:** the still-missing fruit composition, fruiting season, per-tree
    yield, seed-handling and sex-ratio planting practice (Composition, Yield,
    Open questions).

### garcinia_dulcis (2026-11-26)

First research of the `garcinia-dulcis.md` profile (*Garcinia dulcis*, mundu)
after it passed its gate check. Only snippet-level web material was readable; the
sexual system, fruit composition, bearing age and harvest calendar are all
unsourced.

- [ ] **`garcinia_dulcis--prosea-entry`** (Library): the PROSEA "Edible fruits and
  nuts" entry for *Garcinia dulcis* (prosea.prota4u.org/view.aspx?id=1508, cited
  via ILRI).
  - **Needed for:** fruit detail, uses, composition and any agronomy behind
    Finding 1 [2].
- [ ] **`garcinia_dulcis--ecocrop-agroforestry`** (Online): the FAO EcoCrop record
  (ecocrop.fao.org id 2302) and the World Agroforestry species profile.
  - **Needed for:** the climate envelope, soils and management detail behind the
    Climate zones bullet [3].
- [ ] **`garcinia_dulcis--flora-java-nparks`** (Online): the Flora of Java and the
  full NParks FloraFaunaWeb pages.
  - **Needed for:** the still-unconfirmed sexual system (dioecious vs monoecious),
    flowering and propagation detail (Finding 3; Pollination) [4].

### chinese_quince (2026-11-26)

First research of the `chinese-quince.md` profile (*Pseudocydonia sinensis*)
after it passed its gate check as its own monotypic genus. Only snippet-level
web material was readable; no quantitative agronomy (yield, water use, labour,
production, first-bearing age, storage regime, cultivars) was found, and several
findings rest on weak single sources.

- [ ] **`chinese_quince--east-asian-horticulture`** (Library): Chinese, Korean
  or Japanese horticultural / pomology sources on *Pseudocydonia sinensis*
  (木瓜 / 모과 / 花梨) cultivation.
  - **Needed for:** yield, production, first-bearing age, propagation beyond
    seed, cultivar names, storage regime — all currently "Not sourced." [1][2].
- [ ] **`chinese_quince--reproductive-biology`** (Online): a botanical/extension
  source on flowering and self-fertility.
  - **Needed for:** whether it is self-fertile like *Cydonia* and its pollination
    mechanism (Pollination bullet, unsourced) [1].
- [ ] **`chinese_quince--frost-bletting`** (Online): an extension-grade source on
  fruit softening / astringency loss after frost.
  - **Needed for:** confirming the weakly-sourced bletting-like effect; if real it
    joins schema Entry 41 alongside `quince`/`medlar` (Edibility; Open questions) [2].
- [ ] **`chinese_quince--influenza-polyphenol-fulltext`** (Library): full text of
  the 2005 *J. Agric. Food Chem.* and 2008 *J. Ethnopharmacol.* fruit-phenolic
  studies.
  - **Needed for:** firming the procyanidin/anti-influenza detail now read only at
    abstract depth (Finding 2) [4].

### garcinia_intermedia (2026-11-26)

First research of the `garcinia-intermedia.md` profile (*Garcinia intermedia*,
lemon drop mangosteen) after it passed its gate check. Only snippet/abstract-level
web material was readable; the sex system, bearing age, apomixis and all
quantitative agronomy are unresolved, and several sources conflict.

- [ ] **`garcinia_intermedia--chapingo-review-2022`** (Library): full text of
  Andrés-Agustín, Cruz-Castillo & Bautista-Villegas (2022), "*Garcinia
  intermedia*, a little-known fruit tree in the American tropics," *Revista
  Chapingo Serie Horticultura* (doi 10.5154/r.rchsh.2021.03.005).
  - **Needed for:** horticulture, propagation, antioxidant data and the native
    range — read only at abstract depth (Findings 1, 4) [4].
- [ ] **`garcinia_intermedia--sex-system`** (Online): a botanical/floral source
  resolving dioecious vs bisexual flowers.
  - **Needed for:** the contradicted sex system (NParks "bisexual" vs the weed-risk
    PDF "dioecious"); decides orchard sex management and Entry 3 fit (Finding 3) [1][3].
- [ ] **`garcinia_intermedia--bearing-apomixis`** (Online): a rare-fruit/pomology
  source on first-fruiting age and seed fidelity (nucellar/apomictic?).
  - **Needed for:** confirming the ~2-3-year precocity claim and whether seed comes
    true (Finding 2; Propagation) [1][2].

### isau (2026-11-26)

First research of the `isau.md` profile (the Sarawak *isau* race of *Dimocarpus
longan* subsp. *malesianus*) after it passed its gate check as a semi-wild fruit
under active domestication. The key primary source could not be opened, and
every quantitative figure is snippet-level.

- [ ] **`isau--upm-bintulu-1988-fulltext`** (Library): the full text of Wong,
  Ibrahim Yusof, Pearce & Alau Tayan (1988), "ISAU — A potential tropical longan
  of Sarawak," UPM Bintulu (open-access copy at core.ac.uk/download/153827606.pdf
  returned HTTP 403 this pass).
  - **Needed for:** the actual Brix, vitamin C, calcium and iron values and the
    fruit/aril weights now cited only at snippet depth (Findings 1, 4) [1].
- [ ] **`isau--unimas-propagation-theses`** (Library): the 2006 cuttings thesis
  and the 2007 Kho Swee Ling conventional/in-vitro thesis (UNIMAS repository).
  - **Needed for:** full rooting/tissue-culture/inarching results and the
    true-to-type bottleneck detail (Finding 3) [3].
- [ ] **`isau--current-domestication-status`** (Online): a recent Sarawak
  agriculture/extension source.
  - **Needed for:** how far isau has moved into planted cultivation since the
    1986-2007 programme, and whether the planting-material scarcity is solved
    (Open questions) [3][4].

### peluntan (2026-11-27)

First research of the `peluntan.md` profile (*Artocarpus sericicarpus*, tarap
bulu) after it passed its gate check. Only snippet-level web material was
readable; bearing age, yield, season and composition are all unsourced.

- [ ] **`peluntan--prosea-lim-fulltext`** (Library): the full PROSEA
  *A. sericicarpus* entry and Lim, *Edible Medicinal and Non-Medicinal Plants*
  (2012) chapter on the species.
  - **Needed for:** composition, bearing age, yield, season and uses now cited
    only at snippet depth (Findings 1-3) [1][5].
- [ ] **`peluntan--pulp-quality`** (Online): a Sabah/Sarawak pomology or wild-
  fruit source resolving the pulp-thickness-vs-flavour conflict.
  - **Needed for:** whether peluntan is genuinely a better fruit than marang or
    just better-flavoured with thinner flesh (Finding 1; Open questions) [1][3].
- [ ] **`peluntan--propagation-season`** (Online): a horticultural source on
  bearing age, fruiting season and propagation beyond seed.
  - **Needed for:** the Days-to-bearing, Harvest-window and Propagation bullets
    (all unsourced or seed-only) [4][5].

### mountain_tarap (2026-11-27)

First research of the `mountain-tarap.md` profile (*Artocarpus sarawakensis*,
mountain tarap; cropID renamed from `pingan` 2026-11-27) after it passed its
gate check. A rare, little-studied Sarawak endemic; almost all agronomy is
unsourced.

- [ ] **`mountain_tarap--prosea-jarrett-floramalesiana`** (Library): the full
  PROSEA *A. sarawakensis* entry, Jarrett's *Artocarpus* revision (Blumea,
  1975), and the Flora Malesiana treatment.
  - **Needed for:** range (resolving the Sarawak-endemic vs Riau/Sumatra
    conflict), fruit/seed detail, and any agronomy (Findings 1-3; most
    Agronomic-data bullets are "Not sourced.") [1][2].
- [ ] **`mountain_tarap--seed-and-bearing`** (Online): a Sabah/Sarawak
  ethnobotany or pomology source on seed edibility, bearing age and season.
  - **Needed for:** the unsourced seed-use, Days-to-bearing and harvest-window
    bullets [1][5].
- [x] **CropID rename — done (2026-11-27).** `pingan` (*A. sarawakensis*)
  collided with the Iban "pingan" that Gardner et al. (2022) assign to
  *A. mutabilis* (`artocarpus_mutabilis`); the row was renamed `pingan` →
  `mountain_tarap`, the file moved to `mountain-tarap.md`, and the cross-links
  in `marang.md`, `artocarpus-mutabilis.md` and `fruit-status.md` updated.

### rangpur_lime (2026-11-27)

First research of the `rangpur-lime.md` profile (*Citrus* × *limonia*) after it
passed its gate check. Rich on uses and rootstock role, but fruit composition,
hardiness and current rootstock-share figures are snippet-level or unsourced.

- [ ] **`rangpur_lime--ucr-cvc-fulltext`** (Online): the full UC Riverside
  Citrus Variety Collection entries for *C. limonia*.
  - **Needed for:** authoritative parentage, botanical description and seed
    (polyembryony) detail (Naming; Propagation) [2].
- [ ] **`rangpur_lime--brazil-rootstock-fulltext`** (Library): full text of the
  Scielo/Embrapa/USP limão-cravo rootstock trials.
  - **Needed for:** quantified drought/CTV performance, scion-yield figures and
    the current displacement by citrandarin/'Cleopatra' hybrids (Findings 2-3)
    [3].
- [ ] **`rangpur_lime--fruit-composition-hardiness`** (Online): a pomology
  source on Brix/acidity, juice yield, cold hardiness and harvest months.
  - **Needed for:** the unsourced Composition, Climate-zones and Harvest-window
    bullets [1][5].

### service_tree (2026-11-27)

First research of the `service-tree.md` profile (*Sorbus domestica*) after it
passed its gate check. Good on uses and bletting, but fruit composition, bearing
age and the apple-wine proportions are weakly sourced or conflicting.

- [ ] **`service_tree--euforgen-atlas-fulltext`** (Library): the EUFORGEN
  technical guidelines and the European Atlas of Forest Tree Species chapter.
  - **Needed for:** range, conservation status, bearing age and timber detail
    (Findings 3-4) [2].
- [ ] **`service_tree--speierling-cider`** (Library): an authoritative German
  cider/pomology source on Speierling Apfelwein.
  - **Needed for:** firming the service:apple blend proportions now resting on a
    forum post, and the tannin/clarification function (Finding 2; new schema
    Entry 71) [3].
- [ ] **`service_tree--fruit-composition`** (Online): a pomology source on sorb
  tannin content, Brix/acidity and bletted-flesh nutrition.
  - **Needed for:** the unsourced Composition bullet (medlar's figures are not
    transferable) [1].

### shiikuwasha (2026-11-27)

First research of the `shiikuwasha.md` profile (*Citrus depressa*) after it
passed its gate check. Rich on uses, harvest staging and PMF chemistry, but
agronomy (yield, bearing age) and per-landrace composition are thin.

- [ ] **`shiikuwasha--okinawa-arc-breeding`** (Library): the Okinawa
  Agricultural Research Center material and the *Breeding Science* (2016)
  landrace study.
  - **Needed for:** bearing age, yield, the landrace set and per-landrace
    composition/PMF figures (Finding 3; Cultivars) [4].
- [ ] **`shiikuwasha--pmf-clinical`** (Library): human-trial reviews of
  nobiletin/PMF (e.g. the cognitive and metabolic reviews).
  - **Needed for:** firming the health claims beyond animal/cell models, and the
    (currently unestablished) Okinawan-longevity link (Finding 2) [3].
- [ ] **`shiikuwasha--harvest-calendar`** (Online): a horticultural source
  reconciling the differing harvest-window dates (Jun-Aug vs Aug-Feb).
  - **Needed for:** the Harvest-stages bullet and Finding 1's maturity windows
    [2].

### sudachi (2026-11-27)

First research of the `sudachi.md` profile (*Citrus sudachi*) after it passed
its gate check. Strong on place/GI, supply systems and the namesake flavonoid,
but agronomy (yield, bearing age) and quantitative composition are thin.

- [ ] **`sudachi--tokushima-gi-spec`** (Library): the full Tokushima Sudachi GI
  product specification (MAFF GI #129 / UK register).
  - **Needed for:** firming the production figures, any juice-content/size
    shipping standard, and the cultivation-method rules (Finding 2) [2].
- [ ] **`sudachi--composition`** (Online): a quantitative juice-composition
  source (citric/malic acid, Brix, vitamin C).
  - **Needed for:** the Composition bullet, currently only qualitative [1][3].
- [ ] **`sudachi--sudachitin-clinical`** (Library): the human hyperlipidemia /
  pharmacology studies on sudachitin.
  - **Needed for:** grounding the health claim beyond the animal/model work
    (Finding 3) [3].

### tachibana (2026-11-27)

First research of the `tachibana.md` profile (*Citrus tachibana*) after it
passed its gate check as a cultural/ornamental heritage citrus. Strong on
genetics, symbolism and ornamental use; thin on fruit agronomy (which matters
little, as it is not a fruit crop) and on formal conservation status.

- [ ] **`tachibana--redlist-status`** (Online): the Japanese Red List / Ministry
  of Environment or prefectural listing for wild *C. tachibana*.
  - **Needed for:** the Invasiveness/biosecurity and conservation notes, left
    unconfirmed (Finding 2) [2].
- [ ] **`tachibana--genome-2021`** (Library): the 2021 *Nature Communications*
  citrus genome and the Heda-population diversity study.
  - **Needed for:** firming the *C. ryukyuensis* × mainland-mandarin origin and
    the polyembryony/clonal-maintenance point (Finding 2) [2].
- [ ] **`tachibana--revival-commerce`** (Online): the "resurrecting tachibana"
  culinary/commercial revival and any current ornamental-nursery scale.
  - **Needed for:** quantifying the cultivation/use footprint and any food
    revival (Findings 1, 3) [1][3].

### yuzu (2026-11-27)

First research of the `yuzu.md` profile (*Citrus junos*) after it passed its
gate check as the flagship of the Japanese sour-citrus group. Strong on
identity, production, uses and the cold-hardiness/thorn traits; thin on
quantitative agronomy and composition.

- [ ] **`yuzu--gi-specs`** (Library): the Kito and Monobe yuzu GI product
  specifications in full (MAFF register).
  - **Needed for:** firming production figures, the harvest calendar, and the
    thorn/precooling handling detail (Finding 2; Entry 72) [2].
- [ ] **`yuzu--composition-oil`** (Online): quantitative juice composition and
  peel/seed essential-oil and seed-oil data.
  - **Needed for:** the Composition bullet and the cosmetics/seed-oil chain
    (Finding 3) [1][3].
- [ ] **`yuzu--bearing-yield`** (Online): grafted bearing age and per-tree/
  per-hectare yield.
  - **Needed for:** the Days-to-bearing and Yield bullets, currently proverbial/
    national-only (Finding 2) [2].

### tangelo (2026-11-27, now researched)

First research of `tangelo.md` (*Citrus* × *tangelo*) after it passed its gate
check on distinct pollination biology. Strong on the pollination/seed-set story
and the Minneola/Orlando cultivars; thin on yield, water use and the Ugli/other
hybrids.

- [ ] **`tangelo--ufifas-minneola`** (Library): UF/IFAS CH072 (Minneola) and the
  pollenizer-planting sheets in full.
  - **Needed for:** firming the seed-set figures, pollenizer layout and GA₃ use
    (Finding 2; Entry 18) [1].
- [ ] **`tangelo--ufifas-lee`** (Online): HS172/CH080, Lee Citrus Hybrid.
- [ ] **`tangelo--ufifas-nova`** (Online): HS177/CH076, Nova Tangelo.
  - **Needed for:** the other named tangelo hybrids (Cultivars) [1].
- [ ] **`tangelo--ugli`** (Online): parentage, cultivation and harvest of the
  'Ugli'/Jamaican tangelo.
  - **Needed for:** the Cultivars bullet and Finding 1, currently thin [2].
- [ ] **`tangelo--grapefruit-interaction`** (Online): whether tangelos carry the
  grapefruit furanocoumarin drug-interaction.
  - **Needed for:** the Hazards note, currently inferred from the parent [2].

### rice_sake (2026-12-18)

First research of `rice-sake.md` (sake-brewing rice, *shuzo kotekimai*), promoted from `PROPOSED` after the
distinctiveness gate passed. Strong on the white-core and low-protein grain type, lodging, the cultivar shares
and Omachi, price and heat effects in Hyogo, and the Arkansas crop; every source was read at search-snippet depth
only, and yield by region, planted area, the grading rules and the sake mass balance were not reached.

- [ ] **`rice_sake--maff-brewing-rice-statistics`** (Online): planted area (ha), paddy yield (kg/10 a) and
  inspected tonnage by cultivar and prefecture for brewing rice, on one basis with total rice used for sake.
  - **Where:** MAFF "sake-brewing rice demand survey" pages and inspection results (maff.go.jp, brewing brown rice
    class); Hyogo Prefecture and JA Zen-Noh Hyogo Yamada Nishiki statistics.
  - **Needed for:** the Yield bullet, Finding 4 and the 29.6 kt against 180-250 kt conflict.
- [ ] **`rice_sake--inspection-grade-rules`** (Open): the legal grade criteria for brewing brown rice, the
  "specified rice" designation of cultivars, and any Hyogo district grading.
  - **Keywords:** 醸造用玄米 品位区分; 酒造好適米 特定米穀 指定; 特A地区 山田錦 兵庫県.
  - **Needs:** Finding 6 and Finding 5 say the class is graded but give no criteria.
- [ ] **`rice_sake--sake-mass-balance`** (Open): sake litres per 100 kg of polished rice by grade, sake lees mass
  per 100 kg, polishing by-product mass and uses, and the spoilage limits for soaked, steamed and koji rice.
  - **Keywords:** 酒粕歩合 白米 100kg 清酒 収量; 精米副産物 米ぬか 酒造; 蒸米 放冷 時間 麹室.
  - **Needs:** Finding 6 has one informal and one patent-style figure on different bases, and no deadlines.
    Supersedes the sake part of `rice_japonica--sake-rice-agronomy`.
- [ ] **`rice_sake--nitrogen-and-white-core`** (Open): the field recipe for low grain protein (nitrogen rate and
  timing) and how heat at filling changes the white-core rate in Yamada Nishiki.
  - **Keywords:** 山田錦 施肥 タンパク質含量 心白発現率 高温; sake rice grain protein nitrogen topdressing.
  - **Needs:** Findings 1 and 2 state the traits but not the field levers.
- [ ] **`rice_sake--cultivar-pedigrees`** (Library): pedigrees of Yamada Nishiki, Gohyakumangoku and Miyama Nishiki
  and the share of sake rice with Omachi ancestry.
  - **Where:** Japanese breeding-history monographs and the NARO plant genetic resources database (gene.affrc.go.jp).
  - **Needs:** the 60% Omachi claim is one trade source.

### rice_risotto (2026-12-18)

First research of `rice-risotto.md` (Italian long-A risotto rice: Arborio, Carnaroli), promoted from `PROPOSED`
after the distinctiveness gate passed. Strong on the white-belly grain trait, the Po-valley paddy system, EU
milling benchmarks and protected names; every source was read at search-snippet depth only, and variety-specific
yield, amylose, subgroup placement, ageing and the mass balance were not reached.

- [ ] **`rice_risotto--ente-risi-variety-data`** (Online): variety-level area, yield, heading date, height and
  lodging for Carnaroli, Arborio, Baldo and Roma, and their pedigrees.
  - **Where:** Ente Nazionale Risi (enterisi.it) variety registry, *RiceNews* and the Castello d'Agogna research
    centre variety trials.
  - **Needed for:** the Yield, Cultivars and Days-to-bearing lines and Finding 3.
- [ ] **`rice_risotto--amylose-and-gelatinisation`** (Open): measured amylose, gelatinisation temperature and
  cooking-quality values for Arborio, Carnaroli, Baldo and Roma on one method.
  - **Keywords:** Simonelli physicochemical Italian rice varieties amylose; Carnaroli Arborio amylose apparent; risotto
    rice RVA gelatinisation.
  - **Needs:** Finding 2 has sources that disagree by a factor of two for Arborio.
- [ ] **`rice_risotto--genomic-subgroup`** (Open): whether Arborio and Carnaroli fall in temperate or tropical
  japonica in a genome-wide panel.
  - **Keywords:** Italian rice germplasm population structure temperate japonica; Arborio Carnaroli SNP panel.
  - **Needs:** the Naming and scope subgroup, currently an inference.
- [ ] **`rice_risotto--ageing-study`** (Open): independent measurements of how silo ageing changes cooking quality
  and the commercial ageing period.
  - **Keywords:** aged rice storage starch pasting cooking quality Carnaroli; riso invecchiato.
  - **Needs:** Finding 6 rests on seller claims only.
- [ ] **`rice_risotto--milling-mass-balance`** (Open): husk, bran, broken-grain and head-rice fractions from
  paddy to *superfino* by variety, and the spoilage limits for paddy, milled and cooked rice.
  - **Keywords:** resa alla lavorazione riso risone Carnaroli; Italian rice mill by-products bran broken.
  - **Needs:** Finding 5 and the Chain have only an EU benchmark.

### rice_bomba (2026-12-18)

First research of `rice-bomba.md` (Spanish pearled white-core paella rice), promoted from `PROPOSED` after the distinctiveness
gate passed. Strong on the blast and yield penalty (a 2019-2020 Ebro Delta trial preprint and the 2024 national farm-network
report), the Calasparra dossier and the Valencia DO table. The Calasparra dossier is an old scanned registration document, the
tables of the 2023 *Agronomy* paper were images, and two pages (the EU-rules news item and the Research Square page) gave
no usable text through the page fetcher; the trial preprint was read from its PDF.

- [ ] **`rice_bomba--serrat-2024-supplement`** (Online): Serrat, Manikan, Palma-Guillen, Perez-Mendez, Nadal and Nogues, "Rice
  cultivars and non-synthetic phytosanitaries screening for rice blast control in Ebro Delta", Research Square preprint
  (2024), DOI 10.21203/rs.3.rs-4862110/v1, supplementary tables 1-4 (blast incidence, severity and failed panicles by
  cultivar and treatment), or the peer-reviewed version if one exists.
  - **Where:** https://www.researchsquare.com/article/rs-4862110/v1 (the article page shows only a title to scripts; the PDF
    was readable but its supplementary material is not in it).
  - **Needed for:** Finding 3 and Hazards (per-treatment values; cultivar heights and heading dates if tabulated).
- [ ] **`rice_bomba--serrat-2023-tables`** (Online): Serrat, Moysset, Ferreres and Nogues, "Dissecting Rice Pearl Character, an
  Important Added Value in High-Quality Temperate Mediterranean Japonica Cultivars", *Agronomy* 13(1):151 (2023).
  - **Where:** https://www.mdpi.com/2073-4395/13/1/151/pdf (the tables and figures are images in the HTML page).
  - **Needed for:** verified grain dimensions, pearl percentages, the amylose values of Figure 4 and the storage-protein
    table (Findings 1 and 2; those numbers are currently unverified).
- [ ] **`rice_bomba--eu-fungicide-rules`** (Online): the news item "Spain's paella rice could 'disappear', say farmers angry at EU
  rules" and the underlying EU decision on the rice fungicide named in it.
  - **Where:** the marketscreener.com copy (page returned no text) or the original wire-service story; the EU pesticide
    database for the active-substance decision.
  - **Needed for:** Hazards (blast control) and the legal-limit line; the doc currently has only a 2022 secondary quote.
- [ ] **`rice_bomba--calasparra-specification`** (Online): the current Calasparra DO specification or EU single document
  (Bomba and Balilla x Sollana, with area, yield limit, seed rules and the grain values).
  - **Where:** the Calasparra Consejo Regulador website and the EU geographical-indications register (eAmbrosia).
  - **Needed for:** Findings 5 and 6; the dossier read is an old scanned registration document, and the 49% milling figure
    has not been re-checked.
- [ ] **`rice_bomba--valencia-and-delta-specifications`** (Online): the specifications and quality tables of the Arroz de Valencia
  and Arroz del Delta del Ebro DOs.
  - **Where:** the two Consejos Reguladores and the eAmbrosia register.
  - **Needed for:** the Bomba milling and grain table (read only through a directory page) and the Delta's Bomba rules.
- [ ] **`rice_bomba--carreres-1986-pineiro-2000`** (Library): Carreres and co-authors (1986) and Pineiro and co-authors (2000) on
  the blast susceptibility of Spanish rice cultivars, as cited by the 2024 trial.
  - **Where:** full citations are in the reference list of the 2024 preprint; Spanish agricultural-research periodicals.
  - **Needed for:** whether the Bomba blast ranking is a long-standing result and by how much.
- [ ] **`rice_bomba--franquet-origin`** (Library): Franquet i Bernis (2004), the Catalan work cited by the Spanish encyclopedia for
  Bomba's Indian origin; and rice-station (Sueca) records on Bomba selection.
  - **Where:** the Catalan rice-growing monograph cited in the Spanish Wikipedia article "Arroz bomba"; Estacion Arrocera de Sueca
    bulletins.
  - **Needed for:** Finding 7 (origin; the 1913 and 1929 dates are unverified blog claims).
- [ ] **`rice_bomba--plant-traits`** (Open): height, lodging score, tillering and days to heading and maturity of Bomba against
  Montsianell, J. Sendra and Guara.
  - **Keywords:** arroz Bomba altura planta encamado macollamiento espigado dias; Montsianell J. Sendra ensayo varietal Delta
    del Ebro; IRTA Amposta cultivar trial.
  - **Needs:** the Days-to-bearing, Weather response and Hazards (lodging) lines, now resting on a lifestyle article.
- [ ] **`rice_bomba--area-and-yield-series`** (Open): planted area of Bomba by district (Albufera, Ebro Delta, Calasparra, Pals) and
  yield by season.
  - **Keywords:** superficie arroz Bomba hectareas campana; rendimiento arroz Bomba Albufera kg/ha; Camara Arrossera del Montsia.
  - **Needs:** Findings 4 and 6; the only yield figures are one model farm, one trial and one monitoring sample.
- [ ] **`rice_bomba--amylose-and-absorption`** (Open): Bomba amylose and measured water-to-rice ratio, on one method.
  - **Keywords:** Bomba rice amylose content apparent; arroz Bomba absorcion agua relacion cocción; Spanish rice varieties
    physicochemical.
  - **Needs:** Finding 2; 24.9% against "about a third" for amylose, and a ratio that is attached to another variety.
- [ ] **`rice_bomba--milling-mass-balance`** (Open): husk, bran, broken-grain and head-rice fractions from paddy for Bomba, and the
  spoilage limits for paddy, milled and cooked rice.
  - **Keywords:** rendimiento molinero arroz Bomba enteros partidos; Bomba rice milling yield head rice.
  - **Needs:** Finding 5 and the Chain; two totals (72.1% and 49%) disagree.
- [ ] **`rice_bomba--seed-system`** (Open): how Bomba seed is multiplied and certified, given that it is a free-licence traditional
  cultivar, and whether it is true to type.
  - **Keywords:** semilla arroz Bomba certificada pureza varietal; cooperativa productores semillas arroz.
  - **Needs:** Propagation and Finding 7.

### rice_glutinous_black (2026-12-18)

- [ ] **`rice_glutinous_black--thai-black-glutinous-trial`** (Online): the multi-year, multi-site trial of 25 black and 2 white
  glutinous genotypes in eight Thai farmers' fields (2011-2012), published in a Turkish journal (dergipark.org.tr, article file
  158980), and the Thai agricultural paper at li01.tci-thaijo.org (article 251288).
  - **Where:** the two journal sites named; both were seen only as search results.
  - **Needed for:** Finding 5 and the Yield line (black against white glutinous yield, gamma-oryzanol).
- [ ] **`rice_glutinous_black--oikawa-2015`** (Online): Oikawa, Maeda, Oguchi and others, "The birth of a black rice gene and its
  local spread by introgression," *Plant Cell* 27(9):2401-2414 (2015), with its supplementary haplotype tables.
  - **Where:** the *Plant Cell* page or its PMC copy.
  - **Needed for:** Finding 1 (which groups carry *Kala4*, and the reported spread).
- [ ] **`rice_glutinous_black--heat-and-pigment`** (Online): "Anthocyanin Accumulation in Black Kernel Mutant Rice and its
  Contribution to ROS Detoxification in Response to High Temperature at the Filling Stage," *Antioxidants* 8(11):510 (2019),
  PMC6912731.
  - **Where:** https://pmc.ncbi.nlm.nih.gov/articles/PMC6912731/
  - **Needed for:** Finding 4 (direction and size of the heat effect on pigment).
- [ ] **`rice_glutinous_black--pericarp-dominance`** (Open): whether purple or black pericarp is dominant in F1 seed and how it
  segregates with *Wx* (waxy).
  - **Keywords:** purple pericarp inheritance Pp Pb dominant F1 F2 segregation waxy glutinous black rice; black glutinous rice
    breeding F2 amylose anthocyanin.
  - **Needs:** the Pollination line and the seed-purity hazard: which off-type shows when pollen from a white or non-waxy rice
    reaches a black glutinous crop, and whether the two traits assort independently.
- [ ] **`rice_glutinous_black--soak-steam-pigment-retention`** (Open): anthocyanin retained after the glutinous soak (water kept
  or discarded) and the steam, for a black *glutinous* cultivar, and in cooked storage.
  - **Keywords:** black glutinous rice soaking steaming anthocyanin retention; purple glutinous rice cooking anthocyanin loss
    soak water.
  - **Needs:** Finding 3 and the Chain; the figures read are for non-glutinous rice, and the soak step is compulsory for
    glutinous rice.
- [ ] **`rice_glutinous_black--processing-mass-balances`** (Open): cooked-to-raw ratio, porridge and tape yields, wine volume per
  kg of black glutinous rice, bran fraction and anthocyanin extraction yield per kg of bran, and spoilage deadlines.
  - **Keywords:** black glutinous rice wine yield litres per kg; tape ketan hitam yield; black rice bran anthocyanin extraction
    yield per kg.
  - **Needs:** the Chains (yield not sourced on each) and the 10% / 14% / 20% fractions, which have no stated basis.
- [ ] **`rice_glutinous_black--area-and-production`** (Open): area, production and price of black glutinous rice by country
  (Thailand, China, Indonesia, Vietnam, Laos), and whether black glutinous cultivars have a cultivar list.
  - **Keywords:** black glutinous rice production area tonnes Thailand Yunnan Vietnam nep cam; ketan hitam varieties release.
  - **Needs:** Finding 6 (the 62% claim is one weak source) and the Cultivars line.

### rice_pigmented (2026-12-18)

- [ ] **`rice_pigmented--weedy-rice-legal-status`** (Online): whether weedy (red) rice is a listed noxious weed or quarantine
  pest in Italy, the EU, Malaysia and the US, and the seed-lot tolerance.
  - **Keywords:** weedy rice noxious weed list Italy EU seed certification tolerance red rice; Malaysia padi angin regulation.
  - **Needs:** Finding 4 and the invasiveness line (no listing found).
- [ ] **`rice_pigmented--red-bran-milling-curve`** (Library): pigment (proanthocyanidin) and mass retained by degree of milling for
  red bran, hulling and semi-milling yields, head-rice fraction.
  - **Keywords:** red rice proanthocyanidin degree of milling retention; red rice milling yield head rice; Bhutan red rice semi-milled.
  - **Needs:** Finding 2, Estimate E7 and the Chains (the curve read is for black rice).
- [ ] **`rice_pigmented--njavara-colour-yield`** (Online): Njavara kernel pericarp colour, yield per ha, and the rice per Navarakizhi treatment.
  - **Keywords:** Njavara rice pericarp colour red; Njavara yield kg per hectare; Navarakizhi rice quantity.
  - **Needs:** Finding 9 and whether `rice_njavara` belongs in this row.
- [ ] **`rice_pigmented--bhutan-elevation-cultivars`** (Library): elevation range, cultivars and yields of Bhutan red rice, from the National Biodiversity Centre or the Department of Agriculture.
  - **Keywords:** Bhutan red rice Bajo Maap Yusi Ray elevation yield; Bhutan rice cultivation altitude limit 2600 m.
  - **Needs:** Finding 5 and E8 (four conflicting elevations) and `rice_highland_cold`.
- [ ] **`rice_pigmented--area-and-production`** (Online): area, production and price of red and black rice by country, and a reconciliation with the 62% China claim.
  - **Keywords:** black rice production by country 2023 tonnes; red rice area Sri Lanka Thailand Bhutan; FAOSTAT pigmented rice.
  - **Needs:** Finding 11 and E2 (39% against 62%).
- [ ] **`rice_pigmented--bran-on-storage`** (Library): rancidity and shelf life of whole-grain red, purple and black rice by storage temperature and humidity.
  - **Keywords:** pigmented rice storage lipase free fatty acid shelf life; red bran lower rancidity than purple.
  - **Needs:** Finding 3 and the Storage line (one snippet-level source).
- [ ] **`rice_pigmented--arsenic-cadmium`** (Library): inorganic arsenic and cadmium in pigmented rice against white and brown, by cultivar.
  - **Keywords:** pigmented rice inorganic arsenic cadmium black red rice bran.
  - **Needs:** Hazards (single-sample, secondary findings only).
- [ ] **`rice_pigmented--camargue-red-rice-igp`** (Online): whether red rice is inside the Riz de Camargue IGP, its area and yield, and its origin.
  - **Keywords:** riz rouge de Camargue IGP cahier des charges surface rendement.
  - **Needs:** Finding 5 and E4 (the figures are for all Camargue rice).
- [ ] **`rice_pigmented--japan-red-rice-rites`** (Open): the shrine red-rice rites in Japan (which shrines, who plants, what is offered), including the Tsushima rite.
  - **Keywords:** kodaimai akamai shrine offering rite Tsushima Tsutsu; 赤米 神事.
  - **Needs:** the Religious block (rites named but not read).
- [ ] **`rice_pigmented--pericarp-genotype-table`** (Library): which landraces carry *Rc*, *Rd* or *Kala4*, and F1 dominance for black pericarp.
  - **Keywords:** Rc Rd Kala4 genotype pigmented rice cultivars F1 dominance black pericarp.
  - **Needs:** Finding 1 and the Pollination line.

### rice_highland_cold (2026-12-19)

- [ ] **`rice_highland_cold--undp-jumla-marshi`** (Online): UNDP Nepal, "Jumla's golden harvest and the revival of Marshi Rice."
  - **Where:** https://www.undp.org/nepal/stories/jumlas-golden-harvest-and-revival-marshi-rice (returned a refusal to scripts).
  - **Needed for:** Jumla season calendar, area, practice and price (read at snippet depth only).
- [ ] **`rice_highland_cold--fao-jumla-marshy-rice`** (Online): FAO Mountain Partnership product page "Jumla Marshy Rice."
  - **Where:** https://www.fao.org/mountain-partnership/projects/mountain-partnership-products-initiative/jumla-marshy-rice/en (a login page was served instead).
  - **Needed for:** the 2,400 to 3,050 m band and the product description.
- [ ] **`rice_highland_cold--gautam-heliyon-2022`** (Online): Gautam and others (2022), Jumli Marshi study, *Heliyon*.
  - **Where:** the *Heliyon* article on Jumli Marshi at Chumchaur (title and DOI to be confirmed); PMC copy if any.
  - **Needed for:** the 3,050 m provenance, yield, practice and the decline in area.
- [ ] **`rice_highland_cold--paudel-agron-nepal-2011`** (Online): Paudel (2011), *Agronomy Journal of Nepal*, on rice at the highest altitude (Chhumjul, Jumla; nepjol.info AJN 7519).
  - **Where:** https://nepjol.info/index.php/AJN/article/view/7519/6105
  - **Needed for:** the 3,000 m versus 3,050 m figures and Jumla yield.
- [ ] **`rice_highland_cold--nbc-bhutan-paddy-booklet`** (Library): National Biodiversity Centre, Bhutan, paddy landrace booklet (41 local varieties with collection altitudes).
  - **Where:** the nbc.gov.bt PDF link found by search returned not-found; the Centre or the Department of Agriculture.
  - **Needed for:** cultivar altitude, maturity and seedling cold tolerance. Also covers `rice_pigmented--bhutan-elevation-cultivars`.
- [ ] **`rice_highland_cold--marshi-pericarp-maturity`** (Open): pericarp colour, days to maturity and farm yield of Jumli Marshi.
  - **Keywords:** Jumli Marshi grain colour pericarp; Marshi days to maturity Jumla; Jumla rice yield per hectare.
  - **Needs:** whether Marshi belongs in `rice_pigmented` too, and the cycle length (Findings 3, 4, 5).
- [ ] **`rice_highland_cold--tinawon-cold-yield`** (Open): whether Tinawon is cold-limited, its maturity and yield per hectare.
  - **Keywords:** Tinawon rice maturity days yield per hectare Ifugao altitude; Cordillera heirloom rice cold.
  - **Needs:** Open question 8.

### rice_boro (2026-12-19)

- [ ] **`rice_boro--bbs-area-production`** (Online): Bangladesh Bureau of Statistics yearbook or crop estimates giving boro area, production and yield by year, and the boro share of national rice.
  - **Where:** bbs.gov.bd Yearbook of Agricultural Statistics (blocks scripts), or the Department of Agricultural Extension season estimates.
  - **Needed for:** Finding 2 and E1 (4.65 and 4.75 Mha, 3.80 and 4.08 t/ha disagree by year).
- [ ] **`rice_boro--haor-boro-brri-review`** (Library): BRRI scientists' 2017 review of boro rice in the haor basins (low temperature at the reproductive stage, flash flood at maturity).
  - **Where:** the BRRI review found by search (only abstract and introduction read); title and DOI to be confirmed.
  - **Needed for:** Findings 4 and 5: yield lost in an average year and the variety-duration trade-off.
- [ ] **`rice_boro--irrigation-number-depth`** (Open): number of irrigations and depth per irrigation for boro by soil and pump type, and the water saved by alternate wetting and drying.
  - **Keywords:** boro rice irrigation requirement mm number of irrigations AWD water saving Bangladesh; BRRI irrigation scheduling boro.
  - **Needs:** Finding 3 and E2 (a planning 1,000 mm against a quoted 500 to 3,000 mm).
- [ ] **`rice_boro--brri-variety-release`** (Online): BRRI variety release descriptions (dhan28, dhan29, dhan58, dhan67, dhan89): duration, seedling age, yield, cold tolerance.
  - **Where:** brri.gov.bd rice variety pages (the PDF found by search was not opened).
  - **Needed for:** Finding 6, the Cultivars line and seedling age.
- [ ] **`rice_boro--assam-boro-area-yield`** (Open): area, yield, named landraces and cropping system of boro rice in Assam.
  - **Keywords:** Assam boro rice area production yield; Assam Agricultural University boro varieties; Bodo boro landraces.
  - **Needs:** Finding 8.
- [ ] **`rice_boro--boro-arsenic-grain`** (Library): grain arsenic in boro against aman by water source, and any regulatory limit.
  - **Keywords:** boro rice grain inorganic arsenic groundwater irrigation Bangladesh aman comparison.
  - **Needs:** Finding 7 (one correlation read at snippet depth).

### Backlog from docs already committed

- [ ] **`lychee--isenberg-2016`** (Online): Isenberg, Carter, Hayes and others,
  "Quantification of Toxins in Soapberry (Sapindaceae) Arils: Hypoglycin A
  and Methylenecyclopropylglycine," *J. Agric. Food Chem.* 64(27):
  5607-5613 (2016).
  - **Where:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5098216/ (PMC
    shows scripts a reCAPTCHA).
  - **Needed for:** the litchi aril HGA and MCPG values (ranges, n); only
    the abstract was read.
- [ ] **`lychee--shrivastava-2017`** (Online): Shrivastava, Kumar, Thomas and
  others, "Association of acute toxic encephalopathy with litchi
  consumption in an outbreak in Muzaffarpur, India, 2014: a case-control
  study," *Lancet Global Health* 5(4): e458-e466 (2017).
  - **Where:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5354576/ or the
    Lancet page (both block scripts).
  - **Needed for:** full-text detail beyond the abstract: age
    distribution, the timing of litchi eating, the orchard-visit and
    unripe-fruit findings.
- [ ] **`lowbush-blueberry--umaine-budget-2024`** (Online): the University of Maine
  Cooperative Extension 2024 wild blueberry enterprise budgets (Excel,
  15-500 acre farm sizes).
  - **Where:** extension.umaine.edu/blueberries → enterprise budget page.
    The Excel links aren't exposed to scripts.
  - **Needed for:** labour hours by operation, costs, yields assumed.

### rice_perennial (2026-12-19)

- [ ] **`rice_perennial--zhang-2023-supplement`** (Online): Zhang S et al.
  (2023), *Nature Sustainability* 6:28-38, doi:10.1038/s41893-022-00997-3,
  Supplementary Tables 1-12 and Extended Data.
  - **Where:** the journal's supplementary-information page (login-gated).
  - **Needed for:** per-cycle durations, spacing, nitrogen schedule,
    labour table, per-site yields.
- [ ] **`rice_perennial--rice-2023`** (Online): Rice (journal) 2023, article
  s12284-023-00630-7 on perennial rice.
  - **Where:** https://link.springer.com/article/10.1186/s12284-023-00630-7
    (redirects to a login page).
  - **Needed for:** later breeding, rhizome genetics, Uganda and rainfed
    results. Not opened.
- [ ] **`rice_perennial--grain-quality`** (Open): Keywords: perennial rice PR23
  PR107 amylose protein milling cooking quality. Needs: amylose, protein and
  head-rice figures for released cultivars, and seed production cost.
- [ ] **`rice_perennial--stubble-pests`** (Open): Keywords: perennial rice
  ratoon stubble tungro blast planthopper weed multi-year stand. Needs:
  measured disease, virus and weed carry-over across regrowth cycles.

### rice_a_line_multiplication (2026-12-19, row rejected; request kept for the foundation tier of rice_hybrid_seed)

- [ ] **`rice_hybrid_seed--a-line-multiplication`** (Open): Keywords: rice CMS A line
  multiplication maintainer B line row ratio seed yield foundation seed
  protocol. Needs: A-line seed yield per hectare, A:B row ratio, labour and
  calendar for the foundation tier.

### rice_rojo (2026-12-19)

- [ ] **`rice_rojo--ahmadi-2021-supplement`** (Online): Ahmadi N et al. (2021), *Rice* 14:49,
  doi:10.1186/s12284-021-00479-8, Supplementary Figure 3 and Supplementary Tables 1-6.
  - **Where:** the journal's supplementary-information page.
  - **Needed for:** the altitude distribution of Rojo accessions, collection sites,
    the candidate cold-tolerance gene list.
- [ ] **`rice_rojo--rice-2023`** (Online): *Rice* 2023, article s12284-023-00625-4, on Malagasy rice.
  - **Where:** https://link.springer.com/article/10.1186/s12284-023-00625-4 (login redirect for scripts).
  - **Needed for:** later work on the group. Not opened.
- [ ] **`rice_rojo--cold-phenotype`** (Open): Keywords: Madagascar Rojo atypical rice group
  cold tolerance spikelet sterility Vakinankaratra irrigated 1500 m. Needs: measured cold
  response of Rojo accessions against indica and japonica checks.
- [ ] **`rice_rojo--yield-and-quality`** (Open): Keywords: Madagascar high plateau irrigated rice
  landrace yield t/ha growth cycle amylose Merina Betsileo. Needs: yield, days to maturity and
  grain-quality figures for plateau lowland landraces.
- [ ] **`rice_rojo--tahiry-2012`** (Library): Tahiry 2012 CIRAD report and Ahmadi et al. 2012,
  *Genetic Resources and Crop Evolution* (s10722-012-9837-3, login-gated).
  - **Needed for:** the 1,250-1,750 m habitat statement and the village-level variance figures.

### maize (2026-12-19)

- [ ] **`maize--faostat-table`** (Online): FAOSTAT crops and livestock products, maize, area, yield and production by country.
  - **Where:** the FAOSTAT data portal.
  - **Needed for:** a primary replacement for the secondary 2023 market figures.
- [ ] **`maize--fao-56-chapter`** (Online): FAO Irrigation and Drainage Paper 56, crop coefficient tables.
  - **Where:** the FAO document repository.
  - **Needed for:** a primary check of the Kc and stage-length values, which came from a garbled page.
- [ ] **`maize--rotation-rootworm`** (Open): Keywords: corn after corn yield penalty rotation western corn rootworm. Needs: yield penalty by year of continuous maize and the rotation effect.
- [ ] **`maize--seeding-density-maturity`** (Open): Keywords: corn seeding rate plants per acre relative maturity days hybrid. Needs: seeding density and relative-maturity classes.
- [ ] **`maize--volunteer-teosinte-weed`** (Open): Keywords: volunteer corn weed soybean teosinte weed crosses. Needs: volunteer persistence and teosinte weed status.
- [ ] **`maize--ear-rot-huitlacoche`** (Open): Keywords: corn ear rot Fusarium Aspergillus Ustilago maydis huitlacoche. Needs: ear-rot severity figures and huitlacoche as a food.
- [ ] **`maize--highland-flowering`** (Open): Keywords: highland maize elevation 3000 m flowering delay days. Needs: flowering delay and elevation limits.
- [ ] **`maize--milling-masa-yields`** (Open): Keywords: corn dry milling yield grits meal flour masa kg per kg wet milling fractions. Needs: grit, meal, flour, masa and wet-milling yield fractions.
- [ ] **`maize--field-loss`** (Open): Keywords: standing corn field drydown harvest loss per week lodging. Needs: weekly field loss for grain left standing.
- [ ] **`maize--aflatoxin-limits`** (Open): Keywords: EU aflatoxin maize limit regulation 2023/915, FDA corn aflatoxin action level 20 ppb. Needs: current limits to settle the conflict.
- [ ] **`maize--ritual-ethnography`** (Library): Hopi, Maya, Aztec and Andean maize ritual ethnography.
  - **Needed for:** required-or-customary and the rules on which parts, timing and preparation.

### maize_dent (2026-12-19)

- [ ] **`maize_dent--grade-table-current`** (Online): US corn grades and grade requirements, current text of 7 CFR 810.404.
  - **Where:** https://www.ecfr.gov/current/title-7/subtitle-B/chapter-VIII/subchapter-A/part-810/subpart-D
  - **Needed for:** confirming the 54.0 lb/bu, 5.0%, 0.2% and 3.0% limits, which came from a 1996 table.
- [ ] **`maize_dent--hardness-thresholds`** (Library): Cereal Chemistry 1990 hybrid hardness study (67:523) and the 1993 first-break grit lot study.
  - **Where:** https://www.cerealsgrains.org/publications/cc/backissues/1990/Documents/67_523.pdf
  - **Needed for:** the 58.0 lb/bu, 36% floaters and 16% broken thresholds, and grit yield fractions.
- [ ] **`maize_dent--field-loss-and-drying-cost`** (Open): Keywords: corn harvest moisture field loss lodging ear drop per week grain drying fuel per point. Needs: weekly field loss for standing corn, and drying fuel per point of moisture removed.
- [ ] **`maize_dent--rootworm-share`** (Open): Keywords: continuous corn yield penalty rootworm share Bt rotation-resistant. Needs: the part of the corn-after-corn penalty that is rootworm.
- [ ] **`maize_dent--national-yields`** (Online): USDA NASS and FAOSTAT dent or field-corn yield by country and year.
  - **Where:** the NASS Quick Stats and FAOSTAT portals.
  - **Needed for:** average yields to set against the 260-269 bu/ac trial figures.

### maize_sweet (2026-12-19)

- [ ] **`maize_sweet--cut-kernel-recovery`** (Online): cut-kernel recovery from husked and unhusked ears, and blanching times for canning and freezing.
  - **Where:** USDA AMS sweet corn for processing standards, and state processing-vegetable extension bulletins.
  - **Needed for:** the yield fraction at each step of the processing chain.
- [ ] **`maize_sweet--shelf-life-days`** (Open): Keywords: sweet corn shelf life days 32F su1 se sh2 sugar retention. Needs: days of acceptable quality by genotype class at 0°C.
- [ ] **`maize_sweet--earworm-loss`** (Open): Keywords: corn earworm sweet corn percent ears damaged yield loss unsprayed. Needs: loss in percent with no insecticide, and residue limits on sprayed ears.
- [ ] **`maize_sweet--days-sowing-to-harvest`** (Open): Keywords: sweet corn days to maturity cultivar su1 se sh2 growing degree days. Needs: sowing-to-harvest days or heat units by genotype class.
- [ ] **`maize_sweet--seed-saving`** (Library): open-pollinated sugary seed saving, Golden Bantam isolation and dry-seed block.
  - **Where:** seed-saving handbooks and university seed-production bulletins.
  - **Needed for:** propagation, labour and isolation for the seed block.
- [ ] **`maize_sweet--water-and-labour`** (Open): Keywords: sweet corn crop coefficient irrigation hand harvest labour hours per acre. Needs: sweet-corn water use and harvest labour per hectare.

### maize_flint (2026-12-19)

- [ ] **`maize_flint--grit-yield-and-premium`** (Online): dry-milling grit and flaking-grit yield per tonne of flint, and the premium paid over dent.
  - **Where:** Argentine flint export and milling trade bodies, and the 2024 Crop Science paper on yield and milling trade-offs (Abdala et al., 64:149-163).
  - **Needed for:** the yield fraction at each step of the milling chain, and the price premium that offsets the 10-20% yield gap.
- [ ] **`maize_flint--cold-germination`** (Open): Keywords: flint dent cold test germination chilling tolerance emergence 10C seedling vigour. Needs: emergence percent in cold soil for flint against dent.
- [ ] **`maize_flint--storage-life`** (Open): Keywords: flint corn storage life years mould weevil hardness field standing. Needs: whether flint keeps longer than dent, and field standing loss.
- [ ] **`maize_flint--vermont-yields`** (Online): bushels per acre and test weight for heirloom Northern Flint varieties.
  - **Where:** University of Vermont Northwest Crops and Soils Program reports, 2019 and 2023.
  - **Needed for:** a yield figure for the heirloom flint niche.
- [ ] **`maize_flint--seed-system`** (Open): Keywords: Argentina flint maize hybrid share seed isolation non-GM contamination. Needs: hybrid versus open-pollinated share and isolation from GM maize.

### maize_flour (2026-12-19)

- [ ] **`maize_flour--hopi-dryland-yield`** (Online): grain yield in kg/ha and failure rate for Hopi dry-farmed flour maize, by planting depth.
  - **Where:** University of Arizona Indigenous crops project reports and Hopi agricultural extension work.
  - **Needed for:** a yield figure and risk figure for the no-irrigation niche.
- [ ] **`maize_flour--mesocotyl-depth`** (Open): Keywords: mesocotyl length emergence planting depth Hopi maize landrace seedling. Needs: emergence percent by sowing depth against standard maize.
- [ ] **`maize_flour--andean-yield-and-days`** (Open): Keywords: maíz amiláceo Cusco rendimiento kg/ha días a madurez siembra altitud variedad. Needs: dry-grain yield, days to maturity and sowing dates by altitude band.
- [ ] **`maize_flour--soft-kernel-storage`** (Open): Keywords: floury maize storage weevil mould Andean Hopi flour corn storage life. Needs: whether flour races store worse than flint or dent, in damage percent.
- [ ] **`maize_flour--peru-statistics`** (Online): the Peruvian ministry's current area, production and yield series for amiláceo maize, split into dry grain and fresh.
  - **Where:** the ministry's agrarian statistics portal.
  - **Needed for:** settling the 226,000 ha against 195,000 ha conflict and a dry-grain yield.
- [ ] **`maize_flour--grinding-and-choclo`** (Library): hand-grinding rates for soft kernels, and fresh choclo handling and shelf life.
  - **Where:** Andean food-processing texts and Peruvian national agrarian research bulletins.
  - **Needed for:** the processing chain fractions and the fresh-product deadline.
