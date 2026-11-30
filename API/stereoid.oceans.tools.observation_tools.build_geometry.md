[API](API) / [stereoid.oceans.tools.observation_tools](stereoid.oceans.tools.observation_tools)

*function* · **Workflows:** Forward model · Inversion

```python
def build_geometry(par_geometry: str, incident: float, dau: float, ascending: bool = True)
```

Defined in [`stereoid/oceans/tools/observation_tools.py`, line 17](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/tools/observation_tools.py#L17)

Build observation geometries for the two companions and Sentinel-1.

#### Parameters

- **par_geometry** (str): Path to the mission geometry configuration file.
- **incident** (float): Near-range incidence angle in radians.
- **dau** (float): Along-track separation between the transmitter and companion in metres.
- **ascending** (bool, default=True): Whether the pass is ascending. The companion geometry (receiver incidence, bistatic angle, polarization rotations) differs between ascending and descending passes.

#### Returns

- **ObsGeoTrio**: Named tuple containing the Concordia, Discordia, and Sentinel-1 [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo) instances.

The companion instances use opposite delays to represent the leading and trailing formation geometries.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo`](stereoid.instrument.radar_model.ObsGeo) — [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo) holds variables that relate to the observation geometry of a bistatic radar.
- [`stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations`](stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations) — Construct an observation geometry from a companion-polarization geometry.

## Called by

- [`stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise`](stereoid.oceans.forward_models.backscatter_doppler_tools.add_noise) — Add the configured instrument and acquisition errors to L1b data.
- [`stereoid.oceans.run_scenario.run_inversion`](stereoid.oceans.run_scenario.run_inversion) — Run the L2 wind and current retrieval.
- [`stereoid.oceans.run_scenario.run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) — Run the configured forward model and write the requested L1 products.

<details><summary>Show source</summary>

```python
def build_geometry(par_geometry: str, incident: float, dau: float, ascending: bool = True):
    """Build observation geometries for the two companions and Sentinel-1.

    Parameters
    ----------
    par_geometry : str
        Path to the mission geometry configuration file.
    incident : float
        Near-range incidence angle in radians.
    dau : float
        Along-track separation between the transmitter and companion in metres.
    ascending : bool, default=True
        Whether the pass is ascending. The companion geometry (receiver
        incidence, bistatic angle, polarization rotations) differs between
        ascending and descending passes.

    Returns
    -------
    ObsGeoTrio
        Named tuple containing the Concordia, Discordia, and Sentinel-1
        ``ObsGeo`` instances.

    The companion instances use opposite delays to represent the leading and
    trailing formation geometries.
    """

    # Geometry and Performance
    # We need two instances since the geometry for the two Harmonies is not symmetric
    cp_concordia = CompanionPolarizations(
        par_file=par_geometry, companion_delay=-dau / 7.4e3
    )
    cp_discordia = CompanionPolarizations(
        par_file=par_geometry, companion_delay=dau / 7.4e3
    )
    # a hack to get the spectral support for S1
    cp_sentinel1 = CompanionPolarizations(
        par_file=par_geometry, companion_delay=None
    )

    # Observation geometry calculated from orbit
    obs_geo_concordia = ObsGeo.from_companion_polarizations(
        incident, cp_concordia, ascending=ascending, degrees=False
    )
    obs_geo_discordia = ObsGeo.from_companion_polarizations(
        incident, cp_discordia, ascending=ascending, degrees=False
    )
    # a hack to get the spectral support for S1
    obs_geo_sentinel1 = ObsGeo.from_companion_polarizations(
        incident, cp_sentinel1, ascending=ascending, degrees=False
    )
    return ObsGeoTrio(obs_geo_concordia, obs_geo_discordia, obs_geo_sentinel1)
```

</details>
