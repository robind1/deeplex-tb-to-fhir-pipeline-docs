# Outputs

## Output directory

```text
results/
├── pipeline_info/          execution report, timeline, trace, DAG, software_versions.yml
├── qc/
│   ├── extraction_summary.tsv
│   └── coverage/           <id>.coverage.json
├── variants/               <id>.variants.json
├── lineage/                <id>.lineage.json
├── reports/                <id>.summary_report.txt
└── fhir/
    ├── genomic/            <id>.genomic.fhir.json           (PHI-free collection Bundle)
    ├── bundle/             <id>.bundle.fhir.json, link_summary.tsv  (optional transaction Bundle)
    ├── validation/         validation_summary.tsv, validation_<n>.json
    └── upload/             <id>.bundle.upload.json
```

## FHIR output layers

`TBtoFHIR-Deeplex` produces Deeplex genomic FHIR and `DiagnosticReport` resources only (no clinical
`Patient`, `Specimen`, `Encounter`, or `ServiceRequest` resources):

| Layer | Output | Contains |
| --- | --- | --- |
| Genomic (always) | `fhir/genomic/<id>.genomic.fhir.json` | PHI-free FHIR `collection` Bundle: `DiagnosticReport`, variant / susceptibility-panel / region-studied / lineage `Observation`s, `Device`, and `Provenance`. Subject is `Patient/<fid>-patient`. |
| Linked transaction (optional, with `--patient_mapping` or `--external_refs`) | `fhir/bundle/<id>.bundle.fhir.json` | FHIR `transaction` Bundle (`PUT` or `POST`) pointing `subject` to an existing server `Patient/<uuid>` and resolving every internal reference to `urn:uuid:...`. |

## Genomic bundle resources

### 1. Variant Observation

One per unique detected variant, LOINC `69548-6` (*Genetic variant assessment*), conforming to the
HL7 Genomics Reporting `variant` profile. Components:
- **Genomic reference sequence ID** (LOINC `48013-7`): `NC_000962.3`
- **Gene studied** (LOINC `48018-6`): canonical *M. tuberculosis* gene symbol coded with verified
  NCBI GeneID (or text-only if unmapped, such as `rplC` / `rrl`)
- **Amplicon target** (`deeplex-amplicon-target`): original Deeplex target name (e.g. `rpoB1`)
- **Codon / nucleotide change**:
  - `generic`: `deeplex-codon-change` (`valueString`, e.g. `tcg450ttg`)
  - `satusehat`: Kemkes `SP000800` (`valueCodeableConcept`)
- **Amino acid change**:
  - `generic`: `deeplex-aa-change` (`valueString`, e.g. `S450L`)
  - `satusehat`: LOINC `48005-3` (`http://varnomen.hgvs.org`, `NC_000962.3:p.(S450L)`)
- **Sample variant allelic frequency** (LOINC `81258-6`): `0.0`–`1.0` parsed from `Codon change (%)`
- **DNA change type** (LOINC `48019-4`): Sequence Ontology term when unambiguous
- **Variant reporting category** (`deeplex-variant-category`): `resistance`, `uncharacterised`, or
  `phylo_syn`
- **Medication assessed** (LOINC `51963-7`, SNOMED CT) and **clinical significance** (LOINC
  `53037-8`, WHO grade): one pair **per drug**
- **Resistance level** (`deeplex-resistance-level`): Deeplex resistance level text (e.g.
  `Resistant (rifampicin)`)

#### Example: Variant Observation (`generic` profile)

