[API](API) / [stereoid.oceans.io.write_tools](stereoid.oceans.io.write_tools)

*function* · **Workflows:** Forward model

```python
def save_config(par, filename=None)
```

Defined in [`stereoid/oceans/io/write_tools.py`, line 930](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/io/write_tools.py#L930)

Save a forward-model configuration alongside its run outputs.

#### Parameters

- **par** (drama.io.cfg.ConfigFile): Configuration used for the forward-model run.
- **filename** (str or os.PathLike, optional): Destination path. Defaults to `<par.run_dir>/cfg/fwd_params.cfg`.

The configured mission file is copied to the same directory as `mission_config.cfg`.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`save_config`](stereoid.oceans.io.write_tools.save_config)

## Calls

- [`stereoid.oceans.io.write_tools._format_cfg_value`](stereoid.oceans.io.write_tools._format_cfg_value) — Format a value as text that `drama.io.cfg.ConfigFile` can read back.

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def save_config(par, filename=None):
    """Save a forward-model configuration alongside its run outputs.

    Parameters
    ----------
    par : drama.io.cfg.ConfigFile
        Configuration used for the forward-model run.
    filename : str or os.PathLike, optional
        Destination path. Defaults to ``<par.run_dir>/cfg/fwd_params.cfg``.

    The configured mission file is copied to the same directory as
    ``mission_config.cfg``.
    """
    if filename is None:
        run_dir = getattr(par, "run_dir", None)
        if run_dir is None:
            raise ValueError("par.run_dir must be set when filename is not provided.")
        filename = os.path.join(run_dir, "cfg", "fwd_params.cfg")

    filename = os.fspath(filename)
    config_dir = os.path.dirname(os.path.abspath(filename))
    mission_config = getattr(par, "mission_config_file", None)
    if mission_config is None:
        raise ValueError("par.mission_config_file must be set to save the mission config.")
    mission_config = os.fspath(mission_config)
    mission_copy = os.path.join(config_dir, 'mission_config.cfg')
    if os.path.realpath(mission_copy) == os.path.realpath(filename):
        raise ValueError("Mission config and forward config would have the same output path.")

    os.makedirs(config_dir, exist_ok=True)
    if os.path.realpath(mission_config) != os.path.realpath(mission_copy):
        shutil.copy2(mission_config, mission_copy)

    with open(filename, "w") as config_file:
        for section in par.sections:
            if section is par:
                section_config = par
            else:
                config_file.write(f"[{section}]\n")
                section_config = getattr(par, section)

            for name in section_config.elements:
                value = getattr(section_config, name)
                config_file.write(f"{name} = {_format_cfg_value(value, name)}\n")
            config_file.write("\n")
```

</details>
