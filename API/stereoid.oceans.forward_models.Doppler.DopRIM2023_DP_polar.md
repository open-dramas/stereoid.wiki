[API](API) / [stereoid.oceans.forward_models.Doppler](stereoid.oceans.forward_models.Doppler)

*function* · **Workflows:** Forward model

```python
def DopRIM2023_DP_polar(S, k, phi, theta, u_10, k_r, dsigmadth)
```

Defined in [`stereoid/oceans/forward_models/Doppler.py`, line 17](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/Doppler.py#L17)

Compute dual-polarization DopRIM components for a polar wave spectrum.

#### Parameters

- **S** (numpy.ndarray): Elevation spectrum on the polar grid.
- **k** (numpy.ndarray): Radial wavenumber samples.
- **phi** (numpy.ndarray): Wave direction samples in radians.
- **theta** (float): Radar incidence angle in radians.
- **u_10** (float): Wind speed in metres per second.
- **k_r** (float): Radar wavenumber in radians per metre.
- **dsigmadth** (array): Array of MTF scalar values computed by backscatter_Kudry2023.

#### Returns

- **tuple[float, float, float, float, float, float, float]**: Specular, breaking, and Bragg mean velocities, followed by specular, breaking, vertical-Bragg, and horizontal-Bragg Doppler components.

The function combines wave-breaking and Bragg Doppler contributions for vertical and horizontal polarization using the 2023 dual-pol DopRIM model.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) → [`DopRIM2023_DP_polar`](stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar)

## Calls

- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.waves.wave_spectra.tuning_param_wb`](stereoid.oceans.waves.wave_spectra.tuning_param_wb) — Return the tuning parameters of the Kudryavtsev short-wave spectrum.

## Called by

- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) — Evaluate monostatic backscatter and Doppler for a polar wave spectrum.
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar) — Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum.

<details><summary>Show source</summary>

```python
def DopRIM2023_DP_polar(S, k, phi, theta, u_10, k_r, dsigmadth):
    """Compute dual-polarization DopRIM components for a polar wave spectrum.

    Parameters
    ----------
    S : numpy.ndarray
        Elevation spectrum on the polar grid.
    k : numpy.ndarray
        Radial wavenumber samples.
    phi : numpy.ndarray
        Wave direction samples in radians.
    theta : float
        Radar incidence angle in radians.
    u_10 : float
        Wind speed in metres per second.
    k_r : float
        Radar wavenumber in radians per metre.
    dsigmadth : array
        Array of MTF scalar values computed by backscatter_Kudry2023.

    Returns
    -------
    tuple[float, float, float, float, float, float, float]
        Specular, breaking, and Bragg mean velocities, followed by specular,
        breaking, vertical-Bragg, and horizontal-Bragg Doppler components.

    The function combines wave-breaking and Bragg Doppler contributions for
    vertical and horizontal polarization using the 2023 dual-pol DopRIM model.
    """

    # PC: call to backscatter unneccedssary, pass dsigmadth directly
    # sigma_los, dsigmadth, q = backscatter_Kudry2023_polar(S, k, phi, phi_w=phi_w, theta=theta, u_10=u_10, k_r=k_r)

    # gradients and grids
    dk = np.gradient(k)
    dphi = (phi[1] - phi[0]) * np.ones(len(phi))
    k, phi = np.meshgrid(k, phi)
    dk, dphi = np.meshgrid(dk, dphi)

    # some preparatory calculations
    k_inv = np.where(k > 0, 1 / k, 0)
    u_star = u_10 * np.sqrt((0.8 + 0.065 * u_10) * 1e-3)  # drag velocity
    B = k ** 4 * S

    # determine k_p
    I_kp = np.argmax(np.sum(S, axis=0))
    k_p = k[0,I_kp]
    k_l = 10*k_p

    # wavelength of the shortest breaking waves providing radar returns
    d = 1 / 4
    k_np = k_r / 10
    k_wc = k_r / 10
    k_np_d = d * k_wc
    k_br = 2 * k_r * np.sin(theta)
    k_d = k_br * d
    c_np = np.sqrt(co.g / k_np + co.gamma * k_np / co.rho_w)
    c_br = np.sqrt(co.g / k_br + co.gamma * k_br / co.rho_w)
    c = np.where(k > 0, np.sqrt(co.g / k + co.gamma * k / co.rho_w), 0)
    omega = np.where(k > 0, np.sqrt(co.g * k + co.gamma * k ** 3 / co.rho_w), 0)
    omega_np = np.sqrt(co.g * k_np + co.gamma * k_np ** 3 / co.rho_w)

    # wave breaking function
    alpha, n, C_b = tuning_param_wb(u_star, c, k)  # Yurovskaya et al. (2013)
    Lambda = k_inv / 2 * (B / alpha) ** (n + 1)
    # I_lims = np.logical_and( k > 0, k < k_wc )
    # print(Lambda_int)

    # directional distribution of facets
    # delta_np=(sigma_duc[0]+sigma_duc[1]-sigma_duc[2]-sigma_duc[3])/(sigma_duc[0]+sigma_duc[1]+sigma_duc[2]+sigma_duc[3])
    # A_wb = 2 * (1 + delta_np) * np.exp(-np.log(2 * (1 + delta_np) / (1 - delta_np)) * (2 * 0 / np.pi) ** 2)
    # A_wb_pi = 2 * (1 + delta_np) * np.exp(-np.log(2 * (1 + delta_np) / (1 - delta_np)) * (2 * np.pi / np.pi) ** 2)
    # from Kudryavtsev et al. (2003/2005) for wave breaking, split into breakers moving towards and away from you
    # I_lims = k < k_wc
    I_lims = np.logical_and(k > k_l, k < k_wc)
    Lambda_int = np.sum(Lambda[I_lims] * dphi[I_lims] * dk[I_lims])
    A_wb = np.sum(Lambda[I_lims] * dphi[I_lims] * dk[I_lims] * np.cos(-phi[I_lims]))
    I = np.argmin(np.absolute(phi[:, 0]))
    Sr_temp = 0.5 * S[I, :]
    # S_br = np.interp(k_br, k[I,:], Sr_temp)
    S_br = 10 ** np.interp(np.log10(k_br), np.log10(k[I, :]), np.log10(Sr_temp))
    Ipi = 0
    Sr_temp = 0.5 * S[Ipi, :]
    # S_br_pi = np.interp(k_br, k[Ipi,:], Sr_temp)
    S_br_pi = 10 ** np.interp(np.log10(k_br), np.log10(k[Ipi, :]), np.log10(Sr_temp))

    # facet velocities
    c_wb = 2 * c_np  # is c_wb_ar in equation 13
    eps_wb = 1 - 0.5 * np.exp(-(np.degrees(theta) - 20) / 20)
    c_wb_bar = eps_wb * c_wb * A_wb/Lambda_int  # this is partially from Hansen et al. (2012) + equation 12
    c_br_bar = c_br * (S_br - S_br_pi) / (S_br + S_br_pi)  # is c_B in equation 9

    # mtf's for tilt and hydro
    Mt_br_vv = dsigmadth[1]  # scalar
    Mt_br_hh = dsigmadth[2]  # scalar
    Mt_wb = dsigmadth[3]  # scalar

    # Mh_br = 0 # can be ingored, below equation 24
    beta_wc = co.c_beta * (
                u_star / c_np) ** 2  # below equation 23, note c_np=c_wc FIXME: not sure if this is exactly correct
    mu_wc = co.n_g * beta_wc * omega_np / omega  # note omega_np=omega_wc#
    # FIXME: check if 'k_np' is supposed to be there. Seems like a normalization for the integral in equation 27
    #Mh_wb = co.n_k / 2 * (co.n_g + 1) * (1 + 0.5 * np.cos(2 * phi)) / k_np * (1 - 1j * mu_wc) / (1 + mu_wc ** 2)
    Mh_wb = 1 / 4 * co.m_k * (co.n_g + 1) * (1 + 2 * np.cos(phi) ** 2) * (1 - 1j * mu_wc) / (1 + mu_wc ** 2)

    # long-wave Doppler
    I_lim = np.logical_and(k > 0, k < k_d)
    c_br_vv = np.sum(
        -Mt_br_vv / np.tan(theta) * np.cos(0 - phi[I_lim]) * c[I_lim] * k[I_lim] ** 3 * S[I_lim] * dk[I_lim] * dphi[
            I_lim])
    c_br_hh = np.sum(
        -Mt_br_hh / np.tan(theta) * np.cos(0 - phi[I_lim]) * c[I_lim] * k[I_lim] ** 3 * S[I_lim] * dk[I_lim] * dphi[
            I_lim])

    I_lim = np.logical_and(k > 0, k < k_np_d)
    c_wb1 = np.sum(-Mt_wb / np.tan(theta) * np.cos(0 - phi[I_lim]) * c[I_lim] * k[I_lim] ** 3 * S[I_lim] * dk[I_lim] * dphi[I_lim])
    c_wb2 = np.sum(-np.real(Mh_wb[I_lim]) * np.cos(0 - phi[I_lim]) * c[I_lim] * k[I_lim] ** 3 * S[I_lim] * dk[I_lim] * dphi[I_lim])
    c_wb3 = np.sum(np.imag(Mh_wb[I_lim])/np.tan(theta) * c[I_lim] * k[I_lim] ** 3 * S[I_lim] * dk[I_lim] * dphi[I_lim])
    c_wb = c_wb1 + c_wb2 + c_wb3
    #print(c_wb1,c_wb2, c_wb3)

    # specular set to zero
    c_sp_bar = 0
    c_sp = 0

    return c_sp_bar, c_wb_bar, c_br_bar, c_sp, c_wb, c_br_vv, c_br_hh
```

</details>
