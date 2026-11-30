[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def pol_decomposition_dop(dop, nrcs, nrcs_s, nrcs_Mm, iwa, u10, inc, par)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 879](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L879)

Estimate the wave Doppler from the two companion receive polarizations.

#### Parameters

- **dop** (numpy.ndarray): Observed Doppler on `(az, grg, sat, pol)`.
- **nrcs** (numpy.ndarray): Observed NRCS on `(az, grg, sat, pol)`.
- **nrcs_s** (numpy.ndarray): Scalar (non-Bragg) NRCS component per companion, last axis `(HA, HB)`.
- **nrcs_Mm** (numpy.ndarray): Cross-polar NRCS component per companion.
- **iwa** (numpy.ndarray): Inverse wave age.
- **u10** (numpy.ndarray): Wind speed in metres per second.
- **inc** (numpy.ndarray): Incidence angle in radians.
- **par** (drama.io.cfg.ConfigFile): Settings providing `mission_config_file`, `dau`, `ascending`, `dop_lut_file` and the optional `dual_pol_filter_fwhm` (default 2).

#### Returns

- **numpy.ndarray**: Wave Doppler for each companion, last axis `(HA, HB)`.

The Doppler difference between the `m` and `M` channels is scaled by the scattering-component fractions from [`pol_decomposition_nrcs`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs) and by Doppler ratios `k_r` and `k_s` from the Doppler LUT. Fetch is derived from the inverse wave age, and LUT coordinates are clipped to its range. The LUT is sampled at the nearest grid point, and `k_s` also uses the wind speed when the LUT has a `wind_speed` dimension. The scalar and cross-polar NRCS components and the Doppler of both channels are first smoothed with a Gaussian of full width at half maximum `dual_pol_filter_fwhm` pixels.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) → [`pol_decomposition_dop`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop)

## Calls

