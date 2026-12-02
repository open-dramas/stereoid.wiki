[API](API) / [stereoid.oceans.forward_models.backscatter_doppler_tools](stereoid.oceans.forward_models.backscatter_doppler_tools)

*function* · **Workflows:** Forward model

```python
def resample_l1(data, osr)
```

Defined in [`stereoid/oceans/forward_models/backscatter_doppler_tools.py`, line 990](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/backscatter_doppler_tools.py#L990)

Upsample an L1 field in azimuth and ground range.

#### Parameters

- **data** (xarray.DataArray): Field on `(az, grg, sat, pol)`.
- **osr** (int): Oversampling ratio applied to both spatial dimensions.

#### Returns

- **da_resampled** (xarray.DataArray): Linearly interpolated field on the finer grid, with `resolution` and `posting` attributes in metres.
- **d_grg_new** (float): New ground-range posting in metres.
- **d_az_new** (float): New azimuth posting in metres.

Each input pixel is split into `osr` samples per dimension, centred on the input pixel centre, so the fine grid stays registered to the input grid. The outer half pixel is linearly extrapolated.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`resample_l1`](stereoid.oceans.forward_models.backscatter_doppler_tools.resample_l1)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
def resample_l1(data,osr):
    """Upsample an L1 field in azimuth and ground range.

    Parameters
    ----------
    data : xarray.DataArray
        Field on ``(az, grg, sat, pol)``.
    osr : int
        Oversampling ratio applied to both spatial dimensions.

    Returns
    -------
    da_resampled : xarray.DataArray
        Linearly interpolated field on the finer grid, with ``resolution`` and
        ``posting`` attributes in metres.
    d_grg_new : float
        New ground-range posting in metres.
    d_az_new : float
        New azimuth posting in metres.

    Each input pixel is split into ``osr`` samples per dimension, centred on the
    input pixel centre, so the fine grid stays registered to the input grid. The
    outer half pixel is linearly extrapolated.
    """
    grg             = data.grg.to_numpy()
    az              = data.az.to_numpy()
    d_grg_new       = (grg[1] - grg[0]) / osr
    d_az_new        = (az[1] - az[0]) / osr

    offsets = np.arange(osr) - (osr - 1) / 2
    az_new  = (az[:, np.newaxis] + offsets * d_az_new).ravel()
    grg_new = (grg[:, np.newaxis] + offsets * d_grg_new).ravel()

    extrap          = {"fill_value": "extrapolate"}
    da_resampled    = (data.interp(az=az_new, method="linear", kwargs=extrap)
                           .interp(grg=grg_new, method="linear", kwargs=extrap))

    da_resampled = da_resampled.assign_attrs(
        resolution=(az[1] - az[0]), resolution_units="m", posting=d_az_new, posting_units="m"
    )
    return da_resampled, d_grg_new, d_az_new
```

</details>
