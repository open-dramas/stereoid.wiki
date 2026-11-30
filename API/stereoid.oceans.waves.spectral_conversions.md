[API](API) / `stereoid.oceans.waves.spectral_conversions`

Source: [`stereoid/oceans/waves/spectral_conversions.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/spectral_conversions.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`SWAN2Cartesian`](stereoid.oceans.waves.spectral_conversions.SWAN2Cartesian) | Convert a SWAN frequency-direction spectrum to a Cartesian wavenumber spectrum. | Forward model |
| [`_extrapolate_tail`](stereoid.oceans.waves.spectral_conversions._extrapolate_tail) | Extend a polar spectrum beyond its resolved wavenumbers with a power-law tail. | Forward model |
| [`SWAN2Polar`](stereoid.oceans.waves.spectral_conversions.SWAN2Polar) | Parameters ---------- E: SWAN wave spectrum read with the wavespectra package f_s: frequency vector (1D) of SWAN wave spectrum phi_s: direction vector (1D) of SWAN wave spectrum (converted from Nautical to Cartesian convention) k: wave number vector (1D) for interpolation phi: direction vector (1D) for interpolation (radians) | Forward model |
