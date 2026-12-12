# Paper Code Reproduction

[中文](README.md) · English · [Project](https://github.com/Leestars21/paper-code-reproduction)

Turn a local paper's core method into readable, runnable code so you can learn through implementation. Designed for machine learning, computational science and engineering papers, with explicit substitutions and scope when original data or details are missing.

[Installation](#installation) · [Start a reproduction](#start-a-reproduction) · [More examples](examples/sample-requests.en.md) · [Feedback](https://github.com/Leestars21/paper-code-reproduction/issues)

## How it works

Choose one valuable target first: core algorithm behavior, a figure, a table or a metric. Implement a minimal baseline around that target, run relevant checks and use the results to decide whether further experiments are needed.

The reproduction keeps a clear reading path:

- `README.md`: target, commands, status and reading order.
- `notes.md`: method, equations, assumptions, missing details and deviations.
- `code/`: runnable entrypoint and method implementation.
- `results/`: metrics, figures and logs from actual runs.
- `paper_src/`: the original paper and supplements.

Existing projects can keep their conventions. Proxy data, partial implementations and unverified claims are identified separately rather than presented as original paper results.

## Installation

Use a Codex environment supporting Agent Skills and PDF reading. You can ask Codex:

```text
Install the paper-code-reproduction/ skill from
https://github.com/Leestars21/paper-code-reproduction into my user-level skill directory.
Check for an existing installation first; preserve its contents and explain how to update it.
```

Alternatively, download or clone the repository and copy the entire `paper-code-reproduction/` directory into the user-level skill directory your environment supports. Environments supporting `~/.codex/skills` can use `~/.codex/skills/paper-code-reproduction/`; on Windows this is `%USERPROFILE%\.codex\skills\paper-code-reproduction\`.

Start a new chat to check that `$paper-code-reproduction` is available.

## Start a reproduction

Place the target PDF in the project directory and describe what you want to understand or reproduce:

```text
Use $paper-code-reproduction to reproduce the paper in this folder.
Implement the core method first, provide a runnable command and record deviations.
Keep the project compact without generating many process reports.
```

Specify the target if several papers are present. Mention official code, data or supplements when available. You can also begin with [one figure, one metric or a proxy baseline](examples/sample-requests.en.md).

Runtime dependencies, data and compute depend on the paper and target. When original assets are unavailable, complete the verifiable subset and explain which comparisons remain unsupported.

## Data and sharing

Full papers, private data, experimental logs and outputs may contain copyrighted or personal material. Keeping originals locally does not establish redistribution rights. Review source code, examples, data, figures and logs separately before sharing a reproduction repository.

This repository provides a skill, method references and helper scripts, without paper datasets or completed research results. The bundled PDF inspection script collects file candidates and basic metadata; available PDF tools handle reading the paper itself.

## Development and validation

Bundled helper scripts use the Python standard library. A reproduction project's dependencies are determined separately. Environments with Skill Creator can run its `quick_validate.py` against `paper-code-reproduction/`. Check script entrypoints with help options, for example:

```text
python paper-code-reproduction/scripts/inspect_pdf.py --help
python paper-code-reproduction/scripts/scaffold_reproduction_workspace.py --help
```

See [AGENTS.md](AGENTS.md) for maintenance rules. Further references:

- [Reproduction workflow](paper-code-reproduction/references/reproduction-workflow.md)
- [Scientific ML and engineering checks](paper-code-reproduction/references/scientific-ml-guidance.md)
- [Domain-specific checks](paper-code-reproduction/references/domain-playbooks.md)
- [Results and visual reporting](paper-code-reproduction/references/visual-reporting.md)

## Feedback and license

Use [Issues](https://github.com/Leestars21/paper-code-reproduction/issues) for problems and suggestions. Pull requests are welcome. Describe the paper type, target, redacted input, observed result and expected behavior without uploading full papers, private data or credentials.

This project uses the [MIT License](LICENSE); it does not determine the license of papers, data or reproduction projects.
