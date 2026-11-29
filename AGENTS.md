# AGENTS.md — hirepilot 仓库边界（对任何在此仓库工作的 AI agent 强制生效）

## 0. 使命与非目标

Human-in-the-loop 招聘运营自动化：筛简历/打分/个性化话术 → 人工审核后触达 → FAQ 应答，敏感话题转人工。
非目标：不做无人审触达；不做真实招聘平台 RPA（演示仅自建 Mock 站）；不入库真实简历数据。

## 1. 硬约束（不可协商）

1. **触达必须过人审**：worker 只触达已批准候选人；--auto-approve 仅演示（模拟 HR 秒批），生产路径禁用。
2. **平台合规**：所有演示针对 mock-site/；生产化必须官方 API 或获授权 RPA，遵守平台协议。
3. 简历数据为虚构人物；真实简历不得入库/入评测。
4. 敏感话题转人工，不得自动应答。
5. LLM 失败逐次降级 MockLLM，流程不中断；对外指标必须标注 provider。
6. 评测红线：硬条件误放行 = 0；禁止调阈值让 CI 变绿。

## 2. 风险分层（人参与边界）

| 层 | 变更类型 | 门禁 | 人 |
|---|---|---|---|
| L0 | 文档、话术资产、新增用例 | 评测回归全绿 | 自动合并 |
| L1 | pipeline/状态机/评估逻辑 | 全绿 + 红线=0 | 异步审证据 |
| L2 | 审核门/触达边界/合规声明、**本文件** | — | 必须人审 |

## 2.5 Ask-first（先问人，再动手）

以下变更无论层级，必须先问人并获同意再动手：新增依赖；DB schema/迁移；CI/发布配置；
评测基线/红线阈值；新增外部写操作（触达/发消息）；放宽硬约束或修改本文件。
L2 变更还必须先填 `docs/specs/TEMPLATE.md`（一页纸规格，人写意图与验收，批准后才动代码）。

## 3. 变更流程（每次迭代必须走）

1. 读本文件 → 被改模块边界。2. 检索 docs/ 设计文档与 worker/eval/ 既有用例。
3. 提案 = 代码 + 评测用例同一提交；人工纠正必须回流候选用例。4. 跑门禁（§6）。5. 按 §2 路由。
6. 回写：新决策 → docs/；新坑 → §5；失败 → 评测用例。

## 4. 沉淀地图

- `docs/产品设计方案.md` / `docs/技术实现方案.md`：设计与合规边界。
- `worker/eval/`：可执行边界（shortlist 准确率 / 硬条件误放行红线=0 / 分数 MAE）。
- `scripts/ui_test.py`：UI 自动化验收；`worker/out/run-*.json` 本地运行报告（不入库）。
- `docs/specs/`：一页纸需求规格（L2 强制）。`docs/badcases/`：人工纠正回流入口。

## 5. 坑（已知误导点）

- --fresh 只清 worker 本地断点；--reset 才清后台（开发端点 /api/dev/reset，生产应禁用）。
- 后台已处理候选人自动跳过（skipped_existing）；重复送审会 409，不要"修复"。
- 百炼 Token Plan/Coding Plan 密钥按官方条款仅限 AI 工具交互式使用，不能用于后端服务。
- 视觉 Agent（VLM）是降级路线，不是主路线；不要把它当默认评估器。

## 6. 验证命令

```powershell
python mock-site/app.py        # :9000
python worker/main.py --job 1 --auto-approve --standalone --fresh   # 离线演示，无 Java/无 Key
python worker/eval/run_eval.py # shortlist 准确率 / 硬条件误放行(红线=0) / 分数 MAE
```
