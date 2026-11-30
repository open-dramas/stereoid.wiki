[API](API) / [stereoid.instrument.dca_performance](stereoid.instrument.dca_performance)

*class* · **Workflows:** Forward model

```python
class DCAPerf(nesz_data, b_ati, prod_res, tx_name='sentinel', rx_name='airbus_dual_rx', f0=None, sys_coh=0.99, az_res=20, grg_res=5, tx_ant=None, rx_ant=None)
```

Defined in [`stereoid/instrument/dca_performance.py`, line 79](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/dca_performance.py#L79)

#### Parameters

- **nesz_data**: NESZData object
- **b_ati**: physical along-track baseline
- **prod_res**: product resolution
- **f0**: radar frequency
- **sys_coh**: maximum coherence
- **tx_name**: name of tx system, as un config file
- **rx_name**: name of rx system, as un config file
- **az_res**: ...
- **grg_res**: ...
- **tx_ant**: tx antenna object. If None then it is constructed (default)
- **rx_ant**: rx antenna object. If None then it is constructed (default)

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) → [`tops_dop_error`](stereoid.instrument.tops_model.TopsModel.tops_dop_error) → [`DCAPerf`](stereoid.instrument.dca_performance.DCAPerf)

## Called by

- [`stereoid.instrument.tops_model.TopsModel.tops_dop_error`](stereoid.instrument.tops_model.TopsModel.tops_dop_error) — Estimate Doppler uncertainty for a TOPS burst.

<details><summary>Show source</summary>

