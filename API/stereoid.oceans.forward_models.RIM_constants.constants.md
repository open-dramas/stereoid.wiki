[API](API) / [stereoid.oceans.forward_models.RIM_constants](stereoid.oceans.forward_models.RIM_constants)

*class* · **Workflows:** Forward model

```python
class constants()
```

Defined in [`stereoid/oceans/forward_models/RIM_constants.py`, line 5](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/RIM_constants.py#L5)

Physical and empirical constants for the Kudryavtsev spectrum and RIM model.

Attributes are class-level constants, for example `g` (gravity), `gamma` (surface tension), `eps_w` (dielectric constant of sea water), `c` (speed of light), `f_c` and `la_r` (radar carrier frequency and wavelength), and the breaking-wave and saturation parameters of Kudryavtsev et al. (2003, 2005, 2014, 2019, 2023). Each attribute is commented with its source in the class body.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`constants`](stereoid.oceans.forward_models.RIM_constants.constants)

## Called by

- [`stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar`](stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar) — Compute dual-polarization DopRIM components for a polar wave spectrum.
- [`stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar`](stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar) — Transfer function for RAR bistatic kx: array Wave number in range ky: array Wave number in azimuth theta_t: float angle in rad theta_r: float angle in rad alpha: float rotation angle in rad mtf = 'Schulz': str MTF type choose between Schulz, RIM, Fresnel phi_w = 0: float Wind direction in rad u10 = 15: float Waves? S_ky = 0: float kx_ku = 0: float ky_ku = 0: float dks_ku = 0: float fetch = 100E3: float
- [`stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar) — Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates.
- [`stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar`](stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar) — Compute cross-polarized Bragg and breaking-wave NRCS components.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.
- [`stereoid.oceans.waves.high_resolution_var.Rascle2014_currents`](stereoid.oceans.waves.high_resolution_var.Rascle2014_currents) — Compute short-wave modulation transfer functions for current gradients.
- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.
- [`stereoid.oceans.waves.wave_spectra.integral_wb_polar`](stereoid.oceans.waves.wave_spectra.integral_wb_polar) — Compute the wave-breaking energy term on a polar wavenumber grid.
- [`stereoid.oceans.waves.wave_spectra.tuning_param_wb`](stereoid.oceans.waves.wave_spectra.tuning_param_wb) — Return the tuning parameters of the Kudryavtsev short-wave spectrum.

<details><summary>Show source</summary>

```python
class constants:
    """Physical and empirical constants for the Kudryavtsev spectrum and RIM model.

    Attributes are class-level constants, for example ``g`` (gravity),
    ``gamma`` (surface tension), ``eps_w`` (dielectric constant of sea water),
    ``c`` (speed of light), ``f_c`` and ``la_r`` (radar carrier frequency and
    wavelength), and the breaking-wave and saturation parameters of
    Kudryavtsev et al. (2003, 2005, 2014, 2019, 2023). Each attribute is
    commented with its source in the class body.
    """
    # some constants
    g = 9.81 # gravitational constant
    gamma = 0.07275  # surface tension
    eps_w = complex(73, 18)  # dielectric constant water
    c = scipy.constants.c # speed-of-light
    f_c = 5.405E9 # carrier frequency (hardcoded)
    la_r = c / f_c  # wavelength C-band radar (hardcoded)
    s_wb = np.sqrt( 0.19 )  # square of the mean square slope of enhanced surface roughness (Kudryavtsev et al, 2003)
    eps_wb = 5E-3  # ratio of vert. to horiz. scale of breaking zone (Kudry et al, 2003)
    theta_wb = 5E-2  # mean tilt of non-Bragg scattering (Kudryavtsev et al, 2003)
    n_g = 5  # power number (Kudryavtsev et al, 2014)
    #alpha_g = 4E-3  # some constant (Kudryavtsev et al, 2005)
    a = 4E-3#5E-3  # saturation level (Kydry et al, 2014)
    rho_w = 1000  # density of sea water
    c_q = 8 # constant for wave breaking (Kudry et al, 2003)
    Kappa = 0.4  # Van Karman constant (Kudry et al, 2003, eq. 19)
    a_star = 0.018  # (Kudry et al, 2003, eq. 21)
    a_v = 0.1  # (Kudry et al, 2003, eq. 21)
    rho_a = 1.225 # air density at sea level
    nu_a = 1.47E-5  # kinematic viscosity air
    d = 1 / 4 # two-scale cut for Bragg (Kudry et al. 2005)
    b_r = 0.1  # minimum wavelength ratio to radar wavenumber
    nu = 1.15E-6  # kinematic viscosity
    c_beta_Y = 1.2E-3 # empirical constant (appendix, Yurovskaya et al., 2013)
    c_b_w_K = 1.2E-2  # empirical constant (below eq. 20, Kudry et al., 2005)
    c_b_w = 2.7E-2 # empirical constant (below eq. A3, Kudry et al., 2014)
    c_b_w_Y = 4.5E-3  # empirical constant (below eq. A4, Kudry et al., 2014)
    B_wb = 1E-2 # (Kudryavtsev et al. 2019)
    m_k = -9/2 # Hansen et al. (2012)
    c_sn=4.5E-3 # cross-pol parameter for Bragg scattering (eq. A4, Kudryavtsev et al. 2019)
    Cm_b = 0.04  # mean value of C_b over transition interval (below A14, Yurovskaya et al. (2013))
    u10_to_driftvel = 0.009  # relation between U10 and effective surface drift velocity, Quilfen '98'
    drift_vel_offset = 0.011  # constant not explicitly mentioned in Quilfen '98'
    c_beta=0.04 # is actually the same as Cm_b, but we use it for Kudryavtsev et al. (2023)
    n_k = -4.5  # nobody knows what this number should be (Kudryavtsev et al. 2023) (I think it is a typo, should be m_k)
```

</details>
