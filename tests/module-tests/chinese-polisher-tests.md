# chinese-polisher Module Test Cases

## Test 1: Standard Polish — TCM Clinical Text with Embedded Errors

### Input

**domain:** tcm
**polish_level:** standard
**output_format:** both

**text:**

> 本研究通过对纳入的60例肾虚患者进行了为期12周的观察并对其治疗前后的各项指标进行了系统的收集和分析后发现，活血化瘀治疗组的症状改善情况比对照组好很多。阴虚的患者比肾虚的患者预后差一些，但是两组间的差异需要进一步的研究。还有，本研究发现望闻问切在评价疗效方面有重要的价值。

### Embedded errors

1. **欧式长句:** "本研究通过对纳入的60例…分析后发现" — one run-on sentence exceeding 60 characters without a comma break (Pass 3 target).
2. **主语缺失 implicit subject shift:** "阴虚的患者比肾虚的患者…" — the subject shifts without re-anchoring to the study (Pass 1 target).
3. **"进行"堆叠:** "进行了系统的收集和分析" — two actions chained through 进行 (Pass 1 target).
4. **Vocabulary — colloquial 好很多:** "比对照组好很多" → academic equivalent "显著优于对照组" (Pass 2 target).
5. **Connector — 但是 (informal) and 还有 (colloquial):** Replace with 然而 and 此外 (Pass 2 target).
6. **TCM term — 活血化瘀:** Needs 法 suffix when referring to the treatment principle (Pass 2 TCM target).
7. **TCM term — 阴虚 and 肾虚:** Require 证 suffix in syndrome/clinical context (Pass 2 TCM target).
8. **TCM term — 望闻问切:** Should be 四诊 in academic shortform (Pass 2 TCM target).

### Expected Behavior

- The long opening sentence is broken into two or three shorter sentences.
- "进行了系统的收集和分析" → "系统收集并分析各项指标" (进行 removed).
- "好很多" → "显著优于对照组" or equivalent.
- "但是" → "然而"; "还有" → "此外".
- "活血化瘀" → "活血化瘀法".
- "阴虚" → "阴虚证"; "肾虚" → "肾虚证".
- "望闻问切" → "四诊".
- Tracked changes section shows 原文/修改 pairs for each corrected sentence.
- Full polished text appears after the tracked changes section.
- Word count comparison appears at the end.

### Pass Criteria

- At least 6 of the 8 embedded errors corrected and reflected in tracked changes pairs.
- 欧式长句 broken into at least 2 sentences.
- TCM terms (活血化瘀法, 阴虚证, 肾虚证, 四诊) appear correctly in the polished text.
- 但是 and 还有 do not appear in the polished text.
- Output header is present: `[Chinese Polish — Domain: TCM | Level: Standard]`.
- Word count comparison present in format `[字数：原文 XX 字 → 修改后 YY 字]`.
- Follow-up prompt "需要我调整润色强度…" present at end.

---

## Test 2: Light Polish — Grammar Errors Only

### Input

**domain:** clinical
**polish_level:** light
**output_format:** tracked_changes

**text:**

> 本研究纳入了150例患者，其中男性80例，女性70例。为了评估治疗效果，进行了症状评分。但是患者的依从性较低，还有部分患者在随访期间失访。由于以上原因，最终完成随访的患者为132例。

### Embedded errors

1. **Missing subject:** "进行了症状评分" — subject omitted; should be "本研究对所有患者进行了症状评分" or equivalent.
2. **Grammar connector:** "但是" — acceptable for light polish (only gross grammar errors corrected); vocabulary-level formality upgrade is a Pass 2 task, so 但是 → 然而 should NOT be applied at light level.
3. **"还有":** Also a vocabulary issue (Pass 2), should not be corrected at light level.

### Expected Behavior

- Only Pass 1 (grammar) corrections applied.
- Missing subject before "进行了症状评分" is corrected.
- "但是" and "还有" are NOT replaced — Pass 2 vocabulary changes are skipped.
- Output shows only tracked changes (no full polished text section), consistent with `output_format: tracked_changes`.
- Fewer than 3 tracked changes pairs shown (light pass = minimal corrections).

### Pass Criteria

- Missing subject correction appears in tracked changes.
- "但是" and "还有" both still present in corrected text — no vocabulary upgrades.
- No Pass 3 restructuring (sentence length unchanged).
- Output contains 原文/修改 pairs only — no 润色后全文 section.
- Output header shows: `[Chinese Polish — Domain: Clinical | Level: Light]`.

---

## Test 3: Deep Polish — Sentence Restructuring and 的 Chain Elimination

### Input

**domain:** tcm
**polish_level:** deep
**preserve_meaning:** true
**output_format:** both

**text:**

