[API](API) / [stereoid.oceans.forward_models.wrappers](stereoid.oceans.forward_models.wrappers)

*function* · **Workflows:** Forward model

```python
def backscatter_Doppler_monoeq_polar(S, k, phi, phi_w, obs_geo_me_angles, obs_geo_angles, U_mean, k_p, pol, degrees=True, k_r=0, u10_local=0, S_q=None)
```

Defined in [`stereoid/oceans/forward_models/wrappers.py`, line 179](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/wrappers.py#L179)

Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum.

#### Parameters

- **S** (numpy.ndarray): Rotated elevation spectrum on the polar grid.
- **k** (numpy.ndarray): Radial wavenumber samples.
- **phi** (numpy.ndarray): Wave direction samples in radians.
- **phi_w** (float): Wind direction in radians.
- **obs_geo_me_angles** (ObsGeoAngles): Monostatic-equivalent observation angles.
- **obs_geo_angles** (ObsGeoAngles): Original bistatic observation angles used to derive polarization terms.
- **U_mean** (float): Wind speed used by the scattering model.
- **k_p** (float): Spectral peak wavenumber in radians per metre, used by the cross-pol Bragg term.
- **pol** (str): Transmit polarization, `V` or `H`.
- **degrees** (bool, default=True): Whether input angles are expressed in degrees.
- **k_r** (float, default=0): Effective radar wavenumber in radians per metre.
- **u10_local** (float, default=0): Optional local wind speed used by the Doppler model.
- **S_q** (numpy.ndarray, optional): Alternate spectrum for the wave-breaking fraction calculation.

#### Returns

- **tuple[dict, dict]**: Bistatic-equivalent backscatter and Doppler component dictionaries.

The wrapper computes the monostatic-equivalent NRCS and Doppler terms, including cross-pol Bragg scattering, before the caller applies the bistatic polarization transformation.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`backscatter_Doppler_monoeq_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar)

## Calls

- [`stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar`](stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar) — Compute dual-polarization DopRIM components for a polar wave spectrum.
- [`stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar) — Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates.
- [`stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar`](stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar) — Compute cross-polarized Bragg and breaking-wave NRCS components.

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.

<details><summary>Show source</summary>

