# 示例请求

[English](sample-requests.en.md) · [返回项目首页](../README.md)

## 目录助手的实际运行

这是现有辅助脚本的公开示例。2026-12-13 使用 Python 3.11.13，在空的隔离目录运行以下命令：

```text
python paper-code-reproduction/scripts/scaffold_reproduction_workspace.py --project-root _smoke_readme20261213
```

实际终端输出摘录（省略本机路径行）：

```text
Profile: compact-code-first
Optional starters were skipped. Re-run with --include-optional only when needed.
```

它创建了 `paper_src/`、`code/`、`results/`、`README.md` 和 `notes.md`。生成的 README 已包含以下阅读路径：

| 位置 | 生成内容 | 后续复现任务填写 |
| --- | --- | --- |
| `README.md` | 目标、阅读顺序、运行命令与当前结果栏目 | 目标论文、实际入口和证据 |
| `notes.md` | 原文事实、方法、公式、假设和差异栏目 | 原文定位与实现判断 |
| `code/`、`results/` | 空目录 | 方法代码、实际运行结果 |

生成的 `How to Run` 只有注释示例 `# python code/run_baseline.py`，该入口文件尚不存在。这次验证确认目录和阅读路径生成成功；没有输入论文、实现算法或产生研究指标。脚本源码见[目录助手](../paper-code-reproduction/scripts/scaffold_reproduction_workspace.py)。

## 从方法到代码的请求

```text
使用 $paper-code-reproduction 复现当前文件夹中的论文。
先选一条核心公式或一个实验行为，在 notes.md 记录原文定位与假设，
在 code/ 实现对应方法，并提供运行命令。
把实际结果放在 results/；比较时标明原始条件、替代条件和未验项。
```

这是调用示例，具体论文的实现与结果需要在任务中运行验证。

## 理解并实现核心方法

```text
使用 $paper-code-reproduction 复现当前文件夹中的论文。
先实现核心模型行为，保持项目结构紧凑，并说明阅读代码的顺序。
```

## 从论文开始建立基线

```text
使用 $paper-code-reproduction 阅读这篇论文，整理方法与假设，
建立紧凑的复现目录，并实现第一个可运行基线。
```

## 原始数据不可获得

```text
使用 $paper-code-reproduction 重建这篇论文的方法。
如果原始数据不可获得，先做代理基线，明确替代数据、假设与比较范围。
```

## 复现一张图或一张表

```text
使用 $paper-code-reproduction 复现这篇论文的一张主要图或表。
把实现放在 code/，把实际运行的指标和图表放在 results/，
记录与论文设置的差异。
```
