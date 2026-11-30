[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def phi_func(x)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 655](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L655)

Return the smooth step `x**4 / (1 + x**4)`.

#### Parameters

- **x** (float or numpy.ndarray): Normalized wavenumber.

#### Returns

- **float or numpy.ndarray**: Filter value between 0 and 1.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) → [`phi_func`](stereoid.oceans.waves.wave_spectra.phi_func)

## Called by

- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.
- [`stereoid.oceans.waves.wave_spectra.merge_spectra_polar`](stereoid.oceans.waves.wave_spectra.merge_spectra_polar) — Parameters ---------- B_lw: long-wave curvature B_sw: short-wave curvature k: wave number vector (1D) phi: wave direction (1D) k_l: wave number limit
- [`stereoid.oceans.waves.wave_spectra.tuning_param_wb`](stereoid.oceans.waves.wave_spectra.tuning_param_wb) — Return the tuning parameters of the Kudryavtsev short-wave spectrum.

<details><summary>Show source</summary>

```python
def phi_func(x):
    """Return the smooth step ``x**4 / (1 + x**4)``.

    Parameters
    ----------
    x : float or numpy.ndarray
        Normalized wavenumber.

    Returns
    -------
    float or numpy.ndarray
        Filter value between 0 and 1.
    """
    f = x ** 4 / (1 + x ** 4)
    return f
```

</details>
