[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Forward model · Inversion

```python
def _mission_config_table(mission_config_file, params_fwd, doc, styles)
```

Defined in [`stereoid/oceans/postprocessing.py`, line 71](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L71)

Build a report table from the mission settings selected by `params_fwd`.

#### Parameters

- **mission_config_file** (str or os.PathLike): Path to the mission configuration file.
- **params_fwd** (drama.io.cfg.ConfigFile): Forward-model configuration used to pick the relevant antenna, formation, and mode sections out of the mission configuration.
- **doc** (reportlab.platypus.SimpleDocTemplate): Report document providing available table width.
- **styles** (reportlab.lib.styles.StyleSheet1): ReportLab styles used to format table cells.

#### Returns

- **reportlab.platypus.Table**: Formatted table of configuration sections, parameter names, and values.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`_mission_config_table`](stereoid.oceans.postprocessing._mission_config_table)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`_mission_config_table`](stereoid.oceans.postprocessing._mission_config_table)

## Calls

- [`stereoid.oceans.postprocessing._selected_mission_sections`](stereoid.oceans.postprocessing._selected_mission_sections) — List the mission-config sections actually used by a forward-model run.

## Called by

- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def _mission_config_table(mission_config_file, params_fwd, doc, styles):
    """Build a report table from the mission settings selected by ``params_fwd``.

    Parameters
    ----------
    mission_config_file : str or os.PathLike
        Path to the mission configuration file.
    params_fwd : drama.io.cfg.ConfigFile
        Forward-model configuration used to pick the relevant antenna,
        formation, and mode sections out of the mission configuration.
    doc : reportlab.platypus.SimpleDocTemplate
        Report document providing available table width.
    styles : reportlab.lib.styles.StyleSheet1
        ReportLab styles used to format table cells.

    Returns
    -------
    reportlab.platypus.Table
        Formatted table of configuration sections, parameter names, and values.
    """
    mission_config = cfg.ConfigFile(mission_config_file)
    normal = styles["BodyText"]
    rows = [[
        Paragraph("Section", normal),
        Paragraph("Parameter", normal),
        Paragraph("Value", normal),
    ]]

    for section_name in _selected_mission_sections(mission_config, params_fwd):
        section = getattr(mission_config, section_name)
        for parameter_name in section.elements:
            if parameter_name in {"we_tx_phase_1", "we_tx_phase_2", "we_tx_phase_3"}:
                continue
            value = getattr(section, parameter_name)
            if isinstance(value, np.ndarray):
                value = np.array2string(value, separator=", ")
            rows.append([
                Paragraph(escape(section_name), normal),
                Paragraph(escape(parameter_name), normal),
                Paragraph(escape(str(value)).replace("\n", "<br/>"), normal),
            ])

    table = Table(
        rows,
        colWidths=[0.32 * doc.width, 0.28 * doc.width, 0.40 * doc.width],
        repeatRows=1,
    )
    table.setStyle(TableStyle([
        ("BACKGROUND", (0, 0), (-1, 0), colors.lightgrey),
        ("GRID", (0, 0), (-1, -1), 0.5, colors.grey),
        ("VALIGN", (0, 0), (-1, -1), "TOP"),
        ("LEFTPADDING", (0, 0), (-1, -1), 4),
        ("RIGHTPADDING", (0, 0), (-1, -1), 4),
        ("TOPPADDING", (0, 0), (-1, -1), 3),
        ("BOTTOMPADDING", (0, 0), (-1, -1), 3),
    ]))
    return table
```

</details>
