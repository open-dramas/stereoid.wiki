[API](API) / [stereoid.oceans.waves.spectral_conversions](stereoid.oceans.waves.spectral_conversions)

*function* · **Workflows:** Forward model

```python
def _extrapolate_tail(S, k, k_resolved_max, tail_decay=-5.0, k_max_factor=3.0, n_fit=5)
```

Defined in [`stereoid/oceans/waves/spectral_conversions.py`, line 77](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/spectral_conversions.py#L77)

Extend a polar spectrum beyond its resolved wavenumbers with a power-law tail.

#### Parameters

- **S** (numpy.ndarray): Spectrum with direction on the first axis and wavenumber on the second.
- **k** (numpy.ndarray): Wavenumber of each sample, same shape as `S`.
- **k_resolved_max** (float): Largest wavenumber resolved by the input spectrum.
- **tail_decay** (float, default=-5.0): Maximum (least steep) log-log slope allowed for the tail.
- **k_max_factor** (float, default=3.0): The tail extends up to `k_max_factor * k_resolved_max`.
- **n_fit** (int, default=5): Number of last resolved samples used to fit the slope.

#### Returns

- **numpy.ndarray**: Copy of `S` with the tail filled in for each direction.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`SWAN2Polar`](stereoid.oceans.waves.spectral_conversions.SWAN2Polar) → [`_extrapolate_tail`](stereoid.oceans.waves.spectral_conversions._extrapolate_tail)

## Called by

- [`stereoid.oceans.waves.spectral_conversions.SWAN2Polar`](stereoid.oceans.waves.spectral_conversions.SWAN2Polar) — Parameters ---------- E: SWAN wave spectrum read with the wavespectra package f_s: frequency vector (1D) of SWAN wave spectrum phi_s: direction vector (1D) of SWAN wave spectrum (converted from Nautical to Cartesian convention) k: wave number vector (1D) for interpolation phi: direction vector (1D) for interpolation (radians)

<details><summary>Show source</summary>

```python
def _extrapolate_tail( S, k, k_resolved_max, tail_decay=-5.0, k_max_factor=3.0, n_fit=5 ):
    """Extend a polar spectrum beyond its resolved wavenumbers with a power-law tail.

    Parameters
    ----------
    S : numpy.ndarray
        Spectrum with direction on the first axis and wavenumber on the second.
    k : numpy.ndarray
        Wavenumber of each sample, same shape as ``S``.
    k_resolved_max : float
        Largest wavenumber resolved by the input spectrum.
    tail_decay : float, default=-5.0
        Maximum (least steep) log-log slope allowed for the tail.
    k_max_factor : float, default=3.0
        The tail extends up to ``k_max_factor * k_resolved_max``.
    n_fit : int, default=5
        Number of last resolved samples used to fit the slope.

    Returns
    -------
    numpy.ndarray
        Copy of ``S`` with the tail filled in for each direction.
    """
    S = S.copy()
    k_cutoff = k_max_factor * k_resolved_max
    for i in range(S.shape[0]):
        row_k = k[i, :]
        row_S = S[i, :]
        valid = np.logical_and(row_S > 0, row_k <= k_resolved_max)
        idx_valid = np.where(valid)[0]
        if idx_valid.size < 2:
            continue
        idx_fit = idx_valid[-n_fit:]
        slope, _ = np.polyfit(np.log(row_k[idx_fit]), np.log(row_S[idx_fit]), 1)
        slope = min(slope, tail_decay)  # never let a noisy fit grow the tail outward
        k_last = row_k[idx_valid[-1]]
        S_last = row_S[idx_valid[-1]]
        beyond = np.logical_and(row_k > k_last, row_k <= k_cutoff)
        row_S[beyond] = S_last * (row_k[beyond] / k_last) ** slope
        S[i, :] = row_S
    return S
```

</details>
