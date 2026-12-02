[API](API) / [stereoid.oceans.run_scenario](stereoid.oceans.run_scenario)

*function* · **Workflows:** Inversion

```python
def read_inv_config(inv_config, overrides=None)
```

Defined in [`stereoid/oceans/run_scenario.py`, line 615](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/run_scenario.py#L615)

Load inversion settings and derive their run and mission parameters.

#### Parameters

- **inv_config** (str or os.PathLike): Path to the inversion configuration file.
- **overrides** (dict, optional): Configuration attributes to replace after loading the file.

#### Returns

- **params_inv** (drama.io.cfg.ConfigFile): Inversion configuration populated with formation separation, ATI baseline, radar frequency, orbit direction, L1 resolution and run directory.
- **params_fwd** (drama.io.cfg.ConfigFile): Linked forward configuration.

The function reads the linked forward configuration to obtain mission context, then resolves the inversion output directory.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_inv_config`](stereoid.oceans.run_scenario.read_inv_config)

## Called by

- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def read_inv_config(inv_config, overrides=None):
    """Load inversion settings and derive their run and mission parameters.

    Parameters
    ----------
    inv_config : str or os.PathLike
        Path to the inversion configuration file.
    overrides : dict, optional
        Configuration attributes to replace after loading the file.

    Returns
    -------
    params_inv : drama.io.cfg.ConfigFile
        Inversion configuration populated with formation separation, ATI
        baseline, radar frequency, orbit direction, L1 resolution and run
        directory.
    params_fwd : drama.io.cfg.ConfigFile
        Linked forward configuration.

    The function reads the linked forward configuration to obtain mission
    context, then resolves the inversion output directory.
    """
    params_inv = cfg.ConfigFile(inv_config)
    
    # -- Check for parameter overrides (for modifying params in batch scripts)
    if overrides is not None:
        for key, value in overrides.items():
            setattr(params_inv, key, value)
            print(f'Overriding config option {key}: {value}')
    
            if key == 'run_name':
                run_dir = os.path.join(getattr(params_inv,'fwd_model_dir'),value)
                setattr(params_inv,'run_dir',run_dir)
    
                if not os.path.exists(run_dir):
                    os.makedirs(run_dir)

    else:
        run_dir = os.path.join(getattr(params_inv,'fwd_model_dir'),getattr(params_inv,'run_name'))
        setattr(params_inv,'run_dir',run_dir)

    # -- Fwd model params
    param_file_fwd  = getattr(params_inv,'fwd_config_file')
    if param_file_fwd is None:
        param_file_fwd = os.path.join(run_dir,'cfg','fwd_params.cfg')
        setattr(params_inv,'fwd_config_file',param_file_fwd)
    params_fwd      = cfg.ConfigFile(param_file_fwd)
    ascending       = getattr(params_fwd,'ascending',True)
    setattr(params_inv,'ascending',ascending)
    l1_resolution   = getattr(params_fwd,'l1_resolution')
    setattr(params_inv,'l1_resolution',l1_resolution)

    # -- Mission config
    mission_cfg_file = getattr(params_inv,'mission_config_file')
    if mission_cfg_file is None:
        mission_cfg_file = os.path.join(run_dir,'cfg','mission_config.cfg')
        setattr(params_inv,'mission_config_file',mission_cfg_file)
    mission_config = cfg.ConfigFile(mission_cfg_file)
    rx_cpc_name = getattr(params_fwd,'rx_cpc_name')
    dau = getattr(getattr(mission_config,'formation_primary'),'dau')[0]
    setattr(params_inv,'dau',dau)
    b_ati = getattr(getattr(mission_config,rx_cpc_name),'azimuth_spacing') * 2
    setattr(params_inv,'b_ati',b_ati)
    f0 = getattr(getattr(mission_config,'sentinel'),'f0')
    setattr(params_inv,'f0',f0)
    

    return params_inv, params_fwd
```

</details>
