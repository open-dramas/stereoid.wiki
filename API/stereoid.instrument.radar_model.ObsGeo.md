[API](API) / [stereoid.instrument.radar_model](stereoid.instrument.radar_model)

*class* · **Workflows:** Forward model · Inversion

```python
class ObsGeo(inc_m: float, inc_b: float, bist_ang: float, swth_geo: Optional[Union[geo.SingleSwathBistatic, BistaticRadarGeometry]] = None, ascending: Optional[bool] = True, h_orb: Optional[float] = 693000.0, degrees: Optional[bool] = False)
```

Defined in [`stereoid/instrument/radar_model.py`, line 30](https://github.com/open-dramas/stereoid/blob/master/stereoid/instrument/radar_model.py#L30)

[`ObsGeo`](stereoid.instrument.radar_model.ObsGeo) holds variables that relate to the observation geometry of a bistatic radar.

It is typically initialised using a SingleSwath instance or a BistaticRadarGeometry instance. Altering the incidence angle of the observation geometry triggers recalculation and update of the bistatic angle and the incidence angle of the secondary radar.

#### Parameters

- **inc_m**: float Incident angle of the main satellite.
- **inc_b**: float Incident angle of the secondary satellite.
- **bist_ang**: float Bistatic angle between the two satellites.
- **swth_geo**: geo.SingleSwathBistatic or BistaticRadarGeometry (and subclasses) Object that describes the geometry of the swath (Default is None).
- **ascending**: boolean Whether the pass is ascending or descending (Default is True).
- **h_orb**: float Orbit height (Default value is 693e3 m).
- **degrees**: bool Sets whether the input arguments `inc_m`, `inc_b` and `bist_ang` are handled as angles in radians (default) or in degrees (Default value is False).

## Methods used in these workflows

| Method | Summary |
| --- | --- |
| [`get_angles_at_index`](stereoid.instrument.radar_model.ObsGeo.get_angles_at_index) | Return the observation angles at an array index. |
| [`from_companion_polarizations`](stereoid.instrument.radar_model.ObsGeo.from_companion_polarizations) | Construct an observation geometry from a companion-polarization geometry. |
| [`radians`](stereoid.instrument.radar_model.ObsGeo.radians) | Checks if the class is instantiated with `degrees` set, potentially converts `dd` to radians and returns angle `dd`. The method only converts if we are working in degrees (`self.degrees` is set), in which case it is assumed that `dd` is passed in degrees. |
| [`set_swath`](stereoid.instrument.radar_model.ObsGeo.set_swath) | Sets the observation geometry for a set of ground range points with respect to the swath's near-range incident angle. |

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) → [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo)
- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) → [`ObsGeo`](stereoid.instrument.radar_model.ObsGeo)

## Called by

- [`stereoid.instrument.tops_model.TOPSAcquisitions.__init__`](stereoid.instrument.tops_model.TOPSAcquisitions) — A class to implement functionality related to extracting and mosaicing TOPS bursts.
- [`stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts`](stereoid.instrument.tops_model.TOPSAcquisitions.get_noisy_bursts) — Apply the TOPS radar noise model to every burst of a subswath.
- [`stereoid.oceans.tools.observation_tools.build_geometry`](stereoid.oceans.tools.observation_tools.build_geometry) — Build observation geometries for the two companions and Sentinel-1.

<details><summary>Show source</summary>

