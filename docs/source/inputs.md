# Inputs

Provide Deeplex Myc-TB Excel workbooks (`.xlsx`) either through a samplesheet CSV (recommended) or
by pointing at a directory with `--deeplex_dir`.

## Samplesheet (recommended)

A CSV with columns `batch,deeplex_xlsx` (validated against `assets/schema_input.json`):

```text
batch,deeplex_xlsx
run01,/data/deeplex_run_01.xlsx
run02,/data/deeplex_run_02.xlsx
```

```bash
nextflow run . -profile docker --input samplesheet.csv --outdir results
```

- `batch`: 1–40 characters (`A-Z`, `a-z`, `0-9`, `.`, `_`, `-`, starting with a letter or digit),
  unique across the samplesheet.
- `deeplex_xlsx`: path to an existing `.xlsx` file without spaces. One workbook may contain one or
  many samples (typically 1–96 per Deeplex run).

## Directory mode

```bash
nextflow run . -profile docker --deeplex_dir /data/Deeplex --outdir results
```

Scans `*.xlsx` in the directory, automatically ignoring temporary Excel lock files (`~$*.xlsx`).

## Expected Deeplex workbook sheets

The extractor (`bin/deeplex_extract.py`) reads standard Deeplex Myc-TB Excel exports containing:

| Sheet | Required | Content used |
| --- | --- | --- |
| `Drug resistance variants` | At least one variant sheet required | Sample ID, acceptability (`+++`/`++`/`+`/`-`/`ND`/`NTM`), composite breadth/depth, species best match, resistance variants (`Codon change (%)`, `Amino Acid change`, `Confidence`, `Resistance level`), `low coverage` flags, spoligotype, SNP-based lineage, mixed-infection flag. |
| `Uncharacterised variants` | Optional | Uncharacterised variants (deduplicated against resistance variants). |
| `Phylo_Syn variants` | Optional | Phylogenetic and synonymous variants (deduplicated against Tabs 1–2). |
| `Metrics` | Strongly recommended | Per-target `Mean Depth` and `Coverage Breadth` for all 20 Deeplex targets (`rpoB1`, `rpoB2`, `katG`, `ahpC`, `inhA`, `fabG1`, `pncA`, `embB`, `gidB`, `rpsL`, `gyrA`, `gyrB`, `eis`, `rrs1`, `rrs2`, `tlyA`, `ethA`, `rplC`, `rrl`, `rv0678`). |

The `Sample ID` column is located dynamically from header Row 1 on every sheet (so Tab 1's leading
row-number column never shifts or corrupts sample identifiers).

```{warning}
**Sample IDs** inside workbooks must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,39}$` and be unique across
all workbooks, including after conversion to a FHIR ID (`TB_001` and `TB.001` both become
`TB-001`). Use laboratory accessions—never 16-digit national IDs (NIKs). Sample IDs appear in the
PHI-free genomic bundles, and the pipeline emits a warning if a sample ID resembles a 16-digit NIK.
```

```{warning}
**Workbooks without a `Metrics` sheet cannot produce susceptible calls.** If the `Metrics` sheet is
missing or lacks a row for a sample, `coverage_assessed` is set to `false` and every non-resistant
drug is reported **Indeterminate**.
```

## External Patient UUID linking (optional)

`TBtoFHIR-Deeplex` produces **Deeplex FHIR + `DiagnosticReport` resources only** (it does not
generate clinical `Patient`, `Specimen`, `Encounter`, or `ServiceRequest` resources). To bind
genomic outputs to `Patient` resources that already exist on your FHIR server and emit
`transaction` Bundles ready for upload, pass either or both of:

### 1. Patient mapping CSV (`--patient_mapping`)

A CSV with columns `sample_id,patient_uuid` (template in `assets/patient_mapping_template.csv`):

```text
sample_id,patient_uuid
TB0001,ca50bdb3-81af-40ce-a525-57ea69728638
TB0002,4aa99aac-df42-47f0-97da-5de14be48056
```

### 2. External references JSON (`--external_refs`)

A JSON mapping `sample_id` (or FHIR ID) to server resource IDs:

```json
{
  "TB0001": {
    "Patient": "ca50bdb3-81af-40ce-a525-57ea69728638"
  }
}
```

Keep real mapping files outside the repository. Samples without a mapping entry still receive a
PHI-free genomic Bundle in `fhir/genomic/` and are recorded as `missing_mapping` in
`fhir/bundle/link_summary.tsv` (unless `--require_mapping` is set).
