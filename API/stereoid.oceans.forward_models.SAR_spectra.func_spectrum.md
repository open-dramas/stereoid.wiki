[API](API) / [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

*function* · **Workflows:** Forward model

```python
def func_spectrum(obs_geo_x, inc_m: float, obsgeo_angles, long_waves: dict, short_waves: dict, nwnd_local: float, phi_w: float, n: int, Rt: float, k_r, k_p, cross: Optional[bool] = True, noise: Optional[bool] = True, nord: Optional[int] = 4, magic_num: Optional[float] = 100, pol: Optional[str] = 'V', rxpol: Optional[list] = ['m', 'M'], short_wave_spec_type: Optional[str] = 'polar')
```

Defined in [`stereoid/oceans/forward_models/SAR_spectra.py`, line 379](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/SAR_spectra.py#L379)

Simulate SAR co- and cross-spectra for one bistatic companion.

#### Parameters

- **obs_geo_x** (ObsGeo): Companion observation geometry.
- **inc_m** (float): Incidence angle of the transmitter in radians.
- **obsgeo_angles** (ObsGeoAngles): Monostatic observation angles of the pixel.
- **long_waves** (dict): Long-wave spectrum `S` on the Cartesian grid `k_x`, `k_y`.
- **short_waves** (dict): Short-wave spectrum `S`, on polar `k`/`phi` or Cartesian grids depending on `short_wave_spec_type`.
- **nwnd_local** (float): Local wind speed in metres per second.
- **phi_w** (float): Wind direction in radians.
- **n** (int): Number of looks used for the spectral noise.
- **Rt** (float): Transmitter slant range in metres.
- **k_r** (float): Radar wavenumber in rad/m.
- **k_p** (float): Peak wavenumber of the long-wave spectrum in rad/m.
- **cross** (bool, default=True): Also compute cross-spectra.
- **noise** (bool, default=True): Add simulated spectral noise.
- **nord** (int, default=4): Expansion order passed to [`SAR_spec_bist`](stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist).
- **magic_num** (float, default=100): Scaling between RAR transfer-function magnitude and the phase used in the polarimetric combination.
- **pol** (str, default='V'): Transmit polarization.
- **rxpol** (list of str, default=['m', 'M']): Receive polarization basis.
- **short_wave_spec_type** (str, default='polar'): `'polar'` or Cartesian short-wave spectrum.

#### Returns

- **tuple of numpy.ndarray**: `(Bm, BM, Bm_cr, BM_cr, sigma_m, sigma_M, Bm_nf, BM_nf, Bm_cr_nf, BM_cr_nf)`: co-spectra and cross-spectra in the `m` and `M` receive channels, the spectral noise standard deviations (zeros when `noise` is False), and the noise-free versions of each spectrum.

The short-wave spectrum is rotated into the monostatic-equivalent frame, RAR transfer functions are combined polarimetrically into bistatic transfer functions, and the spectra follow from the covariance functions via [`SAR_spec_bist`](stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) → [`func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum)

## Calls

- [`stereoid.instrument.radar_model.SpectralNoiseModel`](stereoid.instrument.radar_model.SpectralNoiseModel) — Noise model for simulated SAR image spectra.
- [`stereoid.instrument.radar_model.SpectralNoiseModel.add_noise_correlated`](stereoid.instrument.radar_model.SpectralNoiseModel.add_noise_correlated) — # S: SAR spectrum # kx,ky: across-track and along-track wave numbers # n: number of independent looks # inc_m: radians
- [`stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist`](stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist) — Compute a SAR image spectrum from the bistatic covariance functions.
- [`stereoid.oceans.forward_models.SAR_spectra.compute_noise`](stereoid.oceans.forward_models.SAR_spectra.compute_noise) — Draw a conjugate-symmetric complex Gaussian noise realization.
- [`stereoid.oceans.forward_models.SAR_spectra.corr_func_bist`](stereoid.oceans.forward_models.SAR_spectra.corr_func_bist) — this is the bistatic equivalent of corr_func (Kleinherenbrink et al(2022)) waves: dict["S", "k_x", "k_y"] two-dimensional directional wave spectrum (Krogstad 1992: it is not symmetrical, but directional) T_I: float RAR transfer function theta_t: float incidence angle theta_r: float incidence angle alpha: float angle R_t: float range R_r: float range V: float platform velocity dT: float effective time between looks
- [`stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar`](stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar) — Transfer function for RAR bistatic kx: array Wave number in range ky: array Wave number in azimuth theta_t: float angle in rad theta_r: float angle in rad alpha: float rotation angle in rad mtf = 'Schulz': str MTF type choose between Schulz, RIM, Fresnel phi_w = 0: float Wind direction in rad u10 = 15: float Waves? S_ky = 0: float kx_ku = 0: float ky_ku = 0: float dks_ku = 0: float fetch = 100E3: float
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar) — Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum.
- [`stereoid.oceans.forward_models.wrappers.interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights) — Compute barycentric weights for repeated linear interpolation.
- [`stereoid.oceans.forward_models.wrappers.interpolate`](stereoid.oceans.forward_models.wrappers.interpolate) — Interpolate values with precomputed barycentric weights.
- [`stereoid.oceans.tools.observation_tools.compute_rotation`](stereoid.oceans.tools.observation_tools.compute_rotation) — Rotate a Cartesian wavenumber grid.
- [`stereoid.oceans.tools.observation_tools.compute_rotation_polar`](stereoid.oceans.tools.observation_tools.compute_rotation_polar) — Rotate a polar spectrum in direction.
- [`stereoid.polarimetry.pol_rotations.monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) — Bistatic covariance from monostatic-equivalent NRCS.

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) — Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum.

<details><summary>Show source</summary>

```python
def func_spectrum(
    obs_geo_x, 
    inc_m: float, 
    obsgeo_angles, 
    long_waves: dict,
    short_waves: dict, 
    nwnd_local: float, 
    phi_w: float, 
    n: int,
    Rt: float,
    k_r,
    k_p,
    cross: Optional[bool] = True, 
    noise: Optional[bool] = True,
    nord: Optional[int] = 4, 
    magic_num: Optional[float] = 100,
    pol: Optional[str] = 'V', 
    rxpol: Optional[list] = ['m', 'M'],
    short_wave_spec_type: Optional[str] = 'polar'):
    """Simulate SAR co- and cross-spectra for one bistatic companion.

    Parameters
    ----------
    obs_geo_x : ObsGeo
        Companion observation geometry.
    inc_m : float
        Incidence angle of the transmitter in radians.
    obsgeo_angles : ObsGeoAngles
        Monostatic observation angles of the pixel.
    long_waves : dict
        Long-wave spectrum ``S`` on the Cartesian grid ``k_x``, ``k_y``.
    short_waves : dict
        Short-wave spectrum ``S``, on polar ``k``/``phi`` or Cartesian grids
        depending on ``short_wave_spec_type``.
    nwnd_local : float
        Local wind speed in metres per second.
    phi_w : float
        Wind direction in radians.
    n : int
        Number of looks used for the spectral noise.
    Rt : float
        Transmitter slant range in metres.
    k_r : float
        Radar wavenumber in rad/m.
    k_p : float
        Peak wavenumber of the long-wave spectrum in rad/m.
    cross : bool, default=True
        Also compute cross-spectra.
    noise : bool, default=True
        Add simulated spectral noise.
    nord : int, default=4
        Expansion order passed to ``SAR_spec_bist``.
    magic_num : float, default=100
        Scaling between RAR transfer-function magnitude and the phase used in
        the polarimetric combination.
    pol : str, default='V'
        Transmit polarization.
    rxpol : list of str, default=['m', 'M']
        Receive polarization basis.
    short_wave_spec_type : str, default='polar'
        ``'polar'`` or Cartesian short-wave spectrum.

    Returns
    -------
    tuple of numpy.ndarray
        ``(Bm, BM, Bm_cr, BM_cr, sigma_m, sigma_M, Bm_nf, BM_nf, Bm_cr_nf,
        BM_cr_nf)``: co-spectra and cross-spectra in the ``m`` and ``M``
        receive channels, the spectral noise standard deviations (zeros when
        ``noise`` is False), and the noise-free versions of each spectrum.

    The short-wave spectrum is rotated into the monostatic-equivalent frame,
    RAR transfer functions are combined polarimetrically into bistatic
    transfer functions, and the spectra follow from the covariance functions
    via ``SAR_spec_bist``.
    """
    
    S = long_waves["S"]
    kx = long_waves["k_x"]
    ky = long_waves["k_y"]
    
    if short_wave_spec_type == 'polar':
        S_ku = short_waves["S"]
        k_ku = short_waves["k"]
        phi_ku = short_waves["phi"]
    else:
        S_ku = short_waves["S"]
        kx_ku = short_waves["k_x"]
        ky_ku = short_waves["k_y"]
        dks_ku = short_waves["dks"]

    # angles and ranges
    Rr = obs_geo_x.swth_geo.inc2r_r(inc_m, ascending=obs_geo_x.ascending)
    inc_me_x = obs_geo_x.swth_geo.inc2me_inc(inc_m, ascending=obs_geo_x.ascending)
    inc_b_x = obs_geo_x.swth_geo.inc2slave_inc(inc_m, ascending=obs_geo_x.ascending)
    bist_ang_x = obs_geo_x.swth_geo.inc2bistatic_angle_az(inc_m, ascending=obs_geo_x.ascending)
    alpha_rot_x = np.arctan2(np.sin(bist_ang_x) * np.sin(inc_b_x),
                             (np.sin(inc_m) + np.cos(bist_ang_x) * np.sin(inc_b_x)))

    # Rotation of the short wave spectrum
    if short_wave_spec_type == 'polar':
        S_ku_rot=obs_tools.compute_rotation_polar(alpha_rot_x, short_waves)
    else:
        xy, uv = obs_tools.compute_rotation(alpha_rot_x, short_waves)
        vtx, wts = griddata_step1(xy, uv)
        S_ku_rot = griddata_step2(S_ku.flatten(), vtx, wts)
        S_ku_rot = S_ku_rot.reshape(S_ku.shape)
    
    obsgeo_me = ObsGeoAngles(inc_me_x, None, alpha_rot_x)
    k_rx = k_r * obs_geo_x.swth_geo.inc2me_k_scaling(inc_m, ascending=obs_geo_x.ascending)

    s_me, d_bi = wrappers.backscatter_Doppler_monoeq_polar(
        S_ku_rot, 
        k_ku, 
        phi_ku, 
        phi_w, 
        obsgeo_me, 
        obsgeo_angles,
        nwnd_local, 
        k_p, 
        pol, 
        k_r=k_rx, 
        degrees=False)
    
    _res = transfer_func_RAR_bist_polar(
        kx, 
        ky, 
        inc_m, 
        inc_b_x, 
        bist_ang_x,
        k_r=k_rx,
        mtf='RIM2023', 
        S_ku=S_ku_rot, 
        k_ku=k_ku,
        phi_ku=phi_ku, 
        phi_w=phi_w, 
        u10=nwnd_local)

    # compute RAR transfer functions
    msg = f'angles inc {np.degrees(inc_m):.3f}, inc_b {np.degrees(inc_b_x):.3f}, bist_ang {np.degrees(bist_ang_x):.3f}'
    logger.debug(msg)
    logger.debug(f'wind dir {np.rad2deg(phi_w):.3f}, norm {nwnd_local:.3f}')

    T_sp, T_br_hh, T_br_vv, T_wb = _res

    # polarimetry (I think this will only work without any cross-terms, which we do not use)
    # T_r_MM = s_me['Bragg'] * np.exp(1j * np.absolute(T_br_vv) / magic_num)
    # T_r_mm = s_me['Bragg'] * np.exp(1j * np.absolute(T_br_hh) / magic_num)
    # T_s = (s_me["specular"] * np.exp(1j * np.absolute(T_sp) / magic_num) + s_me["wave_breaking"] * np.exp(1j * np.absolute(T_wb) / magic_num))
    # T_cp = s_me["wave_breaking_cross"] * np.exp(1j * np.absolute(T_wb) / magic_num)
    
    T_r_MM      = s_me['Bragg']
    T_r_mm      = s_me['Bragg']
    T_s         = s_me["specular"] + s_me["wave_breaking"]
    # FIXME: the cross-pol Bragg term (s_me["Bragg_cross"]) is left out here, while the
    # L1b NRCS/Doppler in backscatter_doppler includes it, so the m-pol SAR spectra are not
    # consistent with the m-pol NRCS. Including it needs a cross-pol Bragg RAR transfer
    # function in transfer_func_RAR_bist_polar (the Bragg one with the cross-pol tilt MTF,
    # see backscatter_crosspol_polar(..., return_dsigmadth=True)). The inversion uses
    # only the M-pol spectra, where cross-pol enters only through sin(phi_p)**2.
    T_cp        = s_me["wave_breaking_cross"]
    
    dphase_vv_r = np.absolute(T_br_vv) / magic_num
    dphase_hh_r = np.absolute(T_br_hh) / magic_num
    dphase_s    = ((s_me["specular"] * (np.absolute(T_sp) / magic_num) + s_me["wave_breaking"]*(np.absolute(T_wb) / magic_num)) 
                /  (s_me["specular"] + s_me["wave_breaking"]))
    dphase_cp   = np.absolute(T_wb) / magic_num
    
    
    xcov_bi2 = polrot.monoeq2bistatic(
        T_r_MM,
        T_s,
        T_cp,
        inc_m,
        obs_geo_x.swth_geo,
        sigma_hh_r=T_r_mm,  # PLD: This should work, buit it is evil.
        ascending=obs_geo_x.ascending,
        txpol=pol,
        rxpol=rxpol,
        method="fp",
        dphase_vv_r=dphase_vv_r, 
        dphase_hh_r=dphase_hh_r, 
        dphase_s=dphase_s, 
        dphase_cp=dphase_cp
    )
    # FIXME: at the Bragg transfer functions there is a line at kx=0,
    # we have to check what this is

    # compute co-spectra
    Tm_I = np.angle(xcov_bi2[:, :, 0, 0]) * magic_num
    _res = corr_func_bist(long_waves, Tm_I, inc_m, inc_b_x, bist_ang_x, Rt, Rr)
    II, yy, xx, Iy, yI, Ix, xI, xy, yx = _res
    Bm = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)
    Bm = np.absolute(Bm)
    

    TM_I = np.angle(xcov_bi2[:, :, 1, 1]) * magic_num
    _res = corr_func_bist(long_waves, TM_I, inc_m, inc_b_x, bist_ang_x, Rt, Rr)
    II, yy, xx, Iy, yI, Ix, xI, xy, yx = _res
    BM = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)
    BM = np.absolute(BM)
    
    Bm[0, 0] = 0
    BM[0, 0] = 0

    Bm_nf = Bm
    BM_nf = BM

    # add noise to the co-spectrum
    if noise is True:
        shp = S.shape
        dy = long_waves["k_y"][1, 0] - long_waves["k_y"][0, 0]
        dx = long_waves["k_x"][0, 1] - long_waves["k_x"][0, 0]
        SNM = SpectralNoiseModel(obs_geo_x.swth_geo, az_res=dy, grg_res=dx, ascending=obs_geo_x.ascending)

        Sc, sigma_Sm = SNM.add_noise_correlated(Bm, kx, ky, n, inc_m)
        sigma_Sm = np.real(sigma_Sm)
        
        # Bm = Sc + compute_noise(sigma_Sm)
        Bm = Bm + compute_noise(sigma_Sm)
        
        Sc, sigma_SM = SNM.add_noise_correlated(BM, kx, ky, n, inc_m)
        sigma_SM = np.real(sigma_SM)
        
        # BM = Sc + compute_noise(sigma_SM)
        BM = BM + compute_noise(sigma_SM)

    Bm[0, 0] = 0
    BM[0, 0] = 0
    Bm_nf[0, 0] = 0
    BM_nf[0, 0] = 0

    # two mono-static cross-spectra
    # SAR_cospectra["HB"][polbase[0]] = Bm
    # SAR_cospectra["HB"][polbase[1]] = BM
    Bm_cr = Bm * 0
    BM_cr = BM * 0
    
    # compute cross-spectrum
    if cross is True:
        _res = corr_func_bist(long_waves, Tm_I, inc_m, inc_b_x, bist_ang_x, Rt, Rr, dT=0.075)
        II, yy, xx, Iy, yI, Ix, xI, xy, yx = _res
        
        Bm_cr = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)
        
        _res = corr_func_bist(long_waves, TM_I, inc_m, inc_b_x, bist_ang_x, Rt, Rr, dT=0.075)
        II, yy, xx, Iy, yI, Ix, xI, xy, yx = _res
        
        BM_cr = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)

        Bm_cr_nf = Bm_cr
        BM_cr_nf = BM_cr

        # add noise to the cross-spectrum
        if noise is True:
            # Bm_cr = (Bm_cr + (compute_noise(sigma_Sm) + 1j * compute_noise(sigma_Sm)) / np.sqrt(2))
            # BM_cr = (BM_cr + (compute_noise(sigma_SM) + 1j * compute_noise(sigma_SM)) / np.sqrt(2))
            Bm_cr = Bm_cr + compute_noise(sigma_Sm) 
            BM_cr = BM_cr + compute_noise(sigma_SM)
        
        Bm_cr[0, 0] = 0
        BM_cr[0, 0] = 0
        Bm_cr_nf[0, 0] = 0
        BM_cr_nf[0, 0] = 0

        # two mono-static cross-spectra
        # SAR_crspectra["HB"][polbase[0]] = Bm_cr
        # SAR_crspectra["HB"][polbase[1]] = BM_cr
        
    if noise is True:
        return Bm, BM, Bm_cr, BM_cr, sigma_Sm, sigma_SM, Bm_nf, BM_nf, Bm_cr_nf, BM_cr_nf
    else:
        return Bm, BM, Bm_cr, BM_cr, np.zeros_like(Bm), np.zeros_like(Bm), Bm_nf, BM_nf, Bm_cr_nf, BM_cr_nf
```

</details>
