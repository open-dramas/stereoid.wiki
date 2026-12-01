[API](API) / [stereoid.oceans.run_scenario](stereoid.oceans.run_scenario)

*function* · **Workflows:** Forward model

```python
def run_stereoid_fwd(fwd_config_path, overrides=None)
```

Defined in [`stereoid/oceans/run_scenario.py`, line 25](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/run_scenario.py#L25)

Run the configured forward model and write the requested L1 products.

#### Parameters

- **fwd_config_path** (str or os.PathLike): Path to the forward-model configuration file.
- **overrides** (dict, optional): Configuration attributes to replace after loading the file, commonly used by batch-processing workflows.

#### Returns

- **None**: Results are written to the configured run directory.

The routine prepares geometry, scene and wave spectra, computes requested backscatter/Doppler and SAR-spectrum products, and optionally adds noise and writes a processing report. An existing noise-free intermediate file is reused, and the L1c step is skipped when every requested L1c product already exists in the run directory.

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.set_swath`](stereoid.instrument.radar_model.ObsGeo.set_swath) — Sets the observation geometry for a set of ground range points with respect to the swath's near-range incident angle.
- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.
- [`stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_polar`](stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_polar) — Create a logarithmic polar wavenumber grid from wavelength limits.
- [`stereoid.oceans.io.write_tools.save_config`](stereoid.oceans.io.write_tools.save_config) — Save a forward-model configuration alongside its run outputs.
- [`stereoid.oceans.io.write_tools.save_l1b`](stereoid.oceans.io.write_tools.save_l1b) — Write selected L1b variables to the configured run directory.
- [`stereoid.oceans.io.write_tools.save_l1c`](stereoid.oceans.io.write_tools.save_l1c) — Write selected L1c SAR-spectrum products to the run directory.
- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.run_scenario.read_fwd_config`](stereoid.oceans.run_scenario.read_fwd_config) — Load and complete a forward-model configuration.
- [`stereoid.oceans.scene_preparation.scene_tools.construct_swan_filepath`](stereoid.oceans.scene_preparation.scene_tools.construct_swan_filepath) — Constructs the path to the SWAN netCDF file.
- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.
- [`stereoid.oceans.scene_preparation.scene_tools.read_swan_spectra`](stereoid.oceans.scene_preparation.scene_tools.read_swan_spectra) — Read a SWAN spectrum and select the model area used by the scene.
- [`stereoid.oceans.tools.observation_tools.build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) — Build observation geometries for the two companions and Sentinel-1.
- [`stereoid.oceans.tools.observation_tools.build_performance_file`](stereoid.oceans.tools.observation_tools.build_performance_file) — Load radar-performance file references for the forward-model sensors.

## Called by

- [`stereoid.cli.run_harmony_fwd`](stereoid.cli.run_harmony_fwd) — Parse the forward-model command line and run the Harmony workbench.

<details><summary>Show source</summary>

```python
def run_stereoid_fwd(fwd_config_path, overrides=None):
    """Run the configured forward model and write the requested L1 products.

    Parameters
    ----------
    fwd_config_path : str or os.PathLike
        Path to the forward-model configuration file.
    overrides : dict, optional
        Configuration attributes to replace after loading the file, commonly
        used by batch-processing workflows.

    Returns
    -------
    None
        Results are written to the configured run directory.

    The routine prepares geometry, scene and wave spectra, computes requested
    backscatter/Doppler and SAR-spectrum products, and optionally adds noise
    and writes a processing report. An existing noise-free intermediate file is
    reused, and the L1c step is skipped when every requested L1c product
    already exists in the run directory.
    """
    
    # -- Read parameter config file
    par         = read_fwd_config(fwd_config_path)
    
    # -- Check for parameter overrides (for modifying params in batch scripts)
    if overrides is not None:
        for key, value in overrides.items():
            setattr(par, key, value)
            print(f'Overriding config option {key}: {value}')
            
            if key == 'run_name':
                run_dir = os.path.join(getattr(par,'main_path'),'RESULTS',value)
                setattr(par,'run_dir',run_dir)
    
    # Save some params that are used a lot
    run_dir     = getattr(par,'run_dir')
    dau         = getattr(par,'dau')
    inc_near    = np.deg2rad(getattr(par,'inc_near'))
    lambda_min  = getattr(par,'lambda_min')
    lambda_max  = getattr(par,'lambda_max')
    n_k         = getattr(par,'n_k')
    f0          = getattr(par,'f0')
    k0          = 2 * np.pi * f0 / co.c

    if not os.path.exists(run_dir):
        os.makedirs(run_dir)

    # -- Observation geometry
    print("Build observation and geometry")
    obs_geo = obs_tools.build_geometry(getattr(par,'mission_config_file'), inc_near, dau=dau, ascending=getattr(par,'ascending',True))

    # -- Radar performance model
    fstr_dual, fstr_ati, fstr_s1 = obs_tools.build_performance_file(par)   
    
    # -- Read model data and wave spectra
    print("Read in model data.")
    model, _ = scene_tools.read_scene(par)
    model_shape = model["wnd_norm"].shape
    
    if getattr(par,'spec_model') == 'SWAN':
        sizeaz      = getattr(par,'sizeaz')
        sizer       = getattr(par,'sizer')
        rot_angle   = getattr(par,'rot_angle')
        
        if getattr(par,'read_from_netcdf',False):
            swan_nc_file = scene_tools.construct_swan_filepath(getattr(par,'spec_file'), getattr(par,'swan_dir'), sizeaz, sizer)
            print(f"Read SWAN spectra from netCDF file at {swan_nc_file}")
            ws = xr.open_dataset(swan_nc_file)
            
            import matplotlib.pyplot as plt
            plt.imshow(ws.efth.isel(station=1,time=0).values)
        else:
            print(f"Read SWAN spectra from {getattr(par,'spec_file')}")
            ws = scene_tools.read_swan_spectra(getattr(par,'spec_file'), sizeaz, sizer,getattr(par,'swan_as_nc',True), rot_angle)
            ind = np.isnan(ws['efth'][0, :, 0, 0].values)
            ws['efth'][0, ind, :, :] = ws['efth'][0, 0, :, :]
            # find the index of the first element that is not nan
            not_nan_index = (~ind).nonzero()[0][0]
            # nonzero returns a tuple of an array so index twice
            ws['efth'][0, ind, :, :] = ws['efth'][0, not_nan_index, :, :]

    elif getattr(par,'spec_model') == 'WW3': 
        print(f"Reading WWIII long-wave spectra from {getattr(par,'spec_file')}")
        ws = xr.open_dataset(getattr(par,'spec_file'))
    
        # Select time
        if 'time' in ws.coords and ws.time.size > 1:
            time = datetime.strptime(getattr(par,'time'),'%Y-%m-%dT%H:%M')
            ws = ws.sel(time=time).squeeze()
    
        # Change order of dimensions to match those of SWAN.
        if 'lat' in ws.dims and 'lon' in ws.dims:
            ws = ws.transpose("lat", "lon", "freq", "dir")
        elif 'lat' in ws.coords and 'lon' in ws.coords:
            ws = ws.transpose("station", "freq", "dir")

        # Convert the spectrum from m^2 Hz^-1 rad^-1 to m^2 Hz^-1 degree^-1
        ws["efth"] = ws.efth * np.pi / 180

        # Convert from the oceanographic convention to the nautical to
        # match our saved SWAN data.
        ws = ws.assign_coords({"dir": (ws.dir + 180) % 360})
        ws = ws.sortby("dir")
        
        # Apply rotation angle to wave spectrum
        if getattr(par,'model_reader') == 'swath':
            # Rotation is approximately constant in azimuth, only varies a little in range
            rot_angle = np.nanmean(model['rot_angle'] * 180/np.pi)
        else:
            rot_angle = getattr(par,'rot_angle')

        ws = ws.assign_coords({"dir": (ws.dir - rot_angle) % 360})
        ws = ws.sortby("dir")
        
    else:
        ws = None   

    # adjust observation geometry to match the width of model's swath
    shp1 = model_shape[1]
    _spac = np.arange(shp1).reshape((1, shp1)) * model["dx"]
    
    # set_swath modifies the properties of obs_geo
    obs_geo.concordia.set_swath(inc_near, _spac)
    obs_geo.discordia.set_swath(inc_near, _spac)
    obs_geo.sentinel1.set_swath(inc_near, _spac)
    
    # Inititalize wavenumber grids
    wn = spec_tools.wave_number_grids_polar(lambda_min, lambda_max, n_k)
    
    # -- Bistatic backscatter, covariances and Doppler
    if any(item in getattr(par,'l1_variables') for item in ("COV", "GDC")): 
        
        # Check if a result already exists
        run_dir  = getattr(par,'run_dir')
        scenario = getattr(par,'scenario')
        spec_run = getattr(par,'spec_run')
        run_name = getattr(par,'run_name')
        int_file = os.path.join(run_dir,'intermediate',f'intermediate_vars_nonoise_{scenario}_{spec_run}_{run_name}_{int(dau/1000):03d}.nc')
        
        if os.path.isfile(int_file):
            print('Intermediate result file found.')
            l1b_sim = xr.open_dataset(int_file)
            setattr(par, 'save_intermediate_vars', False)
        else:
            print("Simulating backscatter and Doppler (L1b)")
            l1b_sim = bkscatter_doppler.backscatter_doppler(
                ws,
                model,
                obs_geo, 
                wn,
                None, # Pre-assigned fetch is for LUT generation
                par,
            )
            
            # Save noise-free L1b data
            write_tools.save_l1b(l1b_sim, par, noise=0)
    
        if getattr(par,'noise') is True:
            dgeom = {
                "obs_geo": obs_geo,
                "fstr_dual": fstr_dual,
                "fstr_ati": fstr_ati,
                "fstr_s1": fstr_s1,
            }

            # Simulate system noise
            l1b_noisy = bkscatter_doppler.add_noise(l1b_sim, par, dic_geom=dgeom) 
            
            # Save noisy L1b data
            write_tools.save_l1b(l1b_noisy, par, noise=1)
    
    
    # -- SAR co-spectra, cross-spectra imacs and cutoff
    # Check which requested L1c products already exist
    run_dir  = getattr(par,'run_dir')
    scenario = getattr(par,'scenario')
    spec_run = getattr(par,'spec_run')
    run_name = getattr(par,'run_name')
    pattern  = f'{scenario}_{spec_run}_{run_name}_{int(dau/1000):03d}'
    l1c_files = {
        'ICSM':   os.path.join(run_dir,'L1c',f'ICSM_{pattern}.nc'),
        'MACS':   os.path.join(run_dir,'L1c',f'MACS_{pattern}.nc'),
        'cutoff': os.path.join(run_dir,'L1c',f'cut_off_{pattern}.nc'),
    }
    l1c_requested = [v for v in l1c_files if v in getattr(par,'l1_variables')]
    l1c_missing   = [v for v in l1c_requested if not os.path.isfile(l1c_files[v])]

    if l1c_requested and not l1c_missing:
        print(f"L1c products {l1c_requested} found.")
    elif l1c_missing:
        print("Simulating SAR co-spectra, cross-spectra, MACS and cut-off (L1c)")
        l1c_out = spectrum_tools.make_SAR_spectra(
            ws,
            model,
            obs_geo,
            wn,
            par,
            k_r=k0,
            progress_bar=True,
            fetch=0.0
        )
        
        # Save L1c data
        write_tools.save_l1c(l1c_out,par)

    # Save fwd cfg file
    # Useful for running the inversion
    write_tools.save_config(par)
        
    # Save report
    if getattr(par,'save_report'):
        postprocessing.write_report_fwd(par)
```

</details>
