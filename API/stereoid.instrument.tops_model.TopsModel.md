[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model)

*class* · **Workflows:** Forward model

```python
class TopsModel(t_in_bs: Union[float, npt.ArrayLike], posting: float, *args, **kwargs)
```

Defined in [`stereoid/instrument/tops_model.py`, line 756](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L756)

Implements a Terrain Observation by Progressive Scans (TOPS) multistatic radar model.

#### Parameters

- **t_in_bs** (Union[float, npt.ArrayLike]): The zero-Doppler time within the burst [s].
- **posting** (float): The posting of the data [m]. This is the resolution cell spacing of the data which can be different from the product resolution due to resampling.
- **The rest of the arguments are the same as RadarModel.**

## Methods used in these workflows

| Method | Summary |
| --- | --- |
| [`_nesz_field`](stereoid.instrument.tops_model.TopsModel._nesz_field) | Return an NESZ-data field, accepting the legacy `sigma02pow_tab` name. |
| [`_make_tops_nesz_interpolator`](stereoid.instrument.tops_model.TopsModel._make_tops_nesz_interpolator) | Build a 2-D interpolator of an NESZ field over burst time and incidence. |
| [`_set_tops_nesz_interpolators`](stereoid.instrument.tops_model.TopsModel._set_tops_nesz_interpolators) | Attach burst-time-dependent NESZ interpolators for one satellite. |
| [`update_burst_geometry`](stereoid.instrument.tops_model.TopsModel.update_burst_geometry) | Update the model for a new burst without rebuilding it. |
| [`tops_dop_error`](stereoid.instrument.tops_model.TopsModel.tops_dop_error) | Estimate Doppler uncertainty for a TOPS burst. |

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions) → [`TopsModel`](stereoid.instrument.tops_model.TopsModel)

## Called by

- [`stereoid.instrument.tops_model.TOPSAcquisitions.__init__`](stereoid.instrument.tops_model.TOPSAcquisitions) — A class to implement functionality related to extracting and mosaicing TOPS bursts.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) — Apply the TOPS radar noise model to every burst of a subswath.

<details><summary>Show source</summary>

