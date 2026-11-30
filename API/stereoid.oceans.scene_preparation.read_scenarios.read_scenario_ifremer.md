[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def read_scenario_ifremer(ncfiles: Tuple[Path, Path, Path], smp_out=None, rot_angle=0) -> tuple[Dict[str, npt.NDArray], float]
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 408](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L408)

Read the inputs from the Ifremer scene on the west coast of France, clean them and return a dictionary variables in the form that the workbench expects.

#### Parameters

- **ncfiles** (tuple of Path): File path(s) to the Ifremer scene NetCDF file(s). The first entry of the tuple should be the path to the file with the outpus of the MARC forecasting system, which contains the sea-surface height anomaly. The second entry should be the outputs from the AROME model, containing the sea-surface temperature. The final entry should be the file containing the outputs of WaveWatch III.
- **smp_out** (float): The desired spatial sampling period of the output.
- **rot_angle** (float): Rotation angle in degrees.

#### Returns

- **tuple[Dict[str, npt.NDArray], float]**: A dictionary containing cleaned input variables in the format expected by the workbench and the spatial sampling period of the output.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.oceans.scene_preparation.read_scenarios._resample_model_data`](stereoid.oceans.scene_preparation.read_scenarios._resample_model_data) — Linearly resample the observable using dramas resampling function. This is an internal function meant to be used when reading model inputs.
- [`stereoid.oceans.scene_preparation.read_scenarios.calculate_resampled_locations`](stereoid.oceans.scene_preparation.read_scenarios.calculate_resampled_locations) — Calculate resampled locations for a given input shape and desired sampling period.
- [`stereoid.oceans.scene_preparation.read_scenarios.haversine`](stereoid.oceans.scene_preparation.read_scenarios.haversine) — Calculate the great circle distance between two points on the earth (specified in decimal degrees)

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def read_scenario_ifremer(
    ncfiles: Tuple[Path, Path, Path],
    smp_out = None,
    rot_angle = 0,
) -> tuple[Dict[str, npt.NDArray], float]:
    """Read the inputs from the Ifremer scene on the west coast of
    France, clean them and return a dictionary variables in the form
    that the workbench expects.

    Parameters
    ----------
    ncfiles : tuple of Path
        File path(s) to the Ifremer scene NetCDF file(s). The first
        entry of the tuple should be the path to the file with the
        outpus of the MARC forecasting system, which contains the
        sea-surface height anomaly. The second entry should be the
        outputs from the AROME model, containing the sea-surface
        temperature. The final entry should be the file containing the
        outputs of WaveWatch III.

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
    mars_ds, mars_3d_ds, ww3_ds = map(xr.open_dataset, ncfiles)
    # Use the SSHA grid as the reference
    lon, lat = mars_ds.longitude.to_numpy(), mars_ds.latitude.to_numpy()
    time = mars_ds.time.isel(time=0).values
    ssha_da = mars_ds.DELTA_XE.sel(time=time)
    ssha = ssha_da.to_numpy()
    tsc_u_component = mars_ds.U.sel(time=time).to_numpy()
    tsc_v_component = mars_ds.V.sel(time=time).to_numpy()
    # The MARS dataset has the NaN values over cells that correspond
    # to land. Use that as a mask for the WW3 dataset.
    ocean_mask = ~np.isnan(ssha)
    hs = ww3_ds.hs.sel(time=time)
    hs_mask = hs > 0
    lon_ww3 = ww3_ds.longitude.to_numpy()
    lat_ww3 = ww3_ds.latitude.to_numpy()
    # Construct the current vector
    tsc_v = np.zeros(tsc_v_component.shape + (2,))
    tsc_v[..., 0] = tsc_u_component
    tsc_v[..., 1] = tsc_v_component
    # Get the winds from WW3
    wind_u_component = ww3_ds.uwnd.sel(time=time).where(hs_mask).to_numpy()
    wind_v_component = ww3_ds.vwnd.sel(time=time).where(hs_mask).to_numpy()
    # WW3 uses a triangular mesh. Put the winds on the same regular
    # grid as the data from MARS.
    wind_u_component = griddata(
        (lon_ww3, lat_ww3), wind_u_component, (lon, lat), method="linear"
    )
    wind_v_component = griddata(
        (lon_ww3, lat_ww3), wind_v_component, (lon, lat), method="linear"
    )
    # Construct the wind vector
    wind_v = np.zeros_like(tsc_v)
    wind_v[..., 0] = np.where(ocean_mask, wind_u_component, np.nan)
    wind_v[..., 1] = np.where(ocean_mask, wind_v_component, np.nan)
    hs = ww3_ds.hs.sel(time=time).where(hs_mask).to_numpy()
    hs = griddata((lon_ww3, lat_ww3), hs, (lon, lat), method="linear")
    # Get the SST from MARS-3D.
    sst = mars_3d_ds.TEMP.sel(time=time, level=0, method="nearest").to_numpy()
    # MARS-3D is on 2.5 km grid. Interploate the SST to the MARS-2D grid.
    # Dims of SST are (lat, lon). Transpose to have the same order as
    # the other variables.
    sst_interpolator = RegularGridInterpolator(
        (
            mars_3d_ds.longitude.isel(nj=0).to_numpy(),
            mars_3d_ds.latitude.isel(ni=0).to_numpy(),
        ),
        sst.T,
    )
    sst = sst_interpolator((lon, lat))
    # From this point on, all inputs are on the MARS_2D grid.
    # Calculate the azimuth sampling from the lat-lon grid of MARS.
    dx = haversine(lon[0, 0], lat[0, 0], lon[0, 1], lat[0, 1])
    dy = haversine(lon[0, 0], lat[0, 0], lon[1, 0], lat[1, 0])
    if smp_out is None:
        smp_out = dx
    else:
        data_to_resample = (wind_v, hs, tsc_v, sst, ssha, lon, lat)
        xo, yo = calculate_resampled_locations(tsc_v.shape, dx, dy, smp_out)
        # Resample.
        wind_v, hs, tsc_v, sst, ssha, lon, lat = map(
            lambda data: _resample_model_data(data, xo, yo),
            data_to_resample,
        )

    if not math.isclose(rot_angle, 0):
        tsc_v = np.nan_to_num(tsc_v)
        hs = np.nan_to_num(hs)
        wind_v = np.nan_to_num(wind_v)
        sst = np.nan_to_num(sst)
        ssha = np.nan_to_num(ssha)
        wind_v = np.stack(
            [
                ndimage.rotate(wind_v[:, :, 0], rot_angle, cval=np.nan),
                ndimage.rotate(wind_v[:, :, 1], rot_angle, cval=np.nan),
            ],
            axis=-1,
        )
        wind_v = ma.masked_invalid(wind_v)
        tsc_v = np.stack([ndimage.rotate(tsc_v[:, :, 0], rot_angle, cval=np.nan),
                          ndimage.rotate(tsc_v[:, :, 1], rot_angle, cval=np.nan)],axis=-1)
        tsc_v = ma.masked_invalid(tsc_v)
        rot_m = np.array([[np.cos(np.radians(rot_angle)), np.sin(np.radians(rot_angle))],
                          [-np.sin(np.radians(rot_angle)), np.cos(np.radians(rot_angle))]])
        wind_v = np.einsum("lk,ijk->ijl", rot_m, wind_v)
        tsc_v = np.einsum("lk,ijk->ijl", rot_m, tsc_v)
        sst = ndimage.rotate(sst, rot_angle, cval=np.nan)
        sst = ma.masked_invalid(sst)
        ssha = ndimage.rotate(ssha, rot_angle, cval=np.nan)
        ssha = ma.masked_invalid(ssha)
        hs = ndimage.rotate(hs, rot_angle, cval=np.nan)
        hs = ma.masked_invalid(hs)
        lat = ndimage.rotate(lat, rot_angle, mode="nearest")
        lon = ndimage.rotate(lon, rot_angle, mode="nearest")
        
    dic_out = {
        "tsc": tsc_v,
        "wnd": wind_v,
        "sst": sst,
        "ssha": ssha,
        "hs": hs,
        "lon": lon,
        "lat": lat,
        "grid_spacing": smp_out,
    }
    return dic_out, smp_out
```

</details>
