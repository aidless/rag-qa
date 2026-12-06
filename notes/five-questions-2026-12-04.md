# 五问：rag-qa（2026-12-04）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体，本文件不复述题面）。
本轮 **只审不改**：不修改 `rag-qa/` 内任何源码/数据/配置，不 commit，不 push（`git -C rag-qa status --porcelain` 全程无输出）。
底物：`git -C rag-qa rev-parse HEAD` → `867d69aced528bc2e3c7c13e41661b0a95c9d76b`（sha12 `867d69aced52`）；`git log -1 --oneline` → `867d69a chore(lint,hygiene): 清理未用导入/无占位 f-string（ruff F401/F541）+ 修 F821/F811 真缺陷；补 .gitattributes/.editorconfig/dependabot`。
上一轮机器层基线：`.agent-memory/five-questions/rag-qa.md`（级别 `auto`，本节升级为 `full`）。

**覆盖口径（非采样）**：本仓只有 11 个 `.py` 文件 / `703 total` 行（`find . -name '*.py' -not -path './.git/*' -not -path '*/__pycache__/*' | xargs wc -l | tail -1`），11/11 全部逐文件读过（`ragqa/{__init__,chunk,ingest,embed,retrieve,generate}.py`、`run_eval.py`、`run_qa.py`、`eval/run_cases.py`、`scripts/build_corpus_from_evidence.py`、`tests/test_rag.py`），因此不需要采样，五条结论按全仓口径。语料 2 篇 official + 2 篇 sample、评测集 16 题（`evalset/qa.jsonl` 16 行）、题库 20 条（`eval/cases.jsonl` 20 行）。

<!-- 来源: find . -name '*.py' ... | xargs wc -l; wc -l evalset/qa.jsonl eval/cases.jsonl -->

---

## verifier（本轮实跑，命令原文 + 关键输出原文）

- `python3 scripts/resource-guard.py --check`（工作区根）→ 输出为空，`GUARD_EXIT=0`；`python3 scripts/resource-guard.py --once --json` → `"level": "ok"`、`"cpu_temp": 74.75`、`"mem_avail_gb": 4.39`、`"mem_avail_pct": 29.33`、`"gpu_mem_free_pct": 99.76`、`"fan_rpms": [3000, 3703]`、`"reasons": []`。**如实记录：上一轮在 `rag-qa/` 子目录直接跑同一脚本得到 `GUARD_EXIT=2`（脚本按 cwd 找 `scripts/` 依赖而失败），不是资源红线触发；以工作区根的 `GUARD_EXIT=0` 为准。** 即便判 ok，重活仍全部 `nice -n 10`、单命令 `timeout ≤120s`。
- `cd rag-qa && nice -n 10 /usr/bin/time -f 'WALL=%e ...' timeout 120 python3 -m pytest tests/ -q` → `6 passed in 0.18s`，`WALL=3.53 s USER=3.44 SYS=0.55 MAXRSS=214660 KB`。
- `cd rag-qa && nice -n 10 /usr/bin/time -f 'WALL=%e ...' timeout 120 python3 run_eval.py --offline` → 表体 `| fixed | hash-trigram | 9/12 | 2/12 | 4/4 | 12 | 4 |`、`| structure | hash-trigram | 10/12 | 3/12 | 4/4 | 12 | 4 |`，`WALL=0.37 USER=1.00 SYS=0.04 MAXRSS=35496 KB`；连跑三次 `wall=0.55 / 0.57 / 0.48`、`rss=35500 / 35156 / 35680`（`/usr/bin/time` 输出）。
- `cd rag-qa && nice -n 10 timeout 120 python3 eval/run_cases.py` → `20/20 cases passed`，`CASES_EXIT=0`；`--selftest` → `19/20 cases passed` + `失败归因（按 axis）：chunk/fixed: 1 条 —— RQ-01`，`SELFTEST_EXIT=0`（**门能变红**，非装饰）。
- 启动成本分解（各 `nice -n 10 /usr/bin/time -f 'wall=%e maxrss=%MKB' python3 -c ...`，取单次）：`pass` → `wall=0.06 maxrss=12180KB`；`import numpy` → `wall=0.16 maxrss=27356KB`；`import numpy, rank_bm25` → `wall=0.25 maxrss=27172KB`；`import ragqa` → `wall=0.29 maxrss=31180KB`。
- `cd rag-qa && nice -n 10 timeout 120 python3 -m cProfile -s cumulative run_eval.py --offline` → `586914 function calls (584769 primitive calls) in 2.789 seconds`，热点 `embed.py:14(hash_embed)` `34` 次调用 `cumtime 1.840`（`tottime 0.957`），`retrieve.py:27(__init__)` `cumtime 1.881`（`cProfile` 输出；profile 自身有开销，只用于定位，不当加速比）。
- 微基准（`nice -n 10 timeout 120 python3 /tmp/fq14b_bench.py`，非项目文件，只读项目 API）：`CHUNKS= 50 CHARSUM= 45262 MAXCHARS= 24662`；`hash_embed_structure best5=79.2 ms`；跨文档缓存 md5 版 `cached_md5 best5=41.6 ms uniq_trigrams=6007 speedup=1.90x`；`search(20x)=6.5 ms -> per-call=0.33 ms`。
- 死符号扫描（`nice -n 10 timeout 60 python3 /tmp/fq14b_dead.py`，AST，非项目文件）→ `FILES= 11 DEFS= 34 ZERO_NAME_USE= 7 TOTAL_LINES= 703`；7 个零引用全是 `__init__`（`ragqa/retrieve.py:27`）与 6 个 `tests/test_rag.py` 测试函数（`:10/:18/:26/:31/:37/:48`，pytest 按收集器发现、不靠名字引用）。
- 环境：`python3 -V` → `Python 3.12.3`；`python3 -m pytest --version` → `pytest 7.4.4`；`ls .github/workflows` → `ci.yml packaging.yml pr-checks.yml publish.yml sast.yml`。
- 边界探针脚本 `/tmp/fq14b_probe.py`（只往 `/tmp` 写假 EVID 与假语料，**未触碰仓库内任何文件**），下面的复现输出全部出自它。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: 题面 .agent-memory/prompts/five-questions.md 第1条；基线 /usr/bin/time 与 cProfile 输出 -->

