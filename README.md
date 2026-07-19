# Human Friendly Report

一个面向 Codex 的中文报告重构 Skill，用于将数据详实但阅读负担较高的分析材料，整理为结论先行、行动前置、证据可追溯的正式报告。

## 适用场景

- 经营分析与数据分析报告
- 市场研究与战略评估
- 项目复盘与风险报告
- 客户报告与管理层决策材料

## 核心能力

- 先给出核心判断，再展开主要结论和分析依据
- 将建议决策与行动计划前置
- 区分已确认事实、基于证据的判断和待验证假设
- 保留数据口径、来源、限制和相反证据
- 清理对话式、生成式和内部过程表达，使报告可直接提交

## 安装

在 Codex 中提供本仓库地址并要求安装此 Skill，或使用系统自带的 Skill Installer：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo yesaze2077/human-friendly-report \
  --path . \
  --name human-friendly-report
```

安装后，Skill 位于 `~/.codex/skills/human-friendly-report/`，并会在后续对话中生效。

## 使用方式

向 Codex 提供原始分析材料，并明确要求使用 `human-friendly-report` 重构。例如：

> 使用 human-friendly-report，将这份经营分析整理成可直接提交管理层的决策报告。

默认输出结构为：

1. 核心判断
2. 主要结论
3. 建议决策与行动计划
4. 分析依据
5. 数据、方法与限制

完整规则见 [`SKILL.md`](./SKILL.md)。

## 隐私说明

Skill 规则不包含客户、个人、业务指标或凭据信息。使用时仍应避免将敏感材料发布到不受控的环境，并遵循所在组织的数据处理要求。

## 许可证

本仓库暂未附带开源许可证。公开可见不等于授予复制、修改或分发权限。
