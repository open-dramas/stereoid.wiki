[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

*method* · **Workflows:** Forward model

```python
def RadarModel.add_xdop_noise(xdop, std_dop_M, std_dop_m)
```

Defined in [`stereoid/instrument/radar_model.py`, line 1006](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L1006)

Add noise to the cross-pol Doppler.

#### Parameters

- **xdop** (numpy.ndarray): Noise-free cross-pol Doppler on `(az, grg, sat)` [Hz].
- **std_dop_M, std_dop_m** (numpy.ndarray): Doppler standard deviations of the M and m channels on `(az, grg, sat)`.

#### Returns

- **xdop_noisy** (numpy.ndarray): Noisy cross-pol Doppler on `(az, grg, sat)`.
- **xdop_std** (numpy.ndarray): Standard deviation used, the geometric mean of the M and m stds.

FIXME: the geometric mean is not the Cramer-Rao bound of the cross-pol ATI phase, whose coherence also contains the M-m correlation rho.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`add_xdop_noise`](stereoid.instrument.radar_model.RadarModel.add_xdop_noise)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
    @staticmethod
    def add_xdop_noise(xdop, std_dop_M, std_dop_m):
        """Add noise to the cross-pol Doppler.

        Parameters
        ----------
        xdop : numpy.ndarray
            Noise-free cross-pol Doppler on ``(az, grg, sat)`` [Hz].
        std_dop_M, std_dop_m : numpy.ndarray
            Doppler standard deviations of the M and m channels on ``(az, grg, sat)``.

        Returns
        -------
        xdop_noisy : numpy.ndarray
            Noisy cross-pol Doppler on ``(az, grg, sat)``.
        xdop_std : numpy.ndarray
            Standard deviation used, the geometric mean of the M and m stds.

        FIXME: the geometric mean is not the Cramer-Rao bound of the cross-pol ATI
        phase, whose coherence also contains the M-m correlation rho.
        """
        xdop_std = np.sqrt(std_dop_M * std_dop_m)
        return xdop + np.random.normal(0, 1, xdop.shape) * xdop_std, xdop_std
```

</details>
