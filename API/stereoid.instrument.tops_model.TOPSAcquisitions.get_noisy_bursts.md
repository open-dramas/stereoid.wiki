[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions)

*method* · **Workflows:** Forward model

```python
def TOPSAcquisitions.get_noisy_bursts(self, subswath, fstr_s1=None, fstr_dual=None, fstr_ati=None, aasr=None, obs_geo_normal=None, par=None)
```

Defined in [`stereoid/instrument/tops_model.py`, line 278](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L278)

Apply the TOPS radar noise model to every burst of a subswath.

#### Parameters

- **subswath** (int): Subswath number to process.
- **fstr_s1** (dict, optional): Sentinel-1 performance files, as returned by [`build_performance_file`](stereoid.oceans.tools.observation_tools.build_performance_file).
- **fstr_dual** (dict, optional): Companion dual-antenna performance files.
- **fstr_ati** (dict, optional): Companion ATI (single phase centre) performance files.
- **aasr** (object, optional): Azimuth-ambiguity data with `inc_v` and `aasr_par` attributes. Defaults to the value stored on the instance.
- **obs_geo_normal** (ObsGeoTrio, optional): Observation geometries of the full swath. Defaults to the value stored on the instance.
- **par** (drama.io.cfg.ConfigFile, optional): Forward-model settings providing `az_res`, `l1_resolution` and `b_ati`. Defaults to the value stored on the instance.

#### Returns

- **list of xarray.Dataset**: One dataset per burst with noisy `nrcs` and `dop` fields and their standard deviations `std_nrcs` and `std_dop`, plus the ATI time lag `tau_ati`.

