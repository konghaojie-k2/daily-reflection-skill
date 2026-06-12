---
name: daily-reflection
description: 代码日志与项目规划助手。记录每日代码活动，与 daily-git-check 联动追踪任务进度。当用户说"记录代码"、"写日志"、"今日代码"、"做计划"、"早省"、"中省"、"晚省"、"状态同步"、"继续上次"、"昨日遗留"、"决策记录"时触发。
---

# daily-reflection - 与 daily-git-check 联动

把每天的代码活动和项目状态关联起来，通过 context-sync.json 实现跨会话状态同步。

---

## 核心理念

借鉴"吾日三省吾身"：
- **一省**：今天计划写什么？（计划 → 读 context-sync.json 的 pending_tasks）
- **二省**：实际写了什么？（执行 → 更新 context-sync.json 的 recent_changes）
- **三省**：代码对应哪个需求？（映射 → 更新 context-sync.json 的 pending_tasks 状态）

## 核心原则

1. **创建 plan 先于执行** — 复杂任务先写入 context-sync.json
2. **每 2 次操作主动询问是否记录** — 防止信息丢失
3. **决策前读计划** — 保持目标清晰
4. **完成后更新状态** — pending → in_progress → complete
5. **记录所有错误** — 防止重复犯错
6. **时间戳统一获取** — 优先 get-current-time skill，降级为 PowerShell
7. **commit 提醒** — 完成任务时主动询问是否 commit（不强制，由用户决定）

---

## 数据存储

### 文件结构总览

| 文件 | 位置 | 说明 |
|------|------|------|
| context-sync.json | .daily_reflection/ | **核心状态快照**（进度/待办/活跃发现/最近文件/下次方向） |
| decisions.md | .daily_reflection/ | **决策知识库**（活跃区 `---` 之上 + 归档区之下） |
| daily-status.md | .daily_reflection/ | **每日流程打卡模板**（早省/晚省 checklist，不存业务数据） |
| archive/findings-history.md | .daily_reflection/archive/ | **发现归档**（已解决/过时的陷阱） |
| archive/tasks-history.md | .daily_reflection/archive/ | **任务归档**（已完成任务的详细记录） |
| inbox/ | .daily_reflection/ | **待处理输入**（临时想法、截图、参考资料） |

### context-sync.json 格式

```json
{
  "last_session": "2026-05-11T13:05",
  "phase": "Phase 3/4",
  "progress": "95%",
  "pending_tasks": [
    {"id": "T-032", "title": "任务描述", "priority": "medium"}
  ],
  "active_findings": ["最多8条活跃陷阱"],
  "recent_changes": ["最近修改的关键文件，最多5个"],
  "next_focus": "下次建议的一句话"
}
```

### decisions.md 格式

```markdown
# 决策记录

> 活跃决策（仍影响当前行为）在前，归档（已完结）在后，以 `---` 分隔。

---

## [活跃] 决策标题
- **日期**: 2026-05-11
- **约束**: 对代码的约束/规则（必须仍生效）
- **原因**: 选择原因
- **状态**: 已采纳

---

## [归档] 旧决策标题
- **日期**: 2026-05-03
- **归档理由**: 已稳定运行 / 已执行完毕 / 已推翻
```

#### 状态管理规则

| 状态 | 定义 | 放置位置 |
|------|------|---------|
| 活跃 | 仍影响当前代码行为（每次编译/写代码都要遵守） | 活跃区 |
| 已执行完毕 | 决策已落地执行，后续代码不再受约束 | 归档区 |
| 已推翻 | 之前采纳，后来发现不合适而撤销 | 归档区（写明推翻原因） |

**禁止重复**：同一件事只在活跃或归档一处出现，不两处都写。

**归档时机**：
- 代码重构完成 → 立即归档（如"移除 CLI 模块"）
- 功能取消/推翻 → 立即归档并写明原因（如"AI 阅读助手先设计后推翻"）
- 规则稳定运行超过 30 天 → 归档（如"使用 KaTeX"）

### daily-status.md 格式

