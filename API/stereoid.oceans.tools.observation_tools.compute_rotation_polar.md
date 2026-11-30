[API](API) / [stereoid.oceans.tools.observation_tools](stereoid.oceans.tools.observation_tools)

*function* · **Workflows:** Forward model

```python
def compute_rotation_polar(alpha_rot: float, ws: dict)
```

Defined in [`stereoid/oceans/tools/observation_tools.py`, line 161](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/tools/observation_tools.py#L161)

Rotate a polar spectrum in direction.

#### Parameters

- **alpha_rot** (float): Rotation angle in radians.
- **ws** (dict): Spectrum `S` on `(phi, k)` and direction axis `phi` in radians.

#### Returns

- **numpy.ndarray**: Spectrum interpolated at `phi - alpha_rot`.

The spectrum is tiled over three periods before linear interpolation so the rotation wraps around correctly in direction.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_rotation_polar`](stereoid.oceans.tools.observation_tools.compute_rotation_polar)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.

<details><summary>Show source</summary>

```python
def compute_rotation_polar(alpha_rot: float, ws: dict):
    """Rotate a polar spectrum in direction.

    Parameters
    ----------
    alpha_rot : float
        Rotation angle in radians.
    ws : dict
        Spectrum ``S`` on ``(phi, k)`` and direction axis ``phi`` in radians.

    Returns
    -------
    numpy.ndarray
        Spectrum interpolated at ``phi - alpha_rot``.

    The spectrum is tiled over three periods before linear interpolation so
    the rotation wraps around correctly in direction.
    """
    # angles
    S=ws['S']
    phi=ws['phi']
    phi_int=phi-alpha_rot

    # interpolation in polar coordinates is tricky due to wrapping, we will do this copying the spectrum a few times
    phi=np.append(np.append(phi-2*np.pi,phi),phi+2*np.pi)
    S=np.vstack((S,S,S))

    # interpolate all k-columns at once (avoids a Python loop + interp1d object per column,
    # this is called per-pixel so it dominated runtime)
    f = interpolate.interp1d(phi, S, axis=0)
    S_int = f(phi_int)

    return S_int
```

</details>
