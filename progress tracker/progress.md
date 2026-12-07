# Progress Tracker

## Identifying_special_matrices.ipynb

| Part                | Status                | Notes |
|---------------------|------------------------|-------|
| fixRowZero          | Added to final answer | provided in the framework, unchanged |
| fixRowOne           | Added to final answer | provided in the framework, unchanged |
| fixRowTwo           | Added to final answer | completed by you, checked against test cases |
| fixRowThree         | Added to final answer | completed by you, checked against test cases |
| isSingular (overall)| Added to final answer | tested: identity matrix -> False, zero matrix -> True, example singular matrix -> True |

Status options: Not started / In progress / Added to final answer

## GramSchmidtProcess.ipynb

| Part                | Status                | Notes |
|----------------------|------------------------|-------|
| gsBasis4             | Added to final answer | completed by you, output matches expected test results exactly |
| gsBasis (general)    | Added to final answer | completed by you, output matches expected test results exactly |
| dimensions           | Added to final answer | provided in the framework, unchanged |

---
Where things live:
- `pastedporject/` — raw notebooks you pasted, saved as real .ipynb files.
- `final answer/` — same notebooks, verified and ready to upload for submission.

## ReflectingBear.ipynb

| Part                     | Status                | Notes |
|---------------------------|------------------------|-------|
| build_reflection_matrix   | Added to final answer | this one came as a blank template (`???` placeholders) — filled in: `E = gsBasis(bearBasis)`, `TE = [[1,0],[0,-1]]` (mirror negates the component perpendicular to it), `T = E @ TE @ inv(E)`. Verified: a point on the mirror line maps to itself, and reflecting twice gives the identity matrix. |

## PageRank.ipynb

| Part                        | Status                | Notes |
|------------------------------|------------------------|-------|
| L matrix (FaceSpace column)  | Added to final answer | was a `???` blank. FaceSpace links only to CatBabel, so column = `[0,0,1,0,0,0]`. Verified: reproduces the exact stated ranking (CatBabel, Dromeda, Avocado, FaceSpace, Bullseye, eTings). |
| L2 matrix (FaceSpace column, expanded internet) | Added to final answer | was a `???` blank. FaceSpace now links to CatBabel AND Geoff's site equally, so column = `[0,0,1/2,0,0,0,1/2]`. Verified: without damping, Geoff's site grabs ~99.9% of traffic, matching the described problem. |
| pageRank(linkMatrix, d)      | Added to final answer | was an empty function body. Implemented damped power iteration: `M = d*L + (1-d)/n * J`, then iterate `r = M @ r` until convergence (tolerance 0.01), matching the worksheet's method. Verified it reproduces the manual loop results exactly. |

Files so far:
- `Identifying_special_matrices.ipynb`
- `GramSchmidtProcess.ipynb`
- `ReflectingBear.ipynb`
- `PageRank.ipynb`
