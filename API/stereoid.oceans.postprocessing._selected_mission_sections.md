[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Forward model · Inversion

```python
def _selected_mission_sections(mission_config, params_fwd)
```

Defined in [`stereoid/oceans/postprocessing.py`, line 22](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L22)

List the mission-config sections actually used by a forward-model run.

The mission configuration file defines many alternative antenna, formation, and mode sections (e.g. several receiver antenna variants and both WM/IWS mode timings); only a handful of these are relevant to any given run, as chosen by `params_fwd`. This selects just those sections instead of dumping the whole file.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`_mission_config_table`](stereoid.oceans.postprocessing._mission_config_table) → [`_selected_mission_sections`](stereoid.oceans.postprocessing._selected_mission_sections)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`_mission_config_table`](stereoid.oceans.postprocessing._mission_config_table) → [`_selected_mission_sections`](stereoid.oceans.postprocessing._selected_mission_sections)

## Called by

- [`stereoid.oceans.postprocessing._mission_config_table`](stereoid.oceans.postprocessing._mission_config_table) — Build a report table from the mission settings selected by `params_fwd`.

<details><summary>Show source</summary>

```python
def _selected_mission_sections(mission_config, params_fwd):
    """List the mission-config sections actually used by a forward-model run.

    The mission configuration file defines many alternative antenna,
    formation, and mode sections (e.g. several receiver antenna variants and
    both WM/IWS mode timings); only a handful of these are relevant to any
    given run, as chosen by ``params_fwd``. This selects just those sections
    instead of dumping the whole file.
    """
    section_names = []

    def add(name):
        if name and name not in section_names and hasattr(mission_config, name):
            section_names.append(name)

    # Sections that apply regardless of the chosen antenna/mode
    for common_section in ("orbit", "sar", "sync_errors"):
        add(common_section)

    # Transmitter (Sentinel-1) and selected formation baseline
    add("sentinel")
    add("formation_primary")

    # Selected companion receiver antennas
    rx_cpc_name = getattr(params_fwd, "rx_cpc_name", None)
    rx_ipc_name = getattr(params_fwd, "rx_ipc_name", None)
    add(rx_cpc_name)
    add(rx_ipc_name)

    # Antenna element sub-sections referenced by the selected antennas
    for antenna_name in (rx_cpc_name, rx_ipc_name):
        if antenna_name and hasattr(mission_config, antenna_name):
            element_pattern = getattr(
                getattr(mission_config, antenna_name), "element_pattern", None
            )
            if element_pattern is not None:
                for sub_section_name in np.atleast_1d(element_pattern):
                    add(str(sub_section_name))

    # Selected acquisition mode (e.g. WM, IWS)
    add(getattr(params_fwd, "mode", None))

    return section_names
```

</details>
