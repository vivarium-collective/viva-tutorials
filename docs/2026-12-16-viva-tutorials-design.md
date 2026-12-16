# Design: Vivarium code tutorials (`viva-tutorials`)

**Date:** 2026-12-16
**Status:** awaiting approval

## Intent & why
Give a brand-new Vivarium reader — often a simulator author — a code-first path
that teaches *how Vivarium works* and *how to use it*, ending in the two recipes
they actually came for (wrap a real simulator; compose two). The artifact is a
series of runnable Jupyter notebooks, linked from the top of the org README next
to the Users Guide / Vivarium Lab links.

Primary constraint: **minimize generated slop.** Notebooks are hand-written,
technical, code-forward, with minimal prose; every notebook is executed by CI so
no cell output is fabricated and nothing rots silently.

## Goals
- A coherent, ordered series a newcomer can walk top-to-bottom.
- Each notebook independently runnable (install → run → see output).
- Openable in Colab/Binder; also rendered inside the viva-docs web guide.
- CI executes every notebook; a failing cell fails the build (the anti-slop gate).
- One new link at the top of the org README.

## Non-goals / anti-goals
- Not a reference manual (that's viva-docs prose) — tutorials teach by doing.
- Not auto-generated prose or filler markdown between cells.
- Not re-teaching the workbench/study world in depth (#8 bridges out to existing
  prose tutorials, doesn't duplicate them).
- Not a dumping ground for the existing scratch notebooks — those are *raw
  material to curate*, not shipped as-is.

## Constraints
- Ecosystem convention: `viva-*` naming, `uv` for envs, GitHub Actions CI.
- viva-docs is mkdocs-material; no jupyter plugin yet.
- Keep notebook dependencies minimal so CI stays fast and install is easy.

## Approaches considered
- **A (chosen):** own `viva-tutorials` repo (source of truth, CI-executed) +
  rendered into viva-docs via `mkdocs-jupyter`. README link → viva-docs tutorials
  landing. Runnable-by-CI *and* inside the unified guide. Cost: cross-repo wiring,
  sim deps installed to execute.
- **B (fallback):** notebooks directly in viva-docs/docs/tutorials/. Simplest
  wiring, but loads docs CI with simulator execution, or forfeits the anti-slop
  guarantee if execution is skipped.
- **C (rejected):** repo only, no embedding — a second web home outside the
  guide, less discoverable from docs.

## The series (ordered; one notebook each)
Concepts → recipes → bridge.

0. **Hello, Vivarium** — install, run an existing composite, watch it tick + emit.
1. **Schema & state** — types, stores, the `apply` law (why deltas merge).
2. **Your first Process** — update / interval / ports; run standalone.
3. **Steps vs Processes** — derived state; when to use which.
4. **Composites & wiring** — wire two processes through a shared store; scheduler.
5. **Emitters & reading output** — record state, pull into a dataframe/plot.
6. **Recipe: wrap a real simulator** — wrap an ODE/SBML solver as a Process.
7. **Recipe: compose two simulators** — couple e.g. FBA + ODE into a composite.
8. **From composite to Study** — hand off to workbench/evidence; link existing
   prose tutorials.

Raw material to curate (not ship as-is): `process-bigraph/notebooks/tutorial_0…5`,
`bigraph-schema/notebooks/{core,units}`, selected `bigraph-viz/notebooks`.

## Builder's calls (settled here, flag if wrong)
- **Repo name:** `viva-tutorials`.
- **Notebook files:** `00-hello-vivarium.ipynb` … `08-composite-to-study.ipynb`.
- **Env/deps:** `pyproject.toml` + `uv`; base deps bigraph-schema, process-bigraph,
  bigraph-viz, matplotlib/pandas. Recipes #6–7 add the lightest real bridges:
  `viva-tellurium` (or scipy) for the ODE/SBML wrap, `viva-cobra` for FBA.
- **CI:** GitHub Actions runs `jupyter nbconvert --to notebook --execute` on each
  notebook; any cell error fails the build. Executed outputs committed.
- **viva-docs integration:** add `mkdocs-jupyter`; bring notebooks in via git
  submodule at `docs/tutorials/notebooks/`; extend the existing Tutorials nav;
  Colab badge per notebook.
- **Org README:** add one link in the top row + a short "Code tutorials" entry,
  pointing at the viva-docs tutorials landing page.

## Left to the builder
- Exact composite used in #0 and the two simulators paired in #7 (pick from the
  catalog for the smallest honest multiscale example).
- Whether Binder is added alongside Colab.
- Per-notebook cell-by-cell content (written against real, executed APIs).

## Delivery shape
Likely sequenced PRs: (1) `viva-tutorials` repo with notebooks 0–5 + CI;
(2) recipes 6–8; (3) viva-docs rendering + nav; (4) org README link. Order/scope
finalized in the plan (writing-plans).
