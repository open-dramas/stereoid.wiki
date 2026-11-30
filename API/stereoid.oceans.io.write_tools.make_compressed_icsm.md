[API](API) / [stereoid.oceans.io.write_tools](stereoid.oceans.io.write_tools)

*function* · **Workflows:** Forward model

```python
def make_compressed_icsm(icsm)
```

Defined in [`stereoid/oceans/io/write_tools.py`, line 801](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/write_tools.py#L801)

Reduce the storage size of an ICSM (SAR spectra) dataset.

#### Parameters

- **icsm** (xarray.Dataset): SAR co- and cross-spectra on `(az, grg, sat, pol, kx, ky)`.

#### Returns

- **xarray.Dataset**: Dataset restricted to `kx >= 0`, which loses no information because the spectra are conjugate-symmetric, with spectral variables rounded to three significant digits.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`save_l1c`](stereoid.oceans.io.write_tools.save_l1c) → [`make_compressed_icsm`](stereoid.oceans.io.write_tools.make_compressed_icsm)

## Calls

- [`stereoid.oceans.io.write_tools.quantize_significant`](stereoid.oceans.io.write_tools.quantize_significant) — Quantize array `x` to `sig` significant digits (relative precision).

## Called by

- [`stereoid.oceans.io.write_tools.save_l1c`](stereoid.oceans.io.write_tools.save_l1c) — Write selected L1c SAR-spectrum products to the run directory.

<details><summary>Show source</summary>

```python
def make_compressed_icsm(icsm):
    """Reduce the storage size of an ICSM (SAR spectra) dataset.

    Parameters
    ----------
    icsm : xarray.Dataset
        SAR co- and cross-spectra on ``(az, grg, sat, pol, kx, ky)``.

    Returns
    -------
    xarray.Dataset
        Dataset restricted to ``kx >= 0``, which loses no information because
        the spectra are conjugate-symmetric, with spectral variables rounded to
        three significant digits.
    """

    # Reduce the size of the ICSM product
    
    # Drop the negative half of the kx domain
    icsm = icsm.where(icsm['kx']>=0,drop=True)
    
    # Quantize to a certain number of significant digits
    vars = ["cospec_r","crspec_r","crspec_i","cospec_r_nf","crspec_r_nf","crspec_i_nf"]
    vars_in_ds = [v for v in vars if v in icsm]
    for var in vars_in_ds:
        icsm[var] = (('az','grg','sat','pol','kx','ky'), quantize_significant(icsm[var].values,sig=3))
    
    return icsm
```

</details>
