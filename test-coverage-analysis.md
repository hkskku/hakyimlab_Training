# Test Coverage Analysis

## Current State

This repository currently has **zero automated tests** -- no test framework, no test files, no CI/CD pipeline. While this is not unusual for an educational/training repository, there are several areas where adding tests would improve reliability, catch regressions, and serve as an example of good software engineering practice for trainees.

---

## Inventory of Testable Code

### 1. R Script: `intro_labs/src/formatting_for_predixcan.R` (69 lines)
This is the only standalone R script in the repository. It formats genotype data for PrediXcan input by:
- Parsing command-line arguments via `optparse`
- Reading and validating genotype and annotation files
- Joining genotype data with annotations
- Splitting output by chromosome (1-22)
- Writing per-chromosome dosage files and a samples file

### 2. R Utility Functions in `intro_labs/Lab_6_predixcan.Rmd`
Two reusable functions defined in the setup chunk:
- **`trim_dot(x)`**: Strips version suffixes from Ensembl gene IDs (e.g., `ENSG00000123456.7` -> `ENSG00000123456`)
- **`quick_cor(mat1, mat2)`**: Computes column-wise Pearson correlation between two matrices using an optimized formula

### 3. R Markdown Labs (9 files)
Each `.Rmd` file contains executable R code chunks that perform data loading, manipulation, and visualization. These are implicitly "tested" only when someone manually knits the document.

---

## Identified Issues (Bugs Found During Analysis)

### Bug: Typo in `formatting_for_predixcan.R` (line 40)
```r
mesage('Error: ', ...)   # should be message()
```
The function `mesage` does not exist in R. This line would cause an **unhandled runtime error** (`Error in mesage(...) : could not find function "mesage"`) instead of displaying the intended user-friendly error message when annotation columns are missing. This bug has apparently never been caught because no tests exercise the error path.

### Broken Link in `Lab_6_predixcan.Rmd` (line 72)
```
[here](todo:add-box-link)
```
The data download link was never filled in, leaving students unable to find the data.

### Typo in Lab 1 Title
```
"Lab 1: Introduction to Stastical Computing Languages"
```
Should be "Statistical".

---

## Proposed Test Improvements

### Priority 1: Unit Tests for `formatting_for_predixcan.R`

**Why**: This is a standalone data-processing script used in the lab pipeline. A single typo (the `mesage` bug above) proves that even small scripts benefit from testing.

**What to test**:

| Test Case | Description |
|-----------|-------------|
| Column validation | Verify that the script errors gracefully when annotation columns are missing or misspelled |
| Happy-path formatting | Given minimal genotype + annotation data, verify output file structure matches PrediXcan expectations |
| Output directory creation | Verify `dir.create` is called when output folder doesn't exist |
| Chromosome splitting | Verify that output produces per-chromosome files (chr1-chr22) |
| Sample file format | Verify `samples.txt` has correct FID/IID columns with no header |
| Join correctness | Verify inner_join on `Id`/`snpid` correctly matches and drops unmatched rows |

**Suggested framework**: `testthat` (standard R testing package)

**Example test skeleton**:
```r
# tests/test_formatting_for_predixcan.R
library(testthat)

test_that("column validation catches missing columns", {
  # Create minimal annotation file missing a required column
  # Expect the script to exit with an error message
})

test_that("output files have correct structure", {
  # Create small genotype + annotation fixtures
  # Run formatting logic
  # Check that chr1.dosage.txt.gz exists and has expected columns:
  # chr, rsid, pos, ref, alt, Id, <sample columns>
})

test_that("samples.txt has correct format", {
  # Verify two columns (FID, IID), no header, tab-delimited
})
```

### Priority 2: Unit Tests for Utility Functions in `Lab_6_predixcan.Rmd`

**Why**: `quick_cor` implements Pearson correlation from scratch, and the lab even asks students to verify it (Problem 7). A formal test would catch numerical edge cases.

**What to test**:

