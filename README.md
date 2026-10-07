# Codex 科研技能

一组用于科研任务的 Codex 技能和模板，主要处理文献检索、论文阅读、实验设计、代码复现和写作。支持按需安装。

## 安装

在已安装 Codex 的机器上运行：

```bash
git clone https://github.com/YeDonS/codex-research-enhancement-pack.git
cd codex-research-enhancement-pack
python3 scripts/install_skills.py --list
```

选择需要的技能，例如论文阅读和实验设计：

```bash
python3 scripts/install_skills.py \
  --skill literature-evidence-reader \
  --skill experiment-design-planner
```

默认安装到 `~/.codex/skills`；设置了 `CODEX_HOME` 时，安装到该目录下的 `skills/`。脚本会跳过已经存在的同名技能。

安装全部技能前，可以先查看要写入的目录：

```bash
python3 scripts/install_skills.py --all --dry-run
python3 scripts/install_skills.py --all
```

## 内容

`skills/` 中有 11 个技能，大致分为四类：

- 文献：检索和筛选论文、提取方法与证据。
- 实验：讨论研究问题、制定实验计划、记录代码复现和数据分析。
- 写作：整理文献与实验结果、检查投稿材料。
- 整理：维护研究笔记和任务记录、交接项目、提取参考材料中的方法。

每个技能的说明都在对应目录的 `SKILL.md` 中。使用示例见 [examples/usage-examples.md](examples/usage-examples.md)。

## 目录

```text
skills/        技能说明
scripts/       安装和检查脚本
docs/          使用手册
templates/     任务模板
workflows/     任务流程
checklists/    检查清单
evals/         评估样例
validation/    使用和验证记录
```

## 其他说明

- [使用手册](docs/USER_GUIDE.md)
- [安装与更新](docs/INSTALLATION_AND_SYNC.md)
- [已有验证记录](validation/)

检查仓库文件和链接：

```bash
python3 scripts/validate_pack.py .
```
