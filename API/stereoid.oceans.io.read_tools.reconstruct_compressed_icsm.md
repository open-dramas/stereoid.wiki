[API](API) / [stereoid.oceans.io.read_tools](stereoid.oceans.io.read_tools)

*function* · **Workflows:** Forward model

```python
def reconstruct_compressed_icsm(path, vars=['cospec_r', 'crspec_r', 'crspec_i'])
```

Defined in [`stereoid/oceans/io/read_tools.py`, line 7](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/read_tools.py#L7)

Opens ICSM NetCDF file and reconstructs symmetric SAR spectra.

#### Parameters

- **path** (str or Path): Path to NetCDF file.
- **vars** (iterable of str): Names of variables to reconstruct.

#### Returns

- **xr.Dataset**: Dataset with reconstructed symmetric variables.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`_wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) → [`reconstruct_compressed_icsm`](stereoid.oceans.io.read_tools.reconstruct_compressed_icsm)

## Called by

- [`stereoid.oceans.postprocessing._wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) — Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader).

<details><summary>Show source</summary>

```python
def reconstruct_compressed_icsm(
    path,
    vars = ["cospec_r", "crspec_r", "crspec_i"],
):
    """
    Opens ICSM NetCDF file and reconstructs symmetric SAR spectra.

    Parameters
    ----------
    path : str or Path
        Path to NetCDF file.
    vars : iterable of str
        Names of variables to reconstruct.
    Returns
    -------
    xr.Dataset
        Dataset with reconstructed symmetric variables.
    """
    icsm_in = xr.open_dataset(path,engine='h5netcdf',chunks={})
    new_vars = {}
    kx = np.append(-np.flip(icsm_in['kx'].values[1:]), icsm_in['kx'].values)

    for var in vars:
        neg = icsm_in[var].isel(kx=slice(1, None))
        neg = neg.isel(kx=slice(None, None, -1),ky=slice(None,None,-1))
        neg = neg.assign_coords(kx=-neg['kx'])
        neg = neg.assign_coords(ky=icsm_in['ky'])
        if var == "crspec_i":
            neg = -1*neg
        full = xr.concat([neg, icsm_in[var]], dim="kx",join='outer')
        full = full.assign_coords(kx=kx)
        new_vars[var] = full
        
    icsm = xr.Dataset(new_vars, coords={**icsm_in.coords, "kx": kx})

    return icsm
```

</details>
