[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*function* · **Workflows:** Forward model

```python
def _elfouhaily_long_wave_curvature(k, phi, u_10, phi_w, fetch)
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 66](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L66)

Parametric Elfouhaily long-wave curvature spectrum.

Used as a stable substitute for the WW3 long-wave spectrum, solely for computing the wave-breaking fraction q, which is far more sensitive to local discontinuities/noise in the long-wave spectrum than the rest of the SAR spectrum computation.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`_elfouhaily_long_wave_curvature`](stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature)

## Calls

- [`stereoid.oceans.waves.wave_spectra.DandP_spread`](stereoid.oceans.waves.wave_spectra.DandP_spread) — Parameters ---------- k theta u_10 fetch
- [`stereoid.oceans.waves.wave_spectra.elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily) — Compute the omnidirectional Elfouhaily et al. (1997) wave spectrum.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.

<details><summary>Show source</summary>

```python
def _elfouhaily_long_wave_curvature(k, phi, u_10, phi_w, fetch):
    """Parametric Elfouhaily long-wave curvature spectrum.

    Used as a stable substitute for the WW3 long-wave spectrum, solely for
    computing the wave-breaking fraction q, which is far more sensitive to
    local discontinuities/noise in the long-wave spectrum than the rest of
    the SAR spectrum computation.
    """
    kgrid, phigrid = np.meshgrid(k, phi)
    deltaphi = np.angle(np.exp(1j * (phigrid - phi_w)))
    S_elf = np.where(
        kgrid > 0,
        swave_spectra.DandP_spread(kgrid, deltaphi, u_10, fetch) * swave_spectra.elfouhaily(kgrid, u_10, fetch) / kgrid,
        0,
    )
    return kgrid ** 4 * S_elf
```

</details>
