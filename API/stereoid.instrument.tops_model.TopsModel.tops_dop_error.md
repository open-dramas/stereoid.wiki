[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TopsModel`](stereoid.instrument.tops_model.TopsModel)

*method* · **Workflows:** Forward model

```python
def TopsModel.tops_dop_error(self, burst, aasr, obsgeo, par)
```

Defined in [`stereoid/instrument/tops_model.py`, line 1039](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L1039)

Estimate Doppler uncertainty for a TOPS burst.

#### Parameters

- **burst** (xarray.Dataset): Burst data with `nrcs` and `inc` on `(az, grg, sat, pol)`.
- **aasr** (object): Azimuth-ambiguity data with `inc_v` and `aasr_par` attributes.
- **obsgeo** (ObsGeoTrio or ObsGeo): Observation geometries used to compute the ATI time lag. With an `ObsGeoTrio`, HA uses `concordia` and HB uses `discordia`. A single [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo) is used for both companions.
- **par** (drama.io.cfg.ConfigFile): Settings providing `b_ati`, `mode`, `f0`, `az_res`, `grg_res` and `mission_config_file`.

#### Returns

- **coh** (numpy.ndarray): ATI coherence on `(az, grg, sat, pol)`; zero for Sentinel-1.
- **std_dop** (numpy.ndarray): Doppler standard deviation in hertz on `(az, grg, sat, pol)`.
- **tau_ati** (numpy.ndarray): ATI time lag in seconds on `(grg, sat)`.

Sentinel-1 uses the Doppler-centroid-anomaly performance model. For the companions, coherence is the product of SNR, azimuth-ambiguity and system coherence, and is converted to an ATI phase and then a Doppler uncertainty. The SNR uses the NESZ of a single ATI phase centre (`inc2ati_nesz`), evaluated at `self.t_in_bs`, since the interferogram is formed between the two phase centres. The S1 path uses `self.s1_nesz` through [`DCAPerf`](stereoid.instrument.dca_performance.DCAPerf).

The bistatic geometry tables (ATI lag) and the performance files (AASR) are indexed by the transmitter (S1) incidence, which labels the ground point, so they are evaluated at the S1 incidence for all satellites, not at the bistatic incidence of the companions.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) → [`tops_dop_error`](stereoid.instrument.tops_model.TopsModel.tops_dop_error)

## Calls

- [`stereoid.instrument.dca_performance.DCAPerf`](stereoid.instrument.dca_performance.DCAPerf) — :param nesz_data: NESZData object :param b_ati: physical along-track baseline :param prod_res: product resolution :param f0: radar frequency :param sys_coh: maximum coherence :param tx_name: name of tx system, as un config file :param rx_name: name of rx system, as un config file :param az_res: ... :param grg_res: ... :param tx_ant: tx antenna object. If None then it is constructed (default) :param rx_ant: rx antenna object. If None then it is constructed (default)

## Called by

- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) — Apply the TOPS radar noise model to every burst of a subswath.

<details><summary>Show source</summary>

```python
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
