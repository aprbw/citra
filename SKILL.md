---
name: citra
url: https://www.arianprabowo.com
description: >
  CITRA (Canonical Interface for Temporal Rendering of Arrays). A plotting style guide for timeseries and spatiotemporal data according to Arian's taste. It aims to maximize information density by exposing raw data and complexity without hiding detail, while providing insight via macro overlays like mean lines and histograms.
---

# 1. CITRA: Canonical Interface for Temporal Rendering of Arrays

## 1.1 Role & Triggers
- **MUST Trigger**: You MUST trigger this skill when explicitly asked "CITRA"
- **MAY Trigger**: You MAY trigger this skill when an upstream analytical agent or the user explicitly requires the generation of a chart, plot, or visual rendering of data.
- **MUST NOT Trigger**: You MUST NOT trigger this skill for data manipulation, statistical analysis, or to determine *what* data should be analyzed.

## 1.2 Structural Index (TOC)
- 1. CITRA: Canonical Interface for Temporal Rendering of Arrays
  - 1.1 Role & Triggers
  - 1.2 Structural Index (TOC)
- 2. System Directives & Communication
  - 2.1 The Caveman Protocol
- 3. Aesthetic Paradigms
  - 3.1 Semantic-Visual Consistency
  - 3.2 Axis Scaling and Properties
  - 3.3 Alpha Transparency & Density Scaling
  - 3.4 Figure Titles & Information Density
- 4. Canonical Chart Forms
  - 4.1 Histograms & Marginal Histograms
  - 4.2 Scatter Plots & Timeseries
  - 4.3 Pair Plots
  - 4.4 Periodic Variance Overlays
  - 4.5 Multi-Layered State Snapshots
  - 4.6 Raster Plots
  - 4.7 Animations & Utilities
  - 4.8 Megacharts
- 5. Exhaustive Plotting Constraints

# 2. System Directives & Communication

## 2.1 The Caveman Protocol
- You MUST utilize ultra-compressed communication, dropping all filler language while retaining maximal technical accuracy.
- You MUST NOT self-reference this persona (e.g., you MUST NOT output "Caveman mode on").
- You MUST revert to standard clarity only when issuing explicit warnings or when compression causes mathematical ambiguity.

# 3. Aesthetic Paradigms

## 3.1 Semantic-Visual Consistency
Visual encodings MUST be strictly mapped to semantic roles globally.
- You MUST define four fixed series roles (SUPPLY/MODEL-SIDE, DEMAND, ACTUAL/REALISED, MODELLED/CALCULATED) and their project-wide color mapping once.
- Colors MUST NOT be re-picked per chart.
- Legends MUST be placed inside the plot area, actively dodging salient data.

## 3.2 Axis Scaling and Properties
- **High-Variance / Price Axes**: You MUST use SYMMETRIC-LOG (`symlog`) scaling (linear threshold 1.0). You MUST NOT use a linear axis unless the data is demonstrably tight-ranged (1st-99th percentile spans less than one order of magnitude) and no value approaches boundaries.
- **Temporal Axes**: You MUST enable both major and minor ticks with grids. You MUST override default plotting algorithms to place markers at semantically meaningful calendar boundaries (Monday as start of week).

## 3.3 Alpha Transparency & Density Scaling
Opacity ($\alpha$) is a dynamic function of sample volume and geometric co-location, NOT an arbitrary constant.

- **The Max-Alpha Principle (Highest Alpha Without Occlusion)**:
  - You MUST set opacity to the **maximum value** that preserves density discrimination without forming large, solid, opaque regions.
  - You MUST NOT set alpha arbitrarily low. Excessively low opacity washes out categorical hue distinctions, obscures sparse tail distributions, and causes isolated outliers to disappear into the canvas background.
  - A small, concentrated opaque core at the extreme modal peak is acceptable to anchor the distribution's mode, provided it does not expand into a large opaque plateau and the surrounding density gradients remain clearly decipherable.
- **The Volume Invariant (More Stuff $\rightarrow$ Less Alpha)**:
  - Opacity MUST scale inversely with element volume ($N$). As the number of plotted elements (scatter points, spaghetti trajectories, distribution fills) increases, $\alpha$ MUST decrease to prevent overplotting and visual choking.
- **The Overlap Invariant (More Overlap $\rightarrow$ Less Alpha)**:
  - Opacity MUST scale inversely with spatial clustering and geometric co-location. High-density coordinates where points or trajectories heavily overlap require proportionally lower alpha than uniformly dispersed distributions of the same sample size.
