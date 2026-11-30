[API](API) / [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

*function* · **Workflows:** Forward model

```python
def fit_cut_off(y, *p)
```

Defined in [`stereoid/oceans/forward_models/SAR_spectra.py`, line 1575](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/SAR_spectra.py#L1575)

Gaussian model of a normalized correlation function for cut-off fitting.

#### Parameters

- **y** (numpy.ndarray): Along-track lag in metres.
- **\*p** (float): Centre lag `y0` and cut-off wavelength `la`.

#### Returns

- **numpy.ndarray**: `exp(-pi**2 * (y - y0)**2 / la**2)`, for use with `scipy.optimize.curve_fit`.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) → [`fit_cut_off`](stereoid.oceans.forward_models.SAR_spectra.fit_cut_off)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) — Compute the azimuth cut-off and MACS from a long-wave spectrum.

<details><summary>Show source</summary>

```python
def fit_cut_off(y, *p):
    """Gaussian model of a normalized correlation function for cut-off fitting.

    Parameters
    ----------
    y : numpy.ndarray
        Along-track lag in metres.
    *p : float
        Centre lag ``y0`` and cut-off wavelength ``la``.

    Returns
    -------
    numpy.ndarray
        ``exp(-pi**2 * (y - y0)**2 / la**2)``, for use with
        ``scipy.optimize.curve_fit``.
    """
    y0, la = p
    return np.exp(-np.pi ** 2 * (y - y0) ** 2 / (la ** 2))
```

</details>
