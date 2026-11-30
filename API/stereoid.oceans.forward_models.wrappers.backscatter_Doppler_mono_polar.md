[API](API) / [stereoid.oceans.forward_models.wrappers](stereoid.oceans.forward_models.wrappers)

*function* · **Workflows:** Forward model

```python
def backscatter_Doppler_mono_polar(S, k, phi, phi_w, obs_geo, U_mean, k_p, k_r, degrees=True, u10_local=0, pol='V', S_q=None)
```

Defined in [`stereoid/oceans/forward_models/wrappers.py`, line 77](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/wrappers.py#L77)

Evaluate monostatic backscatter and Doppler for a polar wave spectrum.

#### Parameters

- **S** (numpy.ndarray): Elevation spectrum on the polar grid.
- **k** (numpy.ndarray): Radial wavenumber samples.
- **phi** (numpy.ndarray): Wave direction samples in radians.
- **phi_w** (float): Wind direction in radians.
- **obs_geo** (ObsGeoAngles): Monostatic observation angles.
- **U_mean** (float): Wind speed used by the scattering model.
- **k_p** (float): Spectral peak wavenumber in radians per metre, used by the cross-pol Bragg term.
- **k_r** (float): Radar wavenumber in radians per metre.
- **degrees** (bool, default=True): Whether input angles are expressed in degrees.
- **u10_local** (float, default=0): Optional local wind speed used by the Doppler model.
- **pol** (str, default='V'): Transmit polarization, `V` or `H`.
- **S_q** (numpy.ndarray, optional): Alternate spectrum for the wave-breaking fraction calculation.

#### Returns

- **tuple[dict, dict, float]**: Backscatter components, Doppler components, and wave-breaking fraction.

The wrapper combines the selected polarimetric backscatter and DopRIM models into component dictionaries for one monostatic observation. The cross-pol Bragg Doppler is the Bragg phase speed plus the VV long-wave term rescaled to the cross-pol tilt MTF.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar)

## Calls

- [`stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar`](stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar) — Compute dual-polarization DopRIM components for a polar wave spectrum.
- [`stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar) — Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates.
- [`stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar`](stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar) — Compute cross-polarized Bragg and breaking-wave NRCS components.

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) — Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.

<details><summary>Show source</summary>

```python
def backscatter_Doppler_mono_polar(S, k, phi, phi_w, obs_geo, U_mean, k_p, k_r, degrees=True, u10_local=0, pol="V", S_q=None):
    """Evaluate monostatic backscatter and Doppler for a polar wave spectrum.

    Parameters
    ----------
    S : numpy.ndarray
        Elevation spectrum on the polar grid.
    k : numpy.ndarray
        Radial wavenumber samples.
    phi : numpy.ndarray
        Wave direction samples in radians.
    phi_w : float
        Wind direction in radians.
    obs_geo : ObsGeoAngles
        Monostatic observation angles.
    U_mean : float
        Wind speed used by the scattering model.
    k_p : float
        Spectral peak wavenumber in radians per metre, used by the cross-pol
        Bragg term.
    k_r : float
        Radar wavenumber in radians per metre.
    degrees : bool, default=True
        Whether input angles are expressed in degrees.
    u10_local : float, default=0
        Optional local wind speed used by the Doppler model.
    pol : str, default='V'
        Transmit polarization, ``V`` or ``H``.
    S_q : numpy.ndarray, optional
        Alternate spectrum for the wave-breaking fraction calculation.

    Returns
    -------
    tuple[dict, dict, float]
        Backscatter components, Doppler components, and wave-breaking
        fraction.

    The wrapper combines the selected polarimetric backscatter and DopRIM
    models into component dictionaries for one monostatic observation. The
    cross-pol Bragg Doppler is the Bragg phase speed plus the VV long-wave
    term rescaled to the cross-pol tilt MTF.
    """

    # monostatic backscatter (RIM)
    # Radar Imaging Model (RIM)
    sigma_los, dsigmadth, qt = backscatter_Kudry2023_polar(S, k, phi, phi_w=phi_w, theta=obs_geo.inc_m, u_10=U_mean, k_r=k_r, S_q=S_q)
    s_brcr, s_wbcr, Mt_brcr = backscatter.backscatter_crosspol_polar(S, k, phi, k_r, k_p, theta=obs_geo.inc_m, u_10=U_mean, return_dsigmadth=True)

    s_sp=sigma_los[0]
    s_br=sigma_los[1] if pol.upper() == "V" else sigma_los[2]
    s_wb=sigma_los[3]

    # PC: added cross-pol bragg, which was not being returned for some reason
    s_mono = {
        'Bragg': s_br, 
        'specular': sigma_los[0], 
        'wave_breaking': sigma_los[3],
        'Bragg_cross': s_brcr, 
        'wave_breaking_cross': s_wbcr
    }

    
    #s_wbcr = sigma_los[3]

    rat = (np.array([s_sp * (1 - qt), s_br * (1 - qt), s_wb * qt]) / (s_sp * (1 - qt) + s_br * (1 - qt) + s_wb * qt))

    # monostatic Doppler RIM (DopRIM)
    c_sp_bar, c_wb_bar, c_br_bar, c_sp, c_wb, c_br_vv, c_br_hh = DopRIM2023_DP_polar(
        S, 
        k, 
        phi,
        obs_geo.inc_m, 
        U_mean,
        k_r,
        dsigmadth
    )

    # monostatic Doppler components (specular, Bragg, wave breaking)
    # note that c_sp is actually c_sp*sL_sp (eq. 5 + 8 in H12)
    c_br_pol    = c_br_vv if pol.upper() == "V" else c_br_hh
    d_sp        = rat[ 0 ] * (c_sp_bar + c_sp)
    d_br        = rat[ 1 ] * (c_br_bar + c_br_pol)
    d_wb        = rat[ 2 ] * (c_wb_bar + c_wb)
    d_wbcr      = (c_wb_bar + c_wb)
    # Cross-pol Bragg: Bragg phase speed plus the long-wave term of DopRIM with the
    # cross-pol tilt MTF. The long-wave term scales linearly with the tilt MTF, so it
    # is the VV term rescaled by Mt_brcr / Mt_br_vv (dsigmadth[1])
    d_brcr      = c_br_bar + c_br_vv * Mt_brcr / dsigmadth[1]
    d_mono      = {
        'Bragg': d_br, 
        'specular': d_sp, 
        'wave_breaking': d_wb,
        'wave_breaking_cross': d_wbcr,
        'Bragg_cross': d_brcr
    }
    
    return s_mono, d_mono, qt
```

</details>
