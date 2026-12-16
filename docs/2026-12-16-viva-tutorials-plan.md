# Vivarium Code Tutorials Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a curated series of runnable, CI-executed Jupyter notebooks that teach a newcomer (often a simulator author) how Vivarium works and how to use it, rendered into viva-docs and linked from the org README.

**Architecture:** A new `viva-tutorials` repo is the source of truth: notebooks `00`–`08`, a `uv` env, and GitHub Actions that run every notebook under `nbconvert --execute` (a failing cell fails the build — the anti-slop gate). viva-docs renders the already-executed notebooks via `mkdocs-jupyter` (execute OFF — it only renders committed outputs) pulled in as a git submodule. The org README gets one new top-row link.

**Tech Stack:** Jupyter, `uv`, bigraph-schema, process-bigraph, bigraph-viz, matplotlib/pandas; viva-tellurium (ODE/SBML recipe), viva-cobra (FBA recipe); GitHub Actions; mkdocs-material + mkdocs-jupyter.

**Spec:** `viva-tutorials/docs/2026-12-16-viva-tutorials-design.md` (currently at `/private/tmp/claude-502/s/204059622960/scratchpad/2026-12-16-viva-tutorials-design.md`; committed into the repo in Task 1).

## TDD adaptation for notebooks
There is no unit-test-first cycle for a tutorial. The equivalent, used in every
notebook task below:
1. **Author** the notebook (objective + cell outline) against the REAL API — the
   implementer reads the named existing notebook / package source and writes
   cells that actually call the current API. No invented calls.
2. **Execute-gate (the test):** run
   `uv run jupyter nbconvert --to notebook --execute --inplace <nb>` in a clean
   env; it must complete with **zero cell errors**, and committed outputs are the
   execution's real outputs. This is what CI re-runs.
3. **Commit** the executed notebook.

A notebook that can't be made to execute cleanly is a failing task — fix the
code, don't silence the cell.

## Global Constraints
- Naming: `viva-tutorials` repo; notebooks `00-hello-vivarium.ipynb` … `08-composite-to-study.ipynb`.
- Env: `uv` + `pyproject.toml`; pin dependency **versions** so CI installs are reproducible. CI installs from pyproject only (no ad-hoc pip in cells).
- Prose is minimal and technical; code-forward. No filler markdown, no fabricated outputs.
- No AI-attribution trailers/footers on any commit or PR (per repo working-mode rules).
- Worktree discipline: for every existing repo touched (viva-docs, `.github`), work in a dedicated worktree off `origin/main`, never commit in the canonical checkout.
- Recipe #6 uses **viva-tellurium** (confirmed), not scipy.

