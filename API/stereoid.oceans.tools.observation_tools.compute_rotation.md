[API](API) / [stereoid.oceans.tools.observation_tools](stereoid.oceans.tools.observation_tools)

*function* · **Workflows:** Forward model

```python
def compute_rotation(alpha_rot: float, ws: dict) -> Tuple[np.ndarray, np.ndarray]
```

Defined in [`stereoid/oceans/tools/observation_tools.py`, line 132](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/tools/observation_tools.py#L132)

Rotate a Cartesian wavenumber grid.

#### Parameters

- **alpha_rot** (float): Rotation angle in radians.
- **ws** (dict): Wavenumber grid with `k_x` and `k_y` arrays.

#### Returns

- **xy** (numpy.ndarray): Original grid points, shape `(n, 2)`.
- **uv** (numpy.ndarray): Rotated grid points, shape `(n, 2)`.

The outputs are used with [`interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights) to resample a spectrum onto the rotated grid.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`rotation_cutoff`](stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff) → [`compute_rotation`](stereoid.oceans.tools.observation_tools.compute_rotation)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff`](stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff) — Precompute interpolation weights for rotating a spectrum into the bistatic frame.

<details><summary>Show source</summary>

```python
def compute_rotation(alpha_rot: float, ws: dict
                     ) -> Tuple[np.ndarray, np.ndarray]:
    """Rotate a Cartesian wavenumber grid.

    Parameters
    ----------
    alpha_rot : float
        Rotation angle in radians.
    ws : dict
        Wavenumber grid with ``k_x`` and ``k_y`` arrays.

    Returns
    -------
    xy : numpy.ndarray
        Original grid points, shape ``(n, 2)``.
    uv : numpy.ndarray
        Rotated grid points, shape ``(n, 2)``.

    The outputs are used with ``interp_weights`` to resample a spectrum onto
    the rotated grid.
    """
    # rotations with alpha_rot in radians
    kx_h = ws["k_x"] * np.cos(alpha_rot) + ws["k_y"] * np.sin(alpha_rot)
    ky_h = ws["k_y"] * np.cos(alpha_rot) - ws["k_x"] * np.sin(alpha_rot)
    xy = np.column_stack((ws["k_x"].flatten(), ws["k_y"].flatten()))
    uv = np.column_stack((kx_h.flatten(), ky_h.flatten()))
    return xy, uv
```

</details>
