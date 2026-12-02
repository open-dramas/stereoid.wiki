[API](API) / [stereoid.oceans.scene_preparation.scene_tools](stereoid.oceans.scene_preparation.scene_tools)

*function* · **Workflows:** Forward model

```python
def construct_swan_filepath(swan_path: str, swan_dir: str, sizeaz: Sequence = None, sizer: Sequence = None) -> str
```

Defined in [`stereoid/oceans/scene_preparation/scene_tools.py`, line 347](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/scene_tools.py#L347)

Constructs the path to the SWAN netCDF file.

The file name includes the boundaries of the azimuth and range coordinates if those are passed to the function as arguments. The file name constructed has the format: {swan_ascii_filename}_x_{min_range}_{max_range}_y_{min_azimuth}_{max_azimuth}

#### Parameters

- **swan_path** (str): The path to the SWAN ASCII file.
- **swan_dir** (str): Path to the directory to store the output as a netCDF file.
- **sizeaz** (Sequence): Sequence where the first element is the minimum azimuth coordinate and the second is the maximum azimuth coordinate (Default Value is None).
- **sizer** (Sequence): Sequence where the first element is the minimum range coordinate and the second is the maximum range coordinate (Default value is None).

#### Returns

- **str**: The path to the netCDF file where the partitioned dataset was saved.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`prepare_wave_spectrum`](stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum) → [`construct_swan_filepath`](stereoid.oceans.scene_preparation.scene_tools.construct_swan_filepath)

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum`](stereoid.oceans.scene_preparation.scene_tools.prepare_wave_spectrum) — Read the long-wave spectra and prepare them for the forward model.

<details><summary>Show source</summary>

```python
def construct_swan_filepath(
    swan_path: str, swan_dir: str, sizeaz: Sequence = None, sizer: Sequence = None
) -> str:
    """
    Constructs the path to the SWAN netCDF file.

    The file name includes the boundaries of the azimuth and range coordinates
    if those are passed to the function as arguments. The file name constructed
    has the format:
    {swan_ascii_filename}_x_{min_range}_{max_range}_y_{min_azimuth}_{max_azimuth}

    Parameters
    ----------
    swan_path : str
        The path to the SWAN ASCII file.
    swan_dir : str
        Path to the directory to store the output as a netCDF file.
    sizeaz : Sequence
        Sequence where the first element is the minimum azimuth coordinate and the
        second is the maximum azimuth coordinate (Default Value is None).
    sizer : Sequence
        Sequence where the first element is the minimum range coordinate and the
        second is the maximum range coordinate (Default value is None).

    Returns
    -------
    str
        The path to the netCDF file where the partitioned dataset was saved.
    """
    input_file_name, _ = os.path.splitext(os.path.basename(swan_path))
    if (sizer is None) or (sizeaz is None):
        filename = os.path.join(swan_dir, input_file_name + ".nc")
    else:
        xmin, xmax = sizer
        ymin, ymax = sizeaz
        xy = f"x_{int(xmin // 1000):03}_{int(xmax // 1000):03}_y_{int(ymin // 1000):03}_{int(ymax // 1000):03}"
        filename = os.path.join(swan_dir, input_file_name + "_" + xy + ".nc")
    return filename
```

</details>
