[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

*method* · **Workflows:** Forward model

```python
def RadarModel.sigma_dop(self, nrcs_v, f0)
```

Defined in [`stereoid/instrument/radar_model.py`, line 853](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L853)

Compute SNR driven Doppler uncertaity.

#### Parameters

- **nrcs_v** (ndarray): NRCS values, last dimension should have two or three elements, corresonding to the Sentinel-1 and one or two companions.
- **f0** (float): Radar carrier frequency in Hz.

#### Returns

- **ndarray**: Doppler measurement uncertainties, with same dimensions as nrcs_v.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) → [`sigma_dop`](stereoid.instrument.radar_model.RadarModel.sigma_dop)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.instrument.radar_model.RadarModel.sigma_dop_dict`](stereoid.instrument.radar_model.RadarModel.sigma_dop_dict) — Compute SNR driven Doppler uncertaity.

## Called by

- [`stereoid.instrument.radar_model.RadarModel.add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) — Add instrument errors to input data.

<details><summary>Show source</summary>

```python
    def sigma_dop(self, nrcs_v, f0):
        """Compute SNR driven Doppler uncertaity.

        Parameters
        ----------
        nrcs_v : ndarray
            NRCS values, last dimension should have two or three elements,
            corresonding to the Sentinel-1 and one or two companions.
        f0 : float
            Radar carrier frequency in Hz.

        Returns
        -------
        ndarray
            Doppler measurement uncertainties, with same dimensions as nrcs_v.

        """
        if isinstance(nrcs_v, dict):
            return self.sigma_dop_dict(nrcs_v)
        # Otherwise we run the rest of the np.ndarray based code
        if self.obs_geo.degrees:
            t_inc_m = self.obs_geo.inc_m
        else:
            t_inc_m = np.degrees(self.obs_geo.inc_m)
        try:
            atipar = self.obs_geo.swth_geo.bati2insarpar(np.radians(t_inc_m), f0=f0, ascending=self.obs_geo.ascending)
            tau_ati = np.abs(self.b_ati * atipar["dtdb"])
        except:
            tau_ati = None
        shp = nrcs_v.shape
        rshp = (int(nrcs_v.size / shp[-1]), shp[-1])
        if len(shp) == 2:
            mshp = shp[0]
        else:
            mshp = (shp[0], shp[1])
        nrcs_f = nrcs_v.reshape(rshp)
        sigma_dca = np.zeros_like(nrcs_f)
        sigma_dca[:, 0] = self.s1_dca_perf.sigma_dop(
            t_inc_m, drtls.db(nrcs_f[:, 0]).reshape(mshp)
        ).flatten()
        sigma_dca[:, 1] = self.ati_perf.sigma_dop(
            t_inc_m, drtls.db(nrcs_f[:, 1]).reshape(mshp), tau=tau_ati
        ).flatten()
        if shp[-1] == 3:
            sigma_dca[:, 2] = self.ati_perf.sigma_dop(
                t_inc_m, drtls.db(nrcs_f[:, 2]).reshape(mshp), tau=tau_ati
            ).flatten()
        return sigma_dca.reshape(shp)
```

</details>