**裁决：不采纳（实测提升 0 倍；100 倍目标在物理上不可达，剩余瓶颈是解释器启动）。** 证据：未改任何代码，`git -C rag-qa status --porcelain` 无输出。

- 基线（整条离线管线，用户真正会跑的那条）：`python3 run_eval.py --offline` → `WALL=0.37`，三次重复 `wall=0.55 / 0.57 / 0.48`，`MAXRSS=35496 KB`（`/usr/bin/time` 输出）。取 0.37–0.62 s 为基线区间。
- 100 倍即 3.7–6.2 ms。而**空进程**已经不达标：`python3 -c pass` → `wall=0.06`（60 ms）；`import ragqa` → `wall=0.29`（290 ms）。也就是说整条管线的 0.37 s 里，约 `0.29 / 0.37 ≈ 78%` 是 import（`numpy` 0.16 s + `rank_bm25` 再 0.09 s + 项目模块），**可优化部分只剩 ~80 ms**，其理论上限是 `0.37 / 0.29 ≈ 1.27 倍`。所以 100 倍不是「难」，是量纲不匹配。
- 瓶颈依据（profile，不是猜测）：`cProfile` 里 `hash_embed` 占 `cumtime 1.840 / 2.789 ≈ 66%`，34 次调用 = 2 次建索引（fixed/structure）+ 32 次逐题查询（`run_eval.py:40` 每题调 `r.search`，`ragqa/retrieve.py:35` 每次查询又重新 `embed([query])`）。`ragqa/embed.py:14-24` 对每个字符三元组各算一次 `md5`，**没有跨文档/跨查询缓存**：50 个 chunk 共 `45262` 字符，产生约 `135786` 个三元组实例，去重后只有 `6007` 个（微基准 `uniq_trigrams=6007`）。
- 真实可达收益（**已测量**）：给 `hash_embed` 加三元组→哈希的跨文档缓存，`best5` 从 `79.2 ms` → `41.6 ms`，`speedup=1.90x`（微基准输出）。这是本函数的天花板级收益，因为它把 md5 次数从 135786 降到 6007 量级，剩余成本是 `numpy` 的逐 gram 累加与归一化。折算到整条管线：80 ms 里的 embed 部分省约 37 ms，整条 `0.37 s → ~0.33 s`，约 **1.1 倍**。
- 检索侧不是瓶颈：`search` 单次 `0.33 ms`（微基准 `per-call=0.33 ms`），16 题 × 2 策略 = 32 次共约 10.6 ms，占整条管线不到 3%。改 RRF 的排序实现买不到倍数。
- 结论：**实测提升 0 倍**（本轮只审不改，没有落地任何优化）；可核实的技术上限是 **1.1 倍（整条管线）/ 1.90 倍（`hash_embed` 单函数）**，剩余瓶颈 `python` 解释器与 `numpy`/`rank_bm25` 的 import 固定成本（`wall=0.06 / 0.16 / 0.29` 三档实测）。要让「100 倍」有意义，参照系必须换成「批量 1000 题」而非「跑一次 16 题」，本仓当前没有那个 bench 目标，故不编造该口径下的数字。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: 题面 第2条；wc -l 与 AST 死符号扫描输出 -->

