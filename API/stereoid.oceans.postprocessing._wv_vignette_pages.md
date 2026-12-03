[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Forward model

```python
def _wv_vignette_pages(params_fwd, icsm_path, doc, styles, n_per_swath=4, k_lim=0.1)
```

Defined in [`stereoid/oceans/postprocessing.py`, line 1150](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L1150)

Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader).

One page per WV swath (wv1, wv2), each with up to `n_per_swath` imagettes spread evenly over the run. Each imagette is shown as a row: its WW3 efth(f, theta) as a polar plot in the imagette's radar frame (0 = range, 90 deg = azimuth, direction waves travel towards) with the wind direction as an arrow, and the magnitude of the HA, S1 and HB image cross-spectra on (kx = ground range, ky = azimuth), received in M for transmit V and in m for transmit H. All are limited to `|k| <= k_lim` (rad/m), i.e. the corresponding frequency for efth.

#### Returns

- **tuple[list, list]**: ReportLab flowables: a map of the simulated imagettes with the plotted ones highlighted, and the spectra pages.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`_wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.oceans.io.read_tools.reconstruct_compressed_icsm`](stereoid.oceans.io.read_tools.reconstruct_compressed_icsm) — Opens ICSM NetCDF file and reconstructs symmetric SAR spectra.
- [`stereoid.oceans.postprocessing.add_fig_to_pdf`](stereoid.oceans.postprocessing.add_fig_to_pdf) — Convert a Matplotlib figure to a ReportLab Image that fits inside max_width x max_height points, preserving the figure's aspect ratio. With `adjust=False` the figure keeps its own layout.
- [`stereoid.oceans.visualization.wave_spectra_plot.plot_polar_efth`](stereoid.oceans.visualization.wave_spectra_plot.plot_polar_efth) — Creates a polar plot from an xarray dataset with variable 'efth', using 'freq' as radial and 'dir' as azimuthal dimension.

## Called by

- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.

<details><summary>Show source</summary>

