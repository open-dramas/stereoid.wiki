[API](API) / [stereoid.oceans.forward_models.wrappers](stereoid.oceans.forward_models.wrappers)

*function* · **Workflows:** Forward model

```python
def interpolate(values, vtx, wts)
```

Defined in [`stereoid/oceans/forward_models/wrappers.py`, line 573](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/wrappers.py#L573)

Interpolate values with precomputed barycentric weights.

#### Parameters

- **values** (numpy.ndarray): Flattened values at the source points.
- **vtx** (numpy.ndarray): Vertex indices from [`interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights).
- **wts** (numpy.ndarray): Weights from [`interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights).

#### Returns

- **numpy.ndarray**: Interpolated values at the target points; targets outside the convex hull of the source points are not valid.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) → [`interpolate`](stereoid.oceans.forward_models.wrappers.interpolate)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) — Compute the azimuth cut-off and MACS from a long-wave spectrum.
- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.

<details><summary>Show source</summary>

```python
def interpolate(values, vtx, wts):
    """Interpolate values with precomputed barycentric weights.

    Parameters
    ----------
    values : numpy.ndarray
        Flattened values at the source points.
    vtx : numpy.ndarray
        Vertex indices from ``interp_weights``.
    wts : numpy.ndarray
        Weights from ``interp_weights``.

    Returns
    -------
    numpy.ndarray
        Interpolated values at the target points; targets outside the convex
        hull of the source points are not valid.
    """
    return np.einsum('nj,nj->n', np.take(values, vtx), wts)
```

</details>