**裁决：不采纳（可证安全删除量约 20 行，占 703 行的 2.8%，离一半差 17 倍）。** 证据：`703 total`（`find ... | xargs wc -l`），`ZERO_NAME_USE=7` 但全是 `__init__` 与测试函数，`git status` 无输出。

- 前后行数（本轮没删，前=后）：`find . -name '*.py' -not -path './.git/*' -not -path '*/__pycache__/*' | xargs wc -l` → `703 total`，11 个文件分布 `run_eval.py 97 / eval/run_cases.py 160 / ragqa/chunk.py 81 / scripts/build_corpus_from_evidence.py 81 / ragqa/retrieve.py 66 / tests/test_rag.py 59 / run_qa.py 49 / ragqa/embed.py 45 / ragqa/generate.py 35 / ragqa/ingest.py 25 / ragqa/__init__.py 5`。非测试代码 = `703 - 59 = 644` 行；一半 = 352 行。
- 功能保全判据：`nice -n 10 timeout 120 python3 -m pytest tests/ -q` → `6 passed in 0.18s`；`nice -n 10 timeout 120 python3 eval/run_cases.py` → `20/20 cases passed`（两条命令输出）。没有删测试、没有改断言。
- 死代码类：AST 扫描 `DEFS= 34 ZERO_NAME_USE= 7`，逐个核实后**真实可删为 0 个定义**：`__init__ ragqa/retrieve.py:27` 是 dunder（Python 自动调用，名字引用计数天然为 1），其余 6 个是 `tests/test_rag.py:10,18,26,31,37,48` 的 pytest 用例（collector 按 `test_` 前缀发现）。判定依据：`python3 /tmp/fq14b_dead.py` 输出 + `tests/test_rag.py` 全文。
- 重复代码类（唯一有真实重复的地方）：`run_eval.py` 与 `run_qa.py` 的 `SequenceMatcher` 行级 `ratio= 0.4384`，其中 `equal` 块最大一段是 `run_eval.py:9-29` ↔ `run_qa.py` 对应段共 **21 行**（`import argparse/json/os/sys`、`ROOT`、`sys.path.insert`、`load_env` 的完全拷贝）。把 `load_env` 抽到 `ragqa/` 里约可省 18 行（`21 行 - 3 行 import`），这是本仓**唯一可证安全**的删除量。
- 过度抽象类：`ragqa/__init__.py:1-5` 5 行重导出，被 `run_eval.py:18`、`run_qa.py:16` 直接 `from ragqa import ...` 依赖，删了要改调用方，净收益为负——不删。
- 冗余依赖类：`requirements.txt` 5 项，`numpy`/`rank_bm25`/`pypdf`/`openai`/`pyyaml`/`pytest` 各有实际 import 点（`ragqa/embed.py:17`、`ragqa/retrieve.py:5`、`ragqa/ingest.py:13`、`ragqa/generate.py:17`、`pytest` 为 runner）。**未使用依赖 0 个**，判据：`grep -n "import yaml" -r ragqa run_eval.py run_qa.py eval scripts` 无命中 → `pyyaml` 是候选冗余，但 `ci.yml` 走 `pip install -r requirements.txt` 且本机未安装 yaml 也能全绿，删它属「顺手改邻近」，本轮只记入待办。
- 结论：凑「一半」只能靠删功能（6 个测试、拒答闸、签名/回滚副本），题面通用约束第 2 条明确作废。可证安全上限 ≈ `18 行 / 703 行 = 2.6%`。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: 题面 第3条；六类枚举 + /tmp/fq14b_probe.py 复现输出 -->

