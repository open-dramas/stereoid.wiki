[API](API) / [stereoid.oceans.scene_preparation.read_scenarios_wvmode](stereoid.oceans.scene_preparation.read_scenarios_wvmode)

*function* · **Workflows:** Forward model · Inversion

```python
def read_scenario_wv_mode_ifremer(par) -> Tuple[dict, float]
```

Defined in [`stereoid/oceans/scene_preparation/read_scenarios_wvmode.py`, line 78](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/scene_preparation/read_scenarios_wvmode.py#L78)

Sparse scene with one cell per Sentinel-1 wave mode imagette.

Reads a WW3 station file (one station per S1 WV imagette, see `build_ww3_station_file.py`) and lays the selected imagettes out on an (n_rows, 2) grid: column 0 holds wv1, column 1 wv2. Unused cells are NaN and skipped by the forward model. The ground-range spacing between the two columns is chosen such that the geometry built from `inc_near` (the wv1 incidence) gives the wv2 incidence in column 1.

Stations are selected by pass direction (`ascending`), polarization (co-pol of `txpol`) and optionally `wv_time_range`. `wv_mode_batches` splits the file into one run per day, pass direction and polarization.

Each imagette is rotated into its own radar frame using its along-track heading: `rot_angle` is the heading (rad, clockwise from north), as for the swath reader, so that `wnd_u` is along ground range and `wnd_v` along azimuth. The WW3 spectrum of each cell is taken from the station `ws_station` and rotated by the same per-cell angle in the spectrum tools. The WW3 run has no currents.

#### Parameters

- **par** (drama.io.cfg.ConfigFile): Forward-model configuration.

#### Returns

- **tuple[dict, float]**: Scene dictionary in the workbench format and the ground-range spacing between the wv1 and wv2 columns in metres.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) → [`read_scenario_wv_mode_ifremer`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.read_scenario_wv_mode_ifremer)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.
- [`stereoid.oceans.scene_preparation.read_scenarios_wvmode._wv_time_range`](stereoid.oceans.scene_preparation.read_scenarios_wvmode._wv_time_range) — Optional `wv_time_range = ['YYYY-MM-DDThh:mm', 'YYYY-MM-DDThh:mm']` (end exclusive).
- [`stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_mode_grid`](stereoid.oceans.scene_preparation.read_scenarios_wvmode.wv_mode_grid) — Station labels of the sparse WV scene, shape (n_rows, 2).

## Called by

- [`stereoid.oceans.scene_preparation.scene_tools.read_scene`](stereoid.oceans.scene_preparation.scene_tools.read_scene) — Read, align, and derive fields for the configured input scene.

<details><summary>Show source</summary>

```python
def read_scenario_wv_mode_ifremer(par) -> Tuple[dict, float]:
    """Sparse scene with one cell per Sentinel-1 wave mode imagette.

    Reads a WW3 station file (one station per S1 WV imagette, see
    ``build_ww3_station_file.py``) and lays the selected imagettes out on an
    (n_rows, 2) grid: column 0 holds wv1, column 1 wv2. Unused cells are NaN and
    skipped by the forward model. The ground-range spacing between the two columns
    is chosen such that the geometry built from ``inc_near`` (the wv1 incidence)
    gives the wv2 incidence in column 1.

    Stations are selected by pass direction (``ascending``), polarization (co-pol of
    ``txpol``) and optionally ``wv_time_range``. ``wv_mode_batches`` splits the
    file into one run per day, pass direction and polarization.

    Each imagette is rotated into its own radar frame using its along-track heading:
    ``rot_angle`` is the heading (rad, clockwise from north), as for the swath reader,
    so that ``wnd_u`` is along ground range and ``wnd_v`` along azimuth. The WW3
    spectrum of each cell is taken from the station ``ws_station`` and rotated by the
    same per-cell angle in the spectrum tools. The WW3 run has no currents.

    Parameters
    ----------
    par : drama.io.cfg.ConfigFile
        Forward-model configuration.

    Returns
    -------
    tuple[dict, float]
        Scene dictionary in the workbench format and the ground-range spacing
        between the wv1 and wv2 columns in metres.
    """
    scene_file  = getattr(par, 'scene_file')
    ascending   = bool(getattr(par, 'ascending'))
    txpol       = getattr(par, 'txpol')
    inc_near    = float(getattr(par, 'inc_near'))

    print('Reading WV station data from', scene_file)
    stations = xr.open_dataset(scene_file)

    # Geometry: column 0 at the wv1 incidence (inc_near), column 1 at the wv2 incidence
    inc = [float(np.unique(stations.incidence.values[stations.swath.values == s])[0]) for s in WV_SWATHS]
    if abs(inc_near - inc[0]) > 1e-6:
        raise ValueError(f"inc_near must be the wv1 incidence ({inc[0]} deg) for the WV reader, got {inc_near}")
    qgeo = QuickRadarGeometry(693e3, degrees=True)  # same orbit height as ObsGeo's default h_orb
    dx = float(qgeo.inc_to_gr(inc[1]) - qgeo.inc_to_gr(inc[0]))

    # Station layout
    grid = wv_mode_grid(stations, ascending, txpol, _wv_time_range(par))
    if not (grid >= 0).any():
        raise ValueError("No WV stations selected (check ascending, txpol and wv_time_range)")
    if grid.shape[0] < 2:  # the spectrum tools need at least two azimuth rows
        grid = np.vstack([grid, np.full((1, grid.shape[1]), -1)])
    valid = grid >= 0
    pos = np.searchsorted(stations.station.values, grid[valid])  # station labels are sorted

    def to_grid(values):
        out = np.full(grid.shape, np.nan)
        out[valid] = np.asarray(values, dtype=float)[pos]
        return out

    lat     = to_grid(stations.lat.values)
    lon     = to_grid(stations.lon.values)
    heading = np.radians(to_grid(stations.heading.values))
    u10     = to_grid(stations.u10.values)
    v10     = to_grid(stations.v10.values)

    # (east, north) -> (ground range, azimuth), as in data2swath with rot_angle = northing + pi/2
    wnd_u = np.cos(heading) * u10 - np.sin(heading) * v10
    wnd_v = np.sin(heading) * u10 + np.cos(heading) * v10

    n_sel = valid.sum(0)
    print(f"WV stations: {n_sel[0]} wv1, {n_sel[1]} wv2 "
          f"({'ascending' if ascending else 'descending'}, {2 * txpol.lower()}), grid {grid.shape}")

    dic_out = {
        'wnd': np.stack([wnd_u, wnd_v], axis=-1),
        # No currents in the WW3 run. Zero everywhere (also in empty cells) so that
        # current gradients stay finite next to empty cells.
        'tsc': np.zeros(grid.shape + (2,)),
        'lon': lon,
        'lat': lat,
        'az': np.arange(grid.shape[0], dtype=float),  # row index, not a distance
        'grg': np.arange(grid.shape[1]) * dx,
        'grid_spacing': dx,
        'rot_angle': heading,
        'ws_station': grid,
    }

    return dic_out, dx
```

</details>
