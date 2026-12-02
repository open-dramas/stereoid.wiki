[API](API) / [stereoid.oceans.scene_preparation.scene_tools](stereoid.oceans.scene_preparation.scene_tools)

*function* · **Workflows:** Forward model · Inversion

```python
def cut_scene(dic_model: dict, dx: float, sizeaz: list, sizer: list)
```

Defined in [`stereoid/oceans/scene_preparation/scene_tools.py`, line 300](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/scene_tools.py#L300)

Crop model fields to the configured azimuth and range extent.

#### Parameters

- **dic_model** (dict): Scene fields whose first two dimensions are azimuth and range.
- **dx** (float): Source grid spacing in metres.
- **sizeaz** (sequence[float] or None): Lower and upper crop bounds in azimuth metres.
- **sizer** (sequence[float] or None): Lower and upper crop bounds in range metres.

#### Returns

- **dict**: Scene fields sliced to the requested extent; fields with unsupported dimensionality are omitted.

This helper converts the physical crop bounds to grid indices and applies the resulting slices to each supported scene field.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`cut_scene`](stereoid.oceans.scene_preparation.scene_tools.cut_scene)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`cut_scene`](stereoid.oceans.scene_preparation.scene_tools.cut_scene)

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def cut_scene(dic_model: dict, dx: float, sizeaz: list, sizer: list):
    """Crop model fields to the configured azimuth and range extent.

    Parameters
    ----------
    dic_model : dict
        Scene fields whose first two dimensions are azimuth and range.
    dx : float
        Source grid spacing in metres.
    sizeaz : sequence[float] or None
        Lower and upper crop bounds in azimuth metres.
    sizer : sequence[float] or None
        Lower and upper crop bounds in range metres.

    Returns
    -------
    dict
        Scene fields sliced to the requested extent; fields with unsupported
        dimensionality are omitted.

    This helper converts the physical crop bounds to grid indices and applies
    the resulting slices to each supported scene field.
    """
    # Cut size to IWS range
    dy = dx * 1.0
    
    if sizeaz is None or sizer is None:
        slicex = slice(None)
        slicey = slice(None)
    else:
        slicex = slice(int(sizeaz[0] / dy), int(sizeaz[1] / dy))
        slicey = slice(int(sizer[0] / dx), int(sizer[1] / dx))
        
    dic_out = {}
    for key, var in dic_model.items():
        _shp = len(np.shape(var))
        if _shp == 2:
            dic_out[key] = dic_model[key][slicex, slicey]
        elif _shp == 3:
            dic_out[key] = dic_model[key][slicex, slicey, :]
        else:
            logger.debug(f"{key} shape not handled by cut_scene function")
    # xs = dx * np.arange(tsc.shape[1])
    # ys = dy * np.arange(tsc.shape[0])
    return dic_out
```

</details>
