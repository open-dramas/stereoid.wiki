[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def tuning_param_wb(u_star, C, k)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 672](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L672)

Return the tuning parameters of the Kudryavtsev short-wave spectrum.

#### Parameters

- **u_star** (float): Friction velocity in metres per second.
- **C** (numpy.ndarray): Phase speed.
- **k** (numpy.ndarray): Wavenumber in rad/m.

#### Returns

- **alpha** (numpy.ndarray): Saturation-level parameter.
- **n** (numpy.ndarray): Exponent of the spectral balance, blended between 1 and `n_g` around the wavenumber `k_gamma / 4`.
- **C_b** (numpy.ndarray): Wind-growth parameter (Kudryavtsev et al., 2003, eq. 19; 2005, eq. 17).

Values are zero where `k = 0`. Constants follow Yurovskaya et al. (2013).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`Rascle2014_currents`](stereoid.oceans.waves.high_resolution_var.Rascle2014_currents) → [`tuning_param_wb`](stereoid.oceans.waves.wave_spectra.tuning_param_wb)

## Calls

- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.waves.wave_spectra.phi_func`](stereoid.oceans.waves.wave_spectra.phi_func) — Return the smooth step `x**4 / (1 + x**4)`.

## Called by

- [`stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar`](stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar) — Compute dual-polarization DopRIM components for a polar wave spectrum.
- [`stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar) — Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates.
- [`stereoid.oceans.waves.high_resolution_var.Rascle2014_currents`](stereoid.oceans.waves.high_resolution_var.Rascle2014_currents) — Compute short-wave modulation transfer functions for current gradients.
- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.

<details><summary>Show source</summary>

```python
def tuning_param_wb(u_star, C, k):
    """Return the tuning parameters of the Kudryavtsev short-wave spectrum.

    Parameters
    ----------
    u_star : float
        Friction velocity in metres per second.
    C : numpy.ndarray
        Phase speed.
    k : numpy.ndarray
        Wavenumber in rad/m.

    Returns
    -------
    alpha : numpy.ndarray
        Saturation-level parameter.
    n : numpy.ndarray
        Exponent of the spectral balance, blended between 1 and ``n_g`` around
        the wavenumber ``k_gamma / 4``.
    C_b : numpy.ndarray
        Wind-growth parameter (Kudryavtsev et al., 2003, eq. 19; 2005, eq. 17).

    Values are zero where ``k = 0``. Constants follow Yurovskaya et al. (2013).
    """
    # inverse k
    I = k > 0
    k_inv = np.where(I, 1 / k, 0)

    # filter function
    k_gamma = np.sqrt(g * co.rho_w / co.gamma)  # wave number of minimum phase velocity (from Elfouhaily et al. 1997)
    k_b = 1 / 4 * k_gamma
    f = np.zeros(k.shape)
    #f[I] = (1 + np.tanh(2 * (np.log(k[I]) - np.log(k_b)))) / 2
    f[I] = phi_func(k[I]/k_b)

    # tuning parameter n
    n = np.zeros(k.shape)
    n[I] = 1 / ((1 - 1 / co.n_g) * f[I] + 1 / co.n_g)

    # roughness scale Kudry et al. (2003) eq. 21
    z0 = co.a_star * u_star ** 2 / g + co.a_v * co.nu_a / u_star

    # growth parameter (below eq. 17, Kydry et al. 2005 and eq. 19 in 2003)
    C_b = np.zeros(k.shape)
    C_b[I] = 1.5 * co.rho_a / co.rho_w * (1 / co.Kappa * np.log(np.pi * k_inv[I] / z0) - C[I] / u_star)
    # C_b[ C_b < 0 ] = 0

    # tuning parameter alpha
    alpha = np.zeros(k.shape)
    alpha[I] = np.exp(np.log(co.a) - np.log(co.Cm_b) / n[I])

    return alpha, n, C_b
```

</details>
