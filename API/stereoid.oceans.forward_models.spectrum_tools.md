[API](API) / `stereoid.oceans.forward_models.spectrum_tools`

Source: [`stereoid/oceans/forward_models/spectrum_tools.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`_cap_merge_wavenumber`](stereoid.oceans.forward_models.spectrum_tools._cap_merge_wavenumber) | Cap the long/short-wave merge wavenumber to the model's resolved range. | Forward model |
| [`_elfouhaily_long_wave_curvature`](stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature) | Parametric Elfouhaily long-wave curvature spectrum. | Forward model |
| [`wave_number_grids_polar`](stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_polar) | Create a logarithmic polar wavenumber grid from wavelength limits. | Forward model |
| [`wave_number_grids_sar`](stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_sar) | Wave numbers for SAR spectra in a Cartesian grids (kx=cross,ky=along) Parameters: ----------- scene_size: int Number of points in the x and y direction dx = 5 : float Range resolution dy = 15: float Azimuthal resolution Returns ------- dict Dictionary with k_x, k_y, k, omega, phi, dks | Forward model |
| [`rotation_cutoff`](stereoid.oceans.forward_models.spectrum_tools.rotation_cutoff) | Precompute interpolation weights for rotating a spectrum into the bistatic frame. | Forward model |
| [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) | Combine the local long- and short-wave contributions into a spectrum. | Forward model |
| [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) | Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff. | Forward model |
| *class* [`SpectralInterpolator`](stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator) | Parameters ---------- ws : xarray.Dataset Dataset containing: - ws.lat - ws.lon - ws.efth(station, ...) k : int Number of nearest neighbors to use. | Forward model |