```markdown
# 每日流程

> 强制每日检查清单，不存具体业务数据（业务数据在 context-sync.json）。

---

## 早省（会话开始时检查）
- [ ] 读取 context-sync.json，确认当前阶段、进度、待办任务
- [ ] 检查 inbox/ 是否有新文件待处理
- [ ] 确认今日主攻方向（参考 next_focus）

## 晚省（会话结束时回顾）
- [ ] 更新 context-sync.json（progress、pending_tasks、recent_changes）
- [ ] active_findings 是否 > 8 条？是则归档 3 条到 archive/findings-history.md
- [ ] 今日有无新决策？追加到 decisions.md（已执行完毕/已推翻放归档区，仍影响行为的放活跃区）
- [ ] 今日有无完成任务？从 pending_tasks 移除
- [ ] decisions.md 归档区是否过长？是则将旧归档移到 archive/findings-history.md（保留最近归档在 decisions.md）
```

### 归档规则

| 内容 | 保留上限 | 归档位置 |
|------|---------|---------|
| `active_findings` | 8 条 | `archive/findings-history.md` |
| decisions 归档区 | 过长则移历史归档到 `archive/findings-history.md` |

### 首次使用初始化

**步骤 1：创建目录结构**

如果 `.daily_reflection/` 目录不存在，使用 PowerShell 创建：
```powershell
New-Item -ItemType Directory -Force -Path .daily_reflection
New-Item -ItemType Directory -Force -Path .daily_reflection/inbox
New-Item -ItemType Directory -Force -Path .daily_reflection/archive
New-Item -ItemType File -Force -Path .daily_reflection/daily-status.md
New-Item -ItemType File -Force -Path .daily_reflection/context-sync.json
New-Item -ItemType File -Force -Path .daily_reflection/decisions.md
New-Item -ItemType File -Force -Path .daily_reflection/archive/findings-history.md
New-Item -ItemType File -Force -Path .daily_reflection/archive/tasks-history.md
```

各文件初始内容见上文格式示例。

**步骤 2：注入项目文档（可选）**

检查项目根目录是否存在 `CLAUDE.md` 或 `AGENT.md`：
```powershell
Test-Path CLAUDE.md, AGENT.md
```

若存在，搜索是否已包含 `.daily_reflection` 或 `daily-reflection` 关键词。若**没有**，在文件末尾追加：

```markdown
## 上下文管理

本项目使用 **daily-reflection** skill 进行跨会话状态同步，数据存放在 `.daily_reflection/`：

- `context-sync.json` — 核心状态（进度、待办、活跃陷阱、最近文件）
- `decisions.md` — 决策记录（活跃区 + 归档区）
- `daily-status.md` — 每日流程打卡（早省/晚省 checklist）
- `archive/` — 归档历史
- `inbox/` — 临时输入池

触发词："早省"、"中省"、"晚省"、"状态同步"、"决策记录"。
```

若项目没有 CLAUDE.md/AGENT.md，则跳过此步骤。

---

## 主流程

### 加载时自动行为（伪 hook）

**本 skill 加载时自动执行：**

1. **状态文件检查**：检查 `.daily_reflection/context-sync.json` 是否存在
2. **读取跨会话状态**：若存在，读取 phase / progress / pending_tasks / active_findings / recent_changes / next_focus
3. **扫描 inbox**：列出 `.daily_reflection/inbox/` 中的文件，超过 7 天未处理的提醒清理
4. **重要任务提醒**：
   - 有 `priority: high` 待办 → 主动提示并询问是否继续
   - 只有 medium/low → 静默，等待用户触发"早省"
5. **进度提示**：输出 `📊 当前阶段：{phase} | 进度：{progress}`

**inbox 处理原则**：临时存放，处理完后删除源文件（关键信息已提取到 context-sync.json / decisions.md）。超过 7 天未处理视为 stale。

---

### 早省：今日计划

**触发**：用户说"做计划"、"早省"、"今日计划"，或当前时间在 05:00-09:00 且未做过早省。

**流程**：
1. **Git 状态检查**（联动 daily-git-check）：`git status`、`git fetch --all`、`git log HEAD..origin/<branch> --oneline`
2. **检查 context-sync.json**：不存在则询问是否立即初始化
3. **读取并分析**：phase、next_focus、pending_tasks、active_findings、recent_changes
4. **生成今日计划**：
   ```
   📝 今日计划 - <日期>
   目标：<next_focus>
   当前阶段：<phase>
   今日任务：<pending tasks>
   最近活跃文件：<recent_changes>
   已知陷阱：<active_findings>
   ```
5. **扫描并处理 inbox**（必须）：读取 → 识别类型 → 记录到 context-sync.json → 删除源文件
6. **更新 context-sync.json**：更新 `last_session`
7. **更新 daily-status.md**：在早省 checklist 打勾

---

