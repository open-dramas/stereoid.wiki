[API](API) / [stereoid.oceans.forward_models.lut_tools](stereoid.oceans.forward_models.lut_tools)

*function* · **Workflows:** Inversion

```python
def mirror_lut_orbit(lut)
```

Defined in [`stereoid/oceans/forward_models/lut_tools.py`, line 130](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/forward_models/lut_tools.py#L130)

Convert a Cartesian LUT between ascending and descending geometry.

#### Parameters

- **lut** (xarray.Dataset): LUT from [`prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) with `w_u` (ground range) and `w_v` (azimuth) wind axes and a `sat` dimension with 'HA' and 'HB'.

#### Returns

- **xarray.Dataset**: LUT for the opposite orbit direction.

At a given S1 incidence, the companion geometry for one orbit direction is the azimuth mirror image of the other, with the companions exchanged: HA descending sees from the receiver incidence of HB ascending, with a bistatic angle of opposite sign (and vice versa). Mirroring the geometry and the wind together leaves the scattering unchanged, so `f_dsc(HA, u, v) = f_asc(HB, u, -v)`. The mirror is exact to within ~0.1 deg in the companion geometry. NRCS, Doppler, cutoff and MACS ratio are even under the mirror; the m-M cross-correlation `cov` is odd because the polarization rotation angle changes sign. S1 is monostatic and therefore unchanged.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) → [`mirror_lut_orbit`](stereoid.oceans.forward_models.lut_tools.mirror_lut_orbit)

## Called by

- [`stereoid.oceans.forward_models.lut_tools.prepare_lut`](stereoid.oceans.forward_models.lut_tools.prepare_lut) — Interpolate a polar wind GMF onto a Cartesian wind-vector grid.

<details><summary>Show source</summary>

```python
def mirror_lut_orbit(lut):
    """Convert a Cartesian LUT between ascending and descending geometry.

    Parameters
    ----------
    lut : xarray.Dataset
        LUT from ``prepare_lut`` with ``w_u`` (ground range) and ``w_v``
        (azimuth) wind axes and a ``sat`` dimension with 'HA' and 'HB'.

    Returns
    -------
    xarray.Dataset
        LUT for the opposite orbit direction.

    At a given S1 incidence, the companion geometry for one orbit direction is
    the azimuth mirror image of the other, with the companions exchanged:
    HA descending sees from the receiver incidence of HB ascending, with a
    bistatic angle of opposite sign (and vice versa). Mirroring the geometry
    and the wind together leaves the scattering unchanged, so
    ``f_dsc(HA, u, v) = f_asc(HB, u, -v)``. The mirror is exact to within
    ~0.1 deg in the companion geometry. NRCS, Doppler, cutoff and MACS ratio
    are even under the mirror; the m-M cross-correlation ``cov`` is odd
    because the polarization rotation angle changes sign. S1 is monostatic
    and therefore unchanged.
    """
    w_v = lut['w_v'].values
    if not np.allclose(w_v, -w_v[::-1]):
        raise ValueError('Mirroring the LUT requires a w_v grid symmetric about zero')

    # Mirror the azimuth wind component: f(u, v) -> f(u, -v)
    mirrored    = lut.isel(w_v=slice(None, None, -1)).assign_coords(w_v=w_v)

    # Exchange the companions
    sat_order   = lut['sat'].values
    swapped     = [{'HA': 'HB', 'HB': 'HA'}.get(str(s), str(s)) for s in sat_order]
    mirrored    = mirrored.assign_coords(sat=swapped).sel(sat=sat_order)

    # Variables that are odd under the azimuth mirror
    if 'cov' in mirrored:
        mirrored['cov'] = -mirrored['cov']

    # Keep S1 as is (monostatic, so unaffected by the orbit direction)
    companions  = lut['sat'].isin(['HA', 'HB'])
    out         = xr.Dataset({v: xr.where(companions, mirrored[v], lut[v]) for v in lut.data_vars})
    return out.transpose(*lut.dims)
```

</details>
