[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def retrieval_3(lut, nrcs_in, macs, cut_off, cov, dop_in, inc, dir0, norm0, tscv, pyramid_ind, pol, lat, par)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 206](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L206)

Find per-pixel wind and inverse wave age by minimizing GMF residuals.

#### Parameters

- **lut** (xarray.Dataset): Prepared Cartesian GMF, with a polarization selection applied for single-polarization retrieval.
- **nrcs_in, macs, cut_off, cov, dop_in** (numpy.ndarray): L1 NRCS, complex MACS, cutoff, optional covariance, and Doppler data.
- **inc** (numpy.ndarray): Incidence angle by range sample, in degrees.
- **dir0, norm0** (numpy.ndarray): Wind-direction (radians) and wind-speed prior arrays.
- **tscv** (numpy.ndarray or None): Optional current-velocity prior; currently passed as `None` here.
- **pyramid_ind** (int): Current pyramid level, used to select weights and uncertainties.
- **pol** ({'M', 'm', 'dual'}): Polarization retrieval mode.
- **lat** (numpy.ndarray or float): Mean scene latitude, used by the retrieval model.
- **par** (drama.io.cfg.ConfigFile): Retrieval thresholds, uncertainties, weights, and related settings.

#### Returns

- **dict**: Wind components, wave Doppler, retrieval costs, prior errors, and observable residual arrays; dual-pol mode includes decomposition data.

