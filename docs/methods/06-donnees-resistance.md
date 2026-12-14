# 06 - Bacterial resistance data

Status: **reviewed audit reporting retained; shared input boundary clarified**.
Mapping register entries remain open. This recovery implements no executable
audit or automatic response and remeasures no historical witnesses.

## What SPARES says

> Seules les souches de bactéries isolées des prélèvements à visée diagnostique ayant
> fait l'objet d'un antibiogramme durant l'année 2024 sont inclues dans la surveillance
> (date de prélèvement entre le 1er janvier et le 31 décembre 2024). (p. 14)

> Prélèvements exclus de la surveillance : prélèvements à visée écologique (recherche
> de colonisation, portage, dépistage). (p. 15)

> Chaque souche bactérienne d'intérêt est caractérisée par : un patient source [...],
> une date de prélèvement et un site de prélèvement [...] un antibiotype, un phénotype de
> résistance pour les Enterobacterales (BLSE, carbapénémase). (p. 14)

> Pour chaque molécule testée, le résultat S (Sensible), SFP (sensible à forte
> posologie) ou R (Résistant) est renseigné. [...] Seuls les résultats des
> antibiogrammes interprétés selon une version du CA-SFM/EUCAST postérieure à 2019
> (version 2020 ou plus récente) sont pris en compte dans ConsoRes. (p. 15)

> Pour les Enterobacterales et Pseudomonas, les résultats de la recherche de
> bêta-lactamases à spectre étendu (BLSE) et de carbapénèmase sont à renseigner après
> vérification du phénotype. (p. 15)

> les phénotypes de résistance BLSE et carbapénémase des Enterobacterales et Pseudomonas
> doivent être renseignés en cas de positivité et après vérification. Une case vide est
> considérée comme une absence de phénotype de résistance (et non comme une donnée
> manquante). (p. 31)

The last passage is footnote *a* of the variable dictionary (Annexe 6, p. 31), attached
to the BLSE and Carbapénémase rows. These docs call it **Note Xa**. The two pages
disagree on scope: p. 14 names Enterobacterales only, while p. 15 and footnote *a* name
Enterobacterales and Pseudomonas.

## What ORCHIDEE does

### 1. Isolate identity
An **isolate** is identified by `(PATID, ELTID, isolate_id)`. `isolate_id` is the
local isolate identifier: it distinguishes separately recorded isolates recovered
from the same sample, including multiple isolates of the same species. Its value
can recur in other samples, so the full composite key is required.

Historical witness files call this field `souche_id`; Rouen's raw GLIMS exports
call it `DLVL`. Preparing v3 data maps those source names to `isolate_id`. Witness
scripts reading historical bundles continue to use their actual column names.

