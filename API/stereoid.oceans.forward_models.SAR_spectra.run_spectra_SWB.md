[API](API) / [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

*function* · **Workflows:** Forward model

```python
def run_spectra_SWB(obsgeo, inc_m: float, long_waves: dict, short_waves: dict, u10: float, phi_w: float, num_looks: int, k_r: float, k_p: float, cross: Optional[bool] = True, noise: Optional[bool] = True, pol: str = 'V', polbase=['m', 'M'], nord: Optional[int] = 5, short_wave_spec_type: Optional[str] = 'polar')
```

Defined in [`stereoid/oceans/forward_models/SAR_spectra.py`, line 46](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/SAR_spectra.py#L46)

#### Parameters

- **obsgeo**: ObsGeo
- **inc_m**: float Incidence angle in rad
- **long_waves**: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum
- **short_waves**: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D)
- **u10**: float this is a non-local mean wind direction (maybe a 20 km x 20 km average)
- **phi_w**: float this is a non-local mean wind direction
- **num_looks**: int number of looks
- **k_r**: float radar wavenumber (rad/m)
- **k_p**: float spectral peak wavenumber (rad/m)
- **cross** (bool, default=True): Whether to compute cross-spectra.
- **noise** (bool, default=True): Whether to add noise to the spectra.
- **pol** (str, default='V'): Transmit polarization.
- **polbase** (list of str, default=['m', 'M']): Polarization labels of the companions.
- **nord** (int, default=5): Number of orders in the spectral expansion.
- **short_wave_spec_type** (str, default='polar'): `'polar'` or Cartesian short-wave spectrum.

#### Returns

- **tuple of dict**: Co-spectra, cross-spectra, their noise standard deviations, and the noise-free co-spectra and cross-spectra, each indexed by satellite and polarization. With `cross=False` only the three co-spectrum dictionaries are returned.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB)

## Calls

