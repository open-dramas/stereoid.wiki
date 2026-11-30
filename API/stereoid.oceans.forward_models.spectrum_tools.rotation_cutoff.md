[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*function* · **Workflows:** Forward model

```python
def rotation_cutoff(HX_angles, wn_grid)
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 234](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L234)

Precompute interpolation weights for rotating a spectrum into the bistatic frame.

#### Parameters

- **HX_angles** (ObsGeoAngles): Companion observation angles (`inc_m`, `inc_b`, `bist_ang`) in radians.
- **wn_grid** (dict): Cartesian wavenumber grid with `k_x` and `k_y`.

#### Returns

- **vtx** (numpy.ndarray): Vertex indices of the enclosing Delaunay triangles.
- **wts** (numpy.ndarray): Barycentric interpolation weights.

The rotation angle is that of the monostatic-equivalent frame of the bistatic geometry. Use the outputs with [`wrappers.interpolate`](stereoid.oceans.forward_models.wrappers.interpolate).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`rotation_cutoff`](stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff)

## Calls

- [`stereoid.oceans.forward_models.wrappers.interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights) — Compute barycentric weights for repeated linear interpolation.
- [`stereoid.oceans.tools.observation_tools.compute_rotation`](stereoid.oceans.tools.observation_tools.compute_rotation) — Rotate a Cartesian wavenumber grid.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def rotation_cutoff(HX_angles, wn_grid):
    """Precompute interpolation weights for rotating a spectrum into the bistatic frame.

    Parameters
    ----------
    HX_angles : ObsGeoAngles
        Companion observation angles (``inc_m``, ``inc_b``, ``bist_ang``) in
        radians.
    wn_grid : dict
        Cartesian wavenumber grid with ``k_x`` and ``k_y``.

    Returns
    -------
    vtx : numpy.ndarray
        Vertex indices of the enclosing Delaunay triangles.
    wts : numpy.ndarray
        Barycentric interpolation weights.

    The rotation angle is that of the monostatic-equivalent frame of the
    bistatic geometry. Use the outputs with ``wrappers.interpolate``.
    """
    alpha_rot   = np.arctan2(np.sin(HX_angles.bist_ang) * np.sin(HX_angles.inc_b),
                             np.sin(HX_angles.inc_m) + np.cos(HX_angles.bist_ang) * np.sin(HX_angles.inc_b))
    
    xy, uv      = obs_tools.compute_rotation(alpha_rot, wn_grid)
    vtx, wts    = griddata_step1(xy, uv)
    return vtx, wts
```

</details>
