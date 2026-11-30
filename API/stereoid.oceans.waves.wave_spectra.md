[API](API) / `stereoid.oceans.waves.wave_spectra`

Source: [`stereoid/oceans/waves/wave_spectra.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/wave_spectra.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`__gamma_function`](stereoid.oceans.waves.wave_spectra.__gamma_function) | Return the peak-enhancement factor of the Elfouhaily spectrum. | Forward model |
| [`__alpha_m_function`](stereoid.oceans.waves.wave_spectra.__alpha_m_function) | Return the generalized Phillips-Kitaigorodskii equilibrium parameter. | Forward model |
| [`elfouhaily`](stereoid.oceans.waves.wave_spectra.elfouhaily) | Compute the omnidirectional Elfouhaily et al. (1997) wave spectrum. | Forward model |
| [`fetch_from_kp`](stereoid.oceans.waves.wave_spectra.fetch_from_kp) | Estimate fetch from the spectral peak wavenumber. | Forward model |
| [`spec_peak`](stereoid.oceans.waves.wave_spectra.spec_peak) | Return the peak wavenumber of a fetch-limited wind sea. | Forward model |
| [`DandP_spread`](stereoid.oceans.waves.wave_spectra.DandP_spread) | Parameters ---------- k theta u_10 fetch | Forward model |
| [`Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) | Compute the polar Kudryavtsev short-wave saturation spectrum. | Forward model |
| [`integral_wb_polar`](stereoid.oceans.waves.wave_spectra.integral_wb_polar) | Compute the wave-breaking energy term on a polar wavenumber grid. | Forward model |
| [`phi_func`](stereoid.oceans.waves.wave_spectra.phi_func) | Return the smooth step `x**4 / (1 + x**4)`. | Forward model |
| [`tuning_param_wb`](stereoid.oceans.waves.wave_spectra.tuning_param_wb) | Return the tuning parameters of the Kudryavtsev short-wave spectrum. | Forward model |
| [`merge_spectra_polar`](stereoid.oceans.waves.wave_spectra.merge_spectra_polar) | Parameters ---------- B_lw: long-wave curvature B_sw: short-wave curvature k: wave number vector (1D) phi: wave direction (1D) k_l: wave number limit | Forward model |
