[API](API) / [stereoid.oceans.forward_models.wrappers](stereoid.oceans.forward_models.wrappers)

*function* · **Workflows:** Forward model

```python
def make_grids_mono(shape: np.ndarray, list_key: Optional[list] = LIST_MONO)
```

Defined in [`stereoid/oceans/forward_models/wrappers.py`, line 18](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/wrappers.py#L18)

Allocate monostatic backscatter and Doppler component grids.

#### Parameters

- **shape** (sequence[int]): Scene dimensions for each output grid.
- **list_key** (list[str], optional): Component names to allocate; defaults to `LIST_MONO`.

#### Returns

- **tuple[dict, dict, numpy.ndarray]**: Backscatter grids, Doppler grids, and a wave-breaking-fraction grid.

The function creates zero-filled arrays for the requested monostatic scattering components.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`make_grids_mono`](stereoid.oceans.forward_models.wrappers.make_grids_mono)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.

<details><summary>Show source</summary>

```python
def make_grids_mono(shape:np.ndarray, list_key: Optional[list]=LIST_MONO):
    """Allocate monostatic backscatter and Doppler component grids.

    Parameters
    ----------
    shape : sequence[int]
        Scene dimensions for each output grid.
    list_key : list[str], optional
        Component names to allocate; defaults to ``LIST_MONO``.

    Returns
    -------
    tuple[dict, dict, numpy.ndarray]
        Backscatter grids, Doppler grids, and a wave-breaking-fraction grid.

    The function creates zero-filled arrays for the requested monostatic
    scattering components.
    """
    s_grd = {}
    d_grd = {}
    # monostatic (completely unnecessary, but okay)
    for key in list_key:
        d_grd[key] = np.zeros(shape)
        s_grd[key] = np.zeros(shape)
    q = np.zeros(shape)  # fraction of surface covered by breakers
    return s_grd, d_grd, q
```

</details>
