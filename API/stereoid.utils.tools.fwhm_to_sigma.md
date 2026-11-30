[API](API) / [stereoid.utils.tools](stereoid.utils.tools)

*function* · **Workflows:** Forward model · Inversion

```python
def fwhm_to_sigma(fwhm)
```

Defined in [`stereoid/utils/tools.py`, line 259](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py#L259)

Standard deviation of a Gaussian with full width at half maximum `fwhm`.

```
Used to set the Gaussian filter for a target resolution: a filter with
``sigma = fwhm_to_sigma(res)`` has a full width at half maximum of ``res``
(in the same units, e.g. pixels).
```

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`fwhm_to_sigma`](stereoid.utils.tools.fwhm_to_sigma)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`filter_nrcs`](stereoid.oceans.inversion.retrieval_tools.filter_nrcs) → [`fwhm_to_sigma`](stereoid.utils.tools.fwhm_to_sigma)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.
- [`stereoid.oceans.inversion.retrieval_tools.filter_nrcs`](stereoid.oceans.inversion.retrieval_tools.filter_nrcs) — Low-pass filter and decimate L1 observables and wind priors.
- [`stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop) — Estimate the wave Doppler from the two companion receive polarizations.

<details><summary>Show source</summary>

```python
def fwhm_to_sigma(fwhm):
    """Standard deviation of a Gaussian with full width at half maximum ``fwhm``.

    Used to set the Gaussian filter for a target resolution: a filter with
    ``sigma = fwhm_to_sigma(res)`` has a full width at half maximum of ``res``
    (in the same units, e.g. pixels).
    """
    return np.asarray(fwhm) / (2 * np.sqrt(2 * np.log(2)))
```

</details>