```python
def _wv_vignette_pages(params_fwd, icsm_path, doc, styles, n_per_swath=4, k_lim=0.1):
    """Report pages for a sparse Sentinel-1 wave mode run (``wv_mode_ifremer`` reader).

    One page per WV swath (wv1, wv2), each with up to ``n_per_swath`` imagettes spread
    evenly over the run. Each imagette is shown as a row: its WW3 efth(f, theta) as a
    polar plot in the imagette's radar frame (0 = range, 90 deg = azimuth, direction
    waves travel towards) with the wind direction as an arrow, and the magnitude of the
    HA, S1 and HB image cross-spectra on (kx = ground range, ky = azimuth), received in
    M for transmit V and in m for transmit H. All are limited to ``|k| <= k_lim``
    (rad/m), i.e. the corresponding frequency for efth.

    Returns
    -------
    tuple[list, list]
        ReportLab flowables: a map of the simulated imagettes with the plotted ones
        highlighted, and the spectra pages.
    """
    if getattr(params_fwd, 'compress_icsm', True):
        icsm = read_tools.reconstruct_compressed_icsm(icsm_path, vars=["crspec_r", "crspec_i"])
    else:
        icsm = xr.open_dataset(icsm_path)
    stations = xr.open_dataset(getattr(params_fwd, 'spec_file'))

    # Receive polarization M with transmit V, m with transmit H (for S1, M = V and m = H)
    txpol   = str(getattr(params_fwd, 'txpol')).strip().upper()
    pol     = 'M' if txpol == 'V' else 'm'
    sats    = ('HA', 'S1', 'HB')
    xspec   = np.abs(icsm.crspec_r.sel(pol=pol) + 1j * icsm.crspec_i.sel(pol=pol))   # (az, grg, sat, kx, ky)

    kx, ky  = icsm.kx.values, icsm.ky.values

    station = icsm.station.values                                       # (az, grg), -1 if empty
    # Masked cells are NaN everywhere; compression also sets NaN outside the cut-off mask
    valid   = (station >= 0) & np.isfinite(xspec.sel(sat='S1')).any(('kx', 'ky')).values

    # Imagettes to plot: up to n_per_swath per swath, spread evenly over the run
    swaths  = ('wv1', 'wv2')
    picks   = {}
    for j in range(len(swaths)):
        rows = np.flatnonzero(valid[:, j])
        picks[j] = rows[np.unique(np.round(np.linspace(0, rows.size - 1, min(n_per_swath, rows.size))).astype(int))] \
            if rows.size else rows

    # Map of the simulated imagettes, plotted ones highlighted
    fig = plt.figure(figsize=(8, 4.5))
    ax  = fig.add_subplot(1, 1, 1, projection=ccrs.PlateCarree())
    sim = stations.sel(station=station[valid])
    # Zoom to the imagettes, with a margin; global if they span most of the globe
    lon0, lon1 = float(sim.lon.min()) - 15, float(sim.lon.max()) + 15
    lat0, lat1 = float(sim.lat.min()) - 15, float(sim.lat.max()) + 15
    if lon1 - lon0 > 300:
        ax.set_global()
    else:
        ax.set_extent([max(lon0, -180), min(lon1, 180), max(lat0, -90), min(lat1, 90)], crs=ccrs.PlateCarree())
    ax.add_feature(cfeature.LAND, facecolor='lightgrey', zorder=0)
    ax.coastlines(resolution='110m', linewidth=0.4)
    ax.gridlines(draw_labels=True, linewidth=0.3, color='grey', alpha=0.5)
    ax.scatter(sim.lon, sim.lat, s=4, color='tab:blue', transform=ccrs.PlateCarree(),
               label=f'simulated ({int(valid.sum())})', zorder=2)
    for j, (swath, color) in enumerate(zip(swaths, ('tab:red', 'tab:orange'))):
        if picks[j].size == 0:
            continue
        sel = stations.sel(station=station[picks[j], j])
        ax.scatter(sel.lon, sel.lat, s=40, facecolor='none', edgecolor=color, linewidth=1.5,
                   transform=ccrs.PlateCarree(), label=f'plotted {swath.upper()}', zorder=3)
        # WV2 lies on the other side of the track: label wv1 to the right, wv2 to the left
        dx, ha = (6, 'left') if swath == 'wv1' else (-6, 'right')
        for s, lo, la in zip(sel.station.values, sel.lon.values, sel.lat.values):
            ax.annotate(str(int(s)), xy=(float(lo), float(la)), xycoords=ccrs.PlateCarree()._as_mpl_transform(ax),
                        xytext=(dx, 0), textcoords='offset points', fontsize=6, ha=ha, va='center',
                        color=color, zorder=4)
    ax.legend(loc='lower left', fontsize=7)
    ax.set_title(f"Simulated imagettes ({'ascending' if str(getattr(params_fwd, 'ascending')) == 'True' else 'descending'}, "
                 f"transmit {txpol})", fontsize=9)
    map_elements = [Paragraph("Simulated imagettes", styles['Heading2']),
                    add_fig_to_pdf(fig, max_width=doc.width, max_height=doc.height / 2, adjust=False)]

    elements = []
    for j, swath in enumerate(swaths):
        elements.append(PageBreak())
        elements.append(Paragraph(f"WW3 spectra and ICSM: {swath.upper()}, transmit {txpol}", styles['Heading2']))
        pick = picks[j]
        if pick.size == 0:
            elements.append(Paragraph("No valid imagettes.", styles['BodyText']))
            continue

        f_max   = np.sqrt(9.81 * k_lim) / (2 * np.pi)                  # frequency of k_lim
        col_w   = [0.28 * doc.width, 0.72 * doc.width]
        row_gap = 14                                                    # points between rows
        cell_h  = (doc.height - 60) / n_per_swath - row_gap
        rows    = []
        for i in pick:
            st      = stations.sel(station=station[i, j])
            freq    = st.freq.values
            efth    = st.efth.values                                   # m2 s rad-1, going-to, clockwise from N
            hs      = 4 * np.sqrt(np.sum(efth * np.gradient(freq)[:, None]) * np.radians(np.abs(st.dir.values[1] - st.dir.values[0])))
            u10     = np.hypot(float(st.u10), float(st.v10))
            time    = np.datetime_as_string(st.sar_time.values, unit='m').replace('T', ' ')

            # efth and wind in the radar frame (as in make_SAR_spectra): angle from +range
            # (kx) towards +azimuth (ky); waves travel towards, wind blows towards
            heading  = float(st.heading)
            ws_radar = st[['efth']].assign_coords(dir=(90 - st.dir + heading) % 360).sortby('dir')
            wind_to  = np.degrees(np.arctan2(float(st.u10), float(st.v10)))   # clockwise from N
            efth_fig = wsplt.plot_polar_efth(ws_radar, figsize=(5, 4), rad_lims=(0, f_max),
                                             vmin=0, vmax=float(efth.max()),
                                             plotVec=np.radians((90 - wind_to + heading) % 360))
            ax0, cax = efth_fig.axes[0], efth_fig.axes[1]
            ax0.set_xticks(np.radians([0, 90, 180, 270]))
            ax0.set_xticklabels(['grg', 'az', '', ''])
            ax0.set_title(f"WW3 efth, station {int(station[i, j])}, {time}\nHs {hs:.1f} m, U10 {u10:.1f} m/s",
                          fontsize=9, pad=14)
            cax.set_ylabel('efth (m$^2$ Hz$^{-1}$ rad$^{-1}$)')
            efth_fig.subplots_adjust(top=0.8, bottom=0.05, left=0.05, right=0.8)
            pos = cax.get_position()                                   # clear of the 'grg' label
            cax.set_position((pos.x0 + 0.08, pos.y0, pos.width, pos.height))

            # HA, S1, HB |ICSM| on a shared colour scale, one colour bar on the right
            spec     = {sat: np.nan_to_num(xspec.sel(sat=sat).isel(az=i, grg=j).values.T) for sat in sats}
            in_view  = np.ix_((ky >= -k_lim) & (ky <= k_lim), (kx >= -k_lim) & (kx <= k_lim))
            vmax     = max(float(spec[sat][in_view].max()) for sat in sats)
            icsm_fig, axes = plt.subplots(1, len(sats), figsize=(10, 3.4), sharey=True)
            for ax1, sat in zip(axes, sats):
                mesh = ax1.pcolormesh(kx, ky, spec[sat], shading='auto', cmap='viridis', vmin=0, vmax=vmax)
                # S1 receives in its H/V basis (m = H, M = V); the companions in m/M
                rx = ('V' if pol == 'M' else 'H') if sat == 'S1' else pol
                ax1.set_title(f"{sat} |ICSM|, receive {rx}", fontsize=10)
                ax1.set_xlim(-k_lim, k_lim)
                ax1.set_ylim(-k_lim, k_lim)
                ax1.set_aspect('equal')
                ax1.set_xlabel('kx, grg (rad/m)', fontsize=9)
                ax1.set_xticks(np.linspace(-k_lim, k_lim, 5))
                ax1.set_yticks(np.linspace(-k_lim, k_lim, 5))
                ax1.tick_params(labelsize=7)
            axes[0].set_ylabel('ky, az (rad/m)', fontsize=9)
            icsm_fig.subplots_adjust(left=0.07, right=0.9, bottom=0.15, top=0.88, wspace=0.12)
            cb = icsm_fig.colorbar(mesh, cax=icsm_fig.add_axes((0.915, 0.15, 0.012, 0.73)))
            cb.set_label('|ICSM|', fontsize=9)
            cb.ax.tick_params(labelsize=7)

            rows.append([add_fig_to_pdf(efth_fig, max_width=col_w[0], max_height=cell_h, adjust=False),
                         add_fig_to_pdf(icsm_fig, max_width=col_w[1], max_height=cell_h, adjust=False)])

        table = Table(rows, colWidths=col_w, hAlign='CENTER')
        table.setStyle(TableStyle([
            ('VALIGN', (0,0), (-1,-1), 'MIDDLE'),
            ('ALIGN', (0,0), (-1,-1), 'CENTER'),
            ('LEFTPADDING', (0,0), (-1,-1), 0),
            ('RIGHTPADDING', (0,0), (-1,-1), 0),
            ('TOPPADDING', (0,0), (-1,-1), 0),
            ('BOTTOMPADDING', (0,0), (-1,-1), row_gap),
        ]))
        elements.append(table)
    return map_elements, elements
```

</details>