## Review Focus
- **Clean-env install:** a notebook imports something absent from `pyproject.toml` (works on the author's machine, fails fresh). → Task 1 CI runs in a clean runner installing only from pyproject; Tasks 2–9 are gated by that same CI.
- **Stale committed outputs:** committed outputs drift from the code. → CI **re-executes** every notebook (does not trust committed outputs); the build fails if execution errors. (Covered by Task 1 CI design.)
- **Heavy/platform-specific sim install** (tellurium, cobra) breaks CI. → Task 1 pins versions and proves the full dependency set installs + a notebook executes on the CI OS before recipe tasks land.
- **Docs double-execution:** mkdocs-jupyter re-executing notebooks at docs-build time would need sim deps in docs CI and could diverge. → Task 10 configures mkdocs-jupyter with execution OFF; viva-docs renders committed outputs only.
- **README markup breakage:** the org README link row is centered HTML; a careless edit breaks alignment. → Task 11's check renders/inspects the row and keeps the existing structure.

---

### Task 1: Scaffold `viva-tutorials` + CI + Notebook 0 (Hello, Vivarium)

Notebook 0 is the smallest end-to-end proof that the toolchain and the execute-gate work, so it ships with the scaffold.

**Files:**
- Create: `viva-tutorials/pyproject.toml`, `viva-tutorials/README.md`, `viva-tutorials/LICENSE`, `viva-tutorials/.gitignore`
- Create: `viva-tutorials/notebooks/00-hello-vivarium.ipynb`
- Create: `viva-tutorials/.github/workflows/execute-notebooks.yml`
- Create: `viva-tutorials/docs/2026-12-16-viva-tutorials-design.md` (the spec)

**Interfaces:**
- Produces: the repo layout (`notebooks/`), the `uv` env, and the CI workflow name/command that Tasks 2–9 rely on to be gated. CI command: `uv run jupyter nbconvert --to notebook --execute --inplace notebooks/*.ipynb` (or a loop) run on a clean Ubuntu runner, `uv sync` first.

- [ ] **Step 1: Create the repo on GitHub** under `vivarium-collective`, clone into a worktree, set `pyproject.toml` with pinned base deps (bigraph-schema, process-bigraph, bigraph-viz, matplotlib, pandas, jupyter, nbconvert, ipykernel) and a `[project]` name `viva-tutorials`.
- [ ] **Step 2: Author `00-hello-vivarium.ipynb`** — objective: *install → load an existing composite from the catalog → run it N steps → read emitted state → one plot.* Pick the smallest real composite that runs with base deps only (mine `process-bigraph/notebooks/tutorial_0_quickstart.ipynb` for the current API). Cells written against the real API.
- [ ] **Step 3: Execute-gate** — `uv run jupyter nbconvert --to notebook --execute --inplace notebooks/00-hello-vivarium.ipynb`; expect zero cell errors; outputs populated.
- [ ] **Step 4: Write the CI workflow** `execute-notebooks.yml`: clean Ubuntu runner, install `uv`, `uv sync`, execute all `notebooks/*.ipynb`, fail on any cell error.
- [ ] **Step 5: Write `README.md`** — one-paragraph intent + the ordered series list (links) + per-notebook Colab badge convention; commit the design doc under `docs/`.
- [ ] **Step 6: Push, open PR, confirm CI is green** (the CI run executing notebook 0 is the verification). Expected: workflow passes.

---

### Task 2: Notebook 1 — Schema & state
**Files:** Create `viva-tutorials/notebooks/01-schema-and-state.ipynb`
**Interfaces:** Consumes Task 1 env + CI gate.
- [ ] **Step 1: Author** — objective: *types, stores, the `apply` law (why independent deltas merge).* Mine `bigraph-schema/notebooks/core.ipynb` and `units.ipynb` for the current API; show a store, a type, an `apply` of two deltas, and the merged result.
- [ ] **Step 2: Execute-gate** — `nbconvert --execute --inplace`; zero errors.
- [ ] **Step 3: Commit.**

---

### Task 3: Notebook 2 — Your first Process
**Files:** Create `viva-tutorials/notebooks/02-your-first-process.ipynb`
**Interfaces:** Consumes Task 1 env; builds on concepts from Task 2 (reference, don't repeat).
- [ ] **Step 1: Author** — objective: *write a minimal `Process` (ports / `interval` / `update`), run it standalone, read its trajectory.* Mine `process-bigraph/notebooks/tutorial_1.ipynb` / `tutorial_2.ipynb`.
- [ ] **Step 2: Execute-gate** — zero errors.
- [ ] **Step 3: Commit.**

---

### Task 4: Notebook 3 — Steps vs Processes
**Files:** Create `viva-tutorials/notebooks/03-steps-vs-processes.ipynb`
- [ ] **Step 1: Author** — objective: *the Step/Process distinction; write a `Step` that computes derived state; when to use which.* Mine the process-bigraph tutorials for a current Step example.
- [ ] **Step 2: Execute-gate** — zero errors.
- [ ] **Step 3: Commit.**

---

### Task 5: Notebook 4 — Composites & wiring
**Files:** Create `viva-tutorials/notebooks/04-composites-and-wiring.ipynb`
- [ ] **Step 1: Author** — objective: *wire two processes through a shared store; show the tick scheduler advancing them.* Reuse the Process from Task 3's concept; mine `process-bigraph/notebooks/process-bigraphs.ipynb`.
- [ ] **Step 2: Execute-gate** — zero errors.
- [ ] **Step 3: Commit.**

---

### Task 6: Notebook 5 — Emitters & reading output
**Files:** Create `viva-tutorials/notebooks/05-emitters-and-output.ipynb`
- [ ] **Step 1: Author** — objective: *attach an emitter, record state over a run, pull results into a dataframe and one plot.* Mine `process-bigraph/notebooks/visualize_processes.ipynb` and bigraph-viz basics for the current emitter + viz API.
- [ ] **Step 2: Execute-gate** — zero errors; the plot renders.
- [ ] **Step 3: Commit; open PR for notebooks 1–5 (or append to the running branch per execution method); confirm CI green.**

---

### Task 7: Notebook 6 — Recipe: wrap a real simulator (viva-tellurium)
**Files:** Create `viva-tutorials/notebooks/06-recipe-wrap-a-simulator.ipynb`; Modify `pyproject.toml` (add pinned `viva-tellurium`).
**Interfaces:** Produces the wrapped-ODE Process pattern that Task 8 composes.
- [ ] **Step 1: Add `viva-tellurium`** (pinned) to `pyproject.toml`; `uv sync`; verify it imports in the CI OS (a scratch execute before authoring).
- [ ] **Step 2: Author** — objective: *take a real SBML/Antimony model, run it through viva-tellurium as a process-bigraph Process, read the trajectory.* Use viva-tellurium's own README/examples for the current API; this is the core simulator-author recipe — emphasize the ports/wiring, not Tellurium internals.
- [ ] **Step 3: Execute-gate** — zero errors.
- [ ] **Step 4: Commit.**

---

### Task 8: Notebook 7 — Recipe: compose two simulators
**Files:** Create `viva-tutorials/notebooks/07-recipe-compose-two-simulators.ipynb`; Modify `pyproject.toml` (add pinned `viva-cobra`).
**Interfaces:** Consumes the tellurium process pattern from Task 7.
- [ ] **Step 1: Add `viva-cobra`** (pinned); `uv sync`; scratch-execute import check on CI OS.
- [ ] **Step 2: Author** — objective: *the smallest honest multiscale coupling — e.g. a viva-cobra FBA process + the tellurium ODE process sharing a store (metabolite/flux exchange).* If an FBA+ODE pairing proves fiddly, fall back to two tellurium ODE modules coupled through a shared store; record which pairing was used and why in the notebook's intro cell. Mine `viva-cobra` README + `spatio-flux`/`cdFBA` for a real coupling pattern.
- [ ] **Step 3: Execute-gate** — zero errors.
- [ ] **Step 4: Commit.**

---

### Task 9: Notebook 8 — From composite to Study (bridge)
**Files:** Create `viva-tutorials/notebooks/08-composite-to-study.ipynb`
- [ ] **Step 1: Author** — objective: *show how a composite becomes a workbench Study (what a study.yaml captures, how a run becomes evidence) at a pointing-out depth, then link the existing viva-docs prose tutorials (`tutorials/first-study.md`) for the full workflow.* Keep it short; do NOT duplicate the workbench guide. If a live workbench run can't be executed in CI, keep this notebook's executable cells to composite-side code and make the study hand-off narrative + links (still must execute cleanly).
- [ ] **Step 2: Execute-gate** — zero errors.
- [ ] **Step 3: Commit; open PR for notebooks 6–8; confirm CI green.**

---

### Task 10: Render notebooks into viva-docs
**Files (in a viva-docs worktree):** Modify `viva-docs/mkdocs.yml` (add `mkdocs-jupyter` plugin + nav entries), `viva-docs/pyproject.toml` (add `mkdocs-jupyter`); add `viva-tutorials` as a git submodule at `viva-docs/docs/tutorials/notebooks/`; add Colab badge links.
**Interfaces:** Consumes the committed, executed notebooks from Tasks 1–9.
- [ ] **Step 1:** Add the submodule at `docs/tutorials/notebooks/`.
- [ ] **Step 2:** Add `mkdocs-jupyter` to `pyproject.toml`; configure it in `mkdocs.yml` with **execution OFF** (render committed outputs only).
- [ ] **Step 3:** Extend the existing `Tutorials:` nav block with the eight notebooks (keep `first-run.md` / `first-study.md`); add a one-line `tutorials/index.md` intro to the code series + Colab badges.
- [ ] **Step 4: Verify** — `uv run mkdocs build` succeeds and the notebooks render (check `site/` for the tutorial pages). Expected: clean build, notebooks visible with outputs.
- [ ] **Step 5: Commit; open PR; confirm docs CI/build green.**

---

### Task 11: Add the org README tutorials link
**Files (in a `.github` worktree):** Modify `vivarium-collective/.github/profile/README.md`
**Interfaces:** Consumes the rendered tutorials landing URL from Task 10.
- [ ] **Step 1:** In the centered top link row, add a third entry after Vivarium Lab (e.g. `🧑‍💻 Code Tutorials →` → `https://vivarium-collective.github.io/viva-docs/tutorials/`), preserving the existing `&nbsp;·&nbsp;` separators and `<p align="center">` structure. Optionally add a short "Code tutorials" line under **Start here**.
- [ ] **Step 2: Verify** the markdown/HTML renders with the row intact (preview or inspect) and the link resolves to the published page.
- [ ] **Step 3: Commit; open PR.**

---

## Notes for the executor
- Each notebook's real test is the CI execute-gate; there is no separate pytest. Treat "zero cell errors in a clean env" as the pass condition.
- Do not fabricate API calls or outputs. If an API in an existing notebook has drifted, read the current package source and write to the real API; if something genuinely can't run, that's a finding to report, not a cell to fake.
- Keep PRs draft-first where CI is heavy, to cut Actions minutes (repo working-mode preference).