```python
class ObsGeo(object):
    def __init__(
        self,
        inc_m: float,
        inc_b: float,
        bist_ang: float,
        swth_geo: Optional[
            Union[geo.SingleSwathBistatic, BistaticRadarGeometry]
        ] = None,
        ascending: Optional[bool] = True,
        h_orb: Optional[float] = 693e3,
        degrees: Optional[bool] = False,
    ):
        """
        `ObsGeo` holds variables that relate to the observation geometry of a bistatic radar.

        It is typically initialised using a SingleSwath instance or a
        BistaticRadarGeometry instance. Altering the incidence angle of the
        observation geometry triggers recalculation and update of the bistatic
        angle and the incidence angle of the secondary radar.

        Parameters
        ----------
        inc_m: float
            Incident angle of the main satellite.
        inc_b: float
            Incident angle of the secondary satellite.
        bist_ang: float
            Bistatic angle between the two satellites.
        swth_geo: geo.SingleSwathBistatic or BistaticRadarGeometry (and subclasses)
            Object that describes the geometry of the swath (Default is None).
        ascending: boolean
            Whether the pass is ascending or descending (Default is True).
        h_orb: float
             Orbit height (Default value is 693e3 m).
        degrees: bool
            Sets whether the input arguments `inc_m`, `inc_b` and `bist_ang` are
            handled as angles in radians (default) or in degrees (Default value
            is False).
        """
        self.swth_geo = swth_geo
        self.ascending = ascending
        self.inc_b = inc_b
        self.bist_ang = bist_ang
        self._inc_m = inc_m
        self.h_orb = h_orb
        self.degrees = degrees

    def get_angles_at_index(self, key):
        """Return the observation angles at an array index.

        Parameters
        ----------
        key : sequence of int
            Index into the angle arrays, for example ``(i_az, i_grg)``.

        Returns
        -------
        ObsGeoAngles
            Named tuple of ``inc_m``, ``inc_b`` and ``bist_ang`` at ``key``.

        Angles stored as scalars are returned unchanged; only array-valued angles
        are indexed.
        """
        # fields of ObsGeoAngles are: inc_m, inc_b, bist_ang
        angles = (self.inc_m, self.inc_b, self.bist_ang)
        indexed_angles = []
        for angle in angles:
            try:
                indexed_angles.append(angle[tuple(key)])
            except TypeError:  # object is not subscriptable
                indexed_angles.append(angle) # index only properties that are arrays
        return ObsGeoAngles(*indexed_angles)

    @classmethod
    def from_swath_geo(cls, inc_m, swath_geo, ascending=True, degrees=False):
        if degrees:
            inc_m_r = np.radians(inc_m)
            inc_b = np.degrees(swath_geo.inc2slave_inc(inc_m_r, ascending=ascending))
            bist_ang = np.degrees(
                swath_geo.inc2bistatic_angle_az(inc_m_r, ascending=ascending)
            )
        else:
            inc_m_r = inc_m
            inc_b = swath_geo.inc2slave_inc(inc_m_r, ascending=ascending)
            bist_ang = swath_geo.inc2bistatic_angle_az(inc_m_r, ascending=ascending)

        return cls(inc_m, inc_b, bist_ang, swath_geo, ascending, degrees=degrees)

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

    def radians(self, dd):
        """
        Checks if the class is instantiated with `degrees` set, potentially
        converts `dd` to radians and returns angle `dd`.
        The method only converts if we are working in degrees (`self.degrees` is
        set), in which case it is assumed that `dd` is passed in degrees.

        Parameters
        ----------
        dd : float or ndarray
            The angle that is to be converted to radians (could potentially
            already be in radians).

        Returns
        -------
        float or ndarray
            `dd` in radians.
        """
        if self.degrees:
            return np.radians(dd)
        else:
            return dd

    def opdegrees(self, dd):
        """
        Optionally converts `dd` to degrees, depending on whether `self.degrees`
        is set.

        Parameters
        ----------
        dd : float or ndarray
            The angle that is to be converted.

        Returns
        -------
        float or ndarray
            `dd` potentially converted to degrees.
        """
        if self.degrees:
            return np.degrees(dd)
        else:
            return dd

    @property
    def inc_m(self):
        return self._inc_m

    @inc_m.setter
    def inc_m(self, inc_m):
        self._inc_m = inc_m
        if self.swth_geo is not None:
            inc_m_r = self.radians(inc_m)
            self.inc_b = self.opdegrees(
                self.swth_geo.inc2slave_inc(inc_m_r, ascending=self.ascending)
            )
            self.bist_ang = self.opdegrees(
                self.swth_geo.inc2bistatic_angle_az(inc_m_r, ascending=self.ascending)
            )

    def set_swath(self, inc_near, gr_v):
        """
        Sets the observation geometry for a set of ground range points with
        respect to the swath's near-range incident angle.

        The method computes the array of incidence angles that is defined by
        `inc_near` and the ground range vector `gr_v` and sets `inc_m` to this
        array. Setting `inc_m` calls the property's setter which recomputes
        `inc_b` and `bist_ang` to match the new main incidence angle.

        Parameters
        ----------
        inc_near: float
            incident angle at begin of swath
        gr_v: ndarray
            matrix of ground ranges, with zero at `inc_near`
        """
        qgeo = QuickRadarGeometry(self.h_orb, degrees=self.degrees)
        gr0 = qgeo.inc_to_gr(inc_near)
        self.gr = gr_v + gr0
        inc = qgeo.gr_to_inc(self.gr)
        dinc = inc_near - qgeo.gr_to_inc(gr0)  # To fix numerical errors
        self.inc_m = inc + dinc
```

</details>
