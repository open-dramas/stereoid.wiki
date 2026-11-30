[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model) / [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo)

*method* · **Workflows:** Forward model · Inversion

```python
def ObsGeo.from_companion_polarizations(cls: Type[T], inc_m: Union[float, npt.ArrayLike], companion_pol: BistaticRadarGeometry, ascending: bool = True, degrees: bool = False) -> T
```

Defined in [`stereoid/instrument/radar_model.py`, line 120](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L120)

Construct an observation geometry from a companion-polarization geometry.

#### Parameters

- **inc_m** (float or array_like): Incidence angle of the transmitting (main) satellite.
- **companion_pol** (BistaticRadarGeometry): Bistatic geometry, typically a `drama` `CompanionPolarizations` instance, used to derive the companion incidence and bistatic angles.
- **ascending** (bool, default=True): Whether the pass is ascending.
- **degrees** (bool, default=False): Whether `inc_m` is given, and the derived angles are returned, in degrees instead of radians.

#### Returns

- **ObsGeo**: Observation geometry with `companion_pol` stored as `swth_geo`.

The companion incidence angle and the azimuthal bistatic angle are computed from `inc_m` with the geometry's `inc2slave_inc` and `inc2bistatic_angle_az` methods.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) → [`from_companion_polarizations`](stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) → [`from_companion_polarizations`](stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations)

## Calls

- [`stereoid.instrument.radar_model.ObsGeo.radians`](stereoid.instrument.radar_model.ObsGeo.radians) — Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees.

## Called by

- [`stereoid.oceans.tools.observation_tools.build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) — Build observation geometries for the two companions and Sentinel-1.

<details><summary>Show source</summary>

```python
    @classmethod
    def from_companion_polarizations(
        cls: Type[T],
        inc_m: Union[float, npt.ArrayLike],
        companion_pol: BistaticRadarGeometry,
        ascending: bool = True,
        degrees: bool = False,
    ) -> T:
        """Construct an observation geometry from a companion-polarization geometry.

        Parameters
        ----------
        inc_m : float or array_like
            Incidence angle of the transmitting (main) satellite.
        companion_pol : BistaticRadarGeometry
            Bistatic geometry, typically a ``drama`` ``CompanionPolarizations``
            instance, used to derive the companion incidence and bistatic angles.
        ascending : bool, default=True
            Whether the pass is ascending.
        degrees : bool, default=False
            Whether ``inc_m`` is given, and the derived angles are returned, in
            degrees instead of radians.

        Returns
        -------
        ObsGeo
            Observation geometry with ``companion_pol`` stored as ``swth_geo``.

        The companion incidence angle and the azimuthal bistatic angle are computed
        from ``inc_m`` with the geometry's ``inc2slave_inc`` and
        ``inc2bistatic_angle_az`` methods.
        """
        if degrees:
            inc_m_r = np.radians(inc_m)
            inc_b = np.degrees(
                companion_pol.inc2slave_inc(inc_m_r, ascending=ascending)
            )
            bist_ang = np.degrees(
                companion_pol.inc2bistatic_angle_az(inc_m_r, ascending)
            )
        else:
            inc_b = companion_pol.inc2slave_inc(inc_m, ascending=ascending)
            bist_ang = companion_pol.inc2bistatic_angle_az(inc_m, ascending)
        return cls(inc_m, inc_b, bist_ang, companion_pol, ascending, degrees=degrees)
```

</details>
