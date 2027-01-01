# rag-qa

竞赛规则问答、引用溯源与分层评测。中文验收步骤见文末。

[![CI](https://github.com/aidless/rag-qa/actions/workflows/ci.yml/badge.svg)](https://github.com/aidless/rag-qa/actions/workflows/ci.yml)

The image above is the GitHub Actions status for [`.github/workflows/ci.yml`](.github/workflows/ci.yml). This repo publishes no PyPI package and no coverage or download badge.

## Problem

Contest-rules QA with forced citations: an answer quotes retrieved chunks as `[S#]`, or abstains with `EVIDENCE_MISSING`.
Offline smoke (`python run_eval.py --offline`) is a hash-trigram encoder plus an extractive answer; online generation (`python run_qa.py`, `python run_eval.py` without `--offline`) calls an OpenAI-compatible LLM and is a separate path.
Keep those paths apart. The offline smoke table in this file is the hash-encoder floor. This repo has no live embedding or LLM eval scores.

## STATUS

**STATUS: WORK-IN-PROGRESS — not A yet.**

Gaps that keep this at WIP:

- The labeled set is 16 questions (12 positive, 4 negative). Abstain thresholds were fit on that set.
- No live encoder run and no online LLM run is checked in. The offline table does not stand in for those scores.
- `answer_hit` is an extractive floor (top chunk, first 800 characters).
- The hash encoder fails cross-language queries; details are in FAILURE_MODES.
- Gold match is `section.endswith(heading)`. On this run that definition misses a merged Prizes chunk and also suffix-matches `Final Evaluation`. Measured effects are in FAILURE_MODES. The table follows the code.

## Offline path

No API key and no model download. CI on Ubuntu, Python 3.12, runs the same three commands after `pip install -r requirements.txt`.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m pytest tests/ -q
.venv/bin/python run_eval.py --offline
.venv/bin/python scripts/check_readme_drift.py
```

`scripts/check_readme_drift.py` exits non-zero when the table, the command stdout, or `results/eval-offline.jsonl` disagree. Replace the table with the command output.

Installing dependencies requires access to the package index. The offline checks use the committed corpus, with no model download or API calls.

`python scripts/build_corpus_from_evidence.py` rebuilds `corpus/official/` from a local evidence directory (`RAGQA_EVID_DIR`). That directory is not in this repo. The eval uses the checked-in transcripts.

## Online path

```bash
cp .env.example .env   # LLM_API_KEY; optional LLM_BASE_URL, LLM_MODEL, EMBED_MODEL
.venv/bin/python run_qa.py "How many turns does one game last?"
.venv/bin/python run_eval.py
```

Online answers stay out of the table and out of `results/`. `results/eval-offline.jsonl` is the `--offline` per-item file.

## Offline smoke results

Command: `python run_eval.py --offline`. Index: every file under `corpus/` (`official/` transcripts and `sample/` placeholders). Checked 2026-11-09 with Python 3.12.3, rank-bm25 0.2.2, numpy 2.5.4.

On this 16-question set, dropping `corpus/sample/` left per-item recall@5, answer_hit, neg_abstain, and the top chunk id unchanged for both chunkers. Sample files still change non-English queries; see FAILURE_MODES.

| strategy | encoder | recall@5 | answer_hit | neg_abstain |
|---|---|---|---|---|
| fixed | hash-trigram | 9/12 | 2/12 | 4/4 |
| structure | hash-trigram | 10/12 | 3/12 | 4/4 |

recall@5 does not use the generator. `answer_hit` is true only when the expected span sits in the top chunk's first 800 characters, so the gap (fixed 9/12 recall vs 2/12 answer_hit, structure 10/12 vs 3/12) is unscored generation headroom.

## FAILURE_MODES

1. **Hash encoder, cross-language.** BM25 (ASCII words plus CJK bigrams) and the hash-trigram encoder do not translate. For `每天可以提交几个智能体` with structure chunks, the top hit is `corpus/sample/rules.md` (the file header says those numbers are fictional), `has_evidence` is true, and the offline answer quotes the placeholder (`5 次`). The official English `Evaluation` section is outside the top 5. The coverage gate tokenizes `[a-z0-9]+` only, so a CJK-only query skips the 0.75 check once the BM25/cosine gate has passed.

2. **Threshold overfit to 16 items.** `has_evidence` rejects a query when the best BM25 among the first two fused hits is below 3 and the top cosine is at most 0.5. Otherwise it requires at least 0.75 of the query's ASCII content words to occur in the top chunk. A query with no ASCII content words skips that coverage check. The cutoffs were tuned on these 16 questions after two negative leaks (hash cosine noise, then English function words). `test_negatives_abstain_offline` locks the four negatives. Retune when the corpus or the encoder changes.

3. **Extractive `answer_hit` versus an LLM.** `answer_offline` returns `hits[0]["text"][:800]` plus ` [S1]`, or `EVIDENCE_MISSING`. It cannot read chunks 2–5 and it cannot synthesize. Fixed chunking recalls p11 (the `$50,000` total) inside the top 5, while the top chunk is `8. WINNER’S OBLIGATIONS`, so `answer_hit` is false. `answer_online` has no checked-in scores.

4. **Gold match is `section.endswith(heading)`.** Source match is a path suffix, so nested files still count. On this run, `Final Evaluation` also satisfies heading `Evaluation`, but every positive item with that suffix collision also had the real `Evaluation` leaf inside the same top 5, so the published recall rates do not gain a hit from it. The other direction drops a hit: structure p10 has a rank-4 chunk labeled `Prizes + … / How to Play` whose text contains `5,000`, and `endswith("Prizes")` is false, so recall counts a miss. Fixed p10 does not place that section in the top 5. The table uses this definition.

5. **Prize wording in a long block.** Structure p11 (`5. TOTAL PRIZES AVAILABLE: $50,000`) is outside the top 5. The top chunk is `8. WINNER’S OBLIGATIONS`. Fixed p11 reaches the gold section at rank 5 only, which is why recall passes and `answer_hit` does not. Splitting that block, or replacing the hash encoder, is future work.

Fixes already in the tree, so they stay visible:

| Symptom | Cause | What the code does now |
|---|---|---|
| A negative was answered, twice | Hash cosine noise, then English function words lifting every BM25 | ASCII content-word coverage gate; the four negatives are a regression test |
| A short section lost its heading | Blocks under 60 characters merge into the previous chunk | The label becomes `A + B` (item 4 is the remaining endswith miss) |
| A prose line `# PASS forever after.` became a heading | The heading regex trusted a leading `#` | `_is_heading` rejects tab-separated lines and titles ending in `.` `;` `,` |

## Architecture

```
corpus/ ─ ingest ─┬─ chunk.py: fixed (200 characters, overlap 40) or structure (by heading)
                  │    both use parse_sections, so each chunk carries a section label
                  └─ chunk fields: id, source, section, text
query ─ retrieve.py: BM25 (ASCII words + CJK bigrams) ⊕ cosine, RRF (k=60) → top 5
      ─ has_evidence() false → EVIDENCE_MISSING
      ─ generate.py: online LLM, citations [S#], or the offline extractive answer
```

`corpus/official/` is a timestamped transcript of the public Overview/Evaluation and Rules pages, captured 2026-09-20 in a logged-in browser. The source URL and time are in each file header. `scripts/build_corpus_from_evidence.py` adds headings and drops nav noise. `corpus/sample/` is a fictional placeholder and stays in the index.

## Not done

- [ ] Grow the set past these 16 questions, with a source line on each item
- [ ] Run a real embedding against this hash floor, retune `has_evidence`, and record the command plus the date
- [ ] Split sections of several thousand characters (Object Types, winner obligations)
- [ ] Score online answers under a rubric written down next to a separate table

Leave these open until the run that supports them is in the repo.


## 证据不足时的行为

检索结果未通过 `has_evidence()` 时，系统返回 `EVIDENCE_MISSING`。离线样例中的四个负例都触发了拒答。阈值来自同一组 16 道题，不能据此推断其他题库上的拒答率。

检索和生成分别计分。`recall@5` 检查前五条结果是否包含目标来源，`answer_hit` 检查答案内容。对照在线生成结果时应单独记录模型和参数。

在仓库根目录运行单题离线检索：

```bash
.venv/bin/python run_qa.py "How many agents can a team submit per day?" --offline
```

## 验收标准与复算

**验收判据**：本仓判为合格的条件是 `python3 eval/run_cases.py` 通过率必须为 100%（20/20），且 `make eval` 退出码必须为 0；任何一条失败即判为不合格。判据本身也要能失败：`python3 eval/run_cases.py --selftest` 把首条 case 的期望值篡改后必须变红（19/20，exit 0）——若它仍然全绿，说明这套题是装饰。

题库 `eval/cases.jsonl` 共 20 条，其中 19 条 `expr`/`raises` 直接调 `ragqa` 的 API 或解析本仓落盘文件（`corpus/`、`evalset/qa.jsonl`、`results/eval-offline.jsonl`），期望值是现场跑出来写进去的，不是抄文档的：

| axis | 条数 | 测什么 |
|---|---|---|
| chunk/fixed | 1 | `chunk_fixed` 在 200/40 参数下的块数 |
| chunk/structure | 1 | structure 策略在示例语料上的块数 |
| chunk/merge | 1 | <60 字符末节并入前块后，复合标签仍 endswith 原标题 |
| ingest/docs | 1 | `load_documents` 读到的文档数 |
| ingest/chunks | 2 | 两种策略在全量语料上的 chunk 数（structure 50 / fixed 283） |
| embed/hash | 2 | hash 编码器维度 256、逐行 L2 归一 |
| retrieve/tokenize | 1 | ASCII 词 + CJK 二元组混合分词 |
| retrieve/gold | 2 | gold 命中（p01）、p11 的 fixed−structure 严格反输 |
| retrieve/abstain | 2 | n02 拒答、4 负样本 × 2 策略 8/8 拒答 |
| generate/offline | 2 | `[S1]` 强制引用、无证据输出 `EVIDENCE_MISSING` |
| evalset/shape | 1 | 题库条目数 16（12 正 4 负） |
| results/replay | 2 | 逐项明细 32 行；structure recall 命中 10 且与现场重跑一致 |
| error/guard | 1 | 未注册切分策略名抛 `KeyError`（未知策略必须显式失败） |
| docs/spec | 1 | 本节判据句存在（自指门） |

```bash
python3 eval/run_cases.py            # 20/20；任一失败 exit 1
python3 eval/run_cases.py --selftest # 篡改首条期望值 → 必须 19/20（exit 0）
make eval                            # run_cases + pytest tests/，rc 必须为 0
```

**复算说明**：`python3 eval/run_cases.py --save` 把逐条结果写入 `eval/run-report.json`（含 `failed_by_axis`）；`results/eval-offline.jsonl` 与现场重跑由 RQ-18 绑在一起（`file_n != live_n` 时返回 -1 当场变红）。README 里的 9/12、10/12、2/12、3/12、4/4 全部可由 `python3 run_eval.py --offline` 重算。

**失败归因**（按 axis 汇总，不只报一个 pass_rate）：`run_cases.py` 失败时打印形如

```
失败归因（按 axis）：
  retrieve/gold: 1 条 —— RQ-11
  results/replay: 1 条 —— RQ-18
```

失败先落到「切分 / 摄取 / 编码 / 检索 / 生成 / 题库 / 落盘 / 接口守卫」哪一层，再定位具体条目——与 `run_eval.py` 把 `recall@5`（检索层）与 `answer_hit`（生成层）拆开打分的口径一致。
