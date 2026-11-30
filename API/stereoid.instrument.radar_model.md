[API](API) / `stereoid.instrument.radar_model`

Source: [`stereoid/instrument/radar_model.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py)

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
