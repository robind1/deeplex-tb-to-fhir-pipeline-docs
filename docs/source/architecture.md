# Pipeline architecture

Each Deeplex Myc-TB Excel workbook is extracted into per-sample JSONs (variants, lineage, and
target coverage), which fan out in parallel to generate plain-text reports and PHI-free HL7 FHIR
genomic Bundles. Linking to pre-existing server `Patient/<uuid>` references and uploading validated
transaction Bundles run only when their parameters are provided.

```mermaid
flowchart TD
    IN[/"Samplesheet CSV or --deeplex_dir (*.xlsx)"/]
    IN --> EXT["DEEPLEX_EXTRACT<br/>Pure-stdlib .xlsx parser (4 sheets)"]
    EXT --> VAR["variants/*.variants.json"]
    EXT --> LIN["lineage/*.lineage.json"]
    EXT --> COV["qc/coverage/*.coverage.json"]
    VAR & LIN & COV --> REP["SAMPLE_REPORT<br/>reports/*.summary_report.txt"]
    VAR & LIN & COV --> GEN["FHIR_GENOMIC<br/>fhir/genomic/*.genomic.fhir.json<br/>(PHI-free collection Bundle)"]
    MAP[/"--patient_mapping CSV or<br/>--external_refs JSON (optional)"/] --> LINK
    GEN --> LINK["FHIR_LINK (optional)<br/>fhir/bundle/*.bundle.fhir.json<br/>(transaction Bundle)"]
    GEN & LINK --> VAL["FHIR_VALIDATE + SUMMARY<br/>HAPI validator + IG 3.0.0 + assets/fhir/"]
    VAL -->|"passed *.bundle.fhir.json"| UP["FHIR_UPLOAD (optional)<br/>maxForks 1 · Nextflow secrets"]
```
