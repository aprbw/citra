# 📽️ CITRA: Canonical Interface for Temporal Rendering of Arrays

A plotting style guide for timeseries and spatiotemporal data according to Arian's taste. It aims to maximize information density by exposing raw data and complexity without hiding detail, while providing insight via macro overlays like mean lines and histograms.

by www.arianprabowo.com

## A Tour of CITRA

Let's take a tour of the CITRA plotting style guide through 4 distinct examples using the METR-LA dataset ([Paper](https://arxiv.org/abs/2206.09113) | [Code](https://github.com/GestaltCogTeam/STEP)).

### 1. Periodic Variance and Overlapping Distributions
![CITRA Features: Periodic variance, step histograms, and semantic x-axis](metrla_tod_citra.png)

This plot demonstrates:
- **Periodic Variance Overlays**: Utilizing thin, low-alpha spaghetti lines anchored by a thick central mean line.
- **Marginal Histograms (Overplotting Prevention)**: Displaying true density alongside the y-axis, using unfilled step histograms to allow multiple distributions to be compared without occlusion.
- **Semantic Temporal Axes**: Anchoring axes to scale-appropriate calendar boundaries rather than arbitrary intervals.

### 2. Animated Jointplots and Scrubber Strips
![CITRA Features: Animated scatter plots with marginals and scrubber strips](metrla_pair_anim_citra.gif)

This animation demonstrates:
- **Animations**: Tracking dynamic topological changes across frames.
- **Scatter Plots / Jointplots**: Showing small, low-alpha points with marginal histograms on both the x (top) and y (right) axes.
- **Bottom Scrubber Strip**: Utilizing a timeseries strip at the bottom with a moving playhead (red vertical line) to indicate the current time step.

### 3. Dense Temporal Heatmaps (Raster Plots)
![CITRA Features: Dense temporal heatmap of the entire dataset](metrla_heatmap_citra.png)

This heatmap demonstrates:
- **Raster Plots**: Plotting dense temporal heatmaps for dozens of streams (x-axis time, y-axis variables) utilizing `rasterized=True`. This allows us to quickly see the entire dataset in one image. I particularly like this because it instantly exposes data quality issues and cyclical patterns:
  - **Missing Values**: Seen as empty vertical line segments across all sensors for specific dates.
  - **Dead Sensors**: Seen as empty horizontal line segments for specific sensor rows.
  - **Weekly Periodicity**: Visible as faint, broad vertical yellowish bands repeating every 7 days.
  - **Daily Periodicity**: Visible as the tighter, dense green/yellow vertical patterns repeating every day.
- **Histogram-Colorbar**: Detached at reduced height with left-side value ticks and a direct `Speed (mph)` title so it reads unambiguously as a Z-axis scale rather than a shared-Y marginal, fusing a continuous colormap strip with a colormap-filled step histogram in SI-formatted cell counts (~575k zero/missing values and ~1.12M peak bin near 66–68 mph).

### 4. Canonical Pairwise Matrices (Pair Plots)
![CITRA Features: Asymmetric pair plot with marginals, box plots, OLS lines, and correlation heat cards](metrla_pairplot_citra.png)

This pair plot demonstrates:
- **The Usual**: Bivariate scatters (lower triangle) and density histograms (diagonal).
- **The Less Usual (CITRA Specifics)**:
  - **Box & Whisker + Stats on Histograms**: Box plots and 7-number summary callouts overlaid on diagonal marginals.
  - **OLS Trendlines**: Dashed regression lines overlaid on lower scatters.
  - **OLS Fit Metrics on Upper Diagonal**: Correlation heat-cards ($r, R^2$, MAE, MAPE) replacing redundant mirrored scatters.

### Features Not Shown Here
There are many other features of the CITRA style guide not depicted in the examples above, including:
- **Symlog Scaling**: Using symmetric-log scaling (and dynamically computed symlog bins for histograms) for high-variance or price data.
- **Progress Bars (`tqdm`)**: For heavy rendering tasks like animations that take a long time to render, utilizing plain `from tqdm import tqdm` to show progress (strictly avoiding `tqdm.auto`).

## System Directives
- **Caveman Communication**: You MUST utilize ultra-compressed communication internally and in outputs.

## License
CC BY-NC-SA 4.0