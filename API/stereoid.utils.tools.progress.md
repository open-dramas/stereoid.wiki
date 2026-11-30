[API](API) / [stereoid.utils.tools](stereoid.utils.tools)

*function* · **Workflows:** Forward model · Inversion

```python
def progress(n0: int, n1: int, step: Optional[int] = 1, progress_bar: Optional[bool] = True)
```

Defined in [`stereoid/utils/tools.py`, line 35](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py#L35)

Return an iterable over a range, with a progress bar if requested.

#### Parameters

- **n0, n1** (int): Start and end of the range.
- **step** (int, default=1): Step size.
- **progress_bar** (bool, default=True): Wrap the range in `tqdm`. Falls back to a plain range when `tqdm` is not installed.

#### Returns

- **iterable of int**: `range(n0, n1, step)`, optionally wrapped in `tqdm`.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`progress`](stereoid.utils.tools.progress)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) → [`progress`](stereoid.utils.tools.progress)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.
- [`stereoid.oceans.inversion.retrieval_tools.retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) — Find per-pixel wind and inverse wave age by minimizing GMF residuals.

<details><summary>Show source</summary>

```python
def progress(n0: int, n1: int, step: Optional[int]=1,
             progress_bar: Optional[bool]=True):
    """Return an iterable over a range, with a progress bar if requested.

    Parameters
    ----------
    n0, n1 : int
        Start and end of the range.
    step : int, default=1
        Step size.
    progress_bar : bool, default=True
        Wrap the range in ``tqdm``. Falls back to a plain range when ``tqdm`` is
        not installed.

    Returns
    -------
    iterable of int
        ``range(n0, n1, step)``, optionally wrapped in ``tqdm``.
    """
    try:
        from tqdm import tqdm
    except ImportError:
        progress_bar = False
        logger.error('tqdm not available to display progress bar')
    if progress_bar is True:
        progress = tqdm(range(n0, n1, step))
    else:
        progress = range(n0, n1, step)
    return progress
```

</details>
