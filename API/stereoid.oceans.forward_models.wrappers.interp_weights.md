[API](API) / [stereoid.oceans.forward_models.wrappers](stereoid.oceans.forward_models.wrappers)

*function* · **Workflows:** Forward model

```python
def interp_weights(xy, uv, d=2)
```

Defined in [`stereoid/oceans/forward_models/wrappers.py`, line 546](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/wrappers.py#L546)

Compute barycentric weights for repeated linear interpolation.

#### Parameters

- **xy** (numpy.ndarray): Source points, shape `(n_points, d)`.
- **uv** (numpy.ndarray): Target points, shape `(n_targets, d)`.
- **d** (int, default=2): Number of dimensions.

#### Returns

- **vertices** (numpy.ndarray): Indices of the source points enclosing each target.
- **weights** (numpy.ndarray): Barycentric weights of those vertices.

This is the triangulation step of `scipy.interpolate.griddata`, split out so the result can be reused for many fields on the same grids.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) → [`interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) — Compute the azimuth cut-off and MACS from a long-wave spectrum.
- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff`](stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff) — Precompute interpolation weights for rotating a spectrum into the bistatic frame.

<details><summary>Show source</summary>

```python
def interp_weights(xy, uv,d=2):
    """Compute barycentric weights for repeated linear interpolation.

    Parameters
    ----------
    xy : numpy.ndarray
        Source points, shape ``(n_points, d)``.
    uv : numpy.ndarray
        Target points, shape ``(n_targets, d)``.
    d : int, default=2
        Number of dimensions.

    Returns
    -------
    vertices : numpy.ndarray
        Indices of the source points enclosing each target.
    weights : numpy.ndarray
        Barycentric weights of those vertices.

    This is the triangulation step of ``scipy.interpolate.griddata``, split out
    so the result can be reused for many fields on the same grids.
    """
    tri = Delaunay(xy)
    simplex = tri.find_simplex(uv)
    vertices = np.take(tri.simplices, simplex, axis=0)
    temp = np.take(tri.transform, simplex, axis=0)
    delta = uv - temp[:, d]
    bary = np.einsum('njk,nk->nj', temp[:, :d, :], delta)
    return vertices, np.hstack((bary, 1 - bary.sum(axis=1, keepdims=True)))
```

</details>
