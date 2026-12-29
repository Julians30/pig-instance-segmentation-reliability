# Versioned software archive

Version 1.0.1, 29 December 2026. DOI: **[10.5281/zenodo.25771335](https://doi.org/10.5281/zenodo.25771335)**.

## Contents

| Deposit file | Scope |
|---|---|
| Pig_segmentation_reliability_v1.0.1.zip | Complete tracked source snapshot: 37 cleaned notebooks, frozen split manifests, recorded results, figures, numerical-audit implementation and documentation |
| FILE_MANIFEST_SHA256.csv | Size and SHA-256 of every file in the snapshot |
| README_ZENODO.md | Snapshot guide, access instructions and license scope |
| SHA256SUMS.txt | Checksums of the deposit files |

Version 1.0.1 changes documentation wording only. Analysis logic, data, frozen splits and numerical results are identical to version 1.0.0. The bridge check of the evaluation software has a maximum difference of 0.0001206026 and left the original model order unchanged; it does not establish general software-version invariance.

## Access boundaries

Original FaroPigSeg images, annotations and ground truth are not redistributed; obtain them from the original dataset custodians, respecting CC BY-NC 4.0. Full checkpoints, complete prediction JSON files and ancillary analysis workbooks are not included. Available study-generated inputs may be requested from the corresponding author, subject to applicable third-party terms. A full computational reproduction requires obtaining or regenerating the documented inputs. Original project code and documentation are released under the MIT license; third-party terms are unaffected.
