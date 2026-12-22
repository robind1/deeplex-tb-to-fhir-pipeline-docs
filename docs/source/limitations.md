# Known limitations

## Targeted amplicon panel coverage

Deeplex Myc-TB sequences 18 resistance-associated genomic targets across 20 amplicons covering 13
drug abbreviations (14 drugs on the 17-drug FHIR susceptibility panel):

- **`delamanid`, `pretomanid`, and `cycloserine` are not assayed** by Deeplex Myc-TB and are always
  reported as **Indeterminate** (`LA9663-1`). Consequently, a sample with zero detected resistance
  mutations and full coverage of all 20 targets is classified as **No resistance detected -
  partial** rather than **No resistance detected** (`TB-SO` is not asserted without assaying those
  drugs).
- Resistance mediated by loci outside the Deeplex panel (for example `atpE` or `pepQ` for
  bedaquiline, `ddn`/`fbiA`–`fbiC`/`fgd1` for nitroimidazoles, or large whole-gene deletions not
  flagged as `low coverage`) cannot be detected from Deeplex Excel reports.

## No genomic coordinates in Deeplex Excel exports

Unlike WGS/VCF workflows (`tb-to-fhir-full`), Deeplex Excel exports report target-relative codon
changes (`tcg450ttg`, `c-15t`) and amino-acid substitutions (`S450L`) rather than H37Rv genomic
coordinates. Variant Observations therefore carry `deeplex-codon-change` / `deeplex-aa-change` (or
`SP000800` / `48005-3` in `satusehat`) instead of gHGVS (`81290-9`) and `81254-5` start–end
coordinates.

## Non-WHO-graded Tab 1 resistance calls

Deeplex's `Drug resistance variants` tab occasionally reports mutations with `Confidence = n/a` and
`Resistance level = Resistant` (for example `ahpC` promoter variants such as `g-48a` drawn from
non-WHO literature databases):

- Under the default `--resistance_calling who_and_deeplex`, these Tab 1 variants are called
  **Resistant** to stay consistent with Deeplex's own `Resistotype` summary.
- Pass `--resistance_calling who_only` if your reporting policy requires strict WHO Catalogue
  Groups 1–2 only.

## Target-level coverage metrics

The Deeplex `Metrics` sheet reports per-target `Mean Depth` and `Coverage Breadth` (percent of
target positions able to call ≥ 80–100% subpopulations), rather than per-base depth tracks. A target
passes the coverage gate when `low coverage` is absent, `mean_depth >= coverage_min_depth` (10×),
and `breadth >= coverage_min_breadth` (95%). Missing a small fraction of bases within a target may
still affect detection of low-frequency heteroresistant subpopulations below the sample's
acceptability grade (`+++` ≥ 3%, `++` ≥ 10%, `+` ≥ 80%).

## Genes without a built-in NCBI GeneID

`rplC` and `rrl` are omitted from the built-in NCBI GeneID map (matching `tb-to-fhir-full`) and are
emitted as text-only in `48018-6` (`Gene studied [ID]`). Add verified NCBI GeneIDs to
`data/gene_ncbi_map.tsv` or pass a custom TSV via `--gene_map`.

## Offline validation of the `satusehat` profile

The `satusehat` profile declares the legacy HL7 Genomics Reporting v2 profile URL (`genomics-report`)
and Kemkes StructureDefinitions to match SATUSEHAT expectations. When HAPI FHIR Validator runs
against IG 3.0.0 offline, slicing checks on `genomics-report` emit errors that do not occur under
`generic`. For that reason `--fail_on_validation_error` defaults to `true` for `generic` and
`false` for `satusehat`.
