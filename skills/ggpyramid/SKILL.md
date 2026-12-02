---
name: ggpyramid
description: Draw population pyramids (age-sex pyramids, the back-to-back bar charts of a population by age group and sex) in R with ggpyramid, a ggplot2 extension on CRAN. Use this skill whenever someone wants a population pyramid, an age structure or age-sex chart, or a demographic pyramid in R or ggplot2; wants to compare the age structure of two years, two regions, or a sample against its population; mentions ggpyramid, geom_pyramid(), coord_pyramid(), position_pyramid() or europe_pop; or has code that fakes a pyramid by negating one sex, relabeling the axis with abs(), or calling coord_flip(), even when the package is not named.
---

# Population pyramids with ggpyramid

ggpyramid builds a population pyramid out of ordinary ggplot2 components, so the
result is a normal ggplot object that can be faceted, themed, labeled and extended.
It needs R 4.1 or later and ggplot2 4.0.0 or later. Install it with
`install.packages("ggpyramid")`. Documentation: <https://matanhakim.github.io/ggpyramid/>.

## How the package divides the work

Two components share the job, and almost every mistake comes from mixing up which
one does what.

- **`position_pyramid()` owns correctness.** It is the default position of every
  ggpyramid layer. Inside the plot it makes the values of the left side negative and
  stacks subgroups within each side, away from the center. The data you pass in stays
  positive, and any ggplot2 layer can join the pyramid with `position = "pyramid"`.
- **`coord_pyramid()` owns presentation** for horizontal pyramids. It labels the value
  axis without the minus sign, makes the two halves share one symmetric range, places
  the age axis (left, right, both sides, or in a gap at the center), and chooses which
  side is drawn on the left for every layer at once.

So never negate a column yourself, never write `labels = abs`, and never use
`coord_flip()`. Those are the moves of the hand-made recipe that ggpyramid replaces.
Combined with the package they cancel out: a column negated by hand is negated again
by the position, so both sides land on the right and overlap.

## The basic plot

```r
library(ggplot2)
library(ggpyramid)

ggplot(pop, aes(x = population, y = age, fill = sex)) +
  geom_pyramid(width = 1, color = "white") +
  scale_x_continuous(labels = scales::label_comma()) +
  coord_pyramid() +
  labs(x = NULL, y = NULL, fill = NULL) +
  theme_pyramid()
```

Age goes on `y`, the value on `x`, and the side (usually sex) on `fill`. `width = 1`
makes the bars touch, as in official pyramids, and `color = "white"` separates them.
`europe_pop`, shipped with the package, holds the population of France, Ireland,
Italy and Poland in 2004 and 2024 by five-year age group and sex, and is handy for
examples and quick tests.

## Preparing the data

**Aggregated tables or individual records.** `geom_pyramid()` sums `x` within each
age group and side when `x` is mapped, and counts rows when it is not. A census table
(one row per age group and sex, with a count) maps `x`; survey or administrative
microdata (one row per person) leaves `x` out: `aes(y = age_group, fill = sex)`.
`weight` multiplies either, which is how survey weights go in. Do not pre-aggregate
microdata or pre-compute shares, because the stat does both.

**Age must be in order.** A character column of age groups sorts alphabetically, so
`"10-14"` lands below `"5-9"` and the pyramid is scrambled without any error. Turn it
into a factor ordered by the first number in each label, and print the levels to
check them:

```r
first_age <- as.numeric(regmatches(pop$age, regexpr("[0-9]+", pop$age)))
pop$age <- factor(pop$age, levels = unique(pop$age[order(first_age)]))
levels(pop$age)
```

Labels such as `"Under 5"` or `"<1"` need a manual level order. Single years of age
can stay numeric: a continuous `y` works, with `geom_pyramid(width = 1)`.

**The side variable.** Two values, ideally a factor with readable labels (recode
`1`/`2` or `"M"`/`"F"` if the legend should say Male and Female). Rows with a missing
side are drawn on the right, so filter `NA` out first. A combination that is missing
from the data, such as no men aged 95+, simply has no bar, so there is no need to
complete the table.

## Choosing the left side

The first factor level is drawn on the left, so `Male` goes left when the levels are
`c("Male", "Female")`, which matches Eurostat, the US Census Bureau and most national
statistical offices. To put a side on the left for every layer:

