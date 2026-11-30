[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model)

*function* · **Workflows:** Forward model

```python
def tops_parameters(latitude: npt.ArrayLike, par_file_path: Path, burst_duration: float = BURST_DURATION, burst_overlap: float = BURST_OVERLAP) -> TOPSParameters
```

Defined in [`stereoid/instrument/tops_model.py`, line 686](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L686)

Build TOPS burst geometry and timing parameters for a latitude track.

#### Parameters

- **latitude** (numpy.typing.ArrayLike): Latitude samples along the processed track, in degrees.
- **par_file_path** (str or pathlib.Path): Path to the mission configuration file.
- **burst_duration** (float, default=BURST_DURATION): Duration of each burst in seconds.
- **burst_overlap** (float, default=BURST_OVERLAP): Temporal overlap between adjacent bursts in seconds.

#### Returns

- **TOPSParameters**: Burst lengths, overlap, incidence angles, slant ranges, and timing values required by the TOPS acquisition model.

The function derives ground speed and slant-range geometry from the orbit configuration and the supplied track latitudes.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`tops_parameters`](stereoid.instrument.tops_model.tops_parameters)

## Calls

- [`stereoid.instrument.tops_model.TOPSParameters`](stereoid.instrument.tops_model.TOPSParameters) — A class to store the TOPS burst parameters

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
def tops_parameters(
    latitude: npt.ArrayLike,
    par_file_path: Path,
    burst_duration: float = BURST_DURATION,
    burst_overlap: float = BURST_OVERLAP,
) -> TOPSParameters:
    """Build TOPS burst geometry and timing parameters for a latitude track.

    Parameters
    ----------
    latitude : numpy.typing.ArrayLike
        Latitude samples along the processed track, in degrees.
    par_file_path : str or pathlib.Path
        Path to the mission configuration file.
    burst_duration : float, default=BURST_DURATION
        Duration of each burst in seconds.
    burst_overlap : float, default=BURST_OVERLAP
        Temporal overlap between adjacent bursts in seconds.

    Returns
    -------
    TOPSParameters
        Burst lengths, overlap, incidence angles, slant ranges, and timing
        values required by the TOPS acquisition model.

    The function derives ground speed and slant-range geometry from the orbit
    configuration and the supplied track latitudes.
    """
    par_data    = cfg.ConfigFile(par_file_path)
    swath       = d_swath_geo.SingleSwath(par_file=par_file_path, orb_type="sunsync")
    qgeo        = d_geo.QuickRadarGeometry(swath.Horb, degrees=False)
    # Local earth radius at near range over an entire orbit
    r_e         = linalg.norm(swath.xyz[swath.asc_idx[0] : swath.asc_idx[-1], 0], axis=1) 
    cs          = CubicSpline(swath.lats[swath.asc_idx[0] : swath.asc_idx[-1], 0], r_e)
    r_e         = cs(latitude)
    inc_near    = np.deg2rad(par_data.IWS.inc_near)
    inc_far     = np.deg2rad(par_data.IWS.inc_far)
    n           = np.sqrt(d_constants.gm_earth / swath.a**3)
    theta_l     = qgeo.inc_to_look(inc_near[0])
    beta        = inc_near[0] - theta_l
    v_g         = r_e * n * np.cos(beta)
    v_s         = np.linalg.norm(swath.v_ecef[swath.asc_idx[0] : swath.asc_idx[-1]], axis=1)
    cs          = CubicSpline(swath.lats[swath.asc_idx[0] : swath.asc_idx[-1], 0], v_s)
    v_s         = cs(latitude)
    v_r         = np.sqrt(v_s * v_g)
    mean_ground_rectilinear_v = np.mean(v_r)
    burst_length    = mean_ground_rectilinear_v * burst_duration
    overlap_length  = mean_ground_rectilinear_v * burst_overlap
    nr_of_bursts    = 8
    
    # Calculate slant range
    cs = CubicSpline(
        swath.lats[swath.asc_idx[0] : swath.asc_idx[-1], 0],
        swath.R[swath.asc_idx[0] : swath.asc_idx[-1], 0],
    )
    r_s = cs(latitude)
    
    return TOPSParameters(
        burst_length,
        overlap_length,
        burst_duration,
        burst_overlap,
        nr_of_bursts,
        inc_near,
        inc_far,
        r_s,
        par_data.IWS.burst_length,
    )
```

</details>
