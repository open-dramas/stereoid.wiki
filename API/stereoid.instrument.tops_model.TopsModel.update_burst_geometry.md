[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TopsModel`](stereoid.instrument.tops_model.TopsModel)

*method* · **Workflows:** Forward model

```python
def TopsModel.update_burst_geometry(self, t_in_bs: Union[float, npt.ArrayLike], posting: float, obs_geo: ObsGeo)
```

Defined in [`stereoid/instrument/tops_model.py`, line 873](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L873)

Update the model for a new burst without rebuilding it.

#### Parameters

- **t_in_bs** (float or array_like): Zero-Doppler time within the burst in seconds.
- **posting** (float): Sample posting of the burst in metres.
- **obs_geo** (ObsGeo): Observation geometry of the burst.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) → [`update_burst_geometry`](stereoid.instrument.tops_model.TopsModel.update_burst_geometry)

## Called by

- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) — Apply the TOPS radar noise model to every burst of a subswath.

<details><summary>Show source</summary>

```python
    def update_burst_geometry(
        self,
        t_in_bs: Union[float, npt.ArrayLike],
        posting: float,
        obs_geo: ObsGeo,
    ):
        """Update the model for a new burst without rebuilding it.

        Parameters
        ----------
        t_in_bs : float or array_like
            Zero-Doppler time within the burst in seconds.
        posting : float
            Sample posting of the burst in metres.
        obs_geo : ObsGeo
            Observation geometry of the burst.
        """
        self.t_in_bs = t_in_bs
        self.posting = posting
        self.obs_geo = obs_geo
```

</details>
