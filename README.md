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
| 2 | [`02-your-first-process`](notebooks/02-your-first-process.ipynb) | Write a `Process`: ports, interval, update |
| 3 | [`03-steps-vs-processes`](notebooks/03-steps-vs-processes.ipynb) | Steps vs Processes, and when to use which |
| 4 | [`04-composites-and-wiring`](notebooks/04-composites-and-wiring.ipynb) | Wire processes through a shared store; the scheduler |
| 5 | [`05-emitters-and-output`](notebooks/05-emitters-and-output.ipynb) | Record state, pull results into a dataframe, plot |
| 6 | [`06-recipe-wrap-a-simulator`](notebooks/06-recipe-wrap-a-simulator.ipynb) | **Recipe:** wrap a real SBML/ODE simulator as a Process |
| 7 | [`07-recipe-compose-two-simulators`](notebooks/07-recipe-compose-two-simulators.ipynb) | **Recipe:** couple two simulators into one composite |
| 8 | [`08-composite-to-study`](notebooks/08-composite-to-study.ipynb) | Make a composite a graded study, then an engine-driven investigation |

## Run them locally

```bash
uv sync                               # notebooks 0–5
uv sync --extra recipes               # add the simulator bridges for 6–7
uv sync --extra recipes --extra studies  # add the study/investigation workflow for 8
uv run jupyter lab
```

Or open any notebook in Colab via the badge at the top of the notebook.

## Where this fits

These tutorials are also rendered in the
[Vivarium Users Guide](https://vivarium-collective.github.io/viva-docs/tutorials/).
For the stack itself, see [bigraph-schema](https://github.com/vivarium-collective/bigraph-schema)
(types), [process-bigraph](https://github.com/vivarium-collective/process-bigraph)
(engine), and [vivarium-workbench](https://github.com/vivarium-collective/vivarium-workbench)
(studies).
