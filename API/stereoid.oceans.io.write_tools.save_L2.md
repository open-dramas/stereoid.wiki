[API](API) / [stereoid.oceans.io.write_tools](stereoid.oceans.io.write_tools)

*function* · **Workflows:** Inversion

```python
def save_L2(data_out: dict, par)
```

Defined in [`stereoid/oceans/io/write_tools.py`, line 650](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/write_tools.py#L650)

Write retrieved wind/current fields and optional residuals as L2 NetCDF.

#### Parameters

- **data_out** (dict): L2 retrieval arrays, geolocation, run metadata, and any residual or polarization-decomposition fields.
- **par** (drama.io.cfg.ConfigFile): Inversion configuration containing output directory and save options.

#### Returns

- **None**

The function assembles the retrieval dictionary into an xarray dataset and writes the run's L2 product under its `L2` directory.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`save_L2`](stereoid.oceans.io.write_tools.save_L2)

## Called by

- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def save_L2(data_out: dict, par):
    """Write retrieved wind/current fields and optional residuals as L2 NetCDF.

    Parameters
    ----------
    data_out : dict
        L2 retrieval arrays, geolocation, run metadata, and any residual or
        polarization-decomposition fields.
    par : drama.io.cfg.ConfigFile
        Inversion configuration containing output directory and save options.

    Returns
    -------
    None

    The function assembles the retrieval dictionary into an xarray dataset and
    writes the run's L2 product under its ``L2`` directory.
    """
    
    # -- Set the output path
    run_dir = getattr(par,'run_dir')
    
    # Make folder for l1b products
    l2_dir = os.path.join(run_dir,'L2')
    if not os.path.exists(l2_dir):
        os.makedirs(l2_dir)

    # -- Coordinates
    grg             = data_out['grg']
    az              = data_out['az']
    lat             = data_out['latitude']
    lon             = data_out['longitude']
    phi_r           = data_out['phi_r']

    # -- Attributes
    dau             = getattr(par,'dau')
    scenario        = data_out['scenario']
    spec_run        = data_out['spec_run']
    run_name        = getattr(par,'run_name')
    created_time    = datetime.datetime.today().strftime('%Y-%m-%dT%H:%M:%SZ')
    description     = "Simulated L2 Harmony product based on stereoid tools"

    l2_out = xr.Dataset(  
        data_vars={
            'wnd_u': (('az','grg'),data_out['wnd_u']),
            'wnd_v': (('az','grg'),data_out['wnd_v']),
            'tsc_u': (('az','grg'),data_out['tsc_u']),
            'tsc_v': (('az','grg'),data_out['tsc_v']),
            'vorticity': (('az','grg'),data_out['vort']),
            'divergence': (('az','grg'),data_out['div']),
            'j1a': (('az','grg'),data_out['j1a']),
            'j1b': (('az','grg'),data_out['j1b']),
            'j1c': (('az','grg'),data_out['j1c']),
            'j1d0': (('az','grg'),data_out['j1d0']),
        },
        coords={
            "az": az, 
            "grg": grg, 
            "latitude":(("az","grg"),lat), 
            "longitude":(("az","grg"),lon), 
            "phi_r":(("az","grg"),phi_r), 
        },
        attrs=dict(
            dau=dau,
            run_name=run_name,
            wind_type=data_out.get('wind_type', 'U10S'),
            created_time=created_time,
            description=description,
        )
    )
    
    # if getattr(par,'pol') == 'dual':
    #     l2_out['err_flag'] = (('az','grg'), data_out['err_flag'])
        
    if getattr(par,'save_residuals'):
        l2_res = xr.Dataset(  
            data_vars={
                'u0_err': (('az','grg'), data_out['u0_err']),
                'v0_err': (('az','grg'), data_out['v0_err']),
                'nrcs_err': (('az','grg','sat'), data_out['nrcs_err']),
                'dop_err': (('az','grg','sat'), data_out['dop_err']),
                'macs_err': (('az','grg','sat'), data_out['macs_err']),
                'coff_err': (('az','grg','sat'), data_out['coff_err']),
                'wave_dop': (('az','grg','sat'), data_out['wave_dop'])
            },
            coords={
                "az": az, 
                "grg": grg, 
                "sat": ['S1','HA','HB']
            }
        )
        
        l2_out['u0_err']    = l2_res['u0_err']
        l2_out['v0_err']    = l2_res['v0_err']
        l2_out['nrcs_err']  = l2_res['nrcs_err']
        l2_out['dop_err']   = l2_res['dop_err']
        l2_out['macs_err']  = l2_res['macs_err']
        l2_out['coff_err']  = l2_res['coff_err']
        l2_out['wave_dop']  = l2_res['wave_dop']

    if getattr(par,'pol') == 'dual':
        decomp = xr.Dataset(
            data_vars={
                'nrcs_bragg': (('az', 'grg', 'sat'), data_out['nrcs_MM_r']),
                'nrcs_s': (('az', 'grg', 'sat'), data_out['nrcs_s']),
                'nrcs_Mm': (('az', 'grg', 'sat'), data_out['nrcs_Mm']),
                'wave_dop_dp': (('az', 'grg', 'sat'), data_out['wave_dop_dp']),
            },
            coords={
                "az": az, 
                "grg": grg, 
                "sat": ['S1','HA','HB']
            }
        )
        l2_out['nrcs_bragg']    = decomp['nrcs_bragg']
        l2_out['nrcs_s']        = decomp['nrcs_s']
        l2_out['nrcs_Mm']       = decomp['nrcs_Mm']
        l2_out['wave_dop_dp']   = decomp['wave_dop_dp']

    # Filename pattern for output generated by this run
    pattern = f'{scenario}_{spec_run}_{run_name}_{int(dau/1000):03d}'
    path_out = os.path.join(l2_dir,f'L2_{pattern}.nc')
    l2_out.to_netcdf(path_out)
    print(f'Saved L2 data to {path_out}')
     
    return
```

</details>
