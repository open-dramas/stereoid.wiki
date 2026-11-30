[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def iwa_to_fetch(u10, iwa)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 872](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L872)

Invert Elfouhaily's Omega_c(X) relation to recover fetch from inverse wave age.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) → [`pol_decomposition_dop`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop) → [`iwa_to_fetch`](stereoid.oceans.inversion.retrieval_tools.iwa_to_fetch)

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop) — Estimate the wave Doppler from the two companion receive polarizations.

<details><summary>Show source</summary>

```python
def iwa_to_fetch(u10, iwa):
    """Invert Elfouhaily's Omega_c(X) relation to recover fetch from inverse wave age."""
    X_0     = 22e3  # dimensionless fetch scalar
    k_0     = g / u10 ** 2
    X       = np.arctanh((iwa / 0.84) ** (-1 / 0.75)) ** (1 / 0.4) * X_0
    return X / k_0
```

</details>
