# Strict Coding Guard Skill

这是一个为“先审题、先质疑、再编码”设计的 Claude Code skill 示例仓库，适合作为课程作业上传到 GitHub。

## Skill 目标

这个 skill 用来约束编码流程，而不是直接盲目执行需求。它会要求代理先理解任务、确认整体方案、质疑不合理设计，并在实现过程中保持接口与数据库风格统一。

## 核心规则

- 收到任务后，先复述目标、范围、约束和潜在风险。
- 只要需求、命名、接口设计、字段设计、边界条件存在不清楚或不合理之处，必须先提问或提出异议。
- 只有在整体方案确认无误后，才进入逐步执行。
- 编码时，接口命名、返回结构、参数风格必须与项目既有风格一致。
- 编码时，数据库表名、字段名、类型语义、命名风格必须与项目既有风格一致。
- 每次新增接口或新增数据库字段时，必须同步记录到同一个 Markdown 文件 `api_db_registry.md`。
- 完成后，需要总结本次新增或变更的接口与字段，并提醒核对登记文档。

## 目录结构

```text
skills/
  strict-coding-guard/
    SKILL.md
    examples.md
    api_db_registry.md
```

## 使用方式

将 `skills/strict-coding-guard/SKILL.md` 作为你的自定义 skill 内容，放到你的 Claude Code skill 目录或作为作业展示文件提交。

你也可以在演示时向老师说明：

1. 这个 skill 不会直接写代码。
2. 它先做需求审查与方案确认。
3. 它会对不合理设计提出质疑。
4. 它会强制要求接口和数据库字段留痕登记。

## 上传到 GitHub 的基本步骤

```bash
git init
git add README.md skills/strict-coding-guard/SKILL.md skills/strict-coding-guard/examples.md skills/strict-coding-guard/api_db_registry.md
git commit -m "Add strict coding guard skill"
```

然后在 GitHub 新建仓库后执行：

```bash
git branch -M main
git remote add origin <你的仓库地址>
git push -u origin main
```

## 演示建议

你可以给老师展示一个需求，例如：

- “帮我设计一个用户注册接口，并新增用户表字段”

然后说明这个 skill 会先：

- 审核需求是否完整
- 质疑字段是否合理
- 确认接口风格是否和项目一致
- 最后提醒把新接口和新字段写入 `api_db_registry.md`