**裁决：采纳（六类逐类扫，发现 6 条真漏洞 + 3 条已查无命中；本轮不修，全部进待办）。** 方法：按输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限 六类逐类枚举，「所有」不可证，故只报**可复现**项与已查判据。

### 3.1 `chunk_fixed` 在 `overlap >= size` 时死循环（输入域 / 时序）— 真漏洞
`ragqa/chunk.py:73-80` 的推进式是 `start += size - overlap`；当 `overlap == size` 时增量为 0。
```python
start += size - overlap   # ragqa/chunk.py:79
```
复现：`cd rag-qa && nice -n 10 timeout 5 python3 -c "from ragqa.chunk import chunk_fixed; chunk_fixed('x'*300, size=40, overlap=40)"` → 无输出，`EXIT=124`（timeout 杀），即**不终止**。等价的 `signal.alarm(3)` 版本更早得到 `exit 142`。
可达性：`STRATEGIES = {"fixed": chunk_fixed, ...}`（`ragqa/chunk.py:81`）只暴露默认参数 `size=200, overlap=40`，CLI 无法传入 `overlap>=size`，因此当前是**库级**缺陷而非 CLI 缺陷；但 `chunk_fixed` 是 `ragqa` 的公开导出（`ragqa/__init__.py:1`），任何下游按参数复用它都会挂死。
修法：入口断言 `0 <= overlap < size`，不满足抛 `ValueError`。验证：上述命令必须在 <1 s 内 `ValueError` 退出；`pytest tests/ -q` 仍 `6 passed`。

### 3.2 `build_corpus_from_evidence.py` 裸 `StopIteration` 退出（失败注入）— 真漏洞
`scripts/build_corpus_from_evidence.py:55` 对「overview 缺停止标记」做了 try/except，但 `:58-60` 对「rules 缺 `COMPETITION-SPECIFIC TERMS`」没有：
```python
a = next(i for i, l in enumerate(ru) if l.strip() == "COMPETITION-SPECIFIC TERMS" or ...)  # :59
```
复现（假 EVID 只写 `/tmp`）：`/tmp/fq14b_probe.py` 造 `rules_plaintext_20260920T2204.txt` 内容 `1. SOME OTHER\n3. GENERAL COMPETITION RULES\n`，跑 `m.main()` → 原始 traceback：
```
File ".../scripts/build_corpus_from_evidence.py", line 59, in main
    a = next(i for i, l in enumerate(ru) if ...)
StopIteration
```
同一函数里 `:55` 的 `except StopIteration: pass` 说明作者已意识到这类失败，只是漏了一处；两处行为不一致（一处静默忽略、一处裸栈退出），并且裸 `StopIteration` 在生成器上下文里还会被 Python 3.7+ 转成 `RuntimeError`，报错信息不可读。
修法：把 `:58-60` 包成与 `:55` 同形的 `try/except StopIteration: sys.exit("rules 页面缺 COMPETITION-SPECIFIC TERMS 段，取证文件可能不完整")`。验证：假 EVID 复现必须得到一行可读错误 + exit≠0，无 traceback。

### 3.3 空语料给 `ZeroDivisionError` 裸栈（资源上限 / 输入域）— 真漏洞
`ragqa/retrieve.py:29` 把空列表直接交给 `BM25Okapi`：
```python
self.bm25 = BM25Okapi([tokenize(c["text"]) for c in chunks])   # ragqa/retrieve.py:29
```
复现：`chunks = build_chunks(Path("/tmp/fq14b_empty"), "structure")` → `chunks= 0`；`Retriever(chunks, offline=True)` →
```
File ".../rank_bm25.py", line 52, in _initialize
    self.avgdl = num_doc / self.corpus_size
ZeroDivisionError: division by zero
```
触发场景真实：`corpus/` 是 `rglob` 扫出来的（`ragqa/ingest.py:10`），`RAGQA_EVID_DIR` 没设或 `corpus/official/` 被 `.gitignore` 掉后重新 clone，就是 0 chunk。用户看到的是第三方库的除零栈，不是「语料为空」。
修法：`Retriever.__init__` 首行 `if not chunks: raise ValueError(f"语料为空：{corpus_dir} 下没有 .md/.txt")`，并在 `run_eval.py`/`run_qa.py` 捕获成 exit 2。验证：空目录跑 `run_eval.py --offline` 必须一行可读错误 + exit 2。