```json
{
  "resourceType": "Observation",
  "id": "sample4-obs-1",
  "meta": {
    "profile": [
      "http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/variant"
    ]
  },
  "status": "final",
  "category": [
    {
      "coding": [{
        "system": "http://terminology.hl7.org/CodeSystem/observation-category",
        "code": "laboratory",
        "display": "Laboratory"
      }]
    },
    {
      "coding": [{
        "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
        "code": "GE",
        "display": "Genetics"
      }]
    }
  ],
  "code": {
    "coding": [{
      "system": "http://loinc.org",
      "code": "69548-6",
      "display": "Genetic variant assessment"
    }]
  },
  "valueCodeableConcept": {
    "coding": [{
      "system": "http://loinc.org",
      "code": "LA9633-4",
      "display": "Present"
    }],
    "text": "Present"
  },
  "subject": { "reference": "Patient/sample4-patient" },
  "effectiveDateTime": "2026-01-15T00:00:00+00:00",
  "component": [
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "48013-7", "display": "Genomic reference sequence ID" }] },
      "valueCodeableConcept": {
        "coding": [{ "system": "http://www.ncbi.nlm.nih.gov/refseq", "code": "NC_000962.3", "display": "NC_000962.3" }],
        "text": "NC_000962.3"
      }
    },
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "48018-6", "display": "Gene studied [ID]" }] },
      "valueCodeableConcept": {
        "coding": [{ "system": "https://www.ncbi.nlm.nih.gov/gene", "code": "888164", "display": "rpoB" }],
        "text": "rpoB"
      }
    },
    {
      "code": { "coding": [{ "system": "http://terminology.spheres.id/CodeSystem/tbfhir-observation-code", "code": "deeplex-amplicon-target", "display": "Deeplex Myc-TB amplicon target" }] },
      "valueString": "rpoB1"
    },
    {
      "code": { "coding": [{ "system": "http://terminology.spheres.id/CodeSystem/tbfhir-observation-code", "code": "deeplex-codon-change", "display": "Deeplex Myc-TB codon or nucleotide change" }] },
      "valueString": "tcg450ttg"
    },
    {
      "code": { "coding": [{ "system": "http://terminology.spheres.id/CodeSystem/tbfhir-observation-code", "code": "deeplex-aa-change", "display": "Deeplex Myc-TB amino acid change" }] },
      "valueString": "S450L"
    },
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "81258-6", "display": "Sample variant allelic frequency [NFr]" }] },
      "valueQuantity": { "value": 0.1869, "system": "http://unitsofmeasure.org", "code": "1" }
    },
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "48019-4", "display": "DNA change type" }] },
      "valueCodeableConcept": {
        "coding": [{ "system": "http://www.sequenceontology.org", "code": "SO:0001583", "display": "missense_variant" }],
        "text": "missense_variant"
      }
    },
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "51963-7", "display": "Medication assessed [Identifier]" }] },
      "valueCodeableConcept": {
        "coding": [{ "system": "http://snomed.info/sct", "code": "29175007", "display": "Product containing rifampicin" }],
        "text": "rifampicin"
      }
    },
    {
      "code": { "coding": [{ "system": "http://loinc.org", "code": "53037-8", "display": "Genetic variation clinical significance [Imp]" }] },
      "valueCodeableConcept": {
        "coding": [{ "system": "http://terminology.spheres.id/CodeSystem/who-catalogue-grade", "code": "1", "display": "Assoc w R" }],
        "text": "Assoc w R (rifampicin)"
      }
    }
  ]
}
```

### 2. Drug Susceptibility Panel Observation

