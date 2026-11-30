[API](API) / [stereoid.utils.tools](stereoid.utils.tools)

*function* · **Workflows:** Forward model

```python
def print_info_spec(spec_type: str)
```

Defined in [`stereoid/utils/tools.py`, line 71](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py#L71)

Log which spectral components are used for a spectrum type.

#### Parameters

- **spec_type** (str): `'SWAN_noneq'`, `'WW3'`, `'Elf_noneq'` or `'LUT'`. Other values log nothing.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`print_info_spec`](stereoid.utils.tools.print_info_spec)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def print_info_spec(spec_type: str):
    """Log which spectral components are used for a spectrum type.

    Parameters
    ----------
    spec_type : str
        ``'SWAN_noneq'``, ``'WW3'``, ``'Elf_noneq'`` or ``'LUT'``. Other values
        log nothing.
    """
    if spec_type == "SWAN_noneq":
        logger.info(
            "Non_equilibrium spectrum from SWAN \n"
            "Local wind used for Kudryavtsev spectrum \n"
            "Transfer functions to alter short waves by currents"
        )
    if spec_type == "WW3":
        logger.info(
            "Non_equilibrium spectrum from WWIII \n"
            "Local wind used for Kudryavtsev spectrum \n"
            "Elfouhaily non-equilibrium spectrum used for wave-breaking fraction"
            "Transfer functions to alter short waves by currents"
        )
    if spec_type == "Elf_noneq":
        logger.info(
            "Non-equilibrium spectrum from Elfouhaily \n"
            "Non-local wind used for Kudryavtsev spectrum \n"
            "Transfer functions to alter short waves by currents and wind anomalies"
        )
    if spec_type == "LUT":
        logger.info(
            "Non_equilibrium spectrum from Elfouhaily \n"
            "Local wind used for Kudryavtsev spectrum \n"
            "No transfer functions"
        )
```

</details>
