Every function, class and method reachable from the forward-model and inversion entry points has its own page, generated from its docstring.

- **Forward model:** 141 entries, starting at [`run_harmony_fwd`](stereoid.cli.run_harmony_fwd), [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd)

- **Inversion:** 60 entries, starting at [`run_harmony_inv`](stereoid.cli.run_harmony_inv), [`run_inversion`](stereoid.oceans.run_scenario.run_inversion)

## [stereoid.cli](stereoid.cli)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`setup_arg_parser`](stereoid.cli.setup_arg_parser) | Create the argument parser shared by the workbench command-line tools. | Forward model · Inversion |
| [`run_harmony_fwd`](stereoid.cli.run_harmony_fwd) | Parse the forward-model command line and run the Harmony workbench. | Forward model |
| [`run_harmony_inv`](stereoid.cli.run_harmony_inv) | Parse the inversion command line and run the Harmony workbench. | Inversion |

## [stereoid.instrument.dca_performance](stereoid.instrument.dca_performance)

| Name | Summary | Workflows |
| --- | --- | --- |
| *class* [`DCAPerf`](stereoid.instrument.dca_performance.DCAPerf) | :param nesz_data: NESZData object :param b_ati: physical along-track baseline :param prod_res: product resolution :param f0: radar frequency :param sys_coh: maximum coherence :param tx_name: name of tx system, as un config file :param rx_name: name of rx system, as un config file :param az_res: ... :param grg_res: ... :param tx_ant: tx antenna object. If None then it is constructed (default) :param rx_ant: rx antenna object. If None then it is constructed (default) | Forward model |

## [stereoid.instrument.radar_model](stereoid.instrument.radar_model)

| Name | Summary | Workflows |
| --- | --- | --- |
| *class* [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo) | [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo) holds variables that relate to the observation geometry of a bistatic radar. | Forward model · Inversion |
| *method* [`ObsGeo.get_angles_at_index`](stereoid.instrument.radar_model.ObsGeo.get_angles_at_index) | Return the observation angles at an array index. | Forward model |
| *method* [`ObsGeo.from_companion_polarizations`](stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations) | Construct an observation geometry from a companion-polarization geometry. | Forward model · Inversion |
| *method* [`ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) | Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees. | Forward model · Inversion |
| *method* [`ObsGeo.set_swath`](stereoid.instrument.radar_model.ObsGeo.set_swath) | Sets the observation geometry for a set of ground range points with respect to the swath's near-range incident angle. | Forward model |
| *class* [`RadarModel`](stereoid.instrument.radar_model.RadarModel) | Implements the STEREOID/Harmomy multistatic radar model. | Forward model |
| *method* [`RadarModel.add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) | Add instrument errors to input data. | Forward model |
| *method* [`RadarModel.sigma_nrcs`](stereoid.instrument.radar_model.RadarModel.sigma_nrcs) | Compute SNR driven NRCS uncertainty. | Forward model |
| *method* [`RadarModel.sigma_dop`](stereoid.instrument.radar_model.RadarModel.sigma_dop) | Compute SNR driven Doppler uncertaity. | Forward model |
| *method* [`RadarModel.sigma_dop_dict`](stereoid.instrument.radar_model.RadarModel.sigma_dop_dict) | Compute SNR driven Doppler uncertaity. | Forward model |
| *method* [`RadarModel.gain_err_fact`](stereoid.instrument.radar_model.RadarModel.gain_err_fact) | Two-way gain (calibration) error factor applied to the NRCS of one satellite. | Forward model |
| *method* [`RadarModel.add_cov_noise`](stereoid.instrument.radar_model.RadarModel.add_cov_noise) | Add estimation noise and calibration error to the M-m cross-covariance. | Forward model |
| *method* [`RadarModel.add_xdop_noise`](stereoid.instrument.radar_model.RadarModel.add_xdop_noise) | Add noise to the cross-pol Doppler. | Forward model |
| *class* [`SpectralNoiseModel`](stereoid.instrument.radar_model.SpectralNoiseModel) | Noise model for simulated SAR image spectra. | Forward model |
| *method* [`SpectralNoiseModel.add_noise_correlated`](stereoid.instrument.radar_model.SpectralNoiseModel.add_noise_correlated) | # S: SAR spectrum # kx,ky: across-track and along-track wave numbers # n: number of independent looks # inc_m: radians | Forward model |

## [stereoid.instrument.tops_model](stereoid.instrument.tops_model)

