[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Inversion

```python
def _side_by_side_tables(left_rows, right_rows)
```

Defined in [`stereoid/oceans/postprocessing.py`, line 135](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L135)

Two compact Parameter/Value tables placed next to each other, centred.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`_side_by_side_tables`](stereoid.oceans.postprocessing._side_by_side_tables)

## Called by

- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def _side_by_side_tables(left_rows, right_rows):
    """Two compact Parameter/Value tables placed next to each other, centred."""
    compact_style = TableStyle([
        ("BACKGROUND", (0, 0), (-1, 0), colors.lightgrey),
        ("GRID", (0, 0), (-1, -1), 0.5, colors.grey),
        ("ALIGN", (0, 0), (-1, -1), "CENTER"),
        ("FONTSIZE", (0, 0), (-1, -1), 8),
        ("LEADING", (0, 0), (-1, -1), 9.5),
        ("TOPPADDING", (0, 0), (-1, -1), 1.5),
        ("BOTTOMPADDING", (0, 0), (-1, -1), 2.5),
        ("LEFTPADDING", (0, 0), (-1, -1), 4),
        ("RIGHTPADDING", (0, 0), (-1, -1), 4),
    ])
    tables = [Table([["Parameter", "Value"]] + rows, style=compact_style)
              for rows in (left_rows, right_rows)]
    table = Table([tables], hAlign='CENTER', colWidths=[t.wrap(0, 0)[0] + 12 for t in tables])
    table.setStyle(TableStyle([
        ('VALIGN', (0, 0), (-1, -1), 'TOP'),
        ('LEFTPADDING', (0, 0), (-1, -1), 6),
        ('RIGHTPADDING', (0, 0), (-1, -1), 6),
        ('TOPPADDING', (0, 0), (-1, -1), 0),
        ('BOTTOMPADDING', (0, 0), (-1, -1), 0),
    ]))
    return table
```

</details>