### 3.4 在线路径丢弃已标定的拒答规则（失败注入 / 输入域）— 真漏洞（设计级）
`run_eval.py:42` 在线分支根本不把 `ev` 传给生成器：
```python
answer = answer_offline(item["question"], hits, ev) if offline else answer_online(item["question"], hits)   # run_eval.py:42
```
于是 `answer_online`（`ragqa/generate.py:16-27`）只能靠模型自己吐 `EVIDENCE_MISSING`。`neg_abstain` 的度量口径（`run_eval.py:45` 的 `answer.startswith("EVIDENCE_MISSING")`）因此在两条路径上量的是**两个不同的东西**：离线量的是标定的 `has_evidence` 闸，在线量的是模型的听话程度。
复现（`/tmp/fq14b_probe.py` F 段，monkeypatch 模型恒答「我答不出来」）：`F stats(neg_abstain)= 0/4  n_neg= 4`，同时 4 条负样本的 `has_evidence` 全为 `False`（探针 B 段与 `tests/test_rag.py:48` 一致）。也就是说标定闸判对了 4/4，指标却报 0/4。
修法：`answer_online` 加 `has_evidence` 参数并在 `False` 时短路返回 `EVIDENCE_MISSING`，或把 `neg_abstain` 拆成 `neg_abstain_rule` / `neg_abstain_model` 两列分别记录。验证：monkeypatch 模型乱答时 `neg_abstain_rule` 仍 4/4，且 `results/eval-online.jsonl` 两列可分。

### 3.5 `--top-k` 非正数被静默接受（输入域）— 真漏洞（轻）
`run_qa.py:30` 只做 `type=int`，`ragqa/retrieve.py:42` 用 `fused[:top_k]` 直接切片：
```python
ap.add_argument("--top-k", type=int, default=5)   # run_qa.py:30
for i in fused[:top_k]:                          # ragqa/retrieve.py:42
```
复现（同一探针）：`top_k= 0 hits= 0 answer= EVIDENCE_MISSING`（0 被当成「没有证据」而不是参数错误）；`top_k= -1 hits= 49 answer= ## 1. TEAM LIMITS ...`（-1 变成「除最后一条外全给」，`run_eval.py` 的 `hits[0]` 仍能取到，于是错得更隐蔽）。
修法：`--top-k` 加 `choices`/`type` 校验 `>=1`。验证：`--top-k 0` 与 `--top-k -1` 均 exit 2。

### 3.6 纯停用词查询让 `has_evidence` 空转返回 True（输入域）— 真漏洞（轻，fail-open）
`ragqa/retrieve.py:62-64`：内容词集合为空时直接 `return True`。
```python
words = [t for t in WORD_RE.findall(query.lower()) if t not in STOP]
if not words:
    return True          # ragqa/retrieve.py:64
```
复现：`has_evidence` 对 `''` → `False`（好），但对 `'what is it'` → `True`、`'how much is it'` → `True`（探针 B 段输出）。含义：一个不含任何实词的查询会被判「有证据」，然后 `answer_offline` 把 top-1 chunk 前 800 字当答案返回。这与 README「片段不足以回答时拒答」的对外承诺相反。
修法：`if not words: return False`（无实词＝无可核证据）。验证：`'what is it'` → `False`；`tests/test_rag.py:48` 的 4 条负样本仍 `abstain`。

