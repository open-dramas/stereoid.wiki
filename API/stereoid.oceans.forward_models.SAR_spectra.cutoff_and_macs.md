[API](API) / [stereoid.oceans.forward_models.SAR_spectra](stereoid.oceans.forward_models.SAR_spectra)

*function* · **Workflows:** Forward model

```python
def cutoff_and_macs(waves: dict, obsgeo, compute_macs: Optional[bool] = True, compute_cutoff: Optional[bool] = True, vtx: Optional[np.ndarray] = np.zeros((3, 3)), wts: Optional[np.ndarray] = np.zeros((3, 3)))
```

Defined in [`stereoid/oceans/forward_models/SAR_spectra.py`, line 1455](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/SAR_spectra.py#L1455)

Compute the azimuth cut-off and MACS from a long-wave spectrum.

#### Parameters

- **waves** (dict): Long-wave spectrum with keys `S`, `k_x` and `k_y`.
- **obsgeo** (ObsGeoAngles): Observation angles.
- **compute_macs** (bool, default=True): Whether to compute the MACS.
- **compute_cutoff** (bool, default=True): Whether to compute the cut-off.
- **vtx, wts** (numpy.ndarray, optional): Precomputed interpolation vertices and weights of the spectrum rotation. They are computed here when left at their defaults.

#### Returns

- **cutoff** (float): Azimuth cut-off wavelength in metres.
- **macs** (complex or float): Mean cross-spectrum.
- **mask** (numpy.ndarray): Mask used in the MACS computation.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) → [`cutoff_and_macs`](stereoid.oceans.forward_models.SAR_spectra.cutoff_and_macs)

## Calls

- [`stereoid.oceans.forward_models.SAR_spectra.fit_cut_off`](stereoid.oceans.forward_models.SAR_spectra.fit_cut_off) — Gaussian model of a normalized correlation function for cut-off fitting.
- [`stereoid.oceans.forward_models.wrappers.interp_weights`](stereoid.oceans.forward_models.wrappers.interp_weights) — Compute barycentric weights for repeated linear interpolation.
- [`stereoid.oceans.forward_models.wrappers.interpolate`](stereoid.oceans.forward_models.wrappers.interpolate) — Interpolate values with precomputed barycentric weights.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def cutoff_and_macs(
    waves: dict, 
    obsgeo,
    compute_macs: Optional[bool] = True,
    compute_cutoff: Optional[bool] = True,
    vtx: Optional[np.ndarray] = np.zeros((3, 3)),
    wts: Optional[np.ndarray] = np.zeros((3, 3))
):
    """Compute the azimuth cut-off and MACS from a long-wave spectrum.

    Parameters
    ----------
    waves : dict
        Long-wave spectrum with keys ``S``, ``k_x`` and ``k_y``.
    obsgeo : ObsGeoAngles
        Observation angles.
    compute_macs : bool, default=True
        Whether to compute the MACS.
    compute_cutoff : bool, default=True
        Whether to compute the cut-off.
    vtx, wts : numpy.ndarray, optional
        Precomputed interpolation vertices and weights of the spectrum
        rotation. They are computed here when left at their defaults.

    Returns
    -------
    cutoff : float
        Azimuth cut-off wavelength in metres.
    macs : complex or float
        Mean cross-spectrum.
    mask : numpy.ndarray
        Mask used in the MACS computation.
    """
    macs = 0
    cutoff = 0
    bragg_macs = 0
    S = copy.deepcopy(waves["S"])
    kx = copy.deepcopy(waves["k_x"])
    ky = copy.deepcopy(waves["k_y"])
    # shape of ky and some spectrum properties
    shp = ky.shape
    dky = ky[1, 0] - ky[0, 0]
    dkx = kx[0, 1] - kx[0, 0]
    y_max = 2 * np.pi / dky
    y = np.linspace(-y_max / 2, y_max / 2, shp[0])

    # effective range direction
    u = np.sin(obsgeo.inc_m) + np.cos(obsgeo.bist_ang) * np.sin(obsgeo.inc_b)
    alpha_rot = np.arctan2(np.sin(obsgeo.bist_ang) * np.sin(obsgeo.inc_b), u)

    # this is for the monostatic case
    S_rot = S * 1.0
    kx_h = kx * 1.0
    ky_h = ky * 1.0

    # rotate grid for the bistatic forms
    if obsgeo.bist_ang != 0:
        kx_h = kx * np.cos(alpha_rot) - ky * np.sin(alpha_rot)
        ky_h = ky * np.cos(alpha_rot) + kx * np.sin(alpha_rot)
        if vtx.shape[0] == 3:
            xy = np.column_stack((kx.flatten(), ky.flatten()))
            uv = np.column_stack((kx_h.flatten(), ky_h.flatten()))
            vtx, wts = griddata_step1(uv, xy)
        S_rot = griddata_step2(S.flatten(), vtx, wts)
        S_rot = S_rot.reshape(S.shape)
        # S_rot[np.absolute(ky_h) > np.max(ky)] = 0
        # S_rot[np.absolute(kx_h) > np.max(kx)] = 0

    if compute_cutoff is True:
        # get one-dimensional cross-correlation
        rho = np.fft.ifft2(S_rot)
        rho = np.fft.ifftshift(np.real(rho))
        rho_y = np.sum(rho, axis=1)
        rho_y = rho_y / np.max(rho_y)

        # compute cut-off
        p0 = [0., 100.]  # initial settings
        try:
            Fcoeff, var_matrix = curve_fit(fit_cut_off, y, rho_y, p0=p0)
        except (ValueError,RuntimeError):
            Fcoeff = [0, 0]
        cutoff = np.real(Fcoeff[1])
        # from matplotlib import pyplot as plt
        # plt.plot(y,rho_y)
        # plt.show()
        
        if cutoff < 1.0:
            max_k = 3*2*np.pi
        else:
            max_k = 3*2*np.pi/cutoff
        mask = np.where(np.abs(ky_h)>max_k,0,1)
       

    if compute_macs is True:
        # MACS region
        # kx_lim1 = 2 * np.pi / 20
        # kx_lim2 = 2 * np.pi / 15
        # ky_lim = 2 * np.pi / 600
        # I_macs = np.logical_and( np.absolute( ky ) < ky_lim,
        # np.logical_and( kx > kx_lim1, kx < kx_lim2 ) )

        # compute MACS
        # macs = np.sum( S[ I_macs ] ) * dkx * dky

        # Gaussian weighting for MACS
        kx_0 = 2 * np.pi / 17.5
        sigma_kx = 0.05
        sigma_ky = 2 * np.pi / 600
        macs_filt = (np.exp(-(ky_h) ** 2 / sigma_ky ** 2) * np.exp(-(kx_h - kx_0) ** 2 / sigma_kx ** 2))
        macs_filt = macs_filt / np.sum(macs_filt)
        
        # from matplotlib import pyplot as plt
        # plt.imshow( np.fft.fftshift( macs_filt ), origin = 'lower' ); plt.show()
        
        # compute MACS
        macs = np.sum(S * macs_filt * dky * dkx)

    return cutoff, macs, mask
```

</details>
