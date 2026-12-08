## Oct 5
- Coal Regulations PDF is bilingual; Hindi pages in legacy font extract as gibberish. Built a filter; verified it by checking skipped pages.
- Switched pypdf to PyMuPDF: fixed broken words ("reg ulation" → "regulation").
- Stripping garbled Hindi headers moved the correct chunk from rank 2 to rank 1.

## Oct 6
- Eval set: 12 questions. Baseline retrieval hit rate @5: 11/12.
- Prompt fix separated coal and metal rules, but the gas threshold was still missing.
- Root cause: chunk boundary split a 3-tier rule (0.1% / 0.5% / 1.25% by seam degree).
- Initial version gave a vague answer; diagnosed it as a chunk boundary splitting a tiered regulation; fixed it with neighbour expansion.
- Neighbour expansion retrieved the full regulation (page 250 now included), but the LLM still skipped the thresholds. The problem moved from retrieval to generation

# MineGuard Dev Log

## Oct 5: Data pipeline, search, first answer
- Coal Mines Regulations PDF is a bilingual Gazette; Hindi pages use a legacy font and extract as Latin gibberish.
- Built an English-page filter (common-word ratio). Verified it by checking skipped pages:
  - False negative: Rescue Rules Schedule I (table page) was dropped → switched from a fixed count to a percentage rule.
  - False positives: Hindi pages 156/158 slipped through because the English running header "THE GAZETTE OF INDIA" gave free hits → strip headers before filtering.
  - Final: Coal 121 kept / 159 skipped; boundary at page 160.
- Switched pypdf → PyMuPDF: fixed broken words ("reg ulation" → "regulation"). Chunks 1170 → 1141.
- Chunking: 200 words, 40 overlap, no crossing pages.
- Embeddings: all-MiniLM-L6-v2 + ChromaDB (cosine).
- Stripping garbled Hindi header lines moved the correct chunk (p.251) from rank 2 (0.363) to rank 1 (0.341).
- LLM via Groq. llama-3.3-70b was retired (404) → switched to openai/gpt-oss-120b.
- First cited answer. Issues: dropped the gas threshold, mixed coal/metal rules, duplicate sources.

## Oct 6: Evals and debugging answer quality
- Eval set: 12 questions across all 4 documents.
- Baseline retrieval hit rate @5: 11/12 (7 at rank 1).
  - Only failure (dust): answer spans pp.78–80, and the Coal Regs also cover dust → the answer key is too strict, not a search failure.
- Rewrote the system prompt (6 rules): coal/metal now separated ✅; fixed 【1†L3】 citation format ✅; threshold still missing ❌.
- Neighbour expansion (±1 chunk, same document only): p.250 now retrieved, but the threshold was still missing.
- Inspected the data: thresholds ARE in p.250. Regulation 166 is split across two passages, so the LLM never connected them → a generation problem, not retrieval.

## Oct 11: Fixed it, and milestone 1 done
- Merged consecutive chunks into continuous passages (overlap removed, page ranges kept).
- Result: all three thresholds now answered (0.1% / 0.5% / 1.25% by seam degree). Sources 13 fragments → 4 passages.
- Verified the Metalliferous 1.25% citation against p.89 ✅
- Streamlit web UI working → MILESTONE 1 COMPLETE.
- TODO: show only cited sources; harder casual eval questions; allow multiple correct pages per eval question.

## Oct 15: Fairer eval format
- Eval questions now accept multiple correct pages ("pages": [78, 79, 80]).
- Dust question now passes; original 12 questions: 12/12.

## Oct 17: Harder questions, and the answer key was wrong
- Added 8 casual/Hinglish rewrites of existing questions → 18/20 initially.
- Real weakness found: casual wording pushes the right answer down the ranking
  (gas: rank 1 → 4 in Hinglish; breathing apparatus: rank 3 → 5).
- Both "failures" turned out to be answer-key mistakes, not search failures:
  - Lamp question: search found Metalliferous reg. 41(8)(a) (p.31), the actual
    "what to do when your safety lamp meets gas" rule. Better than my expected answer.
  - Manager question: search found Metal reg. 34 (p.26) and Coal reg. 27 (p.173),
    the actual appointment rules.
- Lesson: check the answer key before "fixing" search. Forcing the old pages
  would have made MineGuard worse.
- Domain insight: coal mine manager qualification depends on monthly output;
  metal mine depends on number of workers.
- After fixing the key: __/20.
- TODO: multi-document answers (manager = Metal p.26 AND Coal p.173);
  query rewriting to fix casual-wording rank drops.
  - Upgraded eval format to multi-document answers (e.g. manager question = Metal p.26 OR Coal p.173).
