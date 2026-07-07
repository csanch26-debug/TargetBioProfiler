````markdown
# TargetBioProfiler

TargetBioProfiler is a research-grade Python pipeline for automated target biology and prior-knowledge profiling.

Given a gene or protein target, the pipeline collects, structures and summarizes evidence from public biological resources to answer the core questions of target biology:

- What is the target?
- What does it do?
- Where is it expressed?
- How conserved is it evolutionarily?
- What structures are available?
- What does it interact with?
- What substrates or PTM relationships are known?
- What does the literature say?
- Are there non-canonical or moonlighting-like functional contexts?

The workflow integrates target identity resolution, functional annotation, evolutionary profiling, expression analysis, structural evidence, interaction networks, literature mining, OmniPath prior knowledge, enzyme-substrate relationships, kinase substrate resources and optional AlphaFold/Foldseek structural cluster analysis.

This project is intended for exploratory and research-grade target biology analysis. It does not replace manual expert curation or experimental validation.

---

## Main Features

TargetBioProfiler currently supports:

- Target identity resolution from public biological identifiers.
- Functional annotation using GO, Reactome and InterPro.
- Evolutionary profiling using orthologs and paralogs.
- Expression and localization profiling using Human Protein Atlas.
- Protein interaction network extraction using STRING and OmniPath.
- Prior-knowledge extraction from OmniPath.
- Enzyme-substrate/PTM relationship extraction.
- PubMed and Europe PMC literature mining.
- Literature categorization into biology, pharmacology, interactions, substrates and non-canonical contexts.
- Kinase substrate/specificity resource integration through Kinase Library / Harmonizome when available.
- AlphaFold/PDB structural evidence extraction.
- Optional AlphaFold/Foldseek cluster FASTA analysis.
- Unified Markdown, JSON and CSV outputs.
- A final `MASTER_REPORT.md` that centralizes the evidence for each target.

---

## Repository Structure

Recommended repository layout:

```text
TargetBioProfiler/
├── run_target_prior_knowledge_pipeline.py
├── target_biology_main_v3.py
├── summarize_target_biology_output_v6_universal.py
├── fetch_prior_knowledge_omnipath_pubmed_substrates.py
├── analyze_afdb_cluster_fasta_unified.py
├── afdb_cluster_lookup.py
├── README.md
├── requirements.txt
├── examples/
├── configs/
├── outputs/
└── tests/
````

Main scripts:

* `run_target_prior_knowledge_pipeline.py`  
  Main orchestrator. Runs the complete workflow and generates the final `MASTER_REPORT.md`.

* `target_biology_main_v3.py`  
  Main target biology retrieval module. Resolves the target and retrieves identity, function, expression, evolution, structures, STRING and literature evidence.

* `summarize_target_biology_output_v6_universal.py`  
  Summarizer. Converts the large JSON profile into cleaned CSV tables, scorecards and a readable Markdown summary.

* `fetch_prior_knowledge_omnipath_pubmed_substrates.py`  
  Prior-knowledge module. Retrieves OmniPath interactions, enzyme-substrate/PTM relationships, PubMed prior knowledge, moonlighting-like contexts and kinase substrate atlas information.

* `analyze_afdb_cluster_fasta_unified.py`  
  Optional AlphaFold/Foldseek cluster FASTA analyzer. Parses downloaded cluster members and summarizes taxonomy, kinase motifs, flags and suspicious entries.

***

## Installation

Create and activate a Python environment.

Conda example:

```bash
conda create -n targetbio python=3.11 -y
conda activate targetbio
```

Install basic dependencies:

```bash
pip install requests pandas openpyxl
```

Most scripts use only the Python standard library plus `requests` for API access in the main target biology module.

***

## Quick Start

Interactive mode:

```bash
python run_target_prior_knowledge_pipeline.py
```

The script will ask for:

```text
Target/gene symbol
NCBI/PubMed email
Whether to force kinase mode
Whether to include ChEMBL
```

Example input:

```text
Diana/gene symbol: AAK1
Email: your_email@domain.com
Force kinase layer: yes
Include ChEMBL: no
```

***

## Direct Usage

Run the complete pipeline for a target:

```bash
python run_target_prior_knowledge_pipeline.py --target AAK1 --email your_email@domain.com --force-kinase
```

This runs:

1. `target_biology_main_v3.py`
2. `summarize_target_biology_output_v6_universal.py`
3. `fetch_prior_knowledge_omnipath_pubmed_substrates.py`
4. Final master report generation

Run for another kinase:

```bash
python run_target_prior_knowledge_pipeline.py --target GAK --email your_email@domain.com --force-kinase
```

```bash
python run_target_prior_knowledge_pipeline.py --target BMP2K --email your_email@domain.com --force-kinase
```

Run for a non-kinase target:

```bash
python run_target_prior_knowledge_pipeline.py --target TP53 --email your_email@domain.com
```

For kinases, use:

```bash
--force-kinase
```

For non-kinases, omit it unless you specifically want kinase-related layers.

***

## Using an Existing Target JSON

If you already generated the main target profile and do not want to repeat API calls:

```bash
python run_target_prior_knowledge_pipeline.py \
  --target AAK1 \
  --email your_email@domain.com \
  --existing-json target_biology_outputs_v3/AAK1_target_biology_profile.json \
  --skip-main