| Name | Summary | Workflows |
| --- | --- | --- |
| *class* [`TOPSParameters`](stereoid.instrument.tops_model.TOPSParameters) | A class to store the TOPS burst parameters | Forward model |
| *method* [`TOPSParameters.mean_ground_rectilinear_v`](stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v) | Return the mean ground velocity of the burst footprint. | Forward model |
| *class* [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions) | A class to implement functionality related to extracting and mosaicing TOPS bursts. | Forward model |
| *method* [`TOPSAcquisitions.get_burst`](stereoid.instrument.tops_model.TOPSAcquisitions.get_burst) | Retrieve a specific burst from the given subswath dataset. | Forward model |
| *method* [`TOPSAcquisitions.get_all_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_all_bursts) | Finds all the bursts contained in a scene for a given subswath. | Forward model |
| *method* [`TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) | Apply the TOPS radar noise model to every burst of a subswath. | Forward model |
| *method* [`TOPSAcquisitions.mosaic`](stereoid.instrument.tops_model.TOPSAcquisitions.mosaic) | Mosaic multiple bursts along the azimuth direction. | Forward model |
| *method* [`TOPSAcquisitions.extract_subswath`](stereoid.instrument.tops_model.TOPSAcquisitions.extract_subswath) | Extract a specific subswath from the given dataset. | Forward model |
| *method* [`TOPSAcquisitions.tops_synchronization_error`](stereoid.instrument.tops_model.TOPSAcquisitions.tops_synchronization_error) | Simulate the bistatic clock-synchronization Doppler error for one burst. | Forward model |
| [`tops_parameters`](stereoid.instrument.tops_model.tops_parameters) | Build TOPS burst geometry and timing parameters for a latitude track. | Forward model |
| *class* [`TopsModel`](stereoid.instrument.tops_model.TopsModel) | Implements a Terrain Observation by Progressive Scans (TOPS) multistatic radar model. | Forward model |
| *method* [`TopsModel._nesz_field`](stereoid.instrument.tops_model.TopsModel._nesz_field) | Return an NESZ-data field, accepting the legacy `sigma02pow_tab` name. | Forward model |
| *method* [`TopsModel._make_tops_nesz_interpolator`](stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator) | Build a 2-D interpolator of an NESZ field over burst time and incidence. | Forward model |
| *method* [`TopsModel._set_tops_nesz_interpolators`](stereoid.instrument.tops_model.TopsModel._set_tops_nesz_interpolators) | Attach burst-time-dependent NESZ interpolators for one satellite. | Forward model |
| *method* [`TopsModel.update_burst_geometry`](stereoid.instrument.tops_model.TopsModel.update_burst_geometry) | Update the model for a new burst without rebuilding it. | Forward model |
| *method* [`TopsModel.tops_dop_error`](stereoid.instrument.tops_model.TopsModel.tops_dop_error) | Estimate Doppler uncertainty for a TOPS burst. | Forward model |

## [stereoid.oceans.forward_models.Doppler](stereoid.oceans.forward_models.Doppler)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`DopRIM2023_DP_polar`](stereoid.oceans.forward_models.Doppler.DopRIM2023_DP_polar) | Compute dual-polarization DopRIM components for a polar wave spectrum. | Forward model |

## [stereoid.oceans.forward_models.RIM_constants](stereoid.oceans.forward_models.RIM_constants)

| Name | Summary | Workflows |
| --- | --- | --- |
| *class* [`constants`](stereoid.oceans.forward_models.RIM_constants.constants) | Physical and empirical constants for the Kudryavtsev spectrum and RIM model. | Forward model |

