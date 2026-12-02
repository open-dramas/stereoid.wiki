[API](API) / [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

*function* · **Workflows:** Forward model · Inversion

```python
def read_scenario_DALES_KNMI(ncfile, smp_out=500, wind_adjustment_func=dummy_wind_adjustment, SST0=292, rot_angle=0, add_margin=22000.0)
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios.py`, line 660](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py#L660)

Read a KNMI DALES large-eddy-simulation wind scene.

#### Parameters

- **ncfile** (str or os.PathLike): NetCDF file with `U10`, `V10`, `w10`, `latitude` and `longitude` on a cross-track grid.
- **smp_out** (float, default=500): Target sampling in metres; data are smoothed and decimated to it.
- **wind_adjustment_func** (callable, default=dummy_wind_adjustment): Function `(u, v) -> (u, v)` applied to the wind components.
- **SST0** (float, default=292): Uniform sea-surface temperature in kelvin.
- **rot_angle** (float, default=0): Rotation of the scene in degrees.
- **add_margin** (float, default=22e3): Margin in metres padded with the mean wind around the scene.

#### Returns

- **dic_out** (dict): Scene with `tsc` (zero currents), `wnd`, `sst`, `lon`, `lat`, `grid_spacing` and `rot_angle`.
- **smp_out** (float): Actual output sampling in metres.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_DALES_KNMI`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_DALES_KNMI)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_DALES_KNMI`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_DALES_KNMI)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def read_scenario_DALES_KNMI(
    ncfile,
    smp_out=500,
    wind_adjustment_func=dummy_wind_adjustment,
    SST0=292,
    rot_angle=0,
    add_margin=22e3,
):
    """Read a KNMI DALES large-eddy-simulation wind scene.

    Parameters
    ----------
    ncfile : str or os.PathLike
        NetCDF file with ``U10``, ``V10``, ``w10``, ``latitude`` and
        ``longitude`` on a cross-track grid.
    smp_out : float, default=500
        Target sampling in metres; data are smoothed and decimated to it.
    wind_adjustment_func : callable, default=dummy_wind_adjustment
        Function ``(u, v) -> (u, v)`` applied to the wind components.
    SST0 : float, default=292
        Uniform sea-surface temperature in kelvin.
    rot_angle : float, default=0
        Rotation of the scene in degrees.
    add_margin : float, default=22e3
        Margin in metres padded with the mean wind around the scene.

    Returns
    -------
    dic_out : dict
        Scene with ``tsc`` (zero currents), ``wnd``, ``sst``, ``lon``, ``lat``,
        ``grid_spacing`` and ``rot_angle``.
    smp_out : float
        Actual output sampling in metres.
    """
    swind = xr.open_dataset(ncfile)
    dx = 1e3 * (swind.cross_track.values[1] - swind.cross_track.values[0])
    u = np.flip(np.transpose(swind.U10.values), axis=1)
    v = np.flip(np.transpose(swind.V10.values), axis=1)
    z = np.flip(np.transpose(swind.Wind_height.values), axis=1)
    u, v = wind_adjustment_func(u, v)
    w = np.flip(np.transpose(swind.w10.values), axis=1)
    lat = np.flip(np.transpose(swind.latitude.values), axis=1)
    lon = np.flip(np.transpose(swind.longitude.values), axis=1)
    if int(np.floor(smp_out / dx)) > 1:
        # dec = int(np.floor(smp_out / dx))
        dec = int(np.round(smp_out / dx))
        smp_out = dec * dx
        smp0 = int(dec / 2)
        u = drtls.smooth(u, dec)
        v = drtls.smooth(v, dec)
        w = drtls.smooth(w, dec)
        u = u[smp0:-1:dec, smp0:-1:dec]
        v = v[smp0:-1:dec, smp0:-1:dec]
        w = w[smp0:-1:dec, smp0:-1:dec]
        lat = lat[smp0:-1:dec, smp0:-1:dec]
        lon = lon[smp0:-1:dec, smp0:-1:dec]

    if int(add_margin / smp_out) > 0:
        shp = u.shape
        asmpl = int(add_margin / smp_out)
        shp_out = (shp[0] + 2 * asmpl, shp[1] + 2 * asmpl)
        u_ = np.zeros(shp_out) + np.mean(u)
        u_[asmpl : asmpl + shp[0], asmpl : asmpl + shp[1]] = u
        u = u_
        v_ = np.zeros(shp_out) + np.mean(v)
        v_[asmpl : asmpl + shp[0], asmpl : asmpl + shp[1]] = v
        v = v_

        lat_ = np.arange(shp_out[0]) * (lat[1, 0] - lat[0, 0])
        lat = lat_.reshape((shp_out[0], 1)) + np.zeros_like(u) - lat_[asmpl] + lat[0, 0]
        lon_ = np.arange(shp_out[1]) * (lon[0, 1] - lon[0, 0])
        lon = lon_.reshape((1, shp_out[1])) + np.zeros_like(u) - lon_[asmpl] + lon[0, 0]

    wind_v = np.stack([u, v], axis=-1)
    tsc_v = np.zeros_like(wind_v)
    sst = np.zeros_like(u) + SST0

    if rot_angle != 0:
        wind_v[np.isnan(wind_v)] = 0
        tsc_v[np.isnan(tsc_v)] = 0
        sst[np.isnan(sst)] = 25
        wind_v = np.stack(
            [
                ndimage.rotate(wind_v[:, :, 0], rot_angle),
                ndimage.rotate(wind_v[:, :, 1], rot_angle),
            ],
            axis=-1,
        )
        tsc_v = np.stack(
            [
                ndimage.rotate(tsc_v[:, :, 0], rot_angle),
                ndimage.rotate(tsc_v[:, :, 1], rot_angle),
            ],
            axis=-1,
        )
        sst = ndimage.rotate(sst, rot_angle)
        lat = ndimage.rotate(lat, rot_angle)
        lon = ndimage.rotate(lon, rot_angle)
        rot_m = np.array(
            [
                [np.cos(np.radians(rot_angle)), np.sin(np.radians(rot_angle))],
                [-np.sin(np.radians(rot_angle)), np.cos(np.radians(rot_angle))],
            ]
        )
        wind_v = np.einsum("lk,ijk->ijl", rot_m, wind_v)
        tsc_v = np.einsum("lk,ijk->ijl", rot_m, tsc_v)

    dic_out = {
        "tsc": tsc_v,
        "wnd": wind_v,
        "sst": sst,
        "lon": lon,
        "lat": lat,
        "grid_spacing": smp_out,
        "rot_angle": rot_angle,
    }
    return dic_out, smp_out
```

</details>