```

On Windows PowerShell:

```powershell
python run_target_prior_knowledge_pipeline.py --target AAK1 --email your_email@domain.com --existing-json target_biology_outputs_v3\AAK1_target_biology_profile.json --skip-main
```

***

## Dry Run

To see which commands would be executed without actually running them:

```bash
python run_target_prior_knowledge_pipeline.py --target AAK1 --email your_email@domain.com --force-kinase --dry-run
```

***

## Optional ChEMBL

ChEMBL is disabled by default in the main workflow because pharmacology may be handled separately.

To include ChEMBL:

```bash
python run_target_prior_knowledge_pipeline.py --target AAK1 --email your_email@domain.com --force-kinase --include-chembl
```

***

## Output Structure

For a target such as `AAK1`, the pipeline generates:

```text
target_biology_outputs_v3/
├── AAK1_target_biology_profile.json
└── AAK1_target_biology_profile.md

AAK1_summaries_v6/
├── AAK1_summary_v6.md
├── AAK1_scorecard_v6.json
├── AAK1_go_terms.csv
├── AAK1_go_terms_collapsed.csv
├── AAK1_orthologs.csv
├── AAK1_orthologs_priority_species.csv
├── AAK1_paralogs.csv
├── AAK1_string_direct_interactions.csv
├── AAK1_expression_hpa_summary.csv
├── AAK1_expression_hpa_rna_tissue.csv
├── AAK1_expression_hpa_protein_tissue.csv
├── AAK1_expression_hpa_subcellular.csv
├── AAK1_pubmed_biology.csv
├── AAK1_pubmed_pharmacology.csv
└── ...

AAK1_prior_knowledge/
├── AAK1_prior_knowledge_summary.md
├── AAK1_prior_knowledge_scorecard.json
├── AAK1_omnipath_interactions.csv
├── AAK1_omnipath_enzyme_substrate.csv
├── AAK1_omnipath_annotations.csv
├── AAK1_omnipath_complexes.csv
├── AAK1_pubmed_prior_knowledge.csv
├── AAK1_pubmed_interactions.csv
├── AAK1_pubmed_substrates.csv
├── AAK1_pubmed_moonlighting.csv
├── AAK1_pubmed_drug_discovery.csv
├── AAK1_kinase_atlas_harmonizome.csv
└── AAK1_prior_knowledge_raw.json

AAK1_complete_prior_knowledge/
├── AAK1_MASTER_REPORT.md
├── AAK1_run_manifest.json
├── AAK1_target_biology_profile.json
├── AAK1_summary_v6.md
├── AAK1_scorecard_v6.json
├── AAK1_prior_knowledge_summary.md
├── AAK1_prior_knowledge_scorecard.json
└── logs/
```

The first file to open is:

```text
AAK1_complete_prior_knowledge/AAK1_MASTER_REPORT.md
```

***

## Core Workflow

```text
Input target symbol
        |
        v
Target identity resolution
        |
        v
Function / GO / Reactome / InterPro
        |
        v
Evolution / orthology / paralogy
        |
        v
Expression / HPA
        |
        v
Structural evidence / AlphaFold / PDB
        |
        v
STRING interactions
        |
        v
PubMed / Europe PMC literature
        |
        v
OmniPath prior knowledge
        |
        v
Enzyme-substrate / PTM relationships
        |
        v
Kinase substrate atlas / specificity resources
        |
        v
