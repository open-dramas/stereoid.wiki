[API](API) / [stereoid.instrument.tops_model](stereoid.instrument.tops_model) / [`TOPSAcquisitions`](stereoid.instrument.tops_model.TOPSAcquisitions)

*method* · **Workflows:** Forward model

```python
def TOPSAcquisitions.get_all_bursts(self, subswath: xr.Dataset, demarc: bool, data_var_name: str)
```

Defined in [`stereoid/instrument/tops_model.py`, line 232](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/tops_model.py#L232)

Finds all the bursts contained in a scene for a given subswath.

#### Parameters

- **subswath** (xarray.Dataset): Dataset representing the subswath from which bursts are extracted.
- **demarc**: bool ???
- **data_var_name**: str Name of the data variable to address in the burst xr.Dataset, ex. 'nrcs'

#### Returns

- **bursts**: list of xarray.Dataset(s) List containing all of the extracted bursts.
- **nBursts**: int Number of bursts contained in the subswath

#### Notes

This method iteratively calls get_burst() until a complete burst with no coverage is returned. The bursts are not handled further.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) → [`get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) → [`get_all_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_all_bursts)

## Calls

- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_burst`](stereoid.instrument.tops_model.TOPSAcquisitions.get_burst) — Retrieve a specific burst from the given subswath dataset.

## Called by

- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) — Apply the TOPS radar noise model to every burst of a subswath.

<details><summary>Show source</summary>

```python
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
```

</details>
