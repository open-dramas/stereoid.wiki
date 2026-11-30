[API](API) / [stereoid.utils.tools](stereoid.utils.tools)

*function* · **Workflows:** Inversion

```python
def nan_tv_gradient(data, weight=2.0, dx=1.0, dy=1.0, keep_nans=True, return_denoised=False)
```

Defined in [`stereoid/utils/tools.py`, line 361](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py#L361)

Estimate the gradient of noisy data after total-variation denoising.

Unlike Gaussian smoothing, total-variation (Chambolle) denoising removes noise while keeping sharp jumps, so fronts stay narrow. NaNs are filled with their nearest finite neighbour before denoising, so masked areas such as land do not introduce artificial edges.

#### Parameters

- **data** (numpy.ndarray): 2D input array (axis 0 = y, axis 1 = x) that may contain NaNs.
- **weight** (float, default=2.0): Denoising strength, relative to the standard deviation of the finite data. Larger values remove more noise and give more piecewise-constant fields. For noisy L2 currents values of 1-4 work best.
- **dx, dy** (float, default=1.0): Sample spacing along axis 1 and axis 0.
- **keep_nans** (bool, default=True): Set the output to NaN where the input is NaN.
- **return_denoised** (bool, default=False): Also return the denoised field.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray] or tuple of three numpy.ndarray**: `(grad_x, grad_y)` in data units per unit of `dx`/`dy`, followed by the denoised field if `return_denoised` is True.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`estimate_tsc_gradients`](stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients) → [`nan_tv_gradient`](stereoid.utils.tools.nan_tv_gradient)

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients`](stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients) — Estimate vorticity and divergence of the surface current.

<details><summary>Show source</summary>

```python
def nan_tv_gradient(data, weight=2.0, dx=1.0, dy=1.0, keep_nans=True, return_denoised=False):
    """Estimate the gradient of noisy data after total-variation denoising.

    Unlike Gaussian smoothing, total-variation (Chambolle) denoising removes
    noise while keeping sharp jumps, so fronts stay narrow. NaNs are filled
    with their nearest finite neighbour before denoising, so masked areas
    such as land do not introduce artificial edges.

    Parameters
    ----------
    data : numpy.ndarray
        2D input array (axis 0 = y, axis 1 = x) that may contain NaNs.
    weight : float, default=2.0
        Denoising strength, relative to the standard deviation of the finite
        data. Larger values remove more noise and give more piecewise-constant
        fields. For noisy L2 currents values of 1-4 work best.
    dx, dy : float, default=1.0
        Sample spacing along axis 1 and axis 0.
    keep_nans : bool, default=True
        Set the output to NaN where the input is NaN.
    return_denoised : bool, default=False
        Also return the denoised field.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray] or tuple of three numpy.ndarray
        ``(grad_x, grad_y)`` in data units per unit of ``dx``/``dy``, followed
        by the denoised field if ``return_denoised`` is True.
    """
    from scipy.ndimage import distance_transform_edt
    from skimage.restoration import denoise_tv_chambolle

    finite = np.isfinite(data)
    if not finite.any():
        nans = np.full(data.shape, np.nan)
        return (nans, nans.copy(), nans.copy()) if return_denoised else (nans, nans.copy())

    # Fill NaNs with the nearest finite value
    idx = distance_transform_edt(~finite, return_distances=False, return_indices=True)
    filled = data[tuple(idx)]

    # Normalize so that weight does not depend on the data units
    mu = np.mean(filled[finite])
    std = np.std(filled[finite])
    if std == 0:
        std = 1.0
    denoised = denoise_tv_chambolle((filled - mu) / std, weight=weight) * std + mu

    grad_y, grad_x = np.gradient(denoised, dy, dx)

    if keep_nans:
        denoised[~finite] = np.nan
        grad_x[~finite] = np.nan
        grad_y[~finite] = np.nan

    # if return_denoised:
    #     return grad_x, grad_y, denoised
    return grad_x, grad_y
```

</details>