MASTER_REPORT.md
```

***

## Databases and Resources Used

TargetBioProfiler integrates multiple public resources.

Identity and identifiers:

* HGNC: approved human gene symbols, names and identifiers.
* UniProt: protein accessions, protein names and cross-references.
* Ensembl: gene identifiers, orthology and paralogy.
* NCBI Gene: gene-level metadata and fallback identity resolution.

Function and biological role:

* QuickGO / Gene Ontology: molecular function, biological process and cellular component.
* Reactome: pathway membership.
* InterPro: protein domains and families.
* Pfam via InterPro: domain-level annotation, including kinase domains.

Evolution:

* Ensembl Compara: orthologs and paralogs.
* OrthoDB / OMA / PANTHER tasks: optional/fallback evolutionary resources.
* AlphaFold/Foldseek Cluster: optional structural cluster and remote structural similarity analysis.

Expression and localization:

* Human Protein Atlas: RNA expression, protein expression, subcellular localization and cancer prognostics.
* GTEx task layer: optional expression task support.
* Expression Atlas task layer: optional expression task support.

Interactions and prior knowledge:

* STRING: protein interaction network.
* OmniPath: curated and aggregated prior-knowledge interactions, enzyme-PTM relationships, complexes and annotations.
* IntAct task layer: optional molecular interaction support.
* BioGRID task layer: optional interaction support requiring API/download setup.

Literature:

* PubMed: target-focused literature mining.
* Europe PMC: broad literature retrieval and categorization.
* PMC ID Converter: PMID/PMCID mapping.

Structure:

* AlphaFold DB: predicted protein structures.
* RCSB PDB: experimental structures.
* PDBe: UniProt-to-PDB mapping.
* AFDB/Foldseek Cluster: optional structural cluster analysis.

Kinase-specific resources:

* OmniPath enzyme-substrate: kinase-substrate/PTM relationships.
* Kinase Library / Harmonizome: Ser/Thr kinase substrate specificity and candidate substrate associations.
* KinMap / KinHub task layer: kinome positioning.
* KinBase task layer: kinase family/subfamily context.

***

## Prior Knowledge Module

The prior-knowledge module generates:

```text
<TARGET>_omnipath_interactions.csv
<TARGET>_omnipath_enzyme_substrate.csv
<TARGET>_pubmed_prior_knowledge.csv
<TARGET>_pubmed_substrates.csv
<TARGET>_pubmed_moonlighting.csv
<TARGET>_kinase_atlas_harmonizome.csv
<TARGET>_moonlighting_hints.csv
```

It attempts to answer:

```text
What does the target interact with?
What substrates or PTMs are known?
Is the target upstream or downstream of other signaling proteins?
What literature supports canonical function?
What literature suggests disease, viral, neural, immune or non-canonical contexts?
Are there candidate substrates from kinase specificity resources?
```

***

## Example: AAK1

Command:

```bash
python run_target_prior_knowledge_pipeline.py --target AAK1 --email your_email@domain.com --force-kinase
```

Expected central output:

```text
AAK1_complete_prior_knowledge/AAK1_MASTER_REPORT.md
```

Example types of evidence recovered for AAK1 include:

```text
Identity:
AAK1 / AP2-associated protein kinase 1 / UniProt Q2M2I8

Canonical function:
AP2/clathrin-mediated endocytosis

Expression:
Human Protein Atlas RNA/protein/subcellular localization

Evolution:
orthologs, paralogs and priority species

Interactions:
STRING and OmniPath partners

Substrates/PTMs:
OmniPath enzyme-substrate relationships, e.g. AP2M1, NUMB, AP1M1

Literature:
PubMed and Europe PMC categorized into canonical function, substrates, drug discovery, disease and non-canonical contexts

Moonlighting-like contexts:
viral entry, pain/nociception, Notch/WNT signaling, ferroptosis/iron trafficking and immune contexts
```

***

## Optional AlphaFold/Foldseek Cluster Analysis

The AFDB/Foldseek cluster analysis is optional because the cluster FASTA is typically downloaded manually from:

```text
https://cluster.foldseek.com/
```

After downloading a FASTA containing cluster members:

```bash
python analyze_afdb_cluster_fasta_unified.py
```

Interactive mode will ask for:

```text
Path to FASTA
Target name
Reference accession
Output folder
Whether to calculate additional sequence identity
```

Recommended for AAK1-like analysis:

```bash
python analyze_afdb_cluster_fasta_unified.py \
  --input member-sequences.fasta \
  --prefix AAK1 \
  --reference Q2M2I8 \
  --no-align
```

This generates:

```text
AAK1_afdb_cluster_members_report.md
AAK1_afdb_cluster_members_analysis.csv
AAK1_flagged_or_suspicious.csv
AAK1_kinase_core_windows.fasta
```

This module summarizes:

```text
number of cluster members
taxonomic spread
human reference sequence
sequence lengths
kinase motif presence
HRD / DFG / VAIK-like motifs
suspicious entries
approximate kinase-core windows
```

***

## Recommended Usage Patterns

Full run for a new target:

```bash
python run_target_prior_knowledge_pipeline.py --target TARGET_SYMBOL --email your_email@domain.com
```

Full run for a kinase:

```bash
python run_target_prior_knowledge_pipeline.py --target TARGET_SYMBOL --email your_email@domain.com --force-kinase
```

Use existing main JSON:

```bash
python run_target_prior_knowledge_pipeline.py \
  --target TARGET_SYMBOL \
  --email your_email@domain.com \
  --existing-json target_biology_outputs_v3/TARGET_SYMBOL_target_biology_profile.json \
  --skip-main