## [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) | Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum. | Forward model |
| [`func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) | Simulate SAR co- and cross-spectra for one bistatic companion. | Forward model |
| [`compute_noise`](stereoid.oceans.forward_models.SAR_spectra.compute_noise) | Draw a conjugate-symmetric complex Gaussian noise realization. | Forward model |
| [`transfer_func_RAR_bist_polar`](stereoid.oceans.forward_models.SAR_spectra.transfer_func_RAR_bist_polar) | Transfer function for RAR bistatic kx: array Wave number in range ky: array Wave number in azimuth theta_t: float angle in rad theta_r: float angle in rad alpha: float rotation angle in rad mtf = 'Schulz': str MTF type choose between Schulz, RIM, Fresnel phi_w = 0: float Wind direction in rad u10 = 15: float Waves? S_ky = 0: float kx_ku = 0: float ky_ku = 0: float dks_ku = 0: float fetch = 100E3: float | Forward model |
| [`corr_func_bist`](stereoid.oceans.forward_models.SAR_spectra.corr_func_bist) | this is the bistatic equivalent of corr_func (Kleinherenbrink et al(2022)) waves: dict["S", "k_x", "k_y"] two-dimensional directional wave spectrum (Krogstad 1992: it is not symmetrical, but directional) T_I: float RAR transfer function theta_t: float incidence angle theta_r: float incidence angle alpha: float angle R_t: float range R_r: float range V: float platform velocity dT: float effective time between looks | Forward model |
| [`SAR_spec_bist`](stereoid.oceans.forward_models.SAR_spectra.SAR_spec_bist) | Compute a SAR image spectrum from the bistatic covariance functions. | Forward model |
| [`cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs) | Compute the azimuth cut-off and MACS from a long-wave spectrum. | Forward model |
| [`fit_cut_off`](stereoid.oceans.forward_models.SAR_spectra.fit_cut_off) | Gaussian model of a normalized correlation function for cut-off fitting. | Forward model |

## [stereoid.oceans.forward_models.backscatter](stereoid.oceans.forward_models.backscatter)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`backscatter_Kudry2023_polar`](stereoid.oceans.forward_models.backscatter.backscatter_Kudry2023_polar) | Compute Kudryavtsev-2023 monostatic-equivalent NRCS in polar coordinates. | Forward model |
| [`backscatter_crosspol_polar`](stereoid.oceans.forward_models.backscatter.backscatter_crosspol_polar) | Compute cross-polarized Bragg and breaking-wave NRCS components. | Forward model |
| [`scattering_coeff`](stereoid.oceans.forward_models.backscatter.scattering_coeff) | Return the magnitude of the Bragg scattering coefficient. | Forward model |
| [`scattering_coeff_Kudry2019`](stereoid.oceans.forward_models.backscatter.scattering_coeff_Kudry2019) | Return the complex Bragg scattering coefficient of Kudryavtsev et al. (2019). | Forward model |

## [stereoid.oceans.forward_models.backscatter_doppler_tools](stereoid.oceans.forward_models.backscatter_doppler_tools)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) | Simulate polarimetric bistatic backscatter, covariance, and Doppler. | Forward model |
| [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) | Add the configured instrument and acquisition errors to L1b data. | Forward model |
| [`resample_l1`](stereoid.oceans.forward_models.backscatter_doppler_tools.resample_l1) | Upsample an L1 field in azimuth and ground range. | Forward model |

## [stereoid.oceans.forward_models.lut_tools](stereoid.oceans.forward_models.lut_tools)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) | Interpolate a polar wind GMF onto a Cartesian wind-vector grid. | Inversion |
| [`mirror_lut_orbit`](stereoid.oceans.forward_models.lut_tools.mirror_lut_orbit) | Convert a Cartesian LUT between ascending and descending geometry. | Inversion |
| [`lut_pol2cart`](stereoid.oceans.forward_models.lut_tools.lut_pol2cart) | Transform a polar wind LUT to Cartesian coordinates and resample its axes. | Inversion |
| [`lut_xr2np`](stereoid.oceans.forward_models.lut_tools.lut_xr2np) | Convert a prepared xarray GMF into cached NumPy lookup arrays. | Inversion |

## [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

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

## [stereoid.oceans.forward_models.wrappers](stereoid.oceans.forward_models.wrappers)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`make_grids_mono`](stereoid.oceans.forward_models.wrappers.make_grids_mono) | Allocate monostatic backscatter and Doppler component grids. | Forward model |
| [`make_grids_bistatic`](stereoid.oceans.forward_models.wrappers.make_grids_bistatic) | Allocate bistatic backscatter and Doppler component grids. | Forward model |
| [`backscatter_Doppler_mono_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_mono_polar) | Evaluate monostatic backscatter and Doppler for a polar wave spectrum. | Forward model |
| [`backscatter_Doppler_monoeq_polar`](stereoid.oceans.forward_models.wrappers.backscatter_Doppler_monoeq_polar) | Evaluate monostatic-equivalent backscatter and Doppler for a polar spectrum. | Forward model |
| [`interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights) | Compute barycentric weights for repeated linear interpolation. | Forward model |
| [`interpolate`](stereoid.oceans.forward_models.wrappers.interpolate) | Interpolate values with precomputed barycentric weights. | Forward model |

