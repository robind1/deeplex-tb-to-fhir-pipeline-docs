# FHIR standards

`TBtoFHIR-Deeplex` emits HL7 FHIR R4 resources conforming to the
[Genomics Reporting IG 3.0.0](https://hl7.org/fhir/uv/genomics-reporting/STU3/). Select the output
profile with `--fhir_profile`:

- **`generic`** (default): pure HL7 Genomics Reporting IG 3.0.0 with zero Kemkes-specific content
  (validates with **0 errors** under HAPI FHIR Validator).
- **`satusehat`**: adds Indonesian Ministry of Health SATUSEHAT / Kemkes profiles, `genomics` tag,
  and Kemkes codings.

## Profiles

Genomics Reporting profiles are under
`http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/`, and Kemkes profiles under
`https://fhir.kemkes.go.id/r4/StructureDefinition/`.

| Resource | `generic` | `satusehat` |
| --- | --- | --- |
| Variant Observation | Genomics Reporting `variant` | same (+ `genomics` tag) |
| Susceptibility panel Observation | base `Observation` | base `Observation` |
| Lineage Observation | base `Observation` | base `Observation` (+ `genomics` tag) |
| Region-studied Observation | no profile declared | Genomics Reporting `region-studied` (+ `genomics` tag) |
| DiagnosticReport | Genomics Reporting `genomic-report` | Genomics Reporting `genomics-report` (+ `genomics` tag) |
| Device, Provenance | base FHIR R4 | base FHIR R4 (+ `genomics` tag) |
| Transaction Bundle (`fhir/bundle/`) | base FHIR R4 | Kemkes `Bundle` |

## LOINC codes

| Code | Display | Used in |
| --- | --- | --- |
| `69548-6` | Genetic variant assessment | Variant Observation (value `LA9633-4` Present) |
| `89486-5` | Mycobacterial susceptibility panel Qualitative by Genotype method | Susceptibility panel Observation |
| `53041-0` | DNA region of interest panel | Region-studied Observation |
| `614-8` | Mycobacterial strain [Type] in Isolate by Mycobacterial subtyping | Lineage Observation |
| `51969-4` | Genetic analysis report | DiagnosticReport (`generic`) |
| `81247-9` | Master HL7 genetic variant reporting panel | DiagnosticReport (`satusehat`; secondary coding in `generic`) |
| `48013-7` | Genomic reference sequence ID | Variant and region-studied component (`NC_000962.3`) |
| `48018-6` | Gene studied [ID] | Variant and region-studied component (NCBI GeneID) |
| `48019-4` | DNA change type | Variant component (Sequence Ontology) |
| `48005-3` | Amino acid change (pHGVS) | Variant component (`satusehat` only, `http://varnomen.hgvs.org`) |
| `51963-7` | Medication assessed [Identifier] | Variant component (SNOMED CT), one per drug |
| `53037-8` | Genetic variation clinical significance [Imp] | Variant component (WHO grade), one per drug |
| `81258-6` | Sample variant allelic frequency [NFr] | Variant component (from Deeplex `Codon change (%)`) |
| `82121-5` | Allelic read depth | Region-studied component (mean target depth from `Metrics`) |

## Susceptibility result codes

| Code | Display | Meaning |
| --- | --- | --- |
| `LA6676-6` | Resistant | Resistance-associated variant detected |
| `LA24225-7` | Susceptible | No resistance variant **and** all Deeplex amplicon targets for the drug met coverage thresholds |
| `LA9663-1` | Indeterminate | No resistance variant, but the drug is untargeted by Deeplex or target coverage was not confirmed |

## Drug susceptibility codes

| Drug | Assayed by Deeplex | Deeplex target(s) | Panel component (LOINC) | Medication assessed (SNOMED CT) |
| --- | --- | --- | --- | --- |
| Rifampicin | Yes | `rpoB1`, `rpoB2` | `89489-9` | `29175007` |
| Isoniazid | Yes | `katG`, `ahpC`, `inhA`, `fabG1` | `89488-1` | `81335000` |
| Ethambutol | Yes | `embB` | `89491-5` | `24450004` |
| Pyrazinamide | Yes | `pncA` | `92242-7` | `13592004` |
| Moxifloxacin | Yes (`FQ`) | `gyrA`, `gyrB` | `96112-8` | `371296007` |
| Levofloxacin | Yes (`FQ`) | `gyrA`, `gyrB` | `20629-2` | `96087006` |
| Bedaquiline | Yes | `rv0678` | `96107-8` | `714087008` |
| Delamanid | **No** (Indeterminate) | — | `96109-4` | `714098009` |
| Pretomanid | **No** (Indeterminate) | — | `93850-6` | `789321008` |
| Streptomycin | Yes | `gidB`, `rpsL`, `rrs1`, `rrs2` | `96114-4` | `40877002` |
| Amikacin | Yes | `rrs1`, `rrs2` | `89484-0` | `48836000` |
| Kanamycin | Yes | `eis`, `rrs1`, `rrs2` | `89482-4` | `71451001` |
| Capreomycin | Yes | `tlyA` | `89483-2` | `14170004` |
| Clofazimine | Yes | `rv0678` | `96108-6` | `72924009` |
| Ethionamide | Yes | `ethA`, `inhA`, `fabG1` | `96110-2` | `414148003` |
| Linezolid | Yes | `rplC`, `rrl` | `96111-0` | `125695009` |
| Cycloserine | **No** (Indeterminate) | — | `103959-3` | `51334008` |

## WHO grade codes

The clinical-significance component (LOINC `53037-8`) carries the WHO Catalogue final grade:

| WHO grade | `generic` | `satusehat` |
| --- | --- | --- |
| 1) Assoc w R | `who-catalogue-grade` `1` | `SP000478` (`http://terminology.kemkes.go.id/sp`) |
| 2) Assoc w R - Interim | `who-catalogue-grade` `2` | `SP000479` |
| 3) Uncertain significance | `who-catalogue-grade` `3` | LOINC `LA26333-7` |
| 4) Not assoc w R - Interim | `who-catalogue-grade` `4` | `SP000480` |
| 5) Not assoc w R | `who-catalogue-grade` `5` | `SP000481` |

