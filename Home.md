
# Welcome to SALMONA

**SALMONA — Salmonella Omics and Genomic Analysis**

SALMONA is a modular bioinformatics pipeline developed for *Salmonella* whole-genome analysis, including genome quality control, assembly, annotation, serotyping, antimicrobial resistance profiling, mobile genetic element detection, prophage characterisation and genomic typing.

> **Beta Release:** SALMONA is available for research use and continues to be developed. Feedback and suggestions are welcome through [GitHub Issues](https://github.com/apedramfar/SALMONA/issues).

## Three-Step Workflow

1. **Configure** — Prepare the sample sheet and set input/output paths, software environments and reference databases.
2. **Execute** — Run the required analysis modules using Bash and SLURM.
3. **Review** — Examine quality reports, output summaries and genomic analysis results.

See the individual module README files for detailed execution instructions.

## System Requirements

- Linux-based high-performance computing (HPC) environment
- Bash and SLURM workload manager
- Bioinformatics software required by the selected modules
- Compatible reference databases and genomic typing schemas
- Sufficient computational resources and storage for the selected analyses

Software versions and resource requirements are documented in the individual modules. The workflows may require adaptation for other computing environments.

## Documentation

### Getting Started

- [Quick Start](https://github.com/apedramfar/SALMONA#quick-start) — Basic setup and execution
- [Pipeline Modules](https://github.com/apedramfar/SALMONA#pipeline-modules) — Overview of the analysis modules

### Workflow Documentation

- [Module 00 — Setup](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module00_Setup)
- [Module 01 — Quality Control](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module01_QC)
- [Module 02 — Genome Assembly](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module02_Assembly)
- [Module 03 — Annotation](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module03_Annotation)
- [Module 04 — Serotyping](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module04_Serotyping)
- [Module 05 — AMR and Mobile Elements](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module05_AMR_Mobile)
- [Module 06 — Prophages](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module06_Prophages)
- [Module 07 — Genomic Typing](https://github.com/apedramfar/SALMONA/tree/main/Genome_pipeline/Module07_Typing)

## Getting Help

For questions, bug reports or improvement suggestions, please use [GitHub Issues](https://github.com/apedramfar/SALMONA/issues).

## Citation

Please cite the original software publications listed in the individual module documentation. Citation information for SALMONA will be updated when available.
