[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo)

*method* · **Workflows:** Forward model · Inversion

```python
def ObsGeo.radians(self, dd)
```

Defined in [`stereoid/instrument/radar_model.py`, line 164](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L164)

Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.

#### Parameters

- **dd** (float or ndarray): The angle that is to be converted to radians (could potentially already be in radians).

#### Returns

- **float or ndarray**: `dd` in radians.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`radians`](stereoid.instrument.radar_model.ObsGeo.radians)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_California`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_California) → [`radians`](stereoid.instrument.radar_model.ObsGeo.radians)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.

## Called by

- [`stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations`](stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations) — Construct an observation geometry from a companion-polarization geometry.
- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.instrument.radar_model.RadarModel.__init__`](stereoid.instrument.radar_model.RadarModel) — Implements the STEREOID/Harmomy multistatic radar model.
- [`stereoid.instrument.radar_model.RadarModel.add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) — Add instrument errors to input data.
- [`stereoid.instrument.radar_model.RadarModel.sigma_dop`](stereoid.instrument.radar_model.RadarModel.sigma_dop) — Compute SNR driven Doppler uncertaity.
- [`stereoid.instrument.radar_model.RadarModel.sigma_dop_dict`](stereoid.instrument.radar_model.RadarModel.sigma_dop_dict) — Compute SNR driven Doppler uncertaity.
- [`stereoid.oceans.inversion.retrieval_tools.retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) — Find per-pixel wind and inverse wave age by minimizing GMF residuals.
- [`stereoid.oceans.postprocessing._wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) — Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader).
- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_California`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_California) — Read wind, surface-current, and ancillary fields from a California MAT file.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_DALES_KNMI`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_DALES_KNMI) — Read a KNMI DALES large-eddy-simulation wind scene.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_ifremer) — Read the inputs from the Ifremer scene on the west coast of France, clean them and return a dictionary variables in the form that the workbench expects.
- [`stereoid.oceans.scene_preparation.read_scenarios.read_scenario_med`](stereoid.oceans.scene_preparation.read_scenarios.read_scenario_med) — Read the inputs from Mediteranean CROCO model and return a dictionary variables in the form that the workbench expects.
- [`stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer) — Sparse scene with one cell per Sentinel-1 wave mode imagette.
- [`stereoid.oceans.waves.wave_spectra.DandP_spread`](stereoid.oceans.waves.wave_spectra.DandP_spread) — Parameters ---------- k theta u_10 fetch

<details><summary>Show source</summary>

```python
    def radians(self, dd):
        """
        Checks if the class is instantiated with `degrees` set, potentially
        converts `dd` to radians and returns angle `dd`.
        The method only converts if we are working in degrees (`self.degrees` is
        set), in which case it is assumed that `dd` is passed in degrees.

        Parameters
        ----------
        dd : float or ndarray
            The angle that is to be converted to radians (could potentially
            already be in radians).

        Returns
        -------
        float or ndarray
            `dd` in radians.
        """
        if self.degrees:
            return np.radians(dd)
        else:
            return dd
```

</details>
