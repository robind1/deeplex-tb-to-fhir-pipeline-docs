# Configuration

Every parameter is defined in
[`nextflow_schema.json`](https://github.com/oucru-id/tb-to-fhir-deeplex/blob/2.0.0-dev/nextflow_schema.json)
and listed by `nextflow run . --help`. All values are type-checked against the schema before any
process runs.

## Most used parameters

| Parameter | Default | Purpose |
| --- | --- | --- |
| `--input` | | Samplesheet CSV (`batch,deeplex_xlsx`; see [Inputs](inputs.md)) |
| `--deeplex_dir` | | Directory of Deeplex `*.xlsx` workbooks |
| `--outdir` | `results` | Output directory |
| `--resistance_calling` | `who_and_deeplex` | `who_and_deeplex` or `who_only` |
| `--coverage_min_depth` / `--coverage_min_breadth` | `10` / `0.95` | Per-target `Metrics` depth and breadth required for a `Susceptible` call |
| `--fhir_profile` | `generic` | `generic` (IG 3.0.0) or `satusehat` (Kemkes; see [FHIR standards](FHIR.md)) |
| `--patient_mapping` | | CSV (`sample_id,patient_uuid`) to build linked `transaction` Bundles |
| `--performer_org_id` | | Performing laboratory Organization ID on `DiagnosticReport` and `Observation`s |
| `--skip_fhir_validation` | `false` | Skip the HL7 FHIR validator |

## All parameters

### Input and output

| Parameter | Default | Description |
| --- | --- | --- |
| `input` | | Samplesheet CSV with columns `batch,deeplex_xlsx`. |
| `deeplex_dir` | | Directory of Deeplex Myc-TB Excel workbooks (`*.xlsx`). |
| `outdir` | `results` | Output directory. (`--results_dir` was removed in 2.0.0.) |

### Deeplex extraction and coverage thresholds

| Parameter | Default | Description |
| --- | --- | --- |
| `gene_map` | `data/gene_ncbi_map.tsv` | Optional TSV (`gene<TAB>ncbi_gene_id`) extending the built-in NCBI GeneID map. |
| `resistance_calling` | `who_and_deeplex` | `who_and_deeplex`: call resistance from WHO Groups 1–2 OR Tab 1 Deeplex resistance levels (`Resistant`, `High`, `Moderate`, `Low`). `who_only`: strict WHO Groups 1–2 only. |
| `coverage_min_depth` | `10` | Minimum Deeplex target `Mean Depth` (`Metrics` sheet) for a target to count as adequately covered. |
| `coverage_min_breadth` | `0.95` | Minimum Deeplex target `Coverage Breadth` fraction (`0..1`, from `Metrics` `0..100%`) for a drug to be assessable. |

### FHIR output

| Parameter | Default | Description |
| --- | --- | --- |
| `fhir_profile` | `generic` | `generic`: HL7 Genomics Reporting IG 3.0.0 only. `satusehat`: adds Kemkes profiles, `genomics` tag, and Kemkes codings. |
| `performer_org_id` | | FHIR ID of the performing laboratory Organization (`performer` on `DiagnosticReport`, `Observation`s, and `Provenance`). |
| `performer_org_name` | | Display name for the performing laboratory. |
| `identifier_system_base` | | Base URI for business identifiers in the `generic` profile (omitted if unset). |

### External Patient UUID linking (optional)

| Parameter | Default | Description |
| --- | --- | --- |
| `patient_mapping` | | CSV with columns `sample_id,patient_uuid` mapping samples to pre-existing server Patient UUIDs. (`--mapping_file` was removed in 2.0.0.) |
| `external_refs` | | JSON `{fhir_id: {"Patient": "<server uuid>"}}` for resources that already exist on the FHIR server. |
| `require_mapping` | `false` | Fail when a sample has no Patient UUID mapping (default: warn and emit genomic Bundle only). |
| `bundle_request_method` | `PUT` | `PUT` (client-assigned deterministic IDs) or `POST` (server-assigned IDs). |

### FHIR validation

| Parameter | Default | Description |
| --- | --- | --- |
| `skip_fhir_validation` | `false` | Do not run the HL7 FHIR validator. |
| `fhir_validator` | pinned HAPI FHIR `6.5.26` release | `validator_cli.jar`: local path or URL. |
| `fhir_ig` | `hl7.fhir.uv.genomics-reporting#3.0.0` | Implementation guide package to validate against. |
| `fhir_tx_server` | `n/a` | Terminology server for code validation; `n/a` validates offline without external calls. |
| `fail_on_validation_error` | `true` for `generic`, `false` for `satusehat` | Stop the run when any bundle has validation errors. |
| `fhir_validation_batch_size` | `50` | Number of bundle files validated per validator process. |

### FHIR upload

| Parameter | Default | Description |
| --- | --- | --- |
| `fhir_server_url` | | FHIR server base URL. Upload runs only when set (requires `--patient_mapping` or `--external_refs`). |
| `fhir_auth_url` | | OAuth2/OIDC realm URL for the client-credentials token. |
| `fhir_upload_api_key` | `false` | Also send the `TBFHIR_API_KEY` Nextflow secret as an `X-Api-Key` header. |

Credentials are provided through Nextflow secrets; see
[Uploading to a FHIR server](installation.md#uploading-to-a-fhir-server).

### Resource limits

| Parameter | Default | Description |
| --- | --- | --- |
| `max_cpus` | `8` (capped to host CPUs) | Most CPUs any task may request. |
| `max_memory` | `8 GB` | Most memory any task may request. |
| `max_time` | `4h` | Longest any task may run. |
| `trace_report_suffix` | start time | Suffix for `pipeline_info/` report filenames. |

Tasks that fail with transient exit codes (`130`–`145`, `104`) are retried once with scaled memory
up to `--max_memory`.
