[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def read_scenario_med(ncfile: str, smp_out=1000.0, rot_angle=0.0) -> Tuple[dict, float]
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 206](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L206)

Read the inputs from Mediteranean CROCO model and return a dictionary variables in the form that the workbench expects.

#### Parameters

- **ncfile** (string): File path to Mediteranean NetCDF scene file.
- **smp_out** (float): The desired spatial sampling period of the output.
- **rot_angle** (float): Rotation angle in degrees.

#### Returns

- **tuple[Dict[str, npt.NDArray], float]**: A dictionary containing cleaned input variables in the format expected by the workbench and the spatial sampling period of the output.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_med`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_med)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_med`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_med)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def read_scenario_med(ncfile: str, 
                      smp_out = 1000.0,
                      rot_angle = 0.0
                     ) -> Tuple[dict, float]:
    """Read the inputs from Mediteranean CROCO model and return a dictionary variables in the form
    that the workbench expects.

    Parameters
    ----------
    ncfile : string
        File path to Mediteranean NetCDF scene file. 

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
    wnd = np.stack((data_in['uwnd'].values, data_in['vwnd'].values),axis=-1)
    
    lat = data_in['lat'].to_numpy()
    lon = data_in['lon'].to_numpy()

    # Currents are not always provided
    if 'u' in data_in.data_vars:
        tsc = np.stack((data_in['u'].values, data_in['v'].values),axis=-1)
        # tsc = np.stack((data_in['utsc'].isel(time=t).values, data_in['vtsc'].isel(time=t).values),axis=-1)
    else:
        Warning('No current data found!')
        tsc = np.zeros_like(wnd)
    
    # Sea surface temperature
    if 'sst' in data_in.data_vars:    
        sst = data_in['sst'].values
    
    # WW3 wave breaking probability    
    if 'wbt' in data_in.data_vars:
        wave_breaking = data_in['wbt'].values
        
    # Water depth
    if 'depth' in data_in.data_vars:
        depth = data_in['depth'].values
    
    # Spatial sampling
    cos_lat = np.cos(np.radians(lat[0]))

    dx = np.sqrt((np.radians(lon[1] - lon[0]) * cos_lat * cnst.r_earth) ** 2 
               + (np.radians(lat[1] - lat[0]) * cnst.r_earth) ** 2)

    dy = np.sqrt((np.radians(lon[1] - lon[0]) * cos_lat * cnst.r_earth) ** 2 
               + (np.radians(lat[1] - lat[0]) * cnst.r_earth) ** 2)

    # Interpolate and resample
    if smp_out is None:
        smp_out = dx
    else:
        # Resample
        nxo = int(np.floor(wnd.shape[1] * dx / smp_out))
        nyo = int(np.floor(wnd.shape[0] * dy / smp_out))
        xo = np.arange(nxo) * smp_out / dx
        yo = np.arange(nyo) * smp_out / dy

        wnd = drtls.linresample(drtls.linresample(wnd, xo, axis=1, extrapolate=True), yo, axis=0, extrapolate=True)
        tsc = drtls.linresample(drtls.linresample(tsc, xo, axis=1, extrapolate=True), yo, axis=0, extrapolate=True)
        lon = drtls.linresample(lon, xo, extrapolate=True)
        lat = drtls.linresample(lat, yo, extrapolate=True)
        
        if 'sst' in data_in.data_vars:
            sst = drtls.linresample(drtls.linresample(sst, xo, axis=1, extrapolate=True), yo, axis=0, extrapolate=True)
            
        if 'wbt' in data_in.data_vars:
            wave_breaking = drtls.linresample(drtls.linresample(wave_breaking, xo, axis=1, extrapolate=True), yo, axis=0, extrapolate=True)
            
        if 'depth' in data_in.data_vars:
            depth = drtls.linresample(drtls.linresample(depth, xo, axis=1, extrapolate=True), yo, axis=0, extrapolate=True)

    # 2D lat/lon grids
    lon, lat = np.meshgrid(lon, lat)

    # Rotate to align with satellite track    
    if not math.isclose(rot_angle, 0):
        tsc = np.nan_to_num(tsc)
        wnd = np.nan_to_num(wnd)

        wnd = np.stack([ndimage.rotate(wnd[:, :, 0], rot_angle, cval=np.nan),
                        ndimage.rotate(wnd[:, :, 1], rot_angle, cval=np.nan)],axis=-1)
        wnd = ma.masked_invalid(wnd)
        
        tsc = np.stack([ndimage.rotate(tsc[:, :, 0], rot_angle, cval=np.nan),
                        ndimage.rotate(tsc[:, :, 1], rot_angle, cval=np.nan)],axis=-1,)
        tsc = ma.masked_invalid(tsc)
        
        rot_m = np.array([[ np.cos(np.radians(rot_angle)), np.sin(np.radians(rot_angle))],
                          [-np.sin(np.radians(rot_angle)), np.cos(np.radians(rot_angle))]]
                         )
        wnd = np.einsum("lk,ijk->ijl", rot_m, wnd)
        tsc = np.einsum("lk,ijk->ijl", rot_m, tsc)

        if 'sst' in data_in.data_vars:
            sst = np.nan_to_num(sst)
            sst = ndimage.rotate(sst, rot_angle, cval=np.nan)
            sst = ma.masked_invalid(sst)

        if 'wbt' in data_in.data_vars:
            wave_breaking = np.nan_to_num(wave_breaking)
            wave_breaking = ndimage.rotate(wave_breaking, rot_angle, cval=np.nan)
            wave_breaking = ma.masked_invalid(wave_breaking)
            
        if 'depth' in data_in.data_vars:
            depth = np.nan_to_num(depth)
            depth = ndimage.rotate(depth, rot_angle, cval=np.nan)
            # depth = ma.masked_invalid(depth)

        lat = ndimage.rotate(lat, rot_angle, mode="nearest")
        lon = ndimage.rotate(lon, rot_angle, mode="nearest")
        
        # Mask coastlines?
        mask = tsc[:,:,0]**2 + tsc[:,:,1]**2 > 1e-6
        wnd = np.where(mask[:, :, np.newaxis], wnd, np.nan)
        tsc = np.where(mask[:, :, np.newaxis], tsc, np.nan)

    dic_out = {
        'tsc': tsc, 
        'wnd': wnd,
        'lon': lon, 
        'lat': lat,
        'grid_spacing': smp_out,
        'rot_angle': rot_angle*np.ones_like(lon)
    }
    
    if 'sst' in data_in.data_vars:
        dic_out |= {'sst': sst}
        
    if 'wbt' in data_in.data_vars:
        dic_out |= {'wave_breaking': wave_breaking}
        
    if 'depth' in data_in.data_vars:
        dic_out |= {'depth': depth}
    
    return dic_out, smp_out
```

</details>