The isolate exists before deciding whether it duplicates another recovery.
Deduplication preserves the original key of the retained isolate; it does not
rename the column or issue a new identity after grouping. The key identifies an
individual recovery, while a duplicate group belongs to a particular analysis.
See the [English–French glossary](../../CONTEXT.md#englishfrench-terminology).
`EVTID` is retained for stay attribution and grouping witnesses.

### 2. Screening exclusion and site boundary
The **site adapter** cleans and maps local data, classifies samples as diagnostic
or screening, applies diagnostic selection, and retains isolates with an
antibiogram **before supplying the standardized site handoff** (ADR-0003).
The common microbiology audit starts from that prepared diagnostic antibiogram
population and accepts correct local preparation and selection as assumptions.
`diagnostic_scope` describes the site's diagnostic classification; it is not a
requirement to supply screening rows for the common core to exclude later.

The shared audit does not revalidate local classification, recognise antibiogram
eligibility again, inspect raw labels or comments, or recover upstream exclusions.
No shared count of excluded screening records is required from unavailable rows.
The historical keyword witness explains why interpretation belongs locally;
the common core does not reinterpret local analysis codes.

Shared hospital perimeter selection follows the audit. Analysis-specific
specimen selection also precedes deduplication. Local diagnostic and antibiogram
selection does not authorise additional local perimeter exclusions. Emergency
linkage remains governed by chapter 05 and ADR-0009. Hospitalisation activity
retains its own population, including relevant activity from patients without a
culture or antibiogram.

### 3. Result alphabet
For every tested molecule, clinical categories are mapped to a strict ternary alphabet:
- **`S`** (sensible à posologie standard)
- **`SFP`** (sensible à forte posologie / intermédiaire)
- **`R`** (résistant)
- **`NA`** (not tested)

An individual antibiotic `NA` means not tested and does not remove an isolate
whose antibiogram is already in the supplied population. In
[Suite 6](00-audit-qualite.md#6-descriptive-profiles-of-the-supplied-data),
recorded `S`, `SFP` and `R` categories count as results on each mapped
antibiotic (`atb_norm`), while `NA` does not count as a result. Grouping
multiple antibiotics into composite families (such as third-generation
cephalosporins) belongs to indicator construction in
[chapter 08](08-indicateurs.md), not to the input profile.

Historical results with `I` (CA-SFM &le; 2022) are read as `SFP`. Measurement caveat
`ZIT` (zone d'incertitude technique) is read as `SFP`.

At indicator construction, `SFP` belongs to the `S` side; see chapter 08,
decision 08.2. Thus the current methods give both source `I` and source `ZIT`
the path `SFP` then `S` for that classification. They are recognised values
with established rules, not unknown strings or missing results. The `ZIT`
mapping is an ORCHIDEE choice, recorded in decisions 06.2 and 07.5.

### 4. Resistance phenotypes (BLSE, Carbapenemase)
For Enterobacterales (and carbapenemase in *P. aeruginosa* and *A. baumannii*),
resistance phenotypes are modeled as **binary isolate attributes** (`TRUE` / `FALSE`),
not as antibiotic rows.

The site adapter maps local laboratory signals (confirmatory tests, expert comments,
disk synergy rows) into `blse` and `carbapenemase`. In accordance with clinical
laboratory practice and SPARES Note Xa, an **absent phenotype signal is interpreted as
negative (`FALSE`)**. Wild-type susceptible isolates do not trigger confirmatory testing
in routine practice. A positive phenotype with no corresponding antibiotic test result
is documented in the pre-flight audit (`00-audit-qualite.md`); the reported
phenotype is retained.

Deduplication compares the antibiotic panel and both phenotype flags. Two
isolates that differ in either flag belong to separate duplicate groups,
even when their antibiotic results are compatible. See
[chapter 07](07-dedoublonnage.md#what-orchidee-does).

### 5. Interpretation standard documentation
The common audit records the site's declared interpretation standard and any
version metadata supplied through the handoff, by year. Differences are reported
without a trigger threshold. Inspection of native tags such as `CASFM` remains
local; the core does not read raw laboratory exports. Raw dictionary tags may
lag behind clinical practice and do not justify audit exclusions.

### 6. Organism and antibiotic mappings
The site adapter translates local organism and antibiotic labels into
identities before the handoff ([ADR-0010](../adr/0010-amr-suggests-labels-reviewed-register-decides.md)).
The common audit consumes the prepared identities; it does not interpret
local labels. Isolates without an assignable mapped taxon remain visible in
the inventory.

**Mapping register.** The reference is a reviewed mapping register: one line
per distinct source label. Every site maps to the AMR thesaurus at the pinned
version: AMR microorganism codes for organisms, AMR drug codes for
antibiotics. Shared taxon groups are ORCHIDEE lists of AMR codes, the same for
every site. The R package AMR, pinned at version 3.1.0, gives
the first suggestion (`as.mo()` for organisms, `as.ab()` for antibiotics). The
previous ORCHIDEE dictionaries (the local `organism-mapping.csv` and
`ref/rouen/atb_regex_map.csv`) are kept for comparison only;
`organism-mapping.csv` is kept on the site, not in this repository. AMR is run
offline to prefill the suggestions; at run time the site adapter applies only
the validated register, and neither the adapter run nor the core calls AMR.
Existing witnesses built on v2 bundles (and
`docs/worked-examples/screening_exclusion_witness.R`, which reads
`atb_regex_map.csv`) still rest on the v2 mappings until they are rerun. An
AMR suggestion is never
an approval: the mapping status of a line only says whether AMR returned a
suggestion.

**Review procedure.** Before any suggestion, each line is routed by kind:
organism, antibiotic or test result, or comment and technical field. Comment
and technical fields keep a register line marked as not an antibiotic result;
they are never passed to `as.ab()` and get no molecule. Every other line goes
through the passes below, and each pass keeps its own column. Passes 1 and 3
are required; pass 2 is optional, because it needs a local model or a paid
service that not every site has:

1. AMR returns its suggestion, with the AMR version.
2. *Optional.* An assisted pass (an AI model or a second person) proposes a
   best-guess identity on **every** line, with a reason and a point to check.
   It never leaves a line blank, and it marks the lines where it disagrees
   with AMR or with the previous dictionaries. Rouen ran this pass with Claude.
3. A microbiologist validates every line: accept, correct, or uncertain.

ORCHIDEE supplies the method and review tools; each site does its own
review. Once validated, Rouen's register can serve another site as an extra
comparison, never as its approval.

Only an accepted or corrected line gives an identity. A line marked uncertain,
or not yet reviewed, gives none: its results stay unassigned.

**Label rules.**

- Every distinct label gets a register line. There is no frequency cut-off:
  a rare label gets a line like a frequent one.
- Seven comment or technical fields stay out of molecule matching: `Technique
  ATB`, `Commentaire C3G`, `COMMENTAIRE SAMR`, `COMMENTAIRE BLSE`,
  `COMMENTAIRE CARBA`, `COMMENTAIRE ERG` and `CEFINASE`. Passed to `as.ab()`,
  each would get a drug code. They are handled separately, for example as
  phenotype signals (section 4).
- `CLOXA 250` and `CLOXA 500` are cloxacillin (AMR code `CLO`), not oxacillin.
  Cloxacillin is **not** a fallback marker for SARM. This chapter sets the
  rule: the oxacilline fallback of decision 08.3 (chapter 08) reads only a
  result whose source label is oxacilline, never a cloxacillin result. A check
  on the Rouen raw file found no `CLOXA` result on *S. aureus*, so the SARM
  witness is unchanged (`docs/findings.md`, entry of 2026-11-12).
- `GENTAMICINE FORTE` (and its variant `GENTAMICINE FORTE.`) is a separate
  high-level gentamicin test, kept apart from gentamicin. AMR code `GEH` is the
  candidate, pending the microbiologist's confirmation.
- The label `Enterobacter complexe cloacae` maps to the *Enterobacter
  cloacae* complex, never to one species: AMR narrows it to the subspecies
  *E. cloacae cloacae*, with an uncertain flag, and that suggestion is
  corrected. The complex follows the CA-SFM 2025 list (V1.1, p. 34, note 3):
  *E. asburiae*, *E. bugandensis*, *E. chuandaensis*, *E. cloacae*,
  *E. hormaechei*, *E. kobei*, *E. ludwigii*, *E. roggenkampii* and
  *E. sichuanensis*. It is newer than the SPF list (p. 2), which adds
  *E. nimipressuralis*, now classified outside *Enterobacter*, and lacks four
  recent species. CA-SFM calls its list the main species, so a species it
  omits is reviewed line by line. The choice changes nothing for a laboratory
  that reports only the complex, and is easy to revise.

A source species list (SPARES Annexe 5, pp. 28–30) does not itself decide the
ORCHIDEE mappings.

---

## Decisions

| # | Decision | Chosen | Alternative | Witness |
|---|---|---|---|---|
| 06.1 | Screening samples | excluded locally before the site handoff and common audit, hence before deduplication | included | Historical: +5.6 % isolates; céfotaxime 16.96 &rarr; 25.19 %R (+8.23 pp); ertapénème x4.3. `docs/worked-examples/screening-exclusion.md` |
| 06.2 | `ZIT` against `SFP` | `ZIT` is read as `SFP` under the ORCHIDEE mapping decision | `ZIT` treated as missing data | see 07.5: 4 441 isolates against 4 431 under the alternative conflict rule. `docs/worked-examples/deduplication.md` |
| 06.3 | Isolate key | `(PATID, ELTID, isolate_id)` | collapse same species within sample | 213 triples split across several local isolate identifiers (historical `souche_id`), 214 extra isolates, 0.4 % |
| 06.4 | Result alphabet | ternary `S`, `SFP`, `R`; historical `I` and `ZIT` &rarr; `SFP`; individual `NA` means not tested | retain `I` as distinct 4th value | Historical Rouen 2024: 31 847 SFP, 1 028 ZIT, 279 I. Preserves historical continuity across CA-SFM 2022 transition |
| 06.5 | Resistance phenotypes | binary isolate attribute; absent phenotype signal = `FALSE` (SPARES Note Xa) | require explicit negative test or treat absence as `NA` | Rouen 2024: 99.55 % of C3G-susceptible *E. coli* have no BLSE row (8 636 / 8 675); treating absent as `NA` discards 90 % of wild-type isolates. `docs/worked-examples/phenotypes-and-screening.md` |
| 06.6 | Interpretation standard documentation | Record the site declaration and supplied version metadata by year; native tag inspection remains local; no audit threshold | Per-row rejection on raw version tags | Historical Rouen 2022 rows carried `CASFM = "2019"` despite clinical 2020 compliance |
| 06.7 | Diagnostic selection | local adapter classifies and applies diagnostic scope before the handoff; common audit accepts the prepared population | common raw-label heuristics or reclassification | Historical: `"recherche"` matches 80 700 rows across 118 tests in 2024, catching 6 231 gonococcal swabs, 18 969 *C. diff* tests, 2 519 malaria smears. `docs/worked-examples/phenotypes-and-screening.md` |
| 06.8 | Organism and antibiotic mappings | AMR 3.1.0 gives the first suggestion; a reviewed mapping register, validated line by line by a microbiologist, is the reference; previous ORCHIDEE dictionaries for comparison only; common audit consumes prepared identities and inventories unassigned taxa (ADR-0010) | use the AMR suggestion or the previous dictionaries as the mapping; reinterpret local labels in the core | AMR 3.1.0 misreads `TEICOPLANINE` (avoparcin), `PENICILLINE G` (clometocillin) and `CLAVENTIN` (amoxicillin/clavulanic acid). No measured comparison yet. |

The boundary and the mapping procedure are agreed design decisions. Historical
figures above do not validate the revised common audit or settle the remaining
mapping choices.

---

## Notes

### 06.5 note: Phenotypes in deduplication
In v2, BLSE and carbapenemase were treated as pseudo-molecules in the antibiotype vector.
At Rouen in 2024, treating phenotypes as molecules changed only 10 isolates across all
Enterobacterales (+4 *E. coli*, +3 *K. pneumoniae*). SPARES compares BLSE and
carbapenemase in deduplication and reads a blank phenotype cell as absent, unlike
a blank antibiotic cell, which is missing data (SPARES p. 11). ORCHIDEE compares
phenotypes as isolate attributes. [ADR-0005](../adr/0005-phenotype-indicators-use-spares-note-xa.md#known-weakness)
explains how a blank flag can separate two isolates when the relevant screening
molecule was untested. The pre-flight audit documents positive phenotype flags
alongside corresponding antibiotic results and preserves the reported phenotype
(`00-audit-qualite.md`).

### 06.6 note — interpretation standard versions
Historical Rouen 2024 rows carry `CASFM == "2022"`. The common audit records
supplied declarations descriptively, without a trigger threshold. Native tag
inspection remains local.

---

## Open

- **Mapping register entries**: the review of individual organism and
  antibiotic lines, following the procedure of section 6. In
  [Suite 6](00-audit-qualite.md#6-descriptive-profiles-of-the-supplied-data),
  profiles count directly on the supplied mapped identities (`atb_norm` and
  `bact_norm`), without a separate target-species filter.
- **Context words**: labels such as `PENI G MENINGITE`, `AUGMENTIN CYSTITE` or
  `CEFOTAXIME AUTRES CONTEXTES` carry a context word. Open: whether the context
  is a qualifier kept beside the molecule (the prototype's draft, tag
  `archive/amr-r-prototype`) or gives a
  separate identity (the previous dictionary's choice for `AUGMENTIN CYSTITE`),
  and which context an indicator reads when one isolate holds both.
  Working proposal, pending the microbiologist and a data check: the register
  line keeps the AMR drug code and a separate context column (`meningitis`,
  `cystitis`, `other contexts`), never a separate molecule. An indicator reads
  the result without a context word or marked `AUTRES CONTEXTES`; a
  context-specific result alone counts as not tested for that indicator. The
  data check counts the isolates that hold only a context-specific result, or
  two contexts of one molecule with different results.

Local diagnostic selection and the supplied antibiogram population are settled
assumptions. They are not open questions about common classification, source
certification or publication of excluded screening counts.
