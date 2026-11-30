[API](API) / [stereoid.oceans.visualization.geo_plot](stereoid.oceans.visualization.geo_plot)

*function* · **Workflows:** Forward model · Inversion

```python
def geoquiver(xrdata, field, decim=10, basedata=None, bvarname='SST', sat='S1', figsize=(3.25, 6), vmin=None, vmax=None, bmin=None, bmax=None, bcmap=None, alpha=1, scale=None, widths=1, cmap=None, pproj=ccrs.Mercator(), txt=None, draw_labels=True, db=True, ascending=True, cblabeltxt='', lon_range=None, lat_range=None, base_is_same=False, cblabelcolor=None, xlabels_top=False, xlabels_bottom=True, ylabels_left=False, ylabels_right=True)
```

Defined in [`stereoid/oceans/visualization/geo_plot.py`, line 500](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/visualization/geo_plot.py#L500)

#### Parameters

- **d**: geo
- **figsize**: ...
- **vmin**: minimum value shown
- **vmax**: idem
- **cmap**: colormap, if None it chooses soemthing
- **pproj**: map projection used

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) → [`geoquiver`](stereoid.oceans.visualization.geo_plot.geoquiver)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`geoquiver`](stereoid.oceans.visualization.geo_plot.geoquiver)

## Calls

- [`stereoid.oceans.visualization.geo_plot.guess_cmap`](stereoid.oceans.visualization.geo_plot.guess_cmap) — Choose a colour map from the data range.
- [`stereoid.oceans.visualization.geo_plot.txt2txt`](stereoid.oceans.visualization.geo_plot.txt2txt) — Convert annotation text to a single string.

## Called by

