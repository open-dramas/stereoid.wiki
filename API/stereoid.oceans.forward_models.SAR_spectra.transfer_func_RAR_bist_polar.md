[API](API) / [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

*function* · **Workflows:** Forward model

```python
def transfer_func_RAR_bist_polar(kx, ky, theta_t, theta_r, alpha, k_r, mtf='Schulz', phi_w=0.0, u10=10.0, S_ku=0, k_ku=0, phi_ku=0, fetch=100000.0)
```

Defined in [`stereoid/oceans/forward_models/SAR_spectra.py`, line 715](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/SAR_spectra.py#L715)

```
Transfer function for RAR bistatic
kx: array
    Wave number in range
ky: array
    Wave number in azimuth
theta_t: float
    angle in rad
theta_r: float
    angle in rad
alpha: float
    rotation angle in rad
mtf = 'Schulz': str
    MTF type choose between Schulz, RIM, Fresnel
phi_w = 0: float
    Wind direction in rad
u10 = 15: float
    Waves?
S_ky = 0: float
kx_ku = 0: float
ky_ku = 0: float
dks_ku = 0: float
fetch = 100E3: float
```

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) → [`transfer_func_RAR_bist_polar`](stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar)

## Calls

- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar) — Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates.

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) — Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum.

<details><summary>Show source</summary>

