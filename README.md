# Assignment 4 — ML Model CI Pipeline (MLOps)

**Student:** Mahmoud Tarek  
**Student ID:** 202202051

## Overview

This repository contains a GitHub Actions CI pipeline (`.github/workflows/ml-pipeline.yml`) that automatically validates an ML project on every push to any branch **except** `main`, and on every pull request.

## Pipeline Steps

| Step | Purpose |
|------|---------|
| **Checkout Code** | Clones the repository so subsequent steps can access the code |
| **Set up Python 3.10** | Installs Python 3.10 using the official `actions/setup-python` action |
| **Install Dependencies** | Installs packages from `requirements.txt` (PyTorch, Flake8) |
| **Linter Check** | Runs Flake8 to enforce Python code quality standards |
| **Model Dry Test** | Verifies the ML environment by importing PyTorch |
| **Upload Project Docs** | Uploads `README.md` as a GitHub artifact named `project-doc` |

## Trigger Configuration

The pipeline is configured with `branches-ignore: [main]` so that it runs on pushes to **all branches except main**. It also runs on all pull requests. This ensures that code is validated before it reaches the main branch.

## Reflection

Moving from manual script execution to an automated CI pipeline provides several advantages:

1. **Consistency** — Every commit is validated in a clean, reproducible environment (Ubuntu latest with Python 3.10), eliminating "works on my machine" issues.
2. **Early Feedback** — Linting and environment checks run automatically, catching issues before they are merged.
3. **Artifact Preservation** — Key documentation is automatically archived with each run, creating a traceable record.
4. **Gate-keeping** — By running on all branches except `main` and on pull requests, the pipeline acts as a quality gate that code must pass before reaching production.

This is a foundational step toward a full MLOps workflow that could later include model training, evaluation, registry, and deployment stages.
