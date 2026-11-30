[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions)

*method* · **Workflows:** Forward model

```python
def TOPSAcquisitions.mosaic(self, bursts: list, remove_overlap: bool) -> xr.Dataset
```

Defined in [`stereoid/instrument/tops_model.py`, line 394](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L394)

Mosaic multiple bursts along the azimuth direction.

#### Parameters

- **bursts**: list of xarray.Dataset(s) List containing all of the bursts to be stitched.
- **remove_overlap** (bool): Whether to remove the overlap regions of the bursts.

#### Returns

- **xarray.Dataset**: Mosaicked dataset containing bursts concatenated along the azimuth direction.

#### Notes

This method extracts bursts from the given subswath, removes azimuth overlap, and concatenates them along the azimuth direction to create a mosaicked dataset.

The azimuth overlap length is determined from the attributes of the first burst.

#### Examples

```
>>> mosaic_dataset = tops_acqs.mosaic(list_of_bursts)
```

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`mosaic`](stereoid.instrument.tops_model.TOPSAcquisitions.mosaic)

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.

<details><summary>Show source</summary>

```python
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
```

</details>
