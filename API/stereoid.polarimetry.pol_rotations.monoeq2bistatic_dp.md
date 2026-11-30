[API](API) / [stereoid.polarimetry.pol_rotations](stereoid.polarimetry.pol_rotations)

*function* · **Workflows:** Forward model

```python
def monoeq2bistatic_dp(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, txpol='V', ascending=True, dphase_vv_r=None, dphase_hh_r=None, dphase_s=None, dphase_cp=None)
```

Defined in [`stereoid/polarimetry/pol_rotations.py`, line 185](https://github.com/open-dramas/stereoid/blob/master/stereoid/polarimetry/pol_rotations.py#L185)

Bistatic covariance from monostatic-equivalent NRCS, dual-pol approach.

#### Parameters

- **sigma_vv_r** (float or np.ndarray): regular (Bragg-like) NRCS for the equivalent monostatic case assuming VV polarization.
- **sigma_s** (float or np.ndarray): scalar (specular-like) NRCS for the equivalent monostatic case.
- **sigma_cp** (float or np.ndarray): cross-pol  NRCS for the equivalent monostatic case.
- **theta_i** (float or np.ndarray): Angle of incidence of transmitted signal, in radians
- **polgeo** (CompanionPolarizations): Instance of CompanionPolarizations, which contains all relevant geometry.
- **txpol** (string): This can be 'v' (default) or 'h' or 'H'.
- **ascending** (bool): True for ascending orbit.
- **dphase_vv_r, dphase_hh_r, dphase_s, dphase_cp** (optional): Not used by this approach.

#### Returns

- **np.ndarray**: The polarimetric covariance matrix of the received signal in I-O basis. The output will have dimensions consistent with sigma_r, sigma_vv_r and theta_i, with two dimensions added (2x2) for the covariance.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) → [`monoeq2bistatic_dp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_dp)

## Called by

- [`stereoid.polarimetry.pol_rotations.monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) — Bistatic covariance from monostatic-equivalent NRCS.

<details><summary>Show source</summary>

```python
def monoeq2bistatic_dp(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, txpol='V', ascending=True,
                       dphase_vv_r=None, dphase_hh_r=None, dphase_s=None, dphase_cp=None):
    """Bistatic covariance from monostatic-equivalent NRCS, dual-pol approach.

    Parameters
    ----------
    sigma_vv_r : float or np.ndarray
        regular (Bragg-like) NRCS for the equivalent monostatic case assuming VV polarization.
    sigma_s : float or np.ndarray
        scalar (specular-like) NRCS for the equivalent monostatic case.
    sigma_cp : float or np.ndarray
        cross-pol  NRCS for the equivalent monostatic case.
    theta_i : float or np.ndarray
        Angle of incidence of transmitted signal, in radians
    polgeo : CompanionPolarizations
        Instance of CompanionPolarizations, which contains all relevant geometry.
    txpol : string
        This can be 'v' (default) or 'h' or 'H'.
    ascending : bool
        True for ascending orbit.
    dphase_vv_r, dphase_hh_r, dphase_s, dphase_cp : optional
        Not used by this approach.

    Returns
    -------
    np.ndarray
        The polarimetric covariance matrix of the received signal in I-O basis.
        The output will have dimensions consistent with sigma_r, sigma_vv_r and
        theta_i, with two dimensions added (2x2) for the covariance.

    """

    # Amplitude reference for equivalent monostatic case
    theta_i_me = polgeo.inc2me_inc(theta_i, ascending=ascending)
    from drama.geo.bistatic_pol import elfouhaily
    (rot_ang_1, rot_ang_2, rot_ang_tot,
     Ps_KA_mono, Ps2, Ps_2nd_mono) = elfouhaily(np.pi/2, 0,
                                                theta_i_me, 0,
                                                theta_i_me)
    phi_p = polgeo.inc2PTProt(theta_i, ascending=ascending)
    phi_q = polgeo.inc2PRProt(theta_i, ascending=ascending)
    phi_IO = polgeo.inc2IOrot(theta_i, ascending=ascending)
    phi_p2 = polgeo.inc2Elfouhailiyrot(theta_i, order=2, txpol = txpol, ascending=ascending)
    scl_p2 = polgeo.inc2Elfouhailiynorm(theta_i, order=2, txpol = txpol, ascending=ascending)
    phi_p1 = polgeo.inc2Elfouhailiyrot(theta_i, order=1, txpol = txpol, ascending=ascending)
    # scl_p1 = polgeo.inc2Elfouhailiynorm(theta_i, order=1, txpol = txpol, ascending=ascending)
    p2IO = np.zeros(phi_p2.shape + (2,))
    p1IO = np.zeros(phi_p2.shape + (2,))
    if (txpol == 'v' or txpol == 'V'):
        dphi2 = phi_IO - phi_p2
        #print(dphi2)
        p2IO[..., 0] = np.sin(dphi2)
        p2IO[..., 1] = np.cos(dphi2)
        dphi1 = phi_IO - phi_p1
        p1IO[..., 0] = np.sin(dphi1)
        p1IO[..., 1] = np.cos(dphi1)
    else:
        dphi2 = phi_IO - phi_p2
        p2IO[..., 1] = - np.sin(dphi2)
        p2IO[..., 0] = np.cos(dphi2)
        dphi1 = phi_IO - phi_p1
        p1IO[..., 1] = - np.sin(dphi1)
        p1IO[..., 0] = np.cos(dphi1)
    # Add Bragg-like component
    sigma_norm_r = sigma_vv_r / (np.linalg.norm(Ps_2nd_mono, axis=-1)**2) * scl_p2**2
    cov_r_IO = np.einsum("...i,...j->...ij", p2IO, p2IO) * sigma_norm_r[..., np.newaxis, np.newaxis]
    # And specular component
    cov_s_IO = np.einsum("...i,...j->...ij", p1IO, p1IO) *  sigma_s[..., np.newaxis, np.newaxis]
    # cross
    p2IOx = np.zeros_like(p2IO)
    p2IOx[...,0] = p2IO[...,1]
    p2IOx[...,1] = - p2IO[...,0]
    cov_s_cp = np.einsum("...i,...j->...ij", p2IOx, p2IOx) *  sigma_cp[..., np.newaxis, np.newaxis]
    #cov_mM[...,0, 0] = sigma_norm_r * (2 - polgeo.inc2Elfouhailiynorm(inc, txpol='m'))
    # Cross-pol component. Assumptions
    # 1. cross-pol is uncorrelated from co-pol
    # 2. we assume, and this is wrong, that the two cross-pol scattering coeffients are the same, which is
    # true in the monostatic limit but must likely wrong in the bistatic case. For moderate bistatic geometries
    # the assumption should not be a dissaster, in particular considering that we operate dual-pol, so we never
    # really see the effect
    # 3. we assume that the scaling is like for Bragg; assuming that this is mostly ressonant scattering depolarized due to significant tilts
    #cov_mM[...,1:3, 1:3] =  sigma_cp
    return cov_r_IO + cov_s_IO + cov_s_cp
```

</details>
