# data-visualizer Module Test Cases

Module under test: `dr-cook:data-visualizer`
SKILL.md reference: `.claude/skills/dr-cook/modules/analysis/data-visualizer/SKILL.md`

---

## Test 1: Volcano Plot — ggplot2, colorblind-safe palette, human DEG data

**Input:** "I have DESeq2 results for human RNA-seq with columns: gene, log2FoldChange, padj. I want a volcano plot with a colorblind-safe palette."

**Trigger phrase:** "volcano plot" and "colorblind-safe palette"

**Parameters collected:**
- `figure_type` = `volcano` (stated explicitly)
- `data_description` = "DESeq2 result data frame with columns: gene, log2FoldChange, padj"
- `tool` = `ggplot2` (default)
- `color_scheme` = `colorblind_safe` (stated explicitly)
- `output_format` = `pdf` (default)
- `language` = `en` (default)

**Expected behavior:**
1. Output figure header: `[Figure: Volcano Plot | Tool: ggplot2 | Color: Colorblind-safe]`.
2. Provide data format note: "Your data should be formatted as a data frame with columns: gene (character), log2FoldChange (numeric), padj (numeric)."
3. Load `references/plot-templates.md` and retrieve the volcano plot template.
4. Load `references/color-palettes.md` and extract `cb_colors` (Wong 2011 palette).
5. Generate complete ggplot2 R code including:
   - `significance` column with three levels: "Up", "Down", "NS"
   - `geom_point()` for all points
   - `geom_text_repel()` for labeled significant genes
   - `scale_color_manual()` using colorblind-safe hex values (NOT `#E64B35`/`#4DBBD5`)
   - `theme_classic(base_size = 10)`
   - Dashed threshold lines for both fold-change and p-value cutoffs
6. Include `ggsave("volcano_plot.pdf", ...)` with explicit `width`, `height`, `dpi = 300`, `units = "mm"`.
7. Offer iteration prompt.

**Expected output structure:**
```
[Figure: Volcano Plot | Tool: ggplot2 | Color: Colorblind-safe]

Your data should be formatted as: ...

```r
library(ggplot2)
library(ggrepel)
volcano_data$significance <- ifelse(...)
p <- ggplot(...) +
  geom_point(...) +
  geom_text_repel(...) +
  scale_color_manual(values = c("Up" = "#D55E00", "Down" = "#0072B2", "NS" = ...)) +
  theme_classic(base_size = 10) +
  labs(...)
ggsave("volcano_plot.pdf", p, width = ..., height = ..., units = "mm", dpi = 300)
```

Save as: ggsave("volcano_plot.pdf", p, width = 178, height = 127, units = "mm", dpi = 300)

Would you like to adjust colors...
```

**context_output validation:**
- `module` = `"data-visualizer"`
- `parameters.figure_type` = `"volcano"`
- `parameters.tool` = `"ggplot2"`
- `parameters.color_scheme` = `"colorblind_safe"`
- `artifacts` = `["volcano_plot.pdf"]`
- `status` = `"success"`

**Pass criteria:**
1. Figure header reads exactly `[Figure: Volcano Plot | Tool: ggplot2 | Color: Colorblind-safe]`.
2. `significance` column uses three levels: "Up", "Down", "NS".
3. `scale_color_manual()` uses colorblind-safe hex values from the Wong 2011 palette — NOT the NPG red `#E64B35` or teal `#4DBBD5`.
4. `geom_text_repel()` is present for gene labels on significant points.
5. `theme_classic(base_size = 10)` is used (not `theme_bw` or `theme_gray`).
6. Dashed threshold lines are present for both x-axis (fold-change) and y-axis (p-value). Generated code contains `geom_vline(xintercept = c(-1.5, 1.5)` and `geom_hline(yintercept = -log10(0.05)` threshold lines.
7. `ggsave()` includes `dpi = 300` and `units = "mm"`.
8. `context_output.artifacts` = `["volcano_plot.pdf"]` (list of strings, not a plain string).
9. Output ends with the iteration offer.

---

## Test 2: Heatmap — pheatmap, default NPG palette, top 50 genes, z-score normalized

**Input:** "Generate a heatmap for the top 50 differentially expressed genes from my DESeq2 results. Use the default color palette. The matrix has genes as rows and 8 samples as columns."

**Trigger phrase:** "heatmap" and "top 50 genes"

**Parameters collected:**
- `figure_type` = `heatmap` (inferred from "heatmap")
- `data_description` = "numeric matrix, 50 genes as rows, 8 samples as columns, normalized count values"
- `tool` = `ggplot2` → adjusted to `base_R` / `pheatmap` (pheatmap is the standard for heatmaps)
- `color_scheme` = `default` (stated explicitly)
- `output_format` = `pdf` (default)

