# Sample Requests

[中文](sample-requests.md) · [Back to the project](../README.en.md)

## An actual workspace helper run

This public example uses an existing helper. On 2026-12-13, the following command was run with Python 3.11.13 in an empty isolated directory:

```text
python paper-code-reproduction/scripts/scaffold_reproduction_workspace.py --project-root _smoke_readme20261213
```

Excerpt from the actual terminal output (local path lines omitted):

```text
Profile: compact-code-first
Optional starters were skipped. Re-run with --include-optional only when needed.
```

It created `paper_src/`, `code/`, `results/`, `README.md` and `notes.md`. The generated README already contains this reading path:

| Location | Generated content | What the reproduction task supplies |
| --- | --- | --- |
| `README.md` | Target, reading order, run command and current-result sections | Target paper, actual entrypoint and evidence |
| `notes.md` | Paper facts, method, equations, assumptions and deviations sections | Paper locations and implementation decisions |
| `code/`, `results/` | Empty directories | Method code and actual run results |

The generated `How to Run` contains only the commented example `# python code/run_baseline.py`; that entrypoint file does not exist yet. This check confirms workspace and reading-path generation. No paper was supplied, algorithm implemented or research metric produced. See the [workspace helper source](../paper-code-reproduction/scripts/scaffold_reproduction_workspace.py).

## Request a method-to-code mapping

```text
Use $paper-code-reproduction to reproduce the paper in this folder.
Start with one core equation or experimental behavior; record its paper location
and assumptions in notes.md, implement it under code/ and provide a run command.
Store actual results under results/; identify original, substitute and unverified conditions.
```

This is a sample request. Its paper implementation and results require execution and validation in the task.

## Understand and implement the core method

```text
Use $paper-code-reproduction to reproduce the local paper PDF in this folder.
Focus on core model behavior first, keep the structure compact and explain the reading order.
```

## Build a first baseline from the paper

```text
Use $paper-code-reproduction to read this paper, record its method and assumptions,
scaffold a compact workspace and implement the first runnable baseline.
```

## Original data is unavailable

```text
Use $paper-code-reproduction to rebuild the method from this paper.
If original data is unavailable, make a proxy baseline and identify substitute data,
assumptions and the scope of valid comparisons.
```

## Reproduce one figure or table

```text
Use $paper-code-reproduction to reproduce one headline figure or table from this paper.
Keep implementation under code/ and actual metrics or figures under results/.
Record deviations from the paper's settings.
```