```r
coord_pyramid(left = "Female") +
scale_fill_discrete(breaks = c("Female", "Male"))  # legend order to match
```

`left` takes the value of the side variable (`"F"`, `"Women"`, whatever the data
holds). The legend keeps its own order, hence the `breaks`. A single layer can
override the plot with `position_pyramid(left = ...)`. Without `coord_pyramid()`, as
in a vertical pyramid, reorder the factor levels instead.

## Counts or shares

`denominator = "total"` shows each bar as a share of everyone in the panel, and
`denominator = "side"` as a share of its own side. Shares make populations of
different sizes comparable, and every facet panel gets its own denominator. Give
every layer in the plot the same `denominator` (bars, labels and outline), or they
end up on different scales. Format the axis as percentages with
`scale_x_continuous(labels = scales::label_percent())`; `coord_pyramid()` applies
the labels to the absolute values. If the data already holds percentages, map them
to `x` and leave `denominator` unset.

## The axes

```r
coord_pyramid(age_axis = "center")           # labels in a gap between the halves
coord_pyramid(age_axis = "both", gap = 0.08) # labels on both outer sides
```

`age_axis` is `"left"` (default), `"right"`, `"both"`, `"center"` or `"none"`
(the British `"centre"` is accepted too). `gap`
is the width of the empty strip between the halves as a share of the panel (`0.12`
by default for `"center"`, `0` otherwise); widen it for long labels such as
`"85 and over"`. Center labels are styled by the `axis.text.y.left` theme element.

The labels lose their sign, but the plot's values keep it. Anything you set by hand
on the left side is therefore negative:

```r
geom_vline(xintercept = c(-1e6, 1e6), linetype = "dashed")
coord_pyramid(xlim = c(-3e6, 3e6))                       # zoom, both sides
scale_x_continuous(breaks = scales::breaks_width(1e6))   # breaks on both sides
```

Fixed breaks such as `breaks = c(0, 1e6, 2e6)` leave the left side unlabeled;
include the negative values or use a breaks function. Each half gets roughly half
the usual number of breaks, so small values (single-year shares of a fraction of a
percent) can end up with a single tick per side; ask for more with
`breaks = scales::breaks_extended(n = 8)` or a round `breaks_width()`. With a fixed
`label_percent(accuracy = 1)`, a break at 2.5% prints as "2%", so match the
accuracy to the breaks or leave `accuracy` unset. To make room for labels at the
bar ends, add `expand = expansion(mult = 0.15)` to the same `scale_x_continuous()`
call. A plot takes one x scale, and a second one replaces the first, so put
`labels`, `breaks` and `expand` together.

Adding another coordinate system, such as `coord_cartesian(xlim = ...)`, replaces
`coord_pyramid()`. The bars stay correct but the left labels turn negative. Zoom with
`coord_pyramid(xlim = ...)` instead, or, when another coordinate system is really
needed, label the axis with `scale_x_pyramid()`.

## Layers

**Labels.** `geom_pyramid_text()` writes each bar's value at its end, aggregating the
data exactly as the bars do:

```r
geom_pyramid(denominator = "side") +
geom_pyramid_text(
  denominator = "side",
  labels = scales::label_percent(accuracy = 0.1),
  place = "outside",   # or "inside", with color = "white"
  size = 2.6
) +
scale_x_continuous(labels = scales::label_percent(), expand = expansion(mult = 0.15))
```

`padding` sets the distance from the bar end in millimetres. The justification is
set by `place` and mirrored on the left side, so a mapped or fixed `hjust` is
replaced.

**Comparing two populations.** `geom_pyramid_outline()` draws a second population as
a stepped outline over the bars, one line per side, using the same aggregation and
`denominator` as the bars:

```r
italy <- subset(europe_pop, country == "Italy")

ggplot(italy, aes(x = population, y = age, fill = sex)) +
  geom_pyramid(data = ~ subset(.x, year == 2024), width = 1, alpha = 0.8) +
  geom_pyramid_outline(data = ~ subset(.x, year == 2004), linewidth = 0.6) +
  coord_pyramid(age_axis = "center") +
  labs(fill = "2024", caption = "The outline shows 2004.") +
  theme_pyramid()
```

