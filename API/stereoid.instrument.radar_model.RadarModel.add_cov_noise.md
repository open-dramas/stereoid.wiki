[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

*method* · **Workflows:** Forward model

```python
def RadarModel.add_cov_noise(self, cov, std_nrcs_M, std_nrcs_m, n_looks, sats)
```

Defined in [`stereoid/instrument/radar_model.py`, line 963](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L963)

Add estimation noise and calibration error to the M-m cross-covariance.

#### Parameters

- **cov** (numpy.ndarray): Noise-free complex cross-covariance c = &lt;M m*&gt; on `(az, grg, sat)`, with the same normalization as the NRCS.
- **std_nrcs_M, std_nrcs_m** (numpy.ndarray): NRCS standard deviations of the M and m channels on `(az, grg, sat)`. They are (sigma0 + NESZ) / sqrt(n_looks).
- **n_looks** (float): Effective number of looks behind `std_nrcs_M` and `std_nrcs_m`.
- **sats** (sequence of str): Satellite labels along the last axis, used to select the gain errors.

#### Returns

- **cov_noisy** (numpy.ndarray): Noisy, calibrated cross-covariance on `(az, grg, sat)`.
- **cov_std** (numpy.ndarray): Total standard deviation sqrt(P_M P_m / n_looks) of the estimate.

```
With P = sigma0 + NESZ per channel, the estimate of c from N looks has total
variance P_M P_m / N and pseudo-variance c^2 / N. Along the phase of c the
variance is P_M P_m (1 + rho^2) / (2N), across it P_M P_m (1 - rho^2) / (2N),
where rho = |c| / sqrt(P_M P_m) is the M-m correlation. Since
cov_std = sqrt(P_M P_m / N), rho = |c| / (cov_std sqrt(N)).
```

The same gain error as the NRCS is applied. It is equal for M and m, so c scales by sqrt(g_M g_m) = g.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`add_cov_noise`](stereoid.instrument.radar_model.RadarModel.add_cov_noise)

## Calls

- [`stereoid.instrument.radar_model.RadarModel.gain_err_fact`](stereoid.instrument.radar_model.RadarModel.gain_err_fact) — Two-way gain (calibration) error factor applied to the NRCS of one satellite.

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
    def add_cov_noise(self, cov, std_nrcs_M, std_nrcs_m, n_looks, sats):
        """Add estimation noise and calibration error to the M-m cross-covariance.

        Parameters
        ----------
        cov : numpy.ndarray
            Noise-free complex cross-covariance c = <M m*> on ``(az, grg, sat)``, with
            the same normalization as the NRCS.
        std_nrcs_M, std_nrcs_m : numpy.ndarray
            NRCS standard deviations of the M and m channels on ``(az, grg, sat)``.
            They are (sigma0 + NESZ) / sqrt(n_looks).
        n_looks : float
            Effective number of looks behind ``std_nrcs_M`` and ``std_nrcs_m``.
        sats : sequence of str
            Satellite labels along the last axis, used to select the gain errors.

        Returns
        -------
        cov_noisy : numpy.ndarray
            Noisy, calibrated cross-covariance on ``(az, grg, sat)``.
        cov_std : numpy.ndarray
            Total standard deviation sqrt(P_M P_m / n_looks) of the estimate.

        With P = sigma0 + NESZ per channel, the estimate of c from N looks has total
        variance P_M P_m / N and pseudo-variance c^2 / N. Along the phase of c the
        variance is P_M P_m (1 + rho^2) / (2N), across it P_M P_m (1 - rho^2) / (2N),
        where rho = |c| / sqrt(P_M P_m) is the M-m correlation. Since
        cov_std = sqrt(P_M P_m / N), rho = |c| / (cov_std sqrt(N)).

        The same gain error as the NRCS is applied. It is equal for M and m, so c
        scales by sqrt(g_M g_m) = g.
        """
        cov_std = np.sqrt(std_nrcs_M * std_nrcs_m)
        with np.errstate(invalid='ignore', divide='ignore'):
            rho = np.clip(np.abs(cov) / (cov_std * np.sqrt(n_looks)), 0, 1)
        std_par  = cov_std * np.sqrt((1 + rho**2) / 2)
        std_perp = cov_std * np.sqrt((1 - rho**2) / 2)
        noise    = np.exp(1j * np.angle(cov)) * (std_par * np.random.normal(0, 1, cov.shape)
                                                 + 1j * std_perp * np.random.normal(0, 1, cov.shape))
        gain     = np.array([self.gain_err_fact(s) for s in sats])
        return (cov + noise) / gain, cov_std
```

</details>
