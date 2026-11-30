[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def pol_decomposition_nrcs(nrcs, cov, inc, par, rho_a=1.0, rho_b=1.0, f_a=1.0, f_b=1.0)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 773](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L773)

Decompose companion NRCS into Bragg, scalar and cross-polar components.

#### Parameters

- **nrcs** (numpy.ndarray): Observed NRCS on `(az, grg, sat, pol)`.
- **cov** (numpy.ndarray): Cross-correlation between receive channels on `(az, grg, sat)`.
- **inc** (numpy.ndarray): Incidence angle in radians.
- **par** (drama.io.cfg.ConfigFile): Settings providing `mission_config_file`, `dau` and `ascending`.
- **rho_a, rho_b** (float, default=1.0): Correlation coefficient of the Bragg term for companions A and B.
- **f_a, f_b** (float, default=1.0): Additional scaling of the Bragg polarization ratio for each companion.

#### Returns

- **nrcs_MM_r** (numpy.ndarray): Regular (Bragg) component, last axis `(HA, HB)`.
- **nrcs_s** (numpy.ndarray): Scalar (non-Bragg) component.
- **nrcs_Mm** (numpy.ndarray): Cross-polar component.

For each companion a 3x3 linear system relating the components to the two NRCS channels and their cross-correlation is built from the polarization rotation angle and solved by non-negative least squares. Pixels with any negative component are set to NaN.

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) → [`pol_decomposition_nrcs`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs)

## Calls

- [`stereoid.oceans.inversion.retrieval_tools._nnls_3x3`](stereoid.oceans.inversion.retrieval_tools._nnls_3x3) — Solve independent 3-by-3 least-squares systems with x &gt;= 1e-4. This thing prevents the NRCS decomposition from coming up with negative solutions

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) — Find per-pixel wind and inverse wave age by minimizing GMF residuals.

<details><summary>Show source</summary>