- [`stereoid.oceans.postprocessing.write_report_fwd`](stereoid.oceans.postprocessing.write_report_fwd) — Create a PDF summary report for a completed forward-model run.
- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def geoquiver(xrdata, field, decim=10, basedata=None, bvarname='SST', sat='S1', figsize=(3.25, 6),
              vmin=None, vmax=None, bmin=None, bmax=None, bcmap=None, alpha=1, scale=None,widths=1,
              cmap=None,  pproj=ccrs.Mercator(), #pproj=ccrs.UTM(31),
              txt=None, draw_labels=True, db=True, ascending=True, cblabeltxt='',
              lon_range=None, lat_range=None, base_is_same=False, cblabelcolor=None,
              xlabels_top=False, xlabels_bottom=True, ylabels_left=False, ylabels_right=True):
    """

    :param d:
    :param geo:
    :param figsize: ...
    :param vmin: minimum value shown
    :param vmax: idem
    :param cmap: colormap, if None it chooses soemthing
    :param pproj: map projection used
    :return:
    """
    
    if 'lat' in xrdata and 'latitude' not in xrdata:
        xrdata = xrdata.rename({"lat": "latitude"})
        xrdata = xrdata.rename({"lon": "longitude"})
    
    if basedata is not None:    
        if 'lat' in basedata and 'latitude' not in basedata:
            basedata = basedata.rename({"lat": "latitude"})
            basedata = basedata.rename({"lon": "longitude"})
    
    # FIXME: override this function, it is not clear why it gives NaN's
    d = np.zeros_like(field)
    mask = np.linalg.norm(field, axis=-1) > 0
    field[:, :, 0] = np.where(mask > 0, field[:, :, 0], 0)
    field[:, :, 1] = np.where(mask > 0, field[:, :, 1], 0)
    fmask = drutl.smooth(mask, decim)
    # divide only where valid, so empty windows (fmask == 0) don't give 0/0
    for i in range(2):
        d[:, :, i] = np.divide(drutl.smooth(field[:, :, i], decim), fmask,
                               out=np.zeros(fmask.shape), where=mask & (fmask > 0))
    #dfilt=np.ones((decim,decim))/decim**2
    #d[:, :, 0]=  conv2(field[:,:,0], dfilt)
    #d[:, :, 1] = conv2(field[:,:,1], dfilt)
    d = d[2:-2:decim,::decim, :]

    #d = ma.masked_invalid(d)
    if vmin is None:
        vmin = np.nanmin(d)
    if vmax is None:
        vmax = np.nanmax(d)
    if cmap is None:
        # guess colormap
        cmap = guess_cmap(vmin, vmax)
    txt = txt2txt(txt)
    fig = plt.figure(figsize=figsize)
    img_extent = [xrdata.longitude.values[2:-2].min(), xrdata.longitude.values[2:-2].max(), xrdata.latitude.values[2:-2].min(), xrdata.latitude.values[2:-2].max()]
    #print(img_extent)
    if lon_range is not None:
        img_extent[0] = lon_range[0]
        img_extent[1] = lon_range[1]
    if lat_range is not None:
        img_extent[2] = lat_range[0]
        img_extent[3] = lat_range[1]
    ax = plt.axes(projection=pproj)
    # ax = plt.subplot(1, 1, 1, projection=ccrs.EuroPP())
    ax.set_extent(img_extent, ccrs.PlateCarree())
    # ax.stock_img()
    gl = ax.gridlines(crs=ccrs.PlateCarree(), color='gray', draw_labels=draw_labels)
    if draw_labels:
        gl.top_labels = xlabels_top
        gl.left_labels = ylabels_left
        gl.bottom_labels = xlabels_bottom
        gl.right_labels = ylabels_right
        #gl.xlocator = mticker.FixedLocator([2.6, 3.1, 3.6, 4.1])
        #gl.ylocator = mticker.FixedLocator([41.5, 42, 42.5, 43])
        gl.xlines = True
        gl.ylines = True
        gl.xformatter = LONGITUDE_FORMATTER
        gl.yformatter = LATITUDE_FORMATTER
        gl.xlabel_style = {'size': 12}
        gl.ylabel_style = {'size': 12}
    land_10m = cartopy.feature.NaturalEarthFeature('physical', 'land', '10m',
                                                   edgecolor='face',
                                                   facecolor=cartopy.feature.COLORS['land'])
    sea_10m = cartopy.feature.NaturalEarthFeature('physical', 'ocean', '10m',
                                                  edgecolor='face',
                                                  facecolor=cartopy.feature.COLORS['water'])
    rivers_10m = cartopy.feature.NaturalEarthFeature('physical', 'rivers_lake_centerlines', '50m',
                                                     edgecolor='blue',
                                                     facecolor='none')
    ax.add_feature(sea_10m, zorder=1)
    ax.add_feature(land_10m, zorder=2)  # land is specified to plot above ...
    #ax.add_feature(rius_feature, zorder=10)
    if not basedata is None:
        based = basedata[bvarname]
        if bmin is None:
            bmin = np.nanmin(based)
        if bmax is None:
            bmax = np.nanmax(based)
        if bcmap is None:
            # guess colormap
            bcmap = guess_cmap(bmin, bmax)
        bim = ax.pcolormesh(basedata.longitude.values, basedata.latitude.values, based,
                            transform=ccrs.PlateCarree(), zorder=3,
                            vmin=bmin, vmax=bmax)
        bim.set_cmap(bcmap)

    cnorm = matplotlib.colors.Normalize(vmin=vmin, vmax=vmax)
    strm_wst = ax.quiver(xrdata.longitude.values[2:-2:decim,::decim],
                         xrdata.latitude.values[2:-2:decim,::decim],
                        #  xrdata.longitude.values[::decim],
                        #  xrdata.latitude.values[2:-2:decim],
                         d[:, :, 0], d[:, :, 1],
                         np.linalg.norm(d, axis=-1),
                         transform=ccrs.PlateCarree(), zorder=4,
                         cmap=cmap, norm=cnorm, scale=scale,linewidths=widths)
    #ax.add_feature(rivers_10m, zorder=5)
    #ax.coastlines(resolution='10m', zorder=4)
    if ascending:
        cbaxes = inset_axes(ax, width="7%", height="20%", loc='upper right')
    else:
        cbaxes = inset_axes(ax, width="7%", height="20%", loc='lower right')
    if base_is_same:
        cb = fig.colorbar(bim, cax=cbaxes, ticks=[bmin, bmax], orientation='vertical')
    else:
        cb = fig.colorbar(strm_wst, cax=cbaxes, ticks=[vmin, vmax], orientation='vertical')
    if not cblabelcolor is None:
        cbaxes.tick_params(labelcolor=cblabelcolor)
    cbaxes.yaxis.tick_left()
    cb.ax.set_xlabel(cblabeltxt, color=cblabelcolor)
    # cb.set_label(cblabeltxt, rotation=0)
    # A text box for the title

    # place a text box in upper left in axes coords
    if ascending:
        if txt is not None:
            props = dict(boxstyle='round', facecolor='white', alpha=0.75)
            ax.text(0.05, 0.05, txt, transform=ax.transAxes, fontsize=14,
                    verticalalignment='bottom', bbox=props, zorder=6)
    else:
        if txt is not None:
            props = dict(boxstyle='round', facecolor='white', alpha=0.75)
            ax.text(0.05, 0.95, txt, transform=ax.transAxes, fontsize=14,
                    verticalalignment='top', bbox=props, zorder=6)

    return fig
```

</details>
