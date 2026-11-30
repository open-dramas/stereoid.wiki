[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`SpectralNoiseModel`](stereoid.instrument.radar_model.SpectralNoiseModel)

*method* · **Workflows:** Forward model

```python
def SpectralNoiseModel.add_noise_correlated(self, S, kx, ky, n, inc_m)
```

Defined in [`stereoid/instrument/radar_model.py`, line 1090](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L1090)

# S: SAR spectrum # kx,ky: across-track and along-track wave numbers # n: number of independent looks # inc_m: radians

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) → [`add_noise_correlated`](stereoid.instrument.radar_model.SpectralNoiseModel.add_noise_correlated)

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB`](stereoid.oceans.forward_models.SAR_spectra.run_spectra_SWB) — Parameters ---------- obsgeo: ObsGeo inc_m: float Incidence angle in rad long_waves: dict Long wave spectrum dictionnary with S, k_x, k_y S has the same size as the SAR spectrum short_waves: dict short-wave Kudryavtsev spectrum with S(2D), k_x(2D), k_y(2D) or S(1D), k(1D), phi(1D) u10: float this is a non-local mean wind direction (maybe a 20 km x 20 km average) phi_w: float this is a non-local mean wind direction num_looks: int number of looks k_r: float radar wavenumber (rad/m) k_p: float spectral peak wavenumber (rad/m) cross : bool, default=True Whether to compute cross-spectra. noise : bool, default=True Whether to add noise to the spectra. pol : str, default='V' Transmit polarization. polbase : list of str, default=['m', 'M'] Polarization labels of the companions. nord : int, default=5 Number of orders in the spectral expansion. short_wave_spec_type : str, default='polar' `'polar'` or Cartesian short-wave spectrum.

<details><summary>Show source</summary>

```python
    def add_noise_correlated(self, S, kx, ky, n, inc_m ):
        """
        # S: SAR spectrum
        # kx,ky: across-track and along-track wave numbers
        # n: number of independent looks
        # inc_m: radians
        """

        # some values
        dkx = kx[ 0, 1 ] - kx[ 0, 0 ]
        dky = ky[ 1, 0 ] - ky[ 0, 0 ]
        A = 2 * np.pi / dkx * 2 * np.pi / dky  # surface area
        shp = S.shape

        # DC is removed, but would be by definition 1 * surface area
        I2 = 1 ** 2
        DC = I2 * A / (2 * np.pi) ** 2

        # we add back DC to the spectrum
        S[ 0, 0 ] = DC

        # spectral mask
        bsgeo = self.obs_geo_bist
        specmask = bsgeo.spectral_mask(
            inc_m, 
            self.az_res, 
            drg=self.grg_res,
            baseband=False, 
            ascending=self.ascending,
            Nx=shp[1], 
            Ny=shp[0])

        # the pyramid should be convoluted with the spectrum S
        # FIXME: carefully check this normalization and the ifft vs fft order
        # in case of uncorrelated samples the pyramid becomes flat and has the value 1
        pyramid = np.real(np.fft.fft2(np.fft.ifft2(specmask["mask"])**2)) / shp[1] / shp[0]
        #from matplotlib import pyplot as plt
        #plt.imshow(np.fft.fftshift(pyramid))
        #plt.colorbar()
        #plt.show()

        # to scale it properly for uncorrelated samples, as in Goldfinger, we need again the division '/ shp[1] / shp[0]'
        # we have to take the convolution of the pyramid with the spectrum (can actually be done in one step)
        S_bar = np.fft.fft2(np.fft.ifft2(S)*np.fft.ifft2(pyramid)) / shp[ 0 ] / shp[ 1 ]
        Sc = S + S_bar / n
        Sc[0,0]=0

        # the uncertainty on the co-spectra (for I and Q of the cross-spectra use sqrt(2)*sigma_Sc)
        sigma_Sc = Sc / np.sqrt( n )

        return Sc, sigma_Sc
```

</details>