Each layer takes its own `data`, so the outline can be a different year, a region
against the whole country, or a published population against a survey sample drawn
as records. Map a constant such as `aes(linetype = "2004")` on the outline to give it
a legend entry. Its default position is `position_pyramid(stack = FALSE)`; keep
`stack = FALSE` if you pass a position, so the line follows the side totals.

**Subgroups within each side.** When `fill` should show something other than the
side, map the side explicitly. Subgroups then stack within each side:

```r
ggplot(pop, aes(x = population, y = age, fill = region, side = sex)) +
  geom_pyramid(width = 1) +
  annotate(
    "text", x = c(-Inf, Inf), y = Inf, label = c("Men", "Women"),
    hjust = c(-0.2, 1.2), vjust = 1.5, fontface = "bold"
  ) +
  coord_pyramid(age_axis = "center")
```

The legend now describes the subgroups, so nothing says which side is which. The
`annotate()` call above writes a title in the top corner of each half; `-Inf` and
`Inf` place it at the panel edges whatever the data range, with no need to compute
positions from the data. Put the left side's label first.

**Any other geom.** Points, columns, text or error bars land on the correct side with
`position = "pyramid"`; use `position_pyramid(stack = FALSE)` for overlays that should
not stack. The side comes from `side`, else `fill`, else `color`.

```r
geom_point(data = earlier, aes(color = sex), position = "pyramid")
```

**Facets** work as usual (`facet_wrap(vars(country))`, `facet_grid(year ~ country)`),
with one pyramid per panel.

**Vertical pyramids** put age on `x`. `coord_pyramid()` is for horizontal pyramids
only, so label the value axis with `scale_y_pyramid()` and use
`theme_pyramid(flipped = TRUE)`:

```r
ggplot(pop, aes(x = age, y = population, fill = sex)) +
  geom_pyramid() +
  scale_y_pyramid(labels = scales::label_comma()) +
  theme_pyramid(flipped = TRUE)
```

**Theme.** `theme_pyramid()` is `theme_minimal()` without the grid lines along the
bars and with the legend on top. It takes `base_size` and `base_family`, and any
`theme()` call can follow it.

## Name clash with ggstats

ggstats also exports `geom_pyramid()` and `geom_pyramid_text()`, with a different
design: its side comes from each category's position in a diverging stack and its
bars are proportions by default. Whichever package is attached last masks the other.
If both are loaded, call `ggpyramid::geom_pyramid()` and
`ggpyramid::geom_pyramid_text()` explicitly, or attach ggpyramid last. If a user's
code already uses ggstats deliberately, keep it unless they ask to switch.

## Migrating existing code

From the hand-made recipe:

```r
# Before
pop$population[pop$sex == "Male"] <- -pop$population[pop$sex == "Male"]
ggplot(pop, aes(x = age, y = population, fill = sex)) +
  geom_col() +
  scale_y_continuous(labels = abs, limits = c(-max_pop, max_pop)) +
  coord_flip()

# After
ggplot(pop, aes(x = population, y = age, fill = sex)) +
  geom_pyramid() +
  coord_pyramid()
```

Remove the negation from the data, any `abs()` inside labels, the hand-computed
limits and `coord_flip()`, and swap the `x` and `y` mappings so age is on `y`.

From `apyramid::age_pyramid(df, age_group = "age", split_by = "sex", count = "n")`:
`ggplot(df, aes(x = n, y = age, fill = sex)) + geom_pyramid() + coord_pyramid()`.
`proportional = TRUE` becomes `denominator = "total"`, `stack_by = "group"` becomes
`aes(fill = group, side = sex)`, and omitting `count` (individual records) means
leaving `x` unmapped.

From `ggstats::geom_pyramid(aes(y = age, fill = sex, weight = n))`, which shows shares
of the total: `ggpyramid::geom_pyramid(aes(x = n, y = age, fill = sex), denominator =
"total") + coord_pyramid()`. `label_percent_abs()` becomes
`scale_x_continuous(labels = scales::label_percent())`, and `symmetric_limits()` is
already the default of `coord_pyramid()`.

## Checking the result

Render the plot and look at it before reporting back: the youngest group should be at
the bottom, the intended side on the left, and the axis labels without minus signs.
To check numerically, `ggplot_build(p)$data[[1]]` shows negative `xmin` for rows on
the left side, and `levels()` of the age column confirms the order.