### 已查无命中的类（给判据，不是「无需修改」）
- **并发**：全仓无模块级可变全局状态（`grep -n '^[A-Za-z_]* = ' ragqa/*.py` 只有 `WORD_RE`/`CJK_RE`/`STOP`/`DIM`/`SYSTEM`/`STRATEGIES` 等常量与编译后正则），`Retriever` 实例不共享可变字段，`run_eval.py` 串行 `for strategy in (...)`；未发现数据竞争面。`scripts/resource-guard.py --check` `GUARD_EXIT=0` 与重活 `nice -n 10` 见 verifier。
- **权限**：全仓无 `sudo`/`chmod`/`rm -rf`（`grep -rn 'sudo\|chmod\|rm -rf\|/etc/\|/usr/' ragqa run_eval.py run_qa.py eval scripts` 的 4 条命中全是 `#!/usr/bin/env python3` shebang，`PERM_EXIT=0`）；写点只有 `results/*.jsonl`（`run_eval.py:83`）与 `eval/run-report.json`（`eval/run_cases.py:139`，且 `--save` 默认关）。
- **时序**：`parse_sections` 的偏移口径在 CRLF 下仍然精确——`LF len= 22 blocks= [('A', 0, 11), ('A / B', 11, 22)]` vs `CRLF len= 29 blocks= [('A', 0, 15), ('A / B', 15, 29)]`，切片回原文逐字一致（`"# A\r\n\r\nbody\r\n\r\n"` / `"## B\r\n\r\nmore\r\n"`）；`\r` 被保留在块内但偏移不失真，因此**不是缺陷**（判据：探针 D 段的重构文本）。另：`eval/run_cases.py:89` 的 `exec` 用 `ns = {"__name__": "__case__"}` 隔离命名空间，无跨 case 泄漏。
- **边界（判为设计如此，不列漏洞）**：`eval/run_cases.py:76-81` 的数值比较用相对容差 `abs_tol = 1e-9 * |exp|`，在 `1e12` 量级上是 ±1000（`cmp_value(1000000000100.0, '1e12')` → `(True, ...)`，`cmp_value(1e12+1e5, '1e12')` → `(False, ...)`）。这是有意的浮点口径，不是 bug；但文档没写「大数比较有 ±0.1% 容差」，记入第 5 条文档差距。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: 题面 第4条；第1/2/3 条结论交叉 -->

**裁决：采纳 1 条真该改的方向（把「编码器身份」与「拒答闸」变成可替换的一等配置），不采纳整体重写（703 行、迁移成本大于收益）。**

- **当前方案最贵的一个决定：用 hash-trigram 编码器 + 抽取式答案作为唯一「零网络可复现」的路径，并把真实质量永远留在未测量。** 代价有两笔，都能在本轮复现：①它把性能天花板锁死在 `import` 成本上（第 1 条：整条 `0.37 s` 里 78% 是 import，`hash_embed` 是热点却只值 1.90 倍，见 `ragqa/embed.py:14-24`）；②它让 `--offline` 与在线路径在**拒答规则上分叉**（第 3.4 条：`run_eval.py:42` 在线分支丢掉 `has_evidence`，同一个 `neg_abstain` 指标在两条路径上是两个语义）。这个决定是好的（它让 16 题离线可复现、让 `eval/run_cases.py` 20 条能当回归网），但它被写死在 `ragqa/embed.py:42-45` 与 `run_eval.py:42` 两处 `if offline` 分支里，而**不在**一个壳层接口上。
- **如果今天重做**：把「编码器」与「拒答判定」提成两个可注入的协议（`Encoder.embed(texts) -> (matrix, name)`、`Abstainer(hits, query) -> bool`），`run_eval.py` 只依赖协议，`hash-trigram` 退化为一个离线实现，`neg_abstain` 统一由 `Abstainer` 决定（模型只能决定「答什么」，不能决定「答不答」）。这样第 3.4 条的分叉从「两条代码路径」变成「一个实现选择」，第 1 条的性能问题也变成「换编码器」而不是「改内核」。
- **迁移成本与回滚点**：影响面 = `ragqa/{embed,retrieve,generate}.py` 三个文件共 `45+66+35 = 146` 行 + `run_eval.py:18-46` 的 `evaluate()` + `run_qa.py:16-42`，占 `703` 行的约 30%（`wc -l` 输出）。**不动**语料、评测集、题库、`results/*.jsonl` 的 schema（第 2 条的删除结论、第 3 条的漏洞清单都不因此失效）。回滚点：单次 `git revert`，底物 HEAD `867d69aced528bc2e3c7c13e41661b0a95c9d76b`；工作树当前干净（`git status --porcelain` 无输出），任何时刻可直接 revert 到 `867d69a`。人力和墙钟**未测量**，不写估算。
- **真该改 vs 只是更优雅**：真该改 = 上面这个协议化（它同时解掉 3.4 的分叉与「换编码器要改内核」）；只是更优雅 = 把 `run_eval.py` 与 `run_qa.py` 合并成一个大 CLI（`ratio= 0.4384` 的重复确实在，但合并会破坏 README「两条命令各自可复现」的叙事，收益 18 行代码、成本是文档与用户习惯，不采纳）。
- **与第 1/2 条交叉**：协议化**不会**让第 1 条变成 100 倍——它不减少 `import numpy`（`wall=0.16`）这个固定成本，只让「换真编码器」的成本从改内核降到换实现；第 1 条的 1.1/1.90 倍结论不变。第 2 条的「删一半」仍然不成立：协议化会让 `ragqa/embed.py` 略微变长（多一个抽象），可证删除量仍是约 18 行。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: 题面 第5条；每行给 path:line 或命令输出 -->

