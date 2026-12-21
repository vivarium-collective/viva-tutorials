# Vivarium Tutorials

Code-first Jupyter tutorials for the [Vivarium](https://github.com/vivarium-collective)
ecosystem — for coders who want to see the actual code.

You are often a simulator author. These notebooks teach **how Vivarium works** and
**how to use it**: start with the type system and the process/composite primitives,
then get to the two recipes you came for — *wrap a real simulator* and *compose two*.

Every notebook is run top-to-bottom by CI on each push (`nbconvert --execute`); a
failing cell fails the build. The outputs you see are real.

## The series

Read them in order. Each is self-contained and runnable.

| # | Notebook | What you learn |
|---|----------|----------------|
| 0 | [`00-hello-vivarium`](notebooks/00-hello-vivarium.ipynb) | Install, run a composite, watch it tick and emit |
| 1 | [`01-schema-and-state`](notebooks/01-schema-and-state.ipynb) | Types, stores, and the `apply` law — why deltas merge |
| 2 | [`02-units-and-dimensions`](notebooks/02-units-and-dimensions.ipynb) | Units on port types; the engine converts across wires |
| 3 | [`03-your-first-process`](notebooks/03-your-first-process.ipynb) | Write a `Process`: ports, interval, update |
| 4 | [`04-steps-vs-processes`](notebooks/04-steps-vs-processes.ipynb) | Steps vs Processes, and when to use which |
| 5 | [`05-composites-and-wiring`](notebooks/05-composites-and-wiring.ipynb) | Wire processes through a shared store; draw the bigraph |
| 6 | [`06-emitters-and-output`](notebooks/06-emitters-and-output.ipynb) | Record state, pull results into a dataframe, plot |
| 7 | [`07-recipe-wrap-a-simulator`](notebooks/07-recipe-wrap-a-simulator.ipynb) | **Recipe:** wrap a real SBML/ODE simulator as a Process |
| 8 | [`08-recipe-compose-two-simulators`](notebooks/08-recipe-compose-two-simulators.ipynb) | **Recipe:** couple two simulators into one composite |
| 9 | [`09-templates-and-holes`](notebooks/09-templates-and-holes.ipynb) | Templates with open **sites** (holes): design a composite with a slot left open, inspect it, fill it, build and run |
| 10 | [`10-composite-from-catalog`](notebooks/10-composite-from-catalog.ipynb) | Pull a ready-made composite, inspect and draw it, run and visualize |
| 11 | [`11-recipe-parameter-estimation-ensemble`](notebooks/11-recipe-parameter-estimation-ensemble.ipynb) | **Recipe:** estimate → ensemble → analyze → visualize as one Step DAG |
| 12 | [`12-process-contracts`](notebooks/12-process-contracts.ipynb) | Design-by-contract: `requires`/`ensures`/cost on a Process, wire discharge, a derived composite contract, and runtime enforcement |
| 13 | [`13-studies-and-investigations`](notebooks/13-studies-and-investigations.ipynb) | The capstone: a study is a composite with a model site, an investigation is one site per member; grade a composite into evidence and drive an investigation |
| 14 | [`14-recipe-wrap-an-ode-solver`](notebooks/14-recipe-wrap-an-ode-solver.ipynb) | **Recipe:** the wrapping pattern at its lightest — expose `scipy.integrate.odeint` as a Process |
| 15 | [`15-declarative-math`](notebooks/15-declarative-math.ipynb) | Define processes from math expressions (`MathExpressionStep` + `Tick`): auto-ordered pipelines, continuous signals → events |
| 16 | [`16-graph-rewrite-reactions`](notebooks/16-graph-rewrite-reactions.ipynb) | Reaction rules that rewire the bigraph itself — add/remove/bond nodes, run to quiescence, and watch the topology change |
| 17 | [`17-the-type-system-up-close`](notebooks/17-the-type-system-up-close.ipynb) | Inspect types, generate defaults, `fill` partial state, register your own type, and draw a typed instance |

## Run them locally

```bash
uv sync                                  # core notebooks (0–6, 9, 12, 14–17)
uv sync --extra recipes                  # add the simulator bridges for 7–8, 11
uv sync --extra recipes --extra studies  # add the study/investigation workflow for 13
uv sync --extra recipes --extra studies --extra catalog  # add the ecosystem catalog for 10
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