## [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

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

## [stereoid.oceans.io.read_tools](stereoid.oceans.io.read_tools)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`reconstruct_compressed_icsm`](stereoid.oceans.io.read_tools.reconstruct_compressed_icsm) | Opens ICSM NetCDF file and reconstructs symmetric SAR spectra. | Forward model |
| [`read_lut`](stereoid.oceans.io.read_tools.read_lut) | Load the geophysical model function lookup table. | Inversion |
| [`read_L1_xr`](stereoid.oceans.io.read_tools.read_L1_xr) | Load L1b observations and resample L1c fields onto their grid. | Inversion |

## [stereoid.oceans.io.write_tools](stereoid.oceans.io.write_tools)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`save_l1b`](stereoid.oceans.io.write_tools.save_l1b) | Write selected L1b variables to the configured run directory. | Forward model |
| [`save_l1c`](stereoid.oceans.io.write_tools.save_l1c) | Write selected L1c SAR-spectrum products to the run directory. | Forward model |
| [`save_L2`](stereoid.oceans.io.write_tools.save_L2) | Write retrieved wind/current fields and optional residuals as L2 NetCDF. | Inversion |
| [`make_compressed_icsm`](stereoid.oceans.io.write_tools.make_compressed_icsm) | Reduce the storage size of an ICSM (SAR spectra) dataset. | Forward model |
| [`quantize_significant`](stereoid.oceans.io.write_tools.quantize_significant) | Quantize array `x` to `sig` significant digits (relative precision). | Forward model |
| [`_format_cfg_value`](stereoid.oceans.io.write_tools._format_cfg_value) | Format a value as text that `drama.io.cfg.ConfigFile` can read back. | Forward model |
| [`save_config`](stereoid.oceans.io.write_tools.save_config) | Save a forward-model configuration alongside its run outputs. | Forward model |

## [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`_selected_mission_sections`](stereoid.oceans.postprocessing._selected_mission_sections) | List the mission-config sections actually used by a forward-model run. | Forward model · Inversion |
| [`_mission_config_table`](stereoid.oceans.postprocessing._mission_config_table) | Build a report table from the mission settings selected by `params_fwd`. | Forward model · Inversion |
| [`_magnitude_direction_rmse`](stereoid.oceans.postprocessing._magnitude_direction_rmse) | RMSE of the vector magnitude (same units as input) and of the direction (degrees). | Inversion |
| [`_side_by_side_tables`](stereoid.oceans.postprocessing._side_by_side_tables) | Two compact Parameter/Value tables placed next to each other, centred. | Inversion |
| [`_density_heatmap`](stereoid.oceans.postprocessing._density_heatmap) | Plot y against x as a log-count 2D histogram with a small inset colorbar (bottom-right). | Inversion |
| [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) | Create a PDF summary report for a completed inversion run. | Inversion |
| [`_wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) | Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader). | Forward model |
| [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) | Create a PDF summary report for a completed forward-model run. | Forward model |
| [`add_fig_to_pdf`](stereoid.oceans.postprocessing.add_fig_to_pdf) | Convert a Matplotlib figure to a ReportLab Image that fits inside max_width x max_height points, preserving the figure's aspect ratio. With `adjust=False` the figure keeps its own layout. | Forward model · Inversion |

## [stereoid.oceans.run_scenario](stereoid.oceans.run_scenario)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) | Run the configured forward model and write the requested L1 products. | Forward model |
| [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) | Run the L2 wind and current retrieval. | Inversion |
| [`read_fwd_config`](stereoid.oceans.run_scenario.read_fwd_config) | Load and complete a forward-model configuration. | Forward model |
| [`read_inv_config`](stereoid.oceans.run_scenario.read_inv_config) | Load inversion settings and derive their run and mission parameters. | Inversion |

## [stereoid.oceans.scene_preparation.read_scenarios](stereoid.oceans.scene_preparation.read_scenarios)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`haversine`](stereoid.oceans.scene_preparation.read_scenarios.haversine) | Calculate the great circle distance between two points on the earth (specified in decimal degrees) | Forward model · Inversion |
| [`calculate_resampled_locations`](stereoid.oceans.scene_preparation.read_scenarios.calculate_resampled_locations) | Calculate resampled locations for a given input shape and desired sampling period. | Forward model · Inversion |
| [`_resample_model_data`](stereoid.oceans.scene_preparation.read_scenarios._resample_model_data) | Linearly resample the observable using dramas resampling function. This is an internal function meant to be used when reading model inputs. | Forward model · Inversion |
| [`read_scenario_swath`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_swath) | Reads the inputs from a given input scene and swath parameters and returns a dictionary variables in the form that the workbench expects. Follows the conventions in 'read_scenario_med' | Forward model · Inversion |
| [`read_scenario_med`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_med) | Read the inputs from Mediteranean CROCO model and return a dictionary variables in the form that the workbench expects. | Forward model · Inversion |
| [`read_scenario_xarray`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_xarray) | Read the inputs from generic model and return a dictionary variables in the form that the workbench expects. | Forward model · Inversion |
| [`read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) | Read the inputs from the Ifremer scene on the west coast of France, clean them and return a dictionary variables in the form that the workbench expects. | Forward model · Inversion |
| [`read_scenario_California`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_California) | Read wind, surface-current, and ancillary fields from a California MAT file. | Forward model · Inversion |
| [`read_scenario_DALES_KNMI`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_DALES_KNMI) | Read a KNMI DALES large-eddy-simulation wind scene. | Forward model · Inversion |

