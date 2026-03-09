# Color Palettes

This file defines the four named color palettes available in data-visualizer, with hex values, ggplot2 application code, and accessibility rules for publication-ready figures. Select the palette that matches your `color_scheme` parameter; the module applies it automatically via `scale_color_manual()` or `scale_fill_manual()`.

---

## Palette 1 — default (NPG, Nature Publishing Group)

Eight high-saturation colors used by Nature portfolio journals and the `ggsci` package.

```r
npg_colors <- c("#E64B35", "#4DBBD5", "#00A087", "#3C5488",
                "#F39B7F", "#8491B4", "#91D1C2", "#DC0000")

# Apply in ggplot2:
scale_color_manual(values = npg_colors)
scale_fill_manual(values  = npg_colors)

# Or use ggsci shorthand:
library(ggsci)
scale_color_npg()
scale_fill_npg()
```

---

## Palette 2 — colorblind_safe (Wong 2011, 8 colors)

Eight colors optimized for the three most common forms of color vision deficiency (deuteranopia, protanopia, tritanopia). Recommended for all manuscripts unless journal requires grayscale.

```r
cb_colors <- c("#000000", "#E69F00", "#56B4E9", "#009E73",
               "#F0E442", "#0072B2", "#D55E00", "#CC79A7")
# Source: Wong, B. (2011). Points of view: Color blindness. Nature Methods, 8, 441.

scale_color_manual(values = cb_colors)
scale_fill_manual(values  = cb_colors)
```

---

## Palette 3 — tcm_palette (earthy tones for TCM network pharmacology)

Eight warm earth tones suited to TCM compound-target-pathway network figures and presentations with traditional Chinese medicine aesthetics. Avoid yellow (#DAA520) for small points or thin lines.

```r
tcm_colors <- c("#8B4513", "#D2691E", "#DAA520", "#6B8E23",
                "#2E8B57", "#4682B4", "#708090", "#8B008B")
# Rationale: warm earth tones evoke traditional Chinese medicine aesthetics;
# contrast well on white backgrounds in network node visualizations.

scale_color_manual(values = tcm_colors)
scale_fill_manual(values  = tcm_colors)
```

---

## Palette 4 — journal_bw (grayscale for black-and-white journals)

Six grayscale values for journals that require or strongly prefer monochrome figures. Supplement with shape (`shape` aesthetic) or line type (`linetype`) to distinguish groups, because grayscale alone often fails the 3:1 contrast requirement for more than three groups.

```r
bw_colors <- c("#000000", "#404040", "#808080", "#BFBFBF",
               "#E0E0E0", "#FFFFFF")

scale_color_manual(values = bw_colors)
scale_fill_manual(values  = bw_colors)

# Recommended: pair with distinct shapes
scale_shape_manual(values = c(16, 17, 15, 3, 7, 8))
```

---

## Applying Palettes in ggplot2

```r
# Discrete color (points, lines, text)
scale_color_manual(values = npg_colors)

# Discrete fill (bars, boxes, violins, tiles)
scale_fill_manual(values = npg_colors)

# ggsci journal palettes (install.packages("ggsci")):
library(ggsci)
scale_color_npg()     # Nature Publishing Group
scale_color_lancet()  # Lancet
scale_color_jama()    # JAMA
scale_color_nejm()    # New England Journal of Medicine
```

---

## Color Accessibility Rules

- Never use red + green as the only distinguishing pair — red-green deficiency affects approximately 8% of males and 0.5% of females.
- Minimum contrast ratio for printed figures: 3:1 (WCAG AA standard).
- Test your figure under simulated color vision deficiency using the `colorblindr` package:

```r
library(colorblindr)
cvd_grid(p)  # renders p under four CVD types: deutan, protan, tritan, desaturated
```

---

## Sequential Palettes for Continuous Data

Use these for heatmaps, density plots, or any continuous color mapping.

| Use case | Direction | R code |
|---|---|---|
| Diverging (up/down expression) | Blue — White — Red | `colorRampPalette(c("#4575B4", "white", "#D73027"))(100)` |
| Sequential (expression level) | White — Red | `colorRampPalette(c("white", "#D73027"))(100)` |
| Sequential (methylation beta) | Blue — Yellow | `colorRampPalette(c("#313695", "#FFFFBF"))(100)` |
| Sequential (p-value intensity) | White — Purple | `colorRampPalette(c("white", "#7B2D8B"))(100)` |

For `pheatmap`, pass the palette directly to the `color` argument:

```r
pheatmap(mat, color = colorRampPalette(c("#4575B4", "white", "#D73027"))(100))
```
