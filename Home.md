Stereoid is the Harmony Scientific Workbench for preparing ocean scenes, simulating radar observations, and retrieving wind and surface-current fields. This guide is organized as a small repository wiki: each page is Markdown and can be read directly in the repository browser.

## Start here

- [Running Stereoid](Running-Stereoid): environment, launch methods, and where to put run configurations.
- [Forward Model](Forward-Model): inputs, processing stages, configuration options, and outputs.
- [Inversion](Inversion): required products, retrieval stages, settings, and current caveats.
- [Configuration](Configuration): key parameters and template guidance.
- [Function Reference](Function-Reference): entry points and links to the documented implementation.

## Workflows at a glance

### Forward model

<img src="https://github.com/open-dramas/stereoid/raw/master/docs/images/L1_flowchart.jpg" alt="Forward model processing chain" width="60%">

### Retrieval

<img src="https://github.com/open-dramas/stereoid/raw/master/docs/images/L2_flowchart.jpg" alt="Retrieval processing chain" width="60%">

The CLI and `RUN_SWB_MAIN.py` are alternate launchers. For a given workflow they call the same orchestration function, so the computational path is the same.

## Configuration templates

Start from the templates under [`PAR/`](https://github.com/open-dramas/stereoid/tree/master/PAR):

- [`fwd_params_template.cfg`](https://github.com/open-dramas/stereoid/blob/master/PAR/fwd_params_template.cfg)
- [`fwd_params_wv_mode_ifremer_template.cfg`](https://github.com/open-dramas/stereoid/blob/master/PAR/fwd_params_wv_mode_ifremer_template.cfg) (Sentinel-1 wave mode imagettes)
- [`inv_params_template.cfg`](https://github.com/open-dramas/stereoid/blob/master/PAR/inv_params_template.cfg)
- [`lut_params_template.cfg`](https://github.com/open-dramas/stereoid/blob/master/PAR/lut_params_template.cfg)

Copy a template to a project directory that is not version-controlled, then replace its placeholder paths and run-specific values. Do not store site-specific data paths in the checked-in templates.

## Browse the API

- **Forward model:** start at [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) (137 documented functions)
- **Inversion:** start at [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) (60 documented functions)
- [All API pages](API), grouped by module
