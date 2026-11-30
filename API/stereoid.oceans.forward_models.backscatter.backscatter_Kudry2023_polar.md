[API](API) / [stereoid.oceans.forward_models.backscatter](stereoid.oceans.forward_models.backscatter)

*function* · **Workflows:** Forward model

```python
def backscatter_Kudry2023_polar(S, k, phi, k_r, phi_w=0, theta=np.deg2rad(35), u_10=10, S_q: Optional[np.ndarray] = None)
```

Defined in [`stereoid/oceans/forward_models/backscatter.py`, line 12](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/backscatter.py#L12)

Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates.

#### Parameters

- **S** (numpy.ndarray): Elevation spectrum used for the backscatter terms.
- **k** (numpy.ndarray): Radial wavenumber samples.
- **phi** (numpy.ndarray): Wave directions relative to cross-track, in radians.
- **k_r** (float): Radar wavenumber corrected for the bistatic geometry.
- **phi_w** (float, default=0): Wind direction in radians.
- **theta** (float, default=35 degrees in radians): Incidence angle in radians.
- **u_10** (float, default=10): Wind speed in metres per second.
- **S_q** (numpy.ndarray, optional): Alternate spectrum used only to calculate the wave-breaking fraction.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray, float]**: Specular/Bragg/breaking NRCS components, their incidence-angle derivatives, and the wave-breaking fraction.

The function evaluates the model's specular, Bragg, and breaking-wave contributions and estimates the fraction of the surface covered by breakers.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) → [`backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar)

## Calls

- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.forward_models.backscatter.scattering_coeff`](stereoid.oceans.forward_models.backscatter.scattering_coeff) — Return the magnitude of the Bragg scattering coefficient.
- [`stereoid.oceans.waves.wave_spectra.tuning_param_wb`](stereoid.oceans.waves.wave_spectra.tuning_param_wb) — Return the tuning parameters of the Kudryavtsev short-wave spectrum.

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar`](stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar) — Transfer function for RAR bistatic kx: array Wave number in range ky: array Wave number in azimuth theta_t: float angle in rad theta_r: float angle in rad alpha: float rotation angle in rad mtf = 'Schulz': str MTF type choose between Schulz, RIM, Fresnel phi_w = 0: float Wind direction in rad u10 = 15: float Waves? S_ky = 0: float kx_ku = 0: float ky_ku = 0: float dks_ku = 0: float fetch = 100E3: float
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) — Evaluate monostatic backscatter and Doppler for a polar wave spectrum.
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar) — Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum.

<details><summary>Show source</summary>