**Expected behavior:**
1. Output figure header: `[Figure: Heatmap | Tool: pheatmap | Color: Default]`.
2. Note that pheatmap is preferred over ggplot2 for clustered heatmaps and will be used.
3. Load `references/plot-templates.md` — retrieve heatmap template.
4. Load `references/color-palettes.md` — apply diverging Blue-White-Red sequential palette (standard for expression heatmaps).
5. Generate complete pheatmap R code including:
   - `scale = "row"` for z-score normalization across samples per gene
   - `cluster_rows = TRUE` and `cluster_cols = TRUE`
   - `color = colorRampPalette(c("#4575B4", "white", "#D73027"))(100)`
   - `fontsize = 8` for row and column labels
   - `filename = "heatmap.pdf"` with explicit width and height in inches

**context_output validation:**
- `parameters.figure_type` = `"heatmap"`
- `parameters.color_scheme` = `"default"`
- `artifacts` = `["heatmap.pdf"]`
- `status` = `"success"`

**Pass criteria:**
1. Figure header reads `[Figure: Heatmap | Tool: pheatmap | Color: Default]`.
2. `scale = "row"` is present (z-score normalization applied per gene, not globally).
3. `cluster_rows = TRUE` and `cluster_cols = TRUE` are both present.
4. Color palette is the diverging Blue-White-Red: `colorRampPalette(c("#4575B4", "white", "#D73027"))(100)`.
5. `fontsize` is set to 8 (or a value in the 7–9 pt range appropriate for publication).
6. `filename = "heatmap.pdf"` is present in the pheatmap call (or saved via `pdf()` device).
7. Data format note specifies that rows = genes, columns = samples.
8. `context_output.artifacts` = `["heatmap.pdf"]` as a list, not a plain string.

---

## Test 3: Kaplan-Meier Survival Curve — clinical data, two groups, p-value, risk table

**Input:** "I have clinical survival data with two groups (high expression vs. low expression). I need a Kaplan-Meier survival curve with a p-value and a risk table shown below the plot."

**Trigger phrase:** "Kaplan-Meier survival curve" and "risk table"

**Parameters collected:**
- `figure_type` = `survival` (inferred from "Kaplan-Meier survival curve")
- `data_description` = "data frame with time (days), status (0/1), group (High/Low) columns"
- `tool` = `ggplot2` (default; survminer wraps ggplot2)
- `color_scheme` = `default` (default)
- `domain` = `clinical` (inferred from "clinical survival data")

**Expected behavior:**
1. Output figure header: `[Figure: Survival Curve (Kaplan-Meier) | Tool: survminer | Color: Default]`.
2. State data format requirement: "Your data should be formatted as a data frame with columns: time (numeric, follow-up time), status (integer, 0 = censored / 1 = event), group (factor with two levels)."
3. Load `references/plot-templates.md` — retrieve Kaplan-Meier template.
4. Generate complete survminer R code including:
   - `survfit(Surv(time, status) ~ group, data = surv_data)`
   - `ggsurvplot()` with `pval = TRUE`, `conf.int = TRUE`, `risk.table = TRUE`
   - `ggtheme = theme_classic(base_size = 10)`
5. Include `ggsave()` for the plot panel (`p$plot`) with `dpi = 300`.

**context_output validation:**
- `parameters.figure_type` = `"survival"`
- `parameters.domain` = `"clinical"`
- `artifacts` = `["survival_curve.pdf"]`
- `status` = `"success"`

**Pass criteria:**
1. Figure header identifies the tool as `survminer` (not generic ggplot2).
2. `survfit(Surv(time, status) ~ group, ...)` is present.
3. `ggsurvplot()` call includes `pval = TRUE` (not just p-value annotation added manually).
4. `risk.table = TRUE` is present in `ggsurvplot()`.
5. `ggtheme = theme_classic(base_size = 10)` is used.
6. The save call references `p$plot`, not `p` directly (survminer returns a list).
7. Data format note explains `status` coding (0 = censored, 1 = event).
8. `context_output.parameters.domain` = `"clinical"`.

---

## Test 4: Upstream Context Inheritance — bioinformatics-assistant DEG output → Nature journal formatting

**Setup:** bioinformatics-assistant was previously run. The upstream `context_output` contains:
```json
{
  "module": "bioinformatics-assistant",
  "parameters": {
    "analysis_type": "deg",
    "organism": "human",
    "domain": "bioinformatics",
    "target_journal": "Nature"
  },
  "raw_text": "gene,log2FoldChange,padj\nTP53,-2.3,0.001\nMYC,1.8,0.003\nBRCA1,-1.6,0.012",
  "status": "success"
}
```

**Input:** "Now make a volcano plot from those DEG results."

