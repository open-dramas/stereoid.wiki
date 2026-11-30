[API](API) / [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

*function* · **Workflows:** Forward model

```python
def integral_wb_polar(B, k_wb, C, beta, k_inv, k, dk, dphi)
```

Defined in [`stereoid/oceans/waves/wave_spectra.py`, line 595](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py#L595)

Compute the wave-breaking energy term on a polar wavenumber grid.

#### Parameters

- **B** (numpy.ndarray): Saturation spectrum.
- **k_wb** (float): Upper wavenumber of the waves that contribute to breaking.
- **C** (numpy.ndarray): Phase speed.
- **beta** (numpy.ndarray): Wind-growth rate.
- **k_inv** (numpy.ndarray): Inverse wavenumber (zero where `k = 0`).
- **k, dk, dphi** (numpy.ndarray): Wavenumber, wavenumber spacing and direction spacing of the grid.

#### Returns

- **numpy.ndarray**: Wave-breaking source term `Q_wb`.

The integral of Kudryavtsev et al. (2003, eq. 16, A2) is evaluated for 20 upper limits, smoothed with a 5th-order polynomial, and evaluated at each grid wavenumber. It is constant above `10 * k_wb`.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) → [`integral_wb_polar`](stereoid.oceans.waves.wave_spectra.integral_wb_polar)

## Calls

- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.

## Called by

- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.

<details><summary>Show source</summary>

```python
def integral_wb_polar(B, k_wb, C, beta, k_inv, k, dk, dphi):
    """Compute the wave-breaking energy term on a polar wavenumber grid.

    Parameters
    ----------
    B : numpy.ndarray
        Saturation spectrum.
    k_wb : float
        Upper wavenumber of the waves that contribute to breaking.
    C : numpy.ndarray
        Phase speed.
    beta : numpy.ndarray
        Wind-growth rate.
    k_inv : numpy.ndarray
        Inverse wavenumber (zero where ``k = 0``).
    k, dk, dphi : numpy.ndarray
        Wavenumber, wavenumber spacing and direction spacing of the grid.

    Returns
    -------
    numpy.ndarray
        Wave-breaking source term ``Q_wb``.

    The integral of Kudryavtsev et al. (2003, eq. 16, A2) is evaluated for 20
    upper limits, smoothed with a 5th-order polynomial, and evaluated at each
    grid wavenumber. It is constant above ``10 * k_wb``.
    """
    # let's evaluate the integral in the relevant range
    # in this interval the integral varies
    k_int = np.linspace(np.min(k[k > 0]) * 10, k_wb * 10, 20, endpoint=True)
    k_m = k_int / 10  # for each k_int a limit for the integral

    # integrals for each k_int and fit it
    integ = np.zeros(len(k_int))
    for i in range(0, len(k_int)):
        I = np.logical_and(k > 0, k < k_m[i])
        # this function is a combination of eq. 16 and A2
        # (replace Lambda by beta*B*k_inv, the alpha will be captured later in the c_b_w)
        integ[i] = np.sum(C[I] * beta[I] * B[I] * k_inv[I] * dk[I] * dphi[I])
    poly = np.polyfit(k_int, integ, 5) # to smooth the discrete nature

    # for each k in the Cartesian system kx, ky, we need the integral
    # above k_wb*10 the integral is constant
    I = np.logical_and(k > 0, k < k_wb)
    integ_2D = np.where(k > k_wb * 10, np.sum(C[I] * beta[I] * B[I] * k_inv[I] * dk[I] * dphi[I]), 0)

    # below k_wb*10 it varies
    I = np.logical_and(k > 0, k <= k_wb * 10)
    integ_2D[I] = np.polyval(poly, k[I])

    # energy
    Q_wb = np.where(k > 0, co.c_b_w * C ** -1 * integ_2D, 0)

    return Q_wb
```

</details>
