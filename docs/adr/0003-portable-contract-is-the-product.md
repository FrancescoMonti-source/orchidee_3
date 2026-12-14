# The portable contract is the product; Rouen is one site

The ORCHIDEE core reads only the site handoff. Site-specific references and
adapters - including every file under `ref/rouen/` - live outside the core, and
the core must not be able to read them. Rouen builds and first operates the
product, and holds no privileged position in the model.

## Why

Rouen is the implementing site, so Rouen assumptions are the ones most likely to
leak into shared code, and a directory boundary alone does not stop that. Other
hospitals supply their own mappings as run inputs; they never replace Rouen's
references.

## Consequences

- A hospital is onboarded by producing the handoff files, not by adding code.
- Anything the core needs must be expressible in the handoff. If a Rouen
  reference turns out to be necessary to the core, that is a defect in the
  contract, not a reason to read the file.
- The site adapter owns cleaning, antibiotic and bacterial mappings,
  diagnostic classification and selection, and retention of isolates with an
  antibiogram. Chapter 00 audits this prepared site handoff, accepting correct
  local preparation and diagnostic selection as input assumptions (issue #22).
  The common audit does not revalidate local decisions, read raw comments or
  recover records removed upstream, including screening records.
- The handoff format specification defines row meanings, fields and complete
  entity keys. The common audit uses those definitions rather than inferring
  row meanings. A missing definition is a contract gap to resolve in that
  specification.
- Organism and antibiotic mappings follow the section *Mappings* below. The
  common audit consumes prepared identities rather than interpreting local
  labels; unresolved equivalences and species/complex groupings remain
  mapping register decisions.
- Hospital perimeter selection remains shared and follows the common audit.
  Local diagnostic and antibiogram selection does not authorise additional
  local perimeter exclusions. Analysis-specific specimen selection precedes
  deduplication; Emergency linkage decisions remain unchanged.
- Hospitalisation activity retains its own population, including relevant
  activity from patients without cultures or antibiograms.
- Native raw-data auditing remains local; sites do not converge on Rouen's
  raw schema. The common audit uses the supplied fields and available provenance.
  Missing inputs are reported as not assessable. Findings activate no automatic
  blocking, correction, quarantine or exclusion; no acceptance thresholds are set.

## Mappings: AMR suggests, a reviewed register decides

The site adapter maps local organism and antibiotic labels in two steps. The R
package AMR, pinned at version 3.1.0, gives the first suggestion for each label
(`as.mo()` for organisms, `as.ab()` for antibiotics). The reference is a
**reviewed mapping register**: one line per distinct source label, where a
microbiologist validates the identity of every line. An AMR suggestion is never
an approval.

The previous ORCHIDEE dictionaries, the local `organism-mapping.csv` and
`ref/rouen/atb_regex_map.csv`, are kept for comparison only. AMR is a mapping
aid: it is not integrated in the ORCHIDEE pipeline, and the core neither calls
nor needs it.

### Why

AMR recognises organism names well and saves most of the work of a
hand-written dictionary; the local `organism-mapping.csv` is obsolete. It is
not safe as an antibiotic mapper on French laboratory labels. Run on version
3.1.0, it returns:

- `as.ab("TEICOPLANINE")`: avoparcin (`AVO`), not teicoplanin (`TEC`);
- `as.ab("PENICILLINE G")`: clometocillin (`CLM`), not benzylpenicillin (`PEN`);
- `as.ab("CLAVENTIN")`: amoxicillin/clavulanic acid (`AMC`), not
  ticarcillin/clavulanic acid (`TCC`).

The first two come from synonyms that AMR's own reference table holds on the
wrong line, and `add_custom_antimicrobial_synonyms()` refuses to move them.
The third repeats a mapping error that once moved isolates and denominators
in the v2 pipeline (`docs/findings.md`, entry of 2026-09-18). Only a person
reading the line can catch such an error.

The v2 dictionaries are not a better foundation: `atb_regex_map.csv` maps
`CLOXA` labels to oxacillin and folds `GENTAMICINE FORTE` into gentamicin
(lines 21 and 44), two readings chapter 06 reverses (section 6).

### Consequences for mappings

- Every distinct organism and antibiotic label of the site gets a line in the
  register, with no frequency cut-off.
- Each line keeps three answers in separate columns: AMR's suggestion (with
  the AMR version), a proposed identity with its reason, and the
  microbiologist's decision. The review procedure is written in chapter 06,
  section 6.
- The mapping status of a line only says whether AMR returned a suggestion. It
  is not a confidence score and not an approval.
- A label without a validated line gives no identity. Its results stay visible
  as unassigned in the inventory (chapter 00, Suite 6).
- The comparison dictionaries help the review find disagreements. A
  disagreement is a point to check, not a correction.
- The register lives in the site adapter. The handoff carries the validated
  identities; the core does not read the register or AMR.
- The AMR version is pinned so that a suggestion can be reproduced. Changing
  the version means rerunning the suggestions and reviewing the lines that
  change.
