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

## TheSandpit.ipynb (Multivariate Calculus)

| Part                  | Status                | Notes |
|------------------------|------------------------|-------|
| sandpit_intro          | Added to final answer | ungraded, interactive (click-based) exercise — no code to fill in. Added a markdown note explaining the calculus: following -∇f(x,y) downhill (gradient descent) until the gradient measured is ~0. |
| sandpit_depth_only     | Added to final answer | ungraded. Added a note explaining why it's harder: no gradient is given, so direction must be estimated via finite differences (extra dips spent estimating ∂f/∂x, ∂f/∂y). |
| sandpit_random         | Added to final answer | ungraded. Same gradient-descent idea, on a freshly randomized surface each run. |

Note: these cells call `%run "readonly/sandpit-exercises.ipynb"`, a file from the Coursera platform — the interactive widgets won't run outside that environment, which is expected since the exercise isn't graded.

---
Folder layout (matches what you set up in `final answer/`):
- `final answer/algebra/` — linear algebra course notebooks
  - `Identifying_special_matrices.ipynb`
  - `GramSchmidtProcess.ipynb`
  - `ReflectingBear.ipynb`
  - `PageRank.ipynb`
- `final answer/calcules/` — multivariate calculus course notebooks
  - `TheSandpit.ipynb`
  - `TheSandpit_Part2.ipynb`
  - `Backpropagation.ipynb`
  - `GradientDescentInASandpit.ipynb`
  - `FittingHeightsData.ipynb`

## FittingHeightsData.ipynb (Multivariate Calculus)

| Part           | Status                | Notes |
|------------------|------------------------|-------|
| dfdmu           | Added to final answer | was blank. `∂f/∂μ = f(x,mu,sig) * (x-mu)/sig**2`, verified against numerical differentiation (error ~1e-11) |
| dfdsig          | Added to final answer | was blank. `∂f/∂σ = f(x,mu,sig) * ((x-mu)**2 - sig**2)/sig**3`, verified against numerical differentiation (error ~1e-12) |
| steepest_step   | Added to final answer | the σ term of the Jacobian was blank (`???`). Filled with `-2*(y-f(x,mu,sig)) @ dfdsig(x,mu,sig)`, mirroring the given μ term. Verified the full Jacobian against numerical differentiation of χ² itself. |

## GradientDescentInASandpit.ipynb (Multivariate Calculus)

| Part              | Status                | Notes |
|--------------------|------------------------|-------|
| Simple example     | Added to final answer | ungraded, code was already complete (fixed step right, ignores f/J/H) — added a note on why this fails as a strategy |
| Steepest Descent   | Added to final answer | ungraded, already complete (`-gamma * J`) — added a note on why -J points downhill and the γ tuning trade-off |
| Hessian            | Added to final answer | ungraded, already complete (`-inv(H) @ J`, Newton's method) — added a note on fast local convergence vs. risk of heading to a maximum/saddle far from the minimum |
| Hybrid method      | Added to final answer | ungraded, already complete — added a note on how the `step @ -J <= 0` / norm check falls back to steepest descent, basically a simple trust-region idea |
| Try your own       | Added to final answer | open-ended prompt, left as instructions only (no specific answer to fill in) |

## Backpropagation.ipynb (Multivariate Calculus)

| Part   | Status                | Notes |
|--------|------------------------|-------|
| J_W3   | Added to final answer | provided in the framework, unchanged |
| J_b3   | Added to final answer | was blank. Filled: same first two lines as J_W3 (dC/da3, times σ'(z3)), then sum over training examples instead of multiplying by a2 |
| J_W2   | Added to final answer | provided in the framework, unchanged |
| J_b2   | Added to final answer | was blank. Filled: same backprop-through-layer-3 steps as J_W2, then sum instead of multiplying by a1 |
| J_W1   | Added to final answer | was blank. Filled: backprop through layer 3, then layer 2, then multiply by a0 |
| J_b1   | Added to final answer | was blank. Filled: same chain as J_W1, then sum instead of multiplying by a0 |

Verified all 6 Jacobians (W1,b1,W2,b2,W3,b3) numerically against finite-difference gradients of the cost function on a small test network — max error ~1e-11 (floating point noise), confirming the formulas are correct.

## TheSandpit_Part2.ipynb (Multivariate Calculus)

| Part                    | Status                | Notes |
|--------------------------|------------------------|-------|
| sandpit_multiple_minima  | Added to final answer | ungraded. Note added: gradient descent only finds *a* local minimum, not necessarily the global one — once inside a basin you can't escape it by following -∇f alone; random restarts help. |
| sandpit_rocks            | Added to final answer | ungraded. Note added: noise on the surface creates many spurious shallow local minima, so -∇f gets distracted by rocks instead of pointing at the true minimum. |
| sandpit_well             | Added to final answer | ungraded. Note added: a narrow well has a tiny basin of attraction — gradient descent is blind to minima narrower than your sampling/step resolution. |