**裁决：采纳（列出 5 项有判据的差距；本轮只审不改，全部进待办）。** 只列能指出证据、能写出验证方式的项目；「优雅」项不写。

| # | 现状证据（`path:line` / 命令输出） | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `Makefile:8-11` 的 `eval` 目标只有 `python3 eval/run_cases.py` + `python3 -m pytest tests/ -q`；而 README 的**核心表**（`recall@5 9/12 与 10/12`）来自 `python3 run_eval.py --offline`（`README.md:33-38`），该命令不在 `make eval` 里 | 验收命令没覆盖对外宣称的主数字：改坏 `chunk.py` 的切分让 `recall@5` 掉到 0，`make eval` 仍全绿 | 在 `Makefile` 的 `eval` 目标追加 `python3 run_eval.py --offline`，并让 `eval/cases.jsonl` 增加一条 `results/replay` 型 case 直接断言表体两行 | 故意把 `chunk_fixed` 的 `overlap` 改成 0，`make eval` 必须变红；改回后 `20/20` 与 `6 passed` 复原 |
| 5.2 | `tests/test_rag.py` 共 6 个用例，唯一提到 `overlap` 的是 `:18-19` 的正例（`chunk_fixed(TEXT, size=60, overlap=20)`，合法参数），`grep -n "top_k\|empty\|ZeroDivision\|StopIteration" tests/test_rag.py` 无命中（`T_EXIT=1`）；`eval/cases.jsonl` 20 条里 `RQ-01` 只断言 `chunk/fixed` 的正例 | 6 条真漏洞全部无回归网，改一行就能重新引入 | 按 3.1–3.6 各补一条最小断言（红先写、再修） | 每条新测试在修复前必须红；修复后 `pytest tests/ -q` 全绿且用例数 ≥12 |
| 5.3 | `requirements.txt` 无 `pyproject.toml`/`setup.py`（`ls pyproject.toml setup.py` → 两个 `No such file`），`run_eval.py:15-16`/`run_qa.py:13-14` 靠 `sys.path.insert(0, ROOT)` 才能导入 `ragqa`；`eval/run_cases.py:37-39` 同样手工插路径并注释「裸克隆（未 pip install -e .）也要能跑」 | 没有打包元数据，三个入口各自手插 `sys.path`，安装与依赖声明无法机读 | 加最小 `pyproject.toml`（`[project]` + `[project.optional-dependencies] test`），`pip install -e .` 后仍保留 `sys.path` 兜底 | 干净 venv `pip install -e . && pytest` 通过；`python -c "import ragqa, importlib.metadata; print(importlib.metadata.version('rag-qa'))"` 有输出 |
| 5.4 | `eval/run-report.json` 是**已提交**的产物，而 `--save` 默认关（`eval/run_cases.py:117-119`、`:139-141`）；本轮 `--json` 实跑 `now passed= 20 total= 20`，与仓内 `committed passed= 20 total= 20 selftest= False` 一致，但一致性靠人记得重跑，不靠门 | 提交的报告会静默过期（题库改了而报告没重生成＝假绿） | 报告只作 CI 产物不落库，或在 case 里加一条「报告 total 必须等于 `wc -l eval/cases.jsonl`」 | 改 `eval/cases.jsonl` 加一行而不同步报告时，该 case 必须红 |
| 5.5 | `.env.example` 是脚本自动抽取的（头部 `# rag-qa — 环境变量示例（自动提取自代码，复制为 .env 并填写）`），同一行重复出现两次（`EMBED_BASE_URL` 在 `.env.example:3` 与 `:12`；`LLM_API_KEY` 在 `:10`；`LLM_BASE_URL` 在 `:7` 与 `:13`），且未标注「必填/选填」 | 配置面没有判据：用户不知道只有 `LLM_API_KEY` 必填、不填就自动走 `hash_embed`（`ragqa/embed.py:43`） | 手工整理 `.env.example`：去重、标必填/选填、标「不填 LLM_API_KEY 即离线」 | `diff <(grep -o '^[A-Z_]*=' .env.example \| sort -u) <(grep -oh 'os.environ\[.*\|os.environ.get("[A-Z_]*"' ragqa/*.py \| ...)` 无缺项、无重复 |

