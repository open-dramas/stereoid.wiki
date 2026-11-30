[API](API) / [stereoid.polarimetry.pol_rotations](stereoid.polarimetry.pol_rotations)

*function* · **Workflows:** Forward model

```python
def monoeq2bistatic_fp(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, sigma_hh_r=None, txpol='V', ascending=True, rxpol='IO', dphase_vv_r=None, dphase_hh_r=None, dphase_s=None, dphase_cp=None)
```

Defined in [`stereoid/polarimetry/pol_rotations.py`, line 50](https://github.com/open-dramas/stereoid/blob/master/stereoid/polarimetry/pol_rotations.py#L50)

Bistatic covariance from monostatic-equivalent NRCS, full-pol approach.

#### Parameters

- **sigma_vv_r** (float or np.ndarray): regular (Bragg-like) NRCS for the equivalent monostatic case assuming VV polarization.
- **sigma_s** (float or np.ndarray): scalar (specular-like) NRCS for the equivalent monostatic case.
- **sigma_cp** (float or np.ndarray): cross-pol  NRCS for the equivalent monostatic case.
- **theta_i** (float or np.ndarray): Angle of incidence of transmitted signal, in radians
- **polgeo** (CompanionPolarizations): Instance of CompanionPolarizations, which contains all relevant geometry.
- **sigma_hh_r** (float or np.ndarray, optional): regular (Bragg-like) NRCS assuming HH polarization. Defaults to sigma_vv_r.
- **txpol** (string): This can be 'v' (default). 'h' or 'H', or anything else, which will be interpreted as full-pol.
- **ascending** (bool): True for ascending orbit.
- **rxpol** (string): Receive basis: 'mM' for the minor-major basis, anything else for the in-plane/out-of-plane (IO) basis.
- **dphase_vv_r** (float or np.ndarray, optional): Doppler phase of the regular (Bragg-like) NRCS for the equivalent monostatic case
- **dphase_hh_r** (float or np.ndarray, optional): Doppler phase of the regular (Bragg-like) NRCS for the equivalent monostatic case
- **dphase_s** (float or np.ndarray, optional): Doppler phase of the scalar (specular-like) NRCS for the equivalent monostatic case
- **dphase_cp** (float or np.ndarray, optional): Doppler phase of the cross-pol  NRCS for the equivalent monostatic case

#### Returns

- **np.ndarray**: The polarimetric covariance matrix of the received signal in I-O basis. The output will have dimensions consistent with sigma_r, sigma_vv_r and theta_i, with two dimensions added (2x2 or 4x4) for the covariance.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) → [`monoeq2bistatic_fp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_fp)

## Calls

- [`stereoid.polarimetry.pol_rotations.fullpol_rotation_matrix`](stereoid.polarimetry.pol_rotations.fullpol_rotation_matrix) — Comptes rotation matrix to change pol covariance matrix from one basis into another.

## Called by

- [`stereoid.polarimetry.pol_rotations.monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) — Bistatic covariance from monostatic-equivalent NRCS.

<details><summary>Show source</summary>

