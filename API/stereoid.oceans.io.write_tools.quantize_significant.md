[API](API) / [stereoid.oceans.io.write_tools](stereoid.oceans.io.write_tools)

*function* · **Workflows:** Forward model

```python
def quantize_significant(x, sig=3)
```

Defined in [`stereoid/oceans/io/write_tools.py`, line 830](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/write_tools.py#L830)

Quantize array `x` to `sig` significant digits (relative precision).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`save_l1c`](stereoid.oceans.io.write_tools.save_l1c) → [`make_compressed_icsm`](stereoid.oceans.io.write_tools.make_compressed_icsm) → [`quantize_significant`](stereoid.oceans.io.write_tools.quantize_significant)

## Called by

- [`stereoid.oceans.io.write_tools.make_compressed_icsm`](stereoid.oceans.io.write_tools.make_compressed_icsm) — Reduce the storage size of an ICSM (SAR spectra) dataset.

<details><summary>Show source</summary>

```python
def quantize_significant(x, sig=3):
    """Quantize array `x` to `sig` significant digits (relative precision)."""
    x = np.asarray(x)
    out = np.zeros_like(x)

    # Keep sign, work on magnitude
    sign = np.sign(x)
    mag = np.abs(x)

    # Avoid log10(0) problems
    nonzero = mag > 0
    if np.any(nonzero):
        exp = np.floor(np.log10(mag[nonzero]))
        factor = 10.0 ** (sig - 1 - exp)
        out[nonzero] = sign[nonzero] * np.round(mag[nonzero] * factor) / factor

    return out
```

</details>
