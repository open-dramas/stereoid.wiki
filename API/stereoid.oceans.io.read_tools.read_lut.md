[API](API) / [stereoid.oceans.io.read_tools](stereoid.oceans.io.read_tools)

*function* · **Workflows:** Inversion

```python
def read_lut(par)
```

Defined in [`stereoid/oceans/io/read_tools.py`, line 45](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/read_tools.py#L45)

Load the geophysical model function lookup table.

#### Parameters

- **par** (drama.io.cfg.ConfigFile): Inversion settings specifying the LUT directory, filename, and polarization mode.

#### Returns

- **xarray.Dataset**: Lookup table with normalized incidence, wind-direction, wind-speed, inverse-wave-age, satellite, and polarization dimensions.

The function removes unused polarization fields and renames coordinates and variables to the conventions used by the retrieval. The file opened is `lut_pattern` in `lut_directory`.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_lut`](stereoid.oceans.io.read_tools.read_lut)

## Called by

- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def read_lut(par):
    """Load the geophysical model function lookup table.

    Parameters
    ----------
    par : drama.io.cfg.ConfigFile
        Inversion settings specifying the LUT directory, filename, and
        polarization mode.

    Returns
    -------
    xarray.Dataset
        Lookup table with normalized incidence, wind-direction, wind-speed,
        inverse-wave-age, satellite, and polarization dimensions.

    The function removes unused polarization fields and renames coordinates
    and variables to the conventions used by the retrieval. The file opened is
    ``lut_pattern`` in ``lut_directory``.
    """
    lut_directory   = getattr(par,'lut_directory')
    lut_pattern     = getattr(par,'lut_pattern')
    lut_path        = os.path.join(lut_directory, lut_pattern)
    lut             = xr.open_dataset(lut_path)
    
    if 'nrcs' in lut:
        if getattr(par,'pol') == 'dual':
            lut = lut.drop_vars('cov_i')
        else:
            lut = lut.drop_vars('cov_r')
            lut = lut.drop_vars('cov_i')
            lut = lut.drop_vars('nrcs_bragg')
    
    if 'inc' in lut:
        lut['inc'] = lut['inc']*180/np.pi
        lut = lut.rename_dims({'inc':'incidence'})
        lut = lut.rename_vars({'inc':'incidence'})
        
    if 'wnd_dir' in lut:
        lut['wnd_dir'] = lut['wnd_dir']*180/np.pi
        lut = lut.rename_dims({'wnd_dir':'wind_direction'})
        lut = lut.rename_vars({'wnd_dir':'wind_direction'})
        
    if 'wnd_speed' in lut:
        lut = lut.rename_dims({'wnd_speed':'wind_norm'})
        lut = lut.rename_vars({'wnd_speed':'wind_norm'})
        
    if 'cutoff' in lut:
        lut = lut.rename_vars({'cutoff':'cut_off'})
        
    if 'rmacs' in lut and 'imacs' in lut:
        lut['macs_ratio'] = lut['imacs']/lut['rmacs']
        lut = lut.drop_vars('rmacs')
        lut = lut.drop_vars('imacs')
    else:
        lut['macs_ratio'] = np.imag(lut['macs'])/np.real(lut['macs'])
    
    order = ['incidence', 'wind_direction', 'wind_norm', 'iwa', 'sat', 'pol']
    lut = lut.transpose(*order)
                    
    return lut
```

</details>
