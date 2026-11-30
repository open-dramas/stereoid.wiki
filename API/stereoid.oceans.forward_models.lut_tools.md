[API](API) / `stereoid.oceans.forward_models.lut_tools`

Source: [`stereoid/oceans/forward_models/lut_tools.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/lut_tools.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) | Interpolate a polar wind GMF onto a Cartesian wind-vector grid. | Inversion |
| [`mirror_lut_orbit`](stereoid.oceans.forward_models.lut_tools.mirror_lut_orbit) | Convert a Cartesian LUT between ascending and descending geometry. | Inversion |
| [`lut_pol2cart`](stereoid.oceans.forward_models.lut_tools.lut_pol2cart) | Transform a polar wind LUT to Cartesian coordinates and resample its axes. | Inversion |
| [`lut_xr2np`](stereoid.oceans.forward_models.lut_tools.lut_xr2np) | Convert a prepared xarray GMF into cached NumPy lookup arrays. | Inversion |
