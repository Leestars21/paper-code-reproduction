# Paper Code Reproduction

From a paper to runnable code. Learn the method through reproduction.

[中文](README.md) · English

[Start a reproduction](#start-a-reproduction) · [Installation](#installation) · [Verified helper example](examples/sample-requests.en.md#an-actual-workspace-helper-run) · [Method references](#method-references) · [Feedback](https://github.com/Leestars21/paper-code-reproduction/issues)

## Follow the method into code, then check the evidence

For machine learning, computational science and engineering papers. Choose one target first: core algorithm behavior, a figure, a table or a metric, then build a minimal baseline. Each reproduction keeps the following reading path:

| What to trace | Where to read | What to retain |
| --- | --- | --- |
| Paper method | `notes.md` | Original equation or experiment location, assumptions and missing details |
| Implementation | `code/` | Code corresponding to the method and a named runnable entrypoint |
| Run evidence | `results/` | Actual metrics, figures and logs, with conditions for comparison to the paper |

`README.md` gives the target, commands and current status; original materials stay in `paper_src/`. Existing projects can keep their conventions. Full methods, proxy baselines, partial implementations and unverified comparisons are identified separately.

**A verifiable example in this repository:** the [workspace helper](examples/sample-requests.en.md#an-actual-workspace-helper-run) has generated this reading path and a placeholder for the run command. It has not read a paper or produced research results. This repository distributes the skill, method references and helpers; each reproduction task supplies its paper implementation.

## Installation

Use a Codex environment supporting Agent Skills and PDF reading. Ask Codex:

```text
Install the paper-code-reproduction/ skill from
https://github.com/Leestars21/paper-code-reproduction into my user-level skill directory.
Check for an existing installation first; preserve its contents and explain how to update it.
```

Alternatively, download or clone the repository and copy the entire `paper-code-reproduction/` directory into the user-level skill directory your environment supports. Environments supporting `~/.codex/skills` can use `~/.codex/skills/paper-code-reproduction/`; on Windows this is `%USERPROFILE%\.codex\skills\paper-code-reproduction\`.

Start a new chat to check that `$paper-code-reproduction` is available. Runtime dependencies, data and compute for a reproduction depend on the paper and target.

## Start a reproduction

Place the target PDF in the project directory and describe what you want to understand or reproduce:

```text
Use $paper-code-reproduction to reproduce the paper in this folder.
Implement one core method first, linking its location in the paper to code and a run command.
Compare actual run evidence with the paper; identify assumptions, proxy data and unverified parts.
Keep the project compact without generating many process reports.
```

Specify the target if several papers are present. Mention official code, data or supplements when available. You can also begin with [one figure, one metric or a proxy baseline](examples/sample-requests.en.md).

When original assets are unavailable, complete the verifiable subset and explain which comparisons remain unsupported. Read `README.md` → `notes.md` → the runnable entrypoint → `results/`; add a report when substantial comparisons justify it.

## Data and sharing

Full papers, private data, experimental logs and outputs may contain copyrighted or personal material. Keeping originals locally does not establish redistribution rights. Review source code, examples, data, figures and logs separately before sharing a reproduction repository.

The bundled PDF inspection script collects file candidates and basic metadata; available PDF tools handle reading the paper itself. Use redacted input in public feedback without uploading full papers, private data or credentials.

## Development and validation

Bundled helper scripts use the Python standard library. A reproduction project's dependencies are determined separately. Environments with Skill Creator can run its `quick_validate.py` against `paper-code-reproduction/`. Check script entrypoints with help options, for example:

```text
python paper-code-reproduction/scripts/inspect_pdf.py --help
python paper-code-reproduction/scripts/scaffold_reproduction_workspace.py --help
```

See the [verifiable example](examples/sample-requests.en.md#an-actual-workspace-helper-run) for the workspace helper command and actual output, and [AGENTS.md](AGENTS.md) for maintenance rules.

## Method references

- [Reproduction workflow](paper-code-reproduction/references/reproduction-workflow.md)
- [Scientific ML and engineering checks](paper-code-reproduction/references/scientific-ml-guidance.md)
- [Domain-specific checks](paper-code-reproduction/references/domain-playbooks.md)
- [Results and visual reporting](paper-code-reproduction/references/visual-reporting.md)

## Feedback and license

Use [Issues](https://github.com/Leestars21/paper-code-reproduction/issues) for problems and suggestions. Pull requests are welcome. Describe the paper type, target, redacted input, observed result and expected behavior.

This project uses the [MIT License](LICENSE); it does not determine the license of papers, data or reproduction projects.