A [`TopsModel`](stereoid.instrument.tops_model.TopsModel) is created on the first burst and updated with the geometry of each subsequent burst. NRCS noise is drawn from the burst-dependent NESZ and Doppler noise from the DCA (Sentinel-1) or ATI (companions) performance.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo`](stereoid.instrument.radar_model.ObsGeo) — [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo) holds variables that relate to the observation geometry of a bistatic radar.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_all_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_all_bursts) — Finds all the bursts contained in a scene for a given subswath.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_burst`](stereoid.instrument.tops_model.TOPSAcquisitions.get_burst) — Retrieve a specific burst from the given subswath dataset.
- [`stereoid.instrument.tops_model.TopsModel`](stereoid.instrument.tops_model.TopsModel) — Implements a Terrain Observation by Progressive Scans (TOPS) multistatic radar model.
- [`stereoid.instrument.tops_model.TopsModel.tops_dop_error`](stereoid.instrument.tops_model.TopsModel.tops_dop_error) — Estimate Doppler uncertainty for a TOPS burst.
- [`stereoid.instrument.tops_model.TopsModel.update_burst_geometry`](stereoid.instrument.tops_model.TopsModel.update_burst_geometry) — Update the model for a new burst without rebuilding it.

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
    def get_noisy_bursts(
            self,
            subswath, 
            fstr_s1=None,
            fstr_dual=None,
            fstr_ati=None,
            aasr=None,
            obs_geo_normal=None, 
            par=None):
        """Apply the TOPS radar noise model to every burst of a subswath.

        Parameters
        ----------
        subswath : int
            Subswath number to process.
        fstr_s1 : dict, optional
            Sentinel-1 performance files, as returned by ``build_performance_file``.
        fstr_dual : dict, optional
            Companion dual-antenna performance files.
        fstr_ati : dict, optional
            Companion ATI (single phase centre) performance files.
        aasr : object, optional
            Azimuth-ambiguity data with ``inc_v`` and ``aasr_par`` attributes.
            Defaults to the value stored on the instance.
        obs_geo_normal : ObsGeoTrio, optional
            Observation geometries of the full swath. Defaults to the value stored
            on the instance.
        par : drama.io.cfg.ConfigFile, optional
            Forward-model settings providing ``az_res``, ``l1_resolution`` and
            ``b_ati``. Defaults to the value stored on the instance.

        Returns
        -------
        list of xarray.Dataset
            One dataset per burst with noisy ``nrcs`` and ``dop`` fields and their
            standard deviations ``std_nrcs`` and ``std_dop``, plus the ATI time lag
            ``tau_ati``.

        A ``TopsModel`` is created on the first burst and updated with the geometry
        of each subsequent burst. NRCS noise is drawn from the burst-dependent NESZ
        and Doppler noise from the DCA (Sentinel-1) or ATI (companions) performance.
        """

        # FIXME: there are two different obs_geo classes and I dont know what the difference is!

        aasr = self.aasr if aasr is None else aasr
        obs_geo_normal = self.obs_geo_normal if obs_geo_normal is None else obs_geo_normal
        par = self.par if par is None else par
        az_res      = getattr(par,'az_res')
        prod_res    = getattr(par,'l1_resolution')
        b_ati       = getattr(par,'b_ati')
        bursts      = []
        radarm      = self.radarm

        # Iteratively find number of bursts in scene
        _, nr_of_bursts = self.get_all_bursts(subswath, demarc=True, data_var_name='nrcs')
        
        for i in range(1, nr_of_bursts + 1):
            burst = self.get_burst(subswath, i)
            b_drop_nan = burst.where(~burst.mask_demarc, drop=True)
            posting  = (burst.az[1]-burst.az[0]).to_numpy()
            
            obs_geo = ObsGeo(
                b_drop_nan['inc'].sel(sat="S1").values,
                b_drop_nan['inc'].sel(sat="HA").values,
                b_drop_nan['bist_ang'].sel(sat="HA").values,
                ascending=getattr(par, 'ascending', True),
            )

            zero_doppler_time = b_drop_nan.azimuth_time - np.median(b_drop_nan.azimuth_time)
            if radarm is None:
                radarm = TopsModel(
                    zero_doppler_time,
                    posting,
                    obs_geo,
                    fstr_s1,
                    fstr_dual,
                    fstr_ati,
                    par=par,
                    az_res=az_res,
                    prod_res=posting,
                    b_ati=b_ati,
                )
                self.radarm = radarm
            else:
                radarm.update_burst_geometry(zero_doppler_time, posting, obs_geo)
            # Apply noise model to burst
            # sigma_nrcs, nesz = radarm.sigma_nrcs(b_drop_nan.nrcs)
            # b_nrcs = b_drop_nan.nrcs + np.random.randn(*b_drop_nan.nrcs.shape) * sigma_nrcs
            # burst["nrcs"][~burst.mask_demarc] = b_nrcs

            sigma_nrcs, _, nrcs_noisy = radarm.sigma_nrcs(b_drop_nan.nrcs)
            burst["nrcs"][~burst.mask_demarc] = nrcs_noisy

            # Save the nrcs error
            burst = burst.assign({'std_nrcs': (('az','grg','sat','pol'), np.nan*np.ones_like(burst['nrcs'])) })
            burst['std_nrcs'][~burst.mask_demarc] = sigma_nrcs

            # Estimate DCA/ATI performance
            coh, std_dop, tau_ati = radarm.tops_dop_error(b_drop_nan, aasr, obs_geo_normal, par)
            b_dop = b_drop_nan.dop + np.random.randn(*b_drop_nan.dop.shape) * std_dop
            burst['dop'][~burst.mask_demarc] = b_dop

            burst = burst.assign({'tau_ati': (('grg','sat'), tau_ati) })
            b_drop_nan = b_drop_nan.assign({'tau_ati': (('grg','sat'), tau_ati) })

            # Save the doppler error
            burst = burst.assign({'std_dop': (('az','grg','sat','pol'), np.nan*np.ones_like(burst['dop'])) })
            burst['std_dop'][~burst.mask_demarc] = std_dop

            bursts.append(burst)
        
        # bursts.reverse()

        return bursts
```

</details>
