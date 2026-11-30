[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TOPSParameters`](stereoid.instrument.tops_model.TOPSParameters)

*method* · **Workflows:** Forward model

```python
def TOPSParameters.mean_ground_rectilinear_v(self) -> float
```

Defined in [`stereoid/instrument/tops_model.py`, line 53](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L53)

Return the mean ground velocity of the burst footprint.

#### Returns

- **float**: Burst length divided by burst duration, in metres per second.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`mean_ground_rectilinear_v`](stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v)

## Called by

- [`stereoid.instrument.tops_model.TOPSAcquisitions.extract_subswath`](stereoid.instrument.tops_model.TOPSAcquisitions.extract_subswath) — Extract a specific subswath from the given dataset.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_burst`](stereoid.instrument.tops_model.TOPSAcquisitions.get_burst) — Retrieve a specific burst from the given subswath dataset.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
    def mean_ground_rectilinear_v(self) -> float:
        """Return the mean ground velocity of the burst footprint.

        Returns
        -------
        float
            Burst length divided by burst duration, in metres per second.
        """
        return self.burst_length / self.burst_duration
```

</details>
