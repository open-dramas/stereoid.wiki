[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def __gamma_function(Omega_c)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 73](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L73)

Return the peak-enhancement factor of the Elfouhaily spectrum.

#### Parameters

- **Omega_c** (float): Inverse wave age.

#### Returns

- **float**: `gamma` of Elfouhaily et al. (1997), eq. 3. Values outside 0.84 &lt; Omega_c &lt; 5 raise a warning and use the value for 5.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily) → [`__gamma_function`](stereoid.oceans.waves.wave_spectra.__gamma_function)

## Called by

- [`stereoid.oceans.waves.wave_spectra.elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily) — Compute the omnidirectional Elfouhaily et al. (1997) wave spectrum.

<details><summary>Show source</summary>

```python
def __gamma_function(Omega_c):
    """Return the peak-enhancement factor of the Elfouhaily spectrum.

    Parameters
    ----------
    Omega_c : float
        Inverse wave age.

    Returns
    -------
    float
        ``gamma`` of Elfouhaily et al. (1997), eq. 3. Values outside
        0.84 < Omega_c < 5 raise a warning and use the value for 5.
    """
    # Eq. 3 (below)
    if (Omega_c > 0.84) and (Omega_c < 1.0):
        gamma = 1.7
    elif (Omega_c > 1.0) and (Omega_c < 5.0):
        gamma = 1.7 + 6. * np.log10(Omega_c)
    else:
        warnings.warn('Omega_c is out of range. Returning  value for 5.0', RuntimeWarning)
        gamma = 1.7 + 6. * np.log10(5.0)

    return gamma
```

</details>
