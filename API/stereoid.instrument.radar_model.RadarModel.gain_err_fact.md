[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

*method* · **Workflows:** Forward model

```python
def RadarModel.gain_err_fact(self, sat)
```

Defined in [`stereoid/instrument/radar_model.py`, line 943](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L943)

Two-way gain (calibration) error factor applied to the NRCS of one satellite.

#### Parameters

- **sat** (str): Satellite label, `S1`, `HA` or `HB`.

#### Returns

- **float**: Product of the transmit and receive gain error factors (linear).

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`gain_err_fact`](stereoid.instrument.radar_model.RadarModel.gain_err_fact)

## Called by

- [`stereoid.instrument.radar_model.RadarModel.add_cov_noise`](stereoid.instrument.radar_model.RadarModel.add_cov_noise) — Add estimation noise and calibration error to the M-m cross-covariance.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
    def gain_err_fact(self, sat):
        """Two-way gain (calibration) error factor applied to the NRCS of one satellite.

        Parameters
        ----------
        sat : str
            Satellite label, ``S1``, ``HA`` or ``HB``.

        Returns
        -------
        float
            Product of the transmit and receive gain error factors (linear).
        """
        rx = {
            'S1': self.s1_gain_err_fact_rx,
            'HA': self.hrmny_a_gain_err_fact_rx,
            'HB': self.hrmny_b_gain_err_fact_rx,
        }[str(sat)]
        return self.s1_gain_err_fact_tx * rx
```

</details>
