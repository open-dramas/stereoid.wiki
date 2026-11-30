[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*function* · **Workflows:** Forward model

```python
def wave_number_grids_polar(lambda_min: float, lambda_max: float, n_k: int) -> dict
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 100](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L100)

Create a logarithmic polar wavenumber grid from wavelength limits.

#### Parameters

- **lambda_min** (float): Minimum wavelength in metres.
- **lambda_max** (float): Maximum wavelength in metres.
- **n_k** (int): Number of radial wavenumber samples.

#### Returns

- **dict**: Grid arrays with keys `k`, `omega`, `phi`, `dk`, and `dphi`.

The grid spans the requested wavelength range and uses 72 evenly spaced directions over a full circle.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`wave_number_grids_polar`](stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_polar)

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def wave_number_grids_polar(lambda_min: float, lambda_max: float, n_k: int) -> dict:
    """Create a logarithmic polar wavenumber grid from wavelength limits.

    Parameters
    ----------
    lambda_min : float
        Minimum wavelength in metres.
    lambda_max : float
        Maximum wavelength in metres.
    n_k : int
        Number of radial wavenumber samples.

    Returns
    -------
    dict
        Grid arrays with keys ``k``, ``omega``, ``phi``, ``dk``, and ``dphi``.

    The grid spans the requested wavelength range and uses 72 evenly spaced
    directions over a full circle.
    """
    k_min = 2 * np.pi / lambda_max  # minimum wave number
    k_max = 2 * np.pi / lambda_min  # should at least pass the Bragg wave
    # number
    # k_x = k_min * np.arange(1, n_k + 1)
    # vector of wave numbers (single side)
    k = 10 ** np.linspace(np.log10(k_min), np.log10(k_max), n_k)

    # directions
    nphi = 72
    phi = np.linspace(-np.pi, np.pi, nphi)

    # angular velocity
    omega = np.where(k > 0, np.sqrt(G * k), 0)

    # resolution
    dk = np.gradient(k)
    dphi = 2 * np.pi / nphi * np.ones(len(phi))

    return {"k": k, "omega": omega, "phi": phi, "dk": dk, "dphi": dphi}
```

</details>
