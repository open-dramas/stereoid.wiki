[API](API) / [stereoid.oceans.visualization.geo_plot](stereoid.oceans.visualization.geo_plot)

*function* · **Workflows:** Forward model · Inversion

```python
def txt2txt(txt)
```

Defined in [`stereoid/oceans/visualization/geo_plot.py`, line 47](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/visualization/geo_plot.py#L47)

Convert annotation text to a single string.

#### Parameters

- **txt** (str, list or tuple of str, or None): Annotation text.

#### Returns

- **str or None**: Lines joined with newlines, `txt` itself if it is a string, or None.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) → [`txt2txt`](stereoid.oceans.visualization.geo_plot.txt2txt)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) → [`txt2txt`](stereoid.oceans.visualization.geo_plot.txt2txt)

## Called by

- [`stereoid.oceans.visualization.geo_plot.geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) — Plot one variable of a swath dataset on a map.
- [`stereoid.oceans.visualization.geo_plot.geoquiver`](stereoid.oceans.visualization.geo_plot.geoquiver) — :param d: :param geo: :param figsize: ... :param vmin: minimum value shown :param vmax: idem :param cmap: colormap, if None it chooses soemthing :param pproj: map projection used :return:

<details><summary>Show source</summary>

```python
def txt2txt(txt):
    """Convert annotation text to a single string.

    Parameters
    ----------
    txt : str, list or tuple of str, or None
        Annotation text.

    Returns
    -------
    str or None
        Lines joined with newlines, ``txt`` itself if it is a string, or None.
    """
    if type(txt) in (list, tuple):
        #out = ""
        #for t in txt:
        #    out = out + ("%s\n" % t)
        out = "\n".join(txt)
        return out
    elif type(txt) is str:
        return txt
    else:
        return None
```

</details>
