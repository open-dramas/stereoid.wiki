[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo)

*method* · **Workflows:** Forward model

```python
def ObsGeo.get_angles_at_index(self, key)
```

Defined in [`stereoid/instrument/radar_model.py`, line 78](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L78)

Return the observation angles at an array index.

#### Parameters

- **key** (sequence of int): Index into the angle arrays, for example `(i_az, i_grg)`.

#### Returns

- **ObsGeoAngles**: Named tuple of `inc_m`, `inc_b` and `bist_ang` at `key`.

Angles stored as scalars are returned unchanged; only array-valued angles are indexed.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`get_angles_at_index`](stereoid.instrument.radar_model.ObsGeo.get_angles_at_index)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
    def get_angles_at_index(self, key):
        """Return the observation angles at an array index.

        Parameters
        ----------
        key : sequence of int
            Index into the angle arrays, for example ``(i_az, i_grg)``.

        Returns
        -------
        ObsGeoAngles
            Named tuple of ``inc_m``, ``inc_b`` and ``bist_ang`` at ``key``.

        Angles stored as scalars are returned unchanged; only array-valued angles
        are indexed.
        """
        # fields of ObsGeoAngles are: inc_m, inc_b, bist_ang
        angles = (self.inc_m, self.inc_b, self.bist_ang)
        indexed_angles = []
        for angle in angles:
            try:
                indexed_angles.append(angle[tuple(key)])
            except TypeError:  # object is not subscriptable
                indexed_angles.append(angle) # index only properties that are arrays
        return ObsGeoAngles(*indexed_angles)
```

</details>
