[API](API) / [stereoid.oceans.scene_preparation.scene_tools](stereoid.oceans.scene_preparation.scene_tools)

*function* · **Workflows:** Forward model · Inversion

```python
def project_deep_currents(tsc_u: np.ndarray, tsc_v: np.ndarray)
```

Defined in [`stereoid/oceans/scene_preparation/scene_tools.py`, line 647](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/scene_tools.py#L647)

Estimate interior currents by smoothing the surface-current fields.

#### Parameters

- **tsc_u** (numpy.ndarray): Eastward surface-current component.
- **tsc_v** (numpy.ndarray): Northward surface-current component.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray]**: Smoothed eastward and northward interior-current components.

The estimate uses a 3-by-3 mean filter as a simple approximation of current attenuation with depth.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`project_deep_currents`](stereoid.oceans.scene_preparation.scene_tools.project_deep_currents)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`project_deep_currents`](stereoid.oceans.scene_preparation.scene_tools.project_deep_currents)

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def project_deep_currents(tsc_u: np.ndarray, tsc_v: np.ndarray):
    """Estimate interior currents by smoothing the surface-current fields.

    Parameters
    ----------
    tsc_u : numpy.ndarray
        Eastward surface-current component.
    tsc_v : numpy.ndarray
        Northward surface-current component.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray]
        Smoothed eastward and northward interior-current components.

    The estimate uses a 3-by-3 mean filter as a simple approximation of
    current attenuation with depth.
    """
    ic_u = np.zeros(tsc_u.shape)
    ic_v = np.zeros(tsc_v.shape)
    # interior currents
    ic_u = scipy.signal.convolve2d(tsc_u, np.ones((3, 3)) / 3 / 3, "same")
    ic_v = scipy.signal.convolve2d(tsc_v, np.ones((3, 3)) / 3 / 3, "same")
    return ic_u, ic_v
```

</details>
