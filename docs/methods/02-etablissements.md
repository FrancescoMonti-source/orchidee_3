# 02 - Establishments included and excluded

Status: **settled**. Four decisions, four witnesses, zero unproven. Zero open.

---

## What SPARES says

> Tous les établissements de santé ayant une activité d'hospitalisation complète et/ou
> d'hospitalisation de semaine ainsi que les EHPAD comportant une pharmacie à usage
> intérieur (PUI) sont inclus dans la surveillance (voir liste des établissements en
> annexe 2). (p. 9)

> Les établissements de santé de type maison d'enfant à caractère sanitaire et social
> (MECSS), les établissements d'hospitalisation à domicile (HAD) et les établissements
> de dialyse ambulatoire ne sont pas concernés par la surveillance SPARES [...]. (p. 9)

---

## What SPF asks

SPF asks for resistance indicators stratified by activity sector and by department of the
establishment (SPF p. 5), and for stratification by establishment among the medium-term
objectives (SPF p. 7). It asks for consumption indicators by establishment and by
department (SPF p. 6), and states the aim of comparing indicators within the territory
(SPF p. 5). It raises whether residential facilities (EHPAD) attached to hospitals are in
the perimeter as an open question (SPF p. 6).

---

## What ORCHIDEE does

### 1. Inpatient Perimeter and Residential Care Boundary
- **Included**: All healthcare units with complete or weekly inpatient hospitalisation (`CODE_TA ∈ {03, 20}`) within eligible clinical sectors (Medicine, Surgery, Intensive Care, Rehabilitation, Long-term Care, Pediatrics, Obstetrics; see `03-activites.md`).
- **Excluded**:
  - Residential elderly nursing homes (**EHPAD**), whether standalone or attached to a hospital group, are **excluded from acute hospital surveillance**. Residential colonisation and carriage profiles belong to community/geriatric surveillance (such as the national PRIMO mission) and must not be confounded with acute hospital bacteremias and ICU incidence densities.
  - Hospitalisation at home (**HAD**), ambulatory dialysis, and **MECSS** are excluded.

### 2. Multi-Site Identification via Functional Units (UF)
In routine hospital data warehouses (such as Rouen's EDSH), individual clinical rows carry the functional unit code (`SEJUF`), but do not carry a bare establishment identification number:
- ORCHIDEE runs against the hospital group's clinical data warehouse as a unified execution representing the legal entity (**FINESS juridique**, e.g. `760780248` for CHU de Rouen).
- The annual establishment structure (`unit_mapping`, see [chapter 05](05-structure.md)) maps each UF (`SEJUF`) to one geographic site code (`finess_geo`). Several UFs can share the same **FINESS géographique**, for example that of Hôpital Charles-Nicolle (`760000399`) or Hôpital de Bois-Guillaume (`760000407`):
  $$\text{SEJUF} \longrightarrow \text{finess\_geo}$$
- Data is **never split into artificial separate database extracts**. Instead, physical site identity is modeled as a native stratum dimension within the single **tall indicator table** (`ADR-0008`):
  - `stratum_dimension = "overall"`: represents the whole hospital group (*FINESS juridique*).
  - `stratum_dimension = "finess_geo"`: represents the site-specific indicator for that physical campus (*FINESS géographique*).

### 3. Geographic Site Attribution

For each perimeter, first assign the isolate to a UF under
[chapter 05](05-structure.md). Then look up that UF's `finess_geo` in the
annual establishment structure. When chapter 05 attributes a sample to an
active inpatient movement at collection time, use that movement's UF.

For a diagnostic sample collected in Emergency before inpatient admission:

- `emergency_ta10` uses the Emergency UF and its geographic site.
- `spares_ed24h`, when the linkage succeeds, uses the first eligible receiving
  inpatient UF and its geographic site
  ([ADR-0009](../adr/0009-emergency-pre-admission-samples-link-to-inpatient-stay.md)).

The two UFs can map to the same geographic site or to different sites. For
hospitalisation exposure, look up the geographic site of each eligible movement
interval from its own UF using the same structure snapshot. See
[chapter 04](04-donnees-activite.md).

---

## Decisions

All witnesses measured on real Rouen data (`data/bact22_24`, `data/pmsi`, `ref/rouen/establishment_structure_2025.xlsx`).

| # | Decision | Chosen | Alternative | Witness |
|---|---|---|---|---|
| 02.1 | Residential care (EHPAD) | excluded from acute surveillance | pooled with acute hospital | prevents chronic elderly carriage from distorting acute inpatient resistance rates; EHPAD reported to PRIMO |
| 02.2 | Data warehouse scope | unified run over legal establishment (*FINESS juridique*) | partition extract by physical site | eliminates operational ETL duplication; whole hospital group processed in one pass |
| 02.3 | Multi-site granularity | stratum dimension in tall indicator table (`finess_geo`) | separate files per physical campus | single deliverable answers both whole-group reporting and site-specific benchmarking (`ADR-0008`) |
| 02.4 | Geographic site attribution | use the FINESS geographic code of the UF assigned by the perimeter | always use the collection campus | inpatient attribution follows the active movement at collection time, and pre-admission linkage uses the receiving UF ([chapter 05](05-structure.md)) |

Unproven: **0 of 4**.

---

## Open

None. Chapter 02 is settled.
