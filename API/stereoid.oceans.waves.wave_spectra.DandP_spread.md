[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def DandP_spread(k, theta, u_10, fetch)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 312](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L312)

#### Parameters

- **k**: theta
- **u_10**: fetch

#### Returns

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`DandP_spread`](stereoid.oceans.waves.wave_spectra.DandP_spread)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.oceans.waves.wave_spectra.spec_peak`](stereoid.oceans.waves.wave_spectra.spec_peak) — Return the peak wavenumber of a fetch-limited wind sea.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature`](stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature) — Parametric Elfouhaily long-wave curvature spectrum.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.
- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.

<details><summary>Show source</summary>

```python
def DandP_spread(k, theta, u_10, fetch):
    """

    Parameters
    ----------
    k
    theta
    u_10
    fetch

    Returns
    -------

    """

    # Based on chapter 6 in Holthuijsen (2007): Waves in oceanic and coastal waters
    # Only use this function for deep-water waves

    # some conversions
    g = 9.81
    omega = np.sqrt(g * k)
    f = 2 * np.pi * omega
    k_p = spec_peak(u_10, fetch)
    omega_p = np.sqrt(g * k_p)
    f_p = 2 * np.pi * omega_p

    # angular spread
    sigma = np.radians(26.9 * (f / f_p) ** -1.05)
    sigma[f >= f_p] = np.radians(26.9 * (f[f >= f_p] / f_p) ** 0.68)
    # FIXME: I set constraints on s and sigma to avoid blowing up and limit discontinuities, not sure this is correct
    sigma[sigma > np.radians(50)]=np.radians(50)

    # width parameter
    s = 2 / sigma ** 2 - 1

    # normalization factor
    A2 = sp.special.gamma(s + 1) / (sp.special.gamma(s + 0.5) * 2 * np.sqrt(np.pi))

    # directional distribution
    D = np.where(s > 0.0, A2 * np.cos(0.5 * theta) ** (2 * s),0)

    return D
```

</details>
