# 多源竞赛证据集说明

## 用途

本目录用于证明新岗位发现、既有岗位能力变化、多源交叉验证、来源追溯、去重和防幻觉边界。所有候选事实均来自项目内 20,014 条治理招聘记录。

## 关键结果

- 4 个真实招聘来源，来源 URL 覆盖率 100%。
- 13 个跨来源新岗位候选。
- 17 个岗位、73 个技能变化项。
- 跨来源规则相对单来源规则减少 61.76% 候选噪声。
- 新岗位候选是市场观察信号，不是官方新职业认定。

## 文件

- `governance_metrics.json`：核心统计和边界。
- `competition_evidence.json`：完整结构化证据。
- `new_role_candidates.csv`：新岗位候选汇总。
- `new_role_evidence.csv`：候选与招聘来源证据。
- `skill_change_candidates_input.csv`：既有岗位技能变化候选。
- `skill_change_evidence.csv`：技能变化来源证据。
- `submission_examples.json`：可用于演示的新岗位和既有岗位案例。
- `governed_posting_index.csv`：治理后的招聘索引。
- `candidate_postings_subset.csv`、`candidate_skill_relations_subset.csv`：候选相关子集。

## 复现

```powershell
Set-Location 'D:\codex_workspace\揭榜挂帅\例示\分享交付\职能洞察-本地部署包-20260814\backend'
$env:PYTHONPATH = (Get-Location).Path
.\.venv\Scripts\python.exe .\scripts\build_competition_evidence.py
```

输入来自项目的治理数据目录。脚本不会改写 Neo4j 原始招聘节点，也不会自动发布候选。

## 验收

```powershell
.\.venv\Scripts\python.exe -m pytest -q tests\test_competition_evidence.py
```

验收重点：候选必须跨来源、有招聘证据、有 URL；能力变化必须满足样本门槛；展示案例必须能回溯到原始记录。
