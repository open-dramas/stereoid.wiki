[API](API) / [stereoid.oceans.waves.spectral_conversions](stereoid.oceans.waves.spectral_conversions)

*function* · **Workflows:** Forward model

```python
def SWAN2Cartesian(E, f_s, phi_s, kx, ky, dks)
```

Defined in [`stereoid/oceans/waves/spectral_conversions.py`, line 13](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/spectral_conversions.py#L13)

Convert a SWAN frequency-direction spectrum to a Cartesian wavenumber spectrum.

#### Parameters

- **E** (numpy.ndarray): SWAN spectrum in m^2/Hz/deg on `(frequency, direction)`.
- **f_s** (numpy.ndarray): Frequency axis in hertz.
- **phi_s** (numpy.ndarray): Direction axis in degrees.
- **kx, ky** (numpy.ndarray): Target 2-D cross- and along-track wavenumber grids in rad/m.
- **dks** (numpy.ndarray): Grid-cell area of the target grid in (rad/m)^2.

#### Returns

- **numpy.ndarray**: Wavenumber spectrum on `kx`, `ky`, zero outside the SWAN support and at `k = 0`.

Wavenumbers follow from the deep-water dispersion relation. The spectrum is interpolated to the Cartesian grid and rescaled by the Jacobian so that the total energy is conserved.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`SWAN2Cartesian`](stereoid.oceans.waves.spectral_conversions.SWAN2Cartesian)

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def SWAN2Cartesian( E, f_s, phi_s, kx, ky, dks ):
    """Convert a SWAN frequency-direction spectrum to a Cartesian wavenumber spectrum.

    Parameters
    ----------
    E : numpy.ndarray
        SWAN spectrum in m^2/Hz/deg on ``(frequency, direction)``.
    f_s : numpy.ndarray
        Frequency axis in hertz.
    phi_s : numpy.ndarray
        Direction axis in degrees.
    kx, ky : numpy.ndarray
        Target 2-D cross- and along-track wavenumber grids in rad/m.
    dks : numpy.ndarray
        Grid-cell area of the target grid in (rad/m)^2.

    Returns
    -------
    numpy.ndarray
        Wavenumber spectrum on ``kx``, ``ky``, zero outside the SWAN support
        and at ``k = 0``.

    Wavenumbers follow from the deep-water dispersion relation. The spectrum
    is interpolated to the Cartesian grid and rescaled by the Jacobian so that
    the total energy is conserved.
    """
    # E [m^2/Hz/deg]: two-dimensional wave spectrum from SWAN (in polar coordinates
    # f [Hz]: one-dimensional frequency (as output from SWAN)
    # phi [deg]: one-dimensional direction (as output from SWAN)
    # kx [rad/m]: two-dimensional cross-track wave number
    # ky [rad/m]: two-dimensional along-track wave number
    # grid cell size [(rad/m)^2]: two-dimensional grid cell size

    # to radians
    dphi = np.absolute( phi_s[ 1 ] - phi_s[ 0 ] )
    phi_s = np.deg2rad( phi_s )

    # compute wave numbers
    g = 9.81
    omega_s = 2 * np.pi * f_s
    k_s = omega_s ** 2 / g
    kx_s = np.outer( k_s, np.cos( phi_s ) )
    ky_s = np.outer( k_s, np.sin( phi_s ) )

    # df
    df = np.reshape( np.gradient( f_s ), [ len( f_s ), 1 ] )
    df = np.outer( df, np.ones( (len( phi_s ), 1) ) )

    # regridding to Cartesian
    E_int = griddata( (kx_s.ravel(), ky_s.ravel()), E.ravel(), (kx.ravel(), ky.ravel()) )
    E_int = np.reshape( E_int, (kx.shape) )

    # rescaling (the wave height, i.e. spectral energy, should be the same)
    k = np.sqrt( kx ** 2 + ky ** 2 )
    I = np.logical_and( E_int == E_int, k != 0 )
    sc = 1 / (2 * k) * np.sqrt( g / k ) * 180 / np.pi / (2 * np.pi)
    S = np.where( I, E_int * sc, 0 )

    return S
```

</details>
