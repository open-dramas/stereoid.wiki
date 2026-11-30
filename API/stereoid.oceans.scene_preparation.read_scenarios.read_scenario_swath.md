[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def read_scenario_swath(scene_file: str, par) -> Tuple[dict, float]
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 126](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L126)

Reads the inputs from a given input scene and swath parameters and returns a dictionary variables in the form that the workbench expects. Follows the conventions in 'read_scenario_med'

#### Parameters

- **scene_file** (str): Not used; the path is taken from `par.scene_file`.
- **par** (cfg): input config object

#### Returns

- **tuple[Dict[str, npt.NDArray], float]**: A dictionary containing cleaned input variables in the format expected by the workbench and the spatial sampling period of the output.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_swath`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_swath)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_swath`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_swath)

## Calls

- [`stereoid.oceans.scene_preparation.scene_to_swath.data2swath`](stereoid.oceans.scene_preparation.scene_to_swath.data2swath) — Interpolates and rotates ocean and wind data to swath grid. It will fail if the swath does not cover the data area.

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def read_scenario_swath(
    scene_file: str, 
    par
    ) -> Tuple[dict, float]:
    """Reads the inputs from a given input scene and swath parameters and returns a dictionary variables in the form
    that the workbench expects. Follows the conventions in 'read_scenario_med'

    Parameters
    ----------
    scene_file : str
        Not used; the path is taken from ``par.scene_file``.
    par : cfg
        input config object

    Returns
    -------
    tuple[Dict[str, npt.NDArray], float]
        A dictionary containing cleaned input variables in the format
        expected by the workbench and the spatial sampling period of
        the output.
    """

    scene_file      = getattr(par,'scene_file')
    track           = int(getattr(par,'orbit_num'))
    mode            = getattr(par,'mode')
    sys_cfg_file    = getattr(par,'mission_config_file')
    l1_resolution   = getattr(par,'l1_resolution')
    ascending       = getattr(par,'ascending')
    time            = datetime.datetime.strptime(getattr(par,'time'),'%Y-%m-%dT%H:%M')
    
    print('Reading scene data from', scene_file)
    data_in         = xr.open_dataset(scene_file)
    if "time" in data_in.dims:
        data_in     = data_in.sel(time=time)
   
    # Cut out swath of the given orbit, resample, and rotate
    scene           = data2swath(sys_cfg_file, data_in, track, grg_smp=l1_resolution, ascending=ascending, mode=mode)
    
    # Currents are not always provided
    if 'tsc_u' not in scene.data_vars:
        Warning('No current data found!')
        scene['tsc_u'] = scene['wnd_u'] * 0.0
        scene['tsc_v'] = scene['wnd_v'] * 0.0
    
    #FIXME: In the future, just return this xarray. For now convert to dictionary to match the other model readers
    wnd_u           = scene['wnd_u'].values
    wnd_v           = scene['wnd_v'].values
    tsc_u           = scene['tsc_u'].values
    tsc_v           = scene['tsc_v'].values
    lat             = scene['lat'].values
    lon             = scene['lon'].values
    rot_angle       = scene['rot_angle'].values

    dic_out = {
        'wnd': np.stack([wnd_u,wnd_v],axis=-1),
        'tsc': np.stack([tsc_u,tsc_v],axis=-1),
        'lon': lon, 
        'lat': lat,
        'az': scene.az.values,
        'grg': scene.grg.values,
        'grid_spacing': l1_resolution,
        'rot_angle': rot_angle}
    
    # Sea surface temperature
    if 'sst' in scene.data_vars:    
        sst = scene['sst'].values
        dic_out |= {'sst': sst}
    
    # Wave model wave breaking probability/fraction
    if 'wave_breaking' in scene.data_vars:
        wave_breaking = scene['wave_breaking'].values
        dic_out |= {'wave_breaking': wave_breaking}
        
    # Water depth
    if 'depth' in scene.data_vars:
        depth = scene['depth'].values
        dic_out |= {'depth': depth}
    
    return dic_out, l1_resolution
```

</details>