```python
def pol_decomposition_nrcs(nrcs, cov, inc, par, rho_a=1.0, rho_b=1.0, f_a=1.0, f_b=1.0):
    """Decompose companion NRCS into Bragg, scalar and cross-polar components.

    Parameters
    ----------
    nrcs : numpy.ndarray
        Observed NRCS on ``(az, grg, sat, pol)``.
    cov : numpy.ndarray
        Cross-correlation between receive channels on ``(az, grg, sat)``.
    inc : numpy.ndarray
        Incidence angle in radians.
    par : drama.io.cfg.ConfigFile
        Settings providing ``mission_config_file``, ``dau`` and ``ascending``.
    rho_a, rho_b : float, default=1.0
        Correlation coefficient of the Bragg term for companions A and B.
    f_a, f_b : float, default=1.0
        Additional scaling of the Bragg polarization ratio for each companion.

    Returns
    -------
    nrcs_MM_r : numpy.ndarray
        Regular (Bragg) component, last axis ``(HA, HB)``.
    nrcs_s : numpy.ndarray
        Scalar (non-Bragg) component.
    nrcs_Mm : numpy.ndarray
        Cross-polar component.

    For each companion a 3x3 linear system relating the components to the two
    NRCS channels and their cross-correlation is built from the polarization
    rotation angle and solved by non-negative least squares. Pixels with any
    negative component are set to NaN.
    """
    mission_cfg     = getattr(par,'mission_config_file')
    dau             = getattr(par,'dau')
    polgeo_a        = CompanionPolarizations(mission_cfg, -dau/7.4e3)
    polgeo_b        = CompanionPolarizations(mission_cfg, dau/7.4e3)
    
    # Rotation angles
    ascending       = getattr(par,'ascending')
    phi_p_a         = polgeo_a.inc2PTProt(inc, ascending=ascending)
    phi_p_b         = polgeo_b.inc2PTProt(inc, ascending=ascending)
    
    # Input NRCS and cross-correlation products
    nrcs_Vm_a       = nrcs[...,1,0]
    nrcs_VM_a       = nrcs[...,1,1]
    nrcs_Vm_b       = nrcs[...,2,0]
    nrcs_VM_b       = nrcs[...,2,1]
    X_a             = cov[...,1]
    X_b             = cov[...,2]
    
    # Decomposition into scalar and regular components
    # k is sometimes called 'f'. Using 'k' to be consistent with wave-dop estimation 
    # and avoid confusion with 'frequency'
    f_r_a           = (polgeo_a.inc2Elfouhailiynorm(inc, txpol='m', ascending=ascending)**2) / (polgeo_a.inc2Elfouhailiynorm(inc, txpol='M', ascending=ascending)**2) * f_a
    A_a             = np.zeros(inc.shape+(3,3))
    A_a[...,0,0]    = np.sin(phi_p_a)**2 * f_r_a
    A_a[...,0,1]    = np.sin(phi_p_a)**2
    A_a[...,0,2]    = np.cos(phi_p_a)**2
    A_a[...,1,0]    = np.cos(phi_p_a)**2
    A_a[...,1,1]    = np.cos(phi_p_a)**2
    A_a[...,2,0]    = rho_a * np.sqrt(f_r_a) * np.sin(phi_p_a) * np.cos(phi_p_a)
    A_a[...,2,1]    = np.sin(phi_p_a) * np.cos(phi_p_a)
    
    f_r_b           = (polgeo_b.inc2Elfouhailiynorm(inc, txpol='m', ascending=ascending)**2) / (polgeo_b.inc2Elfouhailiynorm(inc, txpol='M', ascending=ascending)**2) * f_b
    A_b             = np.zeros(inc.shape+(3,3))
    A_b[...,0,0]    = np.sin(phi_p_b)**2 * f_r_b
    A_b[...,0,1]    = np.sin(phi_p_b)**2
    A_b[...,0,2]    = np.cos(phi_p_b)**2
    A_b[...,1,0]    = np.cos(phi_p_b)**2
    A_b[...,1,1]    = np.cos(phi_p_b)**2
    A_b[...,2,0]    = rho_b * np.sqrt(f_r_b) * np.sin(phi_p_b) * np.cos(phi_p_b)
    A_b[...,2,1]    = np.sin(phi_p_b) * np.cos(phi_p_b)
    
    # Solve
    B_a             = np.stack([nrcs_Vm_a, nrcs_VM_a, X_a], axis=-1)
    x_hat           = _nnls_3x3(A_a, B_a)
    nrcs_MM_r_a     = x_hat[...,0]
    nrcs_s_a        = x_hat[...,1]
    nrcs_Mm_a       = x_hat[...,2]

    B_b             = np.stack([nrcs_Vm_b, nrcs_VM_b, X_b], axis=-1)
    x_hat           = _nnls_3x3(A_b, B_b)
    nrcs_MM_r_b     = x_hat[...,0]
    nrcs_s_b        = x_hat[...,1]
    nrcs_Mm_b       = x_hat[...,2]
    
    # Bragg, scalar and cross-pol components
    nrcs_MM_r       = np.stack([nrcs_MM_r_a, nrcs_MM_r_b], axis=-1)
    nrcs_s          = np.stack([nrcs_s_a, nrcs_s_b], axis=-1)
    nrcs_Mm         = np.stack([nrcs_Mm_a, nrcs_Mm_b], axis=-1)
    
    # Remove invalid results
    valid           = ((nrcs_MM_r >= 0) & (nrcs_s >= 0) & (nrcs_Mm >= 0))
    nrcs_MM_r       = np.where(valid, nrcs_MM_r, np.nan)
    nrcs_s          = np.where(valid, nrcs_s, np.nan)
    nrcs_Mm         = np.where(valid, nrcs_Mm, np.nan)
    
    return nrcs_MM_r, nrcs_s, nrcs_Mm
```

</details>
