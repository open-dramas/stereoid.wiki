[API](API) / [stereoid.oceans.visualization.geo_plot](stereoid.oceans.visualization.geo_plot)

*function* · **Workflows:** Forward model · Inversion

```python
def rot_vect(vecd, northing_rad=-np.radians(100))
```

Defined in [`stereoid/oceans/visualization/geo_plot.py`, line 72](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/visualization/geo_plot.py#L72)

Rotate 2-D vector components by the track heading for map display.

#### Parameters

- **vecd** (numpy.ndarray): Vectors with components on the last axis, shape `(n, m, 2)`.
- **northing_rad** (float, default=-np.radians(100)): Track heading in radians.

#### Returns

- **numpy.ndarray**: Rotated vectors, same shape as `vecd`.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`rot_vect`](stereoid.oceans.visualization.geo_plot.rot_vect)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`rot_vect`](stereoid.oceans.visualization.geo_plot.rot_vect)

## Called by

- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def rot_vect(vecd, northing_rad=-np.radians(100)):
    """Rotate 2-D vector components by the track heading for map display.

    Parameters
    ----------
    vecd : numpy.ndarray
        Vectors with components on the last axis, shape ``(n, m, 2)``.
    northing_rad : float, default=-np.radians(100)
        Track heading in radians.

    Returns
    -------
    numpy.ndarray
        Rotated vectors, same shape as ``vecd``.
    """
    rot = northing_rad + np.pi/2
    rot_m = np.array([[np.cos(rot), np.sin(rot)], [-np.sin(rot), np.cos(rot)]])
    return np.einsum("km,nom->nok", rot_m, vecd)
```

</details>