- [`stereoid.instrument.radar_model.SpectralNoiseModel`](stereoid.instrument.radar_model.SpectralNoiseModel) — Noise model for simulated SAR image spectra.
- [`stereoid.instrument.radar_model.SpectralNoiseModel.add_noise_correlated`](stereoid.instrument.radar_model.SpectralNoiseModel.add_noise_correlated) — # S: SAR spectrum # kx,ky: across-track and along-track wave numbers # n: number of independent looks # inc_m: radians
- [`stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist`](stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist) — Compute a SAR image spectrum from the bistatic covariance functions.
- [`stereoid.oceans.forward_models.SAR_spectra.compute_noise`](stereoid.oceans.forward_models.SAR_spectra.compute_noise) — Draw a conjugate-symmetric complex Gaussian noise realization.
- [`stereoid.oceans.forward_models.SAR_spectra.corr_func_bist`](stereoid.oceans.forward_models.SAR_spectra.corr_func_bist) — this is the bistatic equivalent of corr_func (Kleinherenbrink et al(2022)) waves: dict["S", "k_x", "k_y"] two-dimensional directional wave spectrum (Krogstad 1992: it is not symmetrical, but directional) T_I: float RAR transfer function theta_t: float incidence angle theta_r: float incidence angle alpha: float angle R_t: float range R_r: float range V: float platform velocity dT: float effective time between looks
- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar`](stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar) — Transfer function for RAR bistatic kx: array Wave number in range ky: array Wave number in azimuth theta_t: float angle in rad theta_r: float angle in rad alpha: float rotation angle in rad mtf = 'Schulz': str MTF type choose between Schulz, RIM, Fresnel phi_w = 0: float Wind direction in rad u10 = 15: float Waves? S_ky = 0: float kx_ku = 0: float ky_ku = 0: float dks_ku = 0: float fetch = 100E3: float
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) — Evaluate monostatic backscatter and Doppler for a polar wave spectrum.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def run_spectra_SWB(
    obsgeo, 
    inc_m: float, 
    long_waves: dict, 
    short_waves: dict,
    u10: float, 
    phi_w: float, 
    num_looks: int,
    k_r: float,
    k_p: float, 
    cross: Optional[bool] = True,
    noise: Optional[bool] = True,
    pol: str = "V",
    polbase = ['m', 'M'],
    nord: Optional[int] = 5,
    short_wave_spec_type: Optional[str] = 'polar'):
    """

    Parameters
    ----------
    obsgeo: ObsGeo
    inc_m: float
        Incidence angle in rad
    long_waves: dict
        Long wave spectrum dictionnary with S, k_x, k_y
        S has the same size as the SAR spectrum
    short_waves: dict
        short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D)
    u10: float
        this is a non-local mean wind direction
        (maybe a 20 km x 20 km average)
    phi_w: float
        this is a non-local mean wind direction
    num_looks: int
        number of looks
    k_r: float
        radar wavenumber (rad/m)
    k_p: float
        spectral peak wavenumber (rad/m)
    cross : bool, default=True
        Whether to compute cross-spectra.
    noise : bool, default=True
        Whether to add noise to the spectra.
    pol : str, default='V'
        Transmit polarization.
    polbase : list of str, default=['m', 'M']
        Polarization labels of the companions.
    nord : int, default=5
        Number of orders in the spectral expansion.
    short_wave_spec_type : str, default='polar'
        ``'polar'`` or Cartesian short-wave spectrum.

    Returns
    -------
    tuple of dict
        Co-spectra, cross-spectra, their noise standard deviations, and the
        noise-free co-spectra and cross-spectra, each indexed by satellite and
        polarization. With ``cross=False`` only the three co-spectrum
        dictionaries are returned.
    """
    SHP = long_waves["S"].shape

    # output SAR spectra
    SAR_cospectra = {"S1": {}, "HA": {}, "HB": {}}
    SAR_crspectra = {"S1": {}, "HA": {}, "HB": {}}
    
    # Output SAR spectra uncertainty
    SAR_cospectra_std = {"S1": {}, "HA": {}, "HB": {}}
    SAR_crspectra_std = {"S1": {}, "HA": {}, "HB": {}}
    
    # Output SAR spectra noise-free
    SAR_cospectra_nf = {"S1": {}, "HA": {}, "HB": {}}
    SAR_crspectra_nf = {"S1": {}, "HA": {}, "HB": {}}
    
    for key in SAR_cospectra.keys():
        if key == "S1":
            # Here for now I chose to use H/V for S1, but we could also just
            # stay with m (=H) and M (=V)
            SAR_cospectra[key] = {"H": np.zeros(SHP), "V": np.zeros(SHP)}
            SAR_crspectra[key] = {"H": np.zeros(SHP), "V": np.zeros(SHP)}
        else:
            SAR_cospectra[key] = {polbase[0]: np.zeros(SHP),
                                  polbase[1]: np.zeros(SHP)}
            SAR_crspectra[key] = {polbase[0]: np.zeros(SHP),
                                  polbase[1]: np.zeros(SHP)}

    # observation geometries
    (obs_geo_concordia, obs_geo_discordia, obs_geo_sentinel1) = (
        obsgeo.concordia,
        obsgeo.discordia,
        obsgeo.sentinel1,
    )

    # grid resolution for the Cartesian short-wave spectrum
    if short_wave_spec_type != 'polar':
        dk_ku = np.gradient(short_waves["k_x"][0, :])
        dks_ku = np.outer(dk_ku, dk_ku)

    # ######### monostatic ##########
    # ranges for the monostatic and the transmit bistatic
    Rt = obs_geo_concordia.swth_geo.inc2r_t(inc_m, ascending=obs_geo_concordia.ascending)

    # get the spectral content (wave spectrum/wave numbers and direction)
    obsgeo_angles = ObsGeoAngles(inc_m, None, 0)
    
    # FIXME: this wrapper implicitely assumes 'V' as transmit pol
    if short_wave_spec_type == 'polar':
        S_ku = short_waves["S"]
        k_ku = short_waves["k"]
        phi_ku = short_waves["phi"]
    else:
        S_ku = short_waves["S"]
        kx_ku = short_waves["k_x"]
        ky_ku = short_waves["k_y"]
    S = long_waves["S"]
    kx = long_waves["k_x"]
    ky = long_waves["k_y"]


    # compute monostatic transfer functions and the scattering components (I think we can do this in the bistatic way)
    # the scattering components are required to weight the RAR transfer functions
    # scattering coefficients (and Doppler, not required)
    # S, k, phi, phi_w, obs_geo, U_mean, k_p, k_r, degrees=True, u10_local=0, pol="V", S_q=None
    
    s_mono, d_mono, q = wrappers.backscatter_Doppler_mono_polar(
        S_ku, 
        k_ku, 
        phi_ku,
        phi_w,
        obsgeo_angles, 
        u10,
        k_p,
        pol=pol,
        k_r=k_r,
        degrees=False)

    # compute RAR transfer functions
    T_sp, T_br_hh, T_br_vv, T_wb = transfer_func_RAR_bist_polar(
        kx, 
        ky, 
        theta_t=inc_m, 
        theta_r=inc_m,
        alpha=0., 
        k_r=k_r,
        mtf='RIM2023',
        S_ku=S_ku,
        k_ku=k_ku,
        phi_ku=phi_ku,
        phi_w=phi_w, 
        u10=u10)



    # monostatic scattering and scattering ratios
    nrcs_co = (s_mono["Bragg"] + s_mono["specular"]) * (1 - q) + s_mono["wave_breaking"] * q
    rat = np.array([s_mono["specular"] * (1 - q), s_mono["Bragg"] * (1 - q), s_mono["wave_breaking"] * q]) / nrcs_co

    # compute monostatic co-col (VV) transfer functions and associated covariance (correlation) functions
    TV_I = rat[0] * T_sp + rat[1] * T_br_vv + rat[2] * T_wb
    _res = corr_func_bist(long_waves, TV_I, inc_m, inc_m, 0, Rt, Rt)
    II, yy, xx, Iy, yI, Ix, xI, xy, yx = _res

    # co-polar (VV) SAR spectrum
    MV = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)
    MV = np.real(MV)
    
    # compute monostatic cross-col (VH) transfer functions and covariance functions
    TH_I = T_wb * 1.0
    _res = corr_func_bist(long_waves, TH_I, inc_m, inc_m, 0, Rt, Rt)
    II, yy, xx, Iy, yI, Ix, xI, xy, yx = _res

    # cross-polar (VH) SAR spectrum
    MH = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)
    MH = np.real(MH)
    
    MV[0, 0] = 0
    MH[0, 0] = 0

    MV_nf = MV
    MH_nf = MH

    # add noise to the co-spectrum
    if noise is True:
        # spectral noise model
        shp = S.shape
        dy = long_waves["k_y"][1, 0] - long_waves["k_y"][0, 0]
        dx = long_waves["k_x"][0, 1] - long_waves["k_x"][0, 0]
        SNM = SpectralNoiseModel(obsgeo.sentinel1.swth_geo, az_res=dy, grg_res=dx, ascending=obsgeo.sentinel1.ascending)

        Sc, sigma_SV = SNM.add_noise_correlated(MV, kx, ky, num_looks, inc_m)
        # PC: There is a tiny (1e-37) imaginary component, this keeps things clean
        sigma_SV = np.real(sigma_SV)
        MV = MV + compute_noise(sigma_SV)
        
        Sc, sigma_SH = SNM.add_noise_correlated(MH, kx, ky, num_looks, inc_m)
        sigma_SH = np.real(sigma_SH)
        MH = MH + compute_noise(sigma_SH)

        SAR_cospectra_std["S1"]["V"] = sigma_SV
        SAR_cospectra_std["S1"]["H"] = sigma_SH

        MH[0, 0] = 0
        MV[0, 0] = 0

    MV_nf[0, 0] = 0
    MH_nf[0, 0] = 0
    
    # two mono-static cospectra get stored
    SAR_cospectra["S1"]["V"] = MV
    SAR_cospectra["S1"]["H"] = MH
    SAR_cospectra_nf["S1"]["V"] = MV_nf
    SAR_cospectra_nf["S1"]["H"] = MH_nf

    # compute monostatic co-pol and cross-pol cross-spectra
    if cross is True:
        II, yy, xx, Iy, yI, Ix, xI, xy, yx = corr_func_bist(long_waves, TV_I, inc_m, inc_m, 0, Rt, Rt, dT=0.075)
        cr_spec_mono_V_nf = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)
        
        II, yy, xx, Iy, yI, Ix, xI, xy, yx = corr_func_bist(long_waves, TH_I, inc_m, inc_m, 0, Rt, Rt, dT=0.075)
        cr_spec_mono_H_nf = SAR_spec_bist(II, yy, xx, Iy, yI, Ix, xI, xy, yx, kx, ky, ord=nord, al=1)

        cr_spec_mono_V = cr_spec_mono_V_nf
        cr_spec_mono_H = cr_spec_mono_H_nf

        cr_spec_mono_V_nf[0, 0] = 0
        cr_spec_mono_H_nf[0, 0] = 0

        # add noise to the cross-spectra
        if noise is True:
            cr_spec_mono_V = cr_spec_mono_V_nf + compute_noise(sigma_SV)
            cr_spec_mono_H = cr_spec_mono_H_nf + compute_noise(sigma_SH)
        
            SAR_crspectra_std["S1"]["V"] = sigma_SV
            SAR_crspectra_std["S1"]["H"] = sigma_SH
        
        cr_spec_mono_V[0, 0] = 0
        cr_spec_mono_H[0, 0] = 0
        cr_spec_mono_V_nf[0, 0] = 0
        cr_spec_mono_H_nf[0, 0] = 0

        # two mono-static cross-spectra get stored
        SAR_crspectra["S1"]["V"] = cr_spec_mono_V
        SAR_crspectra["S1"]["H"] = cr_spec_mono_H
        SAR_crspectra_nf["S1"]["V"] = cr_spec_mono_V_nf
        SAR_crspectra_nf["S1"]["H"] = cr_spec_mono_H_nf

    # ######### bistatic leading Harmony ##########
    # two mono-static cospectra
    Cm, CM, Cm_cr, CM_cr, sigma_Cm, sigma_CM, Cm_nf, CM_nf, Cm_cr_nf, CM_cr_nf = func_spectrum(
        obs_geo_concordia, 
        inc_m,
        obsgeo_angles,
        long_waves, 
        short_waves, 
        u10, 
        phi_w,
        num_looks, 
        Rt,
        k_r,
        k_p,
        cross=cross, 
        noise=noise, 
        nord=nord,
        magic_num=100,
        pol=pol, 
        rxpol=polbase)
    
    # PC: There is a tiny (1e-37) imaginary component, this keeps things clean
    sigma_Cm = np.real(sigma_Cm)
    sigma_CM = np.real(sigma_CM)
    
    SAR_cospectra["HA"][polbase[0]] = Cm
    SAR_cospectra["HA"][polbase[1]] = CM
    SAR_cospectra_std["HA"][polbase[0]] = sigma_Cm
    SAR_cospectra_std["HA"][polbase[1]] = sigma_CM
    SAR_cospectra_nf["HA"][polbase[0]] = Cm_nf
    SAR_cospectra_nf["HA"][polbase[1]] = CM_nf

    # compute cross-spectrum
    if cross is True:
        SAR_crspectra["HA"][polbase[0]] = Cm_cr
        SAR_crspectra["HA"][polbase[1]] = CM_cr
        SAR_crspectra_std["HA"][polbase[0]] = sigma_Cm
        SAR_crspectra_std["HA"][polbase[1]] = sigma_CM
        SAR_crspectra_nf["HA"][polbase[0]] = Cm_cr_nf
        SAR_crspectra_nf["HA"][polbase[1]] = CM_cr_nf

    # ######### bistatic trailing Harmony ##########
    Dm, DM, Dm_cr, DM_cr, sigma_Dm, sigma_DM, Dm_nf, DM_nf, Dm_cr_nf, DM_cr_nf = func_spectrum(
        obs_geo_discordia, 
        inc_m,
        obsgeo_angles,
        long_waves, 
        short_waves, 
        u10, 
        phi_w,
        num_looks, 
        Rt,
        k_r,
        k_p,
        cross=cross, 
        noise=noise, 
        nord=nord,
        magic_num=100,
        pol=pol, 
        rxpol=polbase)
    
    # PC: There is a tiny (1e-37) imaginary component, this keeps things clean
    sigma_Dm = np.real(sigma_Dm)
    sigma_DM = np.real(sigma_DM)
    
    SAR_cospectra["HB"][polbase[0]] = Dm
    SAR_cospectra["HB"][polbase[1]] = DM
    SAR_cospectra_std["HB"][polbase[0]] = sigma_Dm
    SAR_cospectra_std["HB"][polbase[1]] = sigma_DM
    SAR_cospectra_nf["HB"][polbase[0]] = Dm_nf
    SAR_cospectra_nf["HB"][polbase[1]] = DM_nf

    # compute cross-spectrum
    if cross is True:
        SAR_crspectra["HB"][polbase[0]] = Dm_cr
        SAR_crspectra["HB"][polbase[1]] = DM_cr
        SAR_crspectra_std["HB"][polbase[0]] = sigma_Dm
        SAR_crspectra_std["HB"][polbase[1]] = sigma_DM
        SAR_crspectra_nf["HB"][polbase[0]] = Dm_cr_nf
        SAR_crspectra_nf["HB"][polbase[1]] = DM_cr_nf
        
    if cross is True:
        return SAR_cospectra, SAR_crspectra, SAR_cospectra_std, SAR_crspectra_std, SAR_cospectra_nf, SAR_crspectra_nf
    else:
        return SAR_cospectra, SAR_cospectra_std, SAR_cospectra_nf
```

</details>
