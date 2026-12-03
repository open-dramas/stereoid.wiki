[API](API) / [stereoid.oceans.visualization.wave_spectra_plot](stereoid.oceans.visualization.wave_spectra_plot)

*function* · **Workflows:** Forward model

```python
def plot_polar_efth(ds, time_index=0, lat=None, lon=None, site=None, plotVec=None, figsize=(8, 6), rad_lims=(0, 0.4), vmin=0, vmax=0.2, style=None, db=False)
```

Defined in [`stereoid/oceans/visualization/wave_spectra_plot.py`, line 14](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/visualization/wave_spectra_plot.py#L14)

Creates a polar plot from an xarray dataset with variable 'efth', using 'freq' as radial and 'dir' as azimuthal dimension.

#### Parameters

- **- ds (xarray.Dataset): Dataset containing 'efth' with 'freq' and 'dir' dimensions.**: - time_index (int): Index along the 'time' dimension to plot.
- **- lat (float): Latitude for selecting data (ww3 spec).**: - lon (float): Longitude for selecting data (ww3 spec).
- **- site (int): Site index for selecting data (swan spec).**: - style (string): 'nautical', 'oceanographic' or other (standard trigonometric by default).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`_wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) → [`plot_polar_efth`](stereoid.oceans.visualization.wave_spectra_plot.plot_polar_efth)

## Calls

- [`stereoid.oceans.visualization.wave_spectra_plot._compute_bin_edges`](stereoid.oceans.visualization.wave_spectra_plot._compute_bin_edges) — Helper to compute bin edges from center values.

## Called by

- [`stereoid.oceans.postprocessing._wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) — Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader).

<details><summary>Show source</summary>

```python
def plot_polar_efth(ds, time_index=0, lat=None, lon=None, site=None, plotVec=None, figsize=(8, 6), rad_lims=(0,0.4), vmin=0, vmax=0.2, style=None, db=False):
    """
    Creates a polar plot from an xarray dataset with variable 'efth',
    using 'freq' as radial and 'dir' as azimuthal dimension.

    Parameters:
    - ds (xarray.Dataset): Dataset containing 'efth' with 'freq' and 'dir' dimensions.
    - time_index (int): Index along the 'time' dimension to plot.
    - lat (float): Latitude for selecting data (ww3 spec).
    - lon (float): Longitude for selecting data (ww3 spec).
    - site (int): Site index for selecting data (swan spec).
    - style (string): 'nautical', 'oceanographic' or other (standard trigonometric by default). 
    
    """

    efth = ds['efth']

    # Select time if present
    if 'time' in efth.dims:
        efth = efth.isel(time=time_index)

    # Select by lat/lon if provided
    if lat is not None and lon is not None:
        if 'lat' in efth.dims and 'lon' in efth.dims:
            efth = efth.sel(lat=lat, lon=lon, method='nearest')
        elif 'latitude' in efth.dims and 'longitude' in efth.dims:
            efth = efth.sel(latitude=lat, longitude=lon, method='nearest')
        elif 'lat' in efth.coords and 'lon' in efth.coords:
            idx = ((efth.lat - lat)**2 + (efth.lon - lon)**2).argmin().item()
            efth = efth.isel(station=idx)
            lat = ds.lat.isel(station=idx).values
            lon = ds.lon.isel(station=idx).values
        elif 'latitude' in efth.coords and 'longitude' in efth.coords:
            efth = efth.isel(station=((efth.latitude - lat)**2 + (efth.longitude - lon)**2).argmin().item())
        else:
            raise ValueError("Dataset must contain 'lat' and 'lon' coordinates to select by location.")
        
    if site is not None:
        if 'site' in efth.coords:
            efth = efth.sel(site=site)
        else:
            raise ValueError("Dataset must contain 'site' number to select by location.")
    
    # After selection, check dimensions
    if set(efth.dims) != set(['freq', 'dir']):
        raise ValueError(f"Expected dimensions ('freq', 'dir'), got {efth.dims}")

    # Ensure correct order of dims
    efth = efth.transpose('freq', 'dir')

    # Get coordinate values
    freq = efth['freq'].values
    dir_deg = efth['dir'].values

    # Compute bin edges
    freq_edges = _compute_bin_edges(freq)
    dir_edges = _compute_bin_edges(dir_deg)

    # Convert directions to radians
    theta_edges = np.deg2rad(dir_edges)

    # Create meshgrid with edges
    theta_grid, r_grid = np.meshgrid(theta_edges, freq_edges)

    # Plot
    fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=figsize)
    if db == True:
        pcm = ax.pcolormesh(theta_grid, r_grid, 10*np.log10(efth.values), shading='auto', cmap='RdPu', vmin=vmin, vmax=vmax)
    else:
        pcm = ax.pcolormesh(theta_grid, r_grid, efth.values, shading='auto', cmap='RdPu', vmin=vmin, vmax=vmax)

    if style == 'nautical':
        ax.set_theta_zero_location("N")
        ax.set_theta_direction(-1)
        ax.set_rlabel_position(0)
    elif style == 'oceanographic':
        ax.set_theta_zero_location("N")
        ax.set_rlabel_position(0)
    else:
        ax.set_rlabel_position(90)
    
    # Make radial (r) tick labels smaller
    for label in ax.get_yaxis().get_ticklabels():
        label.set_fontsize(8)
    
    # Add arrow
    if plotVec is not None:
        
        ax.annotate(
            "", 
            xy=(plotVec, rad_lims[1]),    # head position (angle in radians, radius)
            xytext=(0, 0),        # tail position (center)
            arrowprops=dict(arrowstyle="->", color="black", lw=2)
        )
    
    # Radial axis limits
    ax.set_ylim(rad_lims)
    if lat is not None and lon is not None:
        ax.set_title(f"efth Polar Plot (frequency) \nlat={lat:.3f}, lon={lon:.3f}", va='bottom')
    elif site is not None:
        ax.set_title(f"efth Polar Plot (frequency) \nsite={site}", va='bottom')
    if db == True:
        plt.colorbar(pcm, ax=ax, label='efth (dB)')
    else:
        plt.colorbar(pcm, ax=ax, label='efth')
    
    return fig
```

</details>