```python
def transfer_func_RAR_bist_polar(kx, 
                                 ky, 
                                 theta_t, 
                                 theta_r, 
                                 alpha, 
                                 k_r, 
                                 mtf='Schulz',
                                 phi_w=0.0, 
                                 u10=10.0, 
                                 S_ku=0,
                                 k_ku=0, 
                                 phi_ku=0, 
                                 fetch=100E3):

    """Transfer function for RAR bistatic
    kx: array
        Wave number in range
    ky: array
        Wave number in azimuth
    theta_t: float
        angle in rad
    theta_r: float
        angle in rad
    alpha: float
        rotation angle in rad
    mtf = 'Schulz': str
        MTF type choose between Schulz, RIM, Fresnel
    phi_w = 0: float
        Wind direction in rad
    u10 = 15: float
        Waves?
    S_ky = 0: float
    kx_ku = 0: float
    ky_ku = 0: float
    dks_ku = 0: float
    fetch = 100E3: float

    """
    # angular frequency and some conversions
    g = 9.81
    k = np.sqrt(kx ** 2 + ky ** 2)
    omega = np.sqrt(g * k)
    phi = np.arctan2(ky, kx)

    # some relevant angles for the monostatic approximation
    rt_hat = np.array([np.sin(theta_t), 0, np.cos(theta_t)])  # unit vector for the transmitter
    rr_hat = np.array(
        [np.sin(theta_r) * np.cos(alpha), np.sin(theta_r) * np.sin(alpha), np.cos(theta_r)])  # for the receiver
    r2w_hat = rt_hat + rr_hat  # two-way vector
    theta_m = np.arccos(r2w_hat[2]/np.linalg.norm(r2w_hat))  # monostatic-equivalent incident angle
    alpha_m = np.arctan2(np.sin(alpha) * np.sin(theta_r),
                         np.sin(theta_t) + np.cos(alpha) * np.sin(theta_r))  # monostatic-equivalent range direction
    k_r = k_r * np.linalg.norm(r2w_hat) / 2  # scaled radar wavenumber FIXME: check this, it should be okay
    #print(alpha,alpha_m)

    k_l = (kx * np.cos(alpha_m) - ky * np.sin(alpha_m))
    T_I = np.zeros(k.shape)

    if np.logical_and(mtf != 'RIM',mtf != 'RIM2023'):
        print('Warning! Only RIM2023 implemented for polar!')
        return T_I

    if np.logical_or(mtf == 'RIM',mtf == 'RIM2023'):
        # this mtf is derived from Hansen et al. (2012) [consistency SWB]
        # radar wave number scaled to the monostatic equivalent

        # get tilt transfer functions
        if mtf == 'RIM':
            print('Warning! Only RIM2023 implemented for polar!')
        '''
            Mt_sp, Mt_br_vv, Mt_br_hh, Mt_wb = tilt_transfer_func(S_ku, kx_ku, ky_ku, dks_ku, theta_m, k_r, phi_w)

            # hydrodynamic transfer functions
            k_wb = k_r / 10
            C_wb = np.sqrt(co.g / k_wb + co.gamma * k_wb / co.rho_w)
            omega_wb = np.sqrt(g * k_wb + co.gamma * k_wb ** 3 / co.rho_w)
            k_br = 2 * k_r * np.sin(theta_m)
            C_br = np.sqrt(co.g / k_br + co.gamma * k_br / co.rho_w)
            omega_br = np.sqrt(g * k_br + co.gamma * k_br ** 3 / co.rho_w)
            u_star = u10 * np.sqrt((0.8 + 0.065 * u10) * 1e-3)  # drag velocity
            _, n_br, C_b_br = tuning_param_wb(u_star, C_br * np.ones(1), k_br * np.ones(1))
            # m_g = 2 / n_br  # Kudry et al. (2003)
            beta_br = C_b_br * (u_star / C_br) ** 2  # Kudry et al. (1997)
            tau_br = n_br * beta_br[0] * omega_br / omega
            _, n_wb, C_b_wb = tuning_param_wb(u_star, C_wb * np.ones(1), k_wb * np.ones(1))
            # m_g = 2 / n_wb
            beta_wb = C_b_wb * (u_star / C_wb) ** 2
            tau_wb = n_wb * beta_wb[0] * omega_wb / omega
            Mh_br = co.m_k * np.cos(phi) ** 2 * (1 - 1j * tau_br) / (1 + tau_br ** 2)
            Mh_wb = -1 / 4 * co.m_k * (co.n_g + 1) * (1 + 2 * np.cos(phi) ** 2) * (1 - 1j * tau_wb) / (
                    1 + tau_wb ** 2)
        '''

        if mtf == 'RIM2023':
            sigma_los, dsigmadth, q_s = backscatter_Kudry2023_polar(S_ku, k_ku, phi_ku, phi_w=phi_w, theta=theta_m,
                                                              u_10=u10,
                                                              k_r=k_r)
            Mt_sp=dsigmadth[0] # is zero
            Mt_br_vv=dsigmadth[1]
            Mt_br_hh=dsigmadth[2]
            Mt_wb=dsigmadth[3]

            # hydrodynamic transfer functions
            k_wb = k_r / 10
            C_wb = np.sqrt(co.g / k_wb + co.gamma * k_wb / co.rho_w)
            omega_wb = np.sqrt(g * k_wb + co.gamma * k_wb ** 3 / co.rho_w)
            u_star = u10 * np.sqrt((0.8 + 0.065 * u10) * 1e-3)  # drag velocity
            beta_wb = co.c_beta * (u_star / C_wb) ** 2
            mu_wb = co.n_g * beta_wb * omega_wb / omega
            #Mh_wb = co.n_k / 2 * (co.n_g + 1) * (1 + 0.5 * np.cos(2 * phi)) / k_wb * (1 - 1j * tau_wb) / (1 + tau_wb ** 2)
            #Mh_wb = co.n_k / 2 * (co.n_g + 1) * (1 + 0.5 * np.cos(2 * phi)) * (1 - 1j * tau_wb) / (1 + tau_wb ** 2)
            # FIXME: we have to be careful with the sign here
            Mh_wb = np.where(k > 0, -1 / 4 * co.m_k * (co.n_g + 1) * (1 + 2 * np.cos(phi) ** 2) * (1 - 1j * mu_wb) / (1 + mu_wb ** 2),0)
            Mh_br = np.zeros(Mh_wb.shape)
            Mh_sp = np.zeros(Mh_wb.shape)

        # specular variations can be ignored
        # I think that the hydro transfer functions are now consistent with Schulz-Stellenfleth and Hansen
        # I think there is an error in Kudry et al. (1997)
        # The tilt transfer functions are not in-line with Li et al. (2019)
        # FIXME: this should be rigorously checked
        k_l = (kx * np.cos(alpha_m) - ky * np.sin(alpha_m))
        T_sp = -1j * k_l * Mt_sp + k * Mh_sp #+ 1j * k_l / np.tan(theta_m)
        T_br_hh = -1j * k_l * Mt_br_hh + k * Mh_br #+ 1j * k_l / np.tan(theta_m)
        T_br_vv = -1j * k_l * Mt_br_vv + k * Mh_br #+ 1j * k_l / np.tan(theta_m)
        T_wb = -1j * k_l * Mt_wb + k * Mh_wb #+ 1j * k_l / np.tan(theta_m)

        return T_sp, T_br_hh, T_br_vv, T_wb
```

</details>