**不属于本轮、但记录在案的差距（不进待办优先级）**：`requirements.txt` 写 `pytest>=8.0`，本机 `python3 -m pytest --version` → `pytest 7.4.4`（命令输出）；`ci.yml` 走 `python3 -m pytest tests/ -q` 且 `pip install -r requirements.txt`，远端应装 8.x，本机 7.4.4 只是本地环境不一致，本轮 `6 passed` 不受影响。

---

## 待办 / 未做

**未做（本轮只审不改）：**
1. 3.1 `chunk_fixed` 的 `overlap >= size` 断言（`ragqa/chunk.py:79`，复现 `EXIT=124`）——建议最先做，它是唯一能挂死进程的项。
2. 3.4 在线路径丢掉 `has_evidence`（`run_eval.py:42`）——建议第二个做，它让 `neg_abstain` 在两条路径上是两个语义，直接影响 README 第 2 条宣称。
3. 3.6 `has_evidence` 纯停用词 fail-open（`ragqa/retrieve.py:64`）、3.5 `--top-k` 非正数（`run_qa.py:30`）、3.3 空语料 `ZeroDivisionError`（`ragqa/retrieve.py:29`）、3.2 裸 `StopIteration`（`scripts/build_corpus_from_evidence.py:59`）。
4. 5.1 `make eval` 补 `run_eval.py --offline`、5.2 补 6 条回归断言、5.3 `pyproject.toml`、5.4 报告过期判定、5.5 `.env.example` 去重与必填标注。
5. 第 4 条的协议化（编码器/拒答判定抽成可注入接口）——必须等 5.2 的回归网先落地，否则换了接口无从验证。
6. 第 2 条的 18 行去重（`load_env` 抽到 `ragqa/`）与 `pyyaml` 依赖复核。

**做不到：**
- **100 倍性能**：整条管线基线 `0.37–0.62 s`（`/usr/bin/time`），其中 `import ragqa` 已 `0.29 s`、空进程 `0.06 s`，理论上限 `≈1.27 倍`；可测量到的真实收益是 `hash_embed` 单函数 `1.90 倍`、整条约 `1.1 倍`（微基准 `/tmp/fq14b_bench.py`，未落地，故实测提升记 `0 倍`）。
- **删一半代码**：`703 total` 行，可证安全删除约 18 行（`run_eval.py:9-29` 的 21 行重复段），占 2.6%。
- **「找出所有边界」的穷尽性证明**：六类已枚举，6 条可复现 + 3 条已查无命中（并发/权限/时序）。
- **在线路径的实证**：本机无 `LLM_API_KEY`，`python3 run_eval.py` 与 `python3 run_qa.py hi` 均 `KeyError: 'LLM_API_KEY'`（`ragqa/generate.py:17`，两条命令输出，`wall=3.40 / 2.07`）；因此 3.4 的复现用 monkeypatch 而非真模型，真模型下的 `neg_abstain` **未测量**。
- **没做**：不改源码/数据、不提交、不 push（`git status --porcelain` 无输出）；`notes/` 目录本仓原本不存在（`ls notes` → exit 2），本文件是新建目录内的第一份。

**一句话总结**：先给 `--top-k`/`chunk_fixed`/空语料这三处加断言，再把 `run_eval.py:42` 在线分支的 `has_evidence` 接回去——因为现在同一个 `neg_abstain` 指标在离线量「标定闸」、在线量「模型听不听话」，README 对外报的那张表因此有一半没有可复现的语义（`run_eval.py:42-45` + 探针输出 `F stats(neg_abstain)= 0/4`）。
