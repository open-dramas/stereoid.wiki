[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def retrieve_tsc(l1, wave_dop, obs_geo, par, cov_geo=None)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 686](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L686)

Estimate surface currents from Doppler residuals.

#### Parameters

- **l1** (xarray.Dataset): L1 Doppler observations with satellite and polarization coordinates.
- **wave_dop** (numpy.ndarray): Retrieved wave-only Doppler prediction.
- **obs_geo** (ObsGeoTrio): Sentinel-1 and companion observation geometries.
- **par** (drama.io.cfg.ConfigFile): Configuration providing radar frequency, polarization, and Doppler uncertainty.
- **cov_geo** (numpy.ndarray, optional): Optional geometry-error covariance added to the measurement covariance.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray]**: Current components in metres per second in the SAR coordinate system.

The function subtracts wave Doppler from observations and solves the geometry-weighted linear system for the two current components.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_tsc`](stereoid.oceans.inversion.retrieval_tools.retrieve_tsc)

## Called by

- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def retrieve_tsc(l1, wave_dop, obs_geo, par, cov_geo=None):
    """Estimate surface currents from Doppler residuals.

    Parameters
    ----------
    l1 : xarray.Dataset
        L1 Doppler observations with satellite and polarization coordinates.
    wave_dop : numpy.ndarray
        Retrieved wave-only Doppler prediction.
    obs_geo : ObsGeoTrio
        Sentinel-1 and companion observation geometries.
    par : drama.io.cfg.ConfigFile
        Configuration providing radar frequency, polarization, and Doppler
        uncertainty.
    cov_geo : numpy.ndarray, optional
        Optional geometry-error covariance added to the measurement covariance.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray]
        Current components in metres per second in the SAR coordinate system.

    The function subtracts wave Doppler from observations and solves the
    geometry-weighted linear system for the two current components.
    """

    # Constants
    f0          = getattr(par,'f0')
    wl          = cnst.c / f0
    sigma_dop   = getattr(par,'sigma_dop')
    pol         = getattr(par,'pol')
    if pol == 'dual':
        pol = 'M'

    # Obs geo
    inc_m       = obs_geo.sentinel1.inc_m
    inc_b_a     = obs_geo.concordia.inc_b
    bist_ang_a  = obs_geo.concordia.bist_ang
    inc_b_b     = obs_geo.discordia.inc_b
    bist_ang_b  = obs_geo.discordia.bist_ang

    # Observation matrix
    A = np.zeros(inc_m.shape + (3, 2))

    # Monostatic
    A[..., 0, 0] = (-2/wl * np.sin(inc_m))

    # Harmony A
    A[..., 1, 0] = (-1/wl * (np.sin(inc_m) + np.sin(inc_b_a) * np.cos(bist_ang_a)))
    A[..., 1, 1] = ( 1/wl * np.sin(inc_b_a) * np.sin(bist_ang_a))

    # Harmony B
    A[..., 2, 0] = (-1/wl * (np.sin(inc_m) + np.sin(inc_b_b) * np.cos(bist_ang_b)))
    A[..., 2, 1] = ( 1/wl * np.sin(inc_b_b) * np.sin(bist_ang_b))

    # Residual Doppler
    d_dop = l1['dop'].sel(pol=pol).values - wave_dop

    # Inversion
    if getattr(par,'pol') == 'dual':
        # Remove the sentinel-1 elements 
        A           = A[...,1:,:]
        d_dop       = d_dop[:,:,1:]
        B           = np.linalg.pinv(A)
        
    elif sigma_dop is not None:
        cov = np.zeros(d_dop.shape + (3,))
        idx = np.arange(3)
        cov[..., idx, idx] = sigma_dop**2

        if cov_geo is not None:
            cov += cov_geo

        W           = np.linalg.inv(cov)
        AtW         = np.einsum("...ji,...jk->...ik", A, W)
        AtWA        = np.einsum("...ij,...jk->...ik", AtW, A)
        AtWA_inv    = np.linalg.inv(AtWA)
        B           = np.einsum("...ij,...jk->...ik", AtWA_inv, AtW)

    else:
        B           = np.linalg.pinv(A)

    # TSC estimate
    tsc = np.einsum("...ij,...j->...i", B, d_dop)

    return tsc[:,:,0], tsc[:,:,1]
```

</details>
