[API](API) / `stereoid.instrument.tops_model`

Source: [`stereoid/instrument/tops_model.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py)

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
