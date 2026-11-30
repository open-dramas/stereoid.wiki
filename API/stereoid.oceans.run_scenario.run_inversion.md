[API](API) / [stereoid.oceans.run_scenario](stereoid.oceans.run_scenario)

*function* · **Workflows:** Inversion

```python
def run_inversion(inv_config_path, overrides=None)
```

Defined in [`stereoid/oceans/run_scenario.py`, line 466](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/run_scenario.py#L466)

Run the L2 wind and current retrieval.

#### Parameters

- **inv_config_path** (str or os.PathLike): Path to the inversion configuration file.
- **overrides** (dict, optional): Configuration attributes to replace in both inversion and linked forward-model settings, used for batch workflows.

#### Returns

- **None**: L2 NetCDF data and a PDF report are written to the configured run directory.

The function reads L1 products and a GMF LUT, obtains a wind prior from the coupled input scene, retrieves wind and surface currents, and saves L2 outputs and a report.

## Calls

- [`stereoid.oceans.forward_models.lut_tools.prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) — Interpolate a polar wind GMF onto a Cartesian wind-vector grid.
- [`stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients`](stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients) — Estimate vorticity and divergence of the surface current.
- [`stereoid.oceans.inversion.retrieval_tools.retrieve_tsc`](stereoid.oceans.inversion.retrieval_tools.retrieve_tsc) — Estimate surface currents from Doppler residuals.
- [`stereoid.oceans.inversion.retrieval_tools.retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) — Retrieve wind vectors and wave Doppler from L1 observations and a GMF.
- [`stereoid.oceans.io.read_tools.read_L1_xr`](stereoid.oceans.io.read_tools.read_L1_xr) — Load L1b observations and resample L1c fields onto their grid.
- [`stereoid.oceans.io.read_tools.read_lut`](stereoid.oceans.io.read_tools.read_lut) — Load the geophysical model function lookup table.
- [`stereoid.oceans.io.write_tools.save_L2`](stereoid.oceans.io.write_tools.save_L2) — Write retrieved wind/current fields and optional residuals as L2 NetCDF.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.
- [`stereoid.oceans.run_scenario.read_inv_config`](stereoid.oceans.run_scenario.read_inv_config) — Load inversion settings and derive their run and mission parameters.
- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.
- [`stereoid.oceans.tools.observation_tools.build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) — Build observation geometries for the two companions and Sentinel-1.

## Called by

- [`stereoid.cli.run_harmony_inv`](stereoid.cli.run_harmony_inv) — Parse the inversion command line and run the Harmony workbench.

<details><summary>Show source</summary>

```python
def run_inversion(inv_config_path, overrides=None):
    """Run the L2 wind and current retrieval.

    Parameters
    ----------
    inv_config_path : str or os.PathLike
        Path to the inversion configuration file.
    overrides : dict, optional
        Configuration attributes to replace in both inversion and linked
        forward-model settings, used for batch workflows.

    Returns
    -------
    None
        L2 NetCDF data and a PDF report are written to the configured run
        directory.

    The function reads L1 products and a GMF LUT, obtains a wind prior from the
    coupled input scene, retrieves wind and surface currents, and
    saves L2 outputs and a report.
    """
    
    # -- Read params
    par, par_fwd    = read_inv_config(inv_config_path, overrides)
    run_dir         = getattr(par,'run_dir')

    # -- Read L1 data
    print('Read L1 data')
    l1 = read_tools.read_L1_xr(par)
    
    # Read some attributes from the L1 data
    longitude        = l1['lon'].values
    latitude         = l1['lat'].values
    az               = l1['az'].values
    grg              = l1['grg'].values
    incidence        = l1['inc'].loc[:,'S1'].values
    
    # -- Read LUTs
    print('Interpolate lookup tables')
    lut = read_tools.read_lut(par)
    lut = lut_tools.prepare_lut(lut,par)
    
    # -- Read prior(s)
    # This is used as an initial guess for the wind direction and speed. 
    # Operationally this would come from a numerical weather model
    # Also used for performance assessment in postprocessing
    if os.path.isfile(os.path.join(run_dir,'input_scene','input_scene.nc')):
        print('Reading input scene from', os.path.join(run_dir,'input_scene','input_scene.nc'))
        input_scene = xr.open_dataset(os.path.join(run_dir,'input_scene','input_scene.nc'))
        
    else:
        model, _    = scene_tools.read_scene(par_fwd)
        input_scene = xr.Dataset(
            data_vars = {
                'wnd_u': (('az','grg'), model['wnd_u']),
                'wnd_v': (('az','grg'), model['wnd_v']),
            },
            coords = {
                "az": model['az'], 
                "grg": model['grg'], 
                "latitude": (("az","grg"), model['lat']), 
                "longitude": (("az","grg"), model['lon']),
                "phi_r": (("az","grg"), model['phi_r']),
            },
        )
    
    if input_scene.sizes != l1[['az','grg']].sizes:
        print('Warning: input scene and L1 data are different sizes! Interpolating...')    
        input_scene = input_scene.interp(az=l1['az'],grg=l1['grg'])
        
    if 'phi_r' not in l1:
        l1['phi_r']  = input_scene['phi_r']
        
    dir0    = np.arctan2(input_scene['wnd_v'].values, input_scene['wnd_u'].values)
    norm0   = np.sqrt(input_scene['wnd_v'].values**2 + input_scene['wnd_u'].values**2)

    # -- Compute Geometry
    print('Compute geometry')
    obs_geo = obs_tools.build_geometry(getattr(par,'mission_config_file'), incidence, dau=getattr(par,'dau'), ascending=getattr(par,'ascending',True))

    # -- Retrieve wind
    print('Retrieve wind')
    l2_out      = retrieval_tools.retrieve_wind(l1, lut, norm0, dir0, par)
    wnd_u       = l2_out['wnd_u']
    wnd_v       = l2_out['wnd_v']
    wave_dop    = l2_out['wave_dop']
    
    if getattr(par,'pol') == 'dual':
        wave_dop = l2_out['wave_dop_dp']

    # -- Retrieve current
    print('Retrieve currents')
    tsc_u, tsc_v = retrieval_tools.retrieve_tsc(l1, wave_dop, obs_geo, par)

    # Current gradients
    vort, div = retrieval_tools.estimate_tsc_gradients(np.stack((tsc_u,tsc_v),axis=-1), latitude, par)

    # -- Save output
    # Note some ouput fields are already set by retrieve_wind()
    print('Saving outputs')
    l2_out['wnd_u']     = wnd_u
    l2_out['wnd_v']     = wnd_v
    l2_out['tsc_u']     = tsc_u
    l2_out['tsc_v']     = tsc_v
    l2_out['vort']      = vort
    l2_out['div']       = div
    l2_out['longitude'] = longitude
    l2_out['latitude']  = latitude
    l2_out['az']        = az
    l2_out['grg']       = grg
    l2_out['scenario']  = getattr(par_fwd,'scenario')
    l2_out['spec_run']  = getattr(par_fwd,'spec_run')
    l2_out['phi_r']     = l1['phi_r'].values
    l2_out['wind_type'] = 'U10s'

    write_tools.save_L2(l2_out, par)
    postprocessing.write_report_inv(par,par_fwd)
```

</details>
