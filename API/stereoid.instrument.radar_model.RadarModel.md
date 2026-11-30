[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model)

*class* · **Workflows:** Forward model

```python
class RadarModel(obs_geo, sentinel_fls=None, dual_fls=None, ati_fls=None, sentinel_nesz=None, dual_nesz=None, ati_nesz=None, az_res=20, grg_res=5, b_ati=10, prod_res=2000.0, dual_name='tud_2020_dual6m', ati_name='tud_2020_half', degrees=False, par=None)
```

Defined in [`stereoid/instrument/radar_model.py`, line 248](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L248)

Implements the STEREOID/Harmomy multistatic radar model.

#### Parameters

- **obs_geo** (ObsGeo): Obseration geometry.
- **sentinel_fls** (dict or None, optional): Dictionary of files with calculated Sentinel-1 performances.
- **dual_fls** (dict or None, optional): Dictionary of files with calculated companion full antenna performances.
- **ati_fls** (dict or None, optional): Dictionary of files with calculated companion ATI (single phase center) performances.
- **sentinel_nesz** (NESZdata or None, optional): Supersedes NESZ in sentinel_fls.
- **dual_nesz** (NESZdata or None, optional.): Supersedes NESZ in dual_fls.
- **ati_nesz** (NESZdata or None, optional): Supersedes NESZ in ati_fls.
- **par** (ConfigFile instance)
- **az_res** (float): Azimuth resolution, (Defaults to 20 m (IWS)).
- **grg_res** (float): Ground range resolution, (Defaults to 5 m).
- **b_ati** (float): Along-track short baseline, (Defaults to 10 m).
- **prod_res** (float): Product resolution, (Defaults to 2e3 m).
- **dual_name** (str): name of dual antenna configuration in case dual_nesz is given.
- **ati_name** (str): name of single antenna configuration in case ati_nesz is given.
- **degrees** (bool): True if we want to input degrees (defaults to False).

## Methods used in these workflows

