# AMR suggests organism and antibiotic identities; a reviewed mapping register decides

The site adapter maps local organism and antibiotic labels with a reviewed
register. The R package AMR, pinned at version 3.1.0, gives the first
suggestion for each label (`as.mo()` for organisms, `as.ab()` for
antibiotics). The reference is a
**reviewed mapping register**: one line per distinct source label, where a
microbiologist validates the identity of every line. An AMR suggestion is never
an approval.

The previous ORCHIDEE dictionaries, the local `organism-mapping.csv` (kept on
the site, not in this repository) and `ref/rouen/atb_regex_map.csv`, are kept for comparison only. They are not the
foundation of the mapping.

AMR is a mapping aid. It is run offline to prefill the suggestions of the
register. At run time the site adapter applies only the validated register;
neither the adapter run nor the core calls AMR.

## Why

AMR recognises organism names well, and its suggestions save most of the work
of a hand-written dictionary. The local `organism-mapping.csv` is obsolete.

AMR is not safe as an antibiotic mapper on French laboratory labels. Run on
version 3.1.0, it returns:

- `as.ab("TEICOPLANINE")`: avoparcin (`AVO`), not teicoplanin (`TEC`);
- `as.ab("PENICILLINE G")`: clometocillin (`CLM`), not benzylpenicillin (`PEN`);
- `as.ab("CLAVENTIN")`: amoxicillin/clavulanic acid (`AMC`), not
  ticarcillin/clavulanic acid (`TCC`).

The first two come from synonyms that AMR's own reference table holds on the
wrong line: the French names of teicoplanin sit on the avoparcin line, and
those of benzylpenicillin on the clometocillin line (AMR tag `v3.1.0`,
`data-raw/datasets/antimicrobials.txt`, lines 25 and 158; teicoplanin is
line 455). `add_custom_antimicrobial_synonyms()` refuses to move them.
The third repeats a mapping error that once moved isolates and denominators
in the v2 pipeline (`docs/findings.md`, entry of 2026-09-18). Nothing in an
automatic suggestion can object to such an error; only a person reading the
line can.

The v2 dictionaries are not a better foundation. `atb_regex_map.csv` maps
`CLOXA` labels to oxacillin and folds `GENTAMICINE FORTE` into gentamicin
(lines 21 and 44), two readings this decision reverses (chapter 06,
section 6).

## Consequences

- Every distinct organism and antibiotic label of the site gets a line in the
  register, with no frequency cut-off. Comment and technical fields get a line
  too, marked as not an antibiotic result, and are never passed to `as.ab()`.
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
- The register lives in the site adapter, like every mapping (ADR-0003). The
  handoff carries the validated identities; the core does not read the register
  or AMR.
- Who owns species, complex and group membership tables (for example the
  *Enterobacter cloacae* complex) is not decided here; it stays open in
  chapter 06.
- The AMR version is pinned so that a suggestion can be reproduced. Changing
  the version means rerunning the suggestions and reviewing the lines that
  change.
