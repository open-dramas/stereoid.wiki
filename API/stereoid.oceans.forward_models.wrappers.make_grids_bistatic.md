[API](API) / [stereoid.oceans.forward_models.wrappers](stereoid.oceans.forward_models.wrappers)

*function* · **Workflows:** Forward model

```python
def make_grids_bistatic(shape: np.ndarray, nrcs_list_key: Optional[list] = LIST_BI, dop_list_key: Optional[list] = LIST_BI_DOP)
```

Defined in [`stereoid/oceans/forward_models/wrappers.py`, line 50](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/wrappers.py#L50)

Allocate bistatic backscatter and Doppler component grids.

#### Parameters

- **shape** (sequence[int]): Scene dimensions for each output grid.
- **nrcs_list_key** (list[str], optional): Backscatter component names to allocate.
- **dop_list_key** (list[str], optional): Doppler component names to allocate.

#### Returns

- **tuple[dict, dict, numpy.ndarray]**: Backscatter grids, Doppler grids, and a wave-breaking-fraction grid.

The function creates zero-filled arrays for the requested bistatic scattering components.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`make_grids_bistatic`](stereoid.oceans.forward_models.wrappers.make_grids_bistatic)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.

<details><summary>Show source</summary>

```python
def make_grids_bistatic(shape: np.ndarray, nrcs_list_key: Optional[list]=LIST_BI, dop_list_key: Optional[list]=LIST_BI_DOP):
    """Allocate bistatic backscatter and Doppler component grids.

    Parameters
    ----------
    shape : sequence[int]
        Scene dimensions for each output grid.
    nrcs_list_key : list[str], optional
        Backscatter component names to allocate.
    dop_list_key : list[str], optional
        Doppler component names to allocate.

    Returns
    -------
    tuple[dict, dict, numpy.ndarray]
        Backscatter grids, Doppler grids, and a wave-breaking-fraction grid.

    The function creates zero-filled arrays for the requested bistatic
    scattering components.
    """
    s_grd = {}
    d_grd = {}
    for key in nrcs_list_key:
        s_grd[key] = np.zeros(shape)
    for key in dop_list_key:
        d_grd[key] = np.zeros(shape)
    # fraction of surface covered by breakers (just for checking)
    qb1 = np.zeros(shape)
    return s_grd, d_grd, qb1
```

</details>