| Test Case | Description |
|-----------|-------------|
| `trim_dot` basic | `trim_dot("ENSG00000123456.7")` returns `"ENSG00000123456"` |
| `trim_dot` no dot | `trim_dot("GENEID")` returns `"GENEID"` (no dot to trim) |
| `trim_dot` vector | Works correctly on character vectors |
| `quick_cor` matches `cor()` | Output matches R's built-in `cor()` for random matrices |
| `quick_cor` perfect correlation | Returns 1.0 for identical matrices |
| `quick_cor` zero variance | Handles constant columns gracefully (division by zero) |
| `quick_cor` single row | Edge case with `m=1` |

**Recommendation**: Extract these functions into a shared `intro_labs/src/utils.R` file so they can be sourced by both the Rmd and the tests.

### Priority 3: R Markdown Rendering Tests (Smoke Tests)

**Why**: The Rmd files contain executable R code that relies on specific data files, packages, and directory structures. Changes to any of these can silently break labs. Currently there is no automated way to know if a lab still renders.

**What to test**:

| Test Case | Description |
|-----------|-------------|
| Lab 1 renders | `rmarkdown::render("Lab_1.Rmd")` completes without error |
| Lab 2 renders | Same (requires `assoc_QC2.assoc` data file) |
| Lab 6 predixcan renders | Same (requires datasets and PrediXcan output) |

**Caveat**: Labs 2-7 depend on external data and tools (PLINK, IMPUTE2, GCTA, GATK) that may not be available in a CI environment. A pragmatic approach:
- Test **Lab 1** fully (it only needs `lab1_r_example_data.txt` and basic R packages)
- For other labs, test only the R code chunks that don't depend on external tools
- Use `eval=FALSE` chunks as documentation-only (already the case for most shell commands)

### Priority 4: Link and Content Validation

**Why**: The README and lab files contain many external links to tools, papers, and data. Links rot over time.

**What to test**:

| Test Case | Description |
|-----------|-------------|
| No placeholder links | Grep for `todo:`, `TODO`, `fixme` in Rmd files |
| External links resolve | HTTP HEAD requests on all URLs return 200 |
| Data file references exist | All `read.table`/`fread` calls reference files that exist |
| Bibliography entries used | All `@cite` keys in Rmd files exist in `.bib` files |

**Suggested tool**: A simple shell script or R script that extracts URLs and checks them, or a markdown link checker like `markdown-link-check`.

### Priority 5: CI/CD Pipeline

**Why**: Without automation, none of the above tests run on pull requests. Contributors can unknowingly break labs.

**Recommended setup** (`.github/workflows/test.yml`):

```yaml
name: Test Labs
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: r-lib/actions/setup-r@v2
      - name: Install R dependencies
        run: |
          install.packages(c("testthat", "rmarkdown", "ggplot2",
                             "data.table", "dplyr", "optparse"))
        shell: Rscript {0}
      - name: Run unit tests
        run: testthat::test_dir("tests")
        shell: Rscript {0}
      - name: Render Lab 1
        run: rmarkdown::render("intro_labs/Lab_1.Rmd")
        shell: Rscript {0}
```

---

## Summary of Recommendations by Priority

| Priority | Area | Effort | Impact |
|----------|------|--------|--------|
| **P1** | Unit tests for `formatting_for_predixcan.R` | Low | High -- catches the existing bug and prevents future regressions in the only reusable script |
| **P2** | Unit tests for `trim_dot` and `quick_cor` | Low | Medium -- validates helper functions with known edge cases |
| **P3** | Smoke tests for Rmd rendering | Medium | High -- ensures labs remain buildable for students |
| **P4** | Link and content validation | Low | Medium -- catches broken links and placeholder text |
| **P5** | CI/CD pipeline via GitHub Actions | Medium | High -- makes all tests run automatically on every change |

---

## Bugs to Fix Immediately

1. **`formatting_for_predixcan.R:40`** -- `mesage()` should be `message()`
2. **`Lab_6_predixcan.Rmd:72`** -- Replace `todo:add-box-link` with the actual data URL
3. **`Lab_1.Rmd:1`** -- Fix typo "Stastical" -> "Statistical"
