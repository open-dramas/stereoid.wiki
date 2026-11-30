[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def elfouhaily(k, U_10, fetch)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 123](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L123)

Compute the omnidirectional Elfouhaily et al. (1997) wave spectrum.

#### Parameters

- **k** (numpy.ndarray): Wavenumber in rad/m.
- **U_10** (float): Wind speed at 10 m in metres per second.
- **fetch** (float): Fetch in metres.

#### Returns

- **numpy.ndarray**: Elevation spectrum `(B_l + B_h) / k**3`.

The long-wave curvature `B_l` and short-wave curvature `B_h` follow the equation numbers in the paper. As in McDaniel (2001), the Pierson-Moskowitz factor `L_pm` is applied to both.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily)

## Calls

- [`stereoid.oceans.waves.wave_spectra.__alpha_m_function`](stereoid.oceans.waves.wave_spectra.__alpha_m_function) — Return the generalized Phillips-Kitaigorodskii equilibrium parameter.
- [`stereoid.oceans.waves.wave_spectra.__gamma_function`](stereoid.oceans.waves.wave_spectra.__gamma_function) — Return the peak-enhancement factor of the Elfouhaily spectrum.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature`](stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature) — Parametric Elfouhaily long-wave curvature spectrum.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.
- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.

<details><summary>Show source</summary>

```python
def elfouhaily(k, U_10, fetch):
    """Compute the omnidirectional Elfouhaily et al. (1997) wave spectrum.

    Parameters
    ----------
    k : numpy.ndarray
        Wavenumber in rad/m.
    U_10 : float
        Wind speed at 10 m in metres per second.
    fetch : float
        Fetch in metres.

    Returns
    -------
    numpy.ndarray
        Elevation spectrum ``(B_l + B_h) / k**3``.

    The long-wave curvature ``B_l`` and short-wave curvature ``B_h`` follow the
    equation numbers in the paper. As in McDaniel (2001), the Pierson-Moskowitz
    factor ``L_pm`` is applied to both.
    """
    # Calculated variables
    k_m = 2 * np.pi / 0.017
    # Eq. 3 (below)
    k_0 = g / U_10 ** 2
    # Eq. 4 (below)
    X = k_0 * fetch
    # Eq. 37: Inverse wave age
    Omega_c = 0.84 * np.tanh((X / X_0) ** (0.4)) ** (-0.75)
    # Wave phase speed (assumes deep water)
    c = np.sqrt(g / k + S / rho * k)

    # B_l: Long-wave curvature spectrum
    # Note that in contrast to Elfouhaily's paper, the L_pm factor
    # is applied to the both B_l and B_h.

    # Eq. 3 (below)
    k_p = k_0 * Omega_c ** 2
    # Phase speed at the spectral peak
    c_p = np.sqrt(g / k_p + S / rho * k_p)
    # Eq. 32 (above): Inverse wave age parameter (dimensionless)
    Omega = U_10 / c_p
    # Eq. 34
    alpha_p = 6e-3 * np.sqrt(Omega)

    # Eq. 3 (below)
    sigma = 0.08 * (1. + 4. * Omega_c ** (-3.))
    Gamma = np.exp(-(np.sqrt(k / k_p) - 1.) ** 2 / (2. * sigma ** 2))
    # Eq. 3
    J_p = __gamma_function(Omega_c) ** Gamma
    # Eq. 2
    L_pm = np.exp(-5. / 4. * (k_p / k) ** 2)
    # Eq. 32
    F_p = L_pm * J_p * np.exp(-Omega / np.sqrt(10.) * (np.sqrt(k / k_p) - 1.))
    # Eq. 32
    B_l = 0.5 * alpha_p * c_p / c * F_p

    # B_s: Short-wave curvature spectrum
    # (McDaniel, 2001, above Equation 3.9)
    C_10 = (0.8 + 0.065 * U_10) * 1e-3
    # Eq. 61: Friction velocity
    ustar = np.sqrt(C_10) * U_10

    # Eq. 41 (above)
    c_m = np.sqrt(g / k_m + S / rho * k_m)
    # Eq. 41 (above)
    alpha_m = __alpha_m_function(ustar, c_m)
    # Eq. 41 with L_pm according to McDaniel, 2001 (in text below Equation 3.9)
    F_m = L_pm * np.exp(-0.25 * (k / k_m - 1.) ** 2)
    # Eq. 40
    B_h = 0.5 * alpha_m * c_m / c * F_m

    # Eq. 30 (Final spectrum)
    return (B_l + B_h) / k ** 3
```

</details>
