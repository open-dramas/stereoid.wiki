[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions)

*method* · **Workflows:** Forward model

```python
def TOPSAcquisitions.extract_subswath(self, data: xr.Dataset, subswath_nr: int, drop_invalid: Optional[bool] = False) -> xr.Dataset
```

Defined in [`stereoid/instrument/tops_model.py`, line 517](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L517)

Extract a specific subswath from the given dataset.

#### Parameters

- **data** (xarray.Dataset): The input dataset containing subswaths.
- **subswath_nr** (int): The number indicating the subswath to be extracted starting from 1.
- **drop_invalid** (bool): If True, the samples that correspond to switching time from the previous burst to the current one are dropped. If False, the samples at that location are replaced with NaN.

#### Returns

- **xarray.Dataset**: Dataset representing the specified subswath.

#### Notes

This method extracts and returns a specific subswath from the provided xarray dataset. The subswath number (subswath_nr) is used to identify the desired subswath.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`extract_subswath`](stereoid.instrument.tops_model.TOPSAcquisitions.extract_subswath)

## Calls

- [`stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v`](stereoid.instrument.tops_model.TOPSParameters.mean_ground_rectilinear_v) — Return the mean ground velocity of the burst footprint.

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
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
```

</details>
