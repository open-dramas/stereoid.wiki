[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TopsModel`](stereoid.instrument.tops_model.TopsModel)

*method* · **Workflows:** Forward model

```python
def TopsModel._set_tops_nesz_interpolators(self, sat_name, nesz_data, inc_v)
```

Defined in [`stereoid/instrument/tops_model.py`, line 803](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L803)

Attach burst-time-dependent NESZ interpolators for one satellite.

#### Parameters

- **sat_name** (str): Satellite label used in the attribute names (`s1`, `dual` or `ati`).
- **nesz_data** (NESZdata): Performance data of that satellite.
- **inc_v** (numpy.ndarray): Incidence-angle axis in the units used by the model.

Sets attributes named `inc2<sat_name>_<field>` for the NESZ, noise and signal-power fields, overriding the 1-D interpolators of [`RadarModel`](stereoid.instrument.radar_model.RadarModel).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions) → [`TopsModel`](stereoid.instrument.tops_model.TopsModel) → [`_set_tops_nesz_interpolators`](stereoid.instrument.tops_model.TopsModel._set_tops_nesz_interpolators)

## Calls

- [`stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator`](stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator) — Build a 2-D interpolator of an NESZ field over burst time and incidence.

## Called by

- [`stereoid.instrument.tops_model.TopsModel.__init__`](stereoid.instrument.tops_model.TopsModel) — Implements a Terrain Observation by Progressive Scans (TOPS) multistatic radar model.

<details><summary>Show source</summary>

```python
    def _set_tops_nesz_interpolators(self, sat_name, nesz_data, inc_v):
        """Attach burst-time-dependent NESZ interpolators for one satellite.

        Parameters
        ----------
        sat_name : str
            Satellite label used in the attribute names (``s1``, ``dual`` or
            ``ati``).
        nesz_data : NESZdata
            Performance data of that satellite.
        inc_v : numpy.ndarray
            Incidence-angle axis in the units used by the model.

        Sets attributes named ``inc2<sat_name>_<field>`` for the NESZ, noise and
        signal-power fields, overriding the 1-D interpolators of ``RadarModel``.
        """
        field_names = (
            "nesz",
            "nesz_tap",
            "noise",
            "noise_tap",
            "sigma02pow",
            "sigma02pow_tap",
        )
        for field_name in field_names:
            interpolator = self._make_tops_nesz_interpolator(
                nesz_data,
                inc_v,
                field_name,
            )
            setattr(self, f"inc2{sat_name}_{field_name}", interpolator)
            if field_name == "sigma02pow_tap":
                setattr(self, f"inc2{sat_name}_sigma02pow_tab", interpolator)
```

</details>
