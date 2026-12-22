# Overview

[TBtoFHIR-Deeplex](https://github.com/oucru-id/tb-to-fhir-deeplex) is a Nextflow pipeline for
converting *Mycobacterium tuberculosis* **Deeplex® Myc-TB** Excel genomic reports into HL7 FHIR R4
resources (`DiagnosticReport`, genomic `Observation`s, `Device`, and `Provenance`) that conform to
the [Genomics Reporting IG 3.0.0](https://hl7.org/fhir/uv/genomics-reporting/STU3/). It is the
targeted-amplicon sibling of [TBtoFHIR](https://github.com/oucru-id/tb-to-fhir-full), sharing the
same Nextflow DSL2 modular architecture, FHIR terminology, validation, and security model.

## Key features

- **Zero external Python dependencies**: reads Deeplex `.xlsx` workbooks (`Drug resistance
  variants`, `Uncharacterised variants`, `Phylo_Syn variants`, and `Metrics`) using a pure Python 3
  standard-library OpenXML parser, so all Python steps run directly in standard BioContainers
  (`quay.io/biocontainers/python:3.12.12`) or bare Python ≥ 3.10.
- **Accurate multi-sheet extraction**: dynamically locates `Sample ID` on every sheet (handling
  Tab 1's leading row index column), preserves exact laboratory accession IDs, extracts variant
  allele frequencies (`%`) as LOINC `81258-6`, aligns multi-drug pipe-delimited targets (such as
  `INH-ETH / fabG1`), deduplicates variants across sheets, and filters non-variant placeholders
  (`wt*`, `uncharact.`).
- **Configurable resistance calling**:
  - `--resistance_calling who_and_deeplex` (default): calls resistance from WHO Catalogue Groups
    1–2 (*Assoc w R* / *Assoc w R - Interim*) **or** Tab 1 Deeplex resistance levels (*Resistant*,
    *High*, *Moderate*, *Low*), matching Deeplex's Resistotype (including compensatory or
    non-WHO-graded calls such as `ahpC` promoter variants).
  - `--resistance_calling who_only`: strict WHO Groups 1–2 only.
- **Coverage-gated 3-state susceptibility**: reads per-target `Mean Depth` and `Coverage Breadth`
  from the `Metrics` sheet together with Tab 1 `low coverage` flags and `Sequencing result
  acceptability` (`+++`, `++`, `+`, `-`, `ND`, `NTM`). A drug is reported **Susceptible** only when
  all of its Deeplex target amplicons meet the depth and breadth thresholds. Untargeted drugs
  (`delamanid`, `pretomanid`, `cycloserine`) and inadequately covered targets are always reported
  **Indeterminate**.
- **Structured lineage & mixed-infection reporting**: parses primary and minor lineage populations,
  percentages, mixed-infection flags, spoligotype (octal / SIT), and sequencing acceptability.
- **Deeplex FHIR + `DiagnosticReport` only**: does not build clinical `Patient`, `Specimen`,
  `Encounter`, or `ServiceRequest` resources. By default it outputs PHI-free genomic Bundles
  (`subject: Patient/<id>-patient`). Optionally, `--patient_mapping` or `--external_refs` links
  samples to pre-existing server `Patient/<uuid>` resources to emit FHIR `transaction` Bundles.
- **Two FHIR profiles**:
  - `generic` (default): plain HL7 Genomics Reporting IG 3.0.0.
  - `satusehat`: adds Indonesian Ministry of Health SATUSEHAT / Kemkes profiles, `genomics` tag,
    and Kemkes codings (`SP000478`–`SP000481`, `SP000800`, `48005-3`, `TB-SO`, `OV000435`).
- **Built-in HL7 FHIR validation & secret-gated upload**: validates bundles offline with pinned
  HAPI `validator_cli.jar` (`6.5.26`) against `hl7.fhir.uv.genomics-reporting#3.0.0` and project
  CodeSystems, and uploads only validated linked bundles using Nextflow secrets.

## What a run produces

For each sample extracted from one or more Deeplex `.xlsx` workbooks:
- structured extraction JSONs (`variants/<id>.variants.json`, `lineage/<id>.lineage.json`,
  `qc/coverage/<id>.coverage.json`) and a batch table (`qc/extraction_summary.tsv`)
- a plain-text summary report (`reports/<id>.summary_report.txt`)
- a PHI-free FHIR genomic `collection` Bundle (`fhir/genomic/<id>.genomic.fhir.json`) containing
  `DiagnosticReport`, variant / susceptibility-panel / region-studied / lineage `Observation`s,
  `Device`, and `Provenance`
- with `--patient_mapping` or `--external_refs`, a FHIR `transaction` Bundle
  (`fhir/bundle/<id>.bundle.fhir.json`) linked to an existing server `Patient/<uuid>`
- HAPI FHIR validation results (`fhir/validation/validation_summary.tsv`)

## Repository layout

```text
tb-to-fhir-deeplex
├── main.nf                       entry point and nf-schema parameter validation
├── workflows/tbfhir_deeplex.nf   main workflow
├── subworkflows/local/           utils_params, fhir
├── modules/local/                deeplex_extract, sample_report, fhir_genomic, fhir_link,
│                                 fhir_validate, fhir_upload
├── bin/                          stdlib-only Python scripts (xlsx_reader, deeplex_extract,
│                                 tbfhir_genomic, link_fhir_bundle, upload_fhir, etc.)
├── conf/                         base resources, output layout, test profiles
├── assets/                       samplesheet schema, FHIR CodeSystems, patient mapping template
├── data/                         optional gene_ncbi_map.tsv overrides
├── templates/                    shared upload shell template
├── tools/dev/                    PHI and credential commit guard (check_no_phi.py)
├── tools/satusehat/              standalone SATUSEHAT OAuth token & Patient UUID lookup helpers
├── tests/                        pytest suite and synthetic Deeplex .xlsx fixtures
├── nextflow.config               manifest, parameters, and execution profiles
└── nextflow_schema.json          JSON Schema for CLI validation and --help
```
