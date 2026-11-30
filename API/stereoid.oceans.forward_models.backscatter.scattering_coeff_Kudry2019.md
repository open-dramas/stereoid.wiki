[API](API) / [stereoid.oceans.forward_models.backscatter](stereoid.oceans.forward_models.backscatter)

*function* · **Workflows:** Forward model

```python
def scattering_coeff_Kudry2019(theta, pol='V', eps_w=73 + 1j * 18)
```

Defined in [`stereoid/oceans/forward_models/backscatter.py`, line 656](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/backscatter.py#L656)

Return the complex Bragg scattering coefficient of Kudryavtsev et al. (2019).

#### Parameters

- **theta** (float or numpy.ndarray): Local incidence angle in radians.
- **pol** (str, default='V'): Polarization, `'V'` or `'H'`.
- **eps_w** (complex, default=73+18j): Dielectric constant of sea water.

#### Returns

- **complex or numpy.ndarray**: Scattering coefficient `G_pp` from eq. A2, without the `cos(theta)**2` factor applied in [`scattering_coeff`](stereoid.oceans.forward_models.backscatter.scattering_coeff).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) → [`backscatter_crosspol_polar`](stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar) → [`scattering_coeff_Kudry2019`](stereoid.oceans.forward_models.backscatter.scattering_coeff_Kudry2019)

## Called by

- [`stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar`](stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar) — Compute cross-polarized Bragg and breaking-wave NRCS components.

<details><summary>Show source</summary>

```python
def scattering_coeff_Kudry2019(theta, pol='V', eps_w=73 + 1j * 18):
    """Return the complex Bragg scattering coefficient of Kudryavtsev et al. (2019).

    Parameters
    ----------
    theta : float or numpy.ndarray
        Local incidence angle in radians.
    pol : str, default='V'
        Polarization, ``'V'`` or ``'H'``.
    eps_w : complex, default=73+18j
        Dielectric constant of sea water.

    Returns
    -------
    complex or numpy.ndarray
        Scattering coefficient ``G_pp`` from eq. A2, without the
        ``cos(theta)**2`` factor applied in ``scattering_coeff``.
    """
    # theta: incident angle [rad]
    # pol: polarization (H,V)
    if pol == 'V':  # scattering coefficients from Kudry et al. (2019), eq. A2 (cos(theta)**2 missing I think)
        Gpp = (eps_w - 1) * (eps_w * (1 + np.sin(theta) ** 2) - np.sin(theta) ** 2) / \
              (eps_w * np.cos(theta) + (eps_w - np.sin(theta) ** 2) ** 0.5) ** 2
    if pol == 'H':
        Gpp = (eps_w - 1) / (np.cos(theta) + (eps_w - np.sin(theta) ** 2) ** 0.5) ** 2
    return (Gpp)
```

</details>
