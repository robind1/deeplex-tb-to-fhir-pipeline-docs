# Version

## Pipeline version

**2.0.0**

## Software and runtime

| Component | Version |
| --- | --- |
| Nextflow | ≥ 25.04 (26.04.2+ on 26.04) |
| `nf-schema` plugin | 2.5.1 |
| Python (container / conda) | 3.12 (`quay.io/biocontainers/python:3.12.12`, stdlib only) |
| Java (container / conda) | 21 (`eclipse-temurin:21-jre`) |
| HL7 FHIR validator | 6.5.26 (`hl7.fhir.uv.genomics-reporting#3.0.0`) |

The exact versions and configuration used in a run are recorded in
`pipeline_info/software_versions.yml`.

## Assay and reference standards

- **Assay platform**: [Deeplex® Myc-TB](https://www.deeplex.com/deeplex-myc-tb-tuberculosis-drug-resistance-diagnostic-kit/)
- **Reference genome**: *Mycobacterium tuberculosis* H37Rv
  ([NC_000962.3](https://www.ncbi.nlm.nih.gov/nuccore/NC_000962.3))
- **Resistance grading**:
  [WHO Catalogue of mutations in *Mycobacterium tuberculosis* complex, 2nd edition](https://www.who.int/publications/i/item/9789240082410) (WHO, 2023)

## Changelog

See [CHANGELOG.md](https://github.com/oucru-id/tb-to-fhir-deeplex/blob/2.0.0-dev/CHANGELOG.md).

### v2.0.0
- Aligned architecture with `oucru-id/tb-to-fhir-full` (`v2.0.2`): `manifest`, `nf-schema@2.5.1`,
  `nextflow_schema.json`, `assets/schema_input.json`, modular `conf/`, `workflows/`,
  `subworkflows/local/`, `modules/local/` with `stub:` blocks, executable `bin/` scripts, and
  BioContainers / Conda profiles.
- Replaced `pandas`/`openpyxl`/`requests` with pure-stdlib `bin/xlsx_reader.py` and
  `bin/upload_fhir.py`.
- Fixed `Sample ID` column detection across sheets (Tab 1 leading row index column), filtered
  `"uncharact."` placeholders, deduplicated cross-sheet variants, aligned multi-drug pipe-delimited
  entries (`INH-ETH / fabG1`), and extracted allele frequencies (`81258-6`).
- Added `--resistance_calling who_and_deeplex` (default) and `who_only`.
- Added 3-state coverage-gated susceptibility (`Resistant`, `Susceptible`, `Indeterminate`) driven
  by the `Metrics` sheet, `low coverage` flags, and acceptability grades; marked untargeted
  `delamanid`, `pretomanid`, and `cycloserine` as `Indeterminate`.
- Added `region-studied`, structured mixed-infection/spoligotype `lineage`, `Device`, `Provenance`,
  deterministic `uuid5` `fullUrl`s, dual profiles (`generic` / `satusehat`), HAPI FHIR Validator
  gating, Nextflow secrets upload, `tools/satusehat/` (`$TBFHIR_HOME`), PHI guard, `pytest` suite,
  and GitHub Actions CI.
- Renamed `--results_dir` to `--outdir` and `--mapping_file` to `--patient_mapping`.

### v1.4.2
- Fixed drug susceptibility panel R or S logic.

### v1.4.1
- Added sample-to-patient UUID mapping and standalone OAuth token helper script.
- Added Docker support.

### v1.4.0
- Dedicated Deeplex Excel-to-FHIR pipeline with custom Deeplex codon change coding.

## References

1. World Health Organization (2023). *Catalogue of mutations in Mycobacterium tuberculosis complex
   and their association with drug resistance, 2nd ed.*
   [WHO publication](https://www.who.int/publications/i/item/9789240082410).
2. Di Tommaso, P., et al. (2017). *Nextflow enables reproducible computational workflows*.
   [Nature Biotechnology](https://www.nature.com/articles/nbt.3820).
3. HL7 International. *Genomics Reporting Implementation Guide 3.0.0*.
   [hl7.org](https://hl7.org/fhir/uv/genomics-reporting/STU3/).
