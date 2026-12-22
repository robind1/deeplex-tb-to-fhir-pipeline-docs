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

## Changelog

See [CHANGELOG.md](https://github.com/oucru-id/tb-to-fhir-deeplex/blob/2.0.0-dev/CHANGELOG.md).

## References

1. World Health Organization (2023). *Catalogue of mutations in Mycobacterium tuberculosis complex
   and their association with drug resistance, 2nd ed.*
   [WHO publication](https://www.who.int/publications/i/item/9789240082410).
2. Di Tommaso, P., et al. (2017). *Nextflow enables reproducible computational workflows*.
   [Nature Biotechnology](https://www.nature.com/articles/nbt.3820).
3. HL7 International. *Genomics Reporting Implementation Guide 3.0.0*.
   [hl7.org](https://hl7.org/fhir/uv/genomics-reporting/STU3/).
