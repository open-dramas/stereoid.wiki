[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions)

*method* · **Workflows:** Forward model

```python
def TOPSAcquisitions.get_burst(self, subswath: xr.Dataset, burst_nr: int, demarc: bool = True, data_var_name: str = 'nrcs') -> xr.Dataset
```

Defined in [`stereoid/instrument/tops_model.py`, line 108](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L108)

Retrieve a specific burst from the given subswath dataset.

#### Parameters

- **subswath** (xarray.Dataset): Dataset representing the subswath from which to extract the burst.
- **burst_nr** (int): The number of the burst to retrieve. The minimum is 1 and the maximum is determined by the number of bursts within the acquisition.
- **demarc** (bool, default=True): Whether to set the demarcation lines at the burst edges to NaN.
- **data_var_name** (str, default='nrcs'): Not used; `nrcs` and `dop` are always masked.

#### Returns

- **xarray.Dataset**: Dataset representing the specified burst.

#### Notes

This method extracts and returns a specific burst from the provided subswath dataset. The burst number (burst_nr) indicates the position of the desired burst.

#### Examples

```
>>> burst_data = tops_acqs.get_burst(subswath_data, 2)
```

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) → [`get_burst`](stereoid.instrument.tops_model.TOPSAcquisitions.get_burst)

## Calls

- [`stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v`](stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v) — Return the mean ground velocity of the burst footprint.

## Called by

- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_all_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_all_bursts) — Finds all the bursts contained in a scene for a given subswath.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) — Apply the TOPS radar noise model to every burst of a subswath.

<details><summary>Show source</summary>

```python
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
```

</details>
