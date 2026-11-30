[API](API) / [stereoid.oceans.forward_models.backscatter_doppler_tools](stereoid.oceans.forward_models.backscatter_doppler_tools)

*function* · **Workflows:** Forward model

```python
def add_noise(l1b_in, par, dic_geom: dict)
```

Defined in [`stereoid/oceans/forward_models/backscatter_doppler_tools.py`, line 723](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/backscatter_doppler_tools.py#L723)

Add the configured instrument and acquisition errors to L1b data.

#### Parameters

- **l1b_in** (xarray.Dataset): Noise-free L1b backscatter and Doppler variables.
- **par** (drama.io.cfg.ConfigFile): Configuration defining resolution, acquisition mode, and error inputs.
- **dic_geom** (dict): Geometry and radar-performance objects, cached here for reuse.

#### Returns

- **xarray.Dataset**: L1b dataset with simulated noise and error variables.

In wave mode the errors of [`RadarModel`](stereoid.instrument.radar_model.RadarModel) are applied at the L1b posting. In the other modes the bursts are simulated with [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions) at a 200 m posting, stitched, and filtered back to the L1b grid with a Gaussian whose full width at half maximum is one L1b pixel; the standard deviations are scaled by the same filter. Both modes add the clock-synchronization error and return the same variables. Noise is then added to the M-m covariance (`add_cov_noise`) and the cross-pol Doppler (`add_xdop_noise`). `l1b_in` is modified in place.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise)

## Calls