The function searches the LUT wind grid for minimum weighted NRCS, Doppler, MACS, cutoff, and prior costs at each valid pixel.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.oceans.forward_models.lut_tools.lut_xr2np`](stereoid.oceans.forward_models.lut_tools.lut_xr2np) — Convert a prepared xarray GMF into cached NumPy lookup arrays.
- [`stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop) — Estimate the wave Doppler from the two companion receive polarizations.
- [`stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs) — Decompose companion NRCS into Bragg, scalar and cross-polar components.
- [`stereoid.utils.tools.progress`](stereoid.utils.tools.progress) — Return an iterable over a range, with a progress bar if requested.

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) — Retrieve wind vectors and wave Doppler from L1 observations and a GMF.

<details><summary>Show source</summary>

```python
def retrieval_3(
    lut,
    nrcs_in,
    macs,
    cut_off,
    cov,
    dop_in,
    inc,
    dir0,
    norm0,
    tscv,
    pyramid_ind,
    pol,
    lat,
    par,
):
    """Find per-pixel wind and inverse wave age by minimizing GMF residuals.

    Parameters
    ----------
    lut : xarray.Dataset
        Prepared Cartesian GMF, with a polarization selection applied for
        single-polarization retrieval.
    nrcs_in, macs, cut_off, cov, dop_in : numpy.ndarray
        L1 NRCS, complex MACS, cutoff, optional covariance, and Doppler data.
    inc : numpy.ndarray
        Incidence angle by range sample, in degrees.
    dir0, norm0 : numpy.ndarray
        Wind-direction (radians) and wind-speed prior arrays.
    tscv : numpy.ndarray or None
        Optional current-velocity prior; currently passed as ``None`` here.
    pyramid_ind : int
        Current pyramid level, used to select weights and uncertainties.
    pol : {'M', 'm', 'dual'}
        Polarization retrieval mode.
    lat : numpy.ndarray or float
        Mean scene latitude, used by the retrieval model.
    par : drama.io.cfg.ConfigFile
        Retrieval thresholds, uncertainties, weights, and related settings.

    Returns
    -------
    dict
        Wind components, wave Doppler, retrieval costs, prior errors, and
        observable residual arrays; dual-pol mode includes decomposition data.

    The function searches the LUT wind grid for minimum weighted NRCS, Doppler,
    MACS, cutoff, and prior costs at each valid pixel.
    """

    # Parameters
    ind             = min(pyramid_ind, 1)
    sigma_nrcs_db   = getattr(par, "sigma_nrcs_db")
    sigma_dop       = np.atleast_1d(np.asarray(getattr(par, "sigma_dop")))[ind]
    sigma_macs      = np.atleast_1d(np.asarray(getattr(par, "sigma_imacs")))[ind]
    sigma_norm0     = np.atleast_1d(np.asarray(getattr(par, "sigma_norm0")))[ind]
    weight_macs     = getattr(par, "weight_imacs")[ind]
    weight_nrcs     = getattr(par, "weight_nrcs")[ind]
    weight_dop      = getattr(par, "weight_dop")
    sigma_nrcs_scl  = 10 ** (sigma_nrcs_db / 10) - 1
    
    # Initialize outputs
    shp_in          = nrcs_in.shape
    n_pix           = shp_in[0] * shp_in[1]
    n_sat           = shp_in[2]
    wnd_u           = np.full(n_pix, np.nan, dtype=np.float32)
    wnd_v           = np.full(n_pix, np.nan, dtype=np.float32)
    wave_dop        = np.full((n_pix, n_sat), np.nan, dtype=np.float32)
    iwa             = np.full(n_pix, np.nan, dtype=np.float32)
    j1amat          = np.full(n_pix, np.nan, dtype=np.float32)
    j1bmat          = np.full(n_pix, np.nan, dtype=np.float32)
    j1cmat          = np.full(n_pix, np.nan, dtype=np.float32)
    j1d0mat         = np.full(n_pix, np.nan, dtype=np.float32)
    u0_err_mat      = np.full(n_pix, np.nan, dtype=np.float32)
    v0_err_mat      = np.full(n_pix, np.nan, dtype=np.float32)
    nrcs_err_mat    = np.full((n_pix, n_sat), np.nan, dtype=np.float32)
    dop_err_mat     = np.full((n_pix, n_sat), np.nan, dtype=np.float32)
    macs_err_mat    = np.full((n_pix, n_sat), np.nan, dtype=np.float32)
    coff_err_mat    = np.full((n_pix, n_sat), np.nan, dtype=np.float32)

    if pol == "M":
        pol_ind     = 1
        nrcs        = nrcs_in[:, :, :, pol_ind]
        dop         = dop_in[:, :, :, pol_ind]
        macs        = macs[:, :, :, pol_ind]
        cut_off     = cut_off[:, :, :, pol_ind]
        lut         = lut.sel(pol=pol)
        nrcs_f      = nrcs.reshape(n_pix, n_sat)

    elif pol == "m":
        pol_ind     = 0
        nrcs        = nrcs_in[:, :, :, pol_ind]
        dop         = dop_in[:, :, :, pol_ind]
        macs        = macs[:, :, :, pol_ind]
        cut_off     = cut_off[:, :, :, pol_ind]
        lut         = lut.sel(pol=pol)
        nrcs_f      = nrcs.reshape(n_pix, n_sat)
    
    elif pol == "dual":
        # Pol decomposition of L1 observables
        print('Applying pol decomposition')
        
        nrcs_MM_r, nrcs_s, nrcs_Mm = pol_decomposition_nrcs(nrcs_in, cov, np.radians(inc), par, f_a=1.0, f_b=1.0)
        
        # Remove areas where the estimate fails (cannot be negative)
        nrcs_MM_r           = np.where(nrcs_MM_r > 0, nrcs_MM_r, np.nan)

        # Replace NRCS with estimated Bragg component
        nrcs                = nrcs_MM_r
        nrcs_f              = nrcs.reshape(n_pix, 2)     
        nrcs_err_mat        = np.full((n_pix, 2), np.nan, dtype=np.float32)  
        # S1 (sat index 0) is not part of nrcs_f for dual-pol; gate validity on it separately below
        s1_valid            = ~np.isnan(nrcs_in[:, :, 0, 1]).reshape(n_pix)
        pol_ind             = 1
        dop                 = dop_in[:, :, :, pol_ind]
        macs                = macs[:,:,:,pol_ind]
        cut_off             = cut_off[:,:,:,pol_ind]
        
        # Estimate the equivalent Bragg contribution in the GMF
        nrcs_lut            = lut['nrcs']
        cov_lut             = lut['cov']
        inc_lut             = nrcs_lut['incidence'].values * np.pi/180
        nrcs_lut_t          = nrcs_lut.transpose(*['w_v','w_u','iwa','incidence','sat','pol'])
        cov_lut_t           = cov_lut.transpose(*['w_v','w_u','iwa','incidence','sat'])
        
        nrcs_MM_r_lut, _, _ = pol_decomposition_nrcs(nrcs_lut_t, cov_lut_t, inc_lut, par, f_a=1.0, f_b=1.0)
        
        # Remove areas where the estimate fails
        nrcs_MM_r_lut       = np.where(nrcs_MM_r_lut > 0, nrcs_MM_r_lut, np.nan)
        
        nrcs_lut = xr.Dataset(
            data_vars={
                'nrcs': (('w_v','w_u','iwa','incidence','sat'), nrcs_MM_r_lut)
            },
            coords={
                'w_v': nrcs_lut['w_v'].values,
                'w_u': nrcs_lut['w_u'].values,
                'iwa': nrcs_lut['iwa'].values,
                'incidence': nrcs_lut['incidence'].values,
                'sat': ['HA','HB']
            }
        )
        
        order       = ['w_v','w_u','incidence','iwa','sat']
        nrcs_lut    = nrcs_lut.transpose(*order)
        
        # Replace NRCS LUT with estimated NRCS Bragg component
        lut         = lut.sel(pol='M').squeeze()
        lut['nrcs'] = nrcs_lut['nrcs']
        
    else:
        raise ValueError(
            "Invalid polarization chosen!"
        )

    if pol != "dual":
        s1_valid = None
        
    # Convert LUTs to numpy and cache by incidence angle to improve speed
    lut_np          = lut_tools.lut_xr2np(lut, par, fill_value=1e3)

    # Flatten inputs
    dop_f           = dop.reshape(n_pix, n_sat)
    macs_f          = macs.reshape(n_pix, n_sat)
    cutoff_f        = cut_off.reshape(n_pix, n_sat)
    dir0_f          = dir0.reshape(n_pix)
    norm0_f         = norm0.reshape(n_pix)
    inc_f           = np.tile(inc, shp_in[0])

    # Precompute
    cos_dir0        = np.cos(dir0_f)
    sin_dir0        = np.sin(dir0_f)
    u0_all          = norm0_f * cos_dir0
    v0_all          = norm0_f * sin_dir0
    valid           = ~np.any(np.isnan(nrcs_f), axis=-1)
    if s1_valid is not None:
        valid       = valid & s1_valid
    valid_idx       = np.where(valid)[0]

    # Incidence angle lookup indices
    inc_lut         = lut_np["incidence"]
    inc_idx         = np.abs(inc_lut[:, None] - inc_f[None, :]).argmin(axis=0)

    # Vectorized observables/variances (avoids recomputation per pixel in the loop below)
    den_f           = np.real(macs_f)
    macs_tv_f       = np.divide(np.imag(macs_f), den_f, out=np.zeros_like(den_f), where=np.abs(den_f) > 1e-12)
    var_nrcs_f      = np.maximum((sigma_nrcs_scl * nrcs_f) ** 2, 1e-12)
    inv_var_nrcs_f  = weight_nrcs**2 / var_nrcs_f
    var_dop         = sigma_dop ** 2
    inv_var_dop     = weight_dop**2 / var_dop
    var_imacs       = sigma_macs**2

    # Full incidence-slice cutoff LUT, cached per incidence index (indep. of coff_ind/iwa)
    cutoff_lut_by_inc = lut_np["cut_off"]

    # Wind grids
    wnd_u_grid      = lut_np["wnd_u_grid"]
    wnd_v_grid      = lut_np["wnd_v_grid"]
    
    # IWA grid
    iwa_grid        = lut_np["iwa"]

    # Loop over all pixels
    for i in tools.progress(0, len(valid_idx), step=1, progress_bar=True):
        pix     = valid_idx[i]

        # Prior
        u0      = u0_all[pix]
        v0      = v0_all[pix]
        u0_err  = wnd_u_grid - u0
        v0_err  = wnd_v_grid - v0
        j1d0    = (u0_err**2 + v0_err**2) / sigma_norm0**2


        # Observables
        nrcs_tv         = nrcs_f[pix]
        dop_tv          = dop_f[pix]
        macs_tv         = macs_tv_f[pix]
        cutoff_tv       = cutoff_f[pix]

        # NRCS variance
        inv_var_nrcs    = inv_var_nrcs_f[pix]

        # cutoff LUT for this pixel's incidence bin, fixed across both "it" iterations below
        cutoff_lut      = cutoff_lut_by_inc[:, :, :, inc_idx[pix], :]

        # Two-step retrieval: create an initial wind and iwa estimate, then iterate again  
        # use the MACS
        coff_ind = 0
        for it in range(2):
            
            # LUT slices
            cache       = lut_np["cache"][(coff_ind, inc_idx[pix])]
            nrcs_lut    = cache["nrcs"]
            dop_lut     = cache["dop"]
            macs_lut    = cache["macs"]

            # NRCS cost
            nrcs_err    = nrcs_lut - nrcs_tv
            j1a         = np.sum(nrcs_err * nrcs_err * inv_var_nrcs, axis=-1)
            
            # MACS cost
            macs_err    = macs_lut - macs_tv
            j1b         = np.sum(macs_err * macs_err * weight_macs**2 / var_imacs, axis=-1)
            
            # Doppler cost
            dop_err     = dop_lut - dop_tv
            j1c         = np.sum(dop_err * dop_err * inv_var_dop, axis=-1)

            # Disable MACS first iteration
            if it == 0:
                j1b[:] = 0.0

            # Total cost
            j1 = j1a + j1b + j1c + j1d0
            v_ind, u_ind = np.unravel_index(np.argmin(j1), j1.shape)

            # Update IWA estimate
            coff_err    = (cutoff_lut[v_ind, u_ind] - cutoff_tv)
            j2          = np.sum(coff_err * coff_err, axis=-1)

            if it == 0:
                coff_ind = np.argmin(j2)
                if np.mean(cutoff_tv) == 0:
                    coff_ind = 0

        # Estimate the wave-Doppler
        wave_dop[pix] = dop_lut[v_ind,u_ind]
        wave_dop[pix][wave_dop[pix] > 100] = np.nan # keeps wave dop from exploding if solution clips into NaN/1e3 region

        # Save outputs and residuals
        wnd_u[pix]          = lut_np["w_u"][u_ind]
        wnd_v[pix]          = lut_np["w_v"][v_ind]
        j1amat[pix]         = j1a[v_ind, u_ind]
        j1bmat[pix]         = j1b[v_ind, u_ind]
        j1cmat[pix]         = j1c[v_ind, u_ind]
        j1d0mat[pix]        = j1d0[v_ind, u_ind]
        u0_err_mat[pix]     = np.squeeze(u0_err)[u_ind] 
        v0_err_mat[pix]     = np.squeeze(v0_err)[v_ind] 
        nrcs_err_mat[pix]   = nrcs_err[v_ind, u_ind]
        dop_err_mat[pix]    = dop_err[v_ind, u_ind]
        macs_err_mat[pix]   = macs_err[v_ind, u_ind]
        coff_err_mat[pix]   = coff_err[coff_ind]
        iwa[pix]            = iwa_grid[coff_ind]
    
    # Reshape final outputs
    wnd_u           = wnd_u.reshape(shp_in[:2])
    wnd_v           = wnd_v.reshape(shp_in[:2])
    wave_dop        = wave_dop.reshape(shp_in[:3])
    j1amat          = j1amat.reshape(shp_in[:2])
    j1bmat          = j1bmat.reshape(shp_in[:2])
    j1cmat          = j1cmat.reshape(shp_in[:2])
    j1d0mat         = j1d0mat.reshape(shp_in[:2])
    u0_err_mat      = u0_err_mat.reshape(shp_in[:2])
    v0_err_mat      = v0_err_mat.reshape(shp_in[:2])
    dop_err_mat     = dop_err_mat.reshape(shp_in[:3])
    macs_err_mat    = macs_err_mat.reshape(shp_in[:3])
    coff_err_mat    = coff_err_mat.reshape(shp_in[:3])
    iwa             = iwa.reshape(shp_in[:2])
    
    if getattr(par,'pol') == 'dual':
        nrcs_err_mat    = nrcs_err_mat.reshape(shp_in[:2]+(2,))
        nrcs_err_mat    = np.stack([np.zeros(shp_in[0:2]), nrcs_err_mat[:,:,0], nrcs_err_mat[:,:,1]], axis=-1)
        u10             = np.sqrt(wnd_u**2+wnd_v**2)
        wave_dop_dp     = pol_decomposition_dop(dop_in, nrcs_in, nrcs_s, nrcs_Mm, iwa, u10, np.radians(inc), par)
        
    else:
        nrcs_err_mat    = nrcs_err_mat.reshape(shp_in[:3])

    l2_out = {
        "wnd_u": wnd_u,
        "wnd_v": wnd_v,
        "wave_dop": wave_dop,
        "j1a": j1amat,
        "j1b": j1bmat,
        "j1c": j1cmat,
        "j1d0": j1d0mat,
        "u0_err": u0_err_mat,
        "v0_err": v0_err_mat,
        "nrcs_err": nrcs_err_mat,
        "dop_err": dop_err_mat,
        "macs_err": macs_err_mat,
        "coff_err": coff_err_mat,
    }
    
    if getattr(par,'pol') == 'dual':       
        l2_out |= {
            "nrcs_MM_r": np.stack([np.zeros(shp_in[0:2]), nrcs_MM_r[:,:,0], nrcs_MM_r[:,:,1]], axis=-1), 
            "nrcs_s": np.stack([np.zeros(shp_in[0:2]), nrcs_s[:,:,0], nrcs_s[:,:,1]], axis=-1), 
            "nrcs_Mm": np.stack([np.zeros(shp_in[0:2]), nrcs_Mm[:,:,0], nrcs_Mm[:,:,1]], axis=-1),
            "wave_dop_dp": np.stack([np.zeros(shp_in[0:2]), wave_dop_dp[:,:,0], wave_dop_dp[:,:,1]], axis=-1),
        }

    return l2_out
```

</details>
