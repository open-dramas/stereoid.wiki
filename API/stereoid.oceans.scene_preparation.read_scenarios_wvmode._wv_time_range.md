[API](API) / [stereoid.oceans.scene_preparation.read_scenarios_wvmode](stereoid.oceans.scene_preparation.read_scenarios_wvmode)

*function* · **Workflows:** Forward model · Inversion

```python
def _wv_time_range(par)
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios_wvmode.py`, line 19](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios_wvmode.py#L19)

Optional `wv_time_range = ['YYYY-MM-DDThh:mm', 'YYYY-MM-DDThh:mm']` (end exclusive).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) → [`_wv_time_range`](stereoid.oceans.scene_preparation.read_scenarios_wvmode._wv_time_range)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) → [`_wv_time_range`](stereoid.oceans.scene_preparation.read_scenarios_wvmode._wv_time_range)

## Called by

- [`stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) — Sparse scene with one cell per Sentinel-1 wave mode imagette.

<details><summary>Show source</summary>

```python
def _wv_time_range(par):
    """Optional ``wv_time_range = ['YYYY-MM-DDThh:mm', 'YYYY-MM-DDThh:mm']`` (end exclusive)."""
    tr = getattr(par, 'wv_time_range', None)
    if tr is None or (isinstance(tr, str) and tr.strip() == 'None'):
        return None
    return [np.datetime64(datetime.datetime.strptime(str(t).strip().strip("'\""), '%Y-%m-%dT%H:%M')) for t in tr]
```

</details>