### 中省：实时记录

**触发**：用户说"记录一下"、"写日志"，或每完成 2 次工具调用后主动询问。

**流程**：
1. 获取时间戳
2. 主动总结操作摘要
3. （可选）处理 inbox
4. **更新 context-sync.json 的 `recent_changes`**：追加本次涉及的关键文件（去重，保留最近 5 个）

---

### 晚省：状态同步 + 归档

**触发**：用户说"晚省"、"今日结束"，或当前时间在 18:00-23:00 且未做过晚省。

> ⚠️ 若当天未做过早省，先提示早省，再问晚省。

**流程**：
1. 获取时间戳
2. **扫描并处理 inbox**（必须）
3. **获取今日 git commits**：`git log --since="<今天 00:00>" --oneline --no-walk`
4. **检查归档**：`active_findings` > 8 条？是则归档 3 条到 `archive/findings-history.md`
5. **更新 daily-status.md**：在晚省 checklist 打勾
6. **更新 context-sync.json**：更新 `last_session`、`phase`、`progress`、`pending_tasks`（移除已完成）、`active_findings`、`recent_changes`、`next_focus`
7. **询问是否记录决策**：有 → 追加到 `decisions.md` 活跃区，并检查活跃区是否 > 8 条

---

### 重大变更自动触发（不等晚省）

**定义**：以下情况**立即触发决策记录**，不等待用户说"决策记录"或晚省询问：

| 变更类型 | 检测方式 |
|---------|---------|
| 删除目录/模块 | diff 中出现 `D src/...` 且涉及 3+ 文件 |
| 新增核心依赖 | `Cargo.toml`/`pom.xml`/`package.json` 的 dependencies 变化 |
| 架构重组 | 修改 ARCHITECTURE.md 或目录结构大幅调整 |
| 核心流程重构 | 入口文件（main.rs、lib.rs、App.tsx）改动超过 20 行 |

**触发流程**：
1. commit 完成后检查 diff 类型
2. 匹配重大变更定义 → 立即追加 `decisions.md`
3. 告知用户："📋 已自动记录决策：[变更标题]"

**Why**: 用户可能不会主动说"决策记录"，等到晚省才问可能已遗忘。重大变更需要即时捕获。

---

### 决策记录

**触发词**：`决策记录`、`记录决策`、`ADR`

**流程**：
1. 收集信息：标题、背景、约束、原因
2. **追加到 decisions.md 活跃区**（`---` 之上）：
   ```markdown
   ## [活跃] <标题>
   - **日期**: <日期>
   - **约束**: <对代码的约束>
   - **原因**: <选择原因>
   - **状态**: 已采纳 / 待实现 / 稳定
   ```
3. **检查活跃区容量**：> 8 条则归档最老的 3 条到 `archive/decisions-archive.md`

---

### Inbox 处理流程

**定位**：临时输入池，不放长期文件。

**读取时机**：
| 场景 | 是否必须 |
|------|---------|
| 早省 | 必须 |
| 晚省 | 必须 |
| 中省 | 可选 |
| 其他 | 用户说"处理 inbox"时触发 |

**处理步骤**：
1. **读取内容**：文本直接读，截图描述内容，README 提取关键信息
2. **识别类型**：bug / feature / question / reference / idea
3. **提取关键信息**：需求类（一句话+预期行为）、参考资料（摘要+链接）、截图（描述+关联问题）
4. **记录到对应位置**：
   - 需求/bug → `context-sync.json` 的 `pending_tasks`
   - 决策 → `decisions.md` 活跃区
   - 发现/陷阱 → `context-sync.json` 的 `active_findings`（超量触发归档）
   - 参考资料 → 提取摘要后删除
5. **删除源文件**：处理完成后立即删除，inbox 只存"待处理"

**时效性**：超过 7 天未处理视为 stale，提醒用户清理。

---

### 错误捕捉机制

**触发来源**：
1. 用户主动说：`报错`、`出错`、`跑不起来`、`Error`、`Exception`、`失败了`
2. Agent 执行命令后：`$LASTEXITCODE -ne 0` 或输出含 `Error`/`Exception`/`Traceback`/`FAILED`
3. 工具调用返回异常

**记录流程**：
1. 收集信息：错误文件、完整信息、已尝试方法
2. **判断错误类型**：
   - **临时错误**（构建失败、依赖缺失、单次 typo 等）→ **不入 `active_findings`**，口头记录即可，解决后自然消失
   - **反复出现的陷阱**（框架限制、路径问题、已知 bug 模式等）→ 询问用户确认后，追加到 `active_findings`