```python
def monoeq2bistatic_fp(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, sigma_hh_r=None, txpol='V', ascending=True, rxpol='IO',
                       dphase_vv_r=None, dphase_hh_r=None, dphase_s=None, dphase_cp=None):
    """Bistatic covariance from monostatic-equivalent NRCS, full-pol approach.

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
    sigma_hh_r : float or np.ndarray, optional
        regular (Bragg-like) NRCS assuming HH polarization. Defaults to sigma_vv_r.
    txpol : string
        This can be 'v' (default). 'h' or 'H', or anything else, which will be interpreted
        as full-pol.
    ascending : bool
        True for ascending orbit.
    rxpol : string
        Receive basis: 'mM' for the minor-major basis, anything else for the
        in-plane/out-of-plane (IO) basis.
    dphase_vv_r : float or np.ndarray, optional
        Doppler phase of the regular (Bragg-like) NRCS for the equivalent monostatic case
    dphase_hh_r : float or np.ndarray, optional
        Doppler phase of the regular (Bragg-like) NRCS for the equivalent monostatic case
    dphase_s : float or np.ndarray, optional
        Doppler phase of the scalar (specular-like) NRCS for the equivalent monostatic case
    dphase_cp : float or np.ndarray, optional
        Doppler phase of the cross-pol  NRCS for the equivalent monostatic case

    Returns
    -------
    np.ndarray
        The polarimetric covariance matrix of the received signal in I-O basis.
        The output will have dimensions consistent with sigma_r, sigma_vv_r and
        theta_i, with two dimensions added (2x2 or 4x4) for the covariance.

    """

    # Amplitude reference for equivalent monostatic case
    theta_i_me = polgeo.inc2me_inc(theta_i, ascending=ascending)
    
    (rot_ang_1, rot_ang_2, rot_ang_tot, Ps_KA_mono, Ps2, Ps_2nd_mono) = elfouhaily(
        np.pi/2, 
        0,
        theta_i_me, 
        0,
        theta_i_me)
    
    phi_p = polgeo.inc2PTProt(theta_i, ascending=ascending)
    phi_q = polgeo.inc2PRProt(theta_i, ascending=ascending)
    
    if rxpol == 'mM':
        r_fp = fullpol_rotation_matrix(-phi_p, 0)
    else:
        phi_IO = polgeo.inc2IOrot(theta_i, ascending=ascending)
        r_fp = fullpol_rotation_matrix(-phi_p, -(phi_q - phi_IO))
    
    if not dphase_vv_r is None:
        complexcov = True
        # cov_mM = np.zeros(sigma_vv_r.shape + (4,4), dtype=complex)
        cov_mM = np.zeros(dphase_vv_r.shape + (4,4), dtype=complex)
    else:
        complexcov = False
        cov_mM = np.zeros(sigma_vv_r.shape + (4,4))
    
    # Add Bragg-like component
    sigma_norm_vv_r = sigma_vv_r / (np.linalg.norm(Ps_2nd_mono, axis=-1)**2)
    if sigma_hh_r is None:
        sigma_norm_hh_r = sigma_norm_vv_r
    else:
        # This is conceptually wrong and will only work if the user knows what he/she is doing
        # it is intended to for Doppler computations.
        sigma_norm_hh_r = sigma_hh_r / (np.linalg.norm(Ps_2nd_mono, axis=-1)**2)
    
    # We assume that either all phases are given or none
    if dphase_hh_r is None:
        cov_mM[...,0, 0] = sigma_norm_hh_r * (polgeo.inc2Elfouhailiynorm(theta_i, txpol='m', ascending=ascending)**2)
        cov_mM[...,3, 3] = sigma_norm_vv_r * (polgeo.inc2Elfouhailiynorm(theta_i, txpol='M', ascending=ascending)**2)
        # Here we assume full correlation
        cov_mM[...,0, 3] = np.sqrt(cov_mM[...,0, 0] * cov_mM[...,3, 3])
        cov_mM[...,3, 0] = cov_mM[...,0, 3]
        # Add scalar component
        cov_mM[...,0, 0] += sigma_s
        cov_mM[...,3, 3] += sigma_s
        # Here we assume full correlation
        cov_mM[...,0, 3] += sigma_s
        cov_mM[...,3, 0] += sigma_s
        #cov_mM[...,0, 0] = sigma_norm_r * (2 - polgeo.inc2Elfouhailiynorm(inc, txpol='m'))
        # Cross-pol component. Assumptions
        # 1. cross-pol is uncorrelated from co-pol
        # 2. we assume, and this is wrong, that the two cross-pol scattering coeffients are the same, which is
        # true in the monostatic limit but must likely wrong in the bistatic case. For moderate bistatic geometries
        # the assumption should not be a dissaster, in particular considering that we operate dual-pol, so we never
        # really see the effect
        # 3. In the monostatic case sigma_hv = sigma_vh, which means that the magnitude of the cross-pol is
        # independent of the incidence polarization, event though the second order scattering isn't.
        cov_mM[...,1, 1] =  1.1*sigma_cp#[..., np.newaxis, np.newaxis]
        cov_mM[...,2, 2] =  sigma_cp#[..., np.newaxis, np.newaxis]
        cov_mM[...,1, 2] =  np.sqrt(1.1) * sigma_cp#[..., np.newaxis, np.newaxis]
        cov_mM[...,2, 1] =  np.sqrt(1.1) * sigma_cp
    else:
        cov_mM[...,0, 0] = sigma_norm_hh_r * (polgeo.inc2Elfouhailiynorm(theta_i, txpol='m', ascending=ascending)**2) * np.exp(1j * dphase_hh_r)
        cov_mM[...,3, 3] = sigma_norm_vv_r * (polgeo.inc2Elfouhailiynorm(theta_i, txpol='M', ascending=ascending)**2) * np.exp(1j * dphase_vv_r)
        # Here we assume full correlation
        cov_mM[...,0, 3] = np.sqrt(cov_mM[...,0, 0] * cov_mM[...,3, 3]) * np.exp(1j * dphase_hh_r)
        cov_mM[...,3, 0] = cov_mM[...,0, 3] * np.exp(1j * dphase_vv_r)
        # Add scalar component
        cov_mM[...,0, 0] += sigma_s * np.exp(1j * dphase_s)
        cov_mM[...,3, 3] += sigma_s * np.exp(1j * dphase_s)
        # Here we assume full correlation
        cov_mM[...,0, 3] += sigma_s * np.exp(1j * dphase_s)
        cov_mM[...,3, 0] += sigma_s * np.exp(1j * dphase_s)
        # Now, like before
        cov_mM[...,1, 1] =  1.1*sigma_cp * np.exp(1j * dphase_cp)
        cov_mM[...,2, 2] =  sigma_cp * np.exp(1j * dphase_cp)
        cov_mM[...,1, 2] =  np.sqrt(1.1) * sigma_cp * np.exp(1j * dphase_cp)
        cov_mM[...,2, 1] =  np.sqrt(1.1) * sigma_cp * np.exp(1j * dphase_cp)
    # Now we rotate from minor-mayor basis to HV-IO
    aux = np.einsum("...ij,...jk->...ik", r_fp, cov_mM)
    cov_HV2IO = np.einsum("...ij,...kj->...ik", aux, r_fp)
    if (txpol == 'V' or txpol == 'v'):
        return cov_HV2IO[..., 1::2, 1::2]
    elif (txpol == 'H' or txpol == 'h'):
        return cov_HV2IO[..., 0::2, 0::2]
    else:
        # Full pol
        return cov_HV2IO
```

</details>
