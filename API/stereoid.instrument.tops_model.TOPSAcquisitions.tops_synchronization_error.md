[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions)

*method* · **Workflows:** Forward model

```python
def TOPSAcquisitions.tops_synchronization_error(self, data_in, par)
```

Defined in [`stereoid/instrument/tops_model.py`, line 571](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L571)

Simulate the bistatic clock-synchronization Doppler error for one burst.

#### Parameters

- **data_in** (xarray.Dataset): Burst data with `az` and `grg` coordinates and a `sensing_time` field in seconds.
- **par** (drama.io.cfg.ConfigFile): Settings providing `clock_err_bw` (synchronization filter bandwidth in hertz) and `clock_err_power` (residual phase-error power in deg^2).

#### Returns

- **xarray.Dataset**: `data_in` merged with `ati_sync_err`, the ATI Doppler error in hertz on `(az, grg, sat, pol)`. The Sentinel-1 error is zero.

For each companion, low-pass filtered white noise is scaled to the required phase-error power. The time derivative of that phase history is the ATI Doppler error, sampled at each pixel's sensing time. See Rodrigues-Silva et al. (2024), doi:10.1109/TGRS.2024.3406797.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`tops_synchronization_error`](stereoid.instrument.tops_model.TOPSAcquisitions.tops_synchronization_error)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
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
