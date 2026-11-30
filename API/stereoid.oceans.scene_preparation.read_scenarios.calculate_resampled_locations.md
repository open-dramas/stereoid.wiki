[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def calculate_resampled_locations(data_shape: Tuple, smp_in_x: float, smp_in_y: float, smp_out: float) -> Tuple[npt.NDArray, npt.NDArray]
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 61](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L61)

Calculate resampled locations for a given input shape and desired sampling period.

#### Parameters

- **data_shape** (Tuple[int, int]): Shape of the input data as (height, width).
- **smp_in_x** (float): Sampling period along the x-axis.
- **smp_in_y** (float): Sampling period along the y-axis.
- **smp_out** (float): Sampling period of the output.

#### Returns

- **Tuple[npt.NDArray, npt.NDArray]**: Arrays containing the resampled x and y locations.

#### Notes

This function calculates resampled locations based on the input shape and sampling periods along the x and y axes. The resampled locations are evenly spaced according to the specified output sampling period.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) → [`calculate_resampled_locations`](stereoid.oceans.scene_preparation.read_scenarios.calculate_resampled_locations)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) → [`calculate_resampled_locations`](stereoid.oceans.scene_preparation.read_scenarios.calculate_resampled_locations)

## Called by

- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) — Read the inputs from the Ifremer scene on the west coast of France, clean them and return a dictionary variables in the form that the workbench expects.

<details><summary>Show source</summary>

```python
def calculate_resampled_locations(
    data_shape: Tuple, smp_in_x: float, smp_in_y: float, smp_out: float
) -> Tuple[npt.NDArray, npt.NDArray]:
    """
    Calculate resampled locations for a given input shape and desired sampling period.

    Parameters
    ----------
    data_shape : Tuple[int, int]
        Shape of the input data as (height, width).
    smp_in_x : float
        Sampling period along the x-axis.
    smp_in_y : float
        Sampling period along the y-axis.
    smp_out : float
        Sampling period of the output.

    Returns
    -------
    Tuple[npt.NDArray, npt.NDArray]
        Arrays containing the resampled x and y locations.

    Notes
    -----
    This function calculates resampled locations based on the input shape and
    sampling periods along the x and y axes. The resampled locations are evenly
    spaced according to the specified output sampling period.
    """
    nxo = int(np.floor(data_shape[1] * smp_in_x / smp_out))
    nyo = int(np.floor(data_shape[0] * smp_in_y / smp_out))
    xo = np.arange(nxo) * smp_out / smp_in_x
    yo = np.arange(nyo) * smp_out / smp_in_y
    return xo, yo
```

</details>
