# 归档数据结构

## 文件路径

- `~/golden_idea/ideas.json` — 所有点子卡片
- `~/golden_idea/` 目录不存在时，首次写入自动创建

## ideas.json 结构

`ideas.json` 是一个 JSON 数组，每个元素是一条点子记录：

```json
[
  {
    "id": "idea_20260630_001",
    "version": "1.0",
    "name": "点子名称",
    "timestamp": "2026-06-30T11:00:00+08:00",
    "status": "活跃",
    "suggestion": "冲",
    "timeAttr": "当下可用",
    "nextReview": null,
    "checklist": {
      "targetUser": true,
      "painPoint": true,
      "solutionScope": false,
      "resources": false,
      "currentSolution": false
    },
    "score": {
      "pain": 7,
      "business": 5,
      "feasibility": 8,
      "moat": 6,
      "external": 4,
      "total": 64
    },
    "scheme": {
      "name": "AI 写文档工具",
      "desc": "用 AI 帮独立开发者自动生成代码文档",
      "targetUser": "独立开发者",
      "painPoint": "没人写文档，项目交接困难",
      "currentSolution": "不写或硬着头皮写",
      "solution": "自动从代码提交记录生成文档",
      "whyYou": "你懂 AI 编程，自己就是独立开发者",
      "resources": "AI 编程能力，Cursor"
    },
    "conclusion": {
      "suggestion": "冲",
      "highlight": "痛点真实，技术匹配度高",
      "risk": "付费意愿不确定",
      "summary": "痛点真实、技术匹配度高，但付费意愿和市场饱和度仍需验证。适合先做小范围测试。",
      "riskWarnings": [
        {"item": "付费意愿不确定", "level": "中", "suggestion": "先做 3 人付费意愿测试"}
      ],
      "timeWindow": "当下可用",
      "timeExpiry": "1年",
      "decayFactors": ["大厂入场", "技术迭代"],
      "nextStep": "找 3 个独立开发者聊聊付费意愿"
    }
  }
]
```

## 字段说明

### 顶层字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 唯一标识，格式 `idea_YYYYMMDD_XXX` |
| `version` | string | JSON 结构版本号，当前 `1.0` |
| `name` | string | 点子名称 |
| `timestamp` | string | 创建时间，ISO 8601 格式 |
| `status` | string | 点子状态（见下方状态说明） |
| `suggestion` | string | 综合判断：冲/改/弃/观察 |
| `timeAttr` | string | 时间属性：当下可用/未来可用/暂不可用 |
| `nextReview` | string\|null | 下次评估日期，格式 `YYYY-MM-DD`，无则 null |
| `checklist` | object | 澄清进度（见下方说明） |
| `score` | object | 五维评分 |
| `scheme` | object | 方案卡信息 |
| `conclusion` | object | 结论信息 |

### status 可选值

| 状态 | 含义 | 场景 |
|------|------|------|
| 活跃 | 正在进行中 | 正在澄清或刚打完分 |
| 观察中 | 暂时搁置，待回顾 | 用户选"放一放"，标记 nextReview |
| 已休眠 | 存档待续 | 用户选"存着"或信息不足兜底 |
| 已放弃 | 不再追踪 | 用户选"放弃" |

### checklist 字段说明

用于恢复未完成的澄清对话：

| 字段 | 说明 |
|------|------|
| `targetUser` | 目标用户是否已明确 |
| `painPoint` | 痛点/价值是否已明确 |
| `solutionScope` | 解法边界是否已明确 |
| `resources` | 资源认知是否已明确 |
| `currentSolution` | 用户现状是否已明确 |

- 已评分的点子，5 项全部为 `true`
- 未完成澄清的点子，记录已填满项，便于恢复时接续

### score 字段

| 字段 | 说明 |
|------|------|
| `pain` | 痛点强度得分（0-10） |
| `business` | 商业健康得分（0-10） |
| `feasibility` | 执行可行性得分（0-10） |
| `moat` | 差异化/壁垒得分（0-10） |
| `external` | 外部价值得分（0-10） |
| `total` | 综合得分（0-100，按类型加权后） |

### conclusion 字段

| 字段 | 说明 |
|------|------|
| `suggestion` | 综合判断：冲/改/弃/观察 |
| `highlight` | 最大亮点（一句话） |
| `risk` | 最大雷点（一句话） |
| `summary` | 可行性分析摘要（3-5 句话） |
| `riskWarnings` | 风险预警数组，每项含 `item`/`level`/`suggestion` |
| `timeWindow` | 时间窗口：当下可用/未来可用/暂不可用 |
| `timeExpiry` | 窗口期长度：3个月/1年/3年/长期 |
| `decayFactors` | 衰减因素数组 |
| `nextStep` | 下一步动作建议 |

### risk 与 riskWarnings 关系

- `risk`：从 `riskWarnings` 中选**等级最高**的那条，简化为一句话
- `riskWarnings`：完整结构化列表，含等级和建议
- 两者不重复打分，`risk` 是 `riskWarnings` 的浓缩版，输出时一致性自检

## 写入规则

1. **首次写入**：如果 `~/golden_idea/` 目录不存在，自动创建；如果 `ideas.json` 不存在，创建并写入 `[]` 后追加新记录
2. **追加写入**：读取现有 JSON 数组 → 追加新记录 → 全量写回
3. **更新记录**：读取现有数组 → 找到对应 `id` 的记录 → 覆盖 → 全量写回
4. **脱敏处理**：归档前对敏感信息进行脱敏（见 SKILL.md 脱敏规则）