```python
class DCAPerf(object):
    def __init__(self, nesz_data, b_ati, prod_res,
                 tx_name='sentinel', rx_name='airbus_dual_rx',
                 f0=None, sys_coh=0.99, az_res=20, grg_res=5,
                 tx_ant=None, rx_ant=None):
        """

        :param nesz_data: NESZData object
        :param b_ati: physical along-track baseline
        :param prod_res: product resolution
        :param f0: radar frequency
        :param sys_coh: maximum coherence
        :param tx_name: name of tx system, as un config file
        :param rx_name: name of rx system, as un config file
        :param az_res: ...
        :param grg_res: ...
        :param tx_ant: tx antenna object. If None then it is constructed (default)
        :param rx_ant: rx antenna object. If None then it is constructed (default)
        """
        self.nesz_data = nesz_data
        self.b_ati = b_ati
        self.prod_res = prod_res
        self.f0 = f0
        self.sys_coh = sys_coh
        self.inc2nesz = interp.interp1d(nesz_data.inc_v, nesz_data.nesz)
        self.naz = nesz_data.nesz.shape[0]
        self.caz = int(self.naz/2)
        self.az_res = az_res
        self.grg_res = grg_res
        # SAR modes
        self.sar_modes = sar.SARModeFromCfg(self.nesz_data.conf, self.nesz_data.modename)
        # Azimuth pattern
        txcnf = getattr(self.nesz_data.conf, tx_name)
        rxcnf = getattr(self.nesz_data.conf, rx_name)
        if hasattr(txcnf, 'wa_tx'):
            wa_tx = txcnf.wa_tx
        else:
            wa_tx = 1
        if hasattr(rxcnf, 'we_tx'):
            we_tx = rxcnf.we_tx
        else:
            we_tx = 1
        if tx_ant is None:
            tx_ant = sar.pattern(self.f0,
                                 type_a=txcnf.type_a, type_e=txcnf.type_e,
                                 La=txcnf.La, Le=txcnf.Le,
                                 el0=(np.degrees(np.mean(self.nesz_data.la_v)) - txcnf.tilt),
                                 Nel_a=txcnf.Na, Nel_e=txcnf.Ne,
                                 wa=wa_tx, we=we_tx)
        if rx_ant is None:
            if hasattr(rxcnf, 'wa_rx'):
                if type(rxcnf.wa_rx) is np.ndarray:
                    wa_rx = rxcnf.wa_rx
                else:
                    c0 = rxcnf.wa_rx
                    Na = rxcnf.Na
                    wa_rx = (c0 -
                             (1 - c0) * np.cos(2 * np.pi * np.arange(Na) / (Na - 1)))
            else:
                wa_rx = 1
            if hasattr(rxcnf, 'we_rx'):
                if type(rxcnf.we_rx) is np.ndarray:
                    we_rx = rxcnf.we_rx
                else:
                    c0 = rxcnf.we_rx
                    Ne = rxcnf.Ne
                    we_rx = (c0 -
                             (1 - c0) * np.cos(2 * np.pi * np.arange(Ne) / (Ne - 1)))
            else:
                we_rx = 1

            if hasattr(rxcnf, 'azimuth_spacing'):
                azimuth_spacing = rxcnf.azimuth_spacing
            else:
                azimuth_spacing = 1
            if hasattr(rxcnf, 'elevation_spacing'):
                elevation_spacing = rxcnf.elevation_spacing
            else:
                elevation_spacing = 1
            rx_ant = sar.pattern(self.f0,
                                 type_a=rxcnf.type_a, type_e=rxcnf.type_e,
                                 La=rxcnf.La, Le=rxcnf.Le,
                                 Nel_a=rxcnf.Na, Nel_e=rxcnf.Ne,
                                 wa=wa_rx, we=we_rx,
                                 spacing_a=azimuth_spacing, spacing_e=elevation_spacing)
            self.tx_pat = tx_ant   # .azimuth
            self.rx_pat = rx_ant   # .azimuth

    def tx_az_pat(self, ang, field=True, squint_rad=None, use_ne=False):
        """ Returns azimuth normalized pattern
            :param ang: angle in radians
            :param field: return field if True, intensity if False
            :param squint_rad: overides init squint. If it is a vector then
                               it will be combined with ang, following numpy
                               rules. So, this could be sued to calculate a
                               stack of patterns with different squints, or
                               to compute the pattern seen by a target in
                               TOPS or Spotlight mode
            :param use_ne:  use numexpr to speed up
        """
        # We return only the co-pol pattern
        return self.tx_pat.azimuth(ang, field=field, squint_rad=squint_rad, use_ne=use_ne)[0]

    def rx_az_pat(self, ang, field=True, squint_rad=None, use_ne=False):
        return self.rx_pat.azimuth(ang, field=field, squint_rad=squint_rad, use_ne=use_ne)[0]

    def sigma_dop(self, inc_0_in, sigma_0_in, az=None, degree=True):
        """

        :param inc_0_in: scalar or matrix with same dimensions as sigma_0_in
        :param sigma_0_in:
        :param az:
        :param degree:
        :return:
        """
        inc_0 = np.atleast_1d(inc_0_in)
        sigma_0 = np.atleast_1d(sigma_0_in)
        if az is None:
            az = self.caz
        nesz = self.inc2nesz(inc_0)[az]
        snr = sigma_0 - nesz
        # FIXME: treating ambiguity as white noise, ignoring spectrum
        # Need a better strategy for different values of PRF
        swths = self.sar_modes.inc2swath(inc_0, degree=degree)
        swths = np.broadcast_to(swths, snr.shape)
        
        # Wave mode: 
        if self.sar_modes.short_name == 'WV':
            swths = swths + 1
            
        unique_swaths = np.unique(swths)
        sigma_fd = np.zeros_like(sigma_0_in)
        
        for swth in unique_swaths:
            # print(swth)
            if swth > 0:
                prf = self.sar_modes.prfs[swth - 1]
                if swths.size > 1:
                    # We need to filter
                    selected = np.where(swths == swth)
                    snr_ = snr[selected]
                    
                    # FIXME antenna length is hardcoded
                    sigma_fd_ = doppler_centroid.stripmap(
                        12, 
                        self.grg_res, 
                        self.prod_res, 
                        numerical=True,
                        snr_db=snr_, 
                        La2=None,
                        v_ef=orbit_to_vel(698e3),
                        az_res=self.az_res,
                        rx_pat=self.rx_az_pat,
                        tx_pat=self.tx_az_pat,
                        f0=self.f0,
                        prf=prf)
                    
                    sigma_fd[selected] = sigma_fd_
                else:
                    snr_ = snr
                    # FIXME antenna length is hardcoded
                    sigma_fd = doppler_centroid.stripmap(
                        12, 
                        self.grg_res, 
                        self.prod_res, 
                        numerical=True,
                        snr_db=snr_, 
                        La2=None,
                        v_ef=orbit_to_vel(698e3),
                        az_res=self.az_res,
                        rx_pat=self.rx_az_pat,
                        tx_pat=self.tx_az_pat,
                        f0=self.f0,
                        prf=prf)

        return sigma_fd

    def sigma_vdop(self, inc_0, sigma_0, az=None, degree=True):
        wl = cnst.c / self.f0
        sigma_v = wl / 2 * self.sigma_dop(inc_0, sigma_0, az=az, degree=degree)
        return sigma_v
```

</details>