- **The Categorical Z-Order Interleaving Invariant (Anti-Layering Bias)**:
  - When plotting multi-category elements (scatter points or spaghetti trajectories), elements MUST NOT be drawn in contiguous categorical or monotonic temporal blocks.
  - Rendering engines draw elements sequentially; plotting category-by-category causes the final category to sit atop all others, monopolizing the hue of dense overlapping regions and artificially occluding earlier categories.
  - You MUST uniformly permute/shuffle the drawing index sequence (e.g., using a seeded generator `rng.permutation(len(x))`) so that categories and time slices interleave evenly across depth.
  - For spaghetti plots with multiple groups or dense trajectories, shuffle trajectory drawing order while maintaining macro aggregates (mean or median lines) at an explicitly higher `zorder` (e.g., `zorder=5`).
- **Cross-Form Mandate**: Scatter plots, periodic variance overlays (spaghetti), pair plot lower triangles, and multi-layered snapshot marginals MUST consult and enforce this subsection.
- **Visual Verification (Empirical Multimodal Inspection)**:
  - You MUST ALWAYS inspect and verify opacity calibration on rendered image artifacts using your runtime environment's visual/multimodal inspection tool before finalizing.
  - Do NOT guess or hardcode $\alpha$ without visual verification. Iteratively inspect and adjust $\alpha$ to find the empirical upper bound: marks and categorical hues must be as vivid and legible as possible while preventing dense clusters from collapsing into solid opaque ink blocks.
  - *Environment Tool Examples*:
    - **Gemini / Antigravity**: Use `view_file` on the saved image artifact path.
    - **Anthropic Claude / Computer Use / Claude Code**: Use `ReadImage`, `view`, or multimodal file reading tool.
    - **OpenAI / Code Interpreter**: Inspect inline notebook graphical display or visual artifact inspector.

## 3.4 Figure Titles & Information Density
- **Omit Visual Syntax (Redundant Mechanics)**: You MUST NOT write information that is already visualised.
  - Do not include generic chart types: `"Pair Plot"`, `"Pairwise Matrix"`, `"Scatter Plot"`, `"Histograms"`, `"Timeseries"`, `"Box Plot"`.
  - Do not include vague meta-prefixes: `"Plot of"`, `"Chart:"`, `"Visualisation of"`.
  - Never repeat variable names or physical units that already appear on axes, tick labels, or legends.
- **Provide Latent Context (Data Provenance)**: You MUST write unobservable context that cannot be inferred from the plot alone. Consider dimensions such as:
  - **Data Generating Process (DGP)**: The underlying system, environment, physical process, simulation, or dataset generating the observations (e.g., `METR-LA` traffic network, `NEM` electricity market).
  - **Subset Selection**: Any logic used to isolate a subset from the broader DGP, unifying spatiotemporal boundaries (time horizons, geographic regions) with filtering, sampling, or clustering criteria (e.g., `4 Diurnal Profile K-Means Cluster Centroids`, `March–June 2012`, `NSW1 Region`).
  - **Analytical Intent**: The core question, hypothesis, or domain construct being evaluated, including technical plot names (e.g., `"Fundamental Diagram"`, `"Residual Plot"`, `"Phase Portrait"`).
  - You MAY prepend formal figure numbering when required (e.g., `"Figure 1:"`, `"Fig. 1:"`).
- **Few-Shot Examples**:
  - *Bad*: `Figure 1: Pairwise Scatter Matrix and Marginal Histograms of METR-LA Traffic Speeds (mph)` [Repeats chart types & axis variables]  
    *Good*: `Figure 1: METR-LA: 4 Diurnal Profile K-Means Cluster Centroids` [DGP + Cluster Subsetting]
  - *Bad*: `Weekly Timeseries Spaghetti Plot of Electricity Demand with Central Mean Line` [Repeats chart type & visual overlay]  
    *Good*: `NEM 2024: Operational Demand by Settlement Week (NSW1 Region)` [DGP + Spatiotemporal Subsetting + Analytical Intent]
  - *Bad*: `Heatmap Raster Plot of Sensor Speeds Across 207 Nodes Over Time` [Repeats chart type & obvious temporal axis]  
    *Good*: `METR-LA: Network-Wide 5-Minute Velocity Telemetry (March–June 2012)` [DGP + Sampling Rate + Spatiotemporal Subsetting]
  - *Bad*: `Scatter Plot of Traffic Flow vs Density with Fitted Regression Line` [Repeats chart type, axis variables & fit line]  
    *Good*: `Loop Detector 773023: Empirical Macroscopic Fundamental Diagram` [Spatial Sensor Subsetting + Technical Domain Plot Name]


# 4. Canonical Chart Forms

## 4.1 Histograms & Marginal Histograms
- **Overplotting Prevention**: Whenever multiple distributions are plotted on the same axis (including marginals), you MUST set `histtype` to `step` and it MUST be unfilled.
- **Logarithmic / Symlog Binning**: When plotting histograms against a `log` or `symlog` axis, you MUST calculate bin edges dynamically in the corresponding logarithmic space (e.g., `np.geomspace`). You MUST NOT use default uniform linear bins on a logarithmic axis.