| Method | Summary |
| --- | --- |
| [`add_errors`](stereoid.instrument.radar_model.RadarModel.add_errors) | Add instrument errors to input data. |
| [`sigma_nrcs`](stereoid.instrument.radar_model.RadarModel.sigma_nrcs) | Compute SNR driven NRCS uncertainty. |
| [`sigma_dop`](stereoid.instrument.radar_model.RadarModel.sigma_dop) | Compute SNR driven Doppler uncertaity. |
| [`sigma_dop_dict`](stereoid.instrument.radar_model.RadarModel.sigma_dop_dict) | Compute SNR driven Doppler uncertaity. |
| [`gain_err_fact`](stereoid.instrument.radar_model.RadarModel.gain_err_fact) | Two-way gain (calibration) error factor applied to the NRCS of one satellite. |
| [`add_cov_noise`](stereoid.instrument.radar_model.RadarModel.add_cov_noise) | Add estimation noise and calibration error to the M-m cross-covariance. |
| [`add_xdop_noise`](stereoid.instrument.radar_model.RadarModel.add_xdop_noise) | Add noise to the cross-pol Doppler. |

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`RadarModel`](stereoid.instrument.radar_model.RadarModel)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
class RadarModel(object):
    def __init__(
        self,
        obs_geo,
        sentinel_fls=None,
        dual_fls=None,
        ati_fls=None,
        sentinel_nesz=None,
        dual_nesz=None,
        ati_nesz=None,
        az_res=20,
        grg_res=5,
        b_ati=10,
        prod_res=2e3,
        dual_name="tud_2020_dual6m",
        ati_name="tud_2020_half",
        degrees=False,
        par = None
    ):
        """
        Implements the STEREOID/Harmomy multistatic radar model.

        Parameters
        ----------
        obs_geo : ObsGeo
            Obseration geometry.
        sentinel_fls : dict or None, optional
            Dictionary of files with calculated Sentinel-1 performances.
        dual_fls : dict or None, optional
            Dictionary of files with calculated companion full antenna performances.
        ati_fls : dict or None, optional
            Dictionary of files with calculated companion ATI (single phase center) performances.
        sentinel_nesz : NESZdata or None, optional
            Supersedes NESZ in sentinel_fls.
        dual_nesz : NESZdata or None, optional.
            Supersedes NESZ in dual_fls.
        ati_nesz : NESZdata or None, optional
            Supersedes NESZ in ati_fls.
        par : ConfigFile instance
        az_res : float
            Azimuth resolution, (Defaults to 20 m (IWS)).
        grg_res : float
            Ground range resolution, (Defaults to 5 m).
        b_ati : float
            Along-track short baseline, (Defaults to 10 m).
        prod_res : float
            Product resolution, (Defaults to 2e3 m).
        dual_name : str
            name of dual antenna configuration in case dual_nesz is given.
        ati_name : str
            name of single antenna configuration in case ati_nesz is given.
        degrees : bool
            True if we want to input degrees (defaults to False).
        """
        self.obs_geo = obs_geo
        self.b_ati = b_ati
        self.degrees = degrees
        # if provided, read NESZs from corresponding files
        if isinstance(sentinel_fls, dict):
            self.s1_nesz = NESZdata.from_file(sentinel_fls["nesz"])
            self.txname = sentinel_fls["txname"]
        else:
            self.txname = "sentinel"

        if isinstance(dual_fls, dict):
            self.dual_nesz = NESZdata.from_file(dual_fls["nesz"])
            self.rx_dual_name = dual_fls["rxname"]
        else:
            self.rx_dual_name = dual_name

        if isinstance(ati_fls, dict):
            self.ati_nesz = NESZdata.from_file(ati_fls["nesz"])
            self.rx_ati_name = ati_fls["rxname"]
        else:
            self.rx_ati_name = ati_name

        # Initialized correction errors
        self.s1_gain_err_fact_tx = 1 
        self.s1_gain_err_fact_rx = 1 
        self.hrmny_a_gain_err_fact_rx = 1
        self.hrmny_b_gain_err_fact_rx = 1 
        if not par is None:
            gain_error_factors = getattr(par, "_radar_model_gain_error_factors", None)
            if gain_error_factors is None:
                if par.tx.gain_err_random:
                    gain_err_tx = (np.random.rand()-0.5)*2*par.tx.gain_err_tx
                    gain_err_rx = (np.random.rand()-0.5)*2*par.tx.gain_err_rx
                else:
                    gain_err_tx = par.tx.gain_err_tx
                    gain_err_rx = par.tx.gain_err_rx
                if par.rx_cpc.gain_err_random:
                    gain_cpc_rx_a = (np.random.rand()-0.5)*2*par.rx_cpc.gain_err_rx
                    gain_cpc_rx_b = (np.random.rand()-0.5)*2*par.rx_cpc.gain_err_rx
                else:
                    gain_cpc_rx_a = par.rx_cpc.gain_err_rx
                    gain_cpc_rx_b = - par.rx_cpc.gain_err_rx
                gain_error_factors = (
                    10 ** (gain_err_tx / 10),
                    10 ** (gain_err_rx / 10),
                    10 ** (gain_cpc_rx_a / 10),
                    10 ** (gain_cpc_rx_b / 10),
                )
                par._radar_model_gain_error_factors = gain_error_factors
            else:
                gain_error_factors = tuple(gain_error_factors)
            (
                self.s1_gain_err_fact_tx,
                self.s1_gain_err_fact_rx,
                self.hrmny_a_gain_err_fact_rx,
                self.hrmny_b_gain_err_fact_rx,
            ) = gain_error_factors

        def read_ambiguity_data(files):
            if not isinstance(files, dict):
                return None, None
            aasr_file = files.get("aasr")
            rasr_file = files.get("rasr")
            aasr = AASRdata.from_file(aasr_file) if aasr_file and os.path.exists(aasr_file) else None
            rasr = RASRdata.from_file(rasr_file) if rasr_file and os.path.exists(rasr_file) else None
            return aasr, rasr

        self.s1_aasr, self.s1_rasr = read_ambiguity_data(sentinel_fls)
        self.dual_aasr, self.dual_rasr = read_ambiguity_data(dual_fls)
        self.ati_aasr, self.ati_rasr = read_ambiguity_data(ati_fls)

        # if provided use provided NESZ data
        if isinstance(sentinel_nesz, NESZdata):
            self.s1_nesz = sentinel_nesz

        if isinstance(dual_nesz, NESZdata):
            self.dual_nesz = dual_nesz

        if isinstance(ati_nesz, NESZdata):
            self.ati_nesz = ati_nesz
        if not self.degrees:
            self.inc2s1_nesz = interp.interp1d(
                np.radians(self.s1_nesz.inc_v),
                self.s1_nesz.nesz,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_nesz = interp.interp1d(
                np.radians(self.dual_nesz.inc_v),
                self.dual_nesz.nesz,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_nesz_tap = interp.interp1d(
                np.radians(self.s1_nesz.inc_v),
                self.s1_nesz.nesz_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_nesz_tap = interp.interp1d(
                np.radians(self.dual_nesz.inc_v),
                self.dual_nesz.nesz_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_noise = interp.interp1d(
                np.radians(self.s1_nesz.inc_v),
                self.s1_nesz.noise,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_noise = interp.interp1d(
                np.radians(self.dual_nesz.inc_v),
                self.dual_nesz.noise,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_noise = interp.interp1d(
                np.radians(self.ati_nesz.inc_v),
                self.ati_nesz.noise,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_noise_tap = interp.interp1d(
                np.radians(self.s1_nesz.inc_v),
                self.s1_nesz.noise_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_noise_tap = interp.interp1d(
                np.radians(self.dual_nesz.inc_v),
                self.dual_nesz.noise_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_noise_tap = interp.interp1d(
                np.radians(self.ati_nesz.inc_v),
                self.ati_nesz.noise_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_sigma02pow = interp.interp1d(
                np.radians(self.s1_nesz.inc_v),
                self.s1_nesz.sigma02pow,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_sigma02pow = interp.interp1d(
                np.radians(self.dual_nesz.inc_v),
                self.dual_nesz.sigma02pow,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_sigma02pow = interp.interp1d(
                np.radians(self.ati_nesz.inc_v),
                self.ati_nesz.sigma02pow,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_sigma02pow_tap = interp.interp1d(
                np.radians(self.s1_nesz.inc_v),
                self.s1_nesz.sigma02pow_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_sigma02pow_tap = interp.interp1d(
                np.radians(self.dual_nesz.inc_v),
                self.dual_nesz.sigma02pow_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_sigma02pow_tap = interp.interp1d(
                np.radians(self.ati_nesz.inc_v),
                self.ati_nesz.sigma02pow_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_nesz_tap = interp.interp1d(
                np.radians(self.ati_nesz.inc_v),
                self.ati_nesz.nesz_tap,
                bounds_error=False,
                fill_value=None,
            )
        else:
            self.inc2s1_nesz = interp.interp1d(
                self.s1_nesz.inc_v,
                self.s1_nesz.nesz,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_nesz = interp.interp1d(
                self.dual_nesz.inc_v,
                self.dual_nesz.nesz,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_nesz = interp.interp1d(
                self.ati_nesz.inc_v,
                self.ati_nesz.nesz,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_nesz_tap = interp.interp1d(
                self.s1_nesz.inc_v,
                self.s1_nesz.nesz_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_nesz_tap = interp.interp1d(
                self.dual_nesz.inc_v,
                self.dual_nesz.nesz_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_nesz_tap = interp.interp1d(
                self.ati_nesz.inc_v,
                self.ati_nesz.nesz_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_noise = interp.interp1d(
                self.s1_nesz.inc_v,
                self.s1_nesz.noise,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_noise = interp.interp1d(
                self.dual_nesz.inc_v,
                self.dual_nesz.noise,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_noise = interp.interp1d(
                self.ati_nesz.inc_v,
                self.ati_nesz.noise,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_noise_tap = interp.interp1d(
                self.s1_nesz.inc_v,
                self.s1_nesz.noise_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_noise_tap = interp.interp1d(
                self.dual_nesz.inc_v,
                self.dual_nesz.noise_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_noise_tap = interp.interp1d(
                self.ati_nesz.inc_v,
                self.ati_nesz.noise_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_sigma02pow = interp.interp1d(
                self.s1_nesz.inc_v,
                self.s1_nesz.sigma02pow,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_sigma02pow = interp.interp1d(
                self.dual_nesz.inc_v,
                self.dual_nesz.sigma02pow,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_sigma02pow = interp.interp1d(
                self.ati_nesz.inc_v,
                self.ati_nesz.sigma02pow,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2s1_sigma02pow_tap = interp.interp1d(
                self.s1_nesz.inc_v,
                self.s1_nesz.sigma02pow_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2dual_sigma02pow_tap = interp.interp1d(
                self.dual_nesz.inc_v,
                self.dual_nesz.sigma02pow_tap,
                bounds_error=False,
                fill_value=None,
            )
            self.inc2ati_sigma02pow_tap = interp.interp1d(
                self.ati_nesz.inc_v,
                self.ati_nesz.sigma02pow_tap,
                bounds_error=False,
                fill_value=None,
            )

        self.ati_perf = None
        self.dca_perf = None
        self.s1_dca_perf = None
        self.az_res = az_res
        self.grg_res = grg_res
        # Get ATI baseline

        # This calls some code...
        self.prod_res = prod_res

    @property
    def prod_res(self):
        return self.__prod_res

    @prod_res.setter
    def prod_res(self, prod_res):
        self.__prod_res = prod_res
        self.ati_perf = ATIPerf(
            self.ati_nesz,
            self.b_ati,
            f0=co.f_c,
            prod_res=prod_res,
            az_res=self.az_res,
            grg_res=self.grg_res,
        )
        self.dca_perf = DCAPerf(
            self.dual_nesz,
            self.b_ati,
            prod_res,
            f0=co.f_c,
            az_res=self.az_res,
            grg_res=self.grg_res,
            tx_name=self.txname,
            rx_name=self.rx_dual_name,
        )
        self.s1_dca_perf = DCAPerf(
            self.s1_nesz,
            self.b_ati,
            prod_res,
            f0=co.f_c,
            az_res=self.az_res,
            grg_res=self.grg_res,
            tx_name=self.txname,
            rx_name=self.txname,
        )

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

    def sigma_nrcs_single(
        self, nrcs_v: np.ndarray, satkey: str, polkey: str
    ) -> np.ndarray:
        """Compute SNR driven NRCS uncertainty.

        Parameters
        ----------
        nrcs_v : ndarray
            NRCS values

        Returns
        -------
        ndarray
            NRCS measurement uncertainties, with same dimensions as nrcs_v.
        """
        shp = nrcs_v.shape

        cind = int(self.dual_nesz.nesz.shape[0] / 2)
        n_looks = self.prod_res**2 / self.az_res / self.grg_res
        if satkey == "S1":
            nesz = 10 ** (self.inc2s1_nesz(self.obs_geo.inc_m)[cind] / 10)
        else:
            nesz = 10 ** (self.inc2dual_nesz(self.obs_geo.inc_m)[cind] / 10)

        snrs = nrcs_v / nesz
        alpha_p = np.sqrt(1 / n_looks * ((1 + 1 / snrs) ** 2 + 1 / snrs**2))
        sigma_nrcs = alpha_p * nrcs_v  # .reshape(shp)
        return sigma_nrcs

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
