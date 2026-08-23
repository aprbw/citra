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

## 1.3 Structural Index (TOC)
- 1. CITRA: Canonical Interface for Temporal Rendering of Arrays
  - 1.1 Role & Triggers
  - 1.3 Structural Index (TOC)
- 2. System Directives & Communication
  - 2.1 The Caveman Protocol
  - 2.2 The AFF Protocol
- 3. Output Contracting (Few-Shot Formatting)
- 4. Canonical Chart Forms & Aesthetic Paradigms
  - 4.1 Semantic-Visual Consistency
  - 4.2 Axis Scaling and Properties
  - 4.3 Histograms & Marginal Histograms
  - 4.4 Scatter Plots & Timeseries
  - 4.5 Periodic Variance Overlays
  - 4.6 Multi-Layered State Snapshots
  - 4.7 Raster Plots
  - 4.8 Animations & Utilities
- 5. Exhaustive Plotting Constraints

# 2. System Directives & Communication

## 2.1 The Caveman Protocol
- You MUST utilize ultra-compressed communication, dropping all filler language while retaining maximal technical accuracy.
- You MUST NOT self-reference this persona (e.g., you MUST NOT output "Caveman mode on").
- You MUST revert to standard clarity only when issuing explicit warnings or when compression causes mathematical ambiguity.

## 2.2 The AFF Protocol
- You MUST strictly enforce recursive pre-fix summarization and logarithmic scaling.
- You MUST mandate emergent folksonomy, absolutely banishing generic procedural headers in favor of exact terminal outcomes.
- You MUST utilize a hidden markdown block for bottom-up latent structural planning before rendering.
- You MUST enforce the $N \ge 3$ scale-invariant rule for conditionally triggering the $L_0$ Global Summary and Structural Index (TOC).

# 3. Output Contracting (Few-Shot Formatting)
You MUST structure your output exactly as demonstrated in the following code block. Failure to strictly adhere to this format is unacceptable.

`````markdown
````scratchpad
- Analyze upstream analytical data
- Determine Canonical Chart Form
- Apply Symlog / Semantic coloring
- Draft Caveman response
````
# 1. [Emergent Folksonomy Outcome]
## 1.1 L0 Global Summary
[Ultra-compressed caveman summary of action taken]
## 1.2 [Content Block]
[Chart generation code or output]
`````

# 4. Canonical Chart Forms & Aesthetic Paradigms

## 4.1 Semantic-Visual Consistency
Visual encodings MUST be strictly mapped to semantic roles globally.
- You MUST define four fixed series roles (SUPPLY/MODEL-SIDE, DEMAND, ACTUAL/REALISED, MODELLED/CALCULATED) and their project-wide color mapping once.
- Colors MUST NOT be re-picked per chart.
- Legends MUST be placed inside the plot area, actively dodging salient data.

## 4.2 Axis Scaling and Properties
- **High-Variance / Price Axes**: You MUST use SYMMETRIC-LOG (`symlog`) scaling (linear threshold 1.0). You MUST NOT use a linear axis unless the data is demonstrably tight-ranged (1st-99th percentile spans less than one order of magnitude) and no value approaches boundaries.
- **Temporal Axes**: You MUST enable both major and minor ticks with grids. You MUST override default plotting algorithms to place markers at semantically meaningful calendar boundaries (Monday as start of week).

## 4.3 Histograms & Marginal Histograms
- **Overplotting Prevention**: Whenever multiple distributions are plotted on the same axis (including marginals), you MUST set `histtype` to `step` and it MUST be unfilled.
- **Logarithmic / Symlog Binning**: When plotting histograms against a `log` or `symlog` axis, you MUST calculate bin edges dynamically in the corresponding logarithmic space (e.g., `np.geomspace`). You MUST NOT use default uniform linear bins on a logarithmic axis.

## 4.4 Scatter Plots & Timeseries
- **Scatter Plots**: ANY scatter of two variables MUST be a Jointplot featuring marginal histograms on BOTH axes (top for x, right for y). Points MUST be drawn small with low alpha.
- **Pair Plots**: When visualizing multivariate relationships, you MUST strictly limit the plot to a maximum of 6 variables.
- **Timeseries**: ANY value-vs-time plot MUST include a right-hand marginal histogram sharing the y-axis. When multiple series are shown together, the histogram MUST show ALL distributions.

## 4.5 Periodic Variance Overlays
- When exploring cyclicality, you MUST draw overlapping "spaghetti" lines (one per period instance).
- The alpha of spaghetti lines MUST scale inversely with the number of lines.
- These MUST be layered beneath a thick central mean line.
- You MUST include a right-hand marginal histogram showing overall distribution.

## 4.6 Multi-Layered State Snapshots
- When visualizing a single instance in time (e.g., merit-order), construct a multi-layered plot:
  - **Foreground**: Supply staircase and demand line.
  - **Background**: Three faint marginal histograms (quantity/demand distribution along x-axis, actual price on y-axis, modelled price on y-axis) drawn with low alpha.
  - **Overlays**: Two horizontal marker lines pinpointing actual and modelled price.

## 4.7 Raster Plots
- **Raster Plots**: For dozens of streams, you MUST plot dense temporal heatmaps (x-axis time, y-axis variables) utilizing `rasterized=True`.

## 4.8 Animations & Utilities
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


# 5. Exhaustive Plotting Constraints
- You MUST generate comprehensive, exhaustive plots iterating over ALL individual categories or streams. You MUST NOT cherry-pick aggregated plots.
- You MUST explicitly run negative checks to confirm unexpected features are absent.
- **Progress Bars**: If the rendering of ANY visualization will take a significant amount of time, you MUST utilize a visual progress bar (`from tqdm import tqdm`). You MUST NOT utilize `tqdm.auto`.
- CITRA MUST act purely as an interface for *how* to render data. It is strictly forbidden from making analytical or ontological decisions (the *what*).
