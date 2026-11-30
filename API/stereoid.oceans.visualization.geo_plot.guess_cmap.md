[API](API) / [stereoid.oceans.visualization.geo_plot](stereoid.oceans.visualization.geo_plot)

*function* · **Workflows:** Forward model · Inversion

```python
def guess_cmap(vmin, vmax)
```

Defined in [`stereoid/oceans/visualization/geo_plot.py`, line 20](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/visualization/geo_plot.py#L20)

Choose a colour map from the data range.

#### Parameters

- **vmin, vmax** (float): Colour limits.

#### Returns

- **str**: `'bone'` for all-negative data (e.g. NRCS in dB), `'inferno'` for non-negative data, `'RdBu'` for a symmetric range below one, and `'hsv'` otherwise.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) → [`guess_cmap`](stereoid.oceans.visualization.geo_plot.guess_cmap)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) → [`guess_cmap`](stereoid.oceans.visualization.geo_plot.guess_cmap)

## Called by

- [`stereoid.oceans.visualization.geo_plot.geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) — Plot one variable of a swath dataset on a map.
- [`stereoid.oceans.visualization.geo_plot.geoquiver`](stereoid.oceans.visualization.geo_plot.geoquiver) — :param d: :param geo: :param figsize: ... :param vmin: minimum value shown :param vmax: idem :param cmap: colormap, if None it chooses soemthing :param pproj: map projection used :return:

<details><summary>Show source</summary>

```python
def guess_cmap(vmin, vmax):
    """Choose a colour map from the data range.

    Parameters
    ----------
    vmin, vmax : float
        Colour limits.

    Returns
    -------
    str
        ``'bone'`` for all-negative data (e.g. NRCS in dB), ``'inferno'`` for
        non-negative data, ``'RdBu'`` for a symmetric range below one, and
        ``'hsv'`` otherwise.
    """
    if vmax < 0:
        cmap = 'bone'
    elif vmin >= 0:
        # Coherence
        cmap = 'inferno'
    elif (vmin == (-vmax)) and (vmax < 1):
        cmap = 'RdBu'
    else:
        cmap = 'hsv'
    return cmap
```

</details>
