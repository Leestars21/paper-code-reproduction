# Paper Code Reproduction

[中文](README.md) | English · [Project](https://github.com/Leestars21/paper-code-reproduction)

Turn the core method of a local paper into readable, runnable code. Designed for machine learning, computational science and engineering papers, this skill makes substitutions and missing evidence explicit when original data or details are unavailable.

## What you get

- A minimal runnable baseline, commands and actual verification evidence.
- Paper facts, implementation assumptions, missing details and deviations.
- A clear path from the README and method notes to code and results.

The default layout uses `paper_src/`, `code/`, `results/`, `README.md` and `notes.md`; existing project conventions can take precedence. Proxy and partial results are not presented as original paper results.

## Install and use

Ask Codex:

```text
Install the paper-code-reproduction skill from https://github.com/Leestars21/paper-code-reproduction.
```

Or clone this repository and copy its `paper-code-reproduction/` directory to `~/.codex/skills/paper-code-reproduction` (Windows: `%USERPROFILE%\.codex\skills\paper-code-reproduction`). Start a new session after installation.

```text
Use $paper-code-reproduction to implement the core method in the paper in this folder and explain the differences from the paper.
```

See [more examples](examples/sample-requests.en.md).

## Validation and limits

Validate the skill with Codex `skill-creator`'s `quick_validate.py`; helper scripts are in `paper-code-reproduction/scripts/`. Original data, dependencies, compute and successful reproduction are not guaranteed. Do not publish full papers, private data, credentials or sensitive material. Issues and pull requests are welcome. MIT license; see [LICENSE](LICENSE).
