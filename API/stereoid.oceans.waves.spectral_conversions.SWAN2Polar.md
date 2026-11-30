[API](API) / [stereoid.oceans.waves.spectral_conversions](stereoid.oceans.waves.spectral_conversions)

*function* · **Workflows:** Forward model

```python
def SWAN2Polar(E, f_s, phi_s, k, phi)
```

Defined in [`stereoid/oceans/waves/spectral_conversions.py`, line 122](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/spectral_conversions.py#L122)

#### Parameters

- **E**: SWAN wave spectrum read with the wavespectra package
- **f_s**: frequency vector (1D) of SWAN wave spectrum
- **phi_s**: direction vector (1D) of SWAN wave spectrum (converted from Nautical to Cartesian convention)
- **k**: wave number vector (1D) for interpolation
- **phi**: direction vector (1D) for interpolation (radians)

#### Returns

- **S**: polar spectrum normalized such that Hs=4*sqrt(int int S k dphi dk)

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`SWAN2Polar`](stereoid.oceans.waves.spectral_conversions.SWAN2Polar)

## Calls

- [`stereoid.oceans.waves.spectral_conversions._extrapolate_tail`](stereoid.oceans.waves.spectral_conversions._extrapolate_tail) — Extend a polar spectrum beyond its resolved wavenumbers with a power-law tail.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.

<details><summary>Show source</summary>

```python
def SWAN2Polar( E, f_s, phi_s, k, phi ):
    """

    Parameters
    ----------
    E: SWAN wave spectrum read with the wavespectra package
    f_s: frequency vector (1D) of SWAN wave spectrum
    phi_s: direction vector (1D) of SWAN wave spectrum (converted from Nautical to Cartesian convention)
    k: wave number vector (1D) for interpolation
    phi: direction vector (1D) for interpolation (radians)

    Returns
    -------
    S: polar spectrum normalized such that Hs=4*sqrt(int int S k dphi dk)
    """

    # to radians
    #dphi = np.absolute( phi_s[ 1 ] - phi_s[ 0 ] )
    phi_s = np.deg2rad( phi_s )

    # we do the interpolation on Cartesian coordinates
    # compute wave numbers for SWAN
    g = 9.81
    omega_s = 2 * np.pi * f_s
    k_s = omega_s ** 2 / g
    kx_s = np.outer( k_s, np.cos( phi_s ) )
    ky_s = np.outer( k_s, np.sin( phi_s ) )

    # compute wave numbers for the interpolation grid
    k, phi = np.meshgrid(k, phi)
    kx = k * np.cos(phi)
    ky = k * np.sin(phi)

    # df
    df = np.reshape( np.gradient( f_s ), [ len( f_s ), 1 ] )
    #df = np.outer( df, np.ones( (len( phi_s ), 1) ) )

    # regridding to Cartesian
    E_int = griddata( (kx_s.ravel(), ky_s.ravel()), E.ravel(), (kx.ravel(), ky.ravel()) )
    E_int = np.reshape( E_int, (k.shape) )

    # rescaling (the wave height, i.e. spectral energy, should be the same)
    # Frechot 2006 Realistic simulation of ocean surface using wave spectra.
    k = np.sqrt( kx ** 2 + ky ** 2 )
    I = np.logical_and( E_int == E_int, k != 0 )
    sc = 1 / (2 * k) * np.sqrt( g / k ) * 180 / np.pi / (2 * np.pi)
    S = np.where( I, E_int * sc, 0 )

    # smoothly extend the tail beyond the model's resolved wavenumber range
    # instead of the hard zero left by griddata's NaN fill, to avoid a
    # discontinuity in the curvature spectrum at the long/short-wave merge
    k_resolved_max = np.max(k_s)
    S = _extrapolate_tail(S, k, k_resolved_max)

    return S
```

</details>
