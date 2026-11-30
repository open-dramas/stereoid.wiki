[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

*method* · **Workflows:** Forward model

```python
def RadarModel.sigma_nrcs(self, nrcs_v, go_to_pow=False)
```

Defined in [`stereoid/instrument/radar_model.py`, line 730](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L730)

Compute SNR driven NRCS uncertainty.

#### Parameters

- **nrcs_v** (ndarray): NRCS values, last dimension should have two or three elements, corresonding to the Sentinel-1 and one or two companions.
- **go_to_pow** (bool, default=False): Whether to apply the noise in the power domain.

#### Returns

- **nrcs_noisy** (ndarray): Noisy NRCS, with same dimensions as nrcs_v.
- **sigma_nrcs** (ndarray): NRCS measurement uncertainties, with same dimensions as nrcs_v.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) → [`sigma_nrcs`](stereoid.instrument.radar_model.RadarModel.sigma_nrcs)

## Called by

- [`stereoid.instrument.radar_model.RadarModel.add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) — Add instrument errors to input data.

<details><summary>Show source</summary>

```python
    def sigma_nrcs(self, nrcs_v, go_to_pow=False):
        """
        Compute SNR driven NRCS uncertainty.

        Parameters
        ----------
        nrcs_v : ndarray
            NRCS values, last dimension should have two or three elements,
            corresonding to the Sentinel-1 and one or two companions.
        go_to_pow : bool, default=False
            Whether to apply the noise in the power domain.

        Returns
        -------
        nrcs_noisy : ndarray
            Noisy NRCS, with same dimensions as nrcs_v.
        sigma_nrcs : ndarray
            NRCS measurement uncertainties, with same dimensions as nrcs_v.
        """
        
        shp = nrcs_v.shape
        rshp = (int(nrcs_v.size / shp[-1]), shp[-1])
        cind = int(self.dual_nesz.nesz.shape[0] / 2)
        
        nesz_hrmny  = 10 ** (self.inc2dual_nesz(self.obs_geo.inc_m)[cind] / 10)
        nesz_S1     = 10 ** (self.inc2s1_nesz(self.obs_geo.inc_m)[cind] / 10)
        
        if (nrcs_v.shape[-1] == 2) and (nrcs_v.ndim <= 3):
            neszs = np.stack((nesz_S1, nesz_hrmny), axis=-1)
        
        elif (nrcs_v.shape[-1] == 2) and (nrcs_v.ndim == 4):
            # In this case the nrcs has n_az x n_grg x n_sat x pol dimensions, so
            # stack the neszs of S-1 and the companions and add a singleton
            # dimension to broadcast over the polarisations.
            neszs = np.stack((nesz_S1, nesz_hrmny, nesz_hrmny), axis=-1)
            neszs = neszs[..., np.newaxis]
        else:
            neszs = np.stack((nesz_S1, nesz_hrmny, nesz_hrmny), axis=-1)
        
        # Multilooking
        n_looks = self.prod_res**2 / self.az_res / self.grg_res
        
        # Noise and speckle model
        # sigma_nrcs = overall uncertainty in the NRCS measurement
        # Does not include uncertainty in NESZ determination
        sigma_nrcs  = (nrcs_v + neszs)/np.sqrt(n_looks)
        if go_to_pow:
            noise_hrmny = self.inc2dual_noise(self.obs_geo.inc_m)[cind]
            noise_S1 = self.inc2s1_noise(self.obs_geo.inc_m)[cind]
            sigma02pow_hrmny = self.inc2dual_sigma02pow(
                self.obs_geo.inc_m
            )[cind]
            sigma02pow_S1 = self.inc2s1_sigma02pow(self.obs_geo.inc_m)[cind]

            if nrcs_v.ndim == 4:
                noises = np.stack(
                    (noise_S1, noise_hrmny, noise_hrmny), axis=-1
                )[..., np.newaxis]
                sigma02pows = np.stack(
                    (sigma02pow_S1, sigma02pow_hrmny, sigma02pow_hrmny),
                    axis=-1,
                )[..., np.newaxis]
            elif (nrcs_v.shape[-1] == 2) and (nrcs_v.ndim <= 3):
                noises = np.stack((noise_S1, noise_hrmny), axis=-1)
                sigma02pows = np.stack(
                    (sigma02pow_S1, sigma02pow_hrmny), axis=-1
                )
            else:
                noises = np.stack(
                    (noise_S1, noise_hrmny, noise_hrmny), axis=-1
                )
                sigma02pows = np.stack(
                    (sigma02pow_S1, sigma02pow_hrmny, sigma02pow_hrmny),
                    axis=-1,
                )

            power = nrcs_v.values * sigma02pows + noises
            sigma_power = power / np.sqrt(n_looks)
            noisy_power = power + sigma_power * np.random.normal(
                0, 1, nrcs_v.shape
            )
            nrcs_noisy = nrcs_v.copy(
                data=(noisy_power - noises) / sigma02pows
            )
        else:
            nrcs_noisy = nrcs_v + neszs + sigma_nrcs * np.random.normal(
                0, 1, nrcs_v.shape
            )

            # "Denoising": in real life you would need to estimate the noise levels
            nrcs_noisy = nrcs_noisy - neszs

        return nrcs_noisy, sigma_nrcs
```

</details>
