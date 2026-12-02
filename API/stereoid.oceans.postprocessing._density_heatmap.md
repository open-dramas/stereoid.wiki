[API](API) / [stereoid.oceans.postprocessing](stereoid.oceans.postprocessing)

*function* · **Workflows:** Inversion

```python
def _density_heatmap(x, y, bins, rmse, ax=None, units='m/s')
```

Defined in [`stereoid/oceans/postprocessing.py`, line 160](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/postprocessing.py#L160)

Plot y against x as a log-count 2D histogram with a small inset colorbar (bottom-right).

The given rmse (the report's vector RMSE, so figure and table agree) and the squared Pearson correlation r^2 of x and y are printed top-left.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) → [`_density_heatmap`](stereoid.oceans.postprocessing._density_heatmap)

## Called by

- [`stereoid.oceans.postprocessing.write_report_inv`](stereoid.oceans.postprocessing.write_report_inv) — Create a PDF summary report for a completed inversion run.

<details><summary>Show source</summary>

```python
def _density_heatmap(x, y, bins, rmse, ax=None, units='m/s'):
    """Plot y against x as a log-count 2D histogram with a small inset colorbar (bottom-right).

    The given rmse (the report's vector RMSE, so figure and table agree) and the squared
    Pearson correlation r^2 of x and y are printed top-left.
    """
    ax = ax or plt.gca()
    x = np.asarray(x).ravel()
    y = np.asarray(y).ravel()
    valid = np.isfinite(x) & np.isfinite(y)
    if valid.sum() > 1:
        r2 = np.corrcoef(x[valid], y[valid])[0, 1]**2
        ax.text(0.03, 0.97, f'RMSE = {rmse:.3f} {units}\n$r^2$ = {r2:.3f}', transform=ax.transAxes,
                ha='left', va='top', fontsize=8,
                bbox=dict(boxstyle='round', facecolor='white', edgecolor='0.7', alpha=0.85))
    counts, _, _, hist_img = ax.hist2d(x[valid], y[valid], bins=[bins, bins],
                                       cmap='plasma', norm=LogNorm(), cmin=1)
    if np.isfinite(counts).any():
        hist_img.set_clim(1, 10**np.ceil(np.log10(np.nanmax(counts))))  # round max up to next decade
    cax = ax.inset_axes([0.88, 0.06, 0.025, 0.22])
    cbar = plt.colorbar(hist_img, cax=cax, orientation='vertical')
    cbar.ax.yaxis.set_ticks_position('left')  # keep tick labels inside the plot
    cbar.ax.yaxis.set_label_position('right')
    cbar.set_label('Count', fontsize=8)
    cbar.ax.tick_params(labelsize=7)
    cbar.ax.minorticks_off()
    return hist_img
```

</details>