One Observation per sample, LOINC `89486-5`, containing 17 drug components (aligned with
`tb-to-fhir-full`; see [FHIR standards](FHIR.md#drug-susceptibility-codes)). Each drug takes one
of **three** states:

| State | LOINC | Meaning |
| --- | --- | --- |
| **Resistant** | `LA6676-6` | Resistance-associated variant detected (according to `--resistance_calling`) |
| **Susceptible** | `LA24225-7` | No resistance variant **and** all Deeplex amplicon targets for that drug met `coverage_min_depth` and `coverage_min_breadth` with no `low coverage` flag |
| **Indeterminate** | `LA9663-1` | No resistance variant, but the drug is untargeted by Deeplex (`delamanid`, `pretomanid`, `cycloserine`), a target failed coverage / flagged `low coverage`, `Metrics` is missing, or acceptability is `ND`/`NTM` |

```{warning}
**Absence of a detected mutation is not evidence of susceptibility.** `delamanid`, `pretomanid`,
and `cycloserine` are not assayed by Deeplex Myc-TB and are therefore always reported as
`Indeterminate` (`LA9663-1`) with an explicit explanation rather than falsely reported as
`Susceptible`.
```

#### Example: Susceptibility Panel snippet

```json
{
  "code": {
    "coding": [{ "system": "http://loinc.org", "code": "96109-4", "display": "Delamanid [Susceptibility] by Genotype method" }]
  },
  "valueCodeableConcept": {
    "coding": [{ "system": "http://loinc.org", "code": "LA9663-1", "display": "Indeterminate" }],
    "text": "Indeterminate - no resistance-associated mutation detected, but susceptibility cannot be confirmed (not targeted by the Deeplex Myc-TB assay panel; phenotypic DST or WGS is required)"
  }
}
```

### 3. Region-studied Observations

One per Deeplex amplicon target (`rpoB1`, `rpoB2`, `katG`, ..., `rv0678`) from the `Metrics` sheet,
LOINC `53041-0` (*DNA region of interest panel*). Components:
- **Gene studied** (LOINC `48018-6`, canonical H37Rv gene)
- **Genomic reference sequence ID** (LOINC `48013-7`, `NC_000962.3`)
- **Amplicon target** (`deeplex-amplicon-target`)
- **Mean depth** (LOINC `82121-5`)
- **Target coverage breadth** (`coverage-breadth`, percent)

### 4. Lineage Observation

LOINC `614-8`. Emitted whenever a lineage is resolved (omitted when `unknown`, e.g. `ND`/`NTM`).
Coded in `http://terminology.spheres.id/CodeSystem/mtb-lineage` (`satusehat` adds
`http://tb-lineage.org` as a secondary coding). Components (from `mtb-lineage-attribute`):

| Component | Value |
| --- | --- |
| `lineage-species` | Species best match (e.g. `Mycobacterium tuberculosis complex`) |
| `sequencing-acceptability` | Deeplex acceptability grade (`+++`, `++`, `+`, `-`) |
| `lineage-fraction` | Primary population fraction (`0.0`–`1.0`) |
| `mixed-infection` | Boolean (`true`) when mixed infection is detected |
| `minor-lineage` / `minor-lineage-fraction` | Minor population lineage code and fraction when mixed |
| `spoligotype-octal` / `spoligotype-sit` | Octal spoligotype and SIT number |

### 5. DiagnosticReport, Device, and Provenance

- **DiagnosticReport**:
  - `generic`: `genomic-report`, LOINC `51969-4` (with `81247-9` as secondary coding)
  - `satusehat`: `genomics-report`, LOINC `81247-9`, Kemkes `genomics` tag
  - Carries `result` references to all Observations, `conclusion`, `conclusionCode`, and
    base64-encoded HTML `presentedForm`
- **Device**: `TBtoFHIR-Deeplex` (SNOMED CT `706689003`), recording software version, source
  repository, assay platform (`Deeplex Myc-TB`), `--resistance_calling`, and coverage thresholds
- **Provenance**: links `DiagnosticReport` and every `Observation` to `Device` (`assembler`),
  optional `Organization` (`performer`), and derivation entity naming the source `.xlsx` file

## Drug resistance classification

The `DiagnosticReport` conclusion uses the first matching class in this order (identical to
`tb-to-fhir-full`):

| Classification | Criteria |
| --- | --- |
| **No resistance detected** | No resistance variant, and **all** 17 drug groups were assessable |
| **No resistance detected - partial** | No resistance variant, but some drugs could not be assessed (normal for pan-susceptible Deeplex runs because `delamanid`, `pretomanid`, and `cycloserine` are untargeted) |
| **Indeterminate** | No resistance variant, and no drug could be assessed (e.g., `ND`/`NTM` or missing `Metrics`) |
| **Drug-resistant - rifampicin not assessable** | Resistance detected, but rifampicin could not be assessed (`rpoB1`/`rpoB2` low coverage), so RR/MDR/pre-XDR/XDR cannot be decided |
| **XDR-TB** | MDR or RR + fluoroquinolone resistance + Group A (`bedaquiline` or `linezolid`) resistance |
| **Pre-XDR-TB** | MDR or RR + fluoroquinolone resistance |
| **MDR-TB** | Resistance to both isoniazid and rifampicin |
| **RR-TB** | Rifampicin resistance without isoniazid resistance (warns if isoniazid is Indeterminate) |
| **HR-TB** | Isoniazid resistance with rifampicin **assessed and susceptible** |
| **Streptomycin-, Ethionamide-, Pyrazinamide-, Ethambutol-, or Ciprofloxacin-resistant TB** | Resistance to that single drug group only |
| **Drug-resistant** | Any other resistance combination |

```{warning}
Classes that depend on rifampicin (`RR-TB`, `MDR-TB`, `Pre-XDR-TB`, `XDR-TB`, `HR-TB`) require
rifampicin to be assessable. `"Sensitive"` is never emitted.
```
