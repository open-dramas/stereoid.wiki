[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def retrieve_wind(l1, lut, norm0, dir0, par)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 15](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L15)

Retrieve wind vectors and wave Doppler from L1 observations and a GMF.

#### Parameters

- **l1** (xarray.Dataset): L1b observations and resampled L1c MACS/cutoff fields.
- **lut** (xarray.Dataset): Prepared Cartesian GMF lookup table.
- **norm0** (numpy.ndarray or None): Initial wind-speed prior in metres per second.
- **dir0** (numpy.ndarray or None): Initial wind-direction prior in radians.
- **par** (drama.io.cfg.ConfigFile): Retrieval settings including polarization, pyramid factors, weights, uncertainties, and validity thresholds.

#### Returns

- **dict**: Retrieved `wnd_u`, `wnd_v`, and `wave_dop` arrays, together with residuals and retrieval cost fields from the final pyramid level.

The function estimates wind speed and wave_Doppler based on L1 Harmony SAR observables. The retrieval can be run in a single-pol or dual-pol mode. Wind components are aligned with the SAR reference frame. Additionally, it filters invalid observations, performs the configured coarse-to-fine retrieval, updates the wind prior between levels, and masks solutions with excessive residual costs.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind)

## Calls

- [`stereoid.oceans.inversion.retrieval_tools.filter_nrcs`](stereoid.oceans.inversion.retrieval_tools.filter_nrcs) — Low-pass filter and decimate L1 observables and wind priors.
- [`stereoid.oceans.inversion.retrieval_tools.mask_invalid_retrieval`](stereoid.oceans.inversion.retrieval_tools.mask_invalid_retrieval) — Set retrievals with excessive observation or prior costs to NaN.
- [`stereoid.oceans.inversion.retrieval_tools.retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) — Find per-pixel wind and inverse wave age by minimizing GMF residuals.
- [`stereoid.utils.tools.nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) — Apply Gaussian smoothing without treating missing values as zeros.
- [`stereoid.utils.tools.sort_dataset`](stereoid.utils.tools.sort_dataset) — Put the satellite and polarization dimensions in canonical order.

## Called by

- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def retrieve_wind(
    l1,
    lut, 
    norm0,
    dir0,
    par
):
    """Retrieve wind vectors and wave Doppler from L1 observations and a GMF.

    Parameters
    ----------
    l1 : xarray.Dataset
        L1b observations and resampled L1c MACS/cutoff fields.
    lut : xarray.Dataset
        Prepared Cartesian GMF lookup table.
    norm0 : numpy.ndarray or None
        Initial wind-speed prior in metres per second.
    dir0 : numpy.ndarray or None
        Initial wind-direction prior in radians.
    par : drama.io.cfg.ConfigFile
        Retrieval settings including polarization, pyramid factors, weights,
        uncertainties, and validity thresholds.

    Returns
    -------
    dict
        Retrieved ``wnd_u``, ``wnd_v``, and ``wave_dop`` arrays, together with
        residuals and retrieval cost fields from the final pyramid level.

    The function estimates wind speed and wave_Doppler based on L1 Harmony SAR observables. 
    The retrieval can be run in a single-pol or dual-pol mode. 
    Wind components are aligned with the SAR reference frame.
    Additionally, it filters invalid observations, performs the configured
    coarse-to-fine retrieval, updates the wind prior between levels, and masks
    solutions with excessive residual costs.
    """
    # Read parameters
    rfac        = np.atleast_1d(np.asarray(getattr(par,'pyramid_factor')).astype(int))
    pol         = getattr(par,'pol')
    
    # Move to cfg file
    # output_filt_len     = 3
    output_filt_len     = None
    
    # Make sure everything is sorted correctly
    l1          = tools.sort_dataset(l1)
    order       = ['az','grg','sat','pol']
    l1          = l1.transpose(*order)
    inc         = np.degrees(l1['inc'].sel(sat='S1').values)
    lat         = l1['lat'].mean().values
    az          = l1['az'].values
    grg         = l1['grg'].values
    
    # Filter regions where the forward model has failed
    # Forward model is invalid below 4 m/s wind
    if norm0 is not None:
        mask    = xr.DataArray(np.asarray(norm0) < 4, dims=('az', 'grg'))
        l1      = l1.where(~mask)
    
    # Wave breaking fraction cannot physically be >= 1, very unlikely to be > 0.2
    if 'q' in l1:
        mask    = l1['q'] >= 1
        l1      = l1.where(~mask)
    
    # Filter NRCS by pol ratio
    pol_ratio   = l1['nrcs'].sel(pol='m')/l1['nrcs'].sel(pol='M')
    mask        = (pol_ratio > 0.1).any(dim=('sat')) # -10 dB
    l1          = l1.where(~mask)

    # Extracted after masking so failed/filtered pixels are NaN here too, not just in nrcs
    macs        = l1['macs'].values
    cut_off     = l1['cut_off'].values
    dop         = l1['dop'].values
    nrcs        = l1['nrcs']
    
    if pol == 'dual':
        cov     = l1['cov_r']  # signed real part; imag component is just speckle
    else:
        cov     = None
    
    # Dummy values which should not be used
    if dir0 is None or norm0 is None:
        dir0    = np.zeros_like(l1['nrcs'].isel(sat=0,pol=0).values)
        norm0   = np.zeros_like(l1['nrcs'].isel(sat=0,pol=0).values)
    
    nrcs        = nrcs.values    
    wnd_dir0    = dir0.copy()
    wnd_norm0   = norm0.copy()
    tscv        = None
    wnd_u       = np.zeros_like(dir0)
    wnd_v       = np.zeros_like(dir0)
    wave_dop    = np.zeros_like(dir0)
    j1a         = np.zeros_like(dir0)
    j1b         = np.zeros_like(dir0)
    j1d0        = np.zeros_like(dir0)
    l2_out      = dict()

    # pyramidal processing, the index goes through the pyramidal levels
    for ind in range(len(rfac)):

        # filtering applied for the pyramid levels
        print(f'Process level {ind} of pyramid with {rfac[ind]} filtering')
        
        if rfac[ind] != 1:
            _res = filter_nrcs(nrcs, wnd_dir0, wnd_norm0, macs, cut_off, inc, rfac[ind], cov, dop)
            lr_nrcs, lr_wnd_dir0, lr_wnd_norm0, lr_macs, _, lr_cut_off, lr_cov, lr_dop = _res
            lr_inc  = inc[::rfac[ind]]
            lr_az   = az[::rfac[ind]]
            lr_grg  = grg[::rfac[ind]]
        
        else:
            lr_nrcs             = nrcs.copy()
            lr_wnd_dir0         = wnd_dir0.copy()
            lr_wnd_norm0        = wnd_norm0.copy()
            lr_macs             = macs.copy()
            lr_cut_off          = cut_off.copy()
            lr_inc              = inc.copy()
            if cov is not None:
                lr_cov          = cov.copy()
            else:
                lr_cov          = None
            if dop is not None:
                lr_dop          = dop.copy()
            else:
                lr_dop          = None
        
        l2_out = retrieval_3(
            lut,
            lr_nrcs, 
            lr_macs, 
            lr_cut_off,
            lr_cov,
            lr_dop,
            lr_inc, 
            lr_wnd_dir0,
            lr_wnd_norm0,
            tscv, 
            ind,
            pol,
            lat,
            par
        )
        
        wnd_u       = l2_out['wnd_u']
        wnd_v       = l2_out['wnd_v']
        wave_dop    = l2_out['wave_dop']
        j1a         = l2_out['j1a']
        j1b         = l2_out['j1b']
        j1d0        = l2_out['j1d0']

        # temporary storage for pyramidal retrieval
        if rfac[ind] != 1:
            lr_ds = xr.Dataset(
                data_vars = {
                    'wnd_u': (('az','grg'), wnd_u),
                    'wnd_v': (('az','grg'), wnd_v),
                },
                coords = {
                    'az': lr_az,
                    'grg': lr_grg,
                }
            )
            
            ds_tmp = lr_ds.interp(az=az, grg=grg)
            wnd_u_tmp = ds_tmp['wnd_u'].values
            wnd_v_tmp = ds_tmp['wnd_v'].values
            
        else:
            wnd_u_tmp   = wnd_u
            wnd_v_tmp   = wnd_v

        # update first-guess wind speed and direction
        wnd_dir0     = np.arctan2(wnd_v_tmp, wnd_u_tmp)
        wnd_norm0    = np.sqrt(wnd_u_tmp**2 + wnd_v_tmp**2)

    # mask invalid retrievals
    wnd_u, wnd_v, wave_dop = mask_invalid_retrieval(wnd_u, wnd_v, wave_dop, j1a, j1b, j1d0, getattr(par,'threshold_cost'))

    # apply filter to estimated Dopplers
    if output_filt_len is not None:
        wave_dop    = tools.nan_gaussian_filter(wave_dop, sigma=output_filt_len, axes=(0,1))
        wnd_u       = tools.nan_gaussian_filter(wnd_u, sigma=output_filt_len, axes=(0,1))    
        wnd_v       = tools.nan_gaussian_filter(wnd_v, sigma=output_filt_len, axes=(0,1))

    l2_out['wnd_u'] = wnd_u
    l2_out['wnd_v'] = wnd_v
    l2_out['wave_dop'] = wave_dop

    # output wind vector, wave-Doppler, and cost functions
    return l2_out
```

</details>
