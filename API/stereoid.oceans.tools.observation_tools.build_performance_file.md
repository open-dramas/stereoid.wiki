[API](API) / [stereoid.oceans.tools.observation_tools](stereoid.oceans.tools.observation_tools)

*function* · **Workflows:** Forward model

```python
def build_performance_file(par)
```

Defined in [`stereoid/oceans/tools/observation_tools.py`, line 70](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/tools/observation_tools.py#L70)

Load radar-performance file references for the forward-model sensors.

#### Parameters

- **par** (drama.io.cfg.ConfigFile): Forward-model configuration with mission, receiver, and mode settings.

#### Returns

- **tuple**: Performance data for the dual-pol companion, ATI companion, and Sentinel-1, in that order.

The function resolves the performance files used later when simulating instrument noise.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`build_performance_file`](stereoid.oceans.tools.observation_tools.build_performance_file)

## Calls

- [`stereoid.sar_performance.filestructure.sarperf_files`](stereoid.sar_performance.filestructure.sarperf_files) — Construct path for SAR performance analyses Input: - main_dir

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.
- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def build_performance_file(par):
    """Load radar-performance file references for the forward-model sensors.

    Parameters
    ----------
    par : drama.io.cfg.ConfigFile
        Forward-model configuration with mission, receiver, and mode settings.

    Returns
    -------
    tuple
        Performance data for the dual-pol companion, ATI companion, and
        Sentinel-1, in that order.

    The function resolves the performance files used later when simulating
    instrument noise.
    """
    fstr_dual = sar_perf.sarperf_files(
        par.main_path, par.rx_cpc_name, mode=par.mode, parpath=par.mission_config_file
    )
    fstr_ati = sar_perf.sarperf_files(
        par.main_path, par.rx_ipc_name, mode=par.mode, parpath=par.mission_config_file
    )
    fstr_s1 = sar_perf.sarperf_files(
        par.main_path,
        "sentinel",
        is_bistatic=False,
        mode=par.mode,
        parpath=par.mission_config_file,
    )
    return fstr_dual, fstr_ati, fstr_s1
```

</details>
