[API](API) / [stereoid.oceans.forward_models.spectrum_tools](stereoid.oceans.forward_models.spectrum_tools)

*function* · **Workflows:** Forward model

```python
def compute_spec(ws, wn: dict, model: dict, SHP: list, spec_type: str, spec_model: str, ind: tuple, fetch=0.0, k_l=None)
```

Defined in [`stereoid/oceans/forward_models/spectrum_tools.py`, line 279](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/spectrum_tools.py#L279)

Combine the local long- and short-wave contributions into a spectrum.

#### Parameters

- **ws** (xarray.Dataset or None): Long-wave spectrum dataset, or `None` for spectrum models that do not use external wave spectra.
- **wn** (dict): Wavenumber grid and associated coordinates.
- **model** (dict): Scene fields, including local wind and current gradients.
- **SHP** (sequence[int]): Two-dimensional scene shape.
- **spec_type** (str): Spectral model selection, such as `SWAN_noneq` or `LUT`.
- **spec_model** (str): Source of the long-wave spectrum (for example, SWAN or WW3).
- **ind** (tuple[int, int]): Azimuth and range index of the local scene pixel.
- **fetch** (float, optional): Local fetch length in metres.
- **k_l** (float, optional): Wavenumber separating long- and short-wave spectra.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray or None, float]**: Saturation spectrum, elevation spectrum, optional alternate spectrum used to estimate the wave-breaking fraction, and peak wavenumber.

The function converts the selected long-wave input, builds the short-wave component, and merges them according to the chosen spectral model.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec)

## Calls

- [`stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator`](stereoid.oceans.forward_models.spectrum_tools.SpectralInterpolator) — Parameters ---------- ws : xarray.Dataset Dataset containing: - ws.lat - ws.lon - ws.efth(station, ...) k : int Number of nearest neighbors to use.
- [`stereoid.oceans.forward_models.spectrum_tools._cap_merge_wavenumber`](stereoid.oceans.forward_models.spectrum_tools._cap_merge_wavenumber) — Cap the long/short-wave merge wavenumber to the model's resolved range.
- [`stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature`](stereoid.oceans.forward_models.spectrum_tools._elfouhaily_long_wave_curvature) — Parametric Elfouhaily long-wave curvature spectrum.
- [`stereoid.oceans.waves.high_resolution_var.Rascle2014_currents`](stereoid.oceans.waves.high_resolution_var.Rascle2014_currents) — Compute short-wave modulation transfer functions for current gradients.
- [`stereoid.oceans.waves.spectral_conversions.SWAN2Polar`](stereoid.oceans.waves.spectral_conversions.SWAN2Polar) — Parameters ---------- E: SWAN wave spectrum read with the wavespectra package f_s: frequency vector (1D) of SWAN wave spectrum phi_s: direction vector (1D) of SWAN wave spectrum (converted from Nautical to Cartesian convention) k: wave number vector (1D) for interpolation phi: direction vector (1D) for interpolation (radians)
- [`stereoid.oceans.waves.wave_spectra.Kudry_spec_polar`](stereoid.oceans.waves.wave_spectra.Kudry_spec_polar) — Compute the polar Kudryavtsev short-wave saturation spectrum.
- [`stereoid.oceans.waves.wave_spectra.fetch_from_kp`](stereoid.oceans.waves.wave_spectra.fetch_from_kp) — Estimate fetch from the spectral peak wavenumber.
- [`stereoid.oceans.waves.wave_spectra.merge_spectra_polar`](stereoid.oceans.waves.wave_spectra.merge_spectra_polar) — Parameters ---------- B_lw: long-wave curvature B_sw: short-wave curvature k: wave number vector (1D) phi: wave direction (1D) k_l: wave number limit
- [`stereoid.oceans.waves.wave_spectra.spec_peak`](stereoid.oceans.waves.wave_spectra.spec_peak) — Return the peak wavenumber of a fetch-limited wind sea.

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.
- [`stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra`](stereoid.oceans.forward_models.spectrum_tools.make_SAR_spectra) — Compute the requested SAR co-spectra, cross-spectra, MACS, and cutoff.

<details><summary>Show source</summary>

