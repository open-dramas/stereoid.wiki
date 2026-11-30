[API](API) / [stereoid.utils.tools](stereoid.utils.tools)

*function* · **Workflows:** Inversion

```python
def sort_dataset(ds)
```

Defined in [`stereoid/utils/tools.py`, line 204](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py#L204)

Put the satellite and polarization dimensions in canonical order.

#### Parameters

- **ds** (xarray.Dataset): Dataset with `sat` and `pol` coordinates.

#### Returns

- **xarray.Dataset**: ```
  Dataset ordered as ``sat = ['S1', 'HA', 'HB']`` and
  ``pol = ['m', 'M']``.
  ```

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`sort_dataset`](stereoid.utils.tools.sort_dataset)

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) — Retrieve wind vectors and wave Doppler from L1 observations and a GMF.
- [`stereoid.oceans.io.read_tools.read_L1_xr`](stereoid.oceans.io.read_tools.read_L1_xr) — Load L1b observations and resample L1c fields onto their grid.

<details><summary>Show source</summary>

```python
def sort_dataset(ds):
    """Put the satellite and polarization dimensions in canonical order.

    Parameters
    ----------
    ds : xarray.Dataset
        Dataset with ``sat`` and ``pol`` coordinates.

    Returns
    -------
    xarray.Dataset
        Dataset ordered as ``sat = ['S1', 'HA', 'HB']`` and
        ``pol = ['m', 'M']``.
    """
        
    # sat
    order = ['S1','HA','HB']
    ds = ds.sel(sat=order)

    # pol
    order = ['m','M']
    ds = ds.sel(pol=order)

    return ds
```

</details>
