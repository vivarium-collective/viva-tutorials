# Vivarium Tutorials

Code-first Jupyter tutorials for the [Vivarium](https://github.com/vivarium-collective)
ecosystem — for coders who want to see the actual code.

You are often a simulator author. These notebooks teach **how Vivarium works** and
**how to use it**: start with the type system and the process/composite primitives,
then get to the two recipes you came for — *wrap a real simulator* and *compose two*.

Every notebook is run top-to-bottom by CI on each push (`nbconvert --execute`); a
failing cell fails the build. The outputs you see are real.

## The series

Read them in order — each builds on the last, and every notebook ends with a link to the next. The series moves through five acts: the data model, authoring processes, composing them, wrapping real tools, and the ecosystem that turns a composite into a study.

**A · Foundations — the data model**

| # | Notebook | What you learn |
|---|----------|----------------|
| 0 | [`00-hello-vivarium`](notebooks/00-hello-vivarium.ipynb) | Install, run a composite, watch it tick and emit |
| 1 | [`01-schema-and-state`](notebooks/01-schema-and-state.ipynb) | Types, stores, and the `apply` law — why deltas merge |
| 2 | [`02-the-type-system-up-close`](notebooks/02-the-type-system-up-close.ipynb) | Inspect types, generate defaults, `fill` partial state, register your own, draw a typed instance |
| 3 | [`03-units-and-dimensions`](notebooks/03-units-and-dimensions.ipynb) | Units on port types; the engine converts across wires |

**B · Processes — authoring behavior**

| # | Notebook | What you learn |
|---|----------|----------------|
| 4 | [`04-your-first-process`](notebooks/04-your-first-process.ipynb) | Write a `Process`: ports, interval, update |
| 5 | [`05-steps-vs-processes`](notebooks/05-steps-vs-processes.ipynb) | Steps vs Processes, and when each fires |
| 6 | [`06-declarative-math`](notebooks/06-declarative-math.ipynb) | Define a process from math expressions (`MathExpressionStep` + `Tick`): auto-ordered pipelines, signals → events |

**C · Composites — compose, observe, restructure**

| # | Notebook | What you learn |
|---|----------|----------------|
| 7 | [`07-composites-and-wiring`](notebooks/07-composites-and-wiring.ipynb) | Wire processes through a shared store; draw the bigraph |
| 8 | [`08-emitters-and-output`](notebooks/08-emitters-and-output.ipynb) | Record state, pull results into a dataframe, plot |
| 9 | [`09-graph-rewrite-reactions`](notebooks/09-graph-rewrite-reactions.ipynb) | Reaction rules that rewire the bigraph itself — run to quiescence, watch the topology change |

**D · Recipes — wrapping real tools (lightest first)**

| # | Notebook | What you learn |
|---|----------|----------------|
| 10 | [`10-recipe-wrap-an-ode-solver`](notebooks/10-recipe-wrap-an-ode-solver.ipynb) | **Recipe:** the wrapping pattern at its lightest — `scipy.integrate.odeint` as a Process |
| 11 | [`11-recipe-wrap-a-simulator`](notebooks/11-recipe-wrap-a-simulator.ipynb) | **Recipe:** the same pattern on a real SBML/ODE simulator (COPASI) |
| 12 | [`12-recipe-compose-two-simulators`](notebooks/12-recipe-compose-two-simulators.ipynb) | **Recipe:** couple two simulators into one composite (dynamic FBA) |
| 13 | [`13-recipe-parameter-estimation-ensemble`](notebooks/13-recipe-parameter-estimation-ensemble.ipynb) | **Recipe:** estimate → ensemble → analyze as one Step DAG |

**E · Reuse, contracts, studies — the ecosystem**

| # | Notebook | What you learn |
|---|----------|----------------|
| 14 | [`14-composite-from-catalog`](notebooks/14-composite-from-catalog.ipynb) | Pull a ready-made composite from the ecosystem, inspect, draw, and run it |
| 15 | [`15-process-contracts`](notebooks/15-process-contracts.ipynb) | Design-by-contract: `requires`/`ensures`/cost on a Process, wire discharge, a derived composite contract, runtime enforcement |
| 16 | [`16-templates-and-holes`](notebooks/16-templates-and-holes.ipynb) | Templates with open **sites** (holes): design a composite with a slot left open, inspect it, fill it, build and run |
| 17 | [`17-studies-and-investigations`](notebooks/17-studies-and-investigations.ipynb) | The capstone: a study is a composite with a model site, an investigation one site per member; grade a composite into evidence and drive an investigation |

## Run them locally

```bash
uv sync                                  # core notebooks (0–10, 15, 16)
uv sync --extra recipes                  # add the simulator bridges for 11–13
uv sync --extra recipes --extra studies  # add the study/investigation workflow for 17
uv sync --extra recipes --extra studies --extra catalog  # add the ecosystem catalog for 14
uv run jupyter lab
```

Notebooks 5, 9, and 10 draw the bigraph with [`bigraph-viz`](https://github.com/vivarium-collective/bigraph-viz),
which shells out to [graphviz](https://graphviz.org) — install the `dot` binary
(`apt-get install graphviz` / `brew install graphviz`) to run those cells.

Or open any notebook in Colab via the badge at the top of the notebook.

## Where this fits

These tutorials are also rendered in the
[Vivarium Users Guide](https://vivarium-collective.github.io/viva-docs/tutorials/).
For the stack itself, see [bigraph-schema](https://github.com/vivarium-collective/bigraph-schema)
(types), [process-bigraph](https://github.com/vivarium-collective/process-bigraph)
(engine), and [vivarium-workbench](https://github.com/vivarium-collective/vivarium-workbench)
(studies).