## [stereoid.oceans.scene_preparation.read_scenarios_wvmode](stereoid.oceans.scene_preparation.read_scenarios_wvmode)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`wv_day`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_day) | UTC day selected by `time` (`%Y-%m-%dT%H:%M`) as [start, end). | Forward model · Inversion |
| [`wv_mode_grid`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_mode_grid) | Station labels of the sparse WV scene, shape (n_rows, 2). | Forward model · Inversion |
| [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) | Sparse scene with one cell per Sentinel-1 wave mode imagette. | Forward model · Inversion |

## [stereoid.oceans.scene_preparation.scene_to_swath](stereoid.oceans.scene_preparation.scene_to_swath)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`data2swath`](stereoid.oceans.scene_preparation.scene_to_swath.data2swath) | Interpolates and rotates ocean and wind data to swath grid. It will fail if the swath does not cover the data area. | Forward model · Inversion |

## [stereoid.oceans.scene_preparation.scene_tools](stereoid.oceans.scene_preparation.scene_tools)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) | Read, align, and derive fields for the configured input scene. | Forward model · Inversion |
| [`cut_scene`](stereoid.oceans.scene_preparation.scene_tools.cut_scene) | Crop model fields to the configured azimuth and range extent. | Forward model · Inversion |
| [`construct_swan_filepath`](stereoid.oceans.scene_preparation.scene_tools.construct_swan_filepath) | Constructs the path to the SWAN netCDF file. | Forward model |
| [`prepare_wave_spectrum`](stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum) | Read the long-wave spectra and prepare them for the forward model. | Forward model |
| [`read_swan_spectra`](stereoid.oceans.scene_preparation.scene_tools.read_swan_spectra) | Read a SWAN spectrum and select the model area used by the scene. | Forward model |
| [`project_deep_currents`](stereoid.oceans.scene_preparation.scene_tools.project_deep_currents) | Estimate interior currents by smoothing the surface-current fields. | Forward model · Inversion |

## [stereoid.oceans.tools.observation_tools](stereoid.oceans.tools.observation_tools)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) | Build observation geometries for the two companions and Sentinel-1. | Forward model · Inversion |
| [`build_performance_file`](stereoid.oceans.tools.observation_tools.build_performance_file) | Load radar-performance file references for the forward-model sensors. | Forward model |
| [`set_polarization`](stereoid.oceans.tools.observation_tools.set_polarization) | Resolve the receive polarization basis. | Forward model |
| [`compute_rotation`](stereoid.oceans.tools.observation_tools.compute_rotation) | Rotate a Cartesian wavenumber grid. | Forward model |
| [`compute_rotation_polar`](stereoid.oceans.tools.observation_tools.compute_rotation_polar) | Rotate a polar spectrum in direction. | Forward model |

