[API](API) / [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

*function* · **Workflows:** Forward model

```python
def SAR_spec_bist(rho_II, rho_yy, rho_xx, rho_Iy, rho_yI, rho_Ix, rho_xI, rho_xy, rho_yx, kx, ky, al=1, be=0, we=1, ord=4)
```

Defined in [`stereoid/oceans/forward_models/SAR_spectra.py`, line 1205](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/SAR_spectra.py#L1205)

Compute a SAR image spectrum from the bistatic covariance functions.

#### Parameters

- **rho_II, rho_yy, rho_xx** (numpy.ndarray): Auto-covariance functions of the RAR intensity and of the along-track (y) and cross-track (x) velocity-bunching displacements.
- **rho_Iy, rho_yI, rho_Ix, rho_xI, rho_xy, rho_yx** (numpy.ndarray): Cross-covariance functions between intensity and displacements.
- **kx, ky** (numpy.ndarray): 2-D cross- and along-track wavenumber grids in rad/m.
- **al** (float, default=1): Inflation factor of the azimuth cut-off.
- **be** (float, default=0): Additive term of the azimuth cut-off.
- **we** (float, default=1): Weight of the RAR intensity term.
- **ord** (int, default=4): Order of the series expansion of the non-linear mapping.

#### Returns

- **numpy.ndarray**: Complex SAR image spectrum on the `kx`, `ky` grid.

The non-linear spectral mapping (Krogstad et al., 1994; Engen and Johnsen, 1995) is evaluated with a truncated Taylor expansion of the displacement terms, so each term needs only one FFT.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) → [`SAR_spec_bist`](stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) — Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum.

<details><summary>Show source</summary>

```python
def SAR_spec_bist(rho_II, rho_yy, rho_xx, rho_Iy, rho_yI, rho_Ix, rho_xI,
                  rho_xy, rho_yx, kx, ky, al=1, be=0,
                  we=1, ord=4):
    """Compute a SAR image spectrum from the bistatic covariance functions.

    Parameters
    ----------
    rho_II, rho_yy, rho_xx : numpy.ndarray
        Auto-covariance functions of the RAR intensity and of the along-track
        (y) and cross-track (x) velocity-bunching displacements.
    rho_Iy, rho_yI, rho_Ix, rho_xI, rho_xy, rho_yx : numpy.ndarray
        Cross-covariance functions between intensity and displacements.
    kx, ky : numpy.ndarray
        2-D cross- and along-track wavenumber grids in rad/m.
    al : float, default=1
        Inflation factor of the azimuth cut-off.
    be : float, default=0
        Additive term of the azimuth cut-off.
    we : float, default=1
        Weight of the RAR intensity term.
    ord : int, default=4
        Order of the series expansion of the non-linear mapping.

    Returns
    -------
    numpy.ndarray
        Complex SAR image spectrum on the ``kx``, ``ky`` grid.

    The non-linear spectral mapping (Krogstad et al., 1994; Engen and Johnsen,
    1995) is evaluated with a truncated Taylor expansion of the displacement
    terms, so each term needs only one FFT.
    """
    # rho_ab: (co)variance functions
    # kx, ky: 2D waveform grid (cross and along)
    # al: cut-off inflation parameter
    # be: cut-off inflation parameter
    # we: weight of RAR
    # ord: length of expansion

    # dx and dy
    dkx = kx[0, 1] - kx[0, 0]
    dx = 2 * np.pi / dkx / len(kx[0, :])
    dky = ky[1, 0] - ky[0, 0]
    dy = 2 * np.pi / dky / len(ky[:, 0])

    # faster version (using an expansion)
    S2 = np.zeros(kx.shape, dtype=complex)
    for m in range(0, ord):
        xfac = (kx ** 2) ** m / math.factorial(m)
        for n in range(0, ord):
            yfac = (ky ** 2) ** n / math.factorial(n)
            for o in range(0, ord):
                xy_fac = (ky * kx) ** o / math.factorial(o)

                if o + n + m < ord:
                    dS = xfac * yfac * xy_fac * np.fft.fft2(
                        rho_xx ** m * rho_yy ** n * (rho_yx + rho_xy) ** o * (1 + rho_II * we))
                    S2 = S2 + dS

    S2 = np.exp(-kx ** 2 * (rho_xx[0, 0] * al + be) - ky ** 2 * (rho_yy[0, 0] * al + be) - ky * kx * (
            rho_yx[0, 0] * al + rho_xy[0, 0] * al + 2 * be)) * S2 * dx * dy

    # normalization
    S2 = S2 / (2 * np.pi) ** 2

    # '''

    ## I will keep this part in for cross-checking!!
    # it is necessary to do a non-linear mapping, so for each ky
    # (if you include range bunching each kx also) compute
    # the Fourier transform of G and select the row belonging to ky for the
    # spectrum
    '''
    # auxiliary
    # mu_xx = rho_xx - rho_xx[ 0, 0 ] * al - be
    # mu_yy = rho_yy - rho_yy[ 0, 0 ] * al - be
    # mu_xy = rho_xy - rho_xy[ 0, 0 ] * al - be
    # mu_yx = rho_yx - rho_yx[ 0, 0 ] * al - be

    # scene size divided by the number of samples
    # x = np.arange( 0, len( kx ) * dx, dx )
    # x = x.reshape( 1, len( kx ) )
    # scene size divided by the number of samples
    # y = np.arange( 0, len( ky ) * dy, dy )
    # y = y.reshape( len( ky ), 1 )

    import time
    start=time.time()
    S = np.zeros( kx.shape, dtype = complex )
    for i in range( 0, len( ky[ :, 0 ] ) ):
        for j in range( 0, len( kx[ 0, : ] ) ):
            # this will be equation 9 in Krogstad et al. (1994) excl. the I0-term or equation 31 in Engen and Johnsen (1995)
            if np.absolute( kx[ i, j ] ) < max_k and np.absolute( ky[ i, j ] ) < max_k:
                G = np.exp(
                    ky[ i, j ] ** 2 * mu_yy + kx[ i, j ] ** 2 * mu_xx + ky[ i, j ] * kx[ i, j ] * (mu_xy + mu_yx) ) * \
                    (1 + we * rho_II)  # + \
                # 1j * ky[i, j] * (rho_Iy - rho_yI) + \
                # ky[i, j] ** 2 * (rho_Iy- rho_Iy[0, 0] ) * (rho_yI - rho_yI[0, 0] ) + \
                # 1j * kx[i, j] * (rho_Ix - rho_xI) +\
                # kx[i, j] ** 2 * (rho_Ix - rho_Ix[0, 0]) * (rho_xI - rho_xI[0, 0]) + \
                # kx[i, j] * ky[i, j] * (rho_Ix - rho_Ix[0, 0]) * (rho_yI - rho_yI[0, 0]) + \
                # kx[i, j] * ky[i, j] * (rho_Iy - rho_Iy[0, 0]) * (rho_xI - rho_xI[0, 0]) )
                # FIXME: if you take the full spectral description also take into account weight

                DFT = np.outer( np.exp( -1j * ky[ i, j ] * y ), np.exp( -1j * kx[ i, j ] * x ) )
                S[ i, j ] = np.sum( G * DFT ) * dx * dy

    print( time.time() - start )
    # faster version
    from matplotlib import pyplot as plt
    from matplotlib.colors import LogNorm
    '''

    return S2
```

</details>
