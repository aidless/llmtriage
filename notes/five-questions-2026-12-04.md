# llmtriage 五问审计（2026-12-04）

题面：`python3 scripts/five_questions.py prompt --project llmtriage`（全文见 `.agent-memory/prompts/five-questions.md`）。
审计时 HEAD：`338833f61397`；规模：包 `llmtriage/*.py` 1433 行，`tests/`+`eval/` 1002 行。
基线：`python3 -m pytest -q` → `57 passed in 2.34s`；`python3 eval/run_cases.py` → `20/20 cases passed` exit 0（README 的验收条就是这两条）。

## 第 1 节 性能：能不能快 100 倍

先把"热路径"钉住：本工具是 CLI，跑一次读一份日志/metrics/CSV，没有常驻循环。唯一可能大的输入是 vLLM 全量日志（百 MB 级）。实测量（临时脚本，本机 CPython）：

| 入口 | 输入 | 实测 |
|---|---|---|
| `llmtriage.logs.analyse` | 100,000 行 INFO | 0.26 s → **382,463 行/s** |
| `llmtriage.metrics.parse_metrics` | 100,000 条样本 | 0.54 s → **184,644 行/s** |

瓶颈定位：`logs.py:29` 的 `has_fake_lead = any(re.search(p, line) for line in lines for p in FAKE_LEAD_PATTERNS)` 是"每行 × 3 条正则"的 Python 级循环，之后 :36-47 再对每行跑一次 `EXC_LINE_RE`。用整段文本一次 `finditer`（MULTILINE、锚定 `^`）做原型：同样 100k 行 **0.073 s**，即 **3.8 倍**（0.275→0.073）。

裁决：**不采纳 100 倍目标**。100 倍 = 26M 行/s，纯 Python 正则逐行匹配做不到（3.8 倍已是把循环搬进 C 正则引擎的上限附近）；且真实瓶颈在**读文件 I/O**（百 MB 日志从磁盘读进来就要 ~0.1–1 s），解析不是主成本。**采纳 3.8 倍原型**作为可选优化（改 `analyse` 为单次 finditer + 提前返回），收益 = 大日志从 3 s 降到 0.8 s，风险=正则语义要对齐（负向对照 3 条测试已覆盖）。本次未改，登记为待办 1。

## 第 2 节 删掉一半代码保留功能

行数账：包 1433 行 / 测试 1002 行。用 AST 找顶层公开符号（函数/类，不含 `_` 前缀）共 **27 个，全部被外部引用 0 个孤儿**（脚本 `/tmp/lldead.py`：对名字在包+tests+eval 全文做整词统计，命中 ≤1 即孤儿）。也就是说**没有可删的死代码**；模块职责单一（gpu/metrics/slo/budget/logs 各 80–200 行），合成一个大文件只会降低可读性。

找得到的真重复只有一处：**"不算问题"的裁决集合被写了三份**——`cli.py:20`（改动前）、`report.py:8`（改动前）、`postmortem.py:35`（改动前）各自 `{"OK","READY","GO","MEASURED","NO_ERROR_FOUND"}`。已合并为单一来源 `finding.py:6 OK_VERDICTS`，三处改为 import（净省 2 行，真正收益是"新增裁决时不会再漏改一处"）。

裁决：**不采纳删一半**（实测 0 死代码，删一半只能靠删功能/删测试，违反题面通用约束第 2 条）。**采纳**裁决集合去重（已落）。

## 第 3 节 找出所有边界与漏洞

枚举方法：① 每个解析器喂"格式对但值非法"的输入（nan/inf/空列/列名漂移）；② 每条裁决路径构造最小日志；③ 读三个"集合/阈值"常量的消费点。结果（按严重度）：

**真缺陷 1（已修）：只有子进程 stderr、没有父进程假线索的日志被判 `NO_ERROR_FOUND`。**
- 复现（修前）：`analyse("(EngineCore_DP0 pid=48213) ImportError: libflash_attn_2_cuda.so: cannot open shared object file\n")` → `verdict=NO_ERROR_FOUND`，evidence="日志中未匹配到已知错误模式"。
- 成因：`logs.py` 里 `child_exc` 只在 `has_fake_lead and child_exc` 分支被用；没有假线索时直接落到最后的"未发现错误"。而"只拿到 worker 日志 / 按 pid 过滤后的日志"正是最常见的现场形态，工具在自己最核心的场景上给出假阴性。
- 修法：`logs.py:61-70` 新增分支——有子进程异常就报 `SUBPROCESS_ERROR`（severity 3，`finding.py:14`），`explain.py:48` 同步把该裁决纳入 H-DEP-BROKEN 的证据集合（否则结论对了但"下一句检查"丢失）。
- 验证：新测试 `tests/test_triage.py::test_child_only_log_is_reported_not_no_error_found`、`tests/test_metrics_slo_explain.py::test_explain_uses_child_only_log_as_evidence`；全套件 57→60 passed，eval 20/20 不变。

**真缺陷 2（已修）：SLO 样本里的 `nan`/`inf` 行会污染 goodput 与分位数。**
- 复现（修前）：`parse_samples_csv("ttft_s,tpot_s\n0.5,0.05\nnan,0.06\ninf,0.07\n0.6,0.05\n")` → 4 行全收；`evaluate_slo(ttft_slo=1.0, tpot_slo=0.1)` → `verdict=DEGRADED, goodput=0.5, ttft_p95=inf`，且 `state=OBSERVED`（读者会以为这是实测结论）。
- 成因：`float("nan")` 解析成功；nan 的所有比较为 False，于是被计入"超 SLO"，排序也失去意义。
- 修法：`slo.py:42` 只收 `math.isfinite` 的两列；测试 `test_slo_drops_non_finite_rows`。
- 顺带修文档谎言：`slo.py:31` 原 docstring 写"丢了几行会在 detail 里报"，但 `evaluate_slo` 的 detail 从没有这个字段——已改为如实写"丢弃条数不计数"（要计数得改签名，登记待办 2）。

