## Environment

Follow the repository [setup instructions](https://github.com/open-dramas/stereoid/blob/master/README.rst#setting-up-your-development-environment-to-run-stereoid). Stereoid depends on the `drama` package; install it in the same Python environment as Stereoid. Optional SWAN ASCII reading requires `wavespectra`.

Install Stereoid in editable mode from the repository root when developing:

```sh
python -m pip install -e .
```

The command-line entry points are registered by [`pyproject.toml`](https://github.com/open-dramas/stereoid/blob/master/pyproject.toml). After installation, invoke them from the activated environment.

## Launch methods

### Forward model

```sh
harmulator_fwd /path/to/fwd_params.cfg
```

This calls [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd).

### Inversion

```sh
harmulator_inv /path/to/inv_params.cfg
```

This calls [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion).

### Script launcher

[`RUN_SWB_MAIN.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/RUN_SWB_MAIN.py) is an editable launcher template. Copy it to a project directory outside the Git checkout, update the configuration path for the workflow, and uncomment the matching call. The checked-in script currently has an inversion call active and the forward and LUT calls commented out. Run the project-local copy using the installed environment:

```sh
python /path/to/project/RUN_SWB_MAIN.py
```

For both forward and inversion, the script call and corresponding CLI command enter the same orchestration function. See [Forward Model](Forward-Model) or [Inversion](Inversion) for what happens after launch.

## Other registered commands

- `compute_lut /path/to/lut_params.cfg` runs the LUT workflow.
- `partition_swan` and `convert_to_netcdf` are still registered in `pyproject.toml`, but `stereoid/cli.py` no longer contains the functions they point to, so both commands fail on start. `stereoid.oceans.scene_preparation.scene_tools.partition_swan_spectra` can be called from Python instead.

The `--debug` option is accepted by the forward, inversion, and LUT commands.
