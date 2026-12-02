[API](API) / [stereoid.oceans.scene_preparation.read_scenarios_wvmode](stereoid.oceans.scene_preparation.read_scenarios_wvmode)

*function* · **Workflows:** Forward model · Inversion

```python
def wv_mode_grid(stations: xr.Dataset, ascending: bool, txpol: str, time_range=None) -> np.ndarray
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios_wvmode.py`, line 26](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios_wvmode.py#L26)

Station labels of the sparse WV scene, shape (n_rows, 2).

Column 0 holds the wv1 imagettes and column 1 the wv2 imagettes of the selected pass direction, polarization (co-pol of `txpol`) and, if given, time range [start, end), each in time order. The shorter column is padded with -1.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) → [`wv_mode_grid`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_mode_grid)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) → [`wv_mode_grid`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_mode_grid)

## Called by

- [`stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) — Sparse scene with one cell per Sentinel-1 wave mode imagette.

<details><summary>Show source</summary>

```python
def wv_mode_grid(stations: xr.Dataset, ascending: bool, txpol: str, time_range=None) -> np.ndarray:
    """Station labels of the sparse WV scene, shape (n_rows, 2).

    Column 0 holds the wv1 imagettes and column 1 the wv2 imagettes of the selected
    pass direction, polarization (co-pol of ``txpol``) and, if given, time range
    [start, end), each in time order. The shorter column is padded with -1.
    """
    sel = (stations.ascending.values.astype(bool) == bool(ascending)) & (stations.pol.values == 2 * txpol.lower())
    if time_range is not None:
        t = stations.sar_time.values
        sel &= (t >= time_range[0]) & (t < time_range[1])
    cols = []
    for swath in WV_SWATHS:
        idx = np.flatnonzero(sel & (stations.swath.values == swath))
        cols.append(stations.station.values[idx[np.argsort(stations.sar_time.values[idx], kind='stable')]])
    grid = np.full((max(len(c) for c in cols), len(WV_SWATHS)), -1, dtype=np.int64)
    for j, c in enumerate(cols):
        grid[:len(c), j] = c
    return grid
```

</details>
