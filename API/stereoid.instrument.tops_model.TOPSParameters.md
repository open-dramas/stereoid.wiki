[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model)

*class* · **Workflows:** Forward model

```python
class TOPSParameters()
```

Defined in [`stereoid/instrument/tops_model.py`, line 34](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L34)

A class to store the TOPS burst parameters

## Methods used in these workflows

| Method | Summary |
| --- | --- |
| [`mean_ground_rectilinear_v`](stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v) | Return the mean ground velocity of the burst footprint. |

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`tops_parameters`](stereoid.instrument.tops_model.tops_parameters) → [`TOPSParameters`](stereoid.instrument.tops_model.TOPSParameters)

## Called by

- [`stereoid.instrument.tops_model.tops_parameters`](stereoid.instrument.tops_model.tops_parameters) — Build TOPS burst geometry and timing parameters for a latitude track.

<details><summary>Show source</summary>

```python
@dataclass(frozen=True)
class TOPSParameters:
    """A class to store the TOPS burst parameters"""

    burst_length: float
    overlap_length: float
    burst_duration: float
    overlap_duration: float
    nr_of_bursts: int
    inc_near: npt.NDArray
    inc_far: npt.NDArray
    r_s: npt.NDArray
    burst_sensing_duration: npt.NDArray

    def acq_az_length(self) -> float:
        return (
            self.nr_of_bursts * self.burst_length
            - (self.nr_of_bursts - 1) * self.overlap_length
        )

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
