[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*function* · **Workflows:** Forward model

```python
def make_SAR_spectra(ws, model, obs_geo_trio, wn, par, k_r, fetch=None, progress_bar=True)
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 577](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L577)

Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

#### Parameters

- **ws** (xarray.Dataset or None): Long-wave spectrum dataset, or `None` for parameterized models.
- **model** (dict): Prepared scene fields, including winds, currents, and gradients.
- **obs_geo_trio** (ObsGeoTrio): Sentinel-1 and companion observation geometries.
- **wn** (dict): Wavenumber grid for the SAR spectrum calculation.
- **par** (drama.io.cfg.ConfigFile): Configuration containing sampling, polarization, spectral, and noise settings.
- **k_r** (float): Radar wavenumber in radians per metre.
- **fetch** (float, optional): Fetch length override; defaults to the value in `par`.
- **progress_bar** (bool, default=True): Whether to show progress during the scene calculation.

#### Returns

- **xarray.Dataset**: Dataset containing the requested complex co-/cross-spectra, MACS, cutoff, and associated coordinates.

The function samples the scene, evaluates local wave spectra and radar transfer functions, and assembles the L1c outputs.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.get_angles_at_index`](stereoid.instrument.radar_model.ObsGeo.get_angles_at_index) — Return the observation angles at an array index.
- [`stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) — Compute the azimuth cut-off and MACS from a long-wave spectrum.
- [`stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) — Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum.
- [`stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator`](stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator) — Parameters ---------- ws : xarray.Dataset Dataset containing: - ws.lat - ws.lon - ws.efth(station, ...) k : int Number of nearest neighbors to use.
- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.
- [`stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff`](stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff) — Precompute interpolation weights for rotating a spectrum into the bistatic frame.
- [`stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_sar`](stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_sar) — Wave numbers for SAR spectra in a Cartesian grids (kx=cross,ky=along) Parameters: ----------- scene_size: int Number of points in the x and y direction dx = 5 : float Range resolution dy = 15: float Azimuthal resolution Returns ------- dict Dictionary with k_x, k_y, k, omega, phi, dks
- [`stereoid.oceans.tools.observation_tools.set_polarization`](stereoid.oceans.tools.observation_tools.set_polarization) — Resolve the receive polarization basis.
- [`stereoid.oceans.waves.spectral_conversions.SWAN2Cartesian`](stereoid.oceans.waves.spectral_conversions.SWAN2Cartesian) — Convert a SWAN frequency-direction spectrum to a Cartesian wavenumber spectrum.
- [`stereoid.oceans.waves.wave_spectra.DandP_spread`](stereoid.oceans.waves.wave_spectra.DandP_spread) — Parameters ---------- k theta u_10 fetch
- [`stereoid.oceans.waves.wave_spectra.elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily) — Compute the omnidirectional Elfouhaily et al. (1997) wave spectrum.
- [`stereoid.utils.tools.nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) — Apply Gaussian smoothing without treating missing values as zeros.
- [`stereoid.utils.tools.print_info_spec`](stereoid.utils.tools.print_info_spec) — Log which spectral components are used for a spectrum type.
- [`stereoid.utils.tools.progress`](stereoid.utils.tools.progress) — Return an iterable over a range, with a progress bar if requested.

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def make_SAR_spectra(
    ws,
    model,
    obs_geo_trio,
    wn,
    par,
    k_r,
    fetch = None, 
    progress_bar = True,
):
    """Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

    Parameters
    ----------
    ws : xarray.Dataset or None
        Long-wave spectrum dataset, or ``None`` for parameterized models.
    model : dict
        Prepared scene fields, including winds, currents, and gradients.
    obs_geo_trio : ObsGeoTrio
        Sentinel-1 and companion observation geometries.
    wn : dict
        Wavenumber grid for the SAR spectrum calculation.
    par : drama.io.cfg.ConfigFile
        Configuration containing sampling, polarization, spectral, and noise
        settings.
    k_r : float
        Radar wavenumber in radians per metre.
    fetch : float, optional
        Fetch length override; defaults to the value in ``par``.
    progress_bar : bool, default=True
        Whether to show progress during the scene calculation.

    Returns
    -------
    xarray.Dataset
        Dataset containing the requested complex co-/cross-spectra, MACS,
        cutoff, and associated coordinates.

    The function samples the scene, evaluates local wave spectra and radar
    transfer functions, and assembles the L1c outputs.
    """
    
    spec_samp   = getattr(par,'spec_samp')
    lambda_max  = getattr(par,'SAR_spectra_lambda_max')
    n           = getattr(par,'SAR_spectra_looks')
    txpol       = getattr(par,'txpol')
    rxpol       = getattr(par,'rxpolbase')
    spec_type   = getattr(par,'spec_type_imacs_cutoff')
    spec_model  = getattr(par,'spec_model')
    k_l         = getattr(par,'k_l')
    noise       = getattr(par,'SAR_spectra_noise')
    model_shp   = model["wnd_norm"].shape
    
    # Low-pass filter the input grids to compute the spectra (NaN-aware, so masked
    # pixels neither spread NaNs nor get filled). Not applied for the LUT (spec_samp = 1).
    valid_scene = np.isfinite(model["wnd_norm"])
    if spec_samp[0] != 1 or spec_samp[1] != 1:
        sigma = (spec_samp[0] / 3, spec_samp[1] / 3)
        w_x = tools.nan_gaussian_filter(model["wnd_norm"] * np.cos(model["wnd_dir"]), sigma=sigma, axes=(0, 1))
        w_y = tools.nan_gaussian_filter(model["wnd_norm"] * np.sin(model["wnd_dir"]), sigma=sigma, axes=(0, 1))
        model["wnd_norm"] = np.where(valid_scene, np.sqrt(w_x ** 2 + w_y ** 2), np.nan)
        model["wnd_dir"] = np.where(valid_scene, np.arctan2(w_y, w_x), np.nan)

        # filter current gradients
        for key in ("dudy", "dudx", "dvdy", "dvdx"):
            model[key] = tools.nan_gaussian_filter(model[key], sigma=sigma, axes=(0, 1))

    # set modulation transfer functions to zero
    # effectively we ignore the effect of currents on the transfer functions
    #mod_transfer['ux'] = np.zeros(mod_transfer['ux'].shape)
    #mod_transfer['uy'] = np.zeros(mod_transfer['ux'].shape)
    #mod_transfer['vx'] = np.zeros(mod_transfer['ux'].shape)
    #mod_transfer['vy'] = np.zeros(mod_transfer['ux'].shape)

    # Polarimetry for rotations
    rxpol, polbase = obs_tools.set_polarization(rxpol)
    
    # compute one SAR spectrum per [spec_samp] km x [spec_samp] km
    mode = getattr(par, 'mode')
    if mode in ('WV', 'WM'):
        dx, dy = 5, 5
    elif mode == 'IWS':
        dx, dy = 5, 20
    else:
        raise ValueError(f"Unsupported SAR mode: {mode}")
    wn_grid = wave_number_grids_sar(lambda_max, dx=dx, dy=dy)
    kshp = wn_grid["k"].shape
    
    # az and grg grid for averaged spectra
    az      = model['az']
    grg     = model['grg']
    daz     = az[1]-az[0]
    dgrg    = grg[1]-grg[0]
    az_ds   = az[::spec_samp[0]] + spec_samp[0]*daz/2
    grg_ds  = grg[::spec_samp[1]] + spec_samp[1]*dgrg/2
    mshp    = (az_ds.shape[0], grg_ds.shape[0])
    
    incidence = np.stack((
        obs_geo_trio.sentinel1.inc_m[0][::int(spec_samp[1])],
        obs_geo_trio.concordia.inc_b[0][::int(spec_samp[1])],
        obs_geo_trio.discordia.inc_b[0][::int(spec_samp[1])]), axis=-1)
    
    # This is the squint angle of the physical receiver
    bist_ang = np.stack((
        np.zeros_like(obs_geo_trio.concordia.bist_ang[0][::int(spec_samp[1])]), 
        obs_geo_trio.concordia.bist_ang[0][::int(spec_samp[1])],
        obs_geo_trio.discordia.bist_ang[0][::int(spec_samp[1])]), axis=-1)
    
    # This is the orientation of the [az,grg] grid wrt to North
    phi_r = model['phi_r'][::int(spec_samp[0]),::int(spec_samp[1])]
    
    # This is the squint angle of the monstatic equivalent
    u           = np.sin(obs_geo_trio.concordia.inc_m) + np.cos(obs_geo_trio.concordia.bist_ang) * np.sin(obs_geo_trio.concordia.inc_b)
    me_ang_ha   = np.arctan2(np.sin(obs_geo_trio.concordia.bist_ang) * np.sin(obs_geo_trio.concordia.inc_b), u)
    u           = np.sin(obs_geo_trio.discordia.inc_m) + np.cos(obs_geo_trio.discordia.bist_ang) * np.sin(obs_geo_trio.discordia.inc_b)
    me_ang_hb   = np.arctan2(np.sin(obs_geo_trio.discordia.bist_ang) * np.sin(obs_geo_trio.discordia.inc_b), u)
    me_ang      = np.stack((
                    np.zeros_like(me_ang_ha), 
                    me_ang_ha,
                    me_ang_hb), axis=-1).squeeze()
    me_ang      = me_ang[::int(spec_samp[1]),:]
    
    # For debugging
    # print('az: ',az.shape)
    # print('az_ds: ',az_ds.shape)
    # print('grg: ',grg.shape)
    # print('grg_ds: ',grg_ds.shape)
    # print('inc: ',obs_geo_trio.concordia.inc_m[0].shape)
    # print('inc_ds: ',incidence[:,0].shape)
    
    # Save kx and ky as sorted vectors
    kx = np.sort(wn_grid['k_x'],axis=1)[0,:]
    ky = np.sort(wn_grid['k_y'],axis=0)[:,0]
    
    wn_grid['kx_vec'] = kx
    wn_grid['ky_vec'] = ky
    pg = progress_bar

    listsat = ("S1", "HA", "HB")
    # centre pixel of each output cell
    ci = np.minimum(np.arange(0, model_shp[0], spec_samp[0]) + spec_samp[0] // 2, model_shp[0] - 1)
    cj = np.minimum(np.arange(0, model_shp[1], spec_samp[1]) + spec_samp[1] // 2, model_shp[1] - 1)
    lon = np.zeros(mshp)
    lat = np.zeros(mshp)
    if 'longitude' in model.keys():
        lon = np.asarray(model['longitude'])[np.ix_(ci, cj)].copy()
    if 'latitude' in model.keys():
        lat = np.asarray(model['latitude'])[np.ix_(ci, cj)].copy()
    
    spec_out = xr.Dataset(
        data_vars={
            'cospec_r': (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32)),
            'cospec_i': (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32)),
            'crspec_r': (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32)),
            'crspec_i': (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32)),
            'rmacs': (('az','grg','sat','pol'), np.full((mshp[0],mshp[1],3,2), np.nan, dtype=np.float32)),
            'imacs': (('az','grg','sat','pol'), np.full((mshp[0],mshp[1],3,2), np.nan, dtype=np.float32)),
            'cutoff': (('az','grg','sat','pol'), np.full((mshp[0],mshp[1],3,2), np.nan, dtype=np.float32)),
            # 'Hs': (('az','grg'),  np.zeros((mshp[0],mshp[1])))
        },
        coords={
            'az': az_ds,
            'grg': grg_ds,
            'sat': ['S1', 'HA', 'HB'],
            'pol': ['m', 'M'],
            'kx': kx,
            'ky': ky,
            'latitude': (('az', 'grg'), lat),
            'longitude': (('az', 'grg'), lon),
            'inc': (('grg', 'sat'), incidence),
            'phi_s': (('grg', 'sat'), -bist_ang),
            'phi_s_me': (('grg', 'sat'), -me_ang),
            "phi_r": (("az","grg"), phi_r),
        }
    )
    
    if noise:
        spec_out['cospec_std']  = (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32))
        spec_out['crspec_std']  = (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32))
    
    if getattr(par,'save_noise_free_icsm',False):
        spec_out['cospec_r_nf'] = (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32))
        spec_out['cospec_i_nf'] = (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32))
        spec_out['crspec_r_nf'] = (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32))
        spec_out['crspec_i_nf'] = (('az','grg','sat','pol','kx','ky'), np.full((mshp[0],mshp[1],3,2,kx.shape[0],ky.shape[0]), np.nan, dtype=np.float32))

    tools.print_info_spec(spec_type)

    if spec_model == 'WW3' and 'lat' not in ws.dims and 'lat' in ws.coords:
        interp = SpectralInterpolator(ws, k=3)
    
    # look in two directions through the scene
    for j in tools.progress(0, model_shp[1], step=spec_samp[1], progress_bar=pg): # this goes through the 'x-direction' (range)

        # centre pixel of the cell in range
        jc = min(j + spec_samp[1] // 2, model_shp[1] - 1)

        # observation geometry
        obs_geo_c_angles_j = obs_geo_trio.concordia.get_angles_at_index([0, jc]) 
        obs_geo_d_angles_j = obs_geo_trio.discordia.get_angles_at_index([0, jc])
        
        inc_tx      = obs_geo_c_angles_j.inc_m
        inc_rxc     = obs_geo_c_angles_j.inc_b
        inc_rxd     = obs_geo_d_angles_j.inc_b
        bist_c      = obs_geo_c_angles_j.bist_ang
        bist_d      = obs_geo_d_angles_j.bist_ang
        S1_angles   = ObsGeoAngles(inc_tx, inc_tx, 0)
        HA_angles   = ObsGeoAngles(inc_tx, inc_rxc, bist_c)
        HB_angles   = ObsGeoAngles(inc_tx, inc_rxd, bist_d)

        # rotations for cutoff computations (heading satellite)
        vtx_h, wts_h = rotation_cutoff(HA_angles, wn_grid)

        # rotations for cutoff computations (trailing satellite)
        vtx_t, wts_t = rotation_cutoff(HB_angles, wn_grid)

        for i in range(0, model_shp[0], spec_samp[0]):  # this goes through the 'y-direction' (azimuth)

            # centre pixel of the cell in azimuth
            ic = min(i + spec_samp[0] // 2, model_shp[0] - 1)

            # Skip cells whose centre pixel is masked in the input scene (outputs stay NaN)
            if not valid_scene[ic, jc]:
                continue

            rwnd_dir    = model["wnd_dir"][ic, jc]
            nwnd_local  = model["wnd_norm"][ic, jc]

            # This computes a local wind-wave spectrum for SAR transfer function
            # The wind-wave spectrum S_ku is computed on a logarithmic wave number grid
            _, S_ku, _, k_p = compute_spec(
                ws, 
                wn, 
                model, 
                model_shp, 
                spec_type, 
                spec_model, 
                (ic, jc), 
                fetch=fetch, 
                k_l=k_l)
            
            # This computes the 'resolved' wave spectrum on a Cartesian grid
            # To this wave spectrum the SAR spectral transfer functions will be applied
            if (spec_type == "SWAN_noneq" or spec_type == "Elf_noneq") and spec_model != "WW3":
                ws_dir = (90 - (ws.dir - 180)) % 360
                # # on this grid the SAR spectrum is computed
                # get long-wave spectrum as the average of
                spec_count = 0
                E = np.zeros(ws.efth[0, jc + ic * model_shp[1], :, :].shape)
                # These loops add up the spectra over the region designated by spec_samp and averages them
                # This can probably be done more efficiently
                # FIXME: we make the odd/even spec_samp to odd filter length (so creates overlap)
                for ja in range(jc - int(spec_samp[1] / 2), jc + int(spec_samp[1] / 2) + 1):
                    for ia in range(ic - int(spec_samp[0] / 2), ic + int(spec_samp[0] / 2) + 1):
                        if np.logical_and(ja > -1, ja < model_shp[1]):
                            if np.logical_and(ia > -1, ia < model_shp[0]):
                                # masked pixels do not contribute to the cell average
                                if not valid_scene[ia, ja]:
                                    continue
                                E_temp = ws.efth[0, ja + ia * model_shp[1], :, :]
                                E_temp = np.array(E_temp.values)
                                if not np.all(np.isfinite(E_temp)):
                                    continue
                                E = E + E_temp
                                spec_count = spec_count + 1
                if spec_count == 0:
                    continue
                E = E / spec_count
                S = spectral_conv.SWAN2Cartesian(
                    E, 
                    ws.freq.values, 
                    ws_dir.values, 
                    wn_grid["k_x"],
                    wn_grid["k_y"], 
                    wn_grid["dks"]
                )
                S[0, 0] = 0
            
            elif spec_type == "WW3" or spec_type == "Elf_noneq":
                # # on this grid the SAR spectrum is computed
                # get long-wave spectrum as the average of
                spec_count = 0
                ws_dir = (90 - (ws.dir - 180)) % 360
                
                E = np.zeros((ws.freq.values.shape[0],ws.dir.values.shape[0]))
                # These loops add up the spectra over the region designated by spec_samp and averages them
                # This can probably be done more efficiently
                # FIXME: we make the odd/even spec_samp to odd filter length (so creates overlap)
                for ja in range(jc - int(spec_samp[1] / 2), jc + int(spec_samp[1] / 2) + 1):
                    for ia in range(ic - int(spec_samp[0] / 2), ic + int(spec_samp[0] / 2) + 1):
                        if np.logical_and(ja > -1, ja < model_shp[1]):
                            if np.logical_and(ia > -1, ia < model_shp[0]):
                                # masked pixels do not contribute to the cell average
                                if not valid_scene[ia, ja]:
                                    continue
                                if 'ws_station' in model:
                                    # Sparse scene (spec_samp = [1, 1]): the cell's own station
                                    E_temp = ws.efth.sel(station=model['ws_station'][ia, ja]).values
                                elif 'lat' in ws.dims:
                                    E_temp = ws.efth.sel(lat=model['lat'][ia,ja], lon=model['lon'][ia,ja], method='nearest').values
                                elif 'lat' in ws.coords:
                                    E_temp = interp(model['lat'][ia, ja].item(),model['lon'][ia, ja].item())
                                else:
                                    raise ValueError("Dataset must contain 'lat' and 'lon' coordinates to select by location.")
                                if not np.all(np.isfinite(E_temp)):
                                    continue
                                E = E + E_temp
                                spec_count = spec_count + 1
                if spec_count == 0:
                    continue
                E = E / spec_count
                ws_dir_cell = ws_dir.values
                if 'ws_station' in model:
                    # rotate into the cell's radar frame (no wrap: the conversion uses the first direction step)
                    ws_dir_cell = ws_dir_cell + np.degrees(model['rot_angle'][ic, jc])
                S = spectral_conv.SWAN2Cartesian(
                    E,
                    ws.freq.values,
                    ws_dir_cell,
                    wn_grid["k_x"],
                    wn_grid["k_y"],
                    wn_grid["dks"]
                )
                S[0, 0] = 0
            else:
                dphi    = np.angle(np.exp(1j * (wn_grid["phi"] - rwnd_dir)))
                k       = wn_grid["k"]
                elf     = (swave_spectra.DandP_spread(k, dphi, nwnd_local, fetch) * swave_spectra.elfouhaily(k, nwnd_local, fetch) / k)
                S       = np.where(k > 0, elf, 0)


            # scaling to work with Fourier transforms
            # S = S * dks * dks * numberofk * numberofk
            S = S * wn_grid["dks"] * kshp[0] * kshp[1]
            # dks is already the two-dimensional cell size

            # Output cell indices
            ii = i // spec_samp[0]
            jj = j // spec_samp[1]

            # Resolved wave spectrum
            wn_grid["S"] = S
            # Wind-wave spectrum for transfer functions
            wn["S"] = S_ku
            # This function computes the polarimetric transfer functions, the cross-covariance functions and eventually the spectra
            cospec_tmp, crspec_tmp, cospec_tmp_std, crspec_tmp_std, cospec_tmp_nf, crspec_tmp_nf = SAR_model.run_spectra_SWB(
                obs_geo_trio,
                inc_tx, 
                wn_grid,
                wn, 
                nwnd_local,
                rwnd_dir, 
                n,
                k_r,
                k_p,
                cross=True,
                noise=noise,
                nord=4,
                pol=txpol,
                polbase=rxpol,
                short_wave_spec_type='polar')
            
            # print(f"Memory usage line 935 spectrum_tools: {process.memory_info().rss / 1024**2:.2f} MB")

            # store co-spectra and cross-spectra
            for sat in cospec_tmp.keys():
                for pol in cospec_tmp[sat].keys():
                    
                    # PC: We use m/M for everything, with the understanding that m=H and M=V for S1
                    pol_ = pol
                    if pol == 'H':
                        pol_ = 'm'
                    if pol == 'V':
                        pol_ = 'M'
                    
                    # co-spectra
                    # co_spec[sat][pol][ii, jj, :, :] = cospec_tmp[sat][pol][:, :]
                    spec_out['cospec_r'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.real(np.fft.fftshift(cospec_tmp[sat][pol])).T
                    spec_out['cospec_i'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.imag(np.fft.fftshift(cospec_tmp[sat][pol])).T
                    if noise:
                        spec_out['cospec_std'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.fft.fftshift(cospec_tmp_std[sat][pol]).T
                    
                    # cr-spectra
                    # cr_spec[sat][pol][ii, jj, :, :] = crspec_tmp[sat][pol][:, :]
                    spec_out['crspec_r'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.real(np.fft.fftshift(crspec_tmp[sat][pol])).T
                    spec_out['crspec_i'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.imag(np.fft.fftshift(crspec_tmp[sat][pol])).T
                    if noise:
                        spec_out['crspec_std'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.fft.fftshift(crspec_tmp_std[sat][pol]).T
                    
                    if getattr(par,'save_noise_free_icsm',False):
                        spec_out['cospec_r_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.real(np.fft.fftshift(cospec_tmp_nf[sat][pol])).T
                        spec_out['cospec_i_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.imag(np.fft.fftshift(cospec_tmp_nf[sat][pol])).T
                        spec_out['crspec_r_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.real(np.fft.fftshift(crspec_tmp_nf[sat][pol])).T
                        spec_out['crspec_i_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.imag(np.fft.fftshift(crspec_tmp_nf[sat][pol])).T

                    # plot for debugging
                    # wsplt.plot_sar_spec(spec_out,'crspec_r',ii,jj,sat,pol_)

            # cut-off and macs
            dic_angles = {"S1": S1_angles, "HA": HA_angles, "HB": HB_angles}
            for sat in listsat:
                if sat == 'S1':
                    _vtx = np.zeros((3, 3))
                    _wts = np.zeros((3, 3))
                elif sat == 'HA':
                    _vtx = vtx_h
                    _wts = wts_h
                elif sat == 'HB':
                    _vtx = vtx_t
                    _wts = wts_t
                else:
                    logger.error(f"Unknown satellite name {sat}")
                
                # Get MACS and cutoff from cross-spec
                for pol in crspec_tmp[sat].keys():
                    
                    # PC: We use m/M for everything, with the understanding that m=H and M=V for S1
                    pol_ = pol
                    if pol == 'H':
                        pol_ = 'm'
                    if pol == 'V':
                        pol_ = 'M'
                    
                    wn_grid["S"] = crspec_tmp[sat][pol]
                    _res = SAR_model.cutoff_and_macs(
                        wn_grid, 
                        dic_angles[sat],
                        compute_macs=True,
                        compute_cutoff=True,
                        vtx=_vtx, 
                        wts=_wts)
                    
                    # cutoff[sat][pol][ii, jj], macs[sat][pol][ii, jj] = _res
                    spec_out['rmacs'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.real(_res[1])
                    spec_out['imacs'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = np.imag(_res[1])
                    spec_out['cutoff'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] = _res[0]
                    
                    # Mask the ICSM
                    if getattr(par,'compress_icsm',False):
                        # Mask for removing values beyond 3x cutoff wn
                        mask = np.fft.fftshift(_res[2]).T
                        
                        spec_out['cospec_r'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}]    *= mask
                        spec_out['cospec_i'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}]    *= mask
                        spec_out['cospec_std'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}]  *= mask
                        spec_out['crspec_r'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}]    *= mask
                        spec_out['crspec_i'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}]    *= mask
                        spec_out['crspec_std'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}]  *= mask
                        
                        if getattr(par,'save_noise_free_icsm',False):
                            spec_out['cospec_r_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] *= mask
                            spec_out['cospec_i_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] *= mask
                            spec_out['crspec_r_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] *= mask
                            spec_out['crspec_i_nf'].isel(az=ii,grg=jj).loc[{'sat':sat, 'pol':pol_}] *= mask
                    
            if 'longitude' in model.keys():
                lon[ii, jj] = model['longitude'][ic, jc]
            if 'latitude' in model.keys():
                lat[ii, jj] = model['latitude'][ic, jc]
            
            # Free up memory    
            wn_grid.pop("S", None)
            wn.pop("S", None)
            del cospec_tmp
            del crspec_tmp
            del cospec_tmp_std
            del crspec_tmp_std
            del cospec_tmp_nf
            del crspec_tmp_nf
            gc.collect()
            # libc.malloc_trim(0)
            
            # swh[ii, jj] = compute_swh(wn_grid)

            # For debugging
            # Plot MACS phase vs EFTH
            # phi_macs_S1 = np.angle(macs['S1']['H'][ii, jj])
            # phi_macs_HA = np.angle(macs['HA']['M'][ii, jj])
            # phi_macs_HB = np.angle(macs['HB']['M'][ii, jj])
            # wsplt.plot_polar_efth(ws,lat=model['lat'][i, j],lon=model['lon'][i, j],figsize=(8,6), rad_lims=(0,0.9), plotVec=phi_macs_S1)
            # wsplt.plot_polar_efth(ws,lat=model['lat'][i, j],lon=model['lon'][i, j],figsize=(8,6), rad_lims=(0,0.9), plotVec=phi_macs_HA)
            # wsplt.plot_polar_efth(ws,lat=model['lat'][i, j],lon=model['lon'][i, j],figsize=(8,6), rad_lims=(0,0.9), plotVec=phi_macs_HB)

    # Update swh and downsampled lat/lon coords
    # spec_out["Hs"]        = (('az','grg'), swh)
    spec_out["latitude"]  = (('az','grg'), lat)
    spec_out["longitude"] = (('az','grg'), lon)
    
    # print(f"Memory usage line 1059 spectrum_tools: {process.memory_info().rss / 1024**2:.2f} MB")
    
    return spec_out
```

</details>
