# Single-Cell Technology Course
**DBSSE, ETH Zurich — Python Track**

Based on the instructor's tutorial by Dr. Zhisong He:
https://github.com/quadbio/scRNAseq_analysis_python_vignette

---

## What This Repo Is For
This repository contains my personal work for the **Single-Cell Technologies** course.
All analysis is done in **Python** using the [Scanpy](https://scanpy.readthedocs.io/) ecosystem.

---

## Step 1 — Install Miniforge (conda for macOS)

Conda is a package manager that creates isolated Python environments.
This prevents package conflicts between projects.

Run this in your terminal:

```bash
# Download Miniforge installer for Apple Silicon (M1/M2/M3 Mac)
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh"
bash Miniforge3-MacOSX-arm64.sh
```

> If you have an older Intel Mac, replace `arm64` with `x86_64`.

Follow the prompts and say **yes** to initializing conda.
Then **close and reopen your terminal**.

Verify it works:
```bash
conda --version
```

---

## Step 2 — Create the Course Environment

Navigate to this repository folder and create the environment:

```bash
cd ~/Code/Single_cell_technology_course
conda env create -f environment.yml
```

This installs all packages needed for the course (~5-10 minutes the first time).

---

## Step 3 — Activate the Environment

```bash
conda activate env_scg
```

You must run this every time you open a new terminal before working on course materials.

Verify the environment is active — your terminal prompt should show `(env_scg)`.

---

## Step 4 — Register the Environment as a Jupyter Kernel

This makes the `env_scg` environment available inside VS Code notebooks:

```bash
python -m ipykernel install --user --name env_scg --display-name "Python (env_scg)"
```

---

## Step 5 — Open VS Code and Select the Kernel

1. Open VS Code in this folder: `code .`
2. Open or create a `.ipynb` notebook file
3. Click **"Select Kernel"** in the top-right of the notebook
4. Choose **"Python (env_scg)"**

You are now ready to run the course tutorial!

---

## Step 6 — Download the Course Notebook

Download the instructor's Jupyter notebook directly:

```bash
mkdir -p notebooks
curl -L "https://raw.githubusercontent.com/quadbio/scRNAseq_analysis_python_vignette/main/Tutorial.ipynb" \
  -o notebooks/Tutorial.ipynb
```

---

## Folder Structure

```
Single_cell_technology_course/
├── CLAUDE.md           # Claude AI context for this project
├── README.md           # This file
├── environment.yml     # Conda environment definition
├── requirements.txt    # pip fallback (if conda unavailable)
└── notebooks/          # Jupyter notebooks for exercises
    └── Tutorial.ipynb
```

---

## Pushing Your Work to GitHub

Your remote is already configured. Here is the full GitHub workflow:

### One-time setup (already done for you)
```bash
git remote add origin https://github.com/MiguelitoCamacho/Single_cell_technology_course.git
```

### Every time you want to save and push your work

**1. Check what files changed:**
```bash
git status
```

**2. Stage the files you want to save:**
```bash
# Stage specific files:
git add README.md notebooks/my_analysis.ipynb

# Or stage everything in the folder:
git add .
```

**3. Commit with a message describing what you did:**
```bash
git commit -m "Add week 1 notebook: basic Scanpy workflow"
```

**4. Push to GitHub:**
```bash
git push origin main
```

Your work is now visible at:
https://github.com/MiguelitoCamacho/Single_cell_technology_course

---

## Quick Reference — Most Used Commands

| Task | Command |
|------|---------|
| Activate environment | `conda activate env_scg` |
| Deactivate environment | `conda deactivate` |
| Update packages | `conda env update -f environment.yml` |
| Check installed packages | `conda list` |
| Save changes to GitHub | `git add . && git commit -m "message" && git push` |
| Check git status | `git status` |

---

## Core Packages and What They Do

| Package | Purpose |
|---------|---------|
| `scanpy` | Main toolkit for single-cell analysis (equivalent to Seurat in R) |
| `anndata` | Data structure for single-cell data (stores counts + metadata) |
| `numpy / pandas` | Array math and data tables |
| `matplotlib` | Plotting |
| `leidenalg` | Graph-based clustering algorithm |
| `harmonypy` | Batch effect correction |
| `cellrank` | Cell fate analysis (where cells are going) |
| `scvelo` | RNA velocity (cell state dynamics) |
| `palantir` | Pseudotime / differentiation trajectories |

---

## Troubleshooting

**conda: command not found**
→ Close and reopen your terminal after installing Miniforge.

**Kernel not showing in VS Code**
→ Run: `python -m ipykernel install --user --name env_scg --display-name "Python (env_scg)"`
→ Then reload VS Code (Cmd+Shift+P → "Reload Window")

**Package import errors in notebook**
→ Make sure you selected the `(env_scg)` kernel, not the system Python.
