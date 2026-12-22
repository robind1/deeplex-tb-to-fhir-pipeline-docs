# Pipeline components

The Nextflow code is organised into one module per step (`modules/local/`) and reusable
subworkflows (`subworkflows/local/`). See [Pipeline architecture](architecture.md) for the full
dataflow diagram.

## Main workflow

**File:** `workflows/tbfhir_deeplex.nf`

Validates the samplesheet (`--input`, checked against `assets/schema_input.json`) or directory scan
(`--deeplex_dir`, ignoring `~$*.xlsx` lock files), verifies unique batch IDs, dispatches each
workbook to `DEEPLEX_EXTRACT`, fans out extracted per-sample JSONs in parallel to `SAMPLE_REPORT`
and the `FHIR` subworkflow, and collects tool/profile versions into
`pipeline_info/software_versions.yml`.

If two workbooks contain the same `sample_id`, joining `variants`, `lineage`, and `coverage`
channels with `failOnDuplicate: true` stops the run with an error rather than silently overwriting
a sample.

## Deeplex workbook extraction

**Files:** `bin/xlsx_reader.py`, `bin/deeplex_extract.py` (`modules/local/deeplex_extract.nf`)

1. **Pure-stdlib OpenXML reader (`bin/xlsx_reader.py`)**: reads `.xlsx` sheets, shared strings,
   inline strings, numeric/boolean cells, and cell fill styles directly via Python's `zipfile` and
   `xml.etree.ElementTree`, requiring no `pandas` or `openpyxl` at runtime.
