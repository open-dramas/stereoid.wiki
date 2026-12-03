[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Forward model · Inversion

```python
def add_fig_to_pdf(fig, max_width=200, max_height=500, dpi=150, left=0.01, adjust=True)
```

Defined in [`stereoid/oceans/postprocessing.py`, line 1889](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L1889)

Convert a Matplotlib figure to a ReportLab Image that fits inside max_width x max_height points, preserving the figure's aspect ratio. With `adjust=False` the figure keeps its own layout.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`add_fig_to_pdf`](stereoid.oceans.postprocessing.add_fig_to_pdf)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`add_fig_to_pdf`](stereoid.oceans.postprocessing.add_fig_to_pdf)

## Called by

- [`stereoid.oceans.postprocessing._wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) — Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader).
- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def add_fig_to_pdf(fig, max_width=200, max_height=500, dpi=150, left=0.01, adjust=True):
    """
    Convert a Matplotlib figure to a ReportLab Image that fits inside
    max_width x max_height points, preserving the figure's aspect ratio.
    With ``adjust=False`` the figure keeps its own layout.
    """
    # Save figure to in-memory buffer
    buf = io.BytesIO()
    if adjust:
        fig.subplots_adjust(
            left=left,
            right=0.8,  # space for colorbar / labels
            bottom=0.1, # space for x-axis ticks
            top=0.95     # space for title / top labels
        )
    if fig.axes and hasattr(fig.axes[0], 'gridlines'):
        map_axis = fig.axes[0]
        _, y0, _, axis_height = map_axis.get_position().bounds
        map_axis.set_position([0.08, y0, 0.78, axis_height])
    fig.savefig(buf, format='png', dpi=dpi, pad_inches=0.05)
    plt.close(fig)
    buf.seek(0)

    # Get figure size in inches
    w_in, h_in = fig.get_size_inches()
    pt_per_inch = 72  # ReportLab uses points
    fig_width_pt = w_in * pt_per_inch
    fig_height_pt = h_in * pt_per_inch

    # Compute aspect ratio
    aspect = fig_height_pt / fig_width_pt

    # Scale proportionally
    width = min(fig_width_pt, max_width)
    height = width * aspect

    if height > max_height:
        height = max_height
        width = height / aspect

    # Create ReportLab Image
    img = Image(buf, width=width, height=height)
    return img
```

</details>
