[API](API) / `stereoid.oceans.scene_preparation.read_scenarios`

Source: [`stereoid/oceans/scene_preparation/read_scenarios.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios.py)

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
