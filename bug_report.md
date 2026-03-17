# Bug Report — ML Model CI Pipeline (`ml-pipeline.yml`)

**Student:** Mahmoud Tarek  
**Student ID:** 202202051  
**Date:** March 17, 2026

---

## Original (Buggy) YAML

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

## Bug #1 — Missing Repository Checkout Step

**Problem:** The workflow has no step to check out the repository code. Without it, the runner starts with an empty workspace and cannot access `requirements.txt`, source files, or any other project files.

**Fix:** Add `actions/checkout@v4` as the very first step.

```diff
         steps:
+            - name: Checkout Code
+              uses: actions/checkout@v4
+
             - name: Set up Python
```

---

## Bug #2 — Indentation Error in "Set up Python" Step

**Problem:** The `uses:` and `with:` keys are over-indented. They appear as children of `name:` instead of being sibling keys at the same level. YAML requires all keys within a mapping (list item) to share the same indentation level.

**Fix:** Align `uses:` and `with:` to the same level as `name:`.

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

## Bug #3 — Indentation Error in "Install Dependencies" Step

**Problem:** Same as Bug #2 — `run:` is over-indented under `name:`, making it a child of `name:` instead of a sibling.

**Fix:** Align `run:` to the same level as `name:`.

```diff
             - name: Install Dependencies
-                run: pip install -r requirements.txt
+              run: pip install -r requirements.txt
```

---

## Bug #4 — Empty "Linter Check" Step

**Problem:** The step has a `name:` but no `run:` or `uses:` key. GitHub Actions requires every step to have either a `run:` (shell command) or `uses:` (action reference). An empty step causes a workflow validation error.

**Fix:** Add a `run:` command that executes a linter (Flake8).

```diff
             - name: Linter Check
+              run: flake8 . --count --show-source --statistics
```

---

## Bug #5 — Indentation Error in "Model Dry Test" Multiline Command

**Problem:** Two issues here — (a) `run:` is over-indented (same as Bugs #2/#3), and (b) the body of the multiline block (`python -c ...`) is not indented relative to `run: |`. In a YAML block scalar (`|`), the content lines must be indented at least one level deeper than the indicator line.

**Fix:** Align `run:` to the same level as `name:`, and indent the `python` command under `run: |`.

```diff
             - name: Model Dry Test
-                run: |
-                python -c "import torch; print('Model environment ready!')"
+              run: |
+                  python -c "import torch; print('Model environment ready!')"
```

---

## Bug #6 — Incorrect `on:` Trigger (Assignment Requirement)

**Problem:** The `on: push: branches: main` trigger only fires when code is pushed to the `main` branch. The assignment requires the pipeline to run on pushes to **all branches except main**.

**Fix:** Replace `branches: main` with `branches-ignore: [main]`.

```diff
 on:
     push:
-        branches: main
+        branches-ignore:
+            - main
     pull_request:
```

---

## Summary of All Fixes

| # | Bug | Type | Fix Applied |
|---|-----|------|-------------|
| 1 | Missing checkout step | Logic | Added `actions/checkout@v4` as first step |
| 2 | Over-indented `uses:`/`with:` in Set up Python | Syntax | Corrected indentation |
| 3 | Over-indented `run:` in Install Dependencies | Syntax | Corrected indentation |
| 4 | Empty Linter Check step | Logic | Added `flake8` command |
| 5 | Over-indented & mis-indented multiline `run:` | Syntax | Corrected indentation of `run:` and its body |
| 6 | Wrong trigger (`branches: main`) | Logic | Changed to `branches-ignore: [main]` |

---

## Additional Steps Added (per Assignment Requirements)

- **Artifact Upload Step:** Added a final step using `actions/upload-artifact@v4` to upload `README.md` as a GitHub artifact named `project-doc`.