2. **Dynamic header & sample ID resolution**: locates `Sample ID` and metadata columns by header
   name on every sheet (preventing Tab 1's leading row index column from shifting sample IDs).
   Validates each sample ID against `^[A-Za-z0-9][A-Za-z0-9._-]{0,39}$`, checks for FHIR ID
   collisions (`TB_001` vs `TB.001`), and warns on 16-digit NIK-like IDs.
3. **Variant parsing, allele frequency, and deduplication**:
   - Processes `Drug resistance variants`, `Uncharacterised variants`, and `Phylo_Syn variants`.
   - Filters non-variant placeholders (`wt`, `wt*`, `uncharact.`, `nd`, `ntm`, `susceptible`,
     `n/a`), while recording any `low coverage` cells into per-target coverage QC.
   - Extracts variant allele fraction from `Codon change (%)` (e.g., `tcg450ttg\n(18.690)` →
     `codon_change = "tcg450ttg"`, `allele_fraction = 0.1869`).
   - Canonicalizes Deeplex amplicon names to official *M. tuberculosis* H37Rv gene symbols
     (`rpoB1`/`rpoB2` → `rpoB`, `rrs1`/`rrs2` → `rrs`, `gidB` → `gid`, `rv0678` → `Rv0678`) while
     preserving the original `amplicon_target`.
   - Positionally aligns multi-drug pipe-delimited cells (e.g., `fabG1` under `INH-ETH` with
     `c-15t|c-15t` and `Resistant|Low` maps entry 0 to `isoniazid` and entry 1 to `ethionamide`).
   - Merges duplicate `(gene, codon_change)` entries across sheets with priority
     `resistance > uncharacterised > phylo_syn` so each unique variant becomes one Observation with
     per-drug pairs.
   - Infers Sequence Ontology (`48019-4`) DNA change types where unambiguous (`missense_variant`,
     `synonymous_variant`, `stop_gained`, `frameshift_variant`, `upstream_gene_variant`).
4. **Resistance calling (`--resistance_calling`)**:
   - `who_and_deeplex` (default): marks a `(variant, drug)` pair resistant when `Confidence` maps
     to WHO Group 1 (`Assoc w R`) or Group 2 (`Assoc w R - Interim`), **or** when a Tab 1 (`Drug
     resistance variants`) entry has `Resistance level` in `{Resistant, High, Moderate, Low}` (or
     legacy Deeplex `Confidence` in `{High, Moderate, Low}`) and is not WHO Group 3–5.
   - `who_only`: strict WHO Catalogue Groups 1–2 only.
5. **Coverage assessment (`Metrics` sheet)**:
   - Parses per-target `Mean Depth` and `Coverage Breadth` (`0..100%` normalized to `0..1`) for
     all 20 Deeplex targets.
   - A target is **adequate** when it has no `low coverage` flag, `mean_depth >= coverage_min_depth`
     (default `10`), and `breadth >= coverage_min_breadth` (default `0.95`).
   - Each of the 14 Deeplex-targeted drugs is **assessable** only when **all** of its target
     amplicons are adequate. The 3 untargeted panel drugs (`delamanid`, `pretomanid`, `cycloserine`)
     are always marked non-assessable.
   - When `Sequencing result acceptability` is `ND` or `NTM`, or when the `Metrics` sheet is
     absent, `coverage_assessed` is `false` so all non-resistant drugs become **Indeterminate**.
6. **Lineage & spoligotype parsing**:
   - Parses single and mixed-infection strings (e.g., `Lineage 2 (M. tuberculosis) : 20.15%
     Lineage 2.2.1 (M. tuberculosis) : 79.85%`), sorts populations descending by percentage, flags
     `mixed_infection`, converts lineage labels to FHIR-valid code tokens (`lineage2.2.1`,
     `other-than-4.9`, or `unknown`), and captures spoligotype (`binary`, `octal`, `sit`).

Outputs: `variants/<id>.variants.json`, `lineage/<id>.lineage.json`,
`qc/coverage/<id>.coverage.json`, and `qc/extraction_summary.tsv`.

## Sample report

**File:** `bin/generate_sample_report.py` (`modules/local/sample_report.nf`)

Writes a human-readable plain-text report per sample (`reports/<id>.summary_report.txt`) covering
sequencing QC & lineage/spoligotype, drug assessability, WHO Group 1/2/3/4–5 and non-WHO Tab-1
findings, and clinical summary.

## FHIR genomic step

**File:** `bin/tbfhir_genomic.py` (`modules/local/fhir_genomic.nf`)

Builds one PHI-free FHIR `collection` Bundle per sample (`fhir/genomic/<id>.genomic.fhir.json`)
with deterministic UUIDv5 `fullUrl`s and internal references rewritten to `urn:uuid:...`:
- a variant `Observation` (`69548-6`) per unique variant, with paired medication (`51963-7`) and
  clinical significance (`53037-8`) per drug
- the 17-drug susceptibility panel `Observation` (`89486-5`): `Resistant`, `Susceptible`, or
  `Indeterminate`
- a `region-studied` `Observation` (`53041-0`) per Deeplex target from `Metrics`
- a `lineage` `Observation` (`614-8`, omitted if `unknown`)
- `DiagnosticReport` with resistance classification and base64-encoded HTML `presentedForm`
- `Device` (`TBtoFHIR-Deeplex`) and `Provenance`

## External Patient UUID linking (optional)

**File:** `bin/link_fhir_bundle.py` (`modules/local/fhir_link.nf`)

Runs only when `--patient_mapping` or `--external_refs` is given. Rewrites the placeholder
`Patient/<fid>-patient` reference to the pre-existing server `Patient/<uuid>`, resolves all
internal references (`Device`, `DiagnosticReport`, `Observation`, `Provenance`) to their bundle
entry `urn:uuid:...`, and emits a FHIR `transaction` Bundle (`PUT` or `POST`) per mapped sample in
`fhir/bundle/<id>.bundle.fhir.json` plus `fhir/bundle/link_summary.tsv`.

## FHIR validation

**Files:** `modules/local/fhir_validate.nf`, `bin/summarize_validation.py`

Validates every genomic and linked Bundle using HAPI `validator_cli.jar` (`6.5.26`) against
`hl7.fhir.uv.genomics-reporting#3.0.0` and local CodeSystems in `assets/fhir/`:
- Runs offline by default (`--fhir_tx_server n/a`); unchecked external terminology messages are
  counted as warnings.
- Validates in batches of `--fhir_validation_batch_size` (default `50`).
- Fails the run on errors by default for `generic` and warns for `satusehat` (override with
  `--fail_on_validation_error true|false`).
- Outputs `fhir/validation/validation_summary.tsv` and `validation_<n>.json`.

## Upload (optional)

**Files:** `bin/upload_fhir.py`, `templates/upload.sh` (`modules/local/fhir_upload.nf`)

Runs only when `--fhir_server_url` is set. Uploads only linked `*.bundle.fhir.json` files that
passed validation, serially (`maxForks 1`), using Nextflow secrets (`TBFHIR_CLIENT_ID`,
`TBFHIR_CLIENT_SECRET`, and optional `TBFHIR_API_KEY`) with exponential backoff on HTTP 429.
Writes redacted response summaries to `fhir/upload/<id>.bundle.upload.json`.

## Run reports

Nextflow execution report, timeline, trace, DAG, and `software_versions.yml` are written to
`pipeline_info/`.
