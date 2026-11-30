[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*class* · **Workflows:** Forward model

```python
class SpectralInterpolator(ws, k=4)
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 1223](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L1223)

#### Parameters

- **ws** (xarray.Dataset): Dataset containing: - ws.lat - ws.lon - ws.efth(station, ...)
- **k** (int): Number of nearest neighbors to use.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`SpectralInterpolator`](stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
class SpectralInterpolator:
    def __init__(self, ws, k=4):
        """
        Parameters
        ----------
        ws : xarray.Dataset
            Dataset containing:
                - ws.lat
                - ws.lon
                - ws.efth(station, ...)
        k : int
            Number of nearest neighbors to use.
        """
        self.ws = ws
        self.k = k

        coords = np.column_stack([
            ws.lat.values,
            ws.lon.values
        ])

        self.tree = cKDTree(coords)

    def __call__(self, lat, lon):
        """
        Interpolate efth at (lat, lon).

        Returns
        -------
        np.ndarray
            Interpolated spectrum.
        """
        d, idx = self.tree.query([lat, lon], k=self.k)

        # Handle k=1 case
        d = np.atleast_1d(d)
        idx = np.atleast_1d(idx)

        # Exact station match
        if np.any(d < 1e-12):
            return self.ws.efth.isel(
                station=idx[np.argmin(d)]
            ).values

        # Inverse-distance weights
        w = 1.0 / d
        w /= w.sum()

        efth = self.ws.efth.isel(station=idx)

        # Broadcast weights across all non-station dimensions
        weight_shape = (len(w),) + (1,) * (efth.ndim - 1)

        return (efth * w.reshape(weight_shape)).sum(
            dim="station"
        ).values
```

</details>
