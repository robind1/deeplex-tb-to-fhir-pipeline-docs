# Installation

## Requirements

- [Nextflow](https://www.nextflow.io/) **25.04 or later**, with Java 17 or later. On 26.04, use
  **26.04.2 or later**.
- **One** of the following to provide runtime tools:

| Profile | Provides the tools via |
| --- | --- |
| `-profile docker` (or `podman`) | pinned containers (`quay.io/biocontainers/python:3.12.12`, `eclipse-temurin:21-jre`) |
| `-profile singularity` (or `apptainer`) | the same images, e.g. on HPC |
| `-profile conda` (or `mamba`) | pinned `conda-forge` Python 3.12 and OpenJDK 21 |
| none | `python3` (≥ 3.10, standard library only) and `java` (≥ 17) on `PATH` |

Install Nextflow:

```bash
curl -s https://get.nextflow.io | bash
./nextflow -version
```

## Get the pipeline

Run straight from GitHub:

```bash
nextflow run oucru-id/tb-to-fhir-deeplex -r 2.0.0-dev -profile docker \
  --input samplesheet.csv --outdir results
```

Or clone and run locally:

```bash
git clone -b 2.0.0-dev https://github.com/oucru-id/tb-to-fhir-deeplex.git
cd tb-to-fhir-deeplex
nextflow run . -profile docker --input samplesheet.csv --outdir results
```

## Check the installation

Two test profiles use synthetic Deeplex workbooks bundled in `tests/data/`:

```bash
nextflow run . -profile test_stub -stub-run   # wiring only, no containers or tools needed
nextflow run . -profile test,docker           # end-to-end on 8 synthetic Deeplex samples + FHIR validation
```

The `test` run validates all 8 genomic Bundles and 6 linked transaction Bundles against HL7
Genomics Reporting IG 3.0.0 with **0 errors** in `results_test/fhir/validation/validation_summary.tsv`.

## Running without a profile

Because `bin/xlsx_reader.py` and `bin/upload_fhir.py` use only the Python 3 standard library, no
`pip install` or virtual environment is required to run the pipeline:

- `python3` ≥ 3.10 on `PATH`
- `java` ≥ 17 on `PATH` (only needed unless `--skip_fhir_validation` is set)

## Notes for container runs

- The FHIR validator downloads its IG packages (about 50 MB) into the task working directory on
  each container run. Without containers, it caches them in `~/.fhir`.
- Passing `--fhir_validator /path/to/validator_cli.jar` reuses a pre-downloaded jar offline.

## Uploading to a FHIR server

Upload is optional and runs only when `--fhir_server_url` is given. It sends only linked
`transaction` Bundles (which require `--patient_mapping` or `--external_refs`) that passed
validation, one at a time (`maxForks 1`). Credentials are stored as
[Nextflow secrets](https://docs.seqera.io/nextflow/secrets/), never as CLI parameters or files in
the repository:

```bash
nextflow secrets set TBFHIR_CLIENT_ID     '<client id>'
nextflow secrets set TBFHIR_CLIENT_SECRET '<client secret>'

nextflow run . -profile docker \
  --deeplex_dir /path/to/deeplex_xlsx \
  --patient_mapping /path/to/sampletopatientid_mapping.csv \
  --fhir_profile satusehat \
  --fhir_server_url https://<server>/fhir \
  --fhir_auth_url https://<sso>/realms/<realm> \
  --outdir results
```

- To also send an `X-Api-Key` header, set the `TBFHIR_API_KEY` secret and add
  `--fhir_upload_api_key`.
- `--bundle_request_method POST` emits `POST` transaction entries with server-assigned IDs (default
  is `PUT` with deterministic client IDs).
- For SATUSEHAT or federated FHIR gateways, test against staging/sandbox first.

### Standalone SATUSEHAT lookup helpers

The pipeline fetches its own OAuth2 token from `--fhir_auth_url` during upload. Helper scripts in
`tools/satusehat/` are available for manual pre-run Patient UUID lookup:

- `tools/satusehat/get_access_token.py`: reads `$TBFHIR_HOME/input_sso.json` and writes
  `$TBFHIR_HOME/access_token.json` with mode `0600` (default `$TBFHIR_HOME` is `~/.tbfhir`, outside
  the repository).
- `tools/satusehat/get_patient_by_nik.py`: queries `GET <fhir_base_url>/Patient?identifier=https://fhir.kemkes.go.id/id/nik|<nik>` to retrieve Patient UUIDs for populating your `patient_mapping` CSV.
- `tools/satusehat/get_patient_resource.py`: fetches full `Patient` resources by NIK or UUID.

```bash
python3 tools/satusehat/get_access_token.py
python3 tools/satusehat/get_patient_by_nik.py \
  --nik 1234567890123456 \
  --fhir_base_url "https://<server>/fhir"
```
