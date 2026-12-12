## Test environments

* macOS (local), R 4.6.0
* win-builder, Windows Server 2022 x64, R-devel r91053 (2026-12-12 UTC)
* Earlier GitHub Actions runs with GitHub dependencies: Ubuntu (release, devel, oldrel-1), macOS (release), Windows (release)

## R CMD check results

0 errors | 0 warnings | 1 note

* This is a new submission.
* The example for `use_gliner()` is in `\dontrun{}`: it needs Python, installs
  the 'gliner' Python package through 'reticulate' and downloads a 1 GB model
  from Hugging Face. Every other example runs.
* The postcode patterns in `R/sysdata.rda` come from Google's Address Data
  Service under CC BY 4.0; Google Inc. is listed as a copyright holder and the
  attribution is in `inst/COPYRIGHTS`.

## Reverse dependencies

There are none; this is a new package.
