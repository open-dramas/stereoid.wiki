[API](API) / [stereoid.utils.tools](stereoid.utils.tools)

*function* · **Workflows:** Forward model · Inversion

```python
def nan_gaussian_filter(data, sigma, axes=(0, 1))
```

Defined in [`stereoid/utils/tools.py`, line 268](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py#L268)

Apply Gaussian smoothing without treating missing values as zeros.

#### Parameters

- **data** (numpy.ndarray): Input array that may contain NaNs.
- **sigma** (float or sequence[float]): Gaussian standard deviation supplied to SciPy's filter.
- **axes** (tuple[int, ...], default=(0, 1)): Axes along which to apply the filter.

#### Returns

- **numpy.ndarray**: Smoothed array with NaNs retained where no finite samples contribute.

The function filters zero-filled data and a finite-value mask separately, then divides the filtered values by their local valid-sample weights.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.
- [`stereoid.oceans.inversion.retrieval_tools.filter_nrcs`](stereoid.oceans.inversion.retrieval_tools.filter_nrcs) — Low-pass filter and decimate L1 observables and wind priors.
- [`stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop) — Estimate the wave Doppler from the two companion receive polarizations.
- [`stereoid.oceans.inversion.retrieval_tools.retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) — Retrieve wind vectors and wave Doppler from L1 observations and a GMF.
- [`stereoid.oceans.io.read_tools.read_L1_xr`](stereoid.oceans.io.read_tools.read_L1_xr) — Load L1b observations and resample L1c fields onto their grid.
- [`stereoid.utils.tools.nan_gradient_filter`](stereoid.utils.tools.nan_gradient_filter) — Estimate the gradient of noisy data that may contain NaNs.

<details><summary>Show source</summary>

```python
def nan_gaussian_filter(data, sigma, axes=(0,1)):
    """Apply Gaussian smoothing without treating missing values as zeros.

    Parameters
    ----------
    data : numpy.ndarray
        Input array that may contain NaNs.
    sigma : float or sequence[float]
        Gaussian standard deviation supplied to SciPy's filter.
    axes : tuple[int, ...], default=(0, 1)
        Axes along which to apply the filter.

    Returns
    -------
    numpy.ndarray
        Smoothed array with NaNs retained where no finite samples contribute.

    The function filters zero-filled data and a finite-value mask separately,
    then divides the filtered values by their local valid-sample weights.
    """
    mask = np.isfinite(data).astype(float)
    data_filled = np.nan_to_num(data, nan=0.0)

    num = gaussian_filter(data_filled, sigma=sigma, mode='nearest', axes=axes)
    den = gaussian_filter(mask,        sigma=sigma, mode='nearest', axes=axes)

    with np.errstate(invalid='ignore', divide='ignore'):
        result = num / den
        result[den == 0] = np.nan

    return result
```

</details>
