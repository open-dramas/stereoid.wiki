[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def fetch_from_kp(k_p, u_10)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 257](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L257)

Estimate fetch from the spectral peak wavenumber.

#### Parameters

- **k_p** (float or numpy.ndarray): Peak wavenumber in rad/m.
- **u_10** (float or numpy.ndarray): Wind speed at 10 m in metres per second.

#### Returns

- **float or numpy.ndarray**: Fetch in metres, from inverting the fetch-limited growth law for the dimensionless peak frequency.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`fetch_from_kp`](stereoid.oceans.waves.wave_spectra.fetch_from_kp)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.

<details><summary>Show source</summary>

```python
def fetch_from_kp(k_p,u_10):
    """Estimate fetch from the spectral peak wavenumber.

    Parameters
    ----------
    k_p : float or numpy.ndarray
        Peak wavenumber in rad/m.
    u_10 : float or numpy.ndarray
        Wind speed at 10 m in metres per second.

    Returns
    -------
    float or numpy.ndarray
        Fetch in metres, from inverting the fetch-limited growth law for the
        dimensionless peak frequency.
    """
    omega_p     = np.sqrt(k_p*9.81)
    omega_n     = omega_p * u_10 / 9.81
    omega0      = 15
    qf          = -0.275
    fetch_n     = (omega_n / omega0) ** (1 / qf)
    fetch       = (fetch_n * u_10**2)/9.81
    
    return fetch
```

</details>
