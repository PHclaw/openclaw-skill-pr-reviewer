# OpenClaw Skill: PR Reviewer

> 自动审查 GitHub/GitLab Pull Request，输出结构化审查报告。

## 功能

- 🔴 **安全审查**：SQL 注入、XSS、命令注入、硬编码密钥、不安全反序列化
- 🟠 **代码质量**：函数长度、重复代码、错误处理、类型安全、命名规范
- 🟡 **性能问题**：N+1 查询、内存泄漏、缺失缓存、未分页接口
- 🔵 **风格一致性**：import 顺序、引号风格、缩进规范

## 安装

将 `SKILL.md` 放入 OpenClaw skills 目录：

```bash
# 方式一：复制到 personal skills 目录
cp SKILL.md ~/.agents/skills/pr-reviewer/SKILL.md

# 方式二：复制到 bundled skills 目录
cp SKILL.md <openclaw-config>/skills/pr-reviewer/SKILL.md
```

## 使用

在 OpenClaw 中直接对话即可触发：

```
Review PR #42 in PHclaw/secretscanner
审查一下 PHclaw/agentflow 的最新 PR
```

## 评分标准

| 等级 | 分数扣减 | 说明 |
|------|---------|------|
| 🔴 Critical | -20~50 | 安全漏洞，必须修复 |
| 🟠 Major | -5~10 | 代码质量问题，强烈建议修复 |
| 🟡 Minor | -2~5 | 性能/可维护性，建议修复 |
| 🔵 Info | -0~1 | 风格问题，可选修复 |

## 输出示例

```markdown
## PR 审查报告

**PR**: #42 - feat: add secret pattern scanner
**作者**: @PHclaw
**变更**: +245 -38（8 个文件）

### 总评分：87/100

### 🔴 Critical（0）
无

### 🟠 Major（2）
...
```

## 支持的平台

- GitHub（通过 gh CLI 或 REST API）
- GitLab（通过 REST API）

## License

MIT