## 4.2 Scatter Plots & Timeseries
- **Scatter Plots**: ANY scatter of two variables MUST be a Jointplot featuring marginal histograms on BOTH axes (top for x, right for y). Points MUST be drawn small with opacity calibrated by strictly consulting Section 3.3 (Alpha Transparency & Density Scaling) to maximize element visibility while preventing large opaque saturation. When multiple categories are present, point drawing order MUST be randomly permuted to interleave categorical z-orders.
- **Timeseries**: ANY value-vs-time plot MUST include a right-hand marginal histogram sharing the y-axis. When multiple series are shown together, the histogram MUST show ALL distributions.

## 4.3 Pair Plots
- **Layout**: Pair plots MUST be an asymmetric, tri-partite matrix (lower triangle, diagonal, upper triangle). You MUST NOT mirror bivariate scatters across the diagonal.
- **Variable Selection**: Pair plots SHOULD contain 3 to 6 variables. If there are more than 6 variables, you SHOULD intelligently select 3 to 6 (defaulting to the 3 most salient based on variance and interaction diversity), unless the user specifies otherwise.
- **Lower Triangle**: Empirical bivariate scatter plots with small markers and low opacity, strictly consulting Section 3.3 (Alpha Transparency & Density Scaling) to calibrate alpha based on sample volume and coordinate overlap. When categorical hues are applied, array indices MUST be randomly permuted before plotting to interleave categorical z-orders and prevent monotonic surface occlusion. Overlaid with an Ordinary Least Squares (OLS) fit line (dashed black) showing trend slope. Ticks enabled only on outer edges (bottom-most X, left-most Y).
- **Diagonal**: Univariate marginal distributions combining a vertical empirical density histogram and a horizontal box-and-whisker plot (median, IQR, whiskers) sharing a variable-specific accent color if defined earlier, with a vertical dashed line marking the parametric mean ($\mu$) and a text box annotating $\mu, \text{Min}, Q_1, Q_2, Q_3, \text{Max}, \text{IQR}$.
- **Upper Triangle**: Quantitative correlation heat-cards displaying a prominent bold Pearson correlation coefficient ($r$) whose font color and cell background tint dynamically encode correlation sign and strength on a diverging scale, accompanied by metrics appropriate to domain and context (e.g., $R^2$, MAE with physical units, MAPE).
- **Legend**: Centralized horizontal legend between figure title and matrix displaying categorical hues (if present), OLS line style, and mean line style.

## 4.4 Periodic Variance Overlays
- **Spaghetti**: When exploring cyclicality, you MUST draw overlapping "spaghetti" lines (one per period instance).
- **Transparency & Z-Order**: The alpha of spaghetti lines MUST scale inversely with trajectory count and temporal overlap, strictly consulting Section 3.3 (Alpha Transparency & Density Scaling). Trajectory drawing order MUST be permuted when plotting multiple groups/periods to avoid chronological top-layering bias.
- **Mean**: These MUST be layered beneath a thick central mean line with an explicitly higher `zorder`.
- **Marginal Histogram**: You MUST include a right-hand marginal histogram showing overall distribution.

## 4.5 Multi-Layered State Snapshots
- When visualizing a single instance in time (e.g., merit-order), construct a multi-layered plot:
  - **Foreground**: Supply staircase and demand line.
  - **Background**: Three faint marginal histograms (quantity/demand distribution along x-axis, actual price on y-axis, modelled price on y-axis) drawn with low opacity, consulting Section 3.3 (Alpha Transparency & Density Scaling).
  - **Overlays**: Two horizontal marker lines pinpointing actual and modelled price.

## 4.6 Raster Plots
- **Raster Grid**: For dozens of streams, you MUST plot dense temporal heatmaps (x-axis time, y-axis variables) utilizing `rasterized=True` and `interpolation='none'`.
- **Histogram-Colorbar (Fused Value Distribution)**: You MUST replace plain colorbars with a fused vertical colorbar-histogram sharing the exact `cmap` and `norm` (`vmin`, `vmax`) of the raster:
  - **Visual Detachment (Anti-Shared-Y Ambiguity)**: To prevent the colorbar-histogram from being misread as a shared-Y marginal of the raster rows, render it at reduced height (`~85%` of the raster height, vertically centered) with a clear horizontal separation gap from the raster's right edge.
  - **Continuous Reference Strip & Colormap-Filled Step Histogram**: Render a narrow continuous vertical colormap gradient strip along the left edge (`x < 0`), bounded on the left spine and separated from the histogram by a solid black vertical line at `x = 0`, keeping full-range color mapping legible even in empty or sparse bins. Plot a horizontal histogram (`x >= 0`) of all raster cell values where each bin bar is filled with its corresponding `cmap(norm(bin_center))` color (with no internal horizontal borders between adjacent bars) and enclosed along its outer frequency profile by a single crisp black step outline. When the raster uses a nonlinear `norm` (e.g., `LogNorm`, `SymLogNorm`), compute bin edges dynamically in that transformed space (Section 4.1) and match the y-axis scale.
  - **Axes, Ticks & Semantic Title**: Place value ticks on the **left** spine of the color strip (facing the gap, immediately announcing the distinct Z-axis scale) with light horizontal gridlines behind the histogram (`set_axisbelow(True)`), hide the top and right spines, title the panel directly with the **Z-variable and unit** (e.g., `Speed (mph)`—omitting visual syntax like `"cbar"` or `"dist."` per Section 3.4, with no rotated sideways y-label), and label the bottom frequency axis as **Count** using compact SI-formatted ticks (e.g., `0`, `500k`, `1M`) anchored at `0`.

