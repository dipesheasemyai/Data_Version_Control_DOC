# Git + DVC Workflow

This repository uses **Git for source code and project files** and **DVC for datasets, model checkpoints, and other large artifacts**. DVC data is stored on the configured NAS remote.

## Quick Start

### Clone Repository

```bash
git clone <repository_url>
cd <project_folder>
```

### Create Environment

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Download Dataset and Model

```bash
dvc pull
dvc status
```

## Development Workflow

```text
Clone Repository
      ↓
Environment Setup
      ↓
dvc pull
      ↓
dvc status
      ↓
Development / Training
      ↓
dvc add / dvc commit
      ↓
dvc status
      ↓
dvc push
      ↓
git commit + git push
```

## DVC Quick Reference

| Command      | Purpose                                                                   |
| ------------ | ------------------------------------------------------------------------- |
| `dvc add`    | Track a new dataset/model or update an existing tracked directory         |
| `dvc commit` | Commit the current state of an existing DVC-tracked file to the DVC cache |
| `dvc pull`   | Download datasets and model artifacts from NAS                            |
| `dvc push`   | Upload datasets and model artifacts to NAS                                |
| `dvc status` | Check the current DVC state                                               |

## Important

* Keep source code, configuration, documentation, and `.dvc` files in Git.
* Do not commit datasets or model checkpoints directly to Git.
* Run `dvc pull` after `git pull` when DVC-tracked data has been updated.
* Run `dvc status` before pushing changes.
* Run `dvc push` after updating DVC-tracked data.
* Commit updated `.dvc` files to Git.

## Full Documentation

For complete instructions covering **initial repository setup, DVC configuration, NAS remote setup, dataset/model tracking, team member workflow, `dvc add`, `dvc commit`, `dvc pull`, `dvc push`, and troubleshooting**, refer to the full PDF documentation:

**[📖 Read Full Git + DVC Documentation](./Doc/Data_Version_Control_(DVC)_with_Git_SOP.pdf)**
