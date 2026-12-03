[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Forward model

```python
def write_report_fwd(params_fwd)
```

Defined in [`stereoid/oceans/postprocessing.py`, line 1306](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L1306)

Create a PDF summary report for a completed forward-model run.

#### Parameters

- **params_fwd** (drama.io.cfg.ConfigFile): Forward-model configuration containing run metadata and output paths.

#### Returns

- **None**: The PDF report is written to the configured run directory.

The function reads available input and L1 product files and assembles them with configuration details into a processing report. NRCS and Doppler are read from the noisy `L1b` products. The Bragg and wave-breaking NRCS components are plotted when the intermediate file exists.

In wave mode (`mode = WM`) the scene, intermediate and L1b fields are not plotted; the report holds the SAR spectra and the configuration tables. For the `wv_mode_ifremer` reader the spectra pages show the WW3 spectrum and the S1 ICSM of up to 4 imagettes per WV swath.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.oceans.postprocessing._mission_config_table`](stereoid.oceans.postprocessing._mission_config_table) — Build a report table from the mission settings selected by `params_fwd`.
- [`stereoid.oceans.postprocessing._wv_vignette_pages`](stereoid.oceans.postprocessing._wv_vignette_pages) — Report pages for a sparse Sentinel-1 wave mode run (`wv_mode_ifremer` reader).
- [`stereoid.oceans.postprocessing.add_fig_to_pdf`](stereoid.oceans.postprocessing.add_fig_to_pdf) — Convert a Matplotlib figure to a ReportLab Image that fits inside max_width x max_height points, preserving the figure's aspect ratio. With `adjust=False` the figure keeps its own layout.
- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.
- [`stereoid.oceans.visualization.geo_plot.geoplot`](stereoid.oceans.visualization.geo_plot.geoplot) — Plot one variable of a swath dataset on a map.
- [`stereoid.oceans.visualization.geo_plot.geoquiver`](stereoid.oceans.visualization.geo_plot.geoquiver) — :param d: :param geo: :param figsize: ... :param vmin: minimum value shown :param vmax: idem :param cmap: colormap, if None it chooses soemthing :param pproj: map projection used :return:
- [`stereoid.oceans.visualization.geo_plot.rot_vect`](stereoid.oceans.visualization.geo_plot.rot_vect) — Rotate 2-D vector components by the track heading for map display.

## Called by

- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def write_report_fwd(params_fwd):
    """Create a PDF summary report for a completed forward-model run.

    Parameters
    ----------
    params_fwd : drama.io.cfg.ConfigFile
        Forward-model configuration containing run metadata and output paths.

    Returns
    -------
    None
        The PDF report is written to the configured run directory.

    The function reads available input and L1 product files and assembles them
    with configuration details into a processing report. NRCS and Doppler are
    read from the noisy ``L1b`` products. The Bragg and wave-breaking NRCS
    components are plotted when the intermediate file exists.

    In wave mode (``mode = WM``) the scene, intermediate and L1b fields are not
    plotted; the report holds the SAR spectra and the configuration tables. For the
    ``wv_mode_ifremer`` reader the spectra pages show the WW3 spectrum and the S1
    ICSM of up to 4 imagettes per WV swath.
    """
    
    # Note: this is unneccessary if you are also running the inversion, as it will have all the same information
    
    print('Generating processing report...')
    
    tnowshort       = datetime.now().strftime("%Y%m%dT%H%M")
    tnowlong        = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    # commit_hash     = subprocess.check_output(["git", "rev-parse", "--short", "HEAD"]).strip().decode()

        
    # Attributes
    dau             = getattr(params_fwd,'dau')
    run_name        = getattr(params_fwd,'run_name')
    scenario        = getattr(params_fwd,'scenario')
    spec_run        = getattr(params_fwd,'spec_run')
    ascending       = getattr(params_fwd,'ascending',True)
    
    # Paths
    run_dir         = getattr(params_fwd,'run_dir')
    output_pdf      = os.path.join(run_dir,f'swb_report_fwd_{tnowshort}.pdf')
    pattern         = f'{scenario}_{spec_run}_{run_name}_{int(dau/1000):03d}'
    
    # Intermediate
    int_file        = f'intermediate_vars_nonoise_{pattern}.nc'
    int_path        = os.path.join(run_dir,'intermediate',int_file)
    
    # Level 1
    nrcs_file       = f'COV_{pattern}.nc'
    dop_file        = f'GDC_{pattern}.nc'
    imacs_file      = f'MACS_{pattern}.nc'
    cutoff_file     = f'cut_off_{pattern}.nc'
    icsm_file       = f'ICSM_{pattern}.nc'

    # === Set up PDF document ===
    doc         = SimpleDocTemplate(output_pdf, pagesize=A4, leftMargin=1*cm,rightMargin=1*cm,topMargin=1.5*cm,bottomMargin=1*cm)
    styles      = getSampleStyleSheet()
    elements    = []

    # === Header ===
    elements.append(Spacer(1, 10))
    elements.append(Paragraph("Harmony SWB Report", styles["Title"]))
    elements.append(Paragraph(f'Run name: {run_name}', styles["BodyText"]))
    elements.append(Paragraph(f'Created on {tnowlong}', styles["BodyText"]))
    # elements.append(Paragraph(f'SWB version: {commit_hash}', styles["BodyText"]))
    elements.append(Spacer(1, 10))


    # In wave mode (WM) only the SAR spectra and the configuration are reported:
    # no wind, current, intermediate or L1b fields.
    wave_mode       = getattr(params_fwd,'mode') == 'WM'

    # Sparse wave mode scene: map of the simulated imagettes on the first page; the
    # WW3 spectrum and ICSM of up to 4 imagettes per WV swath follow below
    wv_pages        = []
    if wave_mode and getattr(params_fwd,'model_reader') == 'wv_mode_ifremer' and 'ICSM' in getattr(params_fwd,'l1_variables'):
        wv_map, wv_pages = _wv_vignette_pages(params_fwd, os.path.join(run_dir,'L1c',icsm_file), doc, styles)
        elements.extend(wv_map)

    if not wave_mode:
        # === Read data ===
    
        # Input scene
        if os.path.isfile(os.path.join(run_dir,'input_scene','input_scene.nc')):
            modelData           = xr.open_dataset(os.path.join(run_dir,'input_scene','input_scene.nc'))
            modelData['dir0']   = np.arctan2(modelData['wnd_v'], modelData['wnd_u'])
            modelData['norm0']  = np.sqrt(modelData['wnd_v']**2 + modelData['wnd_u']**2)
            rot_angle           = -modelData['phi_r']
        
        else:
            model, _  = scene_tools.read_scene(params_fwd)
            modelData = xr.Dataset(
                data_vars=dict(
                    wnd_u       = (["az", "grg"], model['wnd_u']),
                    wnd_v       = (["az", "grg"], model['wnd_v']),
                    wnd_norm    = (["az", "grg"], model['wnd_norm']),
                    wnd_dir     = (["az", "grg"], model['wnd_dir']),
                    tsc_u       = (["az", "grg"], model['tsc_u']),
                    tsc_v       = (["az", "grg"], model['tsc_v']),
                    tsc_dir     = (['az','grg'], np.arctan2(model['tsc_v'], model['tsc_u'])),
                ),
                coords=dict(
                    longitude   = (["az", "grg"], model['longitude']),
                    latitude    = (["az", "grg"], model['latitude'])
                ),
                attrs=dict(
                    dx          = model['dx'],
                    dy          = model['dy'],
                )
            )
            if 'wave_breaking' in model.keys():
                modelData = modelData.assign(dict(q = (["az", "grg"], model['wave_breaking'])))
            if 'depth' in model.keys():
                modelData = modelData.assign(dict(depth = (["az", "grg"], model['depth'])))
            
            if getattr(params_fwd,'model_reader') != 'swath':
                model['rot_angle'] = np.radians(model['rot_angle'])
            
            rot_angle = model['rot_angle']

        # === Input scene ===
        # Title
        elements.append(Paragraph("<b>U10s and TSC</b>", styles["Heading2"]))
        elements.append(Spacer(1, 5))

        # Spatial extent of plots
        lat_range   = [modelData.latitude.values.min(),  modelData.latitude.values.max()]
        lon_range   = [modelData.longitude.values.min(), modelData.longitude.values.max()]
    
        grg_range   = [modelData.grg.values.min(),  modelData.grg.values.max()]
        az_range    = [modelData.az.values.min(), modelData.az.values.max()]
    
        ratio       = (az_range[1] - az_range[0])/(grg_range[1] - grg_range[0])
        figsize     = (4, 4*ratio)
        width       = np.round(doc.width*0.45).astype(int)

        # --- U10s ---
        u10s                = np.stack([modelData.wnd_u, modelData.wnd_v], axis=-1)
        u10s                = gplt.rot_vect(u10s, northing_rad=-np.radians(90)+np.mean(rot_angle))
        modelData["u10s"]   = (['az', 'grg'], np.linalg.norm(u10s, axis=-1))

        wnd_model_fig = gplt.geoquiver(modelData, u10s, decim=11, basedata=modelData, bvarname='u10s', sat='S1', figsize=figsize, 
            vmin=0, vmax=0.01, cmap="gray_r", bmin=0, bmax=15, bcmap='cividis', alpha=0.5, scale=300, widths=1, ascending=ascending,
            txt='U10s input scene (m/s)', db=False,lon_range=lon_range, lat_range=lat_range, cblabelcolor='black', base_is_same=True)

        wnd_model_i = add_fig_to_pdf(wnd_model_fig, max_width=width)

        
        # --- TSC ---
        tsc = np.stack([modelData['tsc_u'], modelData['tsc_v']], axis=-1)
        tsc = gplt.rot_vect(tsc, northing_rad=-np.radians(90)+np.mean(rot_angle))
        modelData["tsc_norm"] = (['az', 'grg'], np.linalg.norm(tsc, axis=-1))

        tsc_model_fig = gplt.geoquiver(modelData, tsc, decim=11, basedata=modelData, bvarname='tsc_norm', sat='S1', figsize=figsize, 
            vmin=0, vmax=0.01, cmap="gray", bmin=0, bmax=1.2, bcmap='plasma', alpha=0.5, scale=10, widths=1, ascending=ascending,
            txt='Input scene TSC (m/s)', db=False,lon_range=lon_range, lat_range=lat_range, cblabelcolor='black', base_is_same=True)

        tsc_model_i = add_fig_to_pdf(tsc_model_fig, max_width=width)

        # Create a single row table for tsc images
        data = [[wnd_model_i, tsc_model_i]]
    
        table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
        table.setStyle(TableStyle([
            ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
            ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
            ('LEFTPADDING', (0,0), (-1,-1), 0),
            ('RIGHTPADDING', (0,0), (-1,-1), 0),
            ('TOPPADDING', (0,0), (-1,-1), 0),
            ('BOTTOMPADDING', (0,0), (-1,-1), 0),
        ]))
        elements.append(Spacer(1, 5))
        elements.append(table)
    
        # Table
        wind_mean_sim = np.nanmean(modelData["u10s"].values)
        tsc_mean_sim = np.nanmean(modelData["tsc_norm"].values)
        print(f'Mean U10s sim: {wind_mean_sim:.3f} m/s')
        print(f'Mean TSC sim:   {tsc_mean_sim:.3f} m/s')
               
        data_table = [
            ["Parameter", "Value"],
            ["Mean U10s sim", f"{wind_mean_sim:.3f}"],
            ["Mean TSC sim", f"{tsc_mean_sim:.3f}"],
        ]
    
        table = Table(data_table)
        table.setStyle(TableStyle([
            ("BACKGROUND", (0, 0), (-1, 0), colors.lightgrey),
            ("GRID", (0, 0), (-1, -1), 0.5, colors.grey),
            ("ALIGN", (0, 0), (-1, -1), "CENTER"),
        ]))
        elements.append(table)
    
    
    
        # === Fwd Model ===
        elements.append(PageBreak())
        elements.append(Paragraph("Forward model", styles['Heading1']))
    
        int_data = xr.open_dataset(int_path)
        int_data['fetch'] = int_data['fetch']/1e3 
    
        # k_p
        kp      = gplt.geoplot(int_data, "k_p", cmap='viridis', vmin=0, vmax=0.3, ascending=ascending, figsize=figsize, db=False, txt=["kp (rad/m)"],cblabelcolor='black')
    
        # Fetch
        fetch   = gplt.geoplot(int_data, "fetch", cmap='plasma', vmin=0, vmax=1e3, ascending=ascending, figsize=figsize, db=False, txt=["Fetch (km)"],cblabelcolor='black')
    
        # Wave-breaking
        q       = gplt.geoplot(int_data, "q", cmap='magma', vmin=0, vmax=0.1, ascending=ascending, figsize=figsize, db=False, txt=["q"],cblabelcolor='black')
    
        # Significant wave height
        hs      = gplt.geoplot(int_data, "Hs", cmap='viridis', vmin=0, vmax=4, ascending=ascending, figsize=figsize, db=False, txt=["Hs (m)"], cblabelcolor='black')
    
        width   = np.round(doc.width*0.32).astype(int)
        kp_i    = add_fig_to_pdf(kp, max_width=width)
        fetch_i = add_fig_to_pdf(fetch, max_width=width)
        q_i     = add_fig_to_pdf(q, max_width=width)
        hs_i    = add_fig_to_pdf(hs, max_width=width)
    
        # Create a table for images
        data = [[fetch_i, kp_i],[q_i, hs_i]]
        table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
        table.setStyle(TableStyle([
            ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
            ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
            ('LEFTPADDING', (0,0), (-1,-1), 0),
            ('RIGHTPADDING', (0,0), (-1,-1), 0),
            ('TOPPADDING', (0,0), (-1,-1), 0),
            ('BOTTOMPADDING', (0,0), (-1,-1), 0),
        ]))
        elements.append(table)

        # === L1 Data ===
        elements.append(PageBreak())
        elements.append(Paragraph("L1 data", styles['Heading1']))
    
        if 'COV' in getattr(params_fwd,'l1_variables'):
            elements.append(Paragraph("NRCS", styles['Heading2']))
    
            nrcs_path   = os.path.join(run_dir,'L1b',nrcs_file)
            # nrcs_path   = os.path.join(run_dir,'intermediate',nrcs_file)
            nrcsData    = xr.open_dataset(nrcs_path)
    
            # Backscatter
            nrcsHAm     = gplt.geoplot(nrcsData, "nrcs", cmap='gray', sat='HA', pol='m', ascending=ascending, vmin=-35, vmax=-25, figsize=figsize, db=True, txt=["NRCS (dB)", "HA (m)"],cblabelcolor='black')
            nrcsS1m     = gplt.geoplot(nrcsData, "nrcs", cmap='gray', sat='S1', pol='m', ascending=ascending, vmin=-35, vmax=-25, figsize=figsize, db=True, txt=["NRCS (dB)", "S1 (H)"],cblabelcolor='black')
            nrcsHBm     = gplt.geoplot(nrcsData, "nrcs", cmap='gray', sat='HB', pol='m', ascending=ascending, vmin=-35, vmax=-25, figsize=figsize, db=True, txt=["NRCS (dB)", "HB (m)"],cblabelcolor='black')
            nrcsHAM     = gplt.geoplot(nrcsData, "nrcs", cmap='gray', sat='HA', pol='M', ascending=ascending, vmin=-20, vmax=-10, figsize=figsize, db=True, txt=["NRCS (dB)", "HA (M)"],cblabelcolor='black')
            nrcsS1M     = gplt.geoplot(nrcsData, "nrcs", cmap='gray', sat='S1', pol='M', ascending=ascending, vmin=-20, vmax=-10, figsize=figsize, db=True, txt=["NRCS (dB)", "S1 (V)"],cblabelcolor='black')
            nrcsHBM     = gplt.geoplot(nrcsData, "nrcs", cmap='gray', sat='HB', pol='M', ascending=ascending, vmin=-20, vmax=-10, figsize=figsize, db=True, txt=["NRCS (dB)", "HB (M)"],cblabelcolor='black')

            width = np.round(doc.width*0.32).astype(int)
            nrcsHAm_i = add_fig_to_pdf(nrcsHAm, max_width=width)
            nrcsS1m_i = add_fig_to_pdf(nrcsS1m, max_width=width)
            nrcsHBm_i = add_fig_to_pdf(nrcsHBm, max_width=width)
            nrcsHAM_i = add_fig_to_pdf(nrcsHAM, max_width=width)
            nrcsS1M_i = add_fig_to_pdf(nrcsS1M, max_width=width)
            nrcsHBM_i = add_fig_to_pdf(nrcsHBM, max_width=width)

            # Create a two row table for nrcs images
            data = [[nrcsHAm_i, nrcsS1m_i, nrcsHBm_i],[nrcsHAM_i, nrcsS1M_i, nrcsHBM_i]]
            table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
            table.setStyle(TableStyle([
                ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
                ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
                ('LEFTPADDING', (0,0), (-1,-1), 0),
                ('RIGHTPADDING', (0,0), (-1,-1), 0),
                ('TOPPADDING', (0,0), (-1,-1), 0),
                ('BOTTOMPADDING', (0,0), (-1,-1), 0),
            ]))
            elements.append(table)

        # Intermediate
        int_file        = f'intermediate_vars_nonoise_{pattern}.nc'
        int_path        = os.path.join(run_dir,'intermediate',int_file)
    
        if os.path.isfile(int_path):
            elements.append(PageBreak())
            elements.append(Paragraph("NRCS components", styles["Heading2"]))
        
            int_data    = xr.open_dataset(int_path)
    
            # Bragg scattering
            braggS1     = gplt.geoplot(int_data, "nrcs_bragg_me", cmap='gray', sat='S1', ascending=ascending, vmin=-25, vmax=-10, figsize=figsize, db=True, txt=["NRCS Bragg (dB)", "S1 (VV)"],cblabelcolor='black')
            braggHA     = gplt.geoplot(int_data, "nrcs_bragg", cmap='gray', sat='HA', pol='M', ascending=ascending, vmin=-25, vmax=-10, figsize=figsize, db=True, txt=["NRCS Bragg (dB)", "HA (VM)"],cblabelcolor='black')
            braggHB     = gplt.geoplot(int_data, "nrcs_bragg", cmap='gray', sat='HB', pol='M', ascending=ascending, vmin=-25, vmax=-10, figsize=figsize, db=True, txt=["NRCS Bragg (dB)", "HB (VM)"],cblabelcolor='black')
        
            # Specular scattering (wave-breaking)
            wbS1        = gplt.geoplot(int_data, "nrcs_wb", cmap='gray', sat='HA', pol='M', ascending=ascending, vmin=-25, vmax=-15, figsize=figsize, db=True, txt=["NRCS spec (dB)", "S1 (VV)"],cblabelcolor='black')
            wbHA        = gplt.geoplot(int_data, "nrcs_wb", cmap='gray', sat='HA', pol='M', ascending=ascending, vmin=-25, vmax=-15, figsize=figsize, db=True, txt=["NRCS spec (dB)", "HA (VM)"],cblabelcolor='black')
            wbHB        = gplt.geoplot(int_data, "nrcs_wb", cmap='gray', sat='HB', pol='M', ascending=ascending, vmin=-25, vmax=-15, figsize=figsize, db=True, txt=["NRCS spec (dB)", "HB (VM)"],cblabelcolor='black')

            width       = np.round(doc.width*0.32).astype(int)
            braggHA_i   = add_fig_to_pdf(braggHA, max_width=width)
            braggS1_i   = add_fig_to_pdf(braggS1, max_width=width)
            braggHB_i   = add_fig_to_pdf(braggHB, max_width=width)
            wbHA_i      = add_fig_to_pdf(wbHA, max_width=width)
            wbS1_i      = add_fig_to_pdf(wbS1, max_width=width)
            wbHB_i      = add_fig_to_pdf(wbHB, max_width=width)
        
            # Create a two row table for nrcs images
            data = [[braggHA_i, braggS1_i, braggHB_i],[wbHA_i, wbS1_i, wbHB_i]]
            table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
            table.setStyle(TableStyle([
                ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
                ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
                ('LEFTPADDING', (0,0), (-1,-1), 0),
                ('RIGHTPADDING', (0,0), (-1,-1), 0),
                ('TOPPADDING', (0,0), (-1,-1), 0),
                ('BOTTOMPADDING', (0,0), (-1,-1), 0),
            ]))
            elements.append(table)

        # Doppler
        if 'GDC' in getattr(params_fwd,'l1_variables'):
            elements.append(PageBreak())
            elements.append(Paragraph("Doppler", styles['Heading2']))
    
            dop_path    = os.path.join(run_dir,'L1b',dop_file)
            dopData     = xr.open_dataset(dop_path)
            dopHAm      = gplt.geoplot(dopData, "dop", cmap='RdBu', sat='HA', pol='m', ascending=ascending, vmin=-40, vmax=40, figsize=figsize, db=False, txt=["Doppler (Hz)", "HA (m)"], cblabelcolor='black')
            dopS1m      = gplt.geoplot(dopData, "dop", cmap='RdBu', sat='S1', pol='m', ascending=ascending, vmin=-40, vmax=40, figsize=figsize, db=False, txt=["Doppler (Hz)", "S1 (H)"], cblabelcolor='black')
            dopHBm      = gplt.geoplot(dopData, "dop", cmap='RdBu', sat='HB', pol='m', ascending=ascending, vmin=-40, vmax=40, figsize=figsize, db=False, txt=["Doppler (Hz)", "HB (m)"], cblabelcolor='black')
            dopHAM      = gplt.geoplot(dopData, "dop", cmap='RdBu', sat='HA', pol='M', ascending=ascending, vmin=-40, vmax=40, figsize=figsize, db=False, txt=["Doppler (Hz)", "HA (M)"], cblabelcolor='black')
            dopS1M      = gplt.geoplot(dopData, "dop", cmap='RdBu', sat='S1', pol='M', ascending=ascending, vmin=-40, vmax=40, figsize=figsize, db=False, txt=["Doppler (Hz)", "S1 (V)"], cblabelcolor='black')
            dopHBM      = gplt.geoplot(dopData, "dop", cmap='RdBu', sat='HB', pol='M', ascending=ascending, vmin=-40, vmax=40, figsize=figsize, db=False, txt=["Doppler (Hz)", "HB (M)"], cblabelcolor='black')

            width = np.round(doc.width*0.32).astype(int)
            dopHAm_i = add_fig_to_pdf(dopHAm, max_width=width)
            dopS1m_i = add_fig_to_pdf(dopS1m, max_width=width)
            dopHBm_i = add_fig_to_pdf(dopHBm, max_width=width)
            dopHAM_i = add_fig_to_pdf(dopHAM, max_width=width)
            dopS1M_i = add_fig_to_pdf(dopS1M, max_width=width)
            dopHBM_i = add_fig_to_pdf(dopHBM, max_width=width)

            # Create a two row table for dop images
            data = [[dopHAm_i, dopS1m_i, dopHBm_i],[dopHAM_i, dopS1M_i, dopHBM_i]]
            table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
            table.setStyle(TableStyle([
                ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
                ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
                ('LEFTPADDING', (0,0), (-1,-1), 0),
                ('RIGHTPADDING', (0,0), (-1,-1), 0),
                ('TOPPADDING', (0,0), (-1,-1), 0),
                ('BOTTOMPADDING', (0,0), (-1,-1), 0),
            ]))
            elements.append(table)

        # IMACS
        if 'MACS' in getattr(params_fwd,'l1_variables') and getattr(params_fwd,'mode') == 'IWS':
            elements.append(PageBreak())
            elements.append(Paragraph("IMACS", styles['Heading2']))
    
            imacs_path = os.path.join(run_dir,'L1c',imacs_file)
            imacsData = xr.open_dataset(imacs_path)
            if 'macs' in imacsData.data_vars:
                imacsData = imacsData.assign({'imacs': (('az','grg','sat','pol'), imacsData.imacs.values['i'])})
            imacsHAM = gplt.geoplot(imacsData, "imacs", cmap='RdBu', sat='HA', pol='M', ascending=ascending, vmin=-3e-6, vmax=3e-6, figsize=figsize, db=False, txt=["IMACS", "HA (M)"], cblabelcolor='black')
            imacsS1M = gplt.geoplot(imacsData, "imacs", cmap='RdBu', sat='S1', pol='M', ascending=ascending, vmin=-3e-6, vmax=3e-6, figsize=figsize, db=False, txt=["IMACS", "S1 (V)"], cblabelcolor='black')
            imacsHBM = gplt.geoplot(imacsData, "imacs", cmap='RdBu', sat='HB', pol='M', ascending=ascending, vmin=-3e-6, vmax=3e-6, figsize=figsize, db=False, txt=["IMACS", "HB (M)"], cblabelcolor='black')

            imacsHAM_i = add_fig_to_pdf(imacsHAM, max_width=width)
            imacsS1M_i = add_fig_to_pdf(imacsS1M, max_width=width)
            imacsHBM_i = add_fig_to_pdf(imacsHBM, max_width=width)
    
            # Create a table
            data = [[imacsHAM_i, imacsS1M_i, imacsHBM_i]]
            table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
            table.setStyle(TableStyle([
                ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
                ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
                ('LEFTPADDING', (0,0), (-1,-1), 0),
                ('RIGHTPADDING', (0,0), (-1,-1), 0),
                ('TOPPADDING', (0,0), (-1,-1), 0),
                ('BOTTOMPADDING', (0,0), (-1,-1), 0),
            ]))
            elements.append(table)

        #Cut-off
        if 'cutoff' in getattr(params_fwd,'l1_variables') and getattr(params_fwd,'mode') == 'IWS':
            elements.append(Paragraph("Azimuth cut-off", styles['Heading2']))
    
            cutoff_path = os.path.join(run_dir,'L1c',cutoff_file)
            cutoffData = xr.open_dataset(cutoff_path)
    
            if 'cutoff' in cutoffData:
                cutoffData = cutoffData.rename_vars({'cutoff':'cut_off'})
    
            cutoffHAM = gplt.geoplot(cutoffData, "cut_off", cmap='plasma', sat='HA', pol='M', ascending=ascending, vmin=50, vmax=250, figsize=figsize, db=False, txt=["Cut-off", "HA"], cblabelcolor='black')
            cutoffS1M = gplt.geoplot(cutoffData, "cut_off", cmap='plasma', sat='S1', pol='M', ascending=ascending, vmin=50, vmax=250, figsize=figsize, db=False, txt=["Cut-off", "S1"], cblabelcolor='black')
            cutoffHBM = gplt.geoplot(cutoffData, "cut_off", cmap='plasma', sat='HB', pol='M', ascending=ascending, vmin=50, vmax=250, figsize=figsize, db=False, txt=["Cut-off", "HB"], cblabelcolor='black')

            cutoffHAM_i = add_fig_to_pdf(cutoffHAM, max_width=width)
            cutoffS1M_i = add_fig_to_pdf(cutoffS1M, max_width=width)
            cutoffHBM_i = add_fig_to_pdf(cutoffHBM, max_width=width)
    
            # Create a table for cutoff images
            data = [[cutoffHAM_i, cutoffS1M_i, cutoffHBM_i]]
            table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
            table.setStyle(TableStyle([
                ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
                ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
                ('LEFTPADDING', (0,0), (-1,-1), 0),
                ('RIGHTPADDING', (0,0), (-1,-1), 0),
                ('TOPPADDING', (0,0), (-1,-1), 0),
                ('BOTTOMPADDING', (0,0), (-1,-1), 0),
            ]))
            elements.append(table)
    
    # SAR spectra
    if 'ICSM' in getattr(params_fwd,'l1_variables') and wave_mode and getattr(params_fwd,'model_reader') == 'wv_mode_ifremer':
        elements.extend(wv_pages)

    elif 'ICSM' in getattr(params_fwd,'l1_variables') and wave_mode:
        elements.append(PageBreak())
        elements.append(Paragraph("Cross-spectra (ICSM)", styles['Heading2']))

        width           = np.round(doc.width*0.32).astype(int)
        icsm_path       = os.path.join(run_dir,'L1c',icsm_file)
        icsmData        = xr.open_dataset(icsm_path).squeeze()
        
        kx_min          = icsmData.kx.min().values
        kx_max          = icsmData.kx.max().values
        ky_min          = icsmData.ky.min().values
        ky_max          = icsmData.ky.max().values
        
        xspecHAm        = np.abs(icsmData.crspec_r.sel(sat='HA',pol='m') + 1j*icsmData.crspec_i.sel(sat='HA',pol='m'))
        xspecS1m        = np.abs(icsmData.crspec_r.sel(sat='S1',pol='m') + 1j*icsmData.crspec_i.sel(sat='S1',pol='m'))
        xspecHBm        = np.abs(icsmData.crspec_r.sel(sat='HB',pol='m') + 1j*icsmData.crspec_i.sel(sat='HB',pol='m'))
        xspecHAM        = np.abs(icsmData.crspec_r.sel(sat='HA',pol='M') + 1j*icsmData.crspec_i.sel(sat='HA',pol='M'))
        xspecS1M        = np.abs(icsmData.crspec_r.sel(sat='S1',pol='M') + 1j*icsmData.crspec_i.sel(sat='S1',pol='M'))
        xspecHBM        = np.abs(icsmData.crspec_r.sel(sat='HB',pol='M') + 1j*icsmData.crspec_i.sel(sat='HB',pol='M'))
        
        xspecHAm_fig    = plt.figure(); plt.imshow(xspecHAm,extent=[kx_min,kx_max,ky_min,ky_max],origin='lower'); plt.title('HA, m'); plt.xlabel('k_x'); plt.ylabel('k_y'); plt.colorbar()
        xspecS1m_fig    = plt.figure(); plt.imshow(xspecS1m,extent=[kx_min,kx_max,ky_min,ky_max],origin='lower'); plt.title('S1, m'); plt.xlabel('k_x'); plt.ylabel('k_y'); plt.colorbar()
        xspecHBm_fig    = plt.figure(); plt.imshow(xspecHBm,extent=[kx_min,kx_max,ky_min,ky_max],origin='lower'); plt.title('HB, m'); plt.xlabel('k_x'); plt.ylabel('k_y'); plt.colorbar()
        xspecHAM_fig    = plt.figure(); plt.imshow(xspecHAM,extent=[kx_min,kx_max,ky_min,ky_max],origin='lower'); plt.title('HA, M'); plt.xlabel('k_x'); plt.ylabel('k_y'); plt.colorbar()
        xspecS1M_fig    = plt.figure(); plt.imshow(xspecS1M,extent=[kx_min,kx_max,ky_min,ky_max],origin='lower'); plt.title('S1, M'); plt.xlabel('k_x'); plt.ylabel('k_y'); plt.colorbar()
        xspecHBM_fig    = plt.figure(); plt.imshow(xspecHBM,extent=[kx_min,kx_max,ky_min,ky_max],origin='lower'); plt.title('HB, M'); plt.xlabel('k_x'); plt.ylabel('k_y'); plt.colorbar()
    
        xspecHAm_i      = add_fig_to_pdf(xspecHAm_fig, max_width=width)
        xspecS1m_i      = add_fig_to_pdf(xspecS1m_fig, max_width=width)
        xspecHBm_i      = add_fig_to_pdf(xspecHBm_fig, max_width=width)
        xspecHAM_i      = add_fig_to_pdf(xspecHAM_fig, max_width=width)
        xspecS1M_i      = add_fig_to_pdf(xspecS1M_fig, max_width=width)
        xspecHBM_i      = add_fig_to_pdf(xspecHBM_fig, max_width=width)
    
        # Create a two row table for spec images
        data = [[xspecHAm_i, xspecS1m_i, xspecHBm_i],[xspecHAM_i, xspecS1M_i, xspecHBM_i]]
        table = Table(data, colWidths=[width, width, width], hAlign='CENTER', spaceBefore=0, spaceAfter=0)  # same widths as max_width
        table.setStyle(TableStyle([
            ('VALIGN', (0,0), (-1,-1), 'TOP'),   # align images to top
            ('ALIGN', (0,0), (-1,-1), 'CENTER'), # center images in cells
            ('LEFTPADDING', (0,0), (-1,-1), 0),
            ('RIGHTPADDING', (0,0), (-1,-1), 0),
            ('TOPPADDING', (0,0), (-1,-1), 0),
            ('BOTTOMPADDING', (0,0), (-1,-1), 0),
        ]))
        elements.append(table)
    
    # === Print forward model parameter file values ===
    elements.append(PageBreak())
    styles = getSampleStyleSheet()
    normal = styles["BodyText"]
    elements.append(Paragraph("Forward model parameters", styles['Heading2']))
    
    if getattr(params_fwd,'wind_is_u10s','True'):
        wind_type = 'U10s'
    else:
        wind_type = 'U10'
    
    if getattr(params_fwd,'model_reader') == 'swath':
        if getattr(params_fwd,'spec_file') is None:
            setattr(params_fwd,'spec_file','None')
        
        data_table = [
            ["Parameter", "Value"],
            [Paragraph("main_path", normal), Paragraph(getattr(params_fwd,'main_path'), normal)],
            [Paragraph("mission_config_file", normal), Paragraph(getattr(params_fwd,'mission_config_file'), normal)],
            [Paragraph("spec_file", normal), Paragraph(getattr(params_fwd,'spec_file'), normal)],
            [Paragraph("scene_file", normal), Paragraph(getattr(params_fwd,'scene_file'), normal)],
            [Paragraph("wind_type", normal), Paragraph(wind_type, normal)],
            [Paragraph("run_name", normal), Paragraph(getattr(params_fwd,'run_name'), normal)],
            [Paragraph("l1_variables", normal), Paragraph(f'{getattr(params_fwd,'l1_variables')}', normal)],
            [Paragraph("rx_ipc_name", normal), Paragraph(getattr(params_fwd,'rx_ipc_name'), normal)],
            [Paragraph("rx_cpc_name", normal), Paragraph(getattr(params_fwd,'rx_cpc_name'), normal)],
            [Paragraph("inc_near", normal), Paragraph(f'{getattr(params_fwd,'inc_near')}', normal)],
            [Paragraph("mode", normal), Paragraph(getattr(params_fwd,'mode'), normal)],
            [Paragraph("txpol", normal), Paragraph(getattr(params_fwd,'txpol'), normal)],
            [Paragraph("rxpolbase", normal), Paragraph(getattr(params_fwd,'rxpolbase'), normal)],
            [Paragraph("clock_err_bw", normal), Paragraph(f'{getattr(params_fwd,'clock_err_bw')}', normal)],
            [Paragraph("clock_err_power", normal), Paragraph(f'{getattr(params_fwd,'clock_err_power')}', normal)],
            [Paragraph("scenario", normal), Paragraph(getattr(params_fwd,'scenario'), normal)],
            [Paragraph("model_reader", normal), Paragraph(getattr(params_fwd,'model_reader'), normal)],
            [Paragraph("orbit_num", normal), Paragraph(f'{getattr(params_fwd,'orbit_num')}', normal)],
            [Paragraph("time", normal), Paragraph(f'{getattr(params_fwd,'time')}', normal)],
            [Paragraph("ascending", normal), Paragraph(f'{getattr(params_fwd,'ascending')}', normal)],
            [Paragraph("add_current_Doppler", normal), Paragraph(f'{getattr(params_fwd,'add_current_Doppler')}', normal)],
            [Paragraph("time", normal), Paragraph(f'{getattr(params_fwd,'time')}', normal)],
            [Paragraph("spec_run", normal), Paragraph(getattr(params_fwd,'spec_run'), normal)],
            [Paragraph("spec_model", normal), Paragraph(getattr(params_fwd,'spec_model'), normal)],
            [Paragraph("lambda_min", normal), Paragraph(f'{getattr(params_fwd,'lambda_min')}', normal)],
            [Paragraph("lambda_max", normal), Paragraph(f'{getattr(params_fwd,'lambda_max')}', normal)],
            [Paragraph("n_k", normal), Paragraph(f'{getattr(params_fwd,'n_k')}', normal)],
            [Paragraph("fetch", normal), Paragraph(f'{getattr(params_fwd,'fetch')}', normal)],
            [Paragraph("SAR_spectra_lambda_max", normal), Paragraph(f'{getattr(params_fwd,'SAR_spectra_lambda_max')}', normal)],
            [Paragraph("spec_samp", normal), Paragraph(f'{getattr(params_fwd,'spec_samp')}', normal)],
            [Paragraph("SAR_spectra_looks", normal), Paragraph(f'{getattr(params_fwd,'SAR_spectra_looks')}', normal)],
            [Paragraph("SAR_spectra_noise", normal), Paragraph(f'{getattr(params_fwd,'SAR_spectra_noise')}', normal)],
            [Paragraph("spec_type_doppler_backscatter", normal), Paragraph(getattr(params_fwd,'spec_type_doppler_backscatter'), normal)],
            [Paragraph("spec_type_imacs_cutoff", normal), Paragraph(getattr(params_fwd,'spec_type_imacs_cutoff'), normal)],
            [Paragraph("k_l", normal), Paragraph(f'{getattr(params_fwd,'k_l')}', normal)],
        ]

    else:
        data_table = [
            ["Parameter", "Value"],
            [Paragraph("main_path", normal), Paragraph(getattr(params_fwd,'main_path'), normal)],
            [Paragraph("mission_config_file", normal), Paragraph(getattr(params_fwd,'mission_config_file'), normal)],
            [Paragraph("spec_file", normal), Paragraph(getattr(params_fwd,'spec_file'), normal)],
            [Paragraph("scene_file", normal), Paragraph(getattr(params_fwd,'scene_file'), normal)],
            [Paragraph("run_name", normal), Paragraph(getattr(params_fwd,'run_name'), normal)],
            [Paragraph("wind_type", normal), Paragraph(wind_type, normal)],
            [Paragraph("l1_variables", normal), Paragraph(f'{getattr(params_fwd,'l1_variables')}', normal)],
            [Paragraph("rx_ipc_name", normal), Paragraph(getattr(params_fwd,'rx_ipc_name'), normal)],
            [Paragraph("rx_cpc_name", normal), Paragraph(getattr(params_fwd,'rx_cpc_name'), normal)],
            [Paragraph("inc_near", normal), Paragraph(f'{getattr(params_fwd,'inc_near')}', normal)],
            [Paragraph("mode", normal), Paragraph(getattr(params_fwd,'mode'), normal)],
            [Paragraph("txpol", normal), Paragraph(getattr(params_fwd,'txpol'), normal)],
            [Paragraph("rxpolbase", normal), Paragraph(getattr(params_fwd,'rxpolbase'), normal)],
            [Paragraph("clock_err_bw", normal), Paragraph(f'{getattr(params_fwd,'clock_err_bw')}', normal)],
            [Paragraph("clock_err_power", normal), Paragraph(f'{getattr(params_fwd,'clock_err_power')}', normal)],
            [Paragraph("scenario", normal), Paragraph(getattr(params_fwd,'scenario'), normal)],
            [Paragraph("model_reader", normal), Paragraph(getattr(params_fwd,'model_reader'), normal)],
            [Paragraph("rot_angle", normal), Paragraph(f'{getattr(params_fwd,'rot_angle')}', normal)],
            [Paragraph("sizeaz", normal), Paragraph(f'{getattr(params_fwd,'sizeaz')}', normal)],
            [Paragraph("sizer", normal), Paragraph(f'{getattr(params_fwd,'sizer')}', normal)],
            [Paragraph("add_current_Doppler", normal), Paragraph(f'{getattr(params_fwd,'add_current_Doppler')}', normal)],
            # [Paragraph("time", normal), Paragraph(f'{getattr(params_fwd,'time')}', normal)],
            [Paragraph("spec_run", normal), Paragraph(getattr(params_fwd,'spec_run'), normal)],
            [Paragraph("spec_model", normal), Paragraph(getattr(params_fwd,'spec_model'), normal)],
            [Paragraph("lambda_min", normal), Paragraph(f'{getattr(params_fwd,'lambda_min')}', normal)],
            [Paragraph("lambda_max", normal), Paragraph(f'{getattr(params_fwd,'lambda_max')}', normal)],
            [Paragraph("n_k", normal), Paragraph(f'{getattr(params_fwd,'n_k')}', normal)],
            [Paragraph("fetch", normal), Paragraph(f'{getattr(params_fwd,'fetch')}', normal)],
            [Paragraph("SAR_spectra_lambda_max", normal), Paragraph(f'{getattr(params_fwd,'SAR_spectra_lambda_max')}', normal)],
            [Paragraph("spec_samp", normal), Paragraph(f'{getattr(params_fwd,'spec_samp')}', normal)],
            [Paragraph("SAR_spectra_looks", normal), Paragraph(f'{getattr(params_fwd,'SAR_spectra_looks')}', normal)],
            [Paragraph("SAR_spectra_noise", normal), Paragraph(f'{getattr(params_fwd,'SAR_spectra_noise')}', normal)],
            # [Paragraph("swell", normal), Paragraph(f'{getattr(params_fwd,'swell')}', normal)],
            [Paragraph("spec_type_doppler_backscatter", normal), Paragraph(getattr(params_fwd,'spec_type_doppler_backscatter'), normal)],
            [Paragraph("spec_type_imacs_cutoff", normal), Paragraph(getattr(params_fwd,'spec_type_imacs_cutoff'), normal)],
            [Paragraph("k_l", normal), Paragraph(f'{getattr(params_fwd,'k_l')}', normal)],
        ]
        if getattr(params_fwd,'model_reader') == 'wv_mode_ifremer':
            # The day, pass direction and polarization select the imagettes of the run
            row = 1 + next(i for i, r in enumerate(data_table) if i and r[0].text == "model_reader")
            data_table.insert(row, [Paragraph("time", normal), Paragraph(f'{getattr(params_fwd,'time')}', normal)])
            data_table.insert(row + 1, [Paragraph("ascending", normal), Paragraph(f'{getattr(params_fwd,'ascending')}', normal)])
    table = Table(data_table,colWidths=[0.35*doc.width, 0.65*doc.width])
    table.setStyle(TableStyle([
        ("BACKGROUND", (0, 0), (-1, 0), colors.lightgrey),
        ("GRID", (0, 0), (-1, -1), 0.5, colors.grey),
        ("ALIGN", (0, 0), (-1, -1), "CENTER"),
    ]))
    elements.append(table)

    elements.append(PageBreak())
    elements.append(Paragraph("Mission configuration parameters", styles["Heading2"]))
    elements.append(_mission_config_table(
        getattr(params_fwd, 'mission_config_file'), params_fwd, doc, styles
    ))


    # === Build PDF ===
    doc.build(elements)
    print(f"PDF report created: {output_pdf}")
```

</details>