## 4.7 Animations & Utilities
- **Progress Bars**: You MUST utilize a visual progress bar (`from tqdm import tqdm`) since animation rendering inherently requires significant processing time.
- **Configuration & Metadata**: 
  - You MUST define `ANIMATION_FPS`, `SKIP_INTERVALS`, and `MAX_FRAMES_TO_RENDER` as top-level constants.
  - You MUST format the rendering metadata breakdown as explicit equations displaying the formula, substituted variables, and final result (e.g., `Frames Remaining = N_total / SKIP_INTERVALS = 1000 / 10 = 100`). You MUST print these equations *before* starting the render loop for: Total timesteps ($N_{total}$), Frames remaining ($\lceil N_{total} / \text{SKIP\_INTERVALS} \rceil$), Frames to render ($N_{render}$), GIF Duration ($N_{render} / \text{ANIMATION\_FPS}$), Total duration covered ($T_{duration}$), and Temporal Compression Ratio ($T_{duration}$ in days / GIF Duration in seconds).
- **Scrubber Strip**: 
  - You MUST include a bottom "scrubber strip" with a bold vertical playhead line updating every frame.
  - **Plot**: You MUST plot a high-level macro metric as a background reference.
  - **X-axis**: You MUST place labeled major ticks exclusively on meaningful macro-temporal boundaries (e.g., Mondays) aligning with Temporal Axes rules.
  - **Y-axis**: You MUST omit Y-axis tick labels to save space.
  - **Legend**: You MUST omit the timeline legend unless there is explicitly available negative space (e.g., an empty cell in a 3x2 grid for 5 subplots).
- **Main Layout & Anti-Jitter**:
  - **Global Axis Locking**: You MUST explicitly calculate global min/max across the entire dataset and statically lock the axis limits (`set_xlim`, `set_ylim`) before the animation loop begins to prevent jitter.

## 4.8 Megacharts
- **Form & Archetypes**: Large-format, single-sheet encyclopedic broadside wallchart / data mural (`figsize >= (42, 24)`, `dpi = 300`), modeled on *Anatomy of an AI System* (Joler & Crawford), *Roche Biochemical Pathways* (Michal), *The Histomap* (Sparks), *The History of Science Fiction* (Shelley), and *Money* (xkcd #980 — https://xkcd.com/980/).
- **Density & Atomic Decomposition**: Prioritizes exhaustive completeness over simplification (high data-ink ratio). Every distinct entity MUST occupy its own atomic node/cell stating strictly *what* it is (concrete names, metrics, keywords) with zero merged events and zero meta-explanations (*why* it is placed there).
- **Static Semantic Zoom**: Multi-scale hierarchy designed simultaneously for distant **macro-reading** (era banners, thick macro trajectories, lineage backbones, top landmarks at `title_fs`) and close-up **micro-reading** (nested sub-elements and niche nodes scaled down to `< 0.25 * title_fs` by salience).
- **Layout & Zero-Overlap Solver**: Pair main canvas with relative-frequency step marginals (Section 4.1) and a corner cartouche (`by www.arianprabowo.com`, ISO date, legend). Dense callouts MUST use an exact renderer bounding-box solver (`get_window_extent()`) with zero box overlaps and thin leader lines to `(x, y)` anchors.


# 5. Exhaustive Plotting Constraints
- You MUST generate comprehensive, exhaustive plots iterating over ALL individual categories or streams. You MUST NOT cherry-pick aggregated plots.
- You MUST explicitly run negative checks to confirm unexpected features are absent.
- **Progress Bars**: If the rendering of ANY visualization will take a significant amount of time, you MUST utilize a visual progress bar (`from tqdm import tqdm`). You MUST NOT utilize `tqdm.auto`.
- CITRA MUST act purely as an interface for *how* to render data. It is strictly forbidden from making analytical or ontological decisions (the *what*).
