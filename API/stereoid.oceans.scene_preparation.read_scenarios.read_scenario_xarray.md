[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def read_scenario_xarray(ncfile, smp_out, rot_angle) -> Tuple[dict, float]
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 358](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L358)

Read the inputs from generic model and return a dictionary variables in the form that the workbench expects.

#### Parameters

- **ncfile** (tuple of Path): File path to generic scene NetCDF file(s) from an xarray formatted dataset with wind and surface current values supplied.
- **smp_out** (float): The desired spatial sampling period of the output.
- **rot_angle** (float): Rotation angle in degrees.

#### Returns

- **tuple[Dict[str, npt.NDArray], float]**: A dictionary containing cleaned input variables in the format expected by the workbench and the spatial sampling period of the output.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_xarray`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_xarray)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_xarray`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_xarray)

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def read_scenario_xarray(ncfile, smp_out, rot_angle) -> Tuple[dict, float]:
    """Read the inputs from generic model and return a dictionary variables in the form
    that the workbench expects.

    Parameters
    ----------
    ncfile : tuple of Path
        File path to generic scene NetCDF file(s) from an xarray formatted
        dataset with wind and surface current values supplied. 

    smp_out : float
        The desired spatial sampling period of the output.

    rot_angle : float
        Rotation angle in degrees.

    Returns
    -------
    tuple[Dict[str, npt.NDArray], float]
        A dictionary containing cleaned input variables in the format
        expected by the workbench and the spatial sampling period of
        the output.
    """
    data_in = xr.open_dataset(ncfile)

    tsc_v   = data_in['v'].values
    tsc_u   = data_in['u'].values
    wnd_v   = data_in['vwnd'].values
    wnd_u   = data_in['uwnd'].values
    lat     = data_in['lat'].values
    lon     = data_in['lon'].values
    az      = data_in['az'].values
    grg     = data_in['grg'].values
    dx      = az[1]-az[0]
    if 'sst' in data_in:
        sst     = data_in['sst'].values

    dic_out = {
        'tsc_u': tsc_u,
        'tsc_v': tsc_v, 
        'wnd_u': wnd_u,
        'wnd_v': wnd_v,  
        'lon': lon, 
        'lat': lat,
        'az': az,
        'grg': grg, 
        'grid_spacing': dx
    }
    
    return dic_out, dx
```

</details>
