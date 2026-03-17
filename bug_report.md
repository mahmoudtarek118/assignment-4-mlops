# Assignment 4 — Bug Report: ML Model CI Pipeline

**Student:** Mahmoud Tarek
**Student ID:** 202202051
**Date:** March 17, 2026
**Repository:** [https://github.com/mahmoudtarek118/assignment-4-mlops](https://github.com/mahmoudtarek118/assignment-4-mlops)

---

## 1. Original (Buggy) YAML

```yaml
# .github/workflows/ml-pipeline.yml
name: ML Model CI

on:
    push:
        branches: main
    pull_request:

jobs:
    validate-and-test:
        runs-on: ubuntu-latest
        steps:                
            - name: Set up Python
                uses: actions/setup-python@v5
                with:
                    python-version: '3.10'

            - name: Install Dependencies
                run: pip install -r requirements.txt

            - name: Linter Check

            - name: Model Dry Test
                run: |
                python -c "import torch; print('Model environment ready!')"
```

---

## 2. Bugs Found and Fixes Applied

### Bug #1 — Missing Repository Checkout Step

| | |
|---|---|
| **Type** | Logic Error |
| **Problem** | The workflow has no step to check out the repository code. Without `actions/checkout`, the runner starts with an empty workspace and **cannot access** `requirements.txt`, source code, or any other project files. Every subsequent step that depends on repo files would fail. |
| **Fix** | Added `actions/checkout@v4` as the **first** step in the workflow. |

```diff
         steps:
+            - name: Checkout Code
+              uses: actions/checkout@v4
+
             - name: Set up Python
```

---

### Bug #2 — Indentation Error in "Set up Python" Step

| | |
|---|---|
| **Type** | YAML Syntax Error |
| **Problem** | The `uses:` and `with:` keys are **over-indented** by 4 extra spaces. They appear as children of the `name:` key instead of being **sibling keys** at the same level within the list item. YAML requires all keys within a mapping to share the same indentation level. |
| **Fix** | Aligned `uses:` and `with:` to the same indentation level as `name:`. |

```diff
             - name: Set up Python
-                uses: actions/setup-python@v5
-                with:
-                    python-version: '3.10'
+              uses: actions/setup-python@v5
+              with:
+                  python-version: '3.10'
```

---

### Bug #3 — Indentation Error in "Install Dependencies" Step

| | |
|---|---|
| **Type** | YAML Syntax Error |
| **Problem** | Same as Bug #2 — `run:` is over-indented under `name:`, making it a child of `name:` instead of a sibling key. GitHub Actions cannot parse the step correctly. |
| **Fix** | Aligned `run:` to the same indentation level as `name:`. |

```diff
             - name: Install Dependencies
-                run: pip install -r requirements.txt
+              run: pip install -r requirements.txt
```

---

### Bug #4 — Empty "Linter Check" Step (No Action or Command)

| | |
|---|---|
| **Type** | Logic Error |
| **Problem** | The `Linter Check` step has a `name:` but **no `run:` or `uses:` key**. GitHub Actions requires every step to have either a `run:` (shell command) or `uses:` (action reference). An empty step causes a workflow validation error: *"Every step must define a `uses` or `run` key"*. |
| **Fix** | Added a `run:` command that executes Flake8, a popular Python linter. |

```diff
             - name: Linter Check
+              run: flake8 . --count --show-source --statistics
```

---

### Bug #5 — Indentation Error in "Model Dry Test" Multiline Command

| | |
|---|---|
| **Type** | YAML Syntax Error |
| **Problem** | Two issues: **(a)** `run:` is over-indented (same as Bugs #2 and #3), and **(b)** the body of the multiline block scalar (`python -c ...`) is **not indented** relative to `run: \|`. In a YAML block scalar (`\|`), content lines **must** be indented at least one level deeper than the indicator line. Without proper indentation, the command is either lost or causes a parse error. |
| **Fix** | Aligned `run:` to the same level as `name:`, and indented the `python` command properly under `run: \|`. |

```diff
             - name: Model Dry Test
-                run: |
-                python -c "import torch; print('Model environment ready!')"
+              run: |
+                  python -c "import torch; print('Model environment ready!')"
```

---

### Bug #6 — Incorrect `on:` Trigger Configuration

| | |
|---|---|
| **Type** | Logic Error (Assignment Requirement) |
| **Problem** | The original trigger `on: push: branches: main` fires **only** when code is pushed to the `main` branch. The assignment requires the pipeline to run on pushes to **all branches except main**, so that code is validated before it reaches the production branch. |
| **Fix** | Replaced `branches: main` with `branches-ignore: [main]`, which triggers on pushes to every branch **except** `main`. |

```diff
 on:
     push:
-        branches: main
+        branches-ignore:
+            - main
     pull_request:
```

---

## 3. Summary of All Fixes

| # | Bug Description | Type | Fix Applied |
|---|-----------------|------|-------------|
| 1 | Missing checkout step | Logic | Added `actions/checkout@v4` as first step |
| 2 | Over-indented `uses:`/`with:` in Set up Python | Syntax | Corrected indentation alignment |
| 3 | Over-indented `run:` in Install Dependencies | Syntax | Corrected indentation alignment |
| 4 | Empty Linter Check step (no command) | Logic | Added `flake8` linter command |
| 5 | Over-indented & mis-indented multiline `run:` block | Syntax | Corrected indentation of `run:` and its body |
| 6 | Wrong trigger (`branches: main` instead of excluding main) | Logic | Changed to `branches-ignore: [main]` |

---

## 4. Additional Modifications (per Assignment Requirements)

### Artifact Upload Step

Added a final step using `actions/upload-artifact@v4` to upload the project's `README.md` file as a GitHub artifact named **`project-doc`**:

```yaml
            - name: Upload Project Docs
              uses: actions/upload-artifact@v4
              with:
                  name: project-doc
                  path: README.md
```

---

## 5. Final Corrected YAML

```yaml
name: ML Model CI

on:
    push:
        branches-ignore:
            - main
    pull_request:

jobs:
    validate-and-test:
        runs-on: ubuntu-latest
        steps:
            - name: Checkout Code
              uses: actions/checkout@v4

            - name: Set up Python
              uses: actions/setup-python@v5
              with:
                  python-version: '3.10'

            - name: Install Dependencies
              run: pip install -r requirements.txt

            - name: Linter Check
              run: flake8 . --count --show-source --statistics

            - name: Model Dry Test
              run: |
                  python -c "import torch; print('Model environment ready!')"

            - name: Upload Project Docs
              uses: actions/upload-artifact@v4
              with:
                  name: project-doc
                  path: README.md
```

---

## 6. Evidence of Successful Run

**GitHub Repository:** [https://github.com/mahmoudtarek118/assignment-4-mlops](https://github.com/mahmoudtarek118/assignment-4-mlops)

### GitHub Actions Tab — Workflow Runs

The pipeline was triggered by pushing to the `dev` branch. The Actions tab shows a **green check ✅** indicating all steps passed successfully.

![GitHub Actions tab showing 1 successful workflow run with green check](actions_tab.png)

### Workflow Run Details

The run completed in **1 minute 57 seconds** with status **Success**. The `validate-and-test` job passed all 6 steps, and **1 artifact** (`project-doc`) was uploaded.

![Workflow run details showing Success status, 1m 57s duration, and 1 artifact](run_details.png)

---

## 7. Reflection

This assignment demonstrated the importance of **CI/CD pipelines** in MLOps:

- **YAML Syntax Precision:** Small indentation errors (2-4 extra spaces) can completely break a workflow. YAML's whitespace-sensitivity requires careful attention to alignment.
- **Pipeline Completeness:** Every step must have a concrete action (`run:` or `uses:`). Missing a checkout step or a linter command renders the pipeline non-functional.
- **Branch Protection Strategy:** Using `branches-ignore: [main]` ensures code is validated on feature/development branches *before* it reaches production, acting as an automated quality gate.
- **Artifact Preservation:** The `upload-artifact` action creates traceable records of project documentation tied to specific workflow runs, supporting reproducibility and auditability.
