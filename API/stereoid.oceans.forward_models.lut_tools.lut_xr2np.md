[API](API) / [stereoid.oceans.forward_models.lut_tools](stereoid.oceans.forward_models.lut_tools)

*function* · **Workflows:** Inversion

```python
def lut_xr2np(lut, par, fill_value=1000.0)
```

Defined in [`stereoid/oceans/forward_models/lut_tools.py`, line 303](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/lut_tools.py#L303)

Convert a prepared xarray GMF into cached NumPy lookup arrays.

#### Parameters

- **lut** (xarray.Dataset): Cartesian lookup table with the polarization selected when required.
- **par** (drama.io.cfg.ConfigFile): Inversion configuration, including polarization mode.
- **fill_value** (float, default=1000): Replacement value for NaNs in lookup arrays.

#### Returns

- **dict**: Dictionary of NumPy observable arrays, wind grids, axis coordinates, and cached slices for each inverse-wave-age/incidence pair.

The function removes xarray indexing from the per-pixel retrieval loop.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) → [`lut_xr2np`](stereoid.oceans.forward_models.lut_tools.lut_xr2np)

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) — Find per-pixel wind and inverse wave age by minimizing GMF residuals.

<details><summary>Show source</summary>

```python
def lut_xr2np(lut, par, fill_value=1e3):
    """Convert a prepared xarray GMF into cached NumPy lookup arrays.

    Parameters
    ----------
    lut : xarray.Dataset
        Cartesian lookup table with the polarization selected when required.
    par : drama.io.cfg.ConfigFile
        Inversion configuration, including polarization mode.
    fill_value : float, default=1000
        Replacement value for NaNs in lookup arrays.

    Returns
    -------
    dict
        Dictionary of NumPy observable arrays, wind grids, axis coordinates,
        and cached slices for each inverse-wave-age/incidence pair.

    The function removes xarray indexing from the per-pixel retrieval loop.
    """

    # ------------------------------------------------------------
    # Coordinate vectors
    # ------------------------------------------------------------

    out                 = {}
    out["w_u"]          = lut.w_u.values.astype(np.float32)
    out["w_v"]          = lut.w_v.values.astype(np.float32)
    out["incidence"]    = lut.incidence.values.astype(np.float32)
    out["iwa"]          = lut.iwa.values.astype(np.float32)

    # ------------------------------------------------------------
    # Precompute wind grids
    # ------------------------------------------------------------

    out["wnd_u_grid"]   = out["w_u"][None, :]
    out["wnd_v_grid"]   = out["w_v"][:, None]

    # ------------------------------------------------------------
    # Convert LUT variables to numpy
    #
    # Expected dims:
    # (w_v, w_u, iwa, incidence, sat)
    # ------------------------------------------------------------


    lut             = lut.transpose("w_v","w_u","iwa","incidence","sat")
    out["nrcs"]     = np.nan_to_num(lut["nrcs"].values.astype(np.float32), nan=fill_value)
    out["cut_off"]  = np.nan_to_num(lut["cut_off"].values.astype(np.float32), nan=fill_value)
    out['macs']     = np.nan_to_num(lut["macs_ratio"].values.astype(np.float32), nan=fill_value)
    out["dop"]      = np.nan_to_num(lut["dop"].values.astype(np.float32), nan=fill_value)
    
    if getattr(par,'pol') == 'dual':
        out["nrcs"]     = np.nan_to_num(lut["nrcs"].isel(sat=slice(1,3)).values.astype(np.float32), nan=fill_value)
    else:
        out["nrcs"]     = np.nan_to_num(lut["nrcs"].values.astype(np.float32), nan=fill_value)

    # ------------------------------------------------------------
    # Cache incidence LUT slices
    # Prevents repeated slicing during retrieval.
    # ------------------------------------------------------------

    out["cache"] = {}

    n_iwa = out["nrcs"].shape[2]
    n_inc = out["nrcs"].shape[3]

    for iwa_ind in range(n_iwa):
        for inc_ind in range(n_inc):
            key = (iwa_ind, inc_ind)

            out["cache"][key] = {
                "nrcs": out["nrcs"][:, :, iwa_ind, inc_ind],
                "macs": out["macs"][:, :, iwa_ind, inc_ind],
                "cut_off": out["cut_off"][:, :, iwa_ind, inc_ind],
                "dop": out["dop"][:, :, iwa_ind, inc_ind],
            }

    return out
```

</details>
