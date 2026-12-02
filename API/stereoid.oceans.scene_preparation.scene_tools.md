[API](API) / `stereoid.oceans.scene_preparation.scene_tools`

Source: [`stereoid/oceans/scene_preparation/scene_tools.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/scene_tools.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) | Read, align, and derive fields for the configured input scene. | Forward model · Inversion |
| [`cut_scene`](stereoid.oceans.scene_preparation.scene_tools.cut_scene) | Crop model fields to the configured azimuth and range extent. | Forward model · Inversion |
| [`construct_swan_filepath`](stereoid.oceans.scene_preparation.scene_tools.construct_swan_filepath) | Constructs the path to the SWAN netCDF file. | Forward model |
| [`prepare_wave_spectrum`](stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum) | Read the long-wave spectra and prepare them for the forward model. | Forward model |
| [`read_swan_spectra`](stereoid.oceans.scene_preparation.scene_tools.read_swan_spectra) | Read a SWAN spectrum and select the model area used by the scene. | Forward model |
| [`project_deep_currents`](stereoid.oceans.scene_preparation.scene_tools.project_deep_currents) | Estimate interior currents by smoothing the surface-current fields. | Forward model · Inversion |
