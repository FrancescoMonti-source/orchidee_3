# The portable contract is the product; Rouen is one site

> **Partly superseded** by
> [ADR-0010](0010-amr-suggests-labels-reviewed-register-decides.md): the
> consequence on the foundation of the antibiotic and bacterial mappings. The
> rest of this record stands.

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
- ~~The previous ORCHIDEE antibiotic and bacterial mappings are the foundation
  for improvement, not a declaration that every existing entry is correct.~~
  Superseded by ADR-0010: AMR gives the first suggestion and a reviewed mapping
  register decides; the previous mappings serve for comparison only.
  The common audit consumes prepared identities rather than interpreting
  local labels; unresolved equivalences and species/complex groupings remain
  mapping dictionary decisions. No dictionary changes are implemented here.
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
