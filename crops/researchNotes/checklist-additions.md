# Checklist additions log

Tracks when `skills/crop-research/SKILL.md`'s Step 3 research checklist and
the `templates/research-doc.md` "Agronomic data" bullets gain a new,
broadly-applicable research angle. Each entry here is the reason a batch of
status-table rows was moved from `RESEARCHED` to `OUT-OF-DATE` on that date -
not every crop will have something to add for every angle below, but every
`OUT-OF-DATE` row from a listed batch should be checked against the angles in
that entry when it's re-researched.

## 2026-11-08 — first checklist expansion

Reviewed against a private source project's own accumulated list of
recurring crop-trait patterns (never itself referenced from this project -
see `skills/crop-research/SKILL.md`'s "don't reference anything outside this
project" rule). Nine angles were added that the original checklist didn't
explicitly prompt for:

1. **Chill-hours/vernalization requirement.**
2. **Photoperiod sensitivity** - both for flowering and, separately, for
   tuberization/bulbing/rhizome yield itself (a short-day/long-day
   requirement for yield is a different claim from one for flowering).
3. **Frost as a quality event, not only a hazard** - can improve a crop
   (e.g. sweetening) as well as damage it, and both can be true for the same
   crop at different times.
4. **Flooded/paddy water requirement**, as distinct from ordinary
   irrigation need.
5. **Clonal/viral degeneration risk** in vegetatively-propagated crops, and
   how growers get clean stock.
6. **Salinity tolerance** as its own soil dimension, separate from pH.
7. **Elevation** as a climate dimension that ordinary hardiness-zone/
   climate-zone language doesn't capture.
8. **Ergot/fungal contamination** as a hazard distinct from plant-produced
   toxins.
9. **Asynchronous/successive-ripening harvest** as a pattern distinct from
   ordinary single-harvest or cut-and-come-again (not every unit on the
   plant ready at once, within one planting).

**Rows affected:** every row that was `RESEARCHED` as of 2026-11-08 across
every category status table was moved to `OUT-OF-DATE` on this date, since
all of them predate this expansion - 215 rows total, across `fruit` (104),
`spice-herb` (43), `root-tuber` (43), `oil` (17), `nut` (5), `vegetable` (2),
`medicinal` (1). This includes `orange`, `bitter_orange`, and `chinotto`
specifically, even though the latter two were written earlier the same day,
since they also predate this change and weren't written against it.

No category had any `RESEARCHED` rows before this date in: `algae`,
`cereal`, `fiber`, `forage`, `fungi`, `legume`, `stimulant`, `sugar`.

## 2026-11-11 — invasiveness/biosecurity

Prompted by algae research (wakame is a listed invasive in several regions,
and sugar kelp/giant kelp cultivation is restricted to local genetic stock in
some jurisdictions), but the angle applies across every category. One angle
added, to both Step 3's checklist and a new "Invasiveness / biosecurity" line
in the template's "Agronomic data" section:

1. **Invasiveness/biosecurity** - native vs. introduced range; any
   invasive-species listing or formal assessment (naming the list and
   jurisdiction); weedy/volunteer escape behavior; and any legal restriction
   on cultivating, importing, or moving the crop or its propagation material.

**Rows affected:** every row that was `RESEARCHED` as of 2026-11-11 was moved
to `OUT-OF-DATE` on this date - 39 rows total, across `fruit` (32) and
`algae` (7). No other category had any `RESEARCHED` rows on this date.

## 2026-11-28 — product behaviour set by a structural trait

Promotion of schema exception **Entry 52** ("Product behaviour set by a
structural trait"), the user's decision, after the wheat umbrella's research
filled its "Seen in" list across the full gluten/end-use spectrum (plus the
imported canna/arrowroot starch-granule case). The angle is broadly
applicable - grains, starches, and any crop whose product behaviour or
end-use is set by a *structural* property rather than a composition figure -
so it was added to both Step 3's checklist and the template's "Composition"
bullet:

1. **Product/end-use behaviour set by a structural trait** - grain hardness,
   gluten-network strength, starch-granule size, vitreousness/pigment and the
   like - rather than a composition *amount*, where that structure decides
   what the harvest is used for or how its product behaves. Record the
   structural property itself, not just the quantity.

**Rows affected:** every row that was `RESEARCHED` as of 2026-11-28 was moved
to `OUT-OF-DATE` on this date - 177 rows total, across `fruit` (140), `algae`
(28) and `cereal` (9). This includes the nine wheat rows (`wheat` and its
eight species) researched earlier in the same session that generated this
angle: per the mechanical versioning rule they predate the formal checklist
addition, so they are flipped too (as `orange`/`bitter_orange`/`chinotto`
were on 2026-11-08), even though several already address the structural-trait
angle explicitly and will re-confirm quickly. No other category had any
`RESEARCHED` rows on this date.

Entry 52's status is set to `PROMOTED` (2026-11-28) in the schema-exceptions
index and section file, pointing to this entry.
