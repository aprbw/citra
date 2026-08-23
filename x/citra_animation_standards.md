# CITRA Animation Standards: Temporal Data

This document outlines the Canonical Interface for Temporal Rendering of Arrays (CITRA) standards for animating time-series and spatiotemporal data. The goal is to maximize information density, provide temporal context, and ensure robust, debuggable rendering pipelines. These principles are domain-agnostic and apply to any dataset.

## 1. Animation Configuration Constants & Metadata

The top of the generated code (or within the main animation function arguments) must contain clearly defined, adjustable constants to control the rendering process. This enables rapid prototyping and iteration without digging through the core loop. Since these configuration constants dictate the resulting metadata, transparency during this step is critical.

*   `ANIMATION_FPS`: Defines the playback speed (e.g., `24` frames per second).
*   `SKIP_INTERVALS`: Defines temporal subsampling (e.g., `36` if original data is 5-min intervals and you want 1 frame per 3 hours). Set to `1` for no subsampling.
*   `MAX_FRAMES_TO_RENDER`: Allows limiting the animation to the first *N* frames for rapid testing and debugging (e.g., `72`). Set to `None` for a full render.
*   **Metadata Logging:** Before starting the render loop, explicitly print out the mathematical breakdown of the rendering metadata so the user can abort if settings are incorrect. Include the specific equations used:
    *   Total timesteps available in the dataset ($N_{total}$).
    *   Frames remaining after subsampling = $\lceil N_{total} / \text{SKIP\_INTERVALS} \rceil$.
    *   Frames to render ($N_{render}$) = $\min(\text{Frames remaining}, \text{MAX\_FRAMES\_TO\_RENDER})$.
    *   GIF/Video Duration = $N_{render} / \text{ANIMATION\_FPS}$.
    *   Total temporal duration covered by the animation ($T_{duration}$). If the time covered is more than 24 hours, explicitly format it as "X days, Y hours" (e.g., "3 days, 12.0 hours").
    *   Temporal Compression Ratio = $T_{duration}$ (in days) / GIF Duration (in seconds) -> "X data-days per animation-second".

## 2. Rendering Execution & Progress

Transparency during the potentially long rendering loop is critical.

*   **Progress Bar:** Always use a visual progress bar (e.g., `tqdm` in Python) wrapped around the frame generation loop so the user can track the speed and ETA.

## 3. Structural Layout: The Scrubber Strip

A core CITRA animation standard is the inclusion of a bottom "scrubber strip" with a moving playhead. This grounds the viewer in the temporal macro-context (the "big picture") while they observe micro-changes in the main panels above.

*   **Timeline Panel:** Plot a wide timeline across the entire bottom of the figure.
    *   **What to plot:** A key high-level macro metric (e.g., total system volume, average global value, primary index) to serve as a background reference.
    *   **Legend:** Generally, do not include a legend for the timeline panel to minimize clutter, though this is not a strict rule if multiple background metrics are necessary.
*   **The Playhead:** Include a bold vertical line (the "playhead") on this timeline representing the current temporal position of the frame. This vertical line must update and scan across the timeline every frame.
*   **Timeline Axes Styling:** 
    *   **X-axis (Temporal):** Place labeled major ticks exclusively on meaningful, consistent macro-temporal boundaries (e.g., start of every Monday, 00:00 of each day, or the 1st of every month, depending on the data scale). Place unlabeled minor ticks on smaller subdivisions (e.g., every day, every 6 hours).
    *   **Y-axis:** The timeline's Y-axis should generally *not* have any tick labels to save vertical space. The purpose is to show the shape and trend of the macro metric, not precise values.

## 4. Main Subplot Layout & Legend Placement

*   **Anti-Jitter Constraints (Locked Axes):** To prevent distracting horizontal or vertical jitter/bouncing during the animation, explicitly calculate the global maximum and minimum values across the *entire dataset* for both X and Y axes. Lock the axis limits (`set_xlim`, `set_ylim`) for each panel statically before the animation loop begins.
*   **Legend Placement (Empty Cells):** If the subplot grid leaves an empty cell (e.g., plotting 5 categories in a 3-column, 2-row grid leaves the 6th cell empty), actively place the legend for *both* the main panels and the timeline scrubber inside this empty cell. Do not overlap legends with active data traces if an empty cell is available. Otherwise, omit the scrubber legend entirely.
