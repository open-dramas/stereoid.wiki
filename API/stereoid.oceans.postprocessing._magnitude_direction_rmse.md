[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Inversion

```python
def _magnitude_direction_rmse(true_u, true_v, est_u, est_v)
```

Defined in [`stereoid/oceans/postprocessing.py`, line 126](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L126)

RMSE of the vector magnitude (same units as input) and of the direction (degrees).

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`_magnitude_direction_rmse`](stereoid.oceans.postprocessing._magnitude_direction_rmse)

## Called by

- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def _magnitude_direction_rmse(true_u, true_v, est_u, est_v):
    """RMSE of the vector magnitude (same units as input) and of the direction (degrees)."""
    true_c = np.asarray(true_u) + 1j*np.asarray(true_v)
    est_c = np.asarray(est_u) + 1j*np.asarray(est_v)
    mag_rmse = np.sqrt(np.nanmean((np.abs(est_c) - np.abs(true_c))**2))
    dir_err = np.angle(est_c*np.conj(true_c), deg=True)  # wrapped to [-180, 180]
    dir_rmse = np.sqrt(np.nanmean(dir_err**2))
    return mag_rmse, dir_rmse
```

</details>
