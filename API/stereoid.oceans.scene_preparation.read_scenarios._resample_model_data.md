[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def _resample_model_data(observable: npt.NDArray, x_out: npt.NDArray, y_out: npt.NDArray) -> npt.NDArray
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 96](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L96)

Linearly resample the observable using dramas resampling function. This is an internal function meant to be used when reading model inputs.

#### Parameters

- **observable**: npt.NDArray The data to resample.
- **x_out**: npt.NDArray The locations along the x-axis on which to resample to.
- **y_out**: npt.NDArray The locations along the y-axis on which to resample to.

#### Returns

- **npt.NDArray**: The resampled data.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) → [`_resample_model_data`](stereoid.oceans.scene_preparation.read_scenarios._resample_model_data)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) → [`_resample_model_data`](stereoid.oceans.scene_preparation.read_scenarios._resample_model_data)

## Called by

- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) — Read the inputs from the Ifremer scene on the west coast of France, clean them and return a dictionary variables in the form that the workbench expects.

<details><summary>Show source</summary>

```python
def _resample_model_data(
    observable: npt.NDArray, x_out: npt.NDArray, y_out: npt.NDArray
) -> npt.NDArray:
    """
    Linearly resample the observable using dramas resampling function.
    This is an internal function meant to be used when reading model
    inputs.

    Parameters
    ----------

    observable: npt.NDArray
        The data to resample.
    x_out: npt.NDArray
        The locations along the x-axis on which to resample to.
    y_out: npt.NDArray
        The locations along the y-axis on which to resample to.

    Returns
    -------
    npt.NDArray
        The resampled data.
    """
    return drtls.linresample(
        drtls.linresample(observable, x_out, axis=1, extrapolate=True),
        y_out,
        axis=0,
        extrapolate=True,
    )
```

</details>