3. **检查归档**：若 `active_findings` > 8 条，归档最老的 3 条
4. 触发鼓励话术

**三次失败升级规则**：
- 第 1 次失败 → 诊断根因，换方向重试
- 第 2 次失败 → 换工具/换方法，绝不重复同样操作
- 第 3 次失败 → 主动向用户说明情况，寻求指引

---

## 辅助机制

### 时间戳获取（统一入口）

**优先使用** `get-current-time` skill；若不可用，降级为：
```powershell
Get-Date -Format "yyyy-MM-dd HH:mm"
```

此规则适用于整个 skill 所有需要时间戳的场景。

### 主动时间判断

**当用户打开项目时，主动判断并建议：**

| 当前时间 | 判断依据 | 建议 |
|----------|---------|------|
| 05:00 - 09:00 | daily-status.md 早省未打勾 | 主动触发**早省** |
| 09:00 - 18:00 | - | 正常对话，记录中省 |
| 18:00 - 23:59 | daily-status.md 晚省未打勾 | 主动触发**晚省** |
| 23:00 - 05:00 | - | 提醒休息，不强制记录 |

**早省话术**：
> 🌅 早上好！看起来你是今天第一次打开这个项目。
> 要不要先做个"早省"——看看今日计划？（说"好"或"做计划"即可）

**晚省话术**：
> 🌙 傍晚了，今天工作得怎么样？
> 要不要做个"晚省"记录一下今天的进展？（说"晚省"即可）

### 自检触发规则

| 触发条件 | 提醒内容 |
|---------|---------|
| 连续 Write 工具调用 ≥ 3次 | "⚠️ 本次操作涉及多文件，建议完成后对比验证" |
| 文件转换类任务（SH→PS1/BAT等） | "⚠️ 转换类任务，建议逐文件对比源与结果" |
| 用户说"完成了"、"做好了" | "✅ 任务完成，是否更新 context-sync.json 并检查归档？" |

### commit 提醒机制

**问题**：完成任务时容易惯性往前，忘记提交当前修改。

**触发时机**：
1. 用户明确说"完成了"、"task完成"、"这个功能做完了"
2. 帮用户完成任务后
3. 修改 context-sync.json 后、切换到不同任务时
4. **主动检测**：每完成 3-5 次工具调用后检查 `git status`，有未提交则询问

**检测流程**：
```
用户：完成了这个功能
↓
Agent 检测到"完成"关键词
↓
检查 git status 是否有未提交修改
↓
有 → 询问是否 commit
无 → 跳过
```

**话术**：
> 📦 **commit 提醒**：你刚完成了一个任务。
> 当前有未提交的修改，是否需要 commit？
> - ✅ 是，创建 commit
> - ⏭️ 跳过，继续下一个任务

**commit 操作**：
```bash
git add -A
git commit -m "<任务描述>"
```
遵循项目的 commit message 规范（如 conventional commits），不强制 commit。

### 响应话术

**早晨/做计划**：
> 🌅 早安！先帮你做个 git 状态检查，然后看看今日计划...
>
> 📊 Git 状态：
> | 项目 | 状态 |
> |------|------|
> | 当前分支 | xxx |
> | 本地提交 | x 个未推送 |
> | 云端更新 | 有/无 |
>
> 📋 当前阶段：{phase}
> 🎯 目标：{next_focus}
>
> 今日建议：从 <file-X> 开始，完成后更新 context-sync.json
>
> 💪 今天也是积累的一天，加油！

**中途记录后**：
> ✅ 已更新 context-sync.json！
> 每一次提交、每一行代码，都是你项目成长的证明。继续！

**任务完成 / 阶段结束**：
> 🎉 这个阶段完成了！
> 回头看看 context-sync.json，你已经走了多远——这份记录就是你最好的证明。

**遇到错误时**：
> 🔧 Bug 不是敌人，是还没被解开的谜题。
> 已帮你记录到 active_findings，下次就不会在同一个坑里绊倒了。

**傍晚/晚省**：
> 🌙 一天结束了，来"三省"最后一步：
> - 今天完成了什么？
> - 涉及哪些代码文件？
> - 需要更新 context-sync.json 状态吗？
> - 有决策需要记录吗？
>
> 不管今天顺不顺，能坐下来复盘的人，就已经比大多数人走得更远了。