- [`stereoid.instrument.radar_model.RadarModel`](stereoid.instrument.radar_model.RadarModel) — Implements the STEREOID/Harmomy multistatic radar model.
- [`stereoid.instrument.radar_model.RadarModel.add_cov_noise`](stereoid.instrument.radar_model.RadarModel.add_cov_noise) — Add estimation noise and calibration error to the M-m cross-covariance.
- [`stereoid.instrument.radar_model.RadarModel.add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) — Add instrument errors to input data.
- [`stereoid.instrument.radar_model.RadarModel.add_xdop_noise`](stereoid.instrument.radar_model.RadarModel.add_xdop_noise) — Add noise to the cross-pol Doppler.
- [`stereoid.instrument.radar_model.RadarModel.gain_err_fact`](stereoid.instrument.radar_model.RadarModel.gain_err_fact) — Two-way gain (calibration) error factor applied to the NRCS of one satellite.
- [`stereoid.instrument.tops_model.TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions) — A class to implement functionality related to extracting and mosaicing TOPS bursts.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.extract_subswath`](stereoid.instrument.tops_model.TOPSAcquisitions.extract_subswath) — Extract a specific subswath from the given dataset.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) — Apply the TOPS radar noise model to every burst of a subswath.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.mosaic`](stereoid.instrument.tops_model.TOPSAcquisitions.mosaic) — Mosaic multiple bursts along the azimuth direction.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.tops_synchronization_error`](stereoid.instrument.tops_model.TOPSAcquisitions.tops_synchronization_error) — Simulate the bistatic clock-synchronization Doppler error for one burst.
- [`stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v`](stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v) — Return the mean ground velocity of the burst footprint.
- [`stereoid.instrument.tops_model.tops_parameters`](stereoid.instrument.tops_model.tops_parameters) — Build TOPS burst geometry and timing parameters for a latitude track.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.resample_l1`](stereoid.oceans.forward_models.backscatter_doppler_tools.resample_l1) — Upsample an L1 field in azimuth and ground range.
- [`stereoid.oceans.tools.observation_tools.build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) — Build observation geometries for the two companions and Sentinel-1.
- [`stereoid.oceans.tools.observation_tools.build_performance_file`](stereoid.oceans.tools.observation_tools.build_performance_file) — Load radar-performance file references for the forward-model sensors.
- [`stereoid.utils.tools.fwhm_to_sigma`](stereoid.utils.tools.fwhm_to_sigma) — Standard deviation of a Gaussian with full width at half maximum `fwhm`.
- [`stereoid.utils.tools.nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) — Apply Gaussian smoothing without treating missing values as zeros.

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def add_noise(l1b_in, par, dic_geom: dict):
    """Add the configured instrument and acquisition errors to L1b data.

    Parameters
    ----------
    l1b_in : xarray.Dataset
        Noise-free L1b backscatter and Doppler variables.
    par : drama.io.cfg.ConfigFile
        Configuration defining resolution, acquisition mode, and error inputs.
    dic_geom : dict
        Geometry and radar-performance objects, cached here for reuse.

    Returns
    -------
    xarray.Dataset
        L1b dataset with simulated noise and error variables.

    In wave mode the errors of ``RadarModel`` are applied at the L1b posting.
    In the other modes the bursts are simulated with ``TOPSAcquisitions`` at a
    200 m posting, stitched, and filtered back to the L1b grid with a Gaussian
    whose full width at half maximum is one L1b pixel; the standard deviations
    are scaled by the same filter. Both modes add the clock-synchronization
    error and return the same variables. Noise is then added to the M-m
    covariance (``add_cov_noise``) and the cross-pol Doppler
    (``add_xdop_noise``). ``l1b_in`` is modified in place.
    """
    
    if "bist_ang" not in l1b_in.coords or "bist_ang" not in l1b_in:
        l1b_in['bist_ang'] = -l1b_in['phi_s']
        l1b_in = l1b_in.set_coords('bist_ang')
    
    nrcs    = l1b_in['nrcs']
    dop     = l1b_in['dop']
    dx      = getattr(par,'l1_resolution')
    f0      = getattr(par,'f0')
    
    if "obs_geo" in dic_geom.keys():
        obs_geo = dic_geom["obs_geo"]
    else:
        # REVIEW recall that build_geometry returns three ObsGeos, one for each
        # companion but for now we are only using one for the noise
        obs_geo, _, _ = obs_tools.build_geometry(par.parfile, par.incident_angle, dau=par.dau,
                                              ascending=getattr(par,'ascending',True))
        dic_geom["obs_geo"] = obs_geo

    if "fstr_dual" in dic_geom.keys():
        fstr_dual = dic_geom["fstr_dual"]
        fstr_ati = dic_geom["fstr_ati"]
        fstr_s1 = dic_geom["fstr_s1"]
    else:
        fstr_dual, fstr_ati, fstr_s1 = obs_tools.build_performance_file(par)
        dic_geom["fstr_dual"] = fstr_dual
        dic_geom["fstr_ati"] = fstr_ati
        dic_geom["fstr_s1"] = fstr_s1
    
    if getattr(par,'mode') == 'WM':
        # REVIEW I'm only passing one of the two ObsGeos. Should we
        # consider both geometries for the noise?
        radarm = RadarModel(
            obs_geo.concordia,
            fstr_s1,
            fstr_dual,
            fstr_ati,
            par=par,
            az_res=getattr(par,'az_res'),
            prod_res=dx,
            b_ati=getattr(par,'b_ati'),
        )
        
        
        nrcs_noisy, dop_noisy = radarm.add_errors(
            nrcs, dop, f0=f0, go_to_pow=True
        )
        # Number of looks of the std_nrcs from RadarModel.sigma_nrcs
        n_eff   = dx**2 / (radarm.az_res * radarm.grg_res)
        for sat in ('S1', 'HA', 'HB'):
            nrcs_noisy['nrcs'].loc[{'sat': sat}] /= radarm.gain_err_fact(sat)

        # Zero-Doppler time of each line, defined as in TOPSAcquisitions.get_burst
        # (az_offset = 0). Wave mode has no bursts, so the sensing time of a pixel is
        # its zero-Doppler time. The TOPS model is only used for the synchronization error.
        tops_parameters = TOPS.tops_parameters(l1b_in['latitude'].values, getattr(par, 'mission_config_file'))
        azimuth_time    = l1b_in['az'].values / tops_parameters.mean_ground_rectilinear_v()
        sensing_time    = np.broadcast_to(azimuth_time[:, np.newaxis], (l1b_in.sizes['az'], l1b_in.sizes['grg']))

        sync_input  = xr.Dataset({
                'sensing_time': (('az', 'grg'), sensing_time),
            },
            coords={
                'az': l1b_in['az'],
                'grg': l1b_in['grg'],
            },
        )
        tops_acqs   = TOPS.TOPSAcquisitions(tops_parameters, 0)
        sync_err    = tops_acqs.tops_synchronization_error(sync_input, par)

        # Same outputs as the TOPS branch: update l1b_in in place
        l1b_out     = l1b_in
        dims        = l1b_in['nrcs'].dims                                       # (az, grg, sat, pol)

        def to_l1b(da):
            """Align a noise-model output with the L1b sat/pol order and dims."""
            return da.sel(sat=l1b_in.sat, pol=l1b_in.pol).transpose(*dims).values

        ati_sync_err            = to_l1b(sync_err['ati_sync_err'])
        l1b_out['nrcs']         = (dims, to_l1b(nrcs_noisy['nrcs']))
        l1b_out['std_nrcs']     = (dims, to_l1b(nrcs_noisy['std_nrcs']))
        l1b_out['dop']          = (dims, to_l1b(dop_noisy['dop']) + ati_sync_err)
        l1b_out['std_dop']      = (dims, to_l1b(dop_noisy['std_dop']))
        l1b_out['ati_sync_err'] = (dims, ati_sync_err)
        l1b_out = l1b_out.assign(sensing_time=(("az", "grg"), sensing_time))
        l1b_out = l1b_out.assign_coords(azimuth_time=("az", azimuth_time))
    
    else:
    # -- Simulate the TOPS bursts and artifacts, then re-stitch the bursts back together

        # Resample the NRCS data. To see the variation and to actually have more than 
        # ~1 overlap samples between bursts we need to upsample the signal.
        # For now use a posting of 200m like in Andreas's notebook
        aasr_file = fstr_ati['aasr']
        aasr = AASRdata.from_file(aasr_file)
        posting = 200
        # posting = 1e3
        osr = int(np.round(dx/posting))

        if osr <= 1:
            # nrcs = tools.dic2xarray(dic_in,'nrcs',par)
            # dop = tools.dic2xarray(dic_in,'dop',par)

            nrcs_upsampled = nrcs
            dop_upsampled = dop

        else:
            # nrcs = tools.dic2xarray(dic_in,'nrcs',par)
            nrcs_upsampled, d_grg_new, d_az_new = resample_l1(nrcs,osr)

            # dop = tools.dic2xarray(dic_in,'dop',par)
            dop_upsampled, _, _ = resample_l1(dop,osr)

        l1_upsampled = xr.merge([nrcs_upsampled,dop_upsampled],compat='override')

        # Get the TOPS aquisition geometry
        latitude = l1b_in['latitude'].values
        parameters = TOPS.tops_parameters(latitude, getattr(par,'mission_config_file'))
        tops_acqs = TOPS.TOPSAcquisitions(
            parameters,
            0,
            fstr_s1=fstr_s1,
            fstr_dual=fstr_dual,
            fstr_ati=fstr_ati,
            aasr=aasr,
            obs_geo_normal=obs_geo,
            par=par,
        )

        # Loop over the subswaths, ex. IW1,IW2,IW3
        subswaths_noisy = []
        for i in range(1,4): 
            # Get the subswaths of the observed scene
            subswath = tops_acqs.extract_subswath(l1_upsampled, i, drop_invalid=False)

            # Find all the bursts in each subswath, add noise and system artefacts
            bursts = tops_acqs.get_noisy_bursts(subswath)
            
            # Recombine bursts back together
            subswaths_noisy.append(tops_acqs.mosaic(bursts, remove_overlap=True))
            # subswaths_noisy.append(xr.concat(bursts, dim="az"))
            subswaths_noisy[i-1] = subswaths_noisy[i-1].drop_duplicates('az')

        # Recombine subswaths together
        stitched = xr.concat(subswaths_noisy, dim="grg",join='outer',data_vars='all',coords='different',compat="equals")
        stitched = stitched.drop_duplicates('grg')
        stitched['sensing_time'] = stitched['sensing_time'].transpose()
        stitched['azimuth_time'] = stitched['azimuth_time'].transpose()

        # Add bistatic clock synchronization error
        stitched = tops_acqs.tops_synchronization_error(stitched,par)
        stitched['dop'] = stitched['dop'] + stitched['ati_sync_err']

        # CHECK THIS
        #std_sync = np.std(stitched['ati_sync_err'].to_numpy(),axis=2)
        #stitched['std_dop'] = np.sqrt(stitched['std_dop']**2 + std_sync**2)

        radarm  = tops_acqs.radarm
        # Number of looks of the burst std_nrcs (TopsModel.sigma_nrcs), at the burst posting
        n_burst = (dx / max(osr, 1))**2 / (radarm.az_res * radarm.grg_res)

        # Filter and downsample back to original resolution
        if osr <= 1:
            n_eff                    = n_burst
            l1b_out                  = l1b_in
            l1b_out['nrcs']          = stitched['nrcs']
            l1b_out['std_nrcs']      = stitched['std_nrcs']
            l1b_out['dop']           = stitched['dop']
            l1b_out['std_dop']       = stitched['std_dop']
            l1b_out['ati_sync_err']  = stitched['ati_sync_err']
            l1b_out['t_az']          = stitched['azimuth_time']

        else:
            l1b_out     = l1b_in
            dims        = l1b_in['nrcs'].dims                                   # (az, grg, sat, pol)

            # Gaussian filter width in fine-grid samples. A 2-D Gaussian of width sigma
            # reduces the std of white noise by 2*sqrt(pi)*sigma, so the fine-grid stds
            # are scaled by that factor to describe the noise left in the filtered data.
            sigma       = tools.fwhm_to_sigma(osr)
            std_fac     = 2 * np.sqrt(np.pi) * sigma
            n_eff       = n_burst * std_fac**2

            def smooth(da):
                """NaN-aware Gaussian filter over az and grg."""
                axes = (da.get_axis_num('az'), da.get_axis_num('grg'))
                return da.copy(data=tools.nan_gaussian_filter(da.values, sigma, axes=axes))

            def to_l1b(da):
                """Sample a fine-grid field at the L1b pixel centres, by coordinate."""
                da = da.interp(az=l1b_in.az, grg=l1b_in.grg, method="linear",
                               kwargs={"fill_value": "extrapolate"})
                return da.sel(sat=l1b_in.sat, pol=l1b_in.pol).transpose(*dims).values

            l1b_out['nrcs']         = (dims, to_l1b(smooth(stitched['nrcs'])))
            l1b_out['std_nrcs']     = (dims, to_l1b(stitched['std_nrcs']) / std_fac)
            l1b_out['dop']          = (dims, to_l1b(smooth(stitched['dop'])))
            l1b_out['std_dop']      = (dims, to_l1b(stitched['std_dop']) / std_fac)
            l1b_out['ati_sync_err'] = (dims, to_l1b(stitched['ati_sync_err']))

            # CHECK: make sure interpolation over discontinuous jumps doesn't mess up, maybe use 'nearest'
            sensing_time = stitched.sensing_time.interp_like(l1b_out, method="linear", kwargs={"fill_value": "extrapolate"})
            l1b_out = l1b_out.assign(sensing_time=(("az","grg"), sensing_time.data))

            # Azimuth time is independent of range, so only keep a 1D record
            azimuth_time = stitched['azimuth_time']
            if 'grg' in azimuth_time.dims:
                azimuth_time = azimuth_time.isel(grg=0)
            azimuth_time = azimuth_time.interp(az=l1b_in.az, method="linear",
                                               kwargs={"fill_value": "extrapolate"})
            l1b_out = l1b_out.assign_coords(azimuth_time=("az", azimuth_time.values))

    l1b_out.attrs['noise'] = 1

    # Noise and calibration error in the M-m cross-covariance and the cross-pol Doppler
    cov_noisy, cov_std = radarm.add_cov_noise(
        l1b_in['cov_r'].values + 1j*l1b_in['cov_i'].values,
        l1b_out['std_nrcs'].sel(pol='M').values,
        l1b_out['std_nrcs'].sel(pol='m').values,
        n_eff,
        l1b_in.sat.values,
    )
    xdop_noisy, xdop_std = radarm.add_xdop_noise(
        l1b_in['xdop'].values,
        l1b_out['std_dop'].sel(pol='M').values,
        l1b_out['std_dop'].sel(pol='m').values,
    )

    l1b_out['cov_r']    = (('az','grg','sat'), np.real(cov_noisy))
    l1b_out['cov_i']    = (('az','grg','sat'), np.imag(cov_noisy))
    l1b_out['xdop']     = (('az','grg','sat'), xdop_noisy)
    l1b_out['xdop_std'] = (('az','grg','sat'), xdop_std)
    l1b_out = l1b_out.assign({'std_cov': (('az','grg','sat'), cov_std)})
    l1b_out = l1b_out.rename({'azimuth_time':'t_az'})

    return l1b_out
```

</details>
