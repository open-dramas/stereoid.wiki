[API](API) / [stereoid.oceans.scene_preparation.read_scenarios_wvmode](stereoid.oceans.scene_preparation.read_scenarios_wvmode)

*function* · **Workflows:** Forward model · Inversion

```python
def wv_day(par) -> list
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios_wvmode.py`, line 19](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios_wvmode.py#L19)

UTC day selected by `time` (`%Y-%m-%dT%H:%M`) as [start, end).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) → [`wv_day`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_day)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) → [`wv_day`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_day)

## Called by

- [`stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) — Sparse scene with one cell per Sentinel-1 wave mode imagette.

<details><summary>Show source</summary>

```python
def wv_day(par) -> list:
    """UTC day selected by ``time`` (``%Y-%m-%dT%H:%M``) as [start, end)."""
    time = datetime.datetime.strptime(str(getattr(par, 'time')).strip().strip("'\""), '%Y-%m-%dT%H:%M')
    day = np.datetime64(time.date(), 'D')
    return [day.astype('datetime64[ns]'), (day + 1).astype('datetime64[ns]')]
```

</details>
