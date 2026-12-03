[API](API) / [stereoid.oceans.visualization.wave_spectra_plot](stereoid.oceans.visualization.wave_spectra_plot)

*function* · **Workflows:** Forward model

```python
def _compute_bin_edges(values)
```

Defined in [`stereoid/oceans/visualization/wave_spectra_plot.py`, line 182](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/visualization/wave_spectra_plot.py#L182)

Helper to compute bin edges from center values.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`_wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) → [`plot_polar_efth`](stereoid.oceans.visualization.wave_spectra_plot.plot_polar_efth) → [`_compute_bin_edges`](stereoid.oceans.visualization.wave_spectra_plot._compute_bin_edges)

## Called by

- [`stereoid.oceans.visualization.wave_spectra_plot.plot_polar_efth`](stereoid.oceans.visualization.wave_spectra_plot.plot_polar_efth) — Creates a polar plot from an xarray dataset with variable 'efth', using 'freq' as radial and 'dir' as azimuthal dimension.

<details><summary>Show source</summary>

```python
def _compute_bin_edges(values):
    """Helper to compute bin edges from center values."""
    edges = np.zeros(len(values) + 1)
    edges[1:-1] = (values[:-1] + values[1:]) / 2
    edges[0] = values[0] - (values[1] - values[0]) / 2
    edges[-1] = values[-1] + (values[-1] - values[-2]) / 2
    return edges
```

</details>
