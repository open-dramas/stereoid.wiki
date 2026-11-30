[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def __alpha_m_function(ustar, c_m)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 99](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L99)

Return the generalized Phillips-Kitaigorodskii equilibrium parameter.

#### Parameters

- **ustar** (float): Friction velocity in metres per second.
- **c_m** (float): Phase speed at the gravity-capillary peak in metres per second.

#### Returns

- **float**: `alpha_m` of Elfouhaily et al. (1997), eq. 44.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily) → [`__alpha_m_function`](stereoid.oceans.waves.wave_spectra.__alpha_m_function)

## Called by

- [`stereoid.oceans.waves.wave_spectra.elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily) — Compute the omnidirectional Elfouhaily et al. (1997) wave spectrum.

<details><summary>Show source</summary>

```python
def __alpha_m_function(ustar, c_m):
    """Return the generalized Phillips-Kitaigorodskii equilibrium parameter.

    Parameters
    ----------
    ustar : float
        Friction velocity in metres per second.
    c_m : float
        Phase speed at the gravity-capillary peak in metres per second.

    Returns
    -------
    float
        ``alpha_m`` of Elfouhaily et al. (1997), eq. 44.
    """
    # Eq. 44
    if ustar < c_m:
        alpha_m = 1e-2 * (1. + np.log(ustar / c_m))
    else:
        alpha_m = 1e-2 * (1. + 3. * np.log(ustar / c_m))

    return alpha_m
```

</details>