## Conclusion codes

`DiagnosticReport.conclusionCode` carries the resistance classification (SNOMED CT in both
profiles) and the lineage as text:

| Classification | Code (both profiles) |
| --- | --- |
| **MDR-TB** | SNOMED CT `423092005` |
| **XDR-TB** | SNOMED CT `710106005` |
| **RR-TB** | SNOMED CT `415345001` |
| **HR-TB** | SNOMED CT `414546009` |
| **Streptomycin-resistant TB** | SNOMED CT `415622003` |
| **Ethionamide-resistant TB** | SNOMED CT `414149006` |
| **Pyrazinamide-resistant TB** | SNOMED CT `415222009` |
| **Ethambutol-resistant TB** | SNOMED CT `414146004` |
| **Ciprofloxacin-resistant TB** | SNOMED CT `413852006` |
| **Drug-resistant**, **Drug-resistant - rifampicin not assessable** | SNOMED CT `413556004` |

`satusehat` adds two Kemkes codes when applicable:

| Classification | `satusehat` code |
| --- | --- |
| **No resistance detected** | `TB-SO` (`https://terminology.kemkes.go.id/CodeSystem/episodeofcare-type`) |
| **Pre-XDR-TB** | `OV000435` (`http://terminology.kemkes.go.id/CodeSystem/clinical-term`) |

## Sequence Ontology

DNA change type (LOINC `48019-4`) is inferred from Deeplex codon and amino-acid notation where
unambiguous:

| Code | Display | Inferred from |
| --- | --- | --- |
| `SO:0001583` | `missense_variant` | Amino acid substitution (`S450L`, `H445D`) |
| `SO:0001819` | `synonymous_variant` | Synonymous amino acid change (`H445H`, `L11L`) |
| `SO:0001587` | `stop_gained` | Nonsense substitution (`Q100*`) |
| `SO:0001589` | `frameshift_variant` | Deeplex `frameshift` annotation |
| `SO:0001631` | `upstream_gene_variant` | Promoter nucleotide change (`c-15t`, `g-48a`, `c-12t`) |

## Project CodeSystems

Concepts without a standard external code use project CodeSystems under
`http://terminology.spheres.id/CodeSystem/`, shipped in `assets/fhir/` and loaded by the validator:

| CodeSystem | Codes |
| --- | --- |
| `who-catalogue-grade` | `1` Assoc w R, `2` Assoc w R - Interim, `3` Uncertain significance, `4` Not assoc w R - Interim, `5` Not assoc w R |
| `tbfhir-observation-code` | `coverage-breadth`, `deeplex-codon-change`, `deeplex-aa-change`, `deeplex-amplicon-target`, `deeplex-variant-category`, `deeplex-resistance-level` |
| `mtb-lineage` | Normalized lineage codes, e.g. `lineage2.2.1`, `lineage1.2.2`, `other-than-4.9` |
| `mtb-lineage-attribute` | `lineage-species`, `lineage-fraction`, `mixed-infection`, `minor-lineage`, `minor-lineage-fraction`, `spoligotype-octal`, `spoligotype-sit`, `sequencing-acceptability` |
| `pipeline-property` | `source-repository`, `assay-platform`, `resistance-calling-mode`, `coverage-min-depth`, `coverage-min-breadth` |

`satusehat` also uses `SP000800` (`http://terminology.kemkes.go.id/sp`) for Deeplex codon changes
and `http://tb-lineage.org` as a secondary lineage coding.

## Gene identifiers & amplicon canonicalization

Deeplex amplicon target names are canonicalized to official H37Rv gene symbols and coded using
verified NCBI GeneIDs (`https://www.ncbi.nlm.nih.gov/gene`):

| Deeplex target | Canonical gene | NCBI GeneID |
| --- | --- | --- |
| `rpoB1`, `rpoB2` | `rpoB` | `888164` |
| `katG` | `katG` | `885638` |
| `ahpC` | `ahpC` | `885717` |
| `inhA` | `inhA` | `886523` |
| `fabG1` | `fabG1` | `886551` |
| `pncA` | `pncA` | `888260` |
| `embB` | `embB` | `886126` |
| `gidB` | `gid` | `886243` |
| `rpsL` | `rpsL` | `888259` |
| `gyrA` | `gyrA` | `887105` |
| `gyrB` | `gyrB` | `887081` |
| `eis` | `eis` | `885903` |
| `rrs1`, `rrs2` | `rrs` | `2700429` |
| `tlyA` | `tlyA` | `885396` |
| `ethA` | `ethA` | `886175` |
| `rv0678` | `Rv0678` | `888235` |
| `rplC`, `rrl` | `rplC`, `rrl` | Text-only by default (override via `--gene_map`) |