```python
class TopsModel(stereoid.instrument.radar_model.RadarModel):
    @staticmethod
    def _nesz_field(nesz_data, field_name):
        """Return an NESZ-data field, accepting the legacy ``sigma02pow_tab`` name.

        Parameters
        ----------
        nesz_data : NESZdata
            Performance data.
        field_name : str
            Requested field name.

        Returns
        -------
        numpy.ndarray
            The requested field. ``sigma02pow_tab`` is returned for
            ``sigma02pow_tap`` when only the older spelling exists.
        """
        if field_name == "sigma02pow_tap" and not hasattr(nesz_data, field_name):
            return getattr(nesz_data, "sigma02pow_tab")
        return getattr(nesz_data, field_name)

    def _make_tops_nesz_interpolator(self, nesz_data, inc_v, field_name):
        """Build a 2-D interpolator of an NESZ field over burst time and incidence.

        Parameters
        ----------
        nesz_data : NESZdata
            Performance data with a ``t_in_burst`` axis.
        inc_v : numpy.ndarray
            Incidence-angle axis of the performance data.
        field_name : str
            Name of the NESZ-data field to interpolate.

        Returns
        -------
        scipy.interpolate.RegularGridInterpolator
            Linear interpolator that extrapolates outside the grid.
        """
        return RegularGridInterpolator(
            (nesz_data.t_in_burst, inc_v),
            self._nesz_field(nesz_data, field_name),
            method="linear",
            bounds_error=False,
            fill_value=None,
        )

    def _set_tops_nesz_interpolators(self, sat_name, nesz_data, inc_v):
        """Attach burst-time-dependent NESZ interpolators for one satellite.

        Parameters
        ----------
        sat_name : str
            Satellite label used in the attribute names (``s1``, ``dual`` or
            ``ati``).
        nesz_data : NESZdata
            Performance data of that satellite.
        inc_v : numpy.ndarray
            Incidence-angle axis in the units used by the model.

        Sets attributes named ``inc2<sat_name>_<field>`` for the NESZ, noise and
        signal-power fields, overriding the 1-D interpolators of ``RadarModel``.
        """
        field_names = (
            "nesz",
            "nesz_tap",
            "noise",
            "noise_tap",
            "sigma02pow",
            "sigma02pow_tap",
        )
        for field_name in field_names:
            interpolator = self._make_tops_nesz_interpolator(
                nesz_data,
                inc_v,
                field_name,
            )
            setattr(self, f"inc2{sat_name}_{field_name}", interpolator)
            if field_name == "sigma02pow_tap":
                setattr(self, f"inc2{sat_name}_sigma02pow_tab", interpolator)

    def __init__(
        self,
        t_in_bs: Union[float, npt.ArrayLike],
        posting: float,
        *args,
        **kwargs,
    ):
        """
        Implements a Terrain Observation by Progressive Scans (TOPS) multistatic radar model.

        Parameters
        ----------
        t_in_bs : Union[float, npt.ArrayLike]
            The zero-Doppler time within the burst [s].
        posting : float
            The posting of the data [m]. This is the resolution cell
            spacing of the data which can be different from the
            product resolution due to resampling.
        The rest of the arguments are the same as RadarModel.
        """
        self.t_in_bs = t_in_bs
        self.posting = posting
        super().__init__(*args, **kwargs)
        # Let's overload the NESZ interpolators to make them 2-dimensional
        s1_inc_v = self.s1_nesz.inc_v
        dual_inc_v = self.dual_nesz.inc_v
        ati_inc_v = self.ati_nesz.inc_v
        if not self.degrees:
            s1_inc_v = np.deg2rad(s1_inc_v)
            dual_inc_v = np.deg2rad(dual_inc_v)
            ati_inc_v = np.deg2rad(ati_inc_v)
        self._set_tops_nesz_interpolators("s1", self.s1_nesz, s1_inc_v)
        self._set_tops_nesz_interpolators("dual", self.dual_nesz, dual_inc_v)
        self._set_tops_nesz_interpolators("ati", self.ati_nesz, ati_inc_v)


    def update_burst_geometry(
        self,
        t_in_bs: Union[float, npt.ArrayLike],
        posting: float,
        obs_geo: ObsGeo,
    ):
        """Update the model for a new burst without rebuilding it.

        Parameters
        ----------
        t_in_bs : float or array_like
            Zero-Doppler time within the burst in seconds.
        posting : float
            Sample posting of the burst in metres.
        obs_geo : ObsGeo
            Observation geometry of the burst.
        """
        self.t_in_bs = t_in_bs
        self.posting = posting
        self.obs_geo = obs_geo
    
    def inc2sigma02pow_perturbed(self, t_new, inc_new):
        nrcs2pow_nom = self.inc2s1_sigma02pow((t_new, inc_new))
        nrcs2pow_pert_s1 = nrcs2pow_nom * self.s1_gain_err_fact_tx * self.s1_gain_err_fact_rx
        nrcs2pow_nom = self.inc2dual_sigma02pow((t_new, inc_new))
        nrcs2pow_pert_a = nrcs2pow_nom * self.s1_gain_err_fact_tx * self.hrmny_a_gain_err_fact_rx
        nrcs2pow_pert_b = nrcs2pow_nom * self.s1_gain_err_fact_tx * self.hrmny_b_gain_err_fact_rx
        return nrcs2pow_pert_s1, nrcs2pow_pert_a, nrcs2pow_pert_b
    
    def sigma_nrcs(self, nrcs_v, go_to_pow=True):
        """
        Compute NRCS uncertainty based on system noise and speckle.
        Currently does not take imperfect knowledge of the NESZ into account. 

        Parameters
        ----------
        nrcs_v : ndarray
            NRCS values, last dimension should have two or three elements,
            corresonding to the Sentinel-1 and one or two companions.
        go_to_pow: Bool
            adds noise at intensity level, before pattern correction

        Returns
        -------
        ndarray
            NRCS measurement uncertainties, with same dimensions as nrcs_v.
        """
        t_new, inc_new  = np.meshgrid(self.t_in_bs, self.obs_geo.inc_m, indexing="ij", sparse=True)
        nesz_hrmny      = 10 ** (self.inc2dual_nesz((t_new, inc_new)) / 10)
        nesz_S1         = 10 ** (self.inc2s1_nesz((t_new, inc_new)) / 10)
        noise_hrmny     = self.inc2dual_noise((t_new, inc_new))
        noise_S1        = self.inc2s1_noise((t_new, inc_new))
        sigma02pow_hrmny = self.inc2dual_sigma02pow((t_new, inc_new))
        sigma02pow_S1    = self.inc2s1_sigma02pow((t_new, inc_new))
        (
            sigma02pow_pert_S1,
            sigma02pow_pert_hrmny_a,
            sigma02pow_pert_hrmny_b,
        ) = self.inc2sigma02pow_perturbed(t_new, inc_new)
        if nrcs_v.ndim == 4:
            # In this case the nrcs has n_az x n_grg x n_sat x pol dimensions, so
            # stack the neszs of S-1 and the companions and add a singleton
            # dimension to broadcast over the polarisations.
            neszs = np.stack((nesz_S1, nesz_hrmny, nesz_hrmny), axis=-1)
            noises = np.stack((noise_S1, noise_hrmny, noise_hrmny), axis=-1)
            sigma02pows = np.stack(
                (sigma02pow_S1, sigma02pow_hrmny, sigma02pow_hrmny),
                axis=-1,
            )
            sigma02pows_pert = np.stack(
                (
                    sigma02pow_pert_S1,
                    sigma02pow_pert_hrmny_a,
                    sigma02pow_pert_hrmny_b,
                ),
                axis=-1,
            )
            
            neszs = neszs[..., np.newaxis]
            noises = noises[..., np.newaxis]
            sigma02pows = sigma02pows[..., np.newaxis]
            sigma02pows_pert = sigma02pows_pert[..., np.newaxis]
        elif (nrcs_v.shape[-1] == 2) and (nrcs_v.ndim <= 3):
            neszs = np.stack((nesz_S1, nesz_hrmny), axis=-1)
            noises = np.stack((noise_S1, noise_hrmny), axis=-1)
            sigma02pows = np.stack((sigma02pow_S1, sigma02pow_hrmny), axis=-1)
            sigma02pows_pert = np.stack(
                (sigma02pow_pert_S1, sigma02pow_pert_hrmny_a),
                axis=-1,
            )
        else:
            neszs = np.stack((nesz_S1, nesz_hrmny, nesz_hrmny), axis=-1)
            noises = np.stack((noise_S1, noise_hrmny, noise_hrmny), axis=-1)
            sigma02pows = np.stack(
                (sigma02pow_S1, sigma02pow_hrmny, sigma02pow_hrmny),
                axis=-1,
            )
            sigma02pows_pert = np.stack(
                (
                    sigma02pow_pert_S1,
                    sigma02pow_pert_hrmny_a,
                    sigma02pow_pert_hrmny_b,
                ),
                axis=-1,
            )
        
        # Multilooking
        n_looks     = self.posting**2 / self.az_res / self.grg_res

        # Noise and speckle model
        # sigma_nrcs = overall uncertainty in the NRCS measurement
        # Does not include uncertainty in NESZ determination
        sigma_nrcs  = (nrcs_v.values + neszs)/np.sqrt(n_looks)
        if go_to_pow:
            # something cool
            pow = nrcs_v.values * sigma02pows + noises 
            sigma_pow = pow/np.sqrt(n_looks)
            pow_noisy = pow + sigma_pow * np.random.normal(0,1,nrcs_v.shape)
            pow_est = pow_noisy - noises
            nrcs_noisy = pow_est / sigma02pows_pert
        else:
            nrcs_noisy  = nrcs_v.values + neszs + sigma_nrcs * np.random.normal(0,1,nrcs_v.shape)
            # "Denoising": in real life you would need to estimate the noise levels
            nrcs_noisy  = nrcs_noisy - neszs

        return sigma_nrcs, neszs, nrcs_noisy

    
    def sigma_nrcs_old(self, nrcs_v):
        """
        Compute SNR driven NRCS uncertainty.

        Parameters
        ----------
        nrcs_v : ndarray
            NRCS values, last dimension should have two or three elements,
            corresonding to the Sentinel-1 and one or two companions.

        Returns
        -------
        ndarray
            NRCS measurement uncertainties, with same dimensions as nrcs_v.
        """
        t_new, inc_new = np.meshgrid(self.t_in_bs, self.obs_geo.inc_m, indexing="ij", sparse=True)
        nesz_hrmny = 10 ** (self.inc2dual_nesz((t_new, inc_new)) / 10)
        nesz_S1 = 10 ** (self.inc2s1_nesz((t_new, inc_new)) / 10)
        
        # RegularGridInterpolator always returns an array, so the check on the
        # type of nesz_harmony is no longer needed.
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
        
        snrs = nrcs_v / neszs
        n_looks = self.posting**2 / self.az_res / self.grg_res
        alpha_p = np.sqrt(1 / n_looks * ((1 + 1 / snrs) ** 2 + 1 / snrs**2))
        sigma_nrcs = alpha_p * nrcs_v
        return sigma_nrcs.to_numpy(), neszs
    
    def tops_dop_error(self, burst, aasr, obsgeo, par):
        """Estimate Doppler uncertainty for a TOPS burst.

        Parameters
        ----------
        burst : xarray.Dataset
            Burst data with ``nrcs`` and ``inc`` on ``(az, grg, sat, pol)``.
        aasr : object
            Azimuth-ambiguity data with ``inc_v`` and ``aasr_par`` attributes.
        obsgeo : ObsGeoTrio or ObsGeo
            Observation geometries used to compute the ATI time lag. With an
            ``ObsGeoTrio``, HA uses ``concordia`` and HB uses ``discordia``. A single
            ``ObsGeo`` is used for both companions.
        par : drama.io.cfg.ConfigFile
            Settings providing ``b_ati``, ``mode``, ``f0``, ``az_res``, ``grg_res``
            and ``mission_config_file``.

        Returns
        -------
        coh : numpy.ndarray
            ATI coherence on ``(az, grg, sat, pol)``; zero for Sentinel-1.
        std_dop : numpy.ndarray
            Doppler standard deviation in hertz on ``(az, grg, sat, pol)``.
        tau_ati : numpy.ndarray
            ATI time lag in seconds on ``(grg, sat)``.

        Sentinel-1 uses the Doppler-centroid-anomaly performance model. For the
        companions, coherence is the product of SNR, azimuth-ambiguity and system
        coherence, and is converted to an ATI phase and then a Doppler uncertainty.
        The SNR uses the NESZ of a single ATI phase centre (``inc2ati_nesz``), evaluated
        at ``self.t_in_bs``, since the interferogram is formed between the two phase
        centres. The S1 path uses ``self.s1_nesz`` through ``DCAPerf``.

        The bistatic geometry tables (ATI lag) and the performance files (AASR) are
        indexed by the transmitter (S1) incidence, which labels the ground point, so
        they are evaluated at the S1 incidence for all satellites, not at the
        bistatic incidence of the companions.
        """
        
        ati_b           = getattr(par,'b_ati')
        mode            = getattr(par,'mode')
        f0              = getattr(par,'f0')
        az_res          = getattr(par,'az_res')
        grg_res         = getattr(par,'grg_res')
        sys_cfg_file    = getattr(par,'mission_config_file')
        sys_cfg         = cfg.ConfigFile(sys_cfg_file)
        modecfg         = SARModeFromCfg(sys_cfg,mode)
        posting         = (burst.az[1]-burst.az[0]).to_numpy()
        sys_coh         = 0.98 #FIXME: this number should be justified
    
        modefromconf = mode_from_conf(sys_cfg, mode)
        PRFs = modefromconf[1]

        # Incidence angles. Geometry and performance tables are indexed by the S1 incidence.
        incidence = burst.inc
        inc_s1    = incidence.sel(sat='S1').to_numpy()                          # n_grg [rad]

        # Companion geometry per satellite (HA: concordia, HB: discordia)
        if hasattr(obsgeo, 'concordia'):
            geos = {'HA': obsgeo.concordia, 'HB': obsgeo.discordia}
            geo_default = obsgeo.concordia
        else:
            geos = {}
            geo_default = obsgeo

        # Get ATI parameters at the S1 incidence
        tau_ati = np.zeros((inc_s1.size, burst.sizes['sat']))
        for i, sat in enumerate(burst.sat.values):
            geo     = geos.get(str(sat), geo_default)
            atipar  = geo.swth_geo.bati2insarpar(inc_s1, f0=f0, ascending=geo.ascending)
            tau_ati[:, i] = np.abs(ati_b * np.asarray(atipar["dtdb"], dtype=float))

        # S1 incidences outside the geometry table give NaN. tau_ati is close to linear
        # in ground range, so extrapolate it from the valid samples.
        for i in range(tau_ati.shape[1]):
            mask = ~np.isnan(tau_ati[:, i])
            if mask.all():
                continue
            if mask.sum() < 2:
                raise ValueError("ATI time lag of %s is undefined: S1 incidence %.1f-%.1f deg is "
                                 "outside the geometry table" % (burst.sat.values[i],
                                 np.degrees(inc_s1.min()), np.degrees(inc_s1.max())))
            x = np.arange(tau_ati.shape[0])
            f = interp1d(x[mask], tau_ati[mask, i], kind="linear", fill_value="extrapolate")
            tau_ati[:, i] = f(x)
                
        # Determine (loss of) coherence over the swath and dca/ati performance
        # Ambiguity orders, in the order of the last dimension of aasr.aasr_par
        n_amb   = aasr.aasr_par.shape[-1]
        k_v     = np.concatenate((np.arange(-n_amb // 2, 0), np.arange(1, n_amb // 2 + 1)))
        coh     = np.zeros_like(burst.nrcs)
        std_dop = np.zeros_like(burst.nrcs)
        n_az    = burst.sizes['az']
        n_looks = posting**2 / az_res / grg_res

        # The PRF is set by the Sentinel-1 sub-swath, so select it with the S1 incidence
        # (in degrees). Points outside all sub-swaths get the nearest sub-swath.
        inc_s1_deg = np.degrees(inc_s1)
        swath      = modecfg.inc2swath(inc_s1_deg, degree=True)
        outside    = swath == 0
        if np.any(outside):
            swath_mid       = modecfg.incs.mean(axis=1)
            swath[outside]  = np.argmin(np.abs(inc_s1_deg[outside, np.newaxis] - swath_mid), axis=1) + 1
        prfs = PRFs[swath - 1]                                                  # n_grg

        # Time in burst of each azimuth line, to evaluate the AASR along the burst
        t_in_bs = np.atleast_1d(np.asarray(self.t_in_bs, dtype=float))
        if t_in_bs.size == 1:
            t_in_bs = np.full(n_az, t_in_bs[0])
        if t_in_bs.size != n_az:
            raise ValueError("t_in_bs has %d elements, but the burst has %d azimuth lines"
                             % (t_in_bs.size, n_az))
        # AASR per ambiguity on (t_in_burst, inc_v [deg]), clipped to the grid (no extrapolation)
        aasr_interp = RegularGridInterpolator((aasr.t_in_burst, aasr.inc_v), aasr.aasr_par,
                                              method="linear")
        t_q = np.clip(t_in_bs, aasr.t_in_burst[0], aasr.t_in_burst[-1])

        # NESZ of a single ATI phase centre (individual phase centre receiver), at the
        # S1 incidence. The ATI interferogram is formed between the two phase centres,
        # so this, not the combined (dual) NESZ, sets the noise decorrelation.
        inc_nesz         = inc_s1_deg if self.degrees else inc_s1
        t_n, i_n         = np.meshgrid(t_in_bs, inc_nesz, indexing="ij")
        nesz_ati         = 10 ** (self.inc2ati_nesz((t_n, i_n)) / 10)            # n_az x n_grg
        sidx = 0

        for sat in burst.sat:
            incs = incidence.sel(sat=sat).to_numpy()
            pidx = 0

            # Do DCA performance for S1
            if sat == 'S1':

                self.s1_dca_perf = DCAPerf(
                    self.s1_nesz,
                    self.b_ati,
                    posting,
                    f0=f0,
                    az_res=self.az_res,
                    grg_res=self.grg_res,
                    tx_name=self.txname,
                    rx_name=self.txname,
                )
            
                for pol in burst.pol:
                    nrcs_ = np.abs(burst.nrcs.sel(sat=sat,pol=pol).to_numpy())
                    std_dop[:,:,sidx,pidx] = self.s1_dca_perf.sigma_dop(incs*180/np.pi, 10*np.log10(nrcs_))
                    pidx += 1
                    
                sidx += 1

            # Do ATI performance for HA/B
            else:
                # Decorrelation due to azimuth ambiguities: the k-th ambiguity is shifted
                # by k*PRF in Doppler, so its ATI phase differs by 2*pi*k*PRF*tau_ati.
                # The AASR is tabulated against the S1 incidence.
                inc_q    = np.clip(inc_s1_deg, aasr.inc_v[0], aasr.inc_v[-1])
                t_g, i_g = np.meshgrid(t_q, inc_q, indexing="ij")
                aasr_par = aasr_interp((t_g, i_g))                              # n_az x n_grg x n_amb
                phase    = 2 * np.pi * k_v * (prfs * tau_ati[:, sidx])[:, np.newaxis]  # n_grg x n_amb
                coh_a    = (np.abs(1 + np.sum(aasr_par * np.exp(1j * phase), axis=-1))
                            / (1 + np.sum(aasr_par, axis=-1)))                   # n_az x n_grg

                for pol in burst.pol:
                    nrcs_ = np.abs(burst.nrcs.sel(sat=sat,pol=pol).to_numpy())

                    # Decorrelation due to noise. The single-look SNR sets the coherence;
                    # multilooking only enters the phase variance below.
                    snr     = nrcs_ / np.broadcast_to(nesz_ati, nrcs_.shape)
                    coh_snr = np.abs(1 / (1 + 1/snr))

                    # Overall coherence and ATI phase uncertainty
                    # FIXME: include RASR
                    coh[:,:,sidx,pidx]  = coh_snr * sys_coh * coh_a
                    std_phi_ati         = np.sqrt((1. - coh[:,:,sidx,pidx] ** 2.) / (2. * n_looks * coh[:,:,sidx,pidx] ** 2.))

                    # Overall Doppler uncertainty
                    std_dop[:,:,sidx,pidx] =  std_phi_ati / (2 * np.pi * tau_ati[:, sidx])
            
                    pidx += 1
                sidx += 1
    
        # Convert uncertainty in Doppler to velocity  
        # stdv_d = stdv_dop*3e8/f0/2

        return coh, std_dop, tau_ati
```

</details>
