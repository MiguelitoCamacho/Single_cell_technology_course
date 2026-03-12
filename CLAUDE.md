# Single-Cell Technology Course — Claude Context

## Project Purpose
This repository accompanies the **Single-Cell Technologies** course from DBSSE, ETH Zurich.
The student (Miguel) is learning bioinformatics and has chosen **Python** over R as their primary language.

## Course Reference
- Instructor repository: https://github.com/quadbio/scRNAseq_analysis_python_vignette
- Instructor: Dr. Zhisong He (quadbio lab, ETH Zurich BSSE)
- Tutorial covers: Scanpy-based scRNA-seq analysis, pseudotime/trajectory, data integration

## Student Background
- Beginner in bioinformatics
- Prefers Python for all analyses
- Learning goal: Build everything in Python, understand the biology AND the code

## Tech Stack
- **Language:** Python 3.10 (via conda env `env_scg`)
- **Package manager:** Miniforge (conda-forge)
- **Notebooks:** Jupyter (run inside VS Code)
- **Core libraries:** scanpy, anndata, numpy, pandas, matplotlib
- **Integration tools:** harmonypy, mnnpy, scanorama
- **Trajectory tools:** cellrank, scvelo, palantir
- **Graph clustering:** python-igraph, leidenalg

## Environment Activation
```bash
conda activate env_scg
```

## Key Files
- `environment.yml` — conda environment definition
- `requirements.txt` — pip fallback install list
- `README.md` — step-by-step setup and GitHub workflow guide
- `notebooks/` — Jupyter notebooks for course exercises

## Teaching Style Instructions for Claude
- Explain concepts from first principles (student is a beginner)
- Always explain BOTH the biology AND the code
- Prefer simple, well-commented code
- When suggesting packages, prefer the Python ecosystem (scanpy, anndata, etc.)
- Point to the instructor notebook at the reference repo for context
- Never assume prior Python/bioinformatics knowledge
