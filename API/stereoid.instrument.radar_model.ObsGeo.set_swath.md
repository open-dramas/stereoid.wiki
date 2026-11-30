[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo)

*method* · **Workflows:** Forward model

```python
def ObsGeo.set_swath(self, inc_near, gr_v)
```

Defined in [`stereoid/instrument/radar_model.py`, line 223](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L223)

Sets the observation geometry for a set of ground range points with respect to the swath's near-range incident angle.

The method computes the array of incidence angles that is defined by `inc_near` and the ground range vector `gr_v` and sets `inc_m` to this array. Setting `inc_m` calls the property's setter which recomputes `inc_b` and `bist_ang` to match the new main incidence angle.

#### Parameters

- **inc_near**: float incident angle at begin of swath
- **gr_v**: ndarray matrix of ground ranges, with zero at `inc_near`

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`set_swath`](stereoid.instrument.radar_model.ObsGeo.set_swath)

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
    def set_swath(self, inc_near, gr_v):
        """
        Sets the observation geometry for a set of ground range points with
        respect to the swath's near-range incident angle.

        The method computes the array of incidence angles that is defined by
        `inc_near` and the ground range vector `gr_v` and sets `inc_m` to this
        array. Setting `inc_m` calls the property's setter which recomputes
        `inc_b` and `bist_ang` to match the new main incidence angle.

        Parameters
        ----------
        inc_near: float
            incident angle at begin of swath
        gr_v: ndarray
            matrix of ground ranges, with zero at `inc_near`
        """
        qgeo = QuickRadarGeometry(self.h_orb, degrees=self.degrees)
        gr0 = qgeo.inc_to_gr(inc_near)
        self.gr = gr_v + gr0
        inc = qgeo.gr_to_inc(self.gr)
        dinc = inc_near - qgeo.gr_to_inc(gr0)  # To fix numerical errors
        self.inc_m = inc + dinc
```

</details>
