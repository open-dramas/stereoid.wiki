[API](API) / [stereoid.oceans.scene_preparation.scene_tools](stereoid.oceans.scene_preparation.scene_tools)

*function* · **Workflows:** Forward model · Inversion

```python
def read_scene(par)
```

Defined in [`stereoid/oceans/scene_preparation/scene_tools.py`, line 28](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/scene_tools.py#L28)

Read, align, and derive fields for the configured input scene.

#### Parameters

- **par** (drama.io.cfg.ConfigFile): Forward-model configuration describing the input reader, scene, crop, rotation, resolution, and output settings.

#### Returns

- **tuple[dict, dict]**: The prepared model fields and a dictionary of their scene means.

The function computes norms of wind and current fields, computes gradients and anomalies, and optionally writes the input scene to the run directory. The returned wind is the stress-equivalent wind U10s: when the configuration sets `wind_is_u10s = False` the scene wind is taken as U10 and converted with U10s = U10 - TSC.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene)

## Calls

- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_California`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_California) — Read wind, surface-current, and ancillary fields from a California MAT file.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_DALES_KNMI`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_DALES_KNMI) — Read a KNMI DALES large-eddy-simulation wind scene.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) — Read the inputs from the Ifremer scene on the west coast of France, clean them and return a dictionary variables in the form that the workbench expects.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_med`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_med) — Read the inputs from Mediteranean CROCO model and return a dictionary variables in the form that the workbench expects.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_swath`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_swath) — Reads the inputs from a given input scene and swath parameters and returns a dictionary variables in the form that the workbench expects. Follows the conventions in 'read_scenario_med'
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_xarray`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_xarray) — Read the inputs from generic model and return a dictionary variables in the form that the workbench expects.
- [`stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) — Sparse scene with one cell per Sentinel-1 wave mode imagette.
- [`stereoid.oceans.scene_preparation.scene_tools.cut_scene`](stereoid.oceans.scene_preparation.scene_tools.cut_scene) — Crop model fields to the configured azimuth and range extent.
- [`stereoid.oceans.scene_preparation.scene_tools.project_deep_currents`](stereoid.oceans.scene_preparation.scene_tools.project_deep_currents) — Estimate interior currents by smoothing the surface-current fields.

## Called by

- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.
- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.
- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def read_scene(par):
    """Read, align, and derive fields for the configured input scene.

    Parameters
    ----------
    par : drama.io.cfg.ConfigFile
        Forward-model configuration describing the input reader, scene,
        crop, rotation, resolution, and output settings.

    Returns
    -------
    tuple[dict, dict]
        The prepared model fields and a dictionary of their scene means.

    The function computes norms of wind and current fields, computes gradients and
    anomalies, and optionally writes the input scene to the run directory.
    The returned wind is the stress-equivalent wind U10s: when the
    configuration sets ``wind_is_u10s = False`` the scene wind is taken as U10
    and converted with U10s = U10 - TSC.
    """

    size_az         = getattr(par,'sizeaz')
    size_r          = getattr(par,'sizer')
    rot_angle       = getattr(par,'rot_angle')
    scene_file      = getattr(par,'scene_file')
    l1_resolution   = getattr(par,'l1_resolution')

    model_readers = {
        "California" : read_scenarios.read_scenario_California,
        "DALES": read_scenarios.read_scenario_DALES_KNMI,
        "Ifremer": read_scenarios.read_scenario_ifremer,
        "xarray": read_scenarios.read_scenario_xarray,
        "Med": read_scenarios.read_scenario_med,
        "swath": read_scenarios.read_scenario_swath,
        "wv_mode_ifremer": read_scenarios_wvmode.read_scenario_wv_mode_ifremer,
    }
    
    read_function = model_readers[getattr(par,'model_reader')]
    # Sparse scenes hold unrelated points (one S1 WV imagette per cell), so nothing may
    # be derived from neighbouring cells
    sparse = getattr(par,'model_reader') == 'wv_mode_ifremer'

    if getattr(par,'model_reader') == 'swath':
        model, dx = read_function(scene_file, par)

    elif sparse:
        model, dx = read_function(par)

    else:
        model_all, dx = read_function(scene_file, smp_out=l1_resolution, rot_angle=rot_angle)
        # crop
        model = cut_scene(model_all, l1_resolution, size_az, size_r)
        model['az'] = np.arange(size_az[0],size_az[1],l1_resolution)
        model['grg'] = np.arange(size_r[0],size_r[1],l1_resolution)
    
    for key in list(model.keys()):
        _shp = len(np.shape(model[key]))
        
        if _shp == 3:
            model[f"{key}_u"] = model[key][:, :, 0]
            model[f"{key}_v"] = model[key][:, :, 1]
            del model[key]

    # The workbench works with the stress-equivalent wind, U10s = U10 - TSC
    wind_type = 'U10s'
    if not getattr(par, 'wind_is_u10s', True):
        model["wnd_u"] = model["wnd_u"] - model["tsc_u"]
        model["wnd_v"] = model["wnd_v"] - model["tsc_v"]
        wind_type = 'U10'

    model["wnd_norm"]   = np.sqrt(model["wnd_u"] ** 2 + model["wnd_v"] ** 2)
    model["wnd_dir"]    = np.arctan2(model["wnd_v"], model["wnd_u"])
    
    # Filter land areas. Not for the sparse WV scene: its WW3 run has no currents
    # and the imagettes are over the open ocean.
    if not sparse:
        tsc         = np.sqrt(model['tsc_u']**2 + model['tsc_v']**2)
        tsc_mask    = tsc < 1e-6
        model["wnd_u"][tsc_mask]    = np.nan
        model["wnd_v"][tsc_mask]    = np.nan
        model["wnd_norm"][tsc_mask] = np.nan
        model["wnd_dir"][tsc_mask]  = np.nan
        model["tsc_u"][tsc_mask]    = np.nan
        model["tsc_v"][tsc_mask]    = np.nan

    # Mask values with wind speed less than 2
    wnd_mask                    = model["wnd_norm"] < 2
    model["wnd_u"][wnd_mask]    = np.nan
    model["wnd_v"][wnd_mask]    = np.nan
    model["wnd_norm"][wnd_mask] = np.nan
    model["wnd_dir"][wnd_mask]  = np.nan
    if not sparse:  # sparse: NaN currents would spread to unrelated cells through the gradients
        model["tsc_u"][wnd_mask]    = np.nan
        model["tsc_v"][wnd_mask]    = np.nan

    # Project current to estimate roughly interior currents:
    model["ic_u"], model["ic_v"] = project_deep_currents(model["tsc_u"], model["tsc_v"])
    model["dx"] = dx
    model["dy"] = dx
    # mean values
    mean_model = {}
    for key in model.keys():
        mean_model[key] = np.mean(model[key])

    # compute divergence of currents
    # TODO: recompute accurate divergence and gradient
    # Here dx = dy
    
    # For testing wave breaking
    # Dont forget to turn this back off!!!!
    # model["tsc_u"] = 0.0 * model["tsc_u"]
    # model["tsc_v"] = 0.0 * model["tsc_v"]
    
    model["dudy"], model["dudx"] = np.gradient(model["tsc_u"], dx, dx)
    model["dvdy"], model["dvdx"] = np.gradient(model["tsc_v"], dx, dx)

    model["dicudy"], model["dicudx"] = np.gradient(model["ic_u"], dx, dx)
    model["dicvdy"], model["dicvdx"] = np.gradient(model["ic_v"], dx, dx)
    model["longitude"] = model["lon"]
    model["latitude"] = model["lat"]

    # compute SST  and wind norm anomalies
    for key in ("sst", "wnd_norm"):
        if key in model.keys():
            model[key][wnd_mask]    = np.nan
            # variations should not be too big and scene size also not too large
            model[f"{key}_anomaly"] = model[key] - mean_model[key]

    # Store rotation of the scene as an azimuth angle of the 
    # S-1 grg vector in right-handed convention
    if getattr(par,'model_reader') == 'swath' or sparse:
        phi_r = -model['rot_angle']
    else:
        phi_r = -rot_angle * np.pi/180 * np.ones_like(model['wnd_u'])
        
    phi_r = (phi_r+np.pi) % (2*np.pi) - np.pi
    model['phi_r'] = phi_r
    
    if getattr(par,'save_input_scene'):
        model_out = xr.Dataset(
            data_vars = {
                'wnd_u': (('az','grg'), model['wnd_u']),
                'wnd_v': (('az','grg'), model['wnd_v']),
                'tsc_u': (('az','grg'), model['tsc_u']),
                'tsc_v': (('az','grg'), model['tsc_v']),
            },
            coords = {
                "az": model['az'], 
                "grg": model['grg'], 
                "latitude": (("az","grg"), model['lat']), 
                "longitude": (("az","grg"), model['lon']),
                "phi_r": (("az","grg"), model['phi_r']),
            },
            attrs= {
                'scenario': getattr(par,'scenario'),
                'wind_type': wind_type,
            }
        )
        
        if getattr(par,'model_reader') == 'swath':
            model_out.attrs['track'] = int(getattr(par,'orbit_num'))
            model_out.attrs['ascending'] = int(getattr(par,'ascending'))

        elif sparse:
            model_out.attrs['ascending'] = int(getattr(par,'ascending'))
            model_out.attrs['spec_file'] = getattr(par,'spec_file')
            model_out['station'] = (('az','grg'), model['ws_station'],
                                    {'long_name': 'station index in spec_file, -1 if empty'})

        else:
            model_out.attrs['rot_angle'] = getattr(par,'rot_angle')
        
        if 'sst' in model.keys():
            model_out['sst'] = (('az','grg'), model['sst'])
        
        # Set the output path
        run_dir = getattr(par,'run_dir')
        os.makedirs(run_dir, exist_ok=True)
        scene_dir = os.path.join(run_dir,'input_scene')
        os.makedirs(scene_dir, exist_ok=True)
        model_out.to_netcdf(os.path.join(scene_dir,'input_scene.nc'))
        
        # Plot scene (for debugging)
        # from stereoid.oceans.visualization import geo_plot
        # geo_plot.plot_scene(model_out,'u10s',vmax=10)
        

    return model, mean_model
```

</details>
