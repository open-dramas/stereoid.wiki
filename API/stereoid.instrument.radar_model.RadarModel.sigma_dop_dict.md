[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

*method* · **Workflows:** Forward model

```python
def RadarModel.sigma_dop_dict(self, nrcs_v: dict, f0) -> dict
```

Defined in [`stereoid/instrument/radar_model.py`, line 902](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L902)

Compute SNR driven Doppler uncertaity.

#### Parameters

- **nrcs_v** (ndarray): NRCS values, last dimension should have two or three elements, corresonding to the Sentinel-1 and one or two companions.
- **f0** (float): Radar carrier frequency in Hz.

#### Returns

- **ndarray**: Doppler measurement uncertainties, with same dimensions as nrcs_v.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) → [`sigma_dop`](stereoid.instrument.radar_model.RadarModel.sigma_dop) → [`sigma_dop_dict`](stereoid.instrument.radar_model.RadarModel.sigma_dop_dict)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.

## Called by

- [`stereoid.instrument.radar_model.RadarModel.sigma_dop`](stereoid.instrument.radar_model.RadarModel.sigma_dop) — Compute SNR driven Doppler uncertaity.

<details><summary>Show source</summary>

```python
    def sigma_dop_dict(self, nrcs_v: dict, f0) -> dict:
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
        if self.obs_geo.degrees:
            t_inc_m = self.obs_geo.inc_m
        else:
            t_inc_m = np.degrees(self.obs_geo.inc_m)
        try:
            atipar = self.obs_geo.swth_geo.bati2insarpar(np.radians(t_inc_m), f0=f0, ascending=self.obs_geo.ascending)
            tau_ati = np.abs(self.b_ati * atipar["dtdb"])
        except:
            tau_ati = None
        listkey = list(nrcs_v.keys())
        shp = nrcs_v[listkey[0]].shape
        rshp = nrcs_v[listkey[0]].size
        sigma_dca = {}
        for key in nrcs_v.keys():
            nrcs_f = nrcs_v[key].reshape(rshp)
            _ncrs = drtls.db(nrcs_f).reshape(shp)
            if "mono" in key:
                sigma_dca[key] = self.s1_dca_perf.sigma_dop(t_inc_m, _ncrs).flatten()

            else:
                sigma_dca[key] = self.ati_perf.sigma_dop(t_inc_m, _ncrs, tau=tau_ati).flatten()
            sigma_dca[key] = sigma_dca[key].reshape(shp)
        return sigma_dca
```

</details>
