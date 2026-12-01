[API](API) / [stereoid.oceans.forward_models.backscatter_doppler_tools](stereoid.oceans.forward_models.backscatter_doppler_tools)

*function* · **Workflows:** Forward model

```python
def backscatter_doppler(ws, model, obs_geo_trio, wn, fetch, par)
```

Defined in [`stereoid/oceans/forward_models/backscatter_doppler_tools.py`, line 58](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/backscatter_doppler_tools.py#L58)

Simulate polarimetric bistatic backscatter, covariance, and Doppler.

#### Parameters

- **ws** (xarray.Dataset or None): Long-wave spectrum dataset.
- **model** (dict): Prepared wind, current, location, and gradient scene fields.
- **obs_geo_trio** (ObsGeoTrio): Sentinel-1 and companion observation geometries.
- **wn** (dict): Wavenumber grid used to evaluate each local spectrum.
- **fetch** (float or None): Fetch override for LUT runs; regular runs estimate fetch from the input wave spectrum.
- **par** (drama.io.cfg.ConfigFile): Forward-model settings, including polarizations, spectral choices and the orbit direction (`ascending`, default True).

#### Returns

- **xarray.Dataset**: Noise-free L1b variables and coordinates, including NRCS, covariance, Doppler, wave-breaking fraction, and estimated fetch and wave height.

The function evaluates a local wave spectrum at each valid scene pixel, applies monostatic and bistatic scattering models, and assembles L1b data. The cross-pol NRCS and Doppler contain wave breaking and Bragg scattering. `xdop` is the phase of the cross-channel term relative to the channel covariance, so a negative covariance does not add pi. `dop` and `xdop` include the current Doppler; `wave_dop` and `wave_xdop` do not.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.get_angles_at_index`](stereoid.instrument.radar_model.ObsGeo.get_angles_at_index) — Return the observation angles at an array index.
- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator`](stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator) — Parameters ---------- ws : xarray.Dataset Dataset containing: - ws.lat - ws.lon - ws.efth(station, ...) k : int Number of nearest neighbors to use.
- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) — Evaluate monostatic backscatter and Doppler for a polar wave spectrum.
- [`stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar) — Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum.
- [`stereoid.oceans.forward_models.wrappers.make_grids_bistatic`](stereoid.oceans.forward_models.wrappers.make_grids_bistatic) — Allocate bistatic backscatter and Doppler component grids.
- [`stereoid.oceans.forward_models.wrappers.make_grids_mono`](stereoid.oceans.forward_models.wrappers.make_grids_mono) — Allocate monostatic backscatter and Doppler component grids.
- [`stereoid.oceans.tools.observation_tools.compute_rotation_polar`](stereoid.oceans.tools.observation_tools.compute_rotation_polar) — Rotate a polar spectrum in direction.
- [`stereoid.oceans.tools.observation_tools.set_polarization`](stereoid.oceans.tools.observation_tools.set_polarization) — Resolve the receive polarization basis.
- [`stereoid.oceans.waves.wave_spectra.fetch_from_kp`](stereoid.oceans.waves.wave_spectra.fetch_from_kp) — Estimate fetch from the spectral peak wavenumber.
- [`stereoid.polarimetry.pol_rotations.monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) — Bistatic covariance from monostatic-equivalent NRCS.
- [`stereoid.utils.tools.print_info_spec`](stereoid.utils.tools.print_info_spec) — Log which spectral components are used for a spectrum type.
- [`stereoid.utils.tools.progress`](stereoid.utils.tools.progress) — Return an iterable over a range, with a progress bar if requested.

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def backscatter_doppler(
    ws,
    model,
    obs_geo_trio,
    wn,
    fetch,
    par,
):
    """Simulate polarimetric bistatic backscatter, covariance, and Doppler.

    Parameters
    ----------
    ws : xarray.Dataset or None
        Long-wave spectrum dataset.
    model : dict
        Prepared wind, current, location, and gradient scene fields.
    obs_geo_trio : ObsGeoTrio
        Sentinel-1 and companion observation geometries.
    wn : dict
        Wavenumber grid used to evaluate each local spectrum.
    fetch : float or None
        Fetch override for LUT runs; regular runs estimate fetch from the
        input wave spectrum.
    par : drama.io.cfg.ConfigFile
        Forward-model settings, including polarizations, spectral choices and
        the orbit direction (``ascending``, default True).

    Returns
    -------
    xarray.Dataset
        Noise-free L1b variables and coordinates, including NRCS, covariance,
        Doppler, wave-breaking fraction, and estimated fetch and wave height.

    The function evaluates a local wave spectrum at each valid scene pixel,
    applies monostatic and bistatic scattering models, and assembles L1b data.
    The cross-pol NRCS and Doppler contain wave breaking and Bragg scattering.
    ``xdop`` is the phase of the cross-channel term relative to the channel
    covariance, so a negative covariance does not add pi. ``dop`` and ``xdop``
    include the current Doppler; ``wave_dop`` and ``wave_xdop`` do not.
    """
    # TODO: The wrappers should go to the forward_models directory, as they are part of the RIM
    
    f0                      = getattr(par,'f0')
    txpol                   = getattr(par,'txpol')
    rxpol                   = getattr(par,'rxpolbase')
    spec_type               = getattr(par,'spec_type_doppler_backscatter')
    spec_model              = getattr(par,'spec_model')
    k_l                     = getattr(par,'k_l')
    add_current_Doppler     = getattr(par,'add_current_Doppler')
    progress_bar            = getattr(par,'progress_bar')
    ascending               = getattr(par,'ascending',True)

    # polarimetry for rotations
    # pol='V'
    SHP = model["wnd_norm"].shape
    rxpol, polbase = obs_tools.set_polarization(rxpol)
    # monostatic
    nrcs_mono, dop_mono, q = wrappers.make_grids_mono(SHP)

    # bistatic (heading)
    nrcs_me1, dop_me1, _ = wrappers.make_grids_bistatic(SHP)
    
    # bistatic (trailing)
    nrcs_me2, dop_me2, _ = wrappers.make_grids_bistatic(SHP)
    
    # Products as specified in Product Specification Document.
    nrcsd = {"S1": {}, "HA": {}, "HB": {}}
    dopd  = {"S1": {}, "HA": {}, "HB": {}}
    geom  = {"S1": {}, "HA": {}, "HB": {}}
    covd  = {
        "S1": np.zeros(SHP, dtype=complex),     # S1 has no M-m covariance
        "HA": np.full(SHP, np.nan + 1j*np.nan, dtype=complex),
        "HB": np.full(SHP, np.nan + 1j*np.nan, dtype=complex),
    }
    xdop = {
        "S1": np.zeros(SHP),                    # S1 has no cross-pol Doppler
        "HA": np.full(SHP, np.nan),
        "HB": np.full(SHP, np.nan),
    }
    
    for key in nrcsd.keys():
        geom[key] = {"incidence": np.zeros((SHP[0])), "other": np.zeros((SHP[0]))}
        if key == "S1":
            # Here for now I chose to use H/V for S1, but we could also just stay with m (=H) and M (=V)
            nrcsd[key] = {"H": np.full(SHP, np.nan), "V": np.full(SHP, np.nan)}
            dopd[key]  = {"H": np.full(SHP, np.nan), "V": np.full(SHP, np.nan)}
        else:
            nrcsd[key] = {polbase[0]: np.full(SHP, np.nan), polbase[1]: np.full(SHP, np.nan)}
            dopd[key]  = {polbase[0]: np.full(SHP, np.nan), polbase[1]: np.full(SHP, np.nan)}
        

    tools.print_info_spec(spec_type)
    (obs_geo_concordia, obs_geo_discordia) = (obs_geo_trio.concordia,obs_geo_trio.discordia)
    Hs = np.full(SHP, np.nan)
    
    # Peak wavenumber. Will be determined by compute_spec based on input wave spectrum
    # In LUT mode, k_p is determined by the input fetch
    k_p = np.full(SHP, np.nan)
    
    if spec_model != 'LUT':
        fetch   = np.full(SHP, np.nan)
    else:
        fetch   = np.ones(SHP) * fetch
    
    # loop over all pixels
    # goes over each column (constant range)
    k0 = np.pi * 2 * f0 / co.c

    # station-based WW3 spectra: build the KD-tree interpolator once
    if spec_model == 'WW3' and 'lat' not in ws.dims and 'lat' in ws.coords:
        interp = spec_tools.SpectralInterpolator(ws, k=3)

    for j in tools.progress(0, SHP[1], step=1, progress_bar=progress_bar):
        
        # Detect which pixels are valid in this column
        valid_i = np.flatnonzero(np.isfinite(model["wnd_norm"][:, j]))

        if valid_i.size == 0:
            continue

        # we use the griddata interpolator to rotate the spectrum
        # in azimuth this is always more-or-less the same, so we can use the same indices

        # read transmitter and receivers incident and bistatic angles
        (obs_geo_c_angles_j,obs_geo_d_angles_j) = (obs_geo_trio.concordia.get_angles_at_index([0, j]), 
                                                   obs_geo_trio.discordia.get_angles_at_index([0, j]))

        # for both the trailing and heading satellite we compute the monostatic equivalent geometry
        # this is required for the correct computation of backscatter and Doppler (which includes a rotation of the spectrum)
        # relevant variables are:
        # - 'bistatic_angle_me_c/d': wrongly named, it is the angle between the ground-range direction and 'cross-track'
        # - 'inc_me_c/d': monostatic equivalent incidence angle
        # - 'kr_c/d': the effective range-projected wavelength (will not change too much)
        inc_tx = obs_geo_c_angles_j.inc_m
        
        # HA/Concordia (leading): monstatic equivalent angles and wavenumbers
        inc_me_c            = obs_geo_concordia.swth_geo.inc2me_inc(inc_tx, ascending=obs_geo_concordia.ascending)
        inc_rx              = obs_geo_c_angles_j.inc_b
        bist_ang            = obs_geo_c_angles_j.bist_ang
        bistatic_angle_me_c = np.arctan2(np.sin(bist_ang) * np.sin(inc_rx), (np.sin(inc_tx) + np.cos(bist_ang) * np.sin(inc_rx)))
        obs_geo_me_angles_c = ObsGeoAngles(inc_me_c, None, bistatic_angle_me_c)
        kr_c                = k0 * obs_geo_concordia.swth_geo.inc2me_k_scaling(inc_tx, ascending=obs_geo_concordia.ascending)
        
        # HB/Discordia (trailing): monstatic equivalent angles and wavenumbers
        inc_me_d            = obs_geo_discordia.swth_geo.inc2me_inc(inc_tx, ascending=obs_geo_discordia.ascending)
        inc_rx              = obs_geo_d_angles_j.inc_b
        bist_ang            = obs_geo_d_angles_j.bist_ang
        bistatic_angle_me_d = np.arctan2(np.sin(bist_ang) * np.sin(inc_rx), (np.sin(inc_tx) + np.cos(bist_ang) * np.sin(inc_rx)))
        obs_geo_me_angles_d = ObsGeoAngles(inc_me_d, None, bistatic_angle_me_d)
        kr_d                = k0 * obs_geo_discordia.swth_geo.inc2me_k_scaling(inc_tx, ascending=obs_geo_discordia.ascending)

        for i in valid_i:  # goes over each valid pixel (y-direction)

            # Local wind
            wnd_dir     = model["wnd_dir"][i, j]
            nwnd_local  = model["wnd_norm"][i, j]

            # Read local wave spectrum
            if spec_model == 'WW3':
                if 'lat' in ws.dims:
                    E = ws.efth.sel(lat=model['lat'][i,j], lon=model['lon'][i,j], method='nearest').values
                elif 'lat' in ws.coords:
                    E = interp(model['lat'][i, j].item(),model['lon'][i, j].item())
                else:
                    raise ValueError("Dataset must contain 'lat' and 'lon' coordinates to select by location.")
                
                # this tells you what is getting indexed (for debugging)
                # lat_vals = ws.lat.values
                # lon_vals = ws.lon.values
                # lat_idx = np.argmin(np.abs(lat_vals -  model['lat'][i, j]))
                # lon_idx = np.argmin(np.abs(lon_vals -  model['lon'][i, j]))
            
            elif spec_model == 'LUT':
                E = None    
            else: 
                E =  ws.efth[0, j + i * SHP[1], :, :].values

            if 'wave_breaking' in model.keys():
                q_model = model['wave_breaking'][i,j]

            # computes a wind-wave spectrum (or what we refer to as short waves) for each pixel on a non-linear wavenumber grid
            B, S, S_q, k_p[i,j] = spec_tools.compute_spec(
                ws,
                wn,
                model,
                SHP,
                spec_type,
                spec_model,
                (i, j), 
                fetch=fetch[i,j], 
                k_l=k_l
            )

            # Estimate the fetch and SWH to check if the magnitudes make sense
            # This fetch is not used for anything, it's just an approximate guess
            if spec_type != 'LUT':
                fetch[i, j] = wave_spectra.fetch_from_kp(k_p[i,j],nwnd_local)
                Ef          = trapezoid(E, ws.dir.values, axis=1)
                m0          = trapezoid(Ef, ws.freq.values)
                Hs[i,j]     = 4 * np.sqrt(m0) 

            # Plot the wave, curvature, etc specta in wavenumber domain (for debugging)
            # wsplt.plot_wavenumber_spectra(S, wn['k'], wn['phi'])

            # - monostatic - #
            # the monostatic wrapper computes monostatic backscatter, Doppler and the wave breaking fraction
            # backscatter and Doppler are subdivided in specular, breaking, Bragg and 'cross' contributions
            # the sum of all contributions is taken later
            # we input two times the local wind, which is a bit of a legacy issue, but leave it in for now, it will give use some flexibility

            # call the monostatic wrapper
            bkscatt = wrappers.backscatter_Doppler_mono_polar
            ij_smono, ij_dmono, qij = bkscatt(
                S,
                wn["k"],
                wn["phi"],
                wnd_dir,
                obs_geo_c_angles_j,
                nwnd_local,
                k_p[i,j],
                k_r=k0,
                degrees=False,
                u10_local=nwnd_local,
                pol=txpol,
                S_q=S_q,
            )
            
            for key in nrcs_mono.keys():
                nrcs_mono[key][i, j] = ij_smono[key]
            for key in dop_mono.keys():
                dop_mono[key][i, j] = ij_dmono[key]
            q[i, j] = qij

            # test_nrcs = 10*np.log10(nrcs_mono["Bragg"][i,j]*(1 - qij) + nrcs_mono["wave_breaking"][i,j]*qij)
            # if qij > 0.1: #or test_nrcs > -10:
            #     print('hi')

            # for debugging
            # wsplt.plot_wave_breaking(S, wn['k'], wn['phi'], nwnd_local)
            # wsplt.plot_wavenumber_spectra(S, wn['k'], wn['phi'], u10=nwnd_local, k_p=k_p[i,j])
            # B, S = spec_tools.compute_spec(ws,wn,model,SHP,spec_type,mod_transfer, (i, j), fetch=fetch, k_l=k_l,short_wave_spec_type=short_wave_spec_type)
            # wsplt.plot_polar_spec(np.log10(S), wn['k'], wn['phi'], k_l=10*k_p, title='merged wave spectrum (wavenumber, trig)', vmin=-5, vmax=0, rad_lims=(0,10))
            # wsplt.plot_polar_efth(ws,lat=model['lat'][i, j],lon=model['lon'][i, j],figsize=(8,6), rad_lims=(0,0.9),style='nautical')
            # site=j + i * SHP[1]+1; wsplt.plot_polar_efth(ws,site=site,figsize=(8,6),style='nautical')
                

            # - bistatic leading (HA) - #
            # The bistatic scattering is computing by rotating the input spectrum into the ground-range direction
            # Note that the associated wind direction should also be rotated
            # Input into the wrapper requires the monostatic equivalent geometry and the projected/scaled radar wave number
            # Note also that inside the monostatic equivalent wrapper the multiplication with wave breaking fraction q is already done
            # rotate the spectrum
            # FIXME: why is this implemented differently than for S-1 (where q is applied, etc)
            
            wn["S"] = S
            Sb      = obs_tools.compute_rotation_polar(bistatic_angle_me_c, wn)
            bkscatt = wrappers.backscatter_Doppler_monoeq_polar
            ij_sbi, ij_dbi = bkscatt(
                Sb,
                wn["k"],
                wn["phi"],
                wnd_dir + bistatic_angle_me_c,
                obs_geo_me_angles_c,
                obs_geo_c_angles_j,
                nwnd_local,
                k_p[i,j],
                'V',
                degrees=False,
                k_r=kr_c,
                u10_local=nwnd_local,
                S_q=S_q,
            )

            for key in nrcs_me1.keys():
                nrcs_me1[key][i, j] = ij_sbi[key]
            for key in dop_me1.keys():
                dop_me1[key][i, j] = ij_dbi[key]

            # - bistatic trailing (HB) - #
            # Analog to the bistatic heading scatter and Doppler
            # rotate the spectrum
            Sb      = obs_tools.compute_rotation_polar(bistatic_angle_me_d, wn)
            bkscatt = wrappers.backscatter_Doppler_monoeq_polar
            ij_sbi, ij_dbi = bkscatt(
                Sb,
                wn["k"],
                wn["phi"],
                wnd_dir + bistatic_angle_me_d,
                obs_geo_me_angles_d,
                obs_geo_d_angles_j,
                nwnd_local,
                k_p[i,j],
                'V',
                degrees=False,
                k_r=kr_d,
                u10_local=nwnd_local,
                S_q=S_q,
            )
            

            for key in nrcs_me2.keys():
                nrcs_me2[key][i, j] = ij_sbi[key]
            for key in dop_me2.keys():
                dop_me2[key][i, j] = ij_dbi[key]

            # end for i
            
        # Polarimetry is handled by separating three contributions:
        # - regular (Bragg) scattering
        # - specular type scattering (specular and wave breaking)
        # - cross-pol
        # Here I have a fixed geometry, i.e. all point are at the same range
        # LIST_BI =['Bragg', 'specular', 'wave_breaking', 'Bragg_cross','specular_cross', 'wave_breaking_cross']
        
        # --- HA ---
        sigma_r     = nrcs_me1["Bragg"][:, j]
        sigma_s     = nrcs_me1["specular"][:, j] + nrcs_me1["wave_breaking"][:, j]
        # Cross-pol: wave breaking and Bragg (Kudryavtsev et al. 2019), q already applied
        sigma_cp    = nrcs_me1["wave_breaking_cross"][:, j] + nrcs_me1["Bragg_cross"][:, j]
        cov_bi1     = polrot.monoeq2bistatic(
            sigma_r,
            sigma_s,
            sigma_cp,
            inc_tx,
            obs_geo_concordia.swth_geo,
            txpol=txpol,
            rxpol=rxpol,
            method="fp",
            ascending=ascending,
        )
        # PLD: we compute a phasor with the amplitude set by the corresponding NRCS
        # and a small phase proportional to the Doppler velocity of the component
        # The factor 100 is arbitrary, but it should be fine
        
        # PLD (29/10/2025): Alternative way to compute the phase contributions
        # We compute the phases and pass them to monoeq2bistatic, which now take them as input
        # and applies them internally
        
        dphase_vv_r = dop_me1["Bragg_vv"][:, j] / 100
        dphase_hh_r = dop_me1["Bragg_hh"][:, j] / 100
        dphase_s    = (nrcs_me1["specular"][:, j] * dop_me1["specular"][:, j]  +  
                       nrcs_me1["wave_breaking"][:, j] * dop_me1["wave_breaking"][:, j]) / (nrcs_me1["specular"][:, j] + nrcs_me1["wave_breaking"][:, j]) / 100
        dphase_cp   = (nrcs_me1["wave_breaking_cross"][:, j] * dop_me1["wave_breaking_cross"][:, j] +
                       nrcs_me1["Bragg_cross"][:, j] * dop_me1["Bragg_cross"][:, j]) / sigma_cp / 100


        xcov_bi1 = polrot.monoeq2bistatic(
            sigma_r,
            sigma_s,
            sigma_cp,
            inc_tx,
            obs_geo_concordia.swth_geo,
            txpol=txpol,
            rxpol=rxpol,
            method="fp",
            dphase_hh_r=dphase_hh_r,
            dphase_vv_r=dphase_vv_r,
            dphase_s=dphase_s,
            dphase_cp=dphase_cp,
            ascending=ascending,
        )

        # NRCS and Doppler come from the (scattering) covariance matrices
        # Note that ground-projected Doppler velocity has to be 'unlogged'
        # The Doppler velocity is then converted to Doppler frequency [Hz]
        nrcsd["HA"][polbase[0]][:, j]   = cov_bi1[:, 0, 0]
        nrcsd["HA"][polbase[1]][:, j]   = cov_bi1[:, 1, 1]
        dopd["HA"][polbase[0]][:, j]    = np.angle(xcov_bi1[:, 0, 0]) * (-100) * kr_c / np.pi * np.sin(inc_me_c)
        dopd["HA"][polbase[1]][:, j]    = np.angle(xcov_bi1[:, 1, 1]) * (-100) * kr_c / np.pi * np.sin(inc_me_c)
        # The cross term xcov[0,1] ~ cov[0,1] * exp(1j*phi) can have a negative cov[0,1]
        # (always for HB, whose M/m rotation has the opposite sign). Its angle is then
        # pi + phi, and pi would be read as Doppler. Taking the phase relative to cov[0,1]
        # leaves only phi.
        xdop["HA"][:, j]                = np.angle(xcov_bi1[:, 0, 1] * np.conj(cov_bi1[:, 0, 1])) * (-100) * kr_c / np.pi * np.sin(inc_me_c)
        covd["HA"][:, j]                = cov_bi1[:, 0, 1]

        # --- HB ---
        # Polarimetry for HB is equivalent to the first (but with different geometry)
        sigma_r     = nrcs_me2["Bragg"][:, j]
        sigma_s     = nrcs_me2["specular"][:, j] + nrcs_me2["wave_breaking"][:, j]
        sigma_cp    = nrcs_me2["wave_breaking_cross"][:, j] + nrcs_me2["Bragg_cross"][:, j]

        cov_bi2 = polrot.monoeq2bistatic(
            sigma_r,
            sigma_s,
            sigma_cp,
            inc_tx,
            obs_geo_discordia.swth_geo,
            txpol=txpol,
            rxpol=rxpol,
            method="fp",
            ascending=ascending,
        )
        
        dphase_vv_r = dop_me2["Bragg_vv"][:, j] / 100
        dphase_hh_r = dop_me2["Bragg_hh"][:, j] / 100
        dphase_s    = (nrcs_me2["specular"][:, j] * dop_me2["specular"][:, j]  +  
                       nrcs_me2["wave_breaking"][:, j] * dop_me2["wave_breaking"][:, j]) / (nrcs_me2["specular"][:, j] + nrcs_me2["wave_breaking"][:, j]) / 100
        dphase_cp   = (nrcs_me2["wave_breaking_cross"][:, j] * dop_me2["wave_breaking_cross"][:, j] +
                       nrcs_me2["Bragg_cross"][:, j] * dop_me2["Bragg_cross"][:, j]) / sigma_cp / 100
        
        xcov_bi2 = polrot.monoeq2bistatic(
            sigma_r,
            sigma_s,
            sigma_cp,
            inc_tx,
            obs_geo_discordia.swth_geo,
            txpol=txpol,
            rxpol=rxpol,
            method="fp",
            dphase_hh_r=dphase_hh_r,
            dphase_vv_r=dphase_vv_r,
            dphase_s=dphase_s,
            dphase_cp=dphase_cp,
            ascending=ascending,
        )

        # NRCS and Doppler come from the (scattering) covariance matrices
        nrcsd["HB"][polbase[0]][:, j]   = cov_bi2[:, 0, 0]
        nrcsd["HB"][polbase[1]][:, j]   = cov_bi2[:, 1, 1]
        dopd["HB"][polbase[0]][:, j]    = np.angle(xcov_bi2[:, 0, 0]) * (-100) * kr_d/ np.pi * np.sin(inc_me_d)
        dopd["HB"][polbase[1]][:, j]    = np.angle(xcov_bi2[:, 1, 1]) * (-100) * kr_d/ np.pi * np.sin(inc_me_d)
        # Phase relative to cov[0,1], which is negative for HB (see HA above)
        xdop["HB"][:, j]                = np.angle(xcov_bi2[:, 0, 1] * np.conj(cov_bi2[:, 0, 1])) * (-100) * kr_d/ np.pi * np.sin(inc_me_d)
        covd["HB"][:, j]                = cov_bi2[:, 0, 1]

        # end for j

    # Sentinel-1 NRCS and Doppler
    # Cross-pol: wave breaking and Bragg, with the Doppler weighted by their NRCS
    nrcs_cp_s1  = nrcs_mono["wave_breaking_cross"] * q + nrcs_mono["Bragg_cross"] * (1 - q)
    dop_cp_s1   = -(nrcs_mono["wave_breaking_cross"] * q * dop_mono["wave_breaking_cross"] +
                    nrcs_mono["Bragg_cross"] * (1 - q) * dop_mono["Bragg_cross"]) / nrcs_cp_s1 \
                  * k0 / np.pi * np.sin(obs_geo_concordia._inc_m)
    # Co-pol: specular, Bragg (of the transmit polarization) and wave breaking,
    # with the Doppler weighted by their NRCS
    dop_br_s1   = dop_mono["Bragg_vv"] if txpol.upper() == "V" else dop_mono["Bragg_hh"]
    nrcs_co_s1  = (nrcs_mono["Bragg"] + nrcs_mono["specular"]) * (1 - q) + nrcs_mono["wave_breaking"] * q
    dop_co_s1   = -(nrcs_mono["specular"] * (1 - q) * dop_mono["specular"] +
                    nrcs_mono["Bragg"] * (1 - q) * dop_br_s1 +
                    nrcs_mono["wave_breaking"] * q * dop_mono["wave_breaking"]) / nrcs_co_s1 \
                  * k0 / np.pi * np.sin(obs_geo_concordia._inc_m)
    if txpol == "V" or txpol == "v":
        nrcsd["S1"]["H"]    = nrcs_cp_s1
        nrcsd["S1"]["V"]    = nrcs_co_s1
        dopd["S1"]["H"]     = dop_cp_s1
        dopd["S1"]["V"]     = dop_co_s1

    else:
        print('Warning! For now only use V transmission!')
        nrcsd["S1"]["V"]    = nrcs_cp_s1
        nrcsd["S1"]["H"]    = nrcs_co_s1
        dopd["S1"]["V"]     = dop_cp_s1
        dopd["S1"]["H"]     = dop_co_s1
    
    # Define the output dataset
    incidence = np.stack((
        obs_geo_trio.sentinel1.inc_m[0], 
        obs_geo_trio.concordia.inc_b[0],
        obs_geo_trio.discordia.inc_b[0]), axis=-1)
    
    # This is the squint angle of the actual receiver
    bist_ang = np.stack((
        np.zeros_like(obs_geo_trio.concordia.bist_ang[0]), 
        obs_geo_trio.concordia.bist_ang[0],
        obs_geo_trio.discordia.bist_ang[0]), axis=-1)
    
    # This is the squint angle of the monstatic equivalent
    u = np.sin(obs_geo_trio.concordia.inc_m) + np.cos(obs_geo_trio.concordia.bist_ang) * np.sin(obs_geo_trio.concordia.inc_b)
    me_ang_ha = np.arctan2(np.sin(obs_geo_trio.concordia.bist_ang) * np.sin(obs_geo_trio.concordia.inc_b), u)
    u = np.sin(obs_geo_trio.discordia.inc_m) + np.cos(obs_geo_trio.discordia.bist_ang) * np.sin(obs_geo_trio.discordia.inc_b)
    me_ang_hb = np.arctan2(np.sin(obs_geo_trio.discordia.bist_ang) * np.sin(obs_geo_trio.discordia.inc_b), u)
    me_ang = np.stack((
        np.zeros_like(me_ang_ha), 
        me_ang_ha,
        me_ang_hb), axis=-1).squeeze()
    
    # Pol decomposition
    polgeo_a = CompanionPolarizations(getattr(par,'mission_config_file'), -getattr(par,'dau')/7.4e3)
    polgeo_b = CompanionPolarizations(getattr(par,'mission_config_file'), getattr(par,'dau')/7.4e3)
    
    # Rotation angles
    # FIXME: I assume these functions use the S1 inc angles as reference but this should be checked
    phi_p_a     = polgeo_a.inc2PTProt(incidence[:,0], ascending=ascending)
    phi_p_b     = polgeo_b.inc2PTProt(incidence[:,0], ascending=ascending)
    f_r_a       = ((polgeo_a.inc2Elfouhailiynorm(incidence[:,0], txpol='m', ascending=ascending)**2) / 
                   (polgeo_a.inc2Elfouhailiynorm(incidence[:,0], txpol='M', ascending=ascending)**2) )
    f_r_b       = ((polgeo_b.inc2Elfouhailiynorm(incidence[:,0], txpol='m', ascending=ascending)**2) / 
                   (polgeo_b.inc2Elfouhailiynorm(incidence[:,0], txpol='M', ascending=ascending)**2) )
    
    # Convert nrcs components back to major-minor pol basis
    # Note: these quantities are not actually used, they are for only for consistency checks
    # The wave_breaking_cross and Bragg_cross terms contribute to nrcs_Mm
    nrcs_bragg_VM_a = np.cos(phi_p_a)**2 * nrcs_me1["Bragg"]
    nrcs_bragg_VM_b = np.cos(phi_p_b)**2 * nrcs_me2["Bragg"]
    nrcs_bragg_Vm_a = np.sin(phi_p_a)**2 * nrcs_me1["Bragg"] * f_r_a
    nrcs_bragg_Vm_b = np.sin(phi_p_b)**2 * nrcs_me2["Bragg"] * f_r_b
    nrcs_wb_VM_a    = np.cos(phi_p_a)**2 * nrcs_me1["wave_breaking"]
    nrcs_wb_VM_b    = np.cos(phi_p_b)**2 * nrcs_me2["wave_breaking"]
    nrcs_wb_Vm_a    = np.sin(phi_p_a)**2 * nrcs_me1["wave_breaking"]
    nrcs_wb_Vm_b    = np.sin(phi_p_b)**2 * nrcs_me2["wave_breaking"]
    nrcs_wbc_Vm_a   = np.cos(phi_p_a)**2 * nrcs_me1["wave_breaking_cross"]
    nrcs_wbc_Vm_b   = np.cos(phi_p_b)**2 * nrcs_me2["wave_breaking_cross"]
    nrcs_brc_Vm_a   = np.cos(phi_p_a)**2 * nrcs_me1["Bragg_cross"]
    nrcs_brc_Vm_b   = np.cos(phi_p_b)**2 * nrcs_me2["Bragg_cross"]

    # Note, we use pol incides 'm' and 'M' in the dataset, with the understanding that 
    # 'm' = 'H' and 'M' = 'V' for S-1
    l1b_out = xr.Dataset(  
        data_vars={
            'nrcs': (('az','grg','sat','pol'), np.zeros((SHP[0], SHP[1], 3, 2))),
            'nrcs_bragg': (('az','grg','sat','pol'), np.zeros((SHP[0], SHP[1], 3, 2))),
            'nrcs_bragg_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'nrcs_specular_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'nrcs_wb': (('az','grg','sat','pol'), np.zeros((SHP[0],SHP[1], 3, 2))),
            'nrcs_wb_cross': (('az','grg','sat','pol'), np.zeros((SHP[0],SHP[1], 3, 2))),
            'nrcs_wb_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'nrcs_wb_cross_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'nrcs_bragg_cross': (('az','grg','sat','pol'), np.zeros((SHP[0],SHP[1], 3, 2))),
            'nrcs_bragg_cross_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'dop': (('az','grg','sat','pol'), np.zeros((SHP[0],SHP[1], 3, 2))),
            'xdop': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'wave_dop': (('az','grg','sat','pol'), np.zeros((SHP[0],SHP[1], 3, 2))),
            'dop_vel_bragg_vv_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'dop_vel_bragg_hh_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'dop_vel_specular_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'dop_vel_wb_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'dop_vel_wb_cross_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'dop_vel_bragg_cross_me': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'cov_r': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'cov_i': (('az','grg','sat'), np.zeros((SHP[0],SHP[1], 3))),
            'q': (('az','grg'), np.zeros((SHP[0],SHP[1]))),
            'fetch': (('az','grg'), np.zeros((SHP[0],SHP[1]))),
            'k_p': (('az','grg'), np.zeros((SHP[0],SHP[1]))),
            'Hs': (('az','grg'), np.zeros((SHP[0],SHP[1]))),
        },
        coords={
            "az": model['az'], 
            "grg": model['grg'], 
            "sat": ['S1','HA','HB'],
            "pol": ['m','M'],
            "latitude":(("az","grg"),model['lat']), 
            "longitude":(("az","grg"),model['lon']),
            "inc": (("grg","sat"), incidence),
            "bist_ang": (("grg","sat"), bist_ang), # this is called phi_s in the output
            "phi_s_me": (("grg","sat"), -me_ang),
            "phi_r": (("az","grg"), model['phi_r']),
        },
    )
    
    # Bistatic NRCS    
    l1b_out['nrcs'].loc[{'sat':'S1','pol':'M'}]             = nrcsd["S1"]["V"]                  # VV
    l1b_out['nrcs'].loc[{'sat':'S1','pol':'m'}]             = nrcsd["S1"]["H"]                  # VH
    l1b_out['nrcs'].loc[{'sat':'HA','pol':'M'}]             = nrcsd["HA"][polbase[1]]           # VM
    l1b_out['nrcs'].loc[{'sat':'HA','pol':'m'}]             = nrcsd["HA"][polbase[0]]           # Vm
    l1b_out['nrcs'].loc[{'sat':'HB','pol':'M'}]             = nrcsd["HB"][polbase[1]]           # VM
    l1b_out['nrcs'].loc[{'sat':'HB','pol':'m'}]             = nrcsd["HB"][polbase[0]]           # Vm
    
    # COV
    l1b_out['cov_r'].loc[{'sat':'S1'}]                      = np.real(covd["S1"])
    l1b_out['cov_i'].loc[{'sat':'S1'}]                      = np.imag(covd["S1"])
    l1b_out['cov_r'].loc[{'sat':'HA'}]                      = np.real(covd["HA"])
    l1b_out['cov_i'].loc[{'sat':'HA'}]                      = np.imag(covd["HA"])
    l1b_out['cov_r'].loc[{'sat':'HB'}]                      = np.real(covd["HB"])
    l1b_out['cov_i'].loc[{'sat':'HB'}]                      = np.imag(covd["HB"])
    
    # Bistatic NRCS components
    # Note: bistatic companion quantities already have 'q' applied
    # Quantities not specifically set here default to zero
    l1b_out['nrcs_bragg'].loc[{'sat':'S1','pol':'M'}]       = nrcs_mono["Bragg"]*(1-q)           # VV
    l1b_out['nrcs_bragg'].loc[{'sat':'HA','pol':'M'}]       = nrcs_bragg_VM_a                    # VV term in VM
    l1b_out['nrcs_bragg'].loc[{'sat':'HB','pol':'M'}]       = nrcs_bragg_VM_b                    # VV term in VM
    l1b_out['nrcs_bragg'].loc[{'sat':'S1','pol':'m'}]       = nrcs_mono["Bragg_cross"]*(1-q)     # VH 
    l1b_out['nrcs_bragg'].loc[{'sat':'HA','pol':'m'}]       = nrcs_bragg_Vm_a                    # VV term in Vm
    l1b_out['nrcs_bragg'].loc[{'sat':'HB','pol':'m'}]       = nrcs_bragg_Vm_b                    # VV term in Vm
    l1b_out['nrcs_bragg_cross'].loc[{'sat':'S1','pol':'m'}] = nrcs_mono["Bragg_cross"]*(1-q)     # VH (duplicate)
    l1b_out['nrcs_bragg_cross'].loc[{'sat':'HA','pol':'m'}] = nrcs_brc_Vm_a                      # VH term in Vm
    l1b_out['nrcs_bragg_cross'].loc[{'sat':'HB','pol':'m'}] = nrcs_brc_Vm_b                      # VH term in Vm
    l1b_out['nrcs_wb'].loc[{'sat':'S1','pol':'M'}]          = nrcs_mono["wave_breaking"]*q       # VV
    l1b_out['nrcs_wb'].loc[{'sat':'HA','pol':'M'}]          = nrcs_wb_VM_a                       # VV term in VM
    l1b_out['nrcs_wb'].loc[{'sat':'HB','pol':'M'}]          = nrcs_wb_VM_b                       # VV term in VM
    l1b_out['nrcs_wb'].loc[{'sat':'S1','pol':'m'}]          = nrcs_mono["wave_breaking_cross"]*q # VH
    l1b_out['nrcs_wb'].loc[{'sat':'HA','pol':'m'}]          = nrcs_wb_Vm_a                       # VV term in Vm
    l1b_out['nrcs_wb'].loc[{'sat':'HB','pol':'m'}]          = nrcs_wb_Vm_b                       # VV term in Vm
    l1b_out['nrcs_wb_cross'].loc[{'sat':'S1','pol':'m'}]    = nrcs_mono["wave_breaking_cross"]*q # VH (duplicate)
    l1b_out['nrcs_wb_cross'].loc[{'sat':'HA','pol':'m'}]    = nrcs_wbc_Vm_a                      # VH term in Vm
    l1b_out['nrcs_wb_cross'].loc[{'sat':'HB','pol':'m'}]    = nrcs_wbc_Vm_b                      # VH term in Vm
    
    
    # NRCS monstatic equivalents & components (S1 term is redundant)
    l1b_out['nrcs_bragg_me'].loc[{'sat':'S1'}]              = nrcs_mono["Bragg"]*(1-q)           # VV
    l1b_out['nrcs_bragg_me'].loc[{'sat':'HA'}]              = nrcs_me1["Bragg"]                  # VV
    l1b_out['nrcs_bragg_me'].loc[{'sat':'HB'}]              = nrcs_me2["Bragg"]                  # VV
    l1b_out['nrcs_specular_me'].loc[{'sat':'S1'}]           = nrcs_mono["specular"]*(1-q)        # VV
    l1b_out['nrcs_specular_me'].loc[{'sat':'HA'}]           = nrcs_me1["specular"]               # VV
    l1b_out['nrcs_specular_me'].loc[{'sat':'HB'}]           = nrcs_me2["specular"]               # VV
    l1b_out['nrcs_wb_me'].loc[{'sat':'S1'}]                 = nrcs_mono["wave_breaking"]*q       # VV
    l1b_out['nrcs_wb_me'].loc[{'sat':'HA'}]                 = nrcs_me1["wave_breaking"]          # VV
    l1b_out['nrcs_wb_me'].loc[{'sat':'HB'}]                 = nrcs_me2["wave_breaking"]          # VV
    l1b_out['nrcs_wb_cross_me'].loc[{'sat':'S1'}]           = nrcs_mono["wave_breaking_cross"]*q # VH
    l1b_out['nrcs_wb_cross_me'].loc[{'sat':'HA'}]           = nrcs_me1["wave_breaking_cross"]    # VH
    l1b_out['nrcs_wb_cross_me'].loc[{'sat':'HB'}]           = nrcs_me2["wave_breaking_cross"]    # VH
    l1b_out['nrcs_bragg_cross_me'].loc[{'sat':'S1'}]        = nrcs_mono["Bragg_cross"]*(1-q)     # VH
    l1b_out['nrcs_bragg_cross_me'].loc[{'sat':'HA'}]        = nrcs_me1["Bragg_cross"]            # VH
    l1b_out['nrcs_bragg_cross_me'].loc[{'sat':'HB'}]        = nrcs_me2["Bragg_cross"]            # VH
    
    # Bistatic Doppler (GDC)   
    l1b_out['dop'].loc[{'sat':'S1','pol':'M'}]          = dopd["S1"]["V"]                        # VV
    l1b_out['dop'].loc[{'sat':'S1','pol':'m'}]          = dopd["S1"]["H"]                        # VH
    l1b_out['dop'].loc[{'sat':'HA','pol':'M'}]          = dopd["HA"][polbase[1]]                 # VM
    l1b_out['dop'].loc[{'sat':'HA','pol':'m'}]          = dopd["HA"][polbase[0]]                 # Vm
    l1b_out['dop'].loc[{'sat':'HB','pol':'M'}]          = dopd["HB"][polbase[1]]                 # VM
    l1b_out['dop'].loc[{'sat':'HB','pol':'m'}]          = dopd["HB"][polbase[0]]                 # Vm
    
    # Cross-pol GDC (xGDC)
    l1b_out['xdop'].loc[{'sat':'S1'}]                   = xdop["S1"]
    l1b_out['xdop'].loc[{'sat':'HA'}]                   = xdop["HA"]
    l1b_out['xdop'].loc[{'sat':'HB'}]                   = xdop["HB"]
    
    # Doppler monostatic equivalents/components
    # These are the velocities of each scattering term on its own (not NRCS weighted)
    l1b_out['dop_vel_bragg_vv_me'].loc[{'sat':'S1'}]    = dop_mono["Bragg_vv"]                   # VV
    l1b_out['dop_vel_bragg_vv_me'].loc[{'sat':'HA'}]    = dop_me1["Bragg_vv"]                    # VV
    l1b_out['dop_vel_bragg_vv_me'].loc[{'sat':'HB'}]    = dop_me2["Bragg_vv"]                    # VV
    l1b_out['dop_vel_bragg_hh_me'].loc[{'sat':'S1'}]    = dop_mono["Bragg_hh"]                   # HH
    l1b_out['dop_vel_bragg_hh_me'].loc[{'sat':'HA'}]    = dop_me1["Bragg_hh"]                    # HH
    l1b_out['dop_vel_bragg_hh_me'].loc[{'sat':'HB'}]    = dop_me2["Bragg_hh"]                    # HH
    l1b_out['dop_vel_specular_me'].loc[{'sat':'S1'}]    = dop_mono["specular"]                   # VV
    l1b_out['dop_vel_specular_me'].loc[{'sat':'HA'}]    = dop_me1["specular"]                    # VV
    l1b_out['dop_vel_specular_me'].loc[{'sat':'HB'}]    = dop_me2["specular"]                    # VV
    l1b_out['dop_vel_wb_me'].loc[{'sat':'S1'}]          = dop_mono["wave_breaking"]              # VV
    l1b_out['dop_vel_wb_me'].loc[{'sat':'HA'}]          = dop_me1["wave_breaking"]               # VV
    l1b_out['dop_vel_wb_me'].loc[{'sat':'HB'}]          = dop_me2["wave_breaking"]               # VV
    l1b_out['dop_vel_wb_cross_me'].loc[{'sat':'S1'}]    = dop_mono["wave_breaking_cross"]        # VH
    l1b_out['dop_vel_wb_cross_me'].loc[{'sat':'HA'}]    = dop_me1["wave_breaking_cross"]         # VH
    l1b_out['dop_vel_wb_cross_me'].loc[{'sat':'HB'}]    = dop_me2["wave_breaking_cross"]         # VH
    l1b_out['dop_vel_bragg_cross_me'].loc[{'sat':'S1'}] = dop_mono["Bragg_cross"]                # VH
    l1b_out['dop_vel_bragg_cross_me'].loc[{'sat':'HA'}] = dop_me1["Bragg_cross"]                 # VH
    l1b_out['dop_vel_bragg_cross_me'].loc[{'sat':'HB'}] = dop_me2["Bragg_cross"]                 # VH
    
    # Other variables
    l1b_out['q']                                        = (['az', 'grg'], q)
    l1b_out['fetch']                                    = (['az', 'grg'], fetch)
    l1b_out['Hs']                                       = (['az', 'grg'], Hs)
    l1b_out['k_p']                                      = (['az', 'grg'], k_p)

    # The Doppler velocity from the currents are added here
    # We assume it doesn't carry any polarimetric signature
    tsc_dop = np.zeros((SHP[0], SHP[1], 3))
    
    if add_current_Doppler:
        # Add TSC Doppler
        wl = 2 * np.pi / k0
        a = np.zeros(obs_geo_concordia._inc_m.shape + (3, 2))
        a[..., 0, 0] = - 2 / wl * np.sin(obs_geo_concordia._inc_m)
        a[..., 1, 0] = - 1 / wl * (np.sin(obs_geo_concordia._inc_m) + np.sin(obs_geo_concordia.inc_b) * np.cos(obs_geo_concordia.bist_ang))
        a[..., 1, 1] = 1 / wl * np.sin(obs_geo_concordia.inc_b) * np.sin(obs_geo_concordia.bist_ang)

        a[..., 2, 0] = - 1 / wl * (np.sin(obs_geo_discordia._inc_m) + np.sin(obs_geo_discordia.inc_b) * np.cos(obs_geo_discordia.bist_ang))
        a[..., 2, 1] = 1 / wl * np.sin(obs_geo_discordia.inc_b) * np.sin(obs_geo_discordia.bist_ang)
        tsc = np.stack([model['tsc_u'], model['tsc_v']], axis=-1)
        tsc_dop = np.einsum('...ij,...j->...i', a, tsc)

    l1b_out['wave_dop']    = l1b_out['dop']
    l1b_out['wave_xdop']   = l1b_out['xdop']
    l1b_out['tsc_dop']     = (['az', 'grg', 'sat'], tsc_dop)
    l1b_out['dop']         = l1b_out['wave_dop'] + l1b_out['tsc_dop']
    l1b_out['xdop']        = l1b_out['wave_xdop'] + l1b_out['tsc_dop']

    # Pixels masked in the input scene (land, boundaries, low wind) were skipped or
    # only filled by column-wise operations, so explicitly set them to NaN
    valid = xr.DataArray(np.isfinite(model["wnd_norm"]), dims=('az', 'grg'))
    l1b_out = l1b_out.where(valid)

    return l1b_out
```

</details>
