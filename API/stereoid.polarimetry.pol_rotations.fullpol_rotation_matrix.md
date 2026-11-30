[API](API) / [stereoid.polarimetry.pol_rotations](stereoid.polarimetry.pol_rotations)

*function* · **Workflows:** Forward model

```python
def fullpol_rotation_matrix(dphi_p, dphi_q)
```

Defined in [`stereoid/polarimetry/pol_rotations.py`, line 12](https://github.com/open-dramas/stereoid/blob/master/stereoid/polarimetry/pol_rotations.py#L12)

Comptes rotation matrix to change pol covariance matrix from one basis into another.

#### Parameters

- **dphi_p** (float or np.array): Relative rotation of target transmit pol basis respect to source.
- **dphi_q** (float or np.array): Relative rotation of target receive pol basis respect to source..

#### Returns

- **nd.array**: Description of returned object.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`monoeq2bistatic`](stereoid.polarimetry.pol_rotations.monoeq2bistatic) → [`monoeq2bistatic_fp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_fp) → [`fullpol_rotation_matrix`](stereoid.polarimetry.pol_rotations.fullpol_rotation_matrix)

## Called by

- [`stereoid.polarimetry.pol_rotations.monoeq2bistatic_fp`](stereoid.polarimetry.pol_rotations.monoeq2bistatic_fp) — Bistatic covariance from monostatic-equivalent NRCS, full-pol approach.

<details><summary>Show source</summary>

```python
def fullpol_rotation_matrix(dphi_p, dphi_q):
    """Comptes rotation matrix to change pol covariance matrix from one basis into
    another.

    Parameters
    ----------
    dphi_p : float or np.array
        Relative rotation of target transmit pol basis respect to source.
    dphi_q : float or np.array
        Relative rotation of target receive pol basis respect to source..

    Returns
    -------
    nd.array
        Description of returned object.

    """
    if not type(dphi_p) is np.ndarray:
        dphi_p = np.array(dphi_p)
    if not type(dphi_q) is np.ndarray:
        dphi_q = np.array(dphi_q)
    rp = np.zeros(dphi_p.shape + (2,2))
    rp[..., 0, 0] = np.cos(dphi_p)
    rp[..., 1, 1] = np.cos(dphi_p)
    rp[..., 0, 1] = np.sin(dphi_p)
    rp[..., 1, 0] = -np.sin(dphi_p)
    rq = np.zeros(dphi_q.shape + (2,2))
    rq[..., 0, 0] = np.cos(dphi_q)
    rq[..., 1, 1] = np.cos(dphi_q)
    rq[..., 0, 1] = np.sin(dphi_q)
    rq[..., 1, 0] = -np.sin(dphi_q)
    r_fp = np.zeros(dphi_q.shape + (4,4))
    r_fp[...,0:2, 0:2] = rq[..., 0, 0, np.newaxis, np.newaxis] * rp
    r_fp[...,0:2, 2:4] = rq[..., 0, 1, np.newaxis, np.newaxis] * rp
    r_fp[...,2:4, 0:2] = rq[..., 1, 0, np.newaxis, np.newaxis] * rp
    r_fp[...,2:4, 2:4] = rq[..., 1, 1, np.newaxis, np.newaxis] * rp
    return r_fp
```

</details>
