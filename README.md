# Paper Code Reproduction

中文 · [English](README.en.md) · [项目主页](https://github.com/Leestars21/paper-code-reproduction)

把本地论文的核心方法变成可运行、可阅读的代码，帮助你边实现边理解。适用于机器学习、计算科学与工程论文；原始数据或细节缺失时，明确记录替代方案与复现范围。

[安装](#安装) · [开始复现](#开始复现) · [更多示例](examples/sample-requests.md) · [反馈](https://github.com/Leestars21/paper-code-reproduction/issues)

## 工作方式

先选择一个有价值的目标：核心算法行为、一张图、一张表或一项指标。围绕这个目标实现最小基线、运行必要检查，再根据结果决定是否扩大实验。

复现项目保留清楚的阅读路径：

- `README.md`：目标、运行命令、当前状态和阅读顺序。
- `notes.md`：论文方法、公式、假设、缺失信息与实现偏差。
- `code/`：可运行入口和方法实现。
- `results/`：实际运行的指标、图表和日志。
- `paper_src/`：原始论文与补充资料。

已有项目可以沿用自己的结构。代理数据、部分实现和未验证的结论会分别标明，不作为论文原始结果。

## 安装

需要支持 Agent Skills 的 Codex 环境及可用的 PDF 阅读能力。可以将以下请求交给 Codex：

```text
请从 https://github.com/Leestars21/paper-code-reproduction 安装仓库中的
paper-code-reproduction/ Skill 到我的用户级 Skill 目录。
先检查同名安装；已有目录时保留内容，说明如何更新。
```

也可以下载或克隆仓库，将其中的 `paper-code-reproduction/` 整个目录复制到当前环境支持的用户级 Skill 目录。支持 `~/.codex/skills` 的环境可使用 `~/.codex/skills/paper-code-reproduction/`；Windows 对应 `%USERPROFILE%\.codex\skills\paper-code-reproduction\`。

安装后在新会话检查 `$paper-code-reproduction` 是否可用。

## 开始复现

把目标 PDF 放入项目目录，说明想理解或复现的部分：

```text
使用 $paper-code-reproduction 复现当前文件夹中的论文。
先实现核心方法，给出可运行命令，并记录与原文的差异。
保持项目紧凑，不生成大量过程报告。
```

有多篇候选论文时，需要指定目标。已有官方代码、数据或补充材料时，一并说明；也可以先选择 [一张图、一个指标或代理基线](examples/sample-requests.md)。

具体运行依赖、数据与计算资源由论文和目标决定。原始资产缺失时，先完成可核验的部分，并说明哪些比较尚不能成立。

## 数据与分享

论文全文、私有数据、实验日志和输出可能包含版权或隐私信息。保留在本地的原始材料不等于获得再分发许可；分享复现仓库前分别检查源码、样例、数据、图表与日志。

本仓库提供 Skill、方法参考和辅助脚本，不包含论文数据集或已经完成的研究结果。附带 PDF 检查脚本只整理文件候选与基本元数据，正文阅读由当前可用的 PDF 工具完成。

## 开发与验证

附带辅助脚本使用 Python 标准库；论文复现项目的依赖另行确定。支持 Skill Creator 的环境可对 `paper-code-reproduction/` 运行其 `quick_validate.py`。脚本入口可通过帮助参数检查，例如：

```text
python paper-code-reproduction/scripts/inspect_pdf.py --help
python paper-code-reproduction/scripts/scaffold_reproduction_workspace.py --help
```

维护规则见 [AGENTS.md](AGENTS.md)。进一步方法参考：

- [复现流程](paper-code-reproduction/references/reproduction-workflow.md)
- [科学机器学习与工程检查](paper-code-reproduction/references/scientific-ml-guidance.md)
- [按领域选择检查项](paper-code-reproduction/references/domain-playbooks.md)
- [结果与图表表达](paper-code-reproduction/references/visual-reporting.md)

## 反馈与许可

通过 [Issues](https://github.com/Leestars21/paper-code-reproduction/issues) 反馈问题或建议，也欢迎 Pull Request。说明论文类型、目标、已脱敏的输入、实际结果与期望行为；不要在公开反馈中上传完整论文、私有数据或凭据。

本项目使用 [MIT 许可证](LICENSE)，不替论文、数据或复现项目决定许可。
