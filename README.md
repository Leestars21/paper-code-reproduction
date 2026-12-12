# Paper Code Reproduction

从论文到可运行的代码，在复现中理解研究方法。

中文 · [English](README.en.md)

[开始复现](#开始复现) · [安装](#安装) · [可核验示例](examples/sample-requests.md#目录助手的实际运行) · [方法参考](#方法参考) · [反馈](https://github.com/Leestars21/paper-code-reproduction/issues)

## 沿着方法读代码，沿着代码查结果

适用于机器学习、计算科学与工程论文。先选择一个目标：核心算法行为、一张图、一张表或一项指标，再建立最小基线。每个复现任务用下面的对应关系保留阅读路径：

| 追踪什么 | 到哪里读 | 需要留下什么 |
| --- | --- | --- |
| 论文方法 | `notes.md` | 原文公式或实验定位、假设与缺失细节 |
| 对应实现 | `code/` | 与方法对应的代码、明确的运行入口 |
| 运行证据 | `results/` | 实际指标、图表与日志，及原文对比条件 |

`README.md` 给出目标、运行命令与当前状态；原始材料保留在 `paper_src/`。已有项目可以沿用自己的结构。完整方法、代理基线、部分实现和未验证的比较分别标明。

**本仓可核验的示例：** [目录助手](examples/sample-requests.md#目录助手的实际运行)已实际生成这条阅读路径和待填的运行入口；它没有读取论文或产生科研结果。本仓分发 Skill、方法参考和辅助脚本，论文实现由具体复现任务完成。

## 安装

需要支持 Agent Skills 的 Codex 环境及可用的 PDF 阅读能力。将以下请求交给 Codex：

```text
请从 https://github.com/Leestars21/paper-code-reproduction 安装仓库中的
paper-code-reproduction/ Skill 到我的用户级 Skill 目录。
先检查同名安装；已有目录时保留内容，说明如何更新。
```

也可以下载或克隆仓库，将其中的 `paper-code-reproduction/` 整个目录复制到当前环境支持的用户级 Skill 目录。支持 `~/.codex/skills` 的环境可使用 `~/.codex/skills/paper-code-reproduction/`；Windows 对应 `%USERPROFILE%\.codex\skills\paper-code-reproduction\`。

安装后在新会话检查 `$paper-code-reproduction` 是否可用。具体复现的运行依赖、数据与计算资源由论文和目标决定。

## 开始复现

把目标 PDF 放入项目目录，说明想理解或复现的部分：

```text
使用 $paper-code-reproduction 复现当前文件夹中的论文。
先实现一个核心方法，给出原文定位、对应代码和可运行命令。
把实际运行证据与原文比较，标明假设、代理数据和未验证的部分。
保持项目紧凑，不生成大量过程报告。
```

有多篇候选论文时，需要指定目标。已有官方代码、数据或补充材料时，一并说明；也可以先选择 [一张图、一个指标或代理基线](examples/sample-requests.md)。

原始资产缺失时，先完成可核验的部分，并说明哪些比较尚不能成立。阅读顺序是 `README.md` → `notes.md` → 运行入口 → `results/`；有充分比较结果时再补充报告。

## 数据与分享

论文全文、私有数据、实验日志和输出可能包含版权或隐私信息。保留在本地的原始材料不等于获得再分发许可；分享复现仓库前分别检查源码、样例、数据、图表与日志。

附带 PDF 检查脚本只整理文件候选与基本元数据，正文阅读由当前可用的 PDF 工具完成。公开反馈使用脱敏输入；不要上传完整论文、私有数据或凭据。

## 开发与验证

附带辅助脚本使用 Python 标准库；论文复现项目的依赖另行确定。支持 Skill Creator 的环境可对 `paper-code-reproduction/` 运行其 `quick_validate.py`。脚本入口可通过帮助参数检查，例如：

```text
python paper-code-reproduction/scripts/inspect_pdf.py --help
python paper-code-reproduction/scripts/scaffold_reproduction_workspace.py --help
```

目录助手的命令与实际输出见[可核验示例](examples/sample-requests.md#目录助手的实际运行)。维护规则见 [AGENTS.md](AGENTS.md)。

## 方法参考

- [复现流程](paper-code-reproduction/references/reproduction-workflow.md)
- [科学机器学习与工程检查](paper-code-reproduction/references/scientific-ml-guidance.md)
- [按领域选择检查项](paper-code-reproduction/references/domain-playbooks.md)
- [结果与图表表达](paper-code-reproduction/references/visual-reporting.md)

## 反馈与许可

通过 [Issues](https://github.com/Leestars21/paper-code-reproduction/issues) 反馈问题或建议，也欢迎 Pull Request。说明论文类型、目标、已脱敏的输入、实际结果与期望行为。

本项目使用 [MIT 许可证](LICENSE)，不替论文、数据或复现项目决定许可。
