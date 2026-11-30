[API](API) / `stereoid.oceans.io.write_tools`

Source: [`stereoid/oceans/io/write_tools.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/write_tools.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`save_l1b`](stereoid.oceans.io.write_tools.save_l1b) | Write selected L1b variables to the configured run directory. | Forward model |
| [`save_l1c`](stereoid.oceans.io.write_tools.save_l1c) | Write selected L1c SAR-spectrum products to the run directory. | Forward model |
| [`save_L2`](stereoid.oceans.io.write_tools.save_L2) | Write retrieved wind/current fields and optional residuals as L2 NetCDF. | Inversion |
| [`make_compressed_icsm`](stereoid.oceans.io.write_tools.make_compressed_icsm) | Reduce the storage size of an ICSM (SAR spectra) dataset. | Forward model |
| [`quantize_significant`](stereoid.oceans.io.write_tools.quantize_significant) | Quantize array `x` to `sig` significant digits (relative precision). | Forward model |
| [`_format_cfg_value`](stereoid.oceans.io.write_tools._format_cfg_value) | Format a value as text that `drama.io.cfg.ConfigFile` can read back. | Forward model |
| [`save_config`](stereoid.oceans.io.write_tools.save_config) | Save a forward-model configuration alongside its run outputs. | Forward model |