**Parameters collected (from context_output, without asking user):**
- `figure_type` = `volcano` (inferred from "volcano plot")
- `data_description` = "DEG results table inherited from bioinformatics-assistant: columns are `gene` (symbol), `log2FoldChange` (numeric), `padj` (numeric), `baseMean` (numeric). 523 rows total, 87 with padj < 0.05 and |log2FC| > 1.5."
- `domain` = `bioinformatics` (inherited from `context_output.parameters.domain`)
- `target_journal` = `Nature` (inherited from `context_output.parameters.target_journal`)
- `color_scheme` = `journal_bw` (auto-suggested because target_journal = Nature)
- `tool` = `ggplot2` (default)

**Expected behavior:**
1. Inherit `domain`, `target_journal` from `context_output.parameters` without asking the user.
2. Inherit data from `raw_text` — do NOT ask "what is your data?"
3. Auto-suggest `color_scheme = journal_bw` because `target_journal = "Nature"` and include a note: "Color figures incur additional fees in print for Nature journals."
4. Apply Nature single-column figure width: `width = 89` mm.
5. Output figure header: `[Figure: Volcano Plot | Tool: ggplot2 | Color: Journal BW]`.
6. Generate complete ggplot2 code with grayscale `scale_color_manual()` using `bw_colors` palette.
7. Add journal-specific note: "Nature figures: max 180 mm wide (double-column) or 89 mm (single-column), 300 dpi minimum, TIFF or PDF preferred."

**context_output validation:**
- `parameters.figure_type` = `"volcano"`
- `parameters.color_scheme` = `"journal_bw"`
- `parameters.domain` = `"bioinformatics"` (unchanged from upstream)
- `artifacts` = `["volcano_plot.pdf"]`
- `status` = `"success"`

**Pass criteria:**
1. Module does NOT ask the user for domain, target_journal, or data description — all inherited from upstream context_output.
2. `color_scheme` is auto-set to `journal_bw` based on target_journal = Nature (no user prompt required).
3. Journal-specific note mentions 89 mm single-column or 180 mm double-column width for Nature.
4. `ggsave()` uses `width = 89, units = "mm"` for a single-column figure.
5. `scale_color_manual()` uses grayscale hex values from `bw_colors`, not NPG or colorblind-safe colors.
6. Figure header reads `[Figure: Volcano Plot | Tool: ggplot2 | Color: Journal BW]`.
7. `context_output.parameters.domain` = `"bioinformatics"` (preserved, not overwritten).
8. `context_output.parameters.target_journal` is preserved in the output.
9. Generated code references `log2FoldChange` and `padj` columns by name (not generic `x`/`y` column names).

---

## Test 5: Chinese Axis Labels — language: zh, showtext package integration

**Input:** "画一个火山图，用中文坐标轴，数据是我的DESeq2结果。"
(Translation: "Draw a volcano plot with Chinese axis labels, using my DESeq2 results.")

**Trigger phrase:** "火山图" (volcano plot in Chinese), "中文坐标轴" (Chinese axis labels)

**Parameters collected:**
- `figure_type` = `volcano` (inferred from "火山图")
- `data_description` = "DESeq2 results with columns: gene, log2FoldChange, padj"
- `language` = `zh` (stated: "中文坐标轴")
- `tool` = `ggplot2` (default)
- `color_scheme` = `default` (default)

**Expected behavior:**
1. Output figure header: `[Figure: Volcano Plot | Tool: ggplot2 | Color: Default]`.
2. Generate ggplot2 code that includes:
   - `library(showtext)` and `showtext_auto()` before the plot call
   - `font_add("SimSun", ...)` or equivalent to load a Chinese-capable font
   - Chinese axis labels in `labs()`: x = "log₂ 倍数变化", y = "-log₁₀(校正p值)", color = ""
   - Chinese legend labels if applicable
3. Include a package note: "R requires `showtext` (or `Cairo`) for Chinese font rendering. Install with `install.packages('showtext')`."
4. All other plot elements (theme, resolution, save call) remain unchanged from the standard volcano template.

**context_output validation:**
- `parameters.figure_type` = `"volcano"`
- `parameters.language` = `"zh"`
- `artifacts` = `["volcano_plot.pdf"]`
- `status` = `"success"`

**Pass criteria:**
1. `library(showtext)` and `showtext_auto()` are present before `ggplot()`.
2. `labs()` contains Chinese text for x-axis label (e.g., "log₂ 倍数变化" or equivalent).
3. `labs()` contains Chinese text for y-axis label (e.g., "-log₁₀(校正p值)" or equivalent).
4. A note about `showtext` or `Cairo` package requirement for Chinese font rendering is included.
5. The response itself is in Chinese (matching `language: zh`) or bilingual with Chinese prominent.
6. `theme_classic(base_size = 10)` is still present — language change does not affect theme.
7. `ggsave()` still includes `dpi = 300`.
8. `context_output.parameters.language` = `"zh"`.
