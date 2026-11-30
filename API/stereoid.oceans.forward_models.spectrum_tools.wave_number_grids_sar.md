[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*function* · **Workflows:** Forward model

```python
def wave_number_grids_sar(scene_size, dx=5, dy=5)
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 181](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L181)

Wave numbers for SAR spectra in a Cartesian grids (kx=cross,ky=along)

#### Parameters

- **scene_size**: int Number of points in the x and y direction
- **dx = 5** (float): Range resolution
- **dy = 15: float**: Azimuthal resolution

#### Returns

- **dict**: Dictionary with k_x, k_y, k, omega, phi, dks

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`wave_number_grids_sar`](stereoid.oceans.forward_models.spectrum_tools.wave_number_grids_sar)

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def wave_number_grids_sar(scene_size, dx=5, dy=5):
    """
    Wave numbers for SAR spectra in a Cartesian grids (kx=cross,ky=along)
    Parameters:
    -----------
    scene_size: int
        Number of points in the x and y direction
    dx = 5 : float
        Range resolution
    dy = 15: float
        Azimuthal resolution
    Returns
    -------
    dict
       Dictionary with k_x, k_y, k, omega, phi, dks
    """
    Nx = int(scene_size / dx)
    Ny = int(scene_size / dy)
    dkx = 2 * np.pi / scene_size  # (Nx*dx)  # deviates slightly from scene size
    dky = 2 * np.pi / scene_size  # (Ny*dy)
    
    kx = 2 * np.pi * np.fft.fftfreq(Nx, dx)
    ky = 2 * np.pi * np.fft.fftfreq(Ny, dy)
    
    if Nx % 2 == 0:
        idx = np.argmin(kx)
        kx = np.delete(kx,idx)
        Nx = len(kx)
    if Ny % 2 == 0:
        idx = np.argmin(ky)
        ky = np.delete(ky,idx)
        Ny = len(ky)
    
    # reshape kx for broadcasting
    kx = kx.reshape((1, Nx))
    # create a meshgrid from kx
    kx = np.dot(np.ones((Ny, 1)), kx)
    
    
    ky = ky.reshape((Ny, 1))
    ky = np.dot(ky, np.ones((1, Nx)))
    k = np.sqrt(kx ** 2 + ky ** 2)
    omega = np.sqrt(G * k)  # angular velocity

    # 0 is cross-track direction waves, 90 along-track
    phi = np.arctan2(ky, kx)

    # 0 is cross-track direction waves, 90 along-track
    dks = dkx * dky * np.ones(kx.shape)
    return {"k_x": kx, "k_y": ky, "k": k,
            "omega": omega, "phi": phi, "dks": dks}
```

</details>