```

Only prior knowledge from existing JSON:

```bash
python run_target_prior_knowledge_pipeline.py \
  --target TARGET_SYMBOL \
  --email your_email@domain.com \
  --existing-json target_biology_outputs_v3/TARGET_SYMBOL_target_biology_profile.json \
  --skip-main \
  --skip-summary
```

***

## Command Line Options

Main orchestrator:

```bash
python run_target_prior_knowledge_pipeline.py --help
```

Important options:

```text
--target             Target gene/protein symbol
--email              Email for NCBI/PubMed E-utilities
--force-kinase       Force kinase-specific layers
--include-chembl     Include ChEMBL in the main target biology module
--existing-json      Use an existing target profile JSON
--skip-main          Skip target_biology_main_v3.py
--skip-summary       Skip summarizer v6
--skip-prior         Skip prior knowledge module
--retmax             Maximum number of PubMed records in prior module
--out                Master output directory
--dry-run            Print commands without executing them
```

***

## Logs and Reproducibility

Every orchestrated run creates:

```text
<TARGET>_complete_prior_knowledge/logs/
```

with logs for each step:

```text
01_target_biology_main_v3.log
02_summarize_v6.log
03_prior_knowledge.log
```

A run manifest is also generated:

```text
<TARGET>_run_manifest.json
```

The manifest stores:

```text
target
timestamp
working directory
script paths
executed commands
return codes
output paths
log paths
```

This makes the workflow traceable and easier to debug.

***

## Limitations

TargetBioProfiler is a research-grade pipeline and has several limitations:

1. Public APIs may change, fail or rate-limit requests.
2. Some resources require API keys or manual downloads.
3. Literature categorization is heuristic and should be manually reviewed.
4. “Moonlighting” labels are context hints, not definitive functional annotations.
5. Orthology based on gene symbols or structural clustering does not replace phylogenetic analysis.
6. AlphaFold/Foldseek cluster membership indicates structural similarity, not necessarily direct orthology.
7. Kinase substrate atlas associations may require additional local processing to retrieve scores or ranks.
8. Outputs should be interpreted by domain experts before being used for experimental or clinical decisions.

***

## Suggested Interpretation Workflow

After running the pipeline, inspect files in this order:

```text
1. <TARGET>_complete_prior_knowledge/<TARGET>_MASTER_REPORT.md
2. <TARGET>_summaries_v6/<TARGET>_summary_v6.md
3. <TARGET>_prior_knowledge/<TARGET>_prior_knowledge_summary.md
4. <TARGET>_summaries_v6/<TARGET>_orthologs_priority_species.csv
5. <TARGET>_summaries_v6/<TARGET>_go_terms_collapsed.csv
6. <TARGET>_summaries_v6/<TARGET>_expression_hpa_summary.csv
7. <TARGET>_prior_knowledge/<TARGET>_omnipath_enzyme_substrate.csv
8. <TARGET>_prior_knowledge/<TARGET>_omnipath_interactions.csv
9. <TARGET>_prior_knowledge/<TARGET>_pubmed_moonlighting.csv
10. Optional AlphaFold/Foldseek cluster report
```

***

## Example Biological Questions Answered

For each target, the pipeline helps answer:

```text
Is this a kinase?
What is the canonical function?
What pathways contain this protein?
What domains does it have?
Where is it expressed?
Is it conserved?
Which species have orthologs?
What paralogs may be relevant for selectivity?
What structures are available?
What does it interact with?
What substrates does it phosphorylate?
What does PubMed say about its biology?
What disease or drug discovery contexts exist?
Are there non-canonical functional contexts?
Does its structural cluster suggest remote similarity?
```

***

## Intended Use

TargetBioProfiler is useful for:

* early-stage target assessment;
* kinase biology profiling;
* drug discovery prior knowledge;
* off-target and paralog context exploration;
* substrate and PTM hypothesis generation;
* literature-supported target reports;
* evolutionary and structural biology exploration;
* doctoral/research project workflows.

***

## Disclaimer

This pipeline aggregates public biological data and literature-derived evidence.

It is intended for research and exploratory analysis only.

It does not provide medical advice, clinical recommendations or definitive mechanistic validation.

Manual expert review is required before drawing biological or therapeutic conclusions.

***

## Suggested Citation / Acknowledgement

If using this workflow, cite the underlying resources as appropriate, including:

* UniProt
* Ensembl
* HGNC
* NCBI / PubMed
* Gene Ontology / QuickGO
* Reactome
* InterPro / Pfam
* Human Protein Atlas
* STRING
* AlphaFold DB
* RCSB PDB / PDBe
* OmniPath
* Kinase Library
* AFDB/Foldseek Cluster



