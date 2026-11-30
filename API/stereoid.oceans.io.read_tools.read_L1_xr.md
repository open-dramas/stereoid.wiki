[API](API) / [stereoid.oceans.io.read_tools](stereoid.oceans.io.read_tools)

*function* · **Workflows:** Inversion

```python
def read_L1_xr(par)
```

Defined in [`stereoid/oceans/io/read_tools.py`, line 156](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/read_tools.py#L156)

Load L1b observations and resample L1c fields onto their grid.

#### Parameters

- **par** (drama.io.cfg.ConfigFile): Inversion settings providing the run directory (`run_dir`, holding the `L1b` and `L1c` folders), the polarization selection and optional L1c filtering.

#### Returns

- **xarray.Dataset**: Merged NRCS/covariance, Doppler, MACS, cutoff, and coordinate data on the L1b azimuth/range grid.

The function selects products by filename prefix, applies configured filtering, resamples L1c fields to the L1b resolution, and sorts the result.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_L1_xr`](stereoid.oceans.io.read_tools.read_L1_xr)

## Calls

- [`stereoid.utils.tools.nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) — Apply Gaussian smoothing without treating missing values as zeros.
- [`stereoid.utils.tools.sort_dataset`](stereoid.utils.tools.sort_dataset) — Put the satellite and polarization dimensions in canonical order.

## Called by

- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def read_L1_xr(par):
    """Load L1b observations and resample L1c fields onto their grid.

    Parameters
    ----------
    par : drama.io.cfg.ConfigFile
        Inversion settings providing the run directory (``run_dir``, holding
        the ``L1b`` and ``L1c`` folders), the polarization selection and
        optional L1c filtering.

    Returns
    -------
    xarray.Dataset
        Merged NRCS/covariance, Doppler, MACS, cutoff, and coordinate data on
        the L1b azimuth/range grid.

    The function selects products by filename prefix, applies configured
    filtering, resamples L1c fields to the L1b resolution, and sorts the result.
    """
    
    run_dir     = getattr(par,'run_dir')
    filt_cutoff = getattr(par,'filt_cutoff')
    filt_macs   = getattr(par,'filt_macs')
    
    l1 = xr.Dataset()
    # -- Read dirs
    l1b_dir     = os.path.join(run_dir,'L1b')
    l1c_dir     = os.path.join(run_dir,'L1c')
    contents    = os.listdir(l1b_dir)

    # -- NRCS/COV
    if getattr(par,'pol') == 'dual':
        idx     = next(i for i, s in enumerate(contents) if s.startswith('COV'))
    else:
        idx     = next(i for i, s in enumerate(contents) if s.startswith('NRCS'))
    nrcs_file   = contents[idx]
    l1          = xr.merge([l1,xr.open_dataset(os.path.join(l1b_dir,nrcs_file))],compat='override',combine_attrs='override')
    shape_l1b   = [l1.sizes['az'],l1.sizes['grg']]

    # -- Doppler
    idx         = next(i for i, s in enumerate(contents) if s.startswith('GDC'))
    dop_file    = contents[idx]
    l1          = xr.merge([l1,xr.open_dataset(os.path.join(l1b_dir,dop_file))],compat='override',combine_attrs='override')
    
    # -- Cutoff
    contents    = os.listdir(l1c_dir)
    idx         = next(i for i, s in enumerate(contents) if s.startswith('cut_off'))
    cutoff_file = contents[idx]
    cutoff_data = xr.open_dataset(os.path.join(l1c_dir,cutoff_file))       
    l1          = l1.assign({"cut_off": (("az","grg","sat","pol"), np.nan*np.ones_like(l1['nrcs'].values) )})

    # Filter and resample cutoff
    for sat in cutoff_data['sat']:
        for pol in cutoff_data['pol']:
            if 'cut_off' in cutoff_data:
                cutoff = cutoff_data['cut_off'].sel(dict(sat=sat,pol=pol)).values
            else:
                cutoff = cutoff_data['cutoff'].sel(dict(sat=sat,pol=pol)).values
            if getattr(par,'filter_l1c'):
                cutoff = tools.nan_gaussian_filter(cutoff,sigma=filt_cutoff)
            
            l1['cut_off'].loc[dict(sat=sat,pol=pol)] = dr_resample.lincongrid2d(cutoff, shape_l1b)
            
            # this removes the iwa dependence, so that cut_off is not used in the minimization
            if getattr(par,'no_iwa') == 1:
                l1['cut_off'].loc[dict(sat=sat,pol=pol)]=0
                print('Warning! No iwa considered. Only for retrieval type 2.')
    
    # -- MACS
    idx         = next(i for i, s in enumerate(contents) if s.startswith('MACS'))
    imacs_file  = contents[idx]
    macs_data   = xr.open_dataset(os.path.join(l1c_dir,imacs_file))
    l1          = l1.assign({"macs": (("az","grg","sat","pol"),    np.nan*np.ones_like(l1['nrcs'].values) 
                                                              + 1j*np.nan*np.ones_like(l1['nrcs'].values) )})

    # Filter and resample MACS
    for sat in macs_data['sat']:
        for pol in macs_data['pol']:

            if 'macs' in macs_data.data_vars:
                macs_data = macs_data.assign({'rmacs': (('az','grg','sat','pol'), macs_data.macs.values['r'])})
                macs_data = macs_data.assign({'imacs': (('az','grg','sat','pol'), macs_data.macs.values['i'])})

            rmacs = macs_data['rmacs'].sel(dict(sat=sat,pol=pol)).values
            imacs = macs_data['imacs'].sel(dict(sat=sat,pol=pol)).values
            
            # Think this is allowed because real and imag components are orthogonal
            if getattr(par,'filter_l1c'):
                rmacs = tools.nan_gaussian_filter(rmacs, sigma=filt_macs)
                imacs = tools.nan_gaussian_filter(imacs, sigma=filt_macs)
            
            rmacs_resamp = dr_resample.lincongrid2d(rmacs, shape_l1b)
            imacs_resamp = dr_resample.lincongrid2d(imacs, shape_l1b)
            macs = rmacs_resamp + 1j*imacs_resamp
            l1['macs'].loc[dict(sat=sat,pol=pol)] = macs

    # Make sure everything is sorted correctly
    l1      = tools.sort_dataset(l1)
    order   = ['az','grg','sat','pol']
    l1      = l1.transpose(*order)
    
    if 'longitude' in l1:
        l1 = l1.rename({'longitude':'lon'})
    if 'latitude' in l1:
        l1 = l1.rename({'latitude':'lat'})

    return l1
```

</details>
