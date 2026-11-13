# Paper Code Reproduction

中文 | [English](README.en.md) · [项目主页](https://github.com/Leestars21/paper-code-reproduction)

把本地论文的核心方法变成可运行、可阅读的代码，帮助你边实现边理解。适合机器学习、计算科学与工程论文；原始数据或细节缺失时，会明确标记替代方案和复现限制。

## 能得到什么

- 一个可运行的最小基线，以及运行命令和实际验证证据。
- 论文事实、实现假设、缺失信息和与原文的偏差。
- 简洁的阅读路径：从 README 和方法笔记开始，再看代码与结果。

默认使用 `paper_src/`、`code/`、`results/`、`README.md` 和 `notes.md`；已有项目可沿用自己的结构。仅有代理数据或部分实现时，不会把结果冒充论文原始结论。

## 安装与使用

在 Codex 中输入：

```text
请从 https://github.com/Leestars21/paper-code-reproduction 安装 paper-code-reproduction skill。
```

也可以克隆仓库，将其中 `paper-code-reproduction/` 目录复制到 `~/.codex/skills/paper-code-reproduction`；Windows 路径为 `%USERPROFILE%\.codex\skills\paper-code-reproduction`。安装后开启新会话。

```text
使用 $paper-code-reproduction 复现当前文件夹中的论文，先实现核心方法并说明与论文的差异。
```

更多示例见 [使用示例](examples/sample-requests.md)。

## 验证与限制

使用 Codex `skill-creator` 的 `quick_validate.py` 检查 skill；辅助脚本在 `paper-code-reproduction/scripts/`。论文数据、依赖、计算资源和复现成功均不能保证；不要公开论文全文、私有数据、密钥或敏感信息。欢迎通过 Issues 或 Pull Requests 反馈。MIT 许可，见 [LICENSE](LICENSE)。
