[API](API) / [stereoid.oceans.scene_preparation.scene_tools](stereoid.oceans.scene_preparation.scene_tools)

*function* · **Workflows:** Forward model

```python
def read_swan_spectra(swan_path: str, sizeaz: list, sizer: list, netcdf: bool = True, rot_angle: float = 0)
```

Defined in [`stereoid/oceans/scene_preparation/scene_tools.py`, line 660](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/scene_tools.py#L660)

Read a SWAN spectrum and select the model area used by the scene.

#### Parameters

- **swan_path** (str): Path to the SWAN spectrum file.
- **sizeaz** (list[float]): Lower and upper azimuth bounds used to crop the scene.
- **sizer** (list[float]): Lower and upper range bounds used to crop the scene.
- **netcdf** (bool, default=True): Read the input as NetCDF; when false, read SWAN ASCII via wavespectra.
- **rot_angle** (float, default=0): Scene rotation angle in degrees.

#### Returns

- **xarray.Dataset**: Cropped spectrum dataset, with its spatial sampling rotated when `rot_angle` is nonzero.

The function loads the SWAN data, crops it to the requested scene, and maps rotated spectra onto the SAR-aligned grid when needed.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`prepare_wave_spectrum`](stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum) → [`read_swan_spectra`](stereoid.oceans.scene_preparation.scene_tools.read_swan_spectra)

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum`](stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum) — Read the long-wave spectra and prepare them for the forward model.

<details><summary>Show source</summary>

```python
def read_swan_spectra(
    swan_path: str, sizeaz: list, sizer: list, netcdf: bool = True, rot_angle: float = 0
):  # -> wavespectra.specdataset.SpecDataset:
    """Read a SWAN spectrum and select the model area used by the scene.

    Parameters
    ----------
    swan_path : str
        Path to the SWAN spectrum file.
    sizeaz : list[float]
        Lower and upper azimuth bounds used to crop the scene.
    sizer : list[float]
        Lower and upper range bounds used to crop the scene.
    netcdf : bool, default=True
        Read the input as NetCDF; when false, read SWAN ASCII via wavespectra.
    rot_angle : float, default=0
        Scene rotation angle in degrees.

    Returns
    -------
    xarray.Dataset
        Cropped spectrum dataset, with its spatial sampling rotated when
        ``rot_angle`` is nonzero.

    The function loads the SWAN data, crops it to the requested scene, and
    maps rotated spectra onto the SAR-aligned grid when needed.
    """
    if netcdf:
        logger.debug(f"Reading SWAN model from netcdf at {swan_path}.")
        ws = xr.open_dataset(swan_path)
    else:
        if not has_wavespectra:
            logger.error(
                "Reading the output of SWAN in ASCII requires the wavespectra package"
            )
            raise ImportError
        logger.debug(f"Reading SWAN model in ASCII format at {swan_path}.")
        ws = wavespectra.read_swan(swan_path, dirorder=True, as_site=True)
        logger.debug("Finished reading SWAN model.")
    if np.isclose(rot_angle, 0):
        Iy = (ws.lat >= sizeaz[0]) & (ws.lat < sizeaz[1])
        Ix = (ws.lon >= sizer[0]) & (ws.lon < sizer[1])
        ws = ws.where(Ix & Iy, drop=True)
    else:
        # indices for interpolation/rotation of wave spectra
        x_loc = np.array(ws.lon.values)
        y_loc = np.array(ws.lat.values)
        shp = (np.unique(y_loc).shape[0], np.unique(x_loc).shape[0])
        ix_loc = np.arange(0, shp[1])
        iy_loc = np.arange(0, shp[0])
        ix_temp = np.outer(ix_loc, np.ones(shp[0])).T
        iy_temp = np.outer(iy_loc, np.ones(shp[1]))
        ix_rot = rotate(ix_temp, rot_angle)
        iy_rot = rotate(iy_temp, rot_angle)
        i_rot = np.round(iy_rot) * shp[1] + np.round(ix_rot)
        i_rot = i_rot.astype(dtype="int")
        dx = x_loc[1] - x_loc[0]
        # new x and y radar coordinates
        SHP = i_rot.shape
        x_rad = np.arange(SHP[1]) * dx
        y_rad = np.arange(SHP[0]) * dx
        Ix = (x_rad >= sizer[0]) & (x_rad < sizer[1])
        Iy = (y_rad >= sizeaz[0]) & (y_rad < sizeaz[1])
        x_rad = np.outer(x_rad, np.ones(SHP[0])).T
        y_rad = np.outer(y_rad, np.ones(SHP[1]))
        x_rad = x_rad[Iy, :]
        y_rad = y_rad[Iy, :]
        i_rad = i_rot[Iy, :]
        x_rad = x_rad[:, Ix]
        y_rad = y_rad[:, Ix]
        i_rad = i_rad[:, Ix]
        X_vec = x_rad.ravel()
        Y_vec = y_rad.ravel()
        I_vec = i_rad.ravel()
        # create a new dataset
        # FIXME: whether to add or subtract the rotation angle from the directions is very tricky, check this
        ws = xr.Dataset(
            {
                "efth": (
                    ("time", "site", "freq", "dir"),
                    ws["efth"].values[:, I_vec, :, :],
                ),
                "lon": (("site"), X_vec),
                "lat": (("site"), Y_vec),
            },
            coords={
                "time": np.ones(1),
                "site": range(1, len(X_vec) + 1),
                "freq": ws["freq"].values,
                "dir": np.mod(ws["dir"].copy() + rot_angle, 360),
            },
        )
        
    ws = ws.sortby("dir")    
    return ws
```

</details>
