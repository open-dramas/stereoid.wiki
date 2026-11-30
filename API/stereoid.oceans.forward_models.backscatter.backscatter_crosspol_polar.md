[API](API) / [stereoid.oceans.forward_models.backscatter](stereoid.oceans.forward_models.backscatter)

*function* · **Workflows:** Forward model

```python
def backscatter_crosspol_polar(S, k, phi, k_r, k_p, theta=35, u_10=20, return_dsigmadth=False)
```

Defined in [`stereoid/oceans/forward_models/backscatter.py`, line 473](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/backscatter.py#L473)

Compute cross-polarized Bragg and breaking-wave NRCS components.

#### Parameters

- **S** (numpy.ndarray): Elevation spectrum on the polar grid.
- **k** (numpy.ndarray): Radial wavenumber samples.
- **phi** (numpy.ndarray): Wave direction samples in radians.
- **k_r** (float): Radar wavenumber in radians per metre.
- **k_p** (float): Spectral peak wavenumber in radians per metre.
- **theta** (float): Incidence angle in radians.
- **u_10** (float, default=20): Wind speed in metres per second.
- **return_dsigmadth** (bool, default=False): Also return the tilt MTF of the cross-pol Bragg term.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray] or tuple[numpy.ndarray, numpy.ndarray, float]**: Cross-polarized Bragg and breaking-wave NRCS components and, if `return_dsigmadth`, the tilt MTF `d ln(sigma_bragg_cross) / d theta` of the Bragg term.

The function applies the Kudryavtsev et al. cross-polarization model to the supplied wave spectrum. The tilt MTF is a finite difference in the incidence angle, as for the co-pol Bragg MTFs in [`backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) → [`backscatter_crosspol_polar`](stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar)

## Calls

- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.forward_models.backscatter.scattering_coeff_Kudry2019`](stereoid.oceans.forward_models.backscatter.scattering_coeff_Kudry2019) — Return the complex Bragg scattering coefficient of Kudryavtsev et al. (2019).

## Called by

- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) — Evaluate monostatic backscatter and Doppler for a polar wave spectrum.
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar) — Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum.

<details><summary>Show source</summary>

```python
def backscatter_crosspol_polar(S, k, phi, k_r, k_p, theta=35, u_10=20, return_dsigmadth=False):
    """Compute cross-polarized Bragg and breaking-wave NRCS components.

    Parameters
    ----------
    S : numpy.ndarray
        Elevation spectrum on the polar grid.
    k : numpy.ndarray
        Radial wavenumber samples.
    phi : numpy.ndarray
        Wave direction samples in radians.
    k_r : float
        Radar wavenumber in radians per metre.
    k_p : float
        Spectral peak wavenumber in radians per metre.
    theta : float
        Incidence angle in radians.
    u_10 : float, default=20
        Wind speed in metres per second.
    return_dsigmadth : bool, default=False
        Also return the tilt MTF of the cross-pol Bragg term.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray] or tuple[numpy.ndarray, numpy.ndarray, float]
        Cross-polarized Bragg and breaking-wave NRCS components and, if
        ``return_dsigmadth``, the tilt MTF ``d ln(sigma_bragg_cross) / d theta``
        of the Bragg term.

    The function applies the Kudryavtsev et al. cross-polarization model to
    the supplied wave spectrum. The tilt MTF is a finite difference in the
    incidence angle, as for the co-pol Bragg MTFs in
    ``backscatter_Kudry2023_polar``.
    """

    # gradients and grids
    #dk = np.gradient(k)
    #dphi = (phi[1] - phi[0]) * np.ones(len(phi))
    k, phi = np.meshgrid(k, phi)
    #dk, dphi = np.meshgrid(dk, dphi)

    # angular frequency and some conversions
    k_inv = 1 / k
    k_inv[0, 0] = 0
    C = np.sqrt(co.g / k + co.gamma * k / co.rho_w)
    C[0, 0] = 0  # phase velocity

    #### Bragg scattering
    # we have to check the 'absolute of Gpp-Gqq', in our function we already take G already absolute
    # FIXME: I use the scattering coefficients from Kudry et al. (2019) here, this gives different results as 2003 or Plant
    Gvv = scattering_coeff_Kudry2019(theta, 'V')
    Ghh = scattering_coeff_Kudry2019(theta, 'H')

    # PC: I take k_p directly from compute_spec
    # spec_peak(u_10, fetch) is done there for LUT mode
    # k_p = spec_peak(u_10, fetch)

    Omega = u_10 * np.sqrt(k_p / co.g)
    # FIXME: check this, in Kudry et al. (2005) double sided in (2019) not?
    I = np.argmin(np.absolute(phi[:, 0]))
    Ipi = 0
    Sr_temp = 0.5 * S[I, :] + 0.5 * S[Ipi, :]

    def bragg_cross(th):
        """Cross-pol Bragg NRCS at incidence th (eq. A1c, Kudry et al. 2019)."""
        k_b = 2 * k_r * np.sin(th)
        k_d = co.d * k_b  # this is for the Kudryavtsev 2019 equation for s_n
        s_n = np.sqrt(0.5 * co.c_sn * np.log(Omega ** -2 * k_d * u_10 ** 2 / co.g))  # take half of A4
        Sr_bragg = np.interp(k_b, k[I, :], Sr_temp)
        B_r = Sr_bragg * k_b ** 4  # saturation spectrum at the Bragg wavenumber
        G_diff = scattering_coeff_Kudry2019(th, 'V') - scattering_coeff_Kudry2019(th, 'H')
        return np.pi * np.tan(th) ** -4 * np.absolute(G_diff) ** 2 * s_n ** 2 / np.sin(th) ** 2 * B_r

    s_bragg = bragg_cross(theta)
    #### wave breaking
    # eq. 11, Kudry et al. (2019)
    s_break = np.pi * np.absolute(Gvv - Ghh) ** 2 / np.tan(theta) ** 4 * co.s_wb ** 2 / (
            2 * np.sin(theta) ** 2) * co.B_wb

    if return_dsigmadth:
        # Tilt MTF of the cross-pol Bragg term, same finite difference as the co-pol Bragg MTFs
        dtheta = 1E-5
        dsigmadt_brcr = (bragg_cross(theta + dtheta) - s_bragg) / dtheta / s_bragg
        return s_bragg, s_break, dsigmadt_brcr

    return s_bragg, s_break
```

</details>
