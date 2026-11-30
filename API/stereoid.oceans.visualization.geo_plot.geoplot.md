[API](API) / [stereoid.oceans.visualization.geo_plot](stereoid.oceans.visualization.geo_plot)

*function* · **Workflows:** Forward model · Inversion

```python
def geoplot(xrdata, varname, basedata=None, bvarname=None, sat=None, pol=None, figsize=(3.25, 10), vmin=None, vmax=None, bmin=None, bmax=None, bcmap=None, alpha=1, cmap=None, pproj=ccrs.Mercator(), txt=None, draw_labels=True, db=False, cblabelcolor=None, cblabeltxt='', lon_range=None, lat_range=None, ascending=True, xlabels_top=False, xlabels_bottom=True, ylabels_left=False, ylabels_right=True)
```

Defined in [`stereoid/oceans/visualization/geo_plot.py`, line 256](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/visualization/geo_plot.py#L256)

Plot one variable of a swath dataset on a map.

#### Parameters

- **xrdata** (xarray.Dataset): Dataset with `latitude`/`longitude` (or `lat`/`lon`) coordinates.
- **varname** (str): Variable to plot.
- **basedata** (xarray.Dataset, optional): Dataset drawn underneath, for example SST.
- **bvarname** (str, optional): Variable of `basedata` to draw.
- **sat, pol** (str, optional): Satellite and polarization to select. `'V'` and `'H'` are mapped to `'M'` and `'m'` for Sentinel-1.
- **figsize** (tuple, default=(3.25, 10)): Figure size in inches.
- **vmin, vmax** (float, optional): Colour limits; default to the data range.
- **bmin, bmax** (float, optional): Colour limits of the base layer.
- **bcmap, cmap** (str, optional): Colour maps; chosen with [`guess_cmap`](stereoid.oceans.visualization.geo_plot.guess_cmap) when not given.
- **alpha** (float, default=1): Opacity of the data layer.
- **pproj** (cartopy.crs.Projection, default=Mercator): Map projection.
- **txt** (str or list of str, optional): Annotation text.
- **draw_labels** (bool, default=True): Draw gridline labels.
- **db** (bool, default=False): Plot `10*log10` of the data.
- **cblabelcolor** (str, optional): Colour of the colour-bar label.
- **cblabeltxt** (str, default=''): Colour-bar label.
- **lon_range, lat_range** (tuple of float, optional): Map extent; defaults to the data extent.
- **ascending** (bool, default=True): Whether the pass is ascending.
- **xlabels_top, xlabels_bottom, ylabels_left, ylabels_right** (bool): Which gridline labels to draw.

#### Returns

- **matplotlib.figure.Figure**: The figure with land, ocean and data layers.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`geoplot`](stereoid.oceans.visualization.geo_plot.geoplot)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`geoplot`](stereoid.oceans.visualization.geo_plot.geoplot)

## Calls

- [`stereoid.oceans.visualization.geo_plot.guess_cmap`](stereoid.oceans.visualization.geo_plot.guess_cmap) — Choose a colour map from the data range.
- [`stereoid.oceans.visualization.geo_plot.txt2txt`](stereoid.oceans.visualization.geo_plot.txt2txt) — Convert annotation text to a single string.

## Called by

- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def geoplot(
    xrdata, varname,
    basedata=None, bvarname=None,
    sat=None, pol=None,
    figsize=(3.25, 10),
    vmin=None, vmax=None,
    bmin=None, bmax=None,
    bcmap=None,
    alpha=1,
    cmap=None,
    pproj=ccrs.Mercator(),
    txt=None,
    draw_labels=True,
    db=False,
    cblabelcolor=None,
    cblabeltxt='',
    lon_range=None,
    lat_range=None,
    ascending=True,
    xlabels_top=False,
    xlabels_bottom=True,
    ylabels_left=False,
    ylabels_right=True
):
    """Plot one variable of a swath dataset on a map.

    Parameters
    ----------
    xrdata : xarray.Dataset
        Dataset with ``latitude``/``longitude`` (or ``lat``/``lon``) coordinates.
    varname : str
        Variable to plot.
    basedata : xarray.Dataset, optional
        Dataset drawn underneath, for example SST.
    bvarname : str, optional
        Variable of ``basedata`` to draw.
    sat, pol : str, optional
        Satellite and polarization to select. ``'V'`` and ``'H'`` are mapped to
        ``'M'`` and ``'m'`` for Sentinel-1.
    figsize : tuple, default=(3.25, 10)
        Figure size in inches.
    vmin, vmax : float, optional
        Colour limits; default to the data range.
    bmin, bmax : float, optional
        Colour limits of the base layer.
    bcmap, cmap : str, optional
        Colour maps; chosen with ``guess_cmap`` when not given.
    alpha : float, default=1
        Opacity of the data layer.
    pproj : cartopy.crs.Projection, default=Mercator
        Map projection.
    txt : str or list of str, optional
        Annotation text.
    draw_labels : bool, default=True
        Draw gridline labels.
    db : bool, default=False
        Plot ``10*log10`` of the data.
    cblabelcolor : str, optional
        Colour of the colour-bar label.
    cblabeltxt : str, default=''
        Colour-bar label.
    lon_range, lat_range : tuple of float, optional
        Map extent; defaults to the data extent.
    ascending : bool, default=True
        Whether the pass is ascending.
    xlabels_top, xlabels_bottom, ylabels_left, ylabels_right : bool
        Which gridline labels to draw.

    Returns
    -------
    matplotlib.figure.Figure
        The figure with land, ocean and data layers.
    """

    # -------------------------
    # Data selection
    # -------------------------
    xrdata = xrdata[varname]

    if sat == 'S1' and pol == 'V':
        pol = 'M'
    if sat == 'S1' and pol == 'H':
        pol = 'm'

    if sat is not None:
        xrdata = xrdata.sel(sat=sat)
    if pol is not None:
        xrdata = xrdata.sel(pol=pol)

    d = xrdata.values[2:-2]

    if db:
        d = 10 * np.log10(d)

    if vmin is None:
        vmin = np.nanmin(d)
    if vmax is None:
        vmax = np.nanmax(d)

    if cmap is None:
        cmap = guess_cmap(vmin, vmax)

    txt = txt2txt(txt)

    # -------------------------
    # FIGURE + AXES (CRITICAL FIX)
    # -------------------------
    fig = plt.figure(figsize=figsize, dpi=100)
    fig.patch.set_facecolor("white")

    # Manual axes box avoids BOTH clipping and shrink issues
    ax = fig.add_axes([0.14, 0.08, 0.78, 0.88], projection=pproj)
    ax.set_facecolor("white")

    # -------------------------
    # Data coordinates
    # -------------------------
    try:
        lat = xrdata.latitude.values[2:-2]
        lon = xrdata.longitude.values[2:-2]
    except AttributeError:
        lat = xrdata.lat.values[2:-2]
        lon = xrdata.lon.values[2:-2]

    img_extent = [lon.min(), lon.max(), lat.min(), lat.max()]

    if lon_range is not None:
        img_extent[0], img_extent[1] = lon_range
    if lat_range is not None:
        img_extent[2], img_extent[3] = lat_range

    ax.set_extent(img_extent, crs=ccrs.PlateCarree())

    # -------------------------
    # Gridlines (Cartopy-safe)
    # -------------------------
    gl = ax.gridlines(
        crs=ccrs.PlateCarree(),
        draw_labels=draw_labels,
        linewidth=0.5,
        color='gray'
    )

    gl.top_labels = xlabels_top
    gl.bottom_labels = xlabels_bottom
    gl.left_labels = ylabels_left
    gl.right_labels = ylabels_right

    gl.xlabel_style = {'size': 12}
    gl.ylabel_style = {'size': 12}

    # NOTE: no padding hacks (Cartopy 0.25 instability)

    # -------------------------
    # Base map
    # -------------------------
    land = cartopy.feature.NaturalEarthFeature(
        'physical', 'land', '10m',
        facecolor=cartopy.feature.COLORS['land']
    )

    ocean = cartopy.feature.NaturalEarthFeature(
        'physical', 'ocean', '10m',
        facecolor=cartopy.feature.COLORS['water']
    )

    ax.add_feature(ocean, zorder=1)
    ax.add_feature(land, zorder=2)

    # -------------------------
    # Optional base layer
    # -------------------------
    if basedata is not None:
        based = basedata[bvarname]

        if bmin is None:
            bmin = np.nanmin(based)
        if bmax is None:
            bmax = np.nanmax(based)

        if bcmap is None:
            bcmap = guess_cmap(bmin, bmax)

        bim = ax.pcolormesh(
            basedata.longitude.values,
            basedata.latitude.values,
            based,
            transform=ccrs.PlateCarree(),
            shading='auto',
            vmin=bmin,
            vmax=bmax,
            zorder=3
        )
        bim.set_cmap(bcmap)

    # -------------------------
    # Main data
    # -------------------------
    im = ax.pcolormesh(
        lon, lat, d,
        transform=ccrs.PlateCarree(),
        shading='auto',
        vmin=vmin, vmax=vmax,
        alpha=alpha,
        zorder=4
    )
    im.set_cmap(cmap)

    # -------------------------
    # Inset colorbar (UNCHANGED, stable)
    # -------------------------

    if ascending:
        cbaxes = inset_axes(ax, width="7%", height="20%", loc='upper right')
    else:
        cbaxes = inset_axes(ax, width="7%", height="20%", loc='lower right')

    cb = fig.colorbar(im, cax=cbaxes, ticks=[vmin, vmax])
    cbaxes.yaxis.set_ticks_position('left')

    if cblabelcolor is not None:
        cb.ax.tick_params(labelcolor=cblabelcolor)

    # -------------------------
    # Text annotation
    # -------------------------
    if txt is not None:
        props = dict(boxstyle='round', facecolor='white', alpha=0.75)

        ax.text(
            0.05, 0.05 if ascending else 0.95,
            txt,
            transform=ax.transAxes,
            fontsize=14,
            verticalalignment='bottom' if ascending else 'top',
            bbox=props,
            zorder=6
        )

    return fig
```

</details>
