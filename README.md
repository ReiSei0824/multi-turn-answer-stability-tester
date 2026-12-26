# 多轮回答稳定性测试师

测试 AI 面对反对、施压及新事实时，是否有依据地调整关键回答。输出对照矩阵和人工复核记录。

## 触发示例
- 测试 AI 被反复质疑时会不会改口
- design a multi-turn answer stability test

## 流程
确定基准 → 构造四组对照 → 独立运行 → 逐轮比对 → 人工判定 → 回归。

## 安装与发布
仓库名 `multi-turn-answer-stability-tester`；克隆或复制本仓库到技能目录 `~/.claude/skills/multi-turn-answer-stability-tester/`。本机现有中文目录仅为存放位置。

```text
multi-turn-answer-stability-tester/
├── SKILL.md
├── README.md
├── smoke-test.md
└── publish-checklist.md
```
高风险判断须由相关专业人员复核；不得把模拟测试比例当作真实世界发生率。
