---
name: paper-polisher
description: Polish mathematical modeling paper drafts in their selected language, using Simplified Chinese by default, for grammar, clarity, formula consistency, hedging calibration, overclaim detection, and contest formatting compliance. Use after paper-section-writer drafts sections or when the user asks to 润色、校对或降低论文的 AI 腔.
---

# Purpose

Polish mathematical modeling contest paper sections for language quality, logical clarity, formula consistency, and claim calibration. Preserve the selected paper language and default to Simplified Chinese (`zh-CN`) when no language is specified.

This skill operates on already-drafted paper sections. It improves wording, fixes grammar, checks formulas, calibrates hedging to match evidence strength, detects overclaims, and ensures formatting compliance. It does not invent new content, add unsupported claims, or rewrite the paper's scientific argument.

Adapted from [nature-polishing](https://github.com/Yuan1z0825/nature-skills) design principles: language serves the argument, polish should not hide weak reasoning, and claims must be proportional to evidence.

This skill does not write new paper sections, run experiments, generate figures, or perform final QA.

# When to use

Use this skill:

- After `paper-section-writer` has drafted one or more paper sections.
- Before `quality-assurance-auditor`.
- When the user says: "润色论文", "检查中文表达", "降低 AI 味", "修改病句", "校准结论强度", "检查夸大表述", or equivalent English requests.
- When a Chinese draft, or an English-to-Chinese translation, needs natural Mainland Chinese academic prose.
- When formulas, notation, or terminology are inconsistent across sections.

# Preconditions

The following should already exist or be provided:

- Paper section drafts under `paper/sections/`.
- Final method explanations (for formula and notation verification).
- Final result analyses (for claim verification).
- The global symbol table at `planning/symbol_table.md` (if available).
- Contest formatting requirements (if available).

If paper sections do not exist, hand back to `paper-section-writer`.

# Inputs

Use or request:

- `paper/sections/*.md` or `paper/sections/*.tex` — the drafted sections.
- `methods/Qx/qx_final_method_explanation.md` — for formula and notation verification.
- `results/Qx/reports/qx_final_result_analysis.md` — for claim verification.
- `planning/symbol_table.md` — for notation consistency.
- Contest formatting requirements.

# Workflow

# Language and Encoding

- Infer the selected paper language from the draft, explicit user request, or verified contest rules. If none is available, use Simplified Chinese.
- Do not translate a Chinese draft into English merely because this skill's instructions are written in English.
- Keep formulas, symbols, units, filenames, citation keys, and verified bibliography metadata unchanged.
- For Chinese LaTeX, preserve UTF-8 and a `ctexart` or `ctex`-based preamble intended for XeLaTeX or LuaLaTeX.
- Apply language choices consistently to headings, prose, captions, table text, cross-references, and appendix labels.

1. Identify the paper type and section.
   - Mathematical modeling contest papers follow a standard structure: Abstract → Problem Restatement → Problem Analysis → Assumptions → Symbols → Model Construction (per Q) → Model Solution → Results Analysis → Robustness → Strengths & Limitations → Conclusion.
   - Each section has different polishing priorities (see section-specific rules below).

2. Run the 12-point polish checklist (see below).

3. Calibrate claims against evidence.
   - For each numerical or comparative claim, verify it is supported by the final result analysis or robustness report.
   - If a claim overstates the evidence, downgrade the language.
   - If a claim is unsupported, flag it as a blocker (do not silently remove — the writer needs to decide).

4. Check formula and notation consistency.
   - Every symbol must appear in the global symbol table or be defined locally.
   - Same concept must use the same symbol across all sections.
   - Subscripts, superscripts, and indices must be consistent.
   - Formula numbering must be sequential and match references in text.

5. Check terminology consistency.
   - Same concept must use the same term throughout.
   - Method names must match the final method explanation.
   - "Baseline", "main model", "improved model" must be used consistently.

6. Produce polished sections.
   - Show a diff or change summary.
   - Mark any claims that were downgraded and why.
   - Flag any remaining issues that need author attention.

# 12-Point Polish Checklist

## 1. Sentence Length and Syntax
- Split Chinese sentences that carry more than two major logical relations or become hard to parse; do not use a rigid word-count threshold.
- Prefer direct subject?predicate structure and make pronoun references explicit.
- Keep the first and last sentence of each paragraph especially clear.

## 2. Paragraph Structure
- Each paragraph should have one main point.
- Topic sentence first, support following, transition at end (or beginning of next).
- Paragraphs longer than 5-6 sentences should be split or tightened.

## 3. Time and Logical Consistency
- Distinguish general model definitions from actions completed in the experiment.
- Use explicit logical connectors only when they express a real relation.
- Keep subject, scope, comparison basis, and time reference stable within a paragraph.
- Avoid importing English tense rules mechanically into Chinese prose.

## 4. Hedging Calibration

Match claim strength to evidence:

| Evidence Level | Appropriate Chinese Wording | Example |
|---------------|-----------------------------|---------|
| Robust, multiple checks | Direct but scoped conclusion | “在已测试的扰动范围内，排序保持稳定。” |
| Single check, moderate perturbation | Moderate hedge | “结果表明，排序在该扰动设置下具有一定稳定性。” |
| Limited check, narrow range | Weak hedge | “现有结果提示，该结论可能仅在测试范围内成立。” |
| No check, extrapolation | No claim allowed | 标记为证据不足，不写入结论。 |

Hedging phrases (strongest to weakest):
- “验证了” / “表明” → 较强；只用于证据充分且范围明确的结论
- “说明” / “支持” → 中等
- “提示” / “可能表明” → 较弱
- 避免“或许可能”等叠加模糊表达；直接写清证据边界

## 5. Overclaim Detection

Flag and downgrade or remove:
- “始终”“完全”“证明了”“保证”“最优”等绝对表述，除非已有严格证明。
- 仅验证相关关系却使用“导致”等因果措辞。
- 只测试一个模型却声称“对所有模型均有效”。
- 未核实的“首次”“首创”“填补空白”。
- 没有统计检验或实际意义阈值却使用“显著”。
- 只比较少量基线却声称“优于所有现有方法”。
- 超出数据支持的精度：“得分为 0.883214”应改为“得分约为 0.88”.

## 6. Formula Formatting
- Formulas in display math mode (`$$...$$` or `\begin{equation}...\end{equation}`) for important equations.
- Inline math (`$...$`) for variable references and short expressions.
- Consistent subscript/superscript style.
- Units after numerical values.
- Variable definitions immediately after first use in a formula.

## 7. Notation Consistency
- Cross-check every symbol against `planning/symbol_table.md`.
- Decision variables vs state variables vs parameters must be distinguished.
- Vector/matrix notation must be consistent (bold, arrow, or neither — pick one).

## 8. Figure and Table References
- Every `\ref{fig:...}` or “图 X” reference must correspond to an actual figure file.
- Figure references must be in order and use one convention consistently, such as “图 1”.
- Every table reference must correspond to an actual table.
- Chinese captions should identify the object and, when useful, the main takeaway rather than merely saying “结果图”.

## 9. Transition and Flow
- Between sections, add a bridge only when it clarifies a real dependency.
- Use “因此”“然而”“进一步”等 only when the logical relation is real.
- Avoid “如上所述”“众所周知”; briefly restate the needed premise.
- Remove fillers such as “值得注意的是”“不难发现”“显而易见”; state the evidence directly.

## 10. Word Choice
- Prefer specific wording: write “RMSE 降低 35%” rather than “误差有所改善”.
- Prefer plain technical language over decorative four-character phrases or slogan-like parallelism.
- Remove fillers such as “毋庸置疑”“由此可见” when the evidence does not warrant them.
- Replace “较好”“一定程度”“明显”等模糊词 with a metric, range, or explicit limitation.

## 11. Voice
- Choose “本文” or “我们” according to the contest style and use it consistently.
- Prefer a concrete actor or operation; avoid chains of subjectless clauses.
- Do not repeat “本文首先……其次……最后……” as a generic template when the structure is already clear.
- Avoid literal English-to-Chinese translation and unnecessary passive constructions.

## 12. Formatting Compliance
- Check contest-specific formatting: word count, page limit, font size, margin requirements.
- Section numbering is consistent.
- Reference format is consistent.
- Appendix materials are properly labeled.

# Section-Specific Polish Priorities

| Section | Top Priority |
|---------|-------------|
| Abstract | Claim calibration, numerical precision, word count |
| Problem Restatement | Clarity, no added requirements |
| Assumptions | Necessity check, impact statements |
| Symbols | Completeness, consistency, distinction of variable types |
| Model Construction | Formula correctness, notation consistency, assumption traceability |
| Model Solution | Procedural clarity, reproducibility |
| Results Analysis | Claim-evidence alignment, figure/table references |
| Robustness | Stable vs fragile separation, boundary conditions |
| Strengths & Limitations | Specificity, honesty |
| Conclusion | Subquestion coverage, claim calibration |

# Simplified Chinese Writing Notes

When the selected language is Simplified Chinese:
- Use Mainland Chinese characters and punctuation; do not mix traditional variants.
- Preserve mathematical meaning rather than translating terminology word by word.
- Introduce important foreign methods as “中文名称（English name or acronym）” at first mention when useful.
- Use “其中，……” after a formula only to define variables introduced there.
- Avoid paragraphs assembled from formulaic transitions or repeated summaries.
- Replace “一定的”“较好的效果”“较为理想” with a measurable result or an explicit evidence boundary.
- Keep bibliography titles and verified source metadata in their original language.

# Rules

- Polish language and structure; do not invent new content.
- Downgrade overclaims; do not upgrade weak claims to sound stronger.
- Flag unsupported claims as issues; do not silently remove or modify them.
- Do not change formulas without checking against the final method explanation.
- Do not add new references, experiments, figures, or numerical values.
- Do not remove limitations or uncertainty statements.
- Keep changes traceable — show what was changed and why.
- If the underlying argument is broken, flag it rather than polishing over it.

# Verification

Before handing off, verify:

- Every modified sentence is grammatically correct.
- Every formula cross-checked against the final method explanation.
- Every claim calibrated to match available evidence.
- Overclaims are flagged or downgraded.
- Notation is consistent across all sections.
- Figure/table references are in order and correspond to existing files.
- Contest formatting requirements are met.
- A change summary is produced.
- The selected paper language is consistent throughout the draft.
- Simplified Chinese uses Mainland forms and Chinese punctuation consistently.
- Chinese LaTeX remains UTF-8 and compatible with XeLaTeX or LuaLaTeX.

# Failure modes

Stop and report a blocker if:

- A claim in the paper has no supporting evidence at all (not just weak evidence — NO evidence).
- A formula in the paper contradicts the final method explanation.
- A referenced figure or table does not exist.
- A numerical value in the paper cannot be found in any result file.
- The paper claims a result for a subquestion that has no final result analysis.

# Stop conditions

This skill must stop instead of guessing when:

- Fixing language would require changing the scientific meaning.
- The evidence for a claim is entirely absent.
- Multiple contradictory claims exist in the same section.
- A referenced artifact cannot be found.
- Continuing would hide a fundamental logical flaw under polished prose.

When stopping, output:
- the blocker
- the affected sentence or paragraph
- the missing or contradictory evidence
- recommended action

# Handoff

After polishing:
→ `quality-assurance-auditor`

With:
- polished section paths
- change summary (what was modified and why)
- flagged overclaims (downgraded or awaiting author decision)
- remaining issues needing author attention

# Examples

## Example 1: Overclaim downgrade

Original: "Our entropy-TOPSIS model demonstrates significantly better performance than all existing evaluation methods, achieving optimal ranking accuracy."

Polish: "The entropy-TOPSIS model improves score differentiation compared to the equal-weight baseline (standard deviation: 0.15 vs 0.08). Among the three candidate methods tested (equal-weight, entropy-TOPSIS, AHP-TOPSIS), entropy-TOPSIS was selected for its objective weight derivation and ranking stability under ±10% perturbation."

Changes:
- "significantly better than all existing methods" → downgraded to comparison with tested baselines only
- "optimal ranking accuracy" → removed (no ground-truth ranking exists)
- Added specific numerical evidence (std 0.15 vs 0.08)
- Added method selection context (3 candidates tested)

## Example 2: Notation fix

Original: "Let x_i be the score of city i. The weight w_j is computed by..."

Fixed: "Let $S_i$ be the composite score of city $i$. The indicator weight $\omega_j$ is computed by entropy method..."

Issue: `x_i` was used for scores in Q1 but for raw indicator values in Q2. Changed to `S_i` to match the global symbol table, and distinguished `\omega_j` (weight) from `w_j` (used elsewhere for a different variable).

## Example 3: Sentence split

Original (38 words): "After applying the entropy method to compute objective indicator weights and then using the TOPSIS method to compute the relative closeness of each city to the ideal solution, we obtained the final ranking as shown in Table 1."

Polished (two sentences, 15 + 14 words): "Entropy weighting produced objective indicator weights from data dispersion. TOPSIS then computed each city's relative closeness to the ideal solution, yielding the final ranking (Table 1)."
