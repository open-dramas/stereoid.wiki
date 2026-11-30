[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def spec_peak(u_10, fetch)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 283](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L283)

Return the peak wavenumber of a fetch-limited wind sea.

#### Parameters

- **u_10** (float or numpy.ndarray): Wind speed at 10 m in metres per second.
- **fetch** (float or numpy.ndarray): Fetch in metres.

#### Returns

- **float or numpy.ndarray**: Peak wavenumber in rad/m, following Elfouhaily et al. (1997), eqs. 3, 4 and 37.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`spec_peak`](stereoid.oceans.waves.wave_spectra.spec_peak)

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.
- [`stereoid.oceans.waves.wave_spectra.DandP_spread`](stereoid.oceans.waves.wave_spectra.DandP_spread) — Parameters ---------- k theta u_10 fetch
- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.

<details><summary>Show source</summary>

```python
def spec_peak(u_10, fetch):
    """Return the peak wavenumber of a fetch-limited wind sea.

    Parameters
    ----------
    u_10 : float or numpy.ndarray
        Wind speed at 10 m in metres per second.
    fetch : float or numpy.ndarray
        Fetch in metres.

    Returns
    -------
    float or numpy.ndarray
        Peak wavenumber in rad/m, following Elfouhaily et al. (1997), eqs. 3,
        4 and 37.
    """
    X_0 = 22e3  # Dimensionless fetch
    k_0 = g / u_10 ** 2
    # Eq. 4 (below)
    X = k_0 * fetch
    # Eq. 37: Inverse wave age
    Omega_c = 0.84 * np.tanh((X / X_0) ** (0.4)) ** (-0.75)
    # Eq. 3 (below)
    k_p = k_0 * Omega_c ** 2
    return k_p
```

</details>
