[API](API) / `stereoid.oceans.postprocessing`

Source: [`stereoid/oceans/postprocessing.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`_selected_mission_sections`](stereoid.oceans.postprocessing._selected_mission_sections) | List the mission-config sections actually used by a forward-model run. | Forward model · Inversion |
| [`_mission_config_table`](stereoid.oceans.postprocessing._mission_config_table) | Build a report table from the mission settings selected by `params_fwd`. | Forward model · Inversion |
| [`_magnitude_direction_rmse`](stereoid.oceans.postprocessing._magnitude_direction_rmse) | RMSE of the vector magnitude (same units as input) and of the direction (degrees). | Inversion |
| [`_side_by_side_tables`](stereoid.oceans.postprocessing._side_by_side_tables) | Two compact Parameter/Value tables placed next to each other, centred. | Inversion |
| [`_density_heatmap`](stereoid.oceans.postprocessing._density_heatmap) | Plot y against x as a log-count 2D histogram with a small inset colorbar (bottom-right). | Inversion |
| [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) | Create a PDF summary report for a completed inversion run. | Inversion |
| [`_wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) | Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader). | Forward model |
| [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) | Create a PDF summary report for a completed forward-model run. | Forward model |
| [`add_fig_to_pdf`](stereoid.oceans.postprocessing.add_fig_to_pdf) | Convert a Matplotlib figure to a ReportLab Image that fits inside max_width x max_height points, preserving the figure's aspect ratio. With `adjust=False` the figure keeps its own layout. | Forward model · Inversion |
