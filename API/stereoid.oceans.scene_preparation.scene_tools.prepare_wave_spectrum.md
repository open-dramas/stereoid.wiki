[API](API) / [stereoid.oceans.scene_preparation.scene_tools](stereoid.oceans.scene_preparation.scene_tools)

*function* · **Workflows:** Forward model

```python
def prepare_wave_spectrum(par, model)
```

Defined in [`stereoid/oceans/scene_preparation/scene_tools.py`, line 387](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/scene_tools.py#L387)

Read the long-wave spectra and prepare them for the forward model.

#### Parameters

- **par** (drama.io.cfg.ConfigFile): Forward-model configuration (`spec_model`, `spec_file`, `model_reader`, `rot_angle` and, for SWAN, the scene crop).
- **model** (dict): Prepared scene fields from [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene). Used for the scene rotation of the swath reader and for the stations of a sparse scene (`ws_station`).

#### Returns

- **xarray.Dataset or None**: Spectra in m^2 Hz^-1 degree^-1 in the nautical convention, rotated to the scene grid; `None` if `spec_model` is neither SWAN nor WW3.

WW3 spectra are converted from m^2 Hz^-1 rad^-1 and the oceanographic convention. For a sparse scene (a set of WV vignettes) only the scene's stations are kept and no global rotation is applied: each cell's spectrum is rotated by its own `model['rot_angle']` in the spectrum tools.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`prepare_wave_spectrum`](stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum)

## Calls

- [`stereoid.oceans.scene_preparation.scene_tools.construct_swan_filepath`](stereoid.oceans.scene_preparation.scene_tools.construct_swan_filepath) — Constructs the path to the SWAN netCDF file.
- [`stereoid.oceans.scene_preparation.scene_tools.read_swan_spectra`](stereoid.oceans.scene_preparation.scene_tools.read_swan_spectra) — Read a SWAN spectrum and select the model area used by the scene.

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def prepare_wave_spectrum(par, model):
    """Read the long-wave spectra and prepare them for the forward model.

    Parameters
    ----------
    par : drama.io.cfg.ConfigFile
        Forward-model configuration (``spec_model``, ``spec_file``, ``model_reader``,
        ``rot_angle`` and, for SWAN, the scene crop).
    model : dict
        Prepared scene fields from ``read_scene``. Used for the scene rotation of the
        swath reader and for the stations of a sparse scene (``ws_station``).

    Returns
    -------
    xarray.Dataset or None
        Spectra in m^2 Hz^-1 degree^-1 in the nautical convention, rotated to the
        scene grid; ``None`` if ``spec_model`` is neither SWAN nor WW3.

    WW3 spectra are converted from m^2 Hz^-1 rad^-1 and the oceanographic convention.
    For a sparse scene (a set of WV vignettes) only the scene's stations are kept and no global rotation is
    applied: each cell's spectrum is rotated by its own ``model['rot_angle']`` in the
    spectrum tools.
    """
    if getattr(par,'spec_model') == 'SWAN':
        sizeaz      = getattr(par,'sizeaz')
        sizer       = getattr(par,'sizer')
        rot_angle   = getattr(par,'rot_angle')

        if getattr(par,'read_from_netcdf',False):
            swan_nc_file = construct_swan_filepath(getattr(par,'spec_file'), getattr(par,'swan_dir'), sizeaz, sizer)
            print(f"Read SWAN spectra from netCDF file at {swan_nc_file}")
            ws = xr.open_dataset(swan_nc_file)

            import matplotlib.pyplot as plt
            plt.imshow(ws.efth.isel(station=1,time=0).values)
        else:
            print(f"Read SWAN spectra from {getattr(par,'spec_file')}")
            ws = read_swan_spectra(getattr(par,'spec_file'), sizeaz, sizer,getattr(par,'swan_as_nc',True), rot_angle)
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

        # Sparse scene: keep only the stations used by this scene
        if 'ws_station' in model:
            ws = ws.sel(station=np.unique(model['ws_station'][model['ws_station'] >= 0]))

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
        elif 'ws_station' in model:
            # Sparse scene: each cell's spectrum is rotated by its own model['rot_angle']
            # in the spectrum tools
            rot_angle = 0.0
        else:
            rot_angle = getattr(par,'rot_angle')

        ws = ws.assign_coords({"dir": (ws.dir - rot_angle) % 360})
        ws = ws.sortby("dir")

    else:
        ws = None

    return ws
```

</details>
