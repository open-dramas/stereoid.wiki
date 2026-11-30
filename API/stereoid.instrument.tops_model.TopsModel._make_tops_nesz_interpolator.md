[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TopsModel`](stereoid.instrument.tops_model.TopsModel)

*method* · **Workflows:** Forward model

```python
def TopsModel._make_tops_nesz_interpolator(self, nesz_data, inc_v, field_name)
```

Defined in [`stereoid/instrument/tops_model.py`, line 778](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L778)

Build a 2-D interpolator of an NESZ field over burst time and incidence.

#### Parameters

- **nesz_data** (NESZdata): Performance data with a `t_in_burst` axis.
- **inc_v** (numpy.ndarray): Incidence-angle axis of the performance data.
- **field_name** (str): Name of the NESZ-data field to interpolate.

#### Returns

- **scipy.interpolate.RegularGridInterpolator**: Linear interpolator that extrapolates outside the grid.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions) → [`TopsModel`](stereoid.instrument.tops_model.TopsModel) → [`_set_tops_nesz_interpolators`](stereoid.instrument.tops_model.TopsModel._set_tops_nesz_interpolators) → [`_make_tops_nesz_interpolator`](stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator)

## Calls

- [`stereoid.instrument.tops_model.TopsModel._nesz_field`](stereoid.instrument.tops_model.TopsModel._nesz_field) — Return an NESZ-data field, accepting the legacy `sigma02pow_tab` name.

## Called by

- [`stereoid.instrument.tops_model.TopsModel._set_tops_nesz_interpolators`](stereoid.instrument.tops_model.TopsModel._set_tops_nesz_interpolators) — Attach burst-time-dependent NESZ interpolators for one satellite.

<details><summary>Show source</summary>

```python
    def _make_tops_nesz_interpolator(self, nesz_data, inc_v, field_name):
        """Build a 2-D interpolator of an NESZ field over burst time and incidence.

        Parameters
        ----------
        nesz_data : NESZdata
            Performance data with a ``t_in_burst`` axis.
        inc_v : numpy.ndarray
            Incidence-angle axis of the performance data.
        field_name : str
            Name of the NESZ-data field to interpolate.

        Returns
        -------
        scipy.interpolate.RegularGridInterpolator
            Linear interpolator that extrapolates outside the grid.
        """
        return RegularGridInterpolator(
            (nesz_data.t_in_burst, inc_v),
            self._nesz_field(nesz_data, field_name),
            method="linear",
            bounds_error=False,
            fill_value=None,
        )
```

</details>
