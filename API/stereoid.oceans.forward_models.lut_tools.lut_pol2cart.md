[API](API) / [stereoid.oceans.forward_models.lut_tools](stereoid.oceans.forward_models.lut_tools)

*function* · **Workflows:** Inversion

```python
def lut_pol2cart(lut_in, wind_dir, wind_speed, incidence, iwa, uv_step=0.25, inc_step=0.5, iwa_step=0.5, method='linear', fill_value=np.nan)
```

Defined in [`stereoid/oceans/forward_models/lut_tools.py`, line 176](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/lut_tools.py#L176)

Transform a polar wind LUT to Cartesian coordinates and resample its axes.

#### Parameters

- **lut_in** (numpy.ndarray): Lookup values whose trailing dimensions are wind direction and speed.
- **wind_dir** (numpy.ndarray): Wind-direction grid in degrees.
- **wind_speed** (numpy.ndarray): Wind-speed grid in metres per second.
- **incidence** (numpy.ndarray): Incidence-angle grid in degrees.
- **iwa** (numpy.ndarray): Inverse-wave-age grid.
- **uv_step** (float, default=0.25): Cartesian wind-component grid spacing in metres per second.
- **inc_step** (float, default=0.5): Output incidence-angle spacing in degrees when refining the grid.
- **iwa_step** (float, default=0.5): Output inverse-wave-age spacing when refining the grid.
- **method** (str, default='linear'): Interpolation method used for the polar-to-Cartesian transform.
- **fill_value** (float, default=numpy.nan): Value assigned outside the source grid.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray, numpy.ndarray, numpy.ndarray]**: Resampled lookup values, Cartesian wind-u and wind-v coordinates, and the resulting incidence and inverse-wave-age grids.

The function wraps the periodic direction axis, interpolates each table onto Cartesian wind coordinates, and optionally refines incidence and IWA.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) → [`lut_pol2cart`](stereoid.oceans.forward_models.lut_tools.lut_pol2cart)

## Called by

- [`stereoid.oceans.forward_models.lut_tools.prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) — Interpolate a polar wind GMF onto a Cartesian wind-vector grid.

<details><summary>Show source</summary>

```python
def lut_pol2cart(
    lut_in,
    wind_dir,
    wind_speed,
    incidence,
    iwa,
    uv_step=0.25,
    inc_step=0.5,
    iwa_step=0.5,
    method="linear",
    fill_value=np.nan,
):
    """Transform a polar wind LUT to Cartesian coordinates and resample its axes.

    Parameters
    ----------
    lut_in : numpy.ndarray
        Lookup values whose trailing dimensions are wind direction and speed.
    wind_dir : numpy.ndarray
        Wind-direction grid in degrees.
    wind_speed : numpy.ndarray
        Wind-speed grid in metres per second.
    incidence : numpy.ndarray
        Incidence-angle grid in degrees.
    iwa : numpy.ndarray
        Inverse-wave-age grid.
    uv_step : float, default=0.25
        Cartesian wind-component grid spacing in metres per second.
    inc_step : float, default=0.5
        Output incidence-angle spacing in degrees when refining the grid.
    iwa_step : float, default=0.5
        Output inverse-wave-age spacing when refining the grid.
    method : str, default='linear'
        Interpolation method used for the polar-to-Cartesian transform.
    fill_value : float, default=numpy.nan
        Value assigned outside the source grid.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray, numpy.ndarray, numpy.ndarray]
        Resampled lookup values, Cartesian wind-u and wind-v coordinates, and
        the resulting incidence and inverse-wave-age grids.

    The function wraps the periodic direction axis, interpolates each table
    onto Cartesian wind coordinates, and optionally refines incidence and IWA.
    """

    # Make Cartesian grid
    umax            = wind_speed.max()
    n               = int(2 * np.ceil(umax / uv_step)) + 1
    u               = np.linspace(-umax, umax, n)
    v               = np.linspace(-umax, umax, n)
    ug, vg          = np.meshgrid(u, v, indexing="xy")

    # Cartesian to polar
    wspd            = np.sqrt(ug**2 + vg**2)
    wdir            = np.degrees(np.arctan2(vg, ug))
    wdir            = np.mod(wdir, 360)

    # Wrap periodic dimension
    wind_dir        = np.asarray(wind_dir)

    # Remove duplicate periodic endpoint if present
    if np.isclose(wind_dir[0], 0) and np.isclose(wind_dir[-1], 360):
        wind_dir    = wind_dir[:-1]
        lut_in      = lut_in[..., :-1, :]

    # Periodic extension
    wind_dir_ext    = np.concatenate([[wind_dir[-1] - 360], wind_dir, [wind_dir[0] + 360]])
    data_ext        = np.concatenate([lut_in[..., -1:, :], lut_in, lut_in[..., :1, :]], axis=-2)

    # Interpolation points
    pts             = np.stack([wdir.ravel(), wspd.ravel()], axis=-1)

    # Flatten leading dims
    leading_shape   = lut_in.shape[:-2]
    data_flat       = data_ext.reshape(-1, data_ext.shape[-2], data_ext.shape[-1])
    lut_out         = np.empty((data_flat.shape[0], v.size, u.size), dtype=lut_in.dtype)

    # Interpolate
    for i in range(data_flat.shape[0]):
        interp = RegularGridInterpolator(
            (wind_dir_ext, wind_speed),
            data_flat[i],
            method=method,
            bounds_error=False,
            fill_value=fill_value,
        )
        lut_out[i] = interp(pts).reshape(v.size, u.size)

    # Restore dimensions
    lut_out = lut_out.reshape(*leading_shape, v.size, u.size)

    # IWA interpolation
    if iwa_step < np.abs(iwa[1]-iwa[0]):
        iwa_new = np.arange(iwa.min(), iwa.max() + iwa_step, iwa_step)

        f = interp1d(
            iwa,
            lut_out,
            axis=-4,          # iwa axis after conversion
            kind="linear",
            bounds_error=False,
            fill_value=np.nan,
        )
        lut_out = f(iwa_new)
    else:
        iwa_new = iwa
    
    # Incidence angle interpolation
    if inc_step < np.abs(incidence[1]-incidence[0]):
        inc_new = np.arange(incidence.min(), incidence.max() + inc_step, inc_step)

        f = interp1d(
            incidence,
            lut_out,
            axis=-3,          # incidence axis after conversion
            kind="linear",
            bounds_error=False,
            fill_value=np.nan,
        )
        lut_out = f(inc_new)
    else:
        inc_new = incidence

    return lut_out, u, v, inc_new, iwa_new
```

</details>
