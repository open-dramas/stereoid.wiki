[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

*method* · **Workflows:** Forward model

```python
def RadarModel.add_errors(self, nrcs, dop, f0, noise=True, go_to_pow=False)
```

Defined in [`stereoid/instrument/radar_model.py`, line 641](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L641)

Add instrument errors to input data.

#### Parameters

- **nrcs** (xarray.DataArray): Noise-free NRCS data with azimuth, range, satellite, and optional polarization dimensions.
- **dop** (xarray.DataArray): Noise-free Doppler data on matching observation coordinates.
- **f0** (float): Radar carrier frequency in hertz.
- **noise** (bool, default=True): Whether to draw and apply random measurement errors.
- **go_to_pow** (bool, default=False): Simulate NRCS measurement noise in received-power space.

#### Returns

- **tuple[xarray.Dataset, xarray.Dataset]**: NRCS and Doppler datasets containing simulated values and their uncertainty fields.

The method derives the configured instrument uncertainties and adds random errors to each satellite's observations when enabled.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.instrument.radar_model.RadarModel.sigma_dop`](stereoid.instrument.radar_model.RadarModel.sigma_dop) — Compute SNR driven Doppler uncertaity.
- [`stereoid.instrument.radar_model.RadarModel.sigma_nrcs`](stereoid.instrument.radar_model.RadarModel.sigma_nrcs) — Compute SNR driven NRCS uncertainty.

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
    def add_errors(self, nrcs, dop, f0, noise=True, go_to_pow=False):
        """
        Add instrument errors to input data.

        Parameters
        ----------
        nrcs : xarray.DataArray
            Noise-free NRCS data with azimuth, range, satellite, and optional
            polarization dimensions.
        dop : xarray.DataArray
            Noise-free Doppler data on matching observation coordinates.
        f0 : float
            Radar carrier frequency in hertz.
        noise : bool, default=True
            Whether to draw and apply random measurement errors.
        go_to_pow : bool, default=False
            Simulate NRCS measurement noise in received-power space.

        Returns
        -------
        tuple[xarray.Dataset, xarray.Dataset]
            NRCS and Doppler datasets containing simulated values and their
            uncertainty fields.

        The method derives the configured instrument uncertainties and adds
        random errors to each satellite's observations when enabled.
        """
        
        if self.obs_geo.degrees:
            t_inc_m = np.radians(self.obs_geo.inc_m)
        else:
            t_inc_m = self.obs_geo.inc_m
        # ati baseline
        try:
            atipar = self.obs_geo.swth_geo.bati2insarpar(t_inc_m, f0=f0, ascending=self.obs_geo.ascending)
            tau_ati = self.b_ati * atipar["dtdb"]
        except:
            tau_ati = None
        
        if (nrcs.shape[-1] == 2) and (nrcs.ndim == 4):
            # The nrcs has n_az x n_rg x n_sat x pol dimensions
            nshp = nrcs[..., 0, :].shape
        else:
            # Assume the nrcs has n_az x n_rg x s_sat dimensions
            nshp = nrcs[..., 0].shape
        
        nrcs_out                = xr.zeros_like(nrcs).to_dataset(name="nrcs")
        dop_out                 = xr.zeros_like(dop).to_dataset(name="dop")
        nrcs_out['std_nrcs']    = xr.zeros_like(nrcs)
        dop_out['std_dop']      = xr.zeros_like(dop)
        
        if noise:
            t_inc_m_degrees = np.degrees(t_inc_m)
            if (nrcs.pol.shape[0] == 2) and (nrcs.ndim == 4):
                # Add a singleton dimension. When this is passed to
                # DCAPerf's sigma_dop it is fed to the NESZ 1D
                # interpolator. The interpolator respects the input
                # shape and returns an NESZ of shape n_az_lut x n_rg x
                # 1 but we select the middle of the aperture in
                # azimuth so it becomes n_rg x 1. Then, when the ratio
                # of NRCS to NESZ is used to find the SNR they
                # broadcast to n_az x n_rg x n_pol.
                t_inc_m_degrees = t_inc_m_degrees[..., np.newaxis]
            
            
            
            for sat in dop.sat:
                if sat == 'S1':
                    sigma_dop = self.s1_dca_perf.sigma_dop(t_inc_m_degrees, drtls.db(nrcs.sel(sat='S1')))
                    dop_out['std_dop'].loc[{'sat':sat}] = sigma_dop
                    dop_out['dop'].loc[{'sat':sat}] = dop.sel(sat=sat) + sigma_dop * np.random.randn(*nshp)
            
                else:
                    sigma_dop = self.ati_perf.sigma_dop(t_inc_m_degrees, drtls.db(nrcs.sel(sat=sat)), tau=tau_ati)
                    dop_out['std_dop'].loc[{'sat':sat}] = sigma_dop
                    dop_out['dop'].loc[{'sat':sat}] = dop.sel(sat=sat) + sigma_dop * np.random.randn(*nshp)
            
            nrcs_noisy, sigma_nrcs = self.sigma_nrcs(
                nrcs, go_to_pow=go_to_pow
            )
            nrcs_out['nrcs'] = (('az','grg','sat','pol'), nrcs_noisy.values)
            nrcs_out['std_nrcs'] = (('az','grg','sat','pol'), sigma_nrcs.values)
        
        else:
            nrcs_out = nrcs
        
        return nrcs_out, dop_out
```

</details>