```python
def compute_spec(
    ws, 
    wn: dict, 
    model: dict, 
    SHP: list, 
    spec_type: str, 
    spec_model: str,
    ind: tuple, 
    fetch=0.0,
    k_l=None
):
    """Combine the local long- and short-wave contributions into a spectrum.

    Parameters
    ----------
    ws : xarray.Dataset or None
        Long-wave spectrum dataset, or ``None`` for spectrum models that do
        not use external wave spectra.
    wn : dict
        Wavenumber grid and associated coordinates.
    model : dict
        Scene fields, including local wind and current gradients.
    SHP : sequence[int]
        Two-dimensional scene shape.
    spec_type : str
        Spectral model selection, such as ``SWAN_noneq`` or ``LUT``.
    spec_model : str
        Source of the long-wave spectrum (for example, SWAN or WW3).
    ind : tuple[int, int]
        Azimuth and range index of the local scene pixel.
    fetch : float, optional
        Local fetch length in metres.
    k_l : float, optional
        Wavenumber separating long- and short-wave spectra.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray or None, float]
        Saturation spectrum, elevation spectrum, optional alternate spectrum
        used to estimate the wave-breaking fraction, and peak wavenumber.

    The function converts the selected long-wave input, builds the short-wave
    component, and merges them according to the chosen spectral model.
    """
    
    # Local wind
    i, j        = ind
    nwnd_local  = model["wnd_norm"][i, j]
    rwnd_dir    = model["wnd_dir"][i, j]
    B_q         = None  # alternate merged spectrum, used only for the wave-breaking fraction q for WW3
    S_lw        = 0.0
    B_lw        = 0.0

    if spec_type in ("SWAN_noneq", "Elf_noneq", "WW3"):
        if ws is None:
            S_lw = 0  # this is going to screw us
            print("SWAN wave spectrum not found!")

        elif spec_model == "WW3":
            ws = ws.assign_coords({"dir": (270 - ws.dir) % 360})
            ws = ws.sortby("dir")
            ws_dir = ws.dir
            if 'ws_station' in model:
                # Sparse scene: the cell's own station, rotated into the cell's radar frame
                # (no wrap to [0, 360): the conversions use the first direction step)
                E = ws.efth.sel(station=model['ws_station'][i, j]).values
                ws_dir = ws_dir + np.degrees(model['rot_angle'][i, j])
            elif 'lat' in ws.dims:
                E = ws.efth.sel(lat=model['lat'][i,j], lon=model['lon'][i,j], method='nearest').values
            elif 'lat' in ws.coords:
                interp = SpectralInterpolator(ws, k=3)
                E = interp(model['lat'][i, j].item(),model['lon'][i, j].item())
            else:
                raise ValueError("Dataset must contain 'lat' and 'lon' coordinates to select by location.")

            # wsplt.plot_polar_efth(ws,lat=model['lat'][i, j],lon=model['lon'][i, j],figsize=(8,6), rad_lims=(0,0.9), plotVec=rwnd_dir)

            if np.any(np.isnan(E)):
                S_lw = np.nan * np.ones((len(wn["phi"]),len(wn["k"])))

            else:
                S_lw = spectral_conv.SWAN2Polar(E, ws.freq.values, ws_dir.values, wn["k"], wn["phi"])
        else:
            ws_dir = (90 - (ws.dir - 180)) % 360
            E = ws.efth[0, j + i * SHP[1], :, :]
            E = np.array(E.values)
            S_lw = spectral_conv.SWAN2Polar(E, ws.freq.values, ws_dir.values, wn["k"], wn["phi"])
        
        B_lw = wn["k"] ** 4 * S_lw

    # short-wave spectrum
    if spec_type in ("SWAN_noneq", "WW3"):
        # here we create a local short-wave spectrum
        # it requies local wind speed and direction the non-equilibrium part for the energy balance comes from long waves
        
        # Wind-sea partition by wave age: a component is local (wind sea) if its
        # phase speed is below 1.3 * the local wind speed, regardless of direction,
        # so seas generated under a recently shifted wind are kept. Only fast,
        # non-local swell is excluded.
        # Based on Hansson & Phillips 2001 with directional requirement relaxed.
        k_temp, _   = np.meshgrid(wn["k"], wn["phi"])
        c_phase     = np.sqrt(9.81 / k_temp)
        wind_sea    = c_phase < 1.3 * nwnd_local
        S_ws        = np.where(wind_sea & np.isfinite(S_lw), S_lw, 0.0)
        
        if np.any(S_ws > 0):
            # This finds the peak in the directional spectrum
            k_p_0 = k_temp.ravel()[np.argmax(S_ws)]
            
            # This finds the peak in the integrated spectrum
            # Sk_ws = trapezoid(S_ws, wn['phi'], axis=0)
            # I_kp = np.argmax(Sk_ws)
            # k_p_0 = wn['k'][I_kp]
            
        else:
            # no wind sea found (e.g. very low wind): fall back to the full spectrum
            k_p_0 = k_temp.ravel()[np.nanargmax(S_lw)] 
            if not np.any(np.isfinite(S_lw)):
                print('Warning: no k_p could not be found. Using Elfouhaily spectrum.')
                Omega_c     = 0.84
                k_0         = 9.81 / model['wnd_norm'][i,j] ** 2
                k_p_elf     = k_0 * Omega_c ** 2
                k_p_0       = k_p_elf
        
        # Do not allow peak wavelength < 10 m
        k_p     = np.min((k_p_0, 2*np.pi/10 )) 
        
        Bm, B_neq, B_w, B_pc = swave_spectra.Kudry_spec_polar(
            wn["k"], 
            wn["phi"], 
            nwnd_local, 
            0, # Make sure fetch is not used
            rwnd_dir, 
            S=S_lw, # type:ignore
            k_cut=k_l,
            k_p=k_p
        )

        Sm = np.where(wn["k"] > 0, Bm * wn["k"] ** -4, 0)
        Tux, Tvx, Tuy, Tvy = hr_var.Rascle2014_currents(
            Sm, 
            wn["k"], 
            wn["phi"], 
            nwnd_local, 
            k_p, 
            m_star=0.9
        )
        Tw = 0
        mod_transfer = {"ux": Tux, "vx": Tvx, "uy": Tuy, "vy": Tvy, "wnd": Tw}

        # the effects of currents on the short waves are captured using
        # transfer functions
        # the transfer functions do not consider relaxation,
        # so only apply this to short waves
        Nm = np.where(wn["k"] > 0, wn["omega"] / wn["k"] * Sm, 0)
        dN = (
              mod_transfer["ux"] * model["dudx"][i, j]
            + mod_transfer["vx"] * model["dvdx"][i, j]
            + mod_transfer["uy"] * model["dudy"][i, j]
            + mod_transfer["vy"] * model["dvdy"][i, j]
        )
        # wave action after current
        N = Nm + dN
        # curvature after current
        B_sw = np.where(wn["k"] > 0, N / wn["omega"] * wn["k"] * wn["k"] ** 4, 0)
        B_sw[B_sw < 0] = 0

        # Merge long and short wave spectra
        # k_l is the locus of the spectral merge
        if k_l is None: 
            k_l = 10*k_p
        
        B = swave_spectra.merge_spectra_polar(B_lw, B_sw, wn["k"], wn["phi"], k_l)

        # for WW3 q only: swap the WW3 long-wave spectrum for a parametric
        # Elfouhaily one, since q is far more sensitive to noise/artifacts
        # in the long-wave spectrum than the rest of the pipeline
        if spec_model == "WW3":
            fetch       = swave_spectra.fetch_from_kp(k_p,nwnd_local)
            B_lw_elf    = _elfouhaily_long_wave_curvature(wn["k"], wn["phi"], nwnd_local, rwnd_dir, fetch)
            B_q         = swave_spectra.merge_spectra_polar(B_lw_elf, B_sw, wn["k"], wn["phi"], k_l)

    elif spec_type == 'Elf_noneq':
        # FIXME we don't need these two variables if we are not going to use dB
        # wnd_anomaly = model["wnd_anomaly"][i, j]
        # wnd_transfer = mod_transfer["wnd"]

        # this creates a mean Kudry spectrum using local wind speed
        # and direction
        # the non-equilibrium part of the spectrum comes from a mean
        # Elfouhaily spectrum

        # Compute k_p based on non-directional (1D) spectrum
        # Prevents peak from swell being identified as max
        Sk_lw = trapezoid(S_lw, wn['phi'], axis=0)
        I_kp = np.argmax(Sk_lw)
        k_p_0 = wn['k'][I_kp]

        # Compute kp based on Elfouhaily fully developed spectrum.
        # Inverse wave age (fully developed)
        Omega_c = 0.84
        k_0 = 9.81 / model['wnd_norm'][i,j] ** 2
        # Wave phase speed (assumes deep water)
        k_p_elf = k_0 * Omega_c ** 2

        # If kp_elf > k_p_0, swell is likely present
        # If kp_elf < k_p_0, sea state is not fully developed
        k_p = np.max([k_p_0,k_p_elf])
        # do not allow peak wavelength to drop below 10 m
        k_p = np.min((k_p, 2*np.pi/10 ))
        
        Bm, B_neq, B_w, B_pc = swave_spectra.Kudry_spec_polar(
            wn["k"], 
            wn["phi"], 
            nwnd_local, 
            fetch, 
            rwnd_dir, 
            k_cut=k_l
        )

        Sm = np.where(wn["k"] > 0, Bm * wn["k"] ** -4, 0)
        Tux, Tvx, Tuy, Tvy = hr_var.Rascle2014_currents(
            Sm, 
            wn["k"], 
            wn["phi"], 
            nwnd_local, 
            k_p, 
            m_star=0.9
        )
        Tw = 0
        mod_transfer = {"ux": Tux, "vx": Tvx, "uy": Tuy, "vy": Tvy, "wnd": Tw}

        # the effects of currents and wind anomalies on the short waves
        # are captured using transfer functions
        # the transfer functions do not consider relaxation,
        # so only apply this to short waves
        Nm = np.where(wn["k"] > 0, wn["omega"] / wn["k"] * Sm, 0)
        dN = (
                mod_transfer["ux"] * model["dudx"][i, j]
                + mod_transfer["vx"] * model["dvdx"][i, j]
                + mod_transfer["uy"] * model["dudy"][i, j]
                + mod_transfer["vy"] * model["dvdy"][i, j]
        )
        # alternations from the wind
        # this is a strange, because it has no direction,
        # but it appears to work (Kudry2005)
        # FIXME currently we have dB off
        # dB = wnd_transfer * wnd_anomaly / nwnd_mean * Bm
        N = Nm + dN  # wave action after current
        # curvature after current + wind
        # FIXME Wind transfer function off. To be consistent use 20km * 20km
        # average wind speed and direction in line 225 and turn wind transfer
        # function on.
        B_sw = np.where(wn["k"] > 0, N / wn["omega"] * wn["k"] * wn["k"] ** 4, 0)  # + dB
        B_sw[B_sw < 0] = 0

        if k_l is None:
            k_l = 10 * k_p
            k_l = _cap_merge_wavenumber(k_l, ws)

        B = swave_spectra.merge_spectra_polar(B_lw, B_sw, wn["k"], wn["phi"], k_l)


    else:
        # this creates a Kudry spectrum using LUT wind speed, direction
        # and fetch
        # the non-equilibrium part of the spectrum comes from an Elfouhaily
        # spectrum

        Bm, B_neq, B_w, B_pc = swave_spectra.Kudry_spec_polar(
            wn["k"], 
            wn["phi"], 
            nwnd_local, 
            fetch, 
            rwnd_dir, 
            k_cut=k_l
        )

        B = Bm * 1.0
        k_p = swave_spectra.spec_peak(nwnd_local, fetch)

    S = np.where(B > 0, wn["k"] ** -4 * B, 0)

    # S_q is only set (non-None) for the WW3 branch; callers should fall back
    # to S when S_q is None (i.e. q is computed the regular way)
    S_q = np.where(B_q > 0, wn["k"] ** -4 * B_q, 0) if B_q is not None else None

    # wsplt.plot_polar_spec(B_lw, wn['k'], wn['phi'], rad_lims=(0,2), vmin=0, vmax=0.0035, k_l=k_p, style=None, title='long-wave curvature spectrum (wavenumber, trig)')
    # wsplt.plot_polar_spec(B_sw, wn['k'], wn['phi'], rad_lims=(0,1250), vmin=0, vmax=0.01, style=None, title='short-wave curvature spectrum (wavenumber, trig)')
    # wsplt.plot_polar_spec(B, wn['k'], wn['phi'], rad_lims=(0,1250), vmin=0, vmax=0.01, style=None, title='merged curvature spectrum (wavenumber, trig)')
    # wsplt.plot_polar_spec(np.log10(S), wn['k'], wn['phi'], title='merged wave spectrum (wavenumber, trig)')
    # wsplt.plot_wavenumber_spectra(S, wn['k'], wn['phi'],k_p=k_p)
    # wsplt.plot_wave_breaking(S,  wn['k'], wn['phi'], nwnd_local)
    # wsplt.plot_merged_spec(B,B_lw,B_sw,k_p,wn['k'], wn['phi'])

    return B, S, S_q, k_p
```

</details>
