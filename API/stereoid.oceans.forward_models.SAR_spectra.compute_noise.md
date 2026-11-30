[API](API) / [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

*function* · **Workflows:** Forward model

```python
def compute_noise(sigma_n)
```

Defined in [`stereoid/oceans/forward_models/SAR_spectra.py`, line 653](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/SAR_spectra.py#L653)

Draw a conjugate-symmetric complex Gaussian noise realization.

#### Parameters

- **sigma_n** (ndarray): Spectral grid of noise standard deviations from the Spectral Noise Model, unshifted (DC at `[0, 0]`).

#### Returns

- **N** (ndarray of complex): ```
  Noise realization with total standard deviation ``sigma_n``
  (``sigma_n / sqrt(2)`` in each of the real and imaginary parts).
  The kx > 0 half is mirrored and conjugated onto kx < 0, so
  ``N(-k) = conj(N(k))`` everywhere except on the kx = 0 column, which
  is left unsymmetrized. Values with ``|N| < 1e-6`` are set to zero.
  Add directly to the spectrum; no further scaling is needed.
  ```

#### Notes

The half-plane mirroring assumes an odd-sized grid along kx; an even size raises a shape mismatch.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) → [`compute_noise`](stereoid.oceans.forward_models.SAR_spectra.compute_noise)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) — Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum.

<details><summary>Show source</summary>

```python
def compute_noise(sigma_n):
    """Draw a conjugate-symmetric complex Gaussian noise realization.

    Parameters
    ----------
    sigma_n : ndarray
        Spectral grid of noise standard deviations from the Spectral Noise
        Model, unshifted (DC at ``[0, 0]``).

    Returns
    -------
    N : ndarray of complex
        Noise realization with total standard deviation ``sigma_n``
        (``sigma_n / sqrt(2)`` in each of the real and imaginary parts).
        The kx > 0 half is mirrored and conjugated onto kx < 0, so
        ``N(-k) = conj(N(k))`` everywhere except on the kx = 0 column, which
        is left unsymmetrized. Values with ``|N| < 1e-6`` are set to zero.
        Add directly to the spectrum; no further scaling is needed.

    Notes
    -----
    The half-plane mirroring assumes an odd-sized grid along kx; an even
    size raises a shape mismatch.
    """
    
    epsilon = 1e-6

    # realization of noise
    shp=sigma_n.shape
    
    # If this looks backwards to you, that's because it is! This has been fft-shifted, but the zero is at [0,0]. 
    # So we deal with it like this
    N_temp=np.fft.fftshift(sigma_n*(np.random.randn(shp[0], shp[1]) + 1j*np.random.randn(shp[0], shp[1]))/np.sqrt(2))
    N=N_temp*0.0
    
    pos = N_temp[:,int(shp[1] / 2):] # include zero
    neg = np.conj(np.flipud(np.fliplr(pos[:,1:]))) # exclude zero
    
    N[:,int(shp[1] / 2):] = pos
    N[:,0:int(shp[1] / 2)] = neg
    N[np.abs(N)<epsilon] = 0.0
    N = np.fft.ifftshift(N) # Apply the inverse shift again

    # N_temp=np.random.randn(shp[0], shp[1])
    # q1 = N_temp[1:int(shp[0] / 2), 1:int(shp[1] / 2)]
    # q3 = np.conj(np.flipud(np.fliplr(q1)))
    # q2 = N_temp[int(shp[0] / 2 + 1):, 1:int(shp[1] / 2)]
    # q4 = np.conj(np.flipud(np.fliplr(q2)))
    # N[-int(shp[0] / 2 - 1):, -int(shp[1] / 2 - 1):] = q3
    # N[1:int(shp[0] / 2), -int(shp[1] / 2 - 1):] = q4

    # # handle the 'zero axis' (kx=0 or ky=0)
    # N[0, -int(shp[1] / 2 - 1):] = np.flip(N_temp[0, 1:int(shp[1] / 2)])
    # N[-int(shp[0] / 2 - 1):, 0] = np.flip(N_temp[1:int(shp[0] / 2), 0])

    # # handle the 'Nyquist axis' (kx=max(ky) or ky=max(ky))
    # N[int(shp[0] / 2), -int(shp[1] / 2 - 1):] = np.flip(N_temp[int(shp[0] / 2), 1:int(shp[1] / 2)])
    # N[-int(shp[0] / 2 - 1):, int(shp[1] / 2)] = np.flip(N_temp[1:int(shp[0] / 2), int(shp[1] / 2)])

    return N
```

</details>
