[API](API) / [stereoid.oceans.tools.observation_tools](stereoid.oceans.tools.observation_tools)

*function* · **Workflows:** Forward model

```python
def set_polarization(rxpol: str) -> Tuple[str, list]
```

Defined in [`stereoid/oceans/tools/observation_tools.py`, line 103](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/tools/observation_tools.py#L103)

Resolve the receive polarization basis.

#### Parameters

- **rxpol** (str): `'mM'` or `'IO'`. Any other value falls back to `'mM'`.

#### Returns

- **rxpol** (str): The resolved polarization basis.
- **polbase** (list of str): The two channel labels, `['m', 'M']` or `['I', 'O']`.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`set_polarization`](stereoid.oceans.tools.observation_tools.set_polarization)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def set_polarization(rxpol: str) -> Tuple[str, list]:
    """Resolve the receive polarization basis.

    Parameters
    ----------
    rxpol : str
        ``'mM'`` or ``'IO'``. Any other value falls back to ``'mM'``.

    Returns
    -------
    rxpol : str
        The resolved polarization basis.
    polbase : list of str
        The two channel labels, ``['m', 'M']`` or ``['I', 'O']``.
    """
    if rxpol == 'mM':
        polbase = ['m', 'M']
    elif rxpol == 'IO':
        polbase = ['I', 'O']
    else:
        logger.info("Unknown rxpol, defaulting to mM")
        rxpol = 'mM'
        polbase = ['m', 'M']
    return rxpol, polbase
```

</details>