**未修（写入待办，均有复现路径）：**
1. `gpu.py:88` `i_use = _find_col(header, "gpu use") or _find_col(header, "use")`：`_find_col` 返回下标，下标 0 被 `or` 当假值会改写取列；且回退针 `"use"` 能匹配 `VRAM Total Used Memory (B)`，一旦命中就把字节数当利用率（`classify_sample` 见 ≥20 直接判 in_use）。改法：`is None` 显式判断 + 回退针加 `"gpu"`。
2. `metrics.py:72-84` `total()` 把**别名当同名列求和**：`KV_USAGE_NAMES` 五个别名若同时出现，总和 2.0 → `_ratio` 不变 → 误报 `KV_PRESSURE`；`num_preemptions_total` 的别名也会双计。改法：按"名字组内取第一个命中"而不是求和。
3. `slo.py:47-53` nearest-rank 用 `int(round(q/100*n + 0.5)) - 1`，n=20 时 p95 取到最大值（标准 nearest-rank 取第 19 个），系统性偏保守；只影响报告里的分位数字，不影响裁决。改法：`math.ceil(q/100*n)-1`。
4. `parse_metrics` 对值为 `+Inf` 的直方图桶静默丢行（复现：`h_bucket{le="+Inf"} +Inf` → 解析 0 条）；当前 SLI 不用直方图，记录不改。

## 第 4 节 无限时间：重新设计会改什么

**最贵的决定**：裁决用字符串 + 全局 `SEVERITY` 表（`finding.py:12-16`），未知裁决缺省 severity 1（= UNKNOWN 档）。好处是 JSON 直接可读；代价是**拼写错误的裁决会静默降级成"数据不足"**，且"哪些裁决算正常"要在 cli/report/postmortem 三处各维护一份（本次已实测到这份重复，见第 2 节）。重做的话：`Verdict` 用 `Enum`（`str` 混入保留 JSON 兼容），severity 挂枚举成员，`OK_VERDICTS` 由枚举派生，再加一条测试"代码里出现的每个裁决字面量都在枚举里"（AST 扫 `Finding(verdict=...)` 字面量）。迁移成本：约 30 分钟 + 改 3 处消费点；回滚点：单 commit `git revert`。收益：本次改一个新裁决要动 2 个文件（`finding.py`+`explain.py`），枚举后只动 1 个；拼写错误从"静默降级"变成导入即 `AttributeError`。

**次贵的决定**：`Finding` 把所有检查的专用字段拍平（`child_pid`/`tok_per_s`/`models`/`completion_tokens`…，`finding.py:22-31`）。加一项检查就要动共享 dataclass。重做：专用字段只进 `detail`，dataclass 只留 5 个通用字段；`postmortem`/`report` 已只读 `detail`（grep 确认），迁移面小。成本约 1 小时，回滚单 commit。

裁决：**不采纳现在就重做**（两个都是"能改但收益小于风险"，当前 60 测试 + eval 20/20 的稳定性更值钱）；**采纳**把 Enum 迁移登记为待办 3，`Finding` 扁平字段维持不动（改动面大且没有 bug 因此产生）。

## 第 5 节 顶级工程师再看一遍

| 判据 | 现状 | 差距 |
|---|---|---|
| 验收能复算 | `eval/run_cases.py` 20/20；`make eval` = 题库 + pytest | 达标 |
| 文档数字与实际一致 | README:15 原写 57 passed（本次加 3 条测试后改 60）；`slo.py:31` 的"丢行计数"是假的（已改） | 已修 |
| 每个裁决都带证据 | 所有 `Finding` 都填 evidence | 达标 |
| 负向对照 | "父进程真异常不误判成假线索""干净日志≠健康"各一条 | 达标 |
| 缺的测试类 | 只有子进程日志的场景**没有测试**——正是这一点让缺陷 1 活了 | 已补 |
| 静态检查 | 无 mypy/ruff 配置；`python3 -m compileall` 可加进 CI | 待办 4 |

结论：这个项目的工程底子比 life-planner 硬（20 条可执行验收题、裁决带证据、负向对照），短板集中在**日志分诊的分支覆盖**（只测了"假线索+子进程"一种组合）和**数值输入的非法值**（nan/inf）。两处都已在本次修掉并有回归测试。

## 待办

1. `logs.analyse` 改成整段 `finditer`：实测 3.8 倍（0.275s→0.073s/100k 行），语义用现有 3 条负向/正向测试兜住。
2. `parse_samples_csv` 返回丢弃条数（改签名或加 `parse_samples_csv_with_stats`），让 detail 能报"丢了几行"——现在是不报。
3. `Verdict` 字符串 → `Enum` + 单一 severity/OK 集合来源；配 AST 测试扫裁决字面量。
4. CI 加 `python3 -m compileall -q llmtriage eval tests`（纯语法门，零依赖）。
5. `gpu.py:88` 的 `or` 下标 0 缺陷 + `"use"` 回退针过宽。
6. `metrics.total()` 别名求和 → 组内取首个命中。
7. `slo.percentile` nearest-rank 公式改 `math.ceil(q/100*n)-1`（n=20 的 p95 目前取到最大值）。
