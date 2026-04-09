---
name: pr-reviewer
description: |
  自动审查 GitHub/GitLab Pull Request，输出结构化审查报告。
  当用户提到"review PR"、"审查代码"、"代码审查"、"code review"、
  "检查 PR"、"review this PR"时触发。
  支持安全漏洞检测、代码质量评估、性能问题发现、风格一致性检查。
metadata:
  openclaw:
    emoji: "👁️"
---

# PR Reviewer — 自动代码审查 Skill

## 概述

自动审查 GitHub/GitLab Pull Request，生成结构化审查报告。

## 触发条件

用户提到以下关键词时自动触发：
- "review PR" / "审查 PR" / "检查 PR"
- "code review" / "代码审查"
- "review this branch" / "review this commit"

## 审查流程

### 第一步：获取 PR 信息

**GitHub（优先使用 gh CLI）：**
```
gh pr view <PR号> --repo <owner/repo> --json title,body,author,files,additions,deletions,commits
gh pr diff <PR号> --repo <owner/repo>
```

**GitLab（使用 API）：**
```
curl --header "PRIVATE-TOKEN: <token>" "https://gitlab.com/api/v4/projects/<id>/merge_requests/<iid>/changes"
```

**如果用户只给仓库地址，没有 PR 号：**
1. 用 `gh pr list --repo <owner/repo> --state open` 列出打开的 PR
2. 让用户选择要审查的 PR

### 第二步：分析 Diff

对每个变更文件进行以下分析：

#### 2.1 文件分类
| 类型 | 扩展名 |
|------|--------|
| Python | .py |
| JavaScript/TypeScript | .js, .jsx, .ts, .tsx |
| Go | .go |
| Rust | .rs |
| Java | .java |
| 配置文件 | .yaml, .yml, .json, .toml, .env |
| 前端 | .html, .css, .vue, .svelte |
| SQL | .sql |
| Shell | .sh, .bash, .zsh |

#### 2.2 安全审查（Critical）

检查以下安全问题：

**硬编码密钥/凭证：**
- API Key、Secret Key、Token、Password
- 数据库连接字符串含明文密码
- JWT Secret
- AWS/Stripe/GitHub 等第三方密钥

**SQL 注入：**
- 字符串拼接 SQL（非参数化查询）
- `f"SELECT * FROM users WHERE id = {user_id}"` 模式
- `.format()` 或 `%s` 格式化 SQL

**XSS：**
- `dangerouslySetInnerHTML`
- `innerHTML` 赋值用户输入
- 未转义的模板输出

**路径遍历：**
- 直接拼接用户输入到文件路径
- `os.path.join` 未校验 `..`

**命令注入：**
- `os.system(user_input)`
- `subprocess.call(user_input, shell=True)`
- 未转义的 `eval()` / `exec()`

**不安全的反序列化：**
- `pickle.loads(untrusted_data)`
- `yaml.load()` 未指定 Loader
- `eval()` 反序列化 JSON 以外的格式

**依赖安全：**
- requirements.txt / package.json 中含已知漏洞版本
- 未锁定版本号（`requests>=2.0` 应改为 `requests==2.31.0`）

#### 2.3 代码质量（Major）

**函数/方法过长：**
- 单个函数超过 50 行 → 建议拆分
- 嵌套层级超过 3 层 → 建议提取

**重复代码：**
- 相似逻辑出现 3 次以上 → 建议提取公共函数/组件

**错误处理缺失：**
- `try/except` 空的 except 块
- 未处理 None/空值
- 异步操作无超时设置
- 数据库操作无回滚

**类型安全：**
- Python: 缺少类型注解的关键函数
- TypeScript: 使用 `any` 类型
- 未校验外部输入类型

**命名问题：**
- 单字母变量名（循环计数器除外）
- 缩写不一致（`getUser` vs `get_user`）
- 布尔变量未用 is/has/can 前缀

#### 2.4 性能问题（Minor）

**数据库：**
- N+1 查询模式
- 缺少索引的 WHERE 条件
- SELECT * 查询大表
- 循环内数据库调用

**内存：**
- 大列表在循环中 append 未预分配
- 未关闭文件句柄（应用 `with` 语句）
- 未释放的数据库连接

**API：**
- 缺少分页的列表接口
- 并发请求无限流控制
- 缺少缓存的重复计算

**前端：**
- 未 debounce 的高频事件监听
- 大列表未虚拟滚动
- 不必要的全局状态更新

#### 2.5 风格一致性（Info）

- import 顺序不符合 PEP 8 / ESLint 规则
- 混用引号（单引号 vs 双引号）
- 缩进不一致（Tab vs Space）
- 行尾空白 / 多余空行

### 第三步：生成审查报告

输出格式：

```markdown
## PR 审查报告

**PR**: #<编号> - <标题>
**作者**: @<username>
**变更**: +<additions> -<deletions>（<files> 个文件）

### 总评分：85/100

### 🔴 Critical（0）
无

### 🟠 Major（2）

#### [安全] SQL 注入风险 — `backend/users.py:42`
```python
# 问题代码
cursor.execute(f"SELECT * FROM users WHERE name = '{name}'")
```
**建议**：使用参数化查询
```python
cursor.execute("SELECT * FROM users WHERE name = %s", (name,))
```

#### [质量] 函数过长 — `backend/services.py:110-180`
`process_order()` 函数 70 行，建议拆分为：
- `validate_order()` — 参数校验
- `calculate_price()` — 价格计算
- `save_order()` — 持久化

### 🟡 Minor（3）

#### [性能] N+1 查询 — `backend/api/orders.py:55`
循环内调用 `get_user()` 导致 N+1 查询。建议用 `prefetch_related` 或批量查询。

#### [质量] 空 except 块 — `backend/utils.py:23`
```python
try:
    result = api_call()
except:
    pass  # 吞掉所有异常
```
建议至少记录日志。

#### [风格] import 顺序 — `backend/main.py:1-8`
标准库、第三方库、本地模块应分组并排序。

### ✅ 亮点
- API 设计 RESTful，版本号清晰
- 错误码定义规范
- Dockerfile 使用多阶段构建，镜像体积优化好
```

### 第四步：交互操作（可选）

审查完成后询问用户：
1. 是否需要直接评论到 PR？（需要 gh CLI + 写权限）
2. 是否需要针对某个问题详细展开？
3. 是否需要生成修复代码？

## 注意事项

- 对大 PR（>20 文件或 >2000 行变更）优先审查核心业务逻辑文件，跳过自动生成的文件
- 始终尊重用户的代码风格偏好，风格类问题标记为 Info
- 不确定的问题标记为 "建议" 而非 "必须修改"
- 新增代码比删除代码审查更严格
