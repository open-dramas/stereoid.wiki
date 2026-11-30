[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def filter_nrcs(nrcs, wnd_dir, wnd_norm, imacs, cut_off, incm, rfac, cov, dop=None)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 607](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L607)

Low-pass filter and decimate L1 observables and wind priors.

#### Parameters

- **nrcs, wnd_dir, wnd_norm, imacs, cut_off, incm** (numpy.ndarray): NRCS, prior direction/speed, MACS, cutoff, and incidence arrays.
- **rfac** (int): Spatial decimation factor for the current pyramid level.
- **cov, dop** (numpy.ndarray or None): Optional covariance and Doppler arrays to filter alongside the other observables.

#### Returns

- **tuple**: Decimated NRCS, wind direction, wind speed, MACS, incidence, cutoff, covariance, and Doppler arrays, in that order.

The function applies NaN-aware Gaussian filtering and converts the prior wind vector to filtered speed and direction before decimation. The Gaussian filter has a full width at half maximum of `rfac` pixels, the decimated pixel size.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`filter_nrcs`](stereoid.oceans.inversion.retrieval_tools.filter_nrcs)

## Calls

- [`stereoid.utils.tools.fwhm_to_sigma`](stereoid.utils.tools.fwhm_to_sigma) — Standard deviation of a Gaussian with full width at half maximum `fwhm`.
- [`stereoid.utils.tools.nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) — Apply Gaussian smoothing without treating missing values as zeros.

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) — Retrieve wind vectors and wave Doppler from L1 observations and a GMF.

<details><summary>Show source</summary>

```python
def filter_nrcs(
    nrcs, 
    wnd_dir, 
    wnd_norm,
    imacs, 
    cut_off, 
    incm, 
    rfac,
    cov,
    dop = None,
):
    """Low-pass filter and decimate L1 observables and wind priors.

    Parameters
    ----------
    nrcs, wnd_dir, wnd_norm, imacs, cut_off, incm : numpy.ndarray
        NRCS, prior direction/speed, MACS, cutoff, and incidence arrays.
    rfac : int
        Spatial decimation factor for the current pyramid level.
    cov, dop : numpy.ndarray or None
        Optional covariance and Doppler arrays to filter alongside the other
        observables.

    Returns
    -------
    tuple
        Decimated NRCS, wind direction, wind speed, MACS, incidence, cutoff,
        covariance, and Doppler arrays, in that order.

    The function applies NaN-aware Gaussian filtering and converts the prior
    wind vector to filtered speed and direction before decimation. The Gaussian
    filter has a full width at half maximum of ``rfac`` pixels, the decimated
    pixel size.
    """
    sigma = float(tools.fwhm_to_sigma(rfac))

    tmp = tools.nan_gaussian_filter(nrcs, sigma=sigma, axes=(0,1))
    lr_nrcs = tmp[::rfac, ::rfac, ...]
    
    if np.iscomplexobj(imacs):
        tmp_r = tools.nan_gaussian_filter(np.real(imacs), sigma=sigma, axes=(0,1))
        tmp_i = tools.nan_gaussian_filter(np.imag(imacs), sigma=sigma, axes=(0,1))
        lr_imacs = tmp_r[::rfac, ::rfac, ...] + 1j*tmp_i[::rfac, ::rfac, ...]
    else: 
        tmp = tools.nan_gaussian_filter(imacs, sigma=sigma, axes=(0,1))
        lr_imacs = tmp[::rfac, ::rfac, ...]

    tmp = tools.nan_gaussian_filter(cut_off, sigma=sigma, axes=(0,1))
    lr_cut_off = tmp[::rfac, ::rfac, ...]

    wnd_u = wnd_norm * np.cos(wnd_dir)
    wnd_v = wnd_norm * np.sin(wnd_dir)
    tmp_u = tools.nan_gaussian_filter(wnd_u, sigma=sigma, axes=(0,1))
    tmp_v = tools.nan_gaussian_filter(wnd_v, sigma=sigma, axes=(0,1))
    
    tmp_n = np.sqrt(tmp_u**2+tmp_v**2)
    lr_wnd_norm = tmp_n[::rfac, ::rfac]
    
    tmp_d = np.arctan2(tmp_v,tmp_u)
    lr_wnd_dir = tmp_d[::rfac, ::rfac]
    
    lr_incm = incm[::rfac]
    
    if cov is not None:
        tmp = tools.nan_gaussian_filter(cov, sigma=sigma, axes=(0,1))
        lr_cov = tmp[::rfac, ::rfac]
    else:
        lr_cov = None        
    
    if dop is not None:
        tmp = tools.nan_gaussian_filter(dop, sigma=sigma, axes=(0,1))
        lr_dop = tmp[::rfac, ::rfac]
    else:
        lr_dop = None
        
    return lr_nrcs, lr_wnd_dir, lr_wnd_norm, lr_imacs, lr_incm, lr_cut_off, lr_cov, lr_dop
```

</details>