## [stereoid.oceans.visualization.geo_plot](stereoid.oceans.visualization.geo_plot)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`guess_cmap`](stereoid.oceans.visualization.geo_plot.guess_cmap) | Choose a colour map from the data range. | Forward model · Inversion |
| [`txt2txt`](stereoid.oceans.visualization.geo_plot.txt2txt) | Convert annotation text to a single string. | Forward model · Inversion |
| [`rot_vect`](stereoid.oceans.visualization.geo_plot.rot_vect) | Rotate 2-D vector components by the track heading for map display. | Forward model · Inversion |
| [`geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) | Plot one variable of a swath dataset on a map. | Forward model · Inversion |
| [`geoquiver`](stereoid.oceans.visualization.geo_plot.geoquiver) | :param d: :param geo: :param figsize: ... :param vmin: minimum value shown :param vmax: idem :param cmap: colormap, if None it chooses soemthing :param pproj: map projection used :return: | Forward model · Inversion |

## [stereoid.oceans.visualization.wave_spectra_plot](stereoid.oceans.visualization.wave_spectra_plot)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`plot_polar_efth`](stereoid.oceans.visualization.wave_spectra_plot.plot_polar_efth) | Creates a polar plot from an xarray dataset with variable 'efth', using 'freq' as radial and 'dir' as azimuthal dimension. | Forward model |
| [`_compute_bin_edges`](stereoid.oceans.visualization.wave_spectra_plot._compute_bin_edges) | Helper to compute bin edges from center values. | Forward model |

## [stereoid.oceans.waves.high_resolution_var](stereoid.oceans.waves.high_resolution_var)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`Rascle2014_currents`](stereoid.oceans.waves.high_resolution_var.Rascle2014_currents) | Compute short-wave modulation transfer functions for current gradients. | Forward model |

## [stereoid.oceans.waves.spectral_conversions](stereoid.oceans.waves.spectral_conversions)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`SWAN2Cartesian`](stereoid.oceans.waves.spectral_conversions.SWAN2Cartesian) | Convert a SWAN frequency-direction spectrum to a Cartesian wavenumber spectrum. | Forward model |
| [`_extrapolate_tail`](stereoid.oceans.waves.spectral_conversions._extrapolate_tail) | Extend a polar spectrum beyond its resolved wavenumbers with a power-law tail. | Forward model |
| [`SWAN2Polar`](stereoid.oceans.waves.spectral_conversions.SWAN2Polar) | Parameters ---------- E: SWAN wave spectrum read with the wavespectra package f_s: frequency vector (1D) of SWAN wave spectrum phi_s: direction vector (1D) of SWAN wave spectrum (converted from Nautical to Cartesian convention) k: wave number vector (1D) for interpolation phi: direction vector (1D) for interpolation (radians) | Forward model |

## [stereoid.oceans.waves.wave_spectra](stereoid.oceans.waves.wave_spectra)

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

## [stereoid.polarimetry.pol_rotations](stereoid.polarimetry.pol_rotations)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`fullpol_rotation_matrix`](stereoid.polarimetry.pol_rotations.fullpol_rotation_matrix) | Comptes rotation matrix to change pol covariance matrix from one basis into another. | Forward model |
| [`monoeq2bistatic_fp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_fp) | Bistatic covariance from monostatic-equivalent NRCS, full-pol approach. | Forward model |
| [`monoeq2bistatic_dp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_dp) | Bistatic covariance from monostatic-equivalent NRCS, dual-pol approach. | Forward model |
| [`monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) | Bistatic covariance from monostatic-equivalent NRCS. | Forward model |

## [stereoid.sar_performance.filestructure](stereoid.sar_performance.filestructure)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`sarperf_files`](stereoid.sar_performance.filestructure.sarperf_files) | Construct path for SAR performance analyses Input: - main_dir | Forward model |

## [stereoid.utils.tools](stereoid.utils.tools)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`progress`](stereoid.utils.tools.progress) | Return an iterable over a range, with a progress bar if requested. | Forward model · Inversion |
| [`print_info_spec`](stereoid.utils.tools.print_info_spec) | Log which spectral components are used for a spectrum type. | Forward model |
| [`sort_dataset`](stereoid.utils.tools.sort_dataset) | Put the satellite and polarization dimensions in canonical order. | Inversion |
| [`fwhm_to_sigma`](stereoid.utils.tools.fwhm_to_sigma) | Standard deviation of a Gaussian with full width at half maximum `fwhm`. | Forward model · Inversion |
| [`nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) | Apply Gaussian smoothing without treating missing values as zeros. | Forward model · Inversion |
| [`nan_gradient_filter`](stereoid.utils.tools.nan_gradient_filter) | Estimate the gradient of noisy data that may contain NaNs. | Inversion |
| [`nan_tv_gradient`](stereoid.utils.tools.nan_tv_gradient) | Estimate the gradient of noisy data after total-variation denoising. | Inversion |
