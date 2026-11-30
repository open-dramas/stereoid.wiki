[API](API) / [stereoid.polarimetry.pol_rotations](stereoid.polarimetry.pol_rotations)

*function* · **Workflows:** Forward model

```python
def monoeq2bistatic(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, sigma_hh_r=None, txpol='V', ascending=True, method='fp', rxpol='IO', dphase_vv_r=None, dphase_hh_r=None, dphase_s=None, dphase_cp=None)
```

Defined in [`stereoid/polarimetry/pol_rotations.py`, line 270](https://github.com/open-dramas/stereoid/blob/master/stereoid/polarimetry/pol_rotations.py#L270)

Bistatic covariance from monostatic-equivalent NRCS.

#### Parameters

- **sigma_vv_r** (float or np.ndarray): regular (Bragg-like) NRCS for the equivalent monostatic case assuming VV polarization.
- **sigma_s** (float or np.ndarray): scalar (specular-like) NRCS for the equivalent monostatic case.
- **sigma_cp** (float or np.ndarray): cross-pol  NRCS for the equivalent monostatic case.
- **theta_i** (float or np.ndarray): Angle of incidence of transmitted signal, in radians
- **polgeo** (CompanionPolarizations): Instance of CompanionPolarizations, which contains all relevant geometry.
- **sigma_hh_r** (float or np.ndarray): optional and delicate (Bragg-like) NRCS for the equivalent monostatic case assuming HH polarization.
- **txpol** (string): This can be 'v' (default). 'h' or 'H', or anything else, which will be interpreted as full-pol.
- **ascending** (bool): True for ascending orbit.
- **method**: string "dp" for dual-pol approach, which should be quicker, "fp" (default) for full-pol approach. fp is forced if tx pol is neither 'h' nor 'v'
- **rxpol** (string): Receive basis: 'mM' for the minor-major basis, anything else for the in-plane/out-of-plane (IO) basis.
- **dphase_vv_r** (float or np.ndarray, optional): Doppler phase of the regular (Bragg-like) NRCS for the equivalent monostatic case
- **dphase_hh_r** (float or np.ndarray, optional): Doppler phase of the regular (Bragg-like) NRCS for the equivalent monostatic case
- **dphase_s** (float or np.ndarray, optional): Doppler phase of the scalar (specular-like) NRCS for the equivalent monostatic case
- **dphase_cp** (float or np.ndarray, optional): Doppler phase of the cross-pol  NRCS for the equivalent monostatic case

#### Returns

- **np.ndarray**: The polarimetric covariance matrix of the received signal in I-O basis. The output will have dimensions consistent with sigma_r, sigma_vv_r and theta_i, with two dimensions added (2x2 or 4x4) for the covariance.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic)

## Calls

- [`stereoid.polarimetry.pol_rotations.monoeq2bistatic_dp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_dp) — Bistatic covariance from monostatic-equivalent NRCS, dual-pol approach.
- [`stereoid.polarimetry.pol_rotations.monoeq2bistatic_fp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_fp) — Bistatic covariance from monostatic-equivalent NRCS, full-pol approach.

## Called by

- [`stereoid.oceans.forward_models.SAR_spectra.func_spectrum`](stereoid.oceans.forward_models.SAR_spectra.func_spectrum) — Simulate SAR co- and cross-spectra for one bistatic companion.
- [`stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) — Simulate polarimetric bistatic backscatter, covariance, and Doppler.

<details><summary>Show source</summary>

```python
def monoeq2bistatic(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, sigma_hh_r=None, txpol='V', ascending=True, method='fp', rxpol='IO',
                    dphase_vv_r=None, dphase_hh_r=None, dphase_s=None, dphase_cp=None):
    """Bistatic covariance from monostatic-equivalent NRCS.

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
    sigma_hh_r : float or np.ndarray
        optional and delicate (Bragg-like) NRCS for the equivalent monostatic case assuming HH polarization.
    txpol : string
        This can be 'v' (default). 'h' or 'H', or anything else, which will be interpreted
        as full-pol.
    ascending : bool
        True for ascending orbit.
    method: string
      "dp" for dual-pol approach, which should be quicker, "fp" (default) for full-pol
      approach. fp is forced if tx pol is neither 'h' nor 'v'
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
    if not (txpol in ['v', 'V', 'h', "H"]):
        method = 'fp'
    if method in ['fp', 'FP']:
        return monoeq2bistatic_fp(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, sigma_hh_r, txpol, ascending, rxpol,
                                  dphase_vv_r, dphase_hh_r, dphase_s, dphase_cp)
    
    else:
        return monoeq2bistatic_dp(sigma_vv_r, sigma_s, sigma_cp, theta_i, polgeo, txpol, ascending,
                                  dphase_vv_r, dphase_hh_r, dphase_s, dphase_cp)
```

</details>