- 20/20 @5. Hinglish gas question rank 4 → 1, but only because the key now accepts Metal p.89. The system itself didn't change; the measurement got more accurate.
- Remaining real weakness: "breathing sets" (casual) at rank 5 vs "breathing apparatus" (formal) at rank 3.

## Oct 18: MRR metric and a failed experiment
- Added MRR (mean reciprocal rank) to the eval. Baseline: 20/20 @5, MRR 0.777.
- Tried LLM query rewriting (casual → formal regulation language before search).
- Result: WORSE. 16/20, MRR 0.568. Kept the code, switched off by default.
- Why it failed:
  - Rewrites added generic filler ("under Indian mining regulations") that matched generic chunks.
  - The LLM guessed formal English, not the actual legal terms ("flammable" vs "inflammable", "evacuated" vs "withdrawn").
  - It damaged questions that were already well-worded ("Who is an overman?" rank 1 → fail).
  - One rewrite came back empty → searched an empty string (needs a fallback).
- Next: search with BOTH the original and the rewrite and merge the results, plus the empty fallback and a stricter prompt.

- RRF fusion fixed the score-scale problem (better than min-distance merging),
  but rewriting still never beat baseline 0.777.
- Same code gave MRR 0.735 and 0.772 on two runs: LLM rewrites vary even at
  temperature 0 → ±0.04 noise, bigger than the gain we were chasing.
- Decision: query rewriting rejected on evidence. Code kept, off by default.
- "breathing sets" still the weakest question (fails with rewriting, rank 5 without).
-The agent searched twice correctly, but (1) the gas search missed reg. 166 (an exact term buried in a mixed chunk), so prompt rule 8 couldn’t help; (2) it cited Mines Act pp. 31-32 when the search returned pp. 14-16. Invented citations need a code fix: source IDs.

## Oct 19–20: Hybrid search experiment
- Added eval question for the agent bug: "gas detection limit for a degree two seam" (reg. 166, p.250).
  Baseline: FAIL. 20/21, MRR 0.740.
- Hybrid search (BM25 keywords + embeddings, merged with RRF): still failed. 19/21, MRR 0.687.
- Diagnosed with a test script: "seam" vs "seams" don't match in keyword search.
  With "seams", p.250 jumped to rank 1. Confirmed the hypothesis before fixing.
- Added stemming (snowball): degree-two question now PASSES (rank 3). But overall MRR 0.694 < 0.740.
- Trade-off: keywords help exact-term questions ("two-hour breathing apparatus" 3→1) and hurt casual
  ones ("breathing sets", "fresh air" dropped), because casual words match the wrong chunks.
- Decision: embeddings stay default; hybrid kept as an option. With only 21 questions,
  further tuning risks overfitting → grow the eval set to ~50 first.

  ## Oct 20: Agent in the UI
- Streamlit app now uses the agent: multi-search answers, [S#] citations, only cited sources shown.
- Moved the 【】→[] cleanup into run_agent (DRY: one place, all callers get clean text).
- Known limitation: "gas detection limit for a degree two seam" still answered with the
  classification rule (0.1%) instead of the detection limit (0.5%), because embeddings
  don't retrieve reg. 166 for this phrasing. Hybrid fixes it, but lowers overall MRR.

## Oct 20 (late): DEPLOYED 🚀
- Streamlit Community Cloud. Fixes needed for deployment:
  - Secrets: GROQ_API_KEY via Streamlit Secrets, copied into the environment in app.py.
  - requirements.txt: portable list (pip freeze captured Windows-specific setup) + CPU-only PyTorch.
- First attempt built the index on the server: CPU got throttled, and a rerun during the build
  hit a deleted collection (chromadb NotFoundError, a race condition).
- Fix: ship the prebuilt db/ (built locally) and pin the chromadb version so the format matches.
  Also removes slow rebuilds when the app wakes from sleep.

  ## Oct 20: Eval set grown to 38
- Generated 20 synthetic questions with an LLM (source/page automatic), reviewed by hand:
  deleted 3 vague ones → 17 kept. Kept in a separate file, reported separately.
- Synthetic: 15/17, MRR 0.672 (lower than hand-written; the casual phrasing worked).
- Both synthetic failures (diesel engines, detonator types) are genuine: checked the
  returned pages, none answer the question. Answer key unchanged.
- Hybrid re-test on both sets: loses on both (hand-written 0.740→0.694, synthetic 0.672→0.639).
  Two independent sets agree → embeddings stay default, now with real evidence.
- Diesel question fails even with keywords: common legal phrases ("Chief Inspector's
  written permission") outvote the one rare word. Idea: agent-written focused queries.