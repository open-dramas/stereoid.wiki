[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def mask_invalid_retrieval(w_u, w_v, wave_dop, j1a, j1b, j1d0, threshold_j)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 541](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L541)

Set retrievals with excessive observation or prior costs to NaN.

#### Parameters

- **w_u, w_v, wave_dop** (numpy.ndarray): Retrieved wind components and modeled wave Doppler to mask in place.
- **j1a, j1b, j1d0** (numpy.ndarray): NRCS, MACS, and prior cost arrays.
- **threshold_j** (float): Maximum allowed cost for retaining a retrieval.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray]**: The masked wind components and wave-Doppler array.

A pixel is invalidated if any of the supplied costs exceeds the threshold.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`mask_invalid_retrieval`](stereoid.oceans.inversion.retrieval_tools.mask_invalid_retrieval)

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) — Retrieve wind vectors and wave Doppler from L1 observations and a GMF.

<details><summary>Show source</summary>

```python
def mask_invalid_retrieval(
    w_u, 
    w_v,
    wave_dop, 
    j1a,
    j1b,
    j1d0, 
    threshold_j,
):
    """Set retrievals with excessive observation or prior costs to NaN.

    Parameters
    ----------
    w_u, w_v, wave_dop : numpy.ndarray
        Retrieved wind components and modeled wave Doppler to mask in place.
    j1a, j1b, j1d0 : numpy.ndarray
        NRCS, MACS, and prior cost arrays.
    threshold_j : float
        Maximum allowed cost for retaining a retrieval.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray]
        The masked wind components and wave-Doppler array.

    A pixel is invalidated if any of the supplied costs exceeds the threshold.
    """
        
    w_u[np.where(j1a > threshold_j)] = np.nan
    w_v[np.where(j1a > threshold_j)] = np.nan
    wave_dop[np.where(j1a > threshold_j)] = np.nan
    
    w_u[np.where(j1b > threshold_j)] = np.nan
    w_v[np.where(j1b > threshold_j)] = np.nan
    wave_dop[np.where(j1b > threshold_j)] = np.nan
    
    w_u[np.where(j1d0 > threshold_j)] = np.nan
    w_v[np.where(j1d0 > threshold_j)] = np.nan
    wave_dop[np.where(j1d0 > threshold_j)] = np.nan
    
    return w_u, w_v, wave_dop
```

</details>