- [`stereoid.oceans.inversion.retrieval_tools.iwa_to_fetch`](stereoid.oceans.inversion.retrieval_tools.iwa_to_fetch) — Invert Elfouhaily's Omega_c(X) relation to recover fetch from inverse wave age.
- [`stereoid.utils.tools.fwhm_to_sigma`](stereoid.utils.tools.fwhm_to_sigma) — Standard deviation of a Gaussian with full width at half maximum `fwhm`.
- [`stereoid.utils.tools.nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) — Apply Gaussian smoothing without treating missing values as zeros.

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) — Find per-pixel wind and inverse wave age by minimizing GMF residuals.

<details><summary>Show source</summary>

```python
def pol_decomposition_dop(dop, nrcs, nrcs_s, nrcs_Mm, iwa, u10, inc, par):
    """Estimate the wave Doppler from the two companion receive polarizations.

    Parameters
    ----------
    dop : numpy.ndarray
        Observed Doppler on ``(az, grg, sat, pol)``.
    nrcs : numpy.ndarray
        Observed NRCS on ``(az, grg, sat, pol)``.
    nrcs_s : numpy.ndarray
        Scalar (non-Bragg) NRCS component per companion, last axis
        ``(HA, HB)``.
    nrcs_Mm : numpy.ndarray
        Cross-polar NRCS component per companion.
    iwa : numpy.ndarray
        Inverse wave age.
    u10 : numpy.ndarray
        Wind speed in metres per second.
    inc : numpy.ndarray
        Incidence angle in radians.
    par : drama.io.cfg.ConfigFile
        Settings providing ``mission_config_file``, ``dau``, ``ascending``,
        ``dop_lut_file`` and the optional ``dual_pol_filter_fwhm`` (default 2).

    Returns
    -------
    numpy.ndarray
        Wave Doppler for each companion, last axis ``(HA, HB)``.

    The Doppler difference between the ``m`` and ``M`` channels is scaled by
    the scattering-component fractions from ``pol_decomposition_nrcs`` and by
    Doppler ratios ``k_r`` and ``k_s`` from the Doppler LUT. Fetch is derived
    from the inverse wave age, and LUT coordinates are clipped to its range.
    The LUT is sampled at the nearest grid point, and ``k_s`` also uses the wind
    speed when the LUT has a ``wind_speed`` dimension. The scalar and cross-polar
    NRCS components and the Doppler of both channels are first smoothed with a
    Gaussian of full width at half maximum ``dual_pol_filter_fwhm`` pixels.
    """
    # Estimate the wave-Doppler using both pol channels
    
    mission_cfg     = getattr(par,'mission_config_file')
    dau             = getattr(par,'dau')
    polgeo_a        = CompanionPolarizations(mission_cfg, -dau/7.4e3)
    polgeo_b        = CompanionPolarizations(mission_cfg, dau/7.4e3)
    
    # Rotation angles
    ascending       = getattr(par,'ascending')
    phi_p_a         = polgeo_a.inc2PTProt(inc, ascending=ascending)
    phi_p_b         = polgeo_b.inc2PTProt(inc, ascending=ascending)
    sigma           = tools.fwhm_to_sigma(getattr(par,'dual_pol_filter_fwhm',2))
        
    # Filter NRCS inputs for the wave-Doppler estimation
    nrcs_Vm_a       = nrcs[...,1,0]
    nrcs_Vm_b       = nrcs[...,2,0]
    nrcs_VM_a       = nrcs[...,1,1]
    nrcs_VM_b       = nrcs[...,2,1]
    nrcs_Mm_a       = tools.nan_gaussian_filter(nrcs_Mm[...,0], sigma=sigma)
    nrcs_Mm_b       = tools.nan_gaussian_filter(nrcs_Mm[...,1], sigma=sigma)
    nrcs_s_a        = tools.nan_gaussian_filter(nrcs_s[...,0],  sigma=sigma)
    nrcs_s_b        = tools.nan_gaussian_filter(nrcs_s[...,1],  sigma=sigma)
    
    # Doppler difference between receive polarizations
    d_dop_a         = tools.nan_gaussian_filter(dop[:,:,1,0], sigma=sigma) - tools.nan_gaussian_filter(dop[:,:,1,1], sigma=sigma)
    d_dop_b         = tools.nan_gaussian_filter(dop[:,:,2,0], sigma=sigma) - tools.nan_gaussian_filter(dop[:,:,2,1], sigma=sigma)
    
    # Backscatter ratios
    fs_Vm_a         = (np.sin(phi_p_a)**2 * nrcs_s_a + np.cos(phi_p_a)**2 * nrcs_Mm_a) / nrcs_Vm_a
    fs_Vm_b         = (np.sin(phi_p_b)**2 * nrcs_s_b + np.cos(phi_p_b)**2 * nrcs_Mm_b) / nrcs_Vm_b
    
    fs_VM_a         = np.cos(phi_p_a)**2 * nrcs_s_a / nrcs_VM_a
    fs_VM_b         = np.cos(phi_p_b)**2 * nrcs_s_b / nrcs_VM_b
    
    # Estimate fetch from IWA
    fetch           = iwa_to_fetch(u10, iwa)

    # Pointwise LUT lookup: inc/fetch are broadcast onto a shared 'point' dim so
    # xarray does not build an outer-product grid between the two coordinates
    inc_b, fetch_b, u10_b = np.broadcast_arrays(inc, fetch, u10)

    # Doppler ratios
    dop_lut         = xr.open_dataset(getattr(par,'dop_lut_file'))

    # interp() returns NaN for query points outside the LUT coordinate range;
    # clip to the LUT bounds so out-of-range/invalid fetch estimates don't propagate NaNs
    inc_clip        = np.clip(inc_b, dop_lut['incidence'].values.min(), dop_lut['incidence'].values.max())
    fetch_clip      = np.clip(np.nan_to_num(fetch_b, nan=0.0, posinf=dop_lut['fetch'].values.max(), neginf=0.0), dop_lut['fetch'].values.min(), dop_lut['fetch'].values.max())
    inc_pt          = xr.DataArray(inc_clip.ravel(), dims='point')
    fetch_pt        = xr.DataArray(fetch_clip.ravel(), dims='point')
    k_r             = dop_lut['k_r_median'].interp(incidence=inc_pt, fetch=fetch_pt, method='nearest')
    k_r_a           = k_r.sel(sat='HA').values.reshape(inc_b.shape)
    k_r_b           = k_r.sel(sat='HB').values.reshape(inc_b.shape)

    # Newer LUTs also tabulate k_s against wind speed
    ks_coords       = dict(incidence=inc_pt, fetch=fetch_pt)
    if 'wind_speed' in dop_lut['k_s_median'].dims:
        u10_clip    = np.clip(u10_b, dop_lut['wind_speed'].values.min(), dop_lut['wind_speed'].values.max())
        ks_coords['wind_speed'] = xr.DataArray(u10_clip.ravel(), dims='point')
    k_s             = dop_lut['k_s_median'].interp(**ks_coords, method='nearest')
    k_s_a           = k_s.sel(sat='HA').values.reshape(inc_b.shape)
    k_s_b           = k_s.sel(sat='HB').values.reshape(inc_b.shape)
    
    # Wave-Dop estimation       
    wave_dop_a      = (1 + fs_VM_a*(k_s_a-1))/((fs_Vm_a-fs_VM_a)*k_s_a + k_r_a - 1 - k_r_a*fs_Vm_a + fs_VM_a) * d_dop_a
    wave_dop_b      = (1 + fs_VM_b*(k_s_b-1))/((fs_Vm_b-fs_VM_b)*k_s_b + k_r_b - 1 - k_r_b*fs_Vm_b + fs_VM_b) * d_dop_b
    wave_dop        = np.stack([wave_dop_a, wave_dop_b], axis=-1)

    return wave_dop
```

</details>
