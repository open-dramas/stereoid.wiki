[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*function* · **Workflows:** Forward model

```python
def _cap_merge_wavenumber(k_l, ws, margin: float = 0.9)
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 53](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L53)

Cap the long/short-wave merge wavenumber to the model's resolved range.

Beyond the highest wavenumber resolved by the WW3/SWAN frequency grid, the long-wave spectrum collapses to zero (see SWAN2Polar), so merging there would blend against spurious zero energy instead of real long-wave energy.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`_cap_merge_wavenumber`](stereoid.oceans.forward_models.spectrum_tools._cap_merge_wavenumber)

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.

<details><summary>Show source</summary>

```python
def _cap_merge_wavenumber(k_l, ws, margin: float = 0.9):
    """Cap the long/short-wave merge wavenumber to the model's resolved range.

    Beyond the highest wavenumber resolved by the WW3/SWAN frequency grid, the
    long-wave spectrum collapses to zero (see SWAN2Polar), so merging there
    would blend against spurious zero energy instead of real long-wave energy.
    """
    if ws is None or not hasattr(ws, "freq"):
        return k_l
    k_resolved_max = (2 * np.pi * np.max(ws.freq.values)) ** 2 / G
    return np.minimum(k_l, margin * k_resolved_max)
```

</details>
