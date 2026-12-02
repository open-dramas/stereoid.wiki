[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def haversine(lon1: npt.ArrayLike, lat1: npt.ArrayLike, lon2: npt.ArrayLike, lat2: npt.ArrayLike) -> npt.ArrayLike
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 26](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L26)

Calculate the great circle distance between two points on the earth (specified in decimal degrees)

#### Parameters

- **lon1** (npt.ArrayLike): Longitude(s) of the first point(s).
- **lat1** (npt.ArrayLike): Latitude(s) of the first point(s).
- **lon2** (npt.ArrayLike): Longitude(s) of the second point(s).
- **lat2** (npt.ArrayLike): Latitude(s) of the second point(s).

#### Returns

- **npt.ArrayLike**: The great circle distance(s) between each pair of points in the input. The distance(s) are measured in the same units as the radius of the Earth.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) → [`haversine`](stereoid.oceans.scene_preparation.read_scenarios.haversine)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) → [`haversine`](stereoid.oceans.scene_preparation.read_scenarios.haversine)

## Called by

- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) — Read the inputs from the Ifremer scene on the west coast of France, clean them and return a dictionary variables in the form that the workbench expects.

<details><summary>Show source</summary>

```python
def haversine(
    lon1: npt.ArrayLike, lat1: npt.ArrayLike, lon2: npt.ArrayLike, lat2: npt.ArrayLike
) -> npt.ArrayLike:
    """
    Calculate the great circle distance between two points
    on the earth (specified in decimal degrees)

    Parameters
    ----------
    lon1 : npt.ArrayLike
        Longitude(s) of the first point(s).
    lat1 : npt.ArrayLike
        Latitude(s) of the first point(s).
    lon2 : npt.ArrayLike
        Longitude(s) of the second point(s).
    lat2 : npt.ArrayLike
        Latitude(s) of the second point(s).

    Returns
    -------
    npt.ArrayLike
        The great circle distance(s) between each pair of points in
        the input. The distance(s) are measured in the same units as
        the radius of the Earth.
    """
    lon1, lat1, lon2, lat2 = map(np.deg2rad, [lon1, lat1, lon2, lat2])

    dlon = lon2 - lon1
    dlat = lat2 - lat1

    a = np.sin(dlat / 2) ** 2 + np.cos(lat1) * np.cos(lat2) * np.sin(dlon / 2) ** 2

    c = 2 * np.arcsin(np.sqrt(a))
    distance = cnst.r_earth * c
    return distance
```

</details>
