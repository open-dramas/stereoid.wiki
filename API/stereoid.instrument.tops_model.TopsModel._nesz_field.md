[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TopsModel`](stereoid.instrument.tops_model.TopsModel)

*method* · **Workflows:** Forward model

```python
def TopsModel._nesz_field(nesz_data, field_name)
```

Defined in [`stereoid/instrument/tops_model.py`, line 758](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L758)

Return an NESZ-data field, accepting the legacy `sigma02pow_tab` name.

#### Parameters

- **nesz_data** (NESZdata): Performance data.
- **field_name** (str): Requested field name.

#### Returns

- **numpy.ndarray**: The requested field. `sigma02pow_tab` is returned for `sigma02pow_tap` when only the older spelling exists.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions) → [`TopsModel`](stereoid.instrument.tops_model.TopsModel) → [`_set_tops_nesz_interpolators`](stereoid.instrument.tops_model.TopsModel._set_tops_nesz_interpolators) → [`_make_tops_nesz_interpolator`](stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator) → [`_nesz_field`](stereoid.instrument.tops_model.TopsModel._nesz_field)

## Called by

- [`stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator`](stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator) — Build a 2-D interpolator of an NESZ field over burst time and incidence.

<details><summary>Show source</summary>

```python
    @staticmethod
    def _nesz_field(nesz_data, field_name):
        """Return an NESZ-data field, accepting the legacy ``sigma02pow_tab`` name.

        Parameters
        ----------
        nesz_data : NESZdata
            Performance data.
        field_name : str
            Requested field name.

        Returns
        -------
        numpy.ndarray
            The requested field. ``sigma02pow_tab`` is returned for
            ``sigma02pow_tap`` when only the older spelling exists.
        """
        if field_name == "sigma02pow_tap" and not hasattr(nesz_data, field_name):
            return getattr(nesz_data, "sigma02pow_tab")
        return getattr(nesz_data, field_name)
```

</details>
