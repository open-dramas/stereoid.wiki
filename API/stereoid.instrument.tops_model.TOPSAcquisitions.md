[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model)

*class* · **Workflows:** Forward model

```python
class TOPSAcquisitions(parameters: TOPSParameters, az_offset: float, az_sampling: float = SLC_AZ_SAMPLING, nr_demarc_lines: int = SLC_NR_DEMARC_LINES, fstr_s1=None, fstr_dual=None, fstr_ati=None, aasr=None, obs_geo_normal=None, par=None)
```

Defined in [`stereoid/instrument/tops_model.py`, line 64](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L64)

A class to implement functionality related to extracting and mosaicing TOPS bursts.

## Methods used in these workflows

| Method | Summary |
| --- | --- |
| [`get_burst`](stereoid.instrument.tops_model.TOPSAcquisitions.get_burst) | Retrieve a specific burst from the given subswath dataset. |
| [`get_all_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_all_bursts) | Finds all the bursts contained in a scene for a given subswath. |
| [`get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) | Apply the TOPS radar noise model to every burst of a subswath. |
| [`mosaic`](stereoid.instrument.tops_model.TOPSAcquisitions.mosaic) | Mosaic multiple bursts along the azimuth direction. |
| [`extract_subswath`](stereoid.instrument.tops_model.TOPSAcquisitions.extract_subswath) | Extract a specific subswath from the given dataset. |
| [`tops_synchronization_error`](stereoid.instrument.tops_model.TOPSAcquisitions.tops_synchronization_error) | Simulate the bistatic clock-synchronization Doppler error for one burst. |

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
class TOPSAcquisitions:
    """A class to implement functionality related to extracting and
    mosaicing TOPS bursts."""

    def __init__(
        self,
        parameters: TOPSParameters,
        az_offset: float,
        az_sampling: float = SLC_AZ_SAMPLING,
        nr_demarc_lines: int = SLC_NR_DEMARC_LINES,
        fstr_s1=None,
        fstr_dual=None,
        fstr_ati=None,
        aasr=None,
        obs_geo_normal=None,
        par=None,
    ):
        self.parameters = parameters
        self.az_offset = az_offset
        self.az_sampling = az_sampling
        self.nr_demarc_lines = nr_demarc_lines
        self.aasr = aasr
        self.obs_geo_normal = obs_geo_normal
        self.par = par
        self.radarm = None
        if (
            fstr_s1 is not None
            and fstr_dual is not None
            and fstr_ati is not None
            and par is not None
        ):
            self.radarm = TopsModel(
                np.array([0.0]),
                getattr(par, "l1_resolution"),
                ObsGeo(0.0, 0.0, 0.0),
                fstr_s1,
                fstr_dual,
                fstr_ati,
                par=par,
                az_res=getattr(par, "az_res"),
                prod_res=getattr(par, "l1_resolution"),
                b_ati=getattr(par, "b_ati"),
            )

    def get_burst(
        self,
        subswath: xr.Dataset,
        burst_nr: int,
        demarc: bool = True,
        data_var_name: str = "nrcs",
    ) -> xr.Dataset:
        """
        Retrieve a specific burst from the given subswath dataset.

        Parameters
        ----------
        subswath : xarray.Dataset
            Dataset representing the subswath from which to extract the burst.

        burst_nr : int
            The number of the burst to retrieve. The minimum is 1 and the
            maximum is determined by the number of bursts within the
            acquisition.

        demarc : bool, default=True
            Whether to set the demarcation lines at the burst edges to NaN.

        data_var_name : str, default='nrcs'
            Not used; ``nrcs`` and ``dop`` are always masked.

        Returns
        -------
        xarray.Dataset
            Dataset representing the specified burst.

        Notes
        -----
        This method extracts and returns a specific burst from the provided subswath dataset.
        The burst number (burst_nr) indicates the position of the desired burst.

        Examples
        --------
        >>> burst_data = tops_acqs.get_burst(subswath_data, 2)
        """
        # az_start = subswath.isel(az=0).az.to_numpy()
        az_start                = subswath.starting_az
        burst_length            = self.parameters.burst_length
        overlap_length          = self.parameters.overlap_length
        cycle_time              = 2.75
        subswath_switching_time = 0.01

        # Determine burst boundaries in azimuth
        starting_point  = self.az_offset + az_start
        burst_beginning = starting_point + (burst_nr - 1) * (burst_length - overlap_length)
        burst_end       = starting_point + (burst_nr * burst_length - (burst_nr - 1) * overlap_length)
        az_mask         = (subswath.az >= burst_beginning) & (subswath.az <= burst_end)
        burst           = subswath.isel(az=az_mask)
        
        if burst.az.shape[0] == 0:
            return burst

        demarc_interval = self.az_sampling * self.nr_demarc_lines
        mean_ground_rectilinear_v = self.parameters.mean_ground_rectilinear_v()
        demarc_length = demarc_interval * mean_ground_rectilinear_v
     

        mask_beginning = burst.az < (burst.az.min() + demarc_length)
        mask_end = burst.az > (burst.az.max() - demarc_length)
        mask_demarc = mask_beginning | mask_end

        burst_duration = self.parameters.burst_duration
        burst_overlap = self.parameters.overlap_duration
         
        zero_doppler_time = (burst.az - self.az_offset).to_numpy() / mean_ground_rectilinear_v
        burst = burst.assign_coords(azimuth_time=("az", zero_doppler_time))

        # These are the exact zero-Doppler times of the first and last lines but
        # since we are not interpolating the subswath to these exact values, the
        # first and last values of zero_doppler_time can be different. Store
        # these exact values as attributes.
        switching_time = (subswath.subswath_number - 1) * 0.9
        burst_beginning_zdt = switching_time + (burst_nr - 1) * (burst_duration - burst_overlap)
        burst_end_zdt = (switching_time + burst_nr * burst_duration - (burst_nr - 1) * burst_overlap)
        

        # PC: this value just gets overwritten ?
        # if burst_nr == 1 and subswath.subswath_number == 1:
        #     initial_sensing_time = 0
        # else:
        #     initial_sensing_time = self.parameters.burst_sensing_duration[subswath.subswath_number - 1]
        
        
        
        # Determine subswath initial sensing time
        if subswath.subswath_number == 1:
            initial_sensing_time = 0
        else:
            previous_subswath = subswath.subswath_number - 1
            i_of_previous_subswath = (previous_subswath - 1) % 3
            initial_sensing_time = (np.sum(self.parameters.burst_sensing_duration[: i_of_previous_subswath + 1])
                                 + len(range(i_of_previous_subswath + 1)) * subswath_switching_time)

        # Determine sensing times of first and last lines of the burst    
        first_line_sensing_time = initial_sensing_time + (burst_nr - 1) * cycle_time
        last_line_sensing_time = first_line_sensing_time + self.parameters.burst_sensing_duration[subswath.subswath_number - 1]
        
        # Interpolate the sensing time over the burst duration and assign as a coordinate
        sensing_time = np.interp(
            burst.az,
            np.linspace(burst_beginning, burst_end),
            np.linspace(first_line_sensing_time, last_line_sensing_time),
        )
        burst = burst.assign(sensing_time=("az", sensing_time))
        burst = burst.assign_attrs(
            azimuth_overlap_length = overlap_length,
            first_zdt = burst_beginning_zdt,
            last_zdt = burst_end_zdt,
            first_line_sensing_time = first_line_sensing_time,
            last_line_sensing_time = last_line_sensing_time,
        )

        if demarc:
            burst["nrcs"] = burst.nrcs.where(~mask_demarc, np.nan)
            burst["dop"] = burst.dop.where(~mask_demarc, np.nan)
        
        burst = burst.assign(mask_demarc=mask_demarc)
        return burst

    def get_all_bursts(self, subswath: xr.Dataset, demarc: bool, data_var_name: str):
        """
        Finds all the bursts contained in a scene for a given subswath.

        Parameters
        ----------
        subswath : xarray.Dataset
            Dataset representing the subswath from which bursts are extracted.

        demarc: bool
            ???

        data_var_name: str
            Name of the data variable to address in the burst xr.Dataset, ex. 'nrcs'

        Returns
        -------
        bursts: list of xarray.Dataset(s)
            List containing all of the extracted bursts.

        nBursts: int
            Number of bursts contained in the subswath

        Notes
        -----
        This method iteratively calls get_burst() until a complete burst with no 
        coverage is returned. The bursts are not handled further. 
        """

        bursts = []
        coverage = True
        nBursts = 0

        while coverage == True:
            burst = self.get_burst(subswath, nBursts+1, demarc, data_var_name)
            # if burst.az.shape[0] == 0:
            if burst.az.shape[0] < self.nr_demarc_lines:
                break
            else:
                bursts.append(burst)
                nBursts=nBursts+1
        
        bursts.reverse()

        return bursts, nBursts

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

    def mosaic(
        self,
        bursts: list,
        remove_overlap: bool,
    ) -> xr.Dataset:
        """
        Mosaic multiple bursts along the azimuth direction.

        Parameters
        ----------
        bursts: list of xarray.Dataset(s)
            List containing all of the bursts to be stitched.

        remove_overlap : bool
            Whether to remove the overlap regions of the bursts.

        Returns
        -------
        xarray.Dataset
            Mosaicked dataset containing bursts concatenated along the azimuth direction.

        Notes
        -----
        This method extracts bursts from the given subswath, removes azimuth overlap,
        and concatenates them along the azimuth direction to create a mosaicked dataset.

        The azimuth overlap length is determined from the attributes of the first burst.

        Examples
        --------
        >>> mosaic_dataset = tops_acqs.mosaic(list_of_bursts)
        """
        
        nr_of_bursts = len(bursts)
        bursts.reverse()
        b1 = bursts[0]
        
        if remove_overlap:
            overlap_length = b1.attrs["azimuth_overlap_length"]
            az_sampling = b1.az[1] - b1.az[0]
            samples_overlap = int(np.floor(overlap_length / az_sampling) / 2)
            if not samples_overlap:
                raise ValueError(
                    "There are no overlapping samples to remove. This can occur then the sampling is too coarse or if the bursts are created without the overlap regions.",
                    overlap_length,
                    az_sampling,
                )
            b1 = b1.isel(az=slice(samples_overlap, -samples_overlap))
            bursts[0] = b1
            for i in range(1, nr_of_bursts):
                bursts[i] = bursts[i].isel(az=slice(samples_overlap, -samples_overlap))
           
        return xr.concat(bursts, dim="az", data_vars='all')
    
    def mosaic_from_subswath(
        self,
        subswath: xr.Dataset,
        nr_of_bursts: int,
        remove_overlap: bool,
        demarc: bool = True,
        data_var_name: str = "nrcs",
    ) -> xr.Dataset:
        """
        Mosaic multiple bursts along the azimuth direction.

        Parameters
        ----------
        subswath : xarray.Dataset
            Dataset representing the subswath from which bursts are extracted.

        nr_of_bursts : int
            Number of bursts to mosaic.

        remove_overlap : bool
            Whether to remove the overlap regions of the bursts.

        Returns
        -------
        xarray.Dataset
            Mosaicked dataset containing bursts concatenated along the azimuth direction.

        Notes
        -----
        This method extracts bursts from the given subswath, removes azimuth overlap,
        and concatenates them along the azimuth direction to create a mosaicked dataset.

        The azimuth overlap length is determined from the attributes of the first burst.
        The specified number of bursts (nr_of_bursts) are processed and mosaicked.

        Examples
        --------
        >>> mosaic_dataset = tops_acqs.mosaic(subswath_data, 3)
        """
        az_sampling = subswath.az[1] - subswath.az[0]
        b1 = self.get_burst(subswath, 1, demarc, data_var_name)
        if remove_overlap:
            overlap_length = b1.attrs["azimuth_overlap_length"]
            samples_overlap = int(np.floor(overlap_length / az_sampling) / 2)
            if not samples_overlap:
                raise ValueError(
                    "There are no overlapping samples to remove. This can occur then the sampling is too coarse or if the bursts are created without the overlap regions.",
                    overlap_length,
                    az_sampling,
                )
            b1 = b1.isel(az=slice(samples_overlap, -samples_overlap))
        lines = np.linspace(0, len(b1.az) - 1, len(b1.az))
        b1 = b1.assign_coords(line=("az", lines))
        b1 = b1.swap_dims({"az": "line"})
        bursts = [b1]
        for i in range(2, nr_of_bursts + 1):
            burst = self.get_burst(subswath, i, demarc, data_var_name)
            if remove_overlap:
                burst = burst.isel(az=slice(samples_overlap, -samples_overlap))
            lines = np.linspace(
                bursts[i - 2].isel(line=-1).line + 1,
                bursts[i - 2].isel(line=-1).line + 1 + len(burst.az) - 1,
                len(burst.az),
            )
            burst = burst.assign_coords(line=("az", lines))
            burst = burst.swap_dims({"az": "line"})
            bursts.append(burst)
        return xr.concat(bursts, dim="line")

    def extract_subswath(
        self, 
        data: xr.Dataset, 
        subswath_nr: int, 
        drop_invalid: Optional[bool] = False
    ) -> xr.Dataset:
        """
        Extract a specific subswath from the given dataset.

        Parameters
        ----------
        data : xarray.Dataset
            The input dataset containing subswaths.

        subswath_nr : int
            The number indicating the subswath to be extracted starting from 1.

        drop_invalid : bool
            If True, the samples that correspond to switching time from the
            previous burst to the current one are dropped. If False, the samples
            at that location are replaced with NaN.

        Returns
        -------
        xarray.Dataset
            Dataset representing the specified subswath.

        Notes
        -----
        This method extracts and returns a specific subswath from the provided xarray dataset.
        The subswath number (subswath_nr) is used to identify the desired subswath.
        """
        subswath_nr -= 1
        inc_near = self.parameters.inc_near[subswath_nr]
        inc_far = self.parameters.inc_far[subswath_nr]
        
        if "sat" in data.dims:
            subswath_mask = ((data.isel(sat=0).inc >= inc_near) & (data.isel(sat=0).inc <= inc_far)).to_numpy()
        else:
            subswath_mask = ((data.inc >= inc_near) & (data.inc <= inc_far)).to_numpy()

        subswath_range_cut = data.isel(grg=subswath_mask)
        subswath_switching_time = 0.9
        mean_ground_rectilinear_v = self.parameters.mean_ground_rectilinear_v()
        azimuth_switching_gap = (subswath_switching_time * mean_ground_rectilinear_v * subswath_nr)
        starting_az = subswath_range_cut.az.min()
        subswath_starting_az = starting_az + azimuth_switching_gap
        subswath_range_cut = subswath_range_cut.assign_attrs(subswath_number=subswath_nr + 1)
        
        subswath = subswath_range_cut.where(subswath_range_cut.az >= subswath_starting_az, np.nan, drop=drop_invalid)
        subswath = subswath.assign_attrs({'starting_az': subswath_starting_az.to_numpy()})

        return subswath

    def tops_synchronization_error(self,data_in,par):
        """Simulate the bistatic clock-synchronization Doppler error for one burst.

        Parameters
        ----------
        data_in : xarray.Dataset
            Burst data with ``az`` and ``grg`` coordinates and a ``sensing_time``
            field in seconds.
        par : drama.io.cfg.ConfigFile
            Settings providing ``clock_err_bw`` (synchronization filter bandwidth in
            hertz) and ``clock_err_power`` (residual phase-error power in deg^2).

        Returns
        -------
        xarray.Dataset
            ``data_in`` merged with ``ati_sync_err``, the ATI Doppler error in hertz
            on ``(az, grg, sat, pol)``. The Sentinel-1 error is zero.

        For each companion, low-pass filtered white noise is scaled to the required
        phase-error power. The time derivative of that phase history is the ATI
        Doppler error, sampled at each pixel's sensing time. See
        Rodrigues-Silva et al. (2024), doi:10.1109/TGRS.2024.3406797.
        """
    
        # Simulates a bistatic clock synchronization error for a 
        # single burst. Ideally we would want a continuous error over the entire
        # scene but the radar model is called per burst, also the clock error signal 
        # could become extremely large in that case. 

        # Refer to Rodrigues-Silva et al. (2024) 0.1109/TGRS.2024.3406797 and
        # Andreas's thesis Chapter 4

        az              = data_in.az
        grg             = data_in.grg
        sensing_time    = data_in['sensing_time'].to_numpy()
        fs              = 50 # Hz, comfortably higher than 3 Hz filter

        # Add a few seconds to the sensing time to avoid edges
        tmin            = np.nanmin(data_in['sensing_time']) - 5
        tmax            = np.nanmax(data_in['sensing_time']) + 5
        delta_f         = 1/(tmax-tmin)
        t               = np.arange(tmin,tmax,1/fs)
        f               = np.arange(-fs/2,fs/2,delta_f)
        
        # Add 1 extra Hz to cutoff to make passband flat
        cutoff          = getattr(par,'clock_err_bw')/2 + 1
        sync_err        = { 'S1': np.zeros_like(sensing_time),
                            'HA': np.zeros_like(sensing_time),
                            'HB': np.zeros_like(sensing_time)
                            }

        for sat in ['HA','HB']:
            # Start with AWGN and LPF it
            noise_in    = np.random.randn(t.shape[0])
            b, a        = butter(6, cutoff, btype='low', analog=False, fs=fs) # type: ignore
            noise_filt  = filtfilt(b, a, noise_in)

            # Calculate required gain
            # Get the initial noise power over the specified bandwidth
            noise_ft    = fftshift(fft(noise_filt*1/fs))
            idx         = np.where(np.abs(f)<=cutoff-1)
            init_power  = integrate.trapezoid(np.power(np.abs(noise_ft[idx]),2),f[idx],delta_f)

            # Residual signal should have PSD 4 deg^2/Hz over [-2,2] = 16 deg^2
            req_power   = getattr(par,'clock_err_power') # default: 16 deg^2
            gain        = np.sqrt(req_power/init_power)
            noise_out   = noise_filt * gain

            # Convert to radians
            noise_out   = noise_out * np.pi/180

            # Estimate the ATI Doppler error
            # The ATI error is caused by the difference in sync phase over the time b_ati.
            # Due to the low-pass nature of the signal, this is essentially a constant slope
            # which can be found by taking the derivative of the sync phase error wrt to time,
            # even though the sampling period is much longer than tau_ati.
            # delta_phi/delta_t_samp = delta_phi_ati/tau_ati

            dphi_dt     = np.diff(noise_out) * fs
            dphi_dt     = np.insert(dphi_dt, 0, 0.)

            # Loop over sensing time and match closest sensing time to synchronization error history
            for i in range(0,data_in.az.size):
                for j in range(0,data_in.grg.size):
                    idx = np.argmin(np.abs(t - sensing_time[i,j]))
                    
                    # Divide by 2pi to get doppler frequency in Hz
                    sync_err[sat][i,j] = dphi_dt[idx]/(2*np.pi)
                
        # Convert to xarray Dataset and merge with burst
        # Sync err will be the same for both polarizations
        data = np.stack([np.stack([ sync_err['S1'],
                                    sync_err['HA'],
                                    sync_err['HB']],axis=2),
                        np.stack([  sync_err['S1'],
                                    sync_err['HA'],
                                    sync_err['HB']],axis=2)],
                        axis=3)
        
        sync_err_xr = xr.DataArray( data,
                                    dims=('az','grg','sat','pol'), 
                                    coords={
                                        "az": az,
                                        "grg": grg,
                                        "sat":['S1','HA','HB'],
                                        "pol":['m','M'],
                                    },
        )

        sync_err_xr = sync_err_xr.rename('ati_sync_err')
        sync_err_xr = sync_err_xr.to_dataset(promote_attrs=True)
        data_out    = xr.merge([data_in,sync_err_xr])

        return data_out
```

</details>
