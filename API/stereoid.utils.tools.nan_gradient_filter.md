[API](API) / [stereoid.utils.tools](stereoid.utils.tools)

*function* · **Workflows:** Inversion

```python
def nan_gradient_filter(data, sigma, dx=1.0, dy=1.0, keep_nans=True)
```

Defined in [`stereoid/utils/tools.py`, line 300](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py#L300)

Estimate the gradient of noisy data that may contain NaNs.

Fits a plane to each pixel's Gaussian-weighted neighbourhood by least squares, using only finite samples. Away from NaNs this is the derivative-of-Gaussian filter normalized as in `drama.utils.filtering.GradientFilter`, i.e. kernel `w*x / sum(w*x**2)`. Near NaNs and edges the joint x/y fit keeps the estimate unbiased for linear trends, which smoothing followed by differencing does not.

#### Parameters

- **data** (numpy.ndarray): 2D input array (axis 0 = y, axis 1 = x) that may contain NaNs.
- **sigma** (float or sequence[float]): ```
  Gaussian standard deviation in pixels, scalar or (sigma_y, sigma_x).
  ``GradientFilter(res_x=res)`` corresponds to ``sigma = res / (2 * dx)``.
  ```
- **dx, dy** (float, default=1.0): Sample spacing along axis 1 and axis 0.
- **keep_nans** (bool, default=True): Set the output to NaN where the input is NaN.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray]**: `(grad_x, grad_y)` in data units per unit of `dx`/`dy`. NaN where the neighbourhood has too few finite samples to fit a plane.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`estimate_tsc_gradients`](stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients) → [`nan_gradient_filter`](stereoid.utils.tools.nan_gradient_filter)

## Calls

- [`stereoid.utils.tools.nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) — Apply Gaussian smoothing without treating missing values as zeros.

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients`](stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients) — Estimate vorticity and divergence of the surface current.

<details><summary>Show source</summary>

```python
def nan_gradient_filter(data, sigma, dx=1.0, dy=1.0, keep_nans=True):
    """Estimate the gradient of noisy data that may contain NaNs.

    Fits a plane to each pixel's Gaussian-weighted neighbourhood by least
    squares, using only finite samples. Away from NaNs this is the
    derivative-of-Gaussian filter normalized as in
    ``drama.utils.filtering.GradientFilter``, i.e. kernel ``w*x / sum(w*x**2)``.
    Near NaNs and edges the joint x/y fit keeps the estimate unbiased for
    linear trends, which smoothing followed by differencing does not.

    Parameters
    ----------
    data : numpy.ndarray
        2D input array (axis 0 = y, axis 1 = x) that may contain NaNs.
    sigma : float or sequence[float]
        Gaussian standard deviation in pixels, scalar or (sigma_y, sigma_x).
        ``GradientFilter(res_x=res)`` corresponds to ``sigma = res / (2 * dx)``.
    dx, dy : float, default=1.0
        Sample spacing along axis 1 and axis 0.
    keep_nans : bool, default=True
        Set the output to NaN where the input is NaN.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray]
        ``(grad_x, grad_y)`` in data units per unit of ``dx``/``dy``. NaN where
        the neighbourhood has too few finite samples to fit a plane.
    """
    finite = np.isfinite(data)
    ny, nx = data.shape
    # Centred pixel coordinates keep the moment differences well conditioned
    x = np.broadcast_to(np.arange(nx) - nx / 2, data.shape).astype(float)
    y = np.broadcast_to((np.arange(ny) - ny / 2)[:, None], data.shape).astype(float)
    x[~finite] = np.nan
    y[~finite] = np.nan

    def mean(a):
        return nan_gaussian_filter(a, sigma)

    m_f, m_x, m_y = mean(data), mean(x), mean(y)
    c_xx = mean(x * x) - m_x**2
    c_yy = mean(y * y) - m_y**2
    c_xy = mean(x * y) - m_x * m_y
    c_fx = mean(data * x) - m_f * m_x
    c_fy = mean(data * y) - m_f * m_y

    det = c_xx * c_yy - c_xy**2
    with np.errstate(invalid='ignore', divide='ignore'):
        grad_x = (c_yy * c_fx - c_xy * c_fy) / det / dx
        grad_y = (c_xx * c_fy - c_xy * c_fx) / det / dy
    # Degenerate fits: all valid samples (nearly) on one line or point
    bad = ~(det > 1e-6 * c_xx * c_yy)
    grad_x[bad] = np.nan
    grad_y[bad] = np.nan

    if keep_nans:
        grad_x[~finite] = np.nan
        grad_y[~finite] = np.nan

    return grad_x, grad_y
```

</details>