```python
def backscatter_Kudry2023_polar(S, k, phi, k_r, phi_w=0, theta=np.deg2rad(35), u_10=10, S_q: Optional[np.ndarray] = None):
    """Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates.

    Parameters
    ----------
    S : numpy.ndarray
        Elevation spectrum used for the backscatter terms.
    k : numpy.ndarray
        Radial wavenumber samples.
    phi : numpy.ndarray
        Wave directions relative to cross-track, in radians.
    k_r : float
        Radar wavenumber corrected for the bistatic geometry.
    phi_w : float, default=0
        Wind direction in radians.
    theta : float, default=35 degrees in radians
        Incidence angle in radians.
    u_10 : float, default=10
        Wind speed in metres per second.
    S_q : numpy.ndarray, optional
        Alternate spectrum used only to calculate the wave-breaking fraction.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray, float]
        Specular/Bragg/breaking NRCS components, their incidence-angle
        derivatives, and the wave-breaking fraction.

    The function evaluates the model's specular, Bragg, and breaking-wave
    contributions and estimates the fraction of the surface covered by breakers.
    """

    # gradients and grids
    dk = np.gradient(k)
    dphi = (phi[1] - phi[0]) * np.ones(len(phi))
    k, phi = np.meshgrid(k, phi)
    dk, dphi = np.meshgrid(dk, dphi)

    # wind stress
    u_star = u_10 * np.sqrt((0.8 + 0.065 * u_10) * 1e-3)

    # angular frequency and some conversions
    k_inv = 1 / k
    k_inv[0, 0] = 0
    C = np.sqrt(co.g / k + co.gamma * k / co.rho_w)
    C[0, 0] = 0  # phase velocity

    k_d = co.d * k_r
    k_wb = 2 * np.pi / 0.3  # Kudry et al. 2005, above eq. 19
    k_wb_r = np.min((co.b_r * k_r, k_wb))

    # spectral conversions
    # we have to be careful, single sided B might be required
    B = k ** 4 * S  # saturation spectrum used for the main NRCS terms
    B[0, 0] = 0
    if S_q is None:
        B_q = B
    else:
        B_q = k ** 4 * S_q
        B_q[0, 0] = 0

    # determine k_p
    I_kp = np.argmax(np.sum(S, axis=0))
    k_p = k[0,I_kp]
    k_l = 10*k_p

    ### specular scattering
    # FIXME: not considered for now, do not use this script at low incident angles
    sigma_sp = 0

    #### Bragg scattering
    # set of slopes, incidence angles and a new set of wave numbers for Bragg scattering
    # the probability density function for n
    I = k < k_d
    s_br = np.sqrt(np.sum(np.cos(phi[I]) ** 2 * k[I] ** 3 * S[I] * dk[I] * dphi[I]))
    # print(s_br)
    nk = 400  # hardcoded
    n = np.linspace(-5 * s_br, 5 * s_br, nk, endpoint=True)
    dn = n[1] - n[0]
    P = 1 / (np.sqrt(2 * np.pi) * s_br) * np.exp(-0.5 * n ** 2 / s_br ** 2)

    # incidence angles and a new set of wave numbers for Bragg scattering
    dtheta = 1E-10
    theta_prime = theta - np.arctan(n)
    theta_prime2 = theta - np.arctan(n) + dtheta
    I2 = np.absolute(theta_prime2) < np.pi / 2
    P2 = P[I2]
    I = np.absolute(theta_prime) < np.pi / 2
    P = P[I]  # angles larger than 90 degree cannot exist
    theta_prime = theta_prime[I]
    theta_prime2 = theta_prime2[I2]
    k_b = 2 * k_r * np.sin(theta_prime)  # check this np.absolute()
    k_b2 = 2 * k_r * np.sin(theta_prime2)  # check this np.absolute()
    # print(k_b)

    # reflection coefficients (for each local incidence angle)
    G_VV = scattering_coeff(theta_prime, pol='V')
    G_HH = scattering_coeff(theta_prime, pol='H')

    # recompute the spectrum for the wave numbers k_b # this has to be fixed, it works with a double sided spectrum
    # FIXME: we assume the radar direction is 0, so we can simply interpolate at index 0
    I = np.argmin(np.absolute(phi[:, 0]))
    Ipi = 0
    Sr_temp = 0.5 * S[I, :] + 0.5 * S[Ipi, :]
    Sr_bragg = np.interp(k_b, k[I, :], Sr_temp)
    # Sr_bragg = 10 ** np.interp(np.log10(k_b), np.log10(k[I, :]), np.log10(Sr_temp))
    # k_b_temp=2 * k_r * np.sin(theta)

    # compute bragg scattering for each wave number k_b, eq. 3, Kudry et al. (2005)
    s_bragg_VV = 16 * np.pi * k_r ** 4 * np.absolute(G_VV) ** 2 * Sr_bragg
    s_bragg_HH = 16 * np.pi * k_r ** 4 * np.absolute(G_HH) ** 2 * Sr_bragg

    # Bragg scattering (integrate over certain limits to exclude specular reflections)
    I_lim = 2 * k_r * np.sin(np.absolute(theta_prime)) >= k_d  # eq. 4, Kudry et al. (2005)
    sigma_br_VV = np.sum(s_bragg_VV[I_lim] * P[I_lim] * dn)  # eq. 3, Kudry et al. (2005)
    sigma_br_HH = np.sum(s_bragg_HH[I_lim] * P[I_lim] * dn)  # eq. 3, Kudry et al. (2005)

    # derivative of Bragg scattering
    # FIXME: not fully consistent with the original DopRIM (in Doppler.py), where we use ds_0brdt for the derivative
    Sr2_bragg = np.interp(k_b2, k[I, :], Sr_temp)
    G2_VV = scattering_coeff(theta_prime2, pol='V')
    G2_HH = scattering_coeff(theta_prime2, pol='H')
    s2_bragg_VV = 16 * np.pi * k_r ** 4 * np.absolute(G2_VV) ** 2 * Sr2_bragg
    s2_bragg_HH = 16 * np.pi * k_r ** 4 * np.absolute(G2_HH) ** 2 * Sr2_bragg
    # I_lim = 2 * k_r * np.sin(np.absolute(theta_prime2)) >= k_d  # eq. 4, Kudry et al. (2005)
    dsigmadt_br_VV = 1 / sigma_br_VV * (np.sum(s2_bragg_VV[I_lim] * P2[I_lim] * dn) - sigma_br_VV) / dtheta
    dsigmadt_br_HH = 1 / sigma_br_HH * (np.sum(s2_bragg_HH[I_lim] * P2[I_lim] * dn) - sigma_br_HH) / dtheta
    # print(dsigmadt_br_VV,dsigmadt_br_HH)

    #### wave breaking
    # NRCS and tilting function
    dtheta = 1E-5  # equation 60, Kudry et al. (2003)
    # Note, below eq. 60 they make claims that the below is -3.4 an -8.8 at theta=40,45 deg, this is not exactly correct
    s_0wb = (1 / np.cos(theta)) ** 4 / co.s_wb ** 2 * np.exp(
        -np.tan(theta) ** 2 / co.s_wb ** 2) + co.eps_wb / co.s_wb ** 2
    s_0wb2 = (1 / np.cos(theta)) ** 4 / co.s_wb ** 2 * np.exp(
        -np.tan(theta + dtheta) ** 2 / co.s_wb ** 2) + co.eps_wb / co.s_wb ** 2
    ds_0wb = s_0wb2 - s_0wb
    M_wb = 1 / s_0wb * ds_0wb / dtheta

    # distribution of wave breakers
    # k_p = spec_peak( u_10, F )  # spectral peak
    alpha, n, C_b = tuning_param_wb(u_star, C, k)  # Yurovskaya et al. (2013)
    Lambda = k_inv / 2 * (B / alpha) ** (n + 1)
    Lambda_q = k_inv / 2 * (B_q / alpha) ** (n + 1)

    # fraction of wave breakers
    # FIXME: check this, maybe the lowest k should be related to k_p (Lambda is only valid in the equilibrium range)
    I_lims = np.logical_and(k > 0, k < k_wb_r)
    # I_lims = np.logical_and(k > k_l, k < k_wb_r)
    # I_lims = np.logical_and(k > 4*k_p, k < k_wb_r)
    Lambda_int = np.sum(Lambda_q[I_lims] * dphi[I_lims] * dk[I_lims])
    A_wb = np.sum(Lambda_q[I_lims] * dphi[I_lims] * dk[I_lims] * np.cos(-phi[I_lims])) / Lambda_int
    q = co.c_q * Lambda_int  # eq. 27 in Kudry et al. (2005) and eq. 56 in Kudry et al. (2003)

    # wave breaking backscatter
    sigma_wb = s_0wb * (1 + M_wb * co.theta_wb * A_wb)
    # FIXME: not fully consistent with the original DopRIM (in Doppler.py), where we use ds_0wbdt for the derivative
    dsigmadt_wb = 1 / sigma_wb * (s_0wb2 * (1 + M_wb * co.theta_wb * A_wb) - sigma_wb) / dtheta

    # save all NRCS
    # in radar los direction; downwind, upwind, crosswind; derivatives
    sigma_los = np.array([sigma_sp, sigma_br_VV, sigma_br_HH, sigma_wb])
    # sigma_duc=np.array([sigma_wb_do, sigma_wb_up, sigma_wb_cr1, sigma_wb_cr2])
    dsigmadth = np.array([0, dsigmadt_br_VV, dsigmadt_br_HH, dsigmadt_wb])

    # wsplt.plot_wave_breaking(S, k[0,:], phi[:,0], u_10)
    # wsplt.plot_polar_spec(S, k[0,:], phi[:,0], title='merged wave spectrum (wavenumber, trig)', vmax=1, rad_lims=(0,1))
    # wsplt.plot_polar_spec(np.log10(B), k[0,:], phi[:,0], title='merged curvature spectrum (wavenumber, trig)', vmax=-1, rad_lims=(0,1))
    # wsplt.plot_wavenumber_spectra(S, k[0,:], phi[:,0], u10=u_10, k_p=k_p)

    return sigma_los, dsigmadth, q
```

</details>
