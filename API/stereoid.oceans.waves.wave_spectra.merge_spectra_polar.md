[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def merge_spectra_polar(B_lw, B_sw, k, phi, k_l)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 743](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L743)

#### Parameters

- **B_lw**: long-wave curvature
- **B_sw**: short-wave curvature
- **k**: wave number vector (1D)
- **phi**: wave direction (1D)
- **k_l**: wave number limit

#### Returns

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`merge_spectra_polar`](stereoid.oceans.waves.wave_spectra.merge_spectra_polar)

## Calls

- [`stereoid.oceans.waves.wave_spectra.phi_func`](stereoid.oceans.waves.wave_spectra.phi_func) — Return the smooth step `x**4 / (1 + x**4)`.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.

<details><summary>Show source</summary>

```python
def merge_spectra_polar(B_lw, B_sw, k, phi, k_l):
    '''

    Parameters
    ----------
    B_lw: long-wave curvature
    B_sw: short-wave curvature
    k: wave number vector (1D)
    phi: wave direction (1D)
    k_l: wave number limit

    Returns
    -------

    '''
    kgrid, phigrid = np.meshgrid(k, phi)
    f = phi_func((kgrid / k_l) ** 2)  # I want to have multiple phi-functions, this one rolls off very fast
    B = (1 - f) * B_lw + f * B_sw

    # import stereoid.oceans.visualization.wave_spectra_plot as wsplt
    # wsplt.plot_merged_spec(B,B_lw,B_sw,k,phi,f)

    # returns merged spectrum
    return B
```

</details>
