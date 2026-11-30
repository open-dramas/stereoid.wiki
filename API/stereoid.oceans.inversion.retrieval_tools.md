[API](API) / `stereoid.oceans.inversion.retrieval_tools`

Source: [`stereoid/oceans/inversion/retrieval_tools.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) | Retrieve wind vectors and wave Doppler from L1 observations and a GMF. | Inversion |
| [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) | Find per-pixel wind and inverse wave age by minimizing GMF residuals. | Inversion |
| [`mask_invalid_retrieval`](stereoid.oceans.inversion.retrieval_tools.mask_invalid_retrieval) | Set retrievals with excessive observation or prior costs to NaN. | Inversion |
| [`filter_nrcs`](stereoid.oceans.inversion.retrieval_tools.filter_nrcs) | Low-pass filter and decimate L1 observables and wind priors. | Inversion |
| [`retrieve_tsc`](stereoid.oceans.inversion.retrieval_tools.retrieve_tsc) | Estimate surface currents from Doppler residuals. | Inversion |
| [`pol_decomposition_nrcs`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs) | Decompose companion NRCS into Bragg, scalar and cross-polar components. | Inversion |
| [`iwa_to_fetch`](stereoid.oceans.inversion.retrieval_tools.iwa_to_fetch) | Invert Elfouhaily's Omega_c(X) relation to recover fetch from inverse wave age. | Inversion |
| [`pol_decomposition_dop`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_dop) | Estimate the wave Doppler from the two companion receive polarizations. | Inversion |
| [`estimate_tsc_gradients`](stereoid.oceans.inversion.retrieval_tools.estimate_tsc_gradients) | Estimate vorticity and divergence of the surface current. | Inversion |
| [`_nnls_3x3`](stereoid.oceans.inversion.retrieval_tools._nnls_3x3) | Solve independent 3-by-3 least-squares systems with x &gt;= 1e-4. This thing prevents the NRCS decomposition from coming up with negative solutions | Inversion |
