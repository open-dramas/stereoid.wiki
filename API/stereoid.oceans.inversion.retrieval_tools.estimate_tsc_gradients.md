[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def estimate_tsc_gradients(tsc, latitude, par=None, dx=1000.0, dy=1000.0, weight=(1, 2), f_type='tv')
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 987](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L987)

Estimate vorticity and divergence of the surface current.

#### Parameters

- **tsc** (numpy.ndarray): Surface current on `(az, grg, 2)` in metres per second; the last axis holds the ground-range (`u`) and azimuth (`v`) components.
- **latitude** (numpy.ndarray): Latitude in degrees on `(az, grg)`.
- **par** (drama.io.cfg.ConfigFile, optional): Settings providing `l1_resolution`, `sigma_tsc_grad` and `filt_tsc_grad`. If given, they replace `dx`, `dy`, `weight` and `f_type`.
- **dx, dy** (float, default=1e3): Grid spacing in ground range and azimuth, in metres.
- **weight** (tuple of float, default=(1, 2)): Filter strength for the `u` and `v` components: the Gaussian sigma or the total-variation weight.
- **f_type** (str, default='tv'): `'gaussian'` or `'tv'` (total variation).

#### Returns

- **vorticity, divergence** (numpy.ndarray): Fields normalized by the Coriolis frequency, NaN where the current is not finite.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`estimate_tsc_gradients`](stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients)

## Calls

- [`stereoid.utils.tools.nan_gradient_filter`](stereoid.utils.tools.nan_gradient_filter) — Estimate the gradient of noisy data that may contain NaNs.
- [`stereoid.utils.tools.nan_tv_gradient`](stereoid.utils.tools.nan_tv_gradient) — Estimate the gradient of noisy data after total-variation denoising.

## Called by

- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.
- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.

<details><summary>Show source</summary>

```python
def estimate_tsc_gradients(tsc, latitude, par=None, dx=1e3, dy=1e3, weight=(1,2), f_type='tv'):
    """Estimate vorticity and divergence of the surface current.

    Parameters
    ----------
    tsc : numpy.ndarray
        Surface current on ``(az, grg, 2)`` in metres per second; the last axis
        holds the ground-range (``u``) and azimuth (``v``) components.
    latitude : numpy.ndarray
        Latitude in degrees on ``(az, grg)``.
    par : drama.io.cfg.ConfigFile, optional
        Settings providing ``l1_resolution``, ``sigma_tsc_grad`` and
        ``filt_tsc_grad``. If given, they replace ``dx``, ``dy``, ``weight`` and
        ``f_type``.
    dx, dy : float, default=1e3
        Grid spacing in ground range and azimuth, in metres.
    weight : tuple of float, default=(1, 2)
        Filter strength for the ``u`` and ``v`` components: the Gaussian sigma
        or the total-variation weight.
    f_type : str, default='tv'
        ``'gaussian'`` or ``'tv'`` (total variation).

    Returns
    -------
    vorticity, divergence : numpy.ndarray
        Fields normalized by the Coriolis frequency, NaN where the current is
        not finite.
    """
    
    if par is not None:
        dx      = getattr(par,'l1_resolution')
        dy      = getattr(par,'l1_resolution')
        weight  = getattr(par,'sigma_tsc_grad')
        f_type  = getattr(par,'filt_tsc_grad')

    
    # Note: u is aligned with ground range (x) and v is aligned with az (y).
    # See read_scene()
    if f_type == 'gaussian':
        dtscu_du, dtscu_dv = tools.nan_gradient_filter(tsc[...,0], sigma=weight[0], dx=dx, dy=dy, keep_nans=False)
        dtscv_du, dtscv_dv = tools.nan_gradient_filter(tsc[...,1], sigma=weight[1], dx=dx, dy=dy, keep_nans=False)
    elif f_type == 'tv':
        dtscu_du, dtscu_dv = tools.nan_tv_gradient(tsc[...,0], weight=weight[0], dx=dx, dy=dy, keep_nans=False)
        dtscv_du, dtscv_dv = tools.nan_tv_gradient(tsc[...,1], weight=weight[1], dx=dx, dy=dy, keep_nans=False)
    else:
        raise(ValueError('Invalid filter type selected'))
        
    vorticity   = dtscv_du - dtscu_dv
    divergence  = dtscu_du + dtscv_dv
    
    # The nan filter will create estimates inside the coastline; mask them out
    mask                = ~np.isfinite(tsc[...,0])
    vorticity[mask]     = np.nan
    divergence[mask]    = np.nan
    
    # Coriolis frequency 
    f_cor       = 2*7.2921e-5*np.sin(latitude*np.pi/180)
    vorticity   = vorticity/f_cor
    divergence  = divergence/f_cor
    
    return vorticity, divergence
```

</details>