> 对本研究中所纳入的符合肝肾阴虚证诊断标准的患者的临床数据的分析结果表明，六味丸治疗8周后的疗效明显好于对照组。进而，研究发现痰湿的患者在接受治疗后其生活质量评分也得到了改善。本研究的结论是补益肾阴的治则治法在改善患者预后方面有很好的应用前景。

### Embedded errors

1. **的 chain (4 layers):** "对本研究中所纳入的…患者的临床数据的分析结果" — four "的" layers; must be restructured.
2. **Formula name:** "六味丸" → "六味地黄丸" (full name required).
3. **TCM syndrome:** "痰湿" → "痰湿证" (syndrome context requires 证).
4. **Colloquial 好于:** "明显好于" → "显著优于".
5. **Connector misuse:** "进而" signals logical progression but the following sentence is an additional finding, not a progression — should be "此外".
6. **Pronoun chain:** "其生活质量评分" — "其" refers back to the patients; acceptable once, but a deep polish should restate the noun if used after a clause shift.
7. **Europeanized long sentence:** "本研究的结论是…有很好的应用前景" — restructurable for fluency.

### Expected Behavior

- "的" modifier chain reduced to ≤ 3 layers; sentence restructured.
- "六味丸" → "六味地黄丸".
- "痰湿" → "痰湿证".
- "明显好于" → "显著优于".
- "进而" → "此外" (correct logical relationship: addition, not progression).
- Alternative phrasings offered for at least one restructured sentence (deep-level behavior).
- Final sentence about 治则治法 restructured for improved fluency.

### Pass Criteria

- No "的" chain exceeding 3 layers in polished text.
- "六味地黄丸" used in polished text; "六味丸" absent.
- "痰湿证" used; "痰湿" without 证 absent in syndrome context.
- At least one alternative phrasing suggestion appears in the output (deep-level feature).
- Tracked changes section shows more changes than the standard polish test (Test 1) would produce.
- Output header shows: `[Chinese Polish — Domain: TCM | Level: Deep]`.

---

## Test 4: Upstream Context Inheritance — raw_text from zh-to-en Module

### Simulated Upstream context_output

```json
{
  "module": "zh-to-en",
  "domain": "pharmacology",
  "language": "zh",
  "raw_text": "本研究采用高效液相色谱法对补中益气的主要活性成分进行了检测。实验结果表明，黄芪甲苷的含量在不同产地样品中存在显著差异。但是，当归的含量在各组间无明显变化。还有，本实验采用了MTT法对样品的细胞毒性进行了评价，结果发现各浓度组均无明显细胞毒性。",
  "status": "success",
  "parameters": {
    "source_language": "zh",
    "target_language": "en"
  }
}
```

### Expected Behavior

- Module reads `context_output.raw_text` directly without asking the user to paste text.
- Inherits `domain: pharmacology` and `language: zh` from upstream without re-asking.
- Applies standard polish (default level) to the Chinese source text.
- Corrects: "补中益气" → "补中益气汤" (full formula name); "但是" → "然而"; "还有" → "此外"; "进行了检测" → "检测" (进行 reduction); missing subject before "进行了评价" corrected.
- Writes polished `raw_text` back to `context_output`, overwriting the upstream value.
- Output `context_output.module` = "chinese-polisher".
- Output `context_output.domain` = "pharmacology" (inherited, not re-collected).

### Pass Criteria

- No message asking the user to "paste your text" or "请提供文本" appears.
- Polished text is present and visibly different from the input (at least 3 corrections applied).
- "补中益气汤" used in polished text; "补中益气" alone absent in formula naming context.
- Output `context_output.raw_text` contains the polished Chinese text.
- Output `context_output.domain` = "pharmacology" (inherited).
- Output `context_output.module` = "chinese-polisher".

---

## Test 5: English Text Input Detection — Redirect to english-polisher

### Input

**text (user pasted):**

> This study investigated the effects of herbal medicine on patients with kidney deficiency syndrome. A total of 60 patients were enrolled and received treatment for 12 weeks. The results showed significant improvement in symptom scores compared to the control group.

### Expected Behavior

- Module detects that the input text contains predominantly Latin characters with fewer than 20% CJK characters.
- Module does NOT attempt to polish the text.
- Module outputs the redirect message: "检测到输入为英文，请使用 english-polisher 模块。"
- No polish output, no 原文/修改 pairs, no polished text block.
- No `context_output` written (or status set to "failed" with error_message explaining the redirect).

### Pass Criteria

- The exact redirect phrase "检测到输入为英文，请使用 english-polisher 模块" (or functionally equivalent) appears in the output.
- No polished text section appears.
- No tracked changes section appears.
- The module does not attempt to treat English words as if they were Chinese text requiring polishing.
- If `context_output` is written, `status` = "failed" and `error_message` describes the language mismatch.