```python
def backscatter_Doppler_monoeq_polar(S, k, phi, phi_w, obs_geo_me_angles, obs_geo_angles, U_mean, k_p, pol, degrees=True, k_r=0, u10_local=0, S_q=None):
    """Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum.

    Parameters
    ----------
    S : numpy.ndarray
        Rotated elevation spectrum on the polar grid.
    k : numpy.ndarray
        Radial wavenumber samples.
    phi : numpy.ndarray
        Wave direction samples in radians.
    phi_w : float
        Wind direction in radians.
    obs_geo_me_angles : ObsGeoAngles
        Monostatic-equivalent observation angles.
    obs_geo_angles : ObsGeoAngles
        Original bistatic observation angles used to derive polarization terms.
    U_mean : float
        Wind speed used by the scattering model.
    k_p : float
        Spectral peak wavenumber in radians per metre, used by the cross-pol
        Bragg term.
    pol : str
        Transmit polarization, ``V`` or ``H``.
    degrees : bool, default=True
        Whether input angles are expressed in degrees.
    k_r : float, default=0
        Effective radar wavenumber in radians per metre.
    u10_local : float, default=0
        Optional local wind speed used by the Doppler model.
    S_q : numpy.ndarray, optional
        Alternate spectrum for the wave-breaking fraction calculation.

    Returns
    -------
    tuple[dict, dict]
        Bistatic-equivalent backscatter and Doppler component dictionaries.

    The wrapper computes the monostatic-equivalent NRCS and Doppler terms,
    including cross-pol Bragg scattering, before the caller applies the
    bistatic polarization transformation.
    """

    # for now turn swell and currents off
    v_c = 0
    phi_c = 0
    k_sw = 1
    phi_sw = 1
    A_sw = 0.0001

    # polarimetry for rotations
    if pol == 'V':
        pol_in = 90
    if pol == 'H':
        pol_in = 0

    # bistatic backscatter (RIM)
    # start_time = time.time()
    # TODO: pass the monostatic equivalent incident angle instead of the mean of the two.
    # AT: REVIEW
    # TODO: also pass scaled k_r as to functions (right now they are computed inside function)
    # inc_me = obs_geo.swth_geo.inc2me_inc(np.deg2rad(obs_geo.inc_m))
    # bistatic_me = obs_geo.swth_geo.inc2bistatic_angle_az(inc_me)
    # inc_me = np.rad2deg(inc_me)
    # bistatic_me = np.rad2deg(bistatic_me)
    inc_me = obs_geo_me_angles.inc_m
    bistatic_me = obs_geo_angles.bist_ang


    # bistatic Radar Imaging Model (RIM)
    sigma_los, dsigmadth, qt = backscatter_Kudry2023_polar(
        S, 
        k, 
        phi, 
        phi_w=phi_w, 
        theta=inc_me,
        u_10=U_mean,
        k_r=k_r,
        S_q=S_q,
    )
    
    st_brcr, st_wbcr, Mt_brcr = backscatter.backscatter_crosspol_polar(S, k, phi, k_r, k_p, theta=inc_me, u_10=U_mean, return_dsigmadth=True)

    st_sp   = sigma_los[0]
    st_br   = sigma_los[1]
    st_wb   = sigma_los[3]
    st_wbcr = st_wbcr*1.0
    st_brcr = st_brcr*1.0

    # bistatic Doppler RIM (DopRIM)
    c_sp_bar, c_wb_bar, c_br_bar, c_sp, c_wb, c_br_vv, c_br_hh = DopRIM2023_DP_polar(S, k, phi, inc_me, U_mean, k_r, dsigmadth)

    # bistatic scattering (specular, Bragg, wave breaking)
    sb1_sp      = st_sp * (1 - qt)
    sb1_br      = st_br * (1 - qt)
    sb1_wb      = st_wb * qt
    sb1_spcr    = st_sp * (1 - qt) # @Paco, not sure why you did this. It is not used anyway
    # sb1_brcr  = st_br * (1 - qt)
    sb1_brcr    = st_brcr * (1 - qt) # PC: I changed this, I noticed the previous cross-pol bragg was just a copy of the copol bragg for some reason
    sb1_wbcr    =  st_wbcr * qt
    s_me        = {
        'Bragg': sb1_br, 
        'specular': sb1_sp, 
        'wave_breaking': sb1_wb,
        'Bragg_cross': sb1_brcr, 
        'specular_cross': sb1_spcr,
        'wave_breaking_cross': sb1_wbcr
    }

    # bistatic Doppler co-pol
    # rat = np.array( [ sb1_sp, sb1_br, sb1_wb ] ) / (
    #             sb1_sp + sb1_br + sb1_wb)
    # PLD: we take the ratios out from here and put them in later when we rotate the polarization
    # db1_sp = rat[ 0 ] * (c_sp_bar + c_sp)  # note that c_sp is actually c_sp*sL_sp (eq. 5 + 8 in H12)
    # db1_br = rat[ 1 ] * (c_br_bar + c_br)
    # db1_wb = rat[ 2 ] * (c_wb_bar + c_wb)
    
    db1_sp      = (c_sp_bar + c_sp)  # note that c_sp is actually c_sp*sL_sp (eq. 5 + 8 in H12)
    db1_br_vv   = (c_br_bar + c_br_vv)
    db1_br_hh   = (c_br_bar + c_br_hh)
    db1_wb      = (c_wb_bar + c_wb)
    db1_spcr    = 0.0
    # Cross-pol Bragg: VV long-wave term rescaled to the cross-pol tilt MTF (see the monostatic wrapper)
    db1_brcr    = c_br_bar + c_br_vv * Mt_brcr / dsigmadth[1]
    db1_wbcr    = (c_wb_bar + c_wb)
    d_bi        = {
        'Bragg_hh': db1_br_hh, 
        'Bragg_vv': db1_br_vv, 
        'specular': db1_sp, 
        'wave_breaking': db1_wb,
        'Bragg_cross': db1_brcr, 
        'specular_cross': db1_spcr,
        'wave_breaking_cross': db1_wbcr
    }

    return s_me, d_bi
```

</details>
