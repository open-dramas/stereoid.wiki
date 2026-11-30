[API](API) / [stereoid.oceans.waves.high_resolution_var](stereoid.oceans.waves.high_resolution_var)

*function* · **Workflows:** Forward model

```python
def Rascle2014_currents(S, k, phi, u_10, k_p, m_star=1.0, mtf_type='reduced')
```

Defined in [`stereoid/oceans/waves/high_resolution_var.py`, line 10](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/waves/high_resolution_var.py#L10)

Compute short-wave modulation transfer functions for current gradients.

#### Parameters

- **S** (numpy.ndarray): Reference elevation spectrum on the polar grid.
- **k** (numpy.ndarray): Radial wavenumber samples.
- **phi** (numpy.ndarray): Direction samples in radians.
- **u_10** (float): Reference wind speed in metres per second.
- **k_p** (float): Peak wavenumber of long wave spectrum (rad/m).
- **m_star** (float, default=1.0): Scaling parameter for the wave-action relaxation time.
- **mtf_type** ({'full', 'reduced'}, default='reduced'): Include both radial and directional derivatives, or only radial derivatives. The reduced form avoids the directional-wrap derivative.

#### Returns

- **tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray, numpy.ndarray]**: Transfer functions for eastward-current x/y modulation and northward-current x/y modulation, in that order.

The function applies the Rascle et al. current-modulation formulation to the reference wave-action spectrum.

## Call path

Shortest route from the workflow entry point to this function.

- **Forward model:** [`run_stereoid_fwd`](stereoid.oceans.run_scenario.run_stereoid_fwd) → [`backscatter_doppler`](stereoid.oceans.forward_models.backscatter_doppler_tools.backscatter_doppler) → [`compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) → [`Rascle2014_currents`](stereoid.oceans.waves.high_resolution_var.Rascle2014_currents)

## Calls

- [`stereoid.oceans.forward_models.RIM_constants.constants`](stereoid.oceans.forward_models.RIM_constants.constants) — Physical and empirical constants for the Kudryavtsev spectrum and RIM model.
- [`stereoid.oceans.waves.wave_spectra.tuning_param_wb`](stereoid.oceans.waves.wave_spectra.tuning_param_wb) — Return the tuning parameters of the Kudryavtsev short-wave spectrum.

## Called by

- [`stereoid.oceans.forward_models.spectrum_tools.compute_spec`](stereoid.oceans.forward_models.spectrum_tools.compute_spec) — Combine the local long- and short-wave contributions into a spectrum.

<details><summary>Show source</summary>

```python
def Rascle2014_currents( S, k, phi, u_10, k_p, m_star = 1.0, mtf_type='reduced'):
    """Compute short-wave modulation transfer functions for current gradients.

    Parameters
    ----------
    S : numpy.ndarray
        Reference elevation spectrum on the polar grid.
    k : numpy.ndarray
        Radial wavenumber samples.
    phi : numpy.ndarray
        Direction samples in radians.
    u_10 : float
        Reference wind speed in metres per second.
    k_p : float
        Peak wavenumber of long wave spectrum (rad/m).
    m_star : float, default=1.0
        Scaling parameter for the wave-action relaxation time.
    mtf_type : {'full', 'reduced'}, default='reduced'
        Include both radial and directional derivatives, or only radial
        derivatives. The reduced form avoids the directional-wrap derivative.

    Returns
    -------
    tuple[numpy.ndarray, numpy.ndarray, numpy.ndarray, numpy.ndarray]
        Transfer functions for eastward-current x/y modulation and
        northward-current x/y modulation, in that order.

    The function applies the Rascle et al. current-modulation formulation to
    the reference wave-action spectrum.
    """

    # k and phi matrices
    dk = np.gradient(k)
    dphi = (phi[1] - phi[0]) * np.ones(len(phi))
    k, phi = np.meshgrid(k, phi)
    dk, dphi = np.meshgrid(dk, dphi)

    # angular velocity and group velocity
    omega=np.where( k > 0, np.sqrt( co.g * k + co.gamma * k ** 3 / co.rho_w ), 0)
    C = np.where( k > 0, np.sqrt( co.g / k + co.gamma * k / co.rho_w ), 0 )  # phase speed

    # curvature spectrum
    k_lim=0
    N = np.where( k > k_lim, omega * k ** -1 * S, 0 )

    # some parameters for relaxation time (non-equilibrium and equilibrium)
    u_star = u_10 * np.sqrt( (0.8 + 0.065 * u_10) * 1e-3 )
    #C_b=0.03 # FIXME: should be consistent with the wave spectra
    alpha, n, C_b = wave_spectra.tuning_param_wb( u_star, C, k )
    
    beta_0 = C_b * (u_star / C) ** 2  # Kudry2005, eq. 17
    # tau = np.minimum(m_star/(2*C_b)*(u_star/C)**-2,1/beta_0) # Kudry et al. (2012) below equation 1
    
    # PC: C_b and beta_0 have a zero crossing near k_p causing tau to explode 
    # Floor the (dimensionless) relaxation rate so tau stays finite and positive
    # where C_b crosses zero (not from the paper; see Kudry2005 eq. 39-40)
    # This happens in the regime where this model isnt valid anymore anyways
    rate_min = 1e-4
    rate = np.maximum(np.maximum(2 * beta_0 / m_star, beta_0), rate_min)
    tau = np.where(k > 0, 1 / rate, 0)
    
    # derivative of the wave action spectrum
    # this limit doesn't really matter, we override this anyway
    k_lim = k_p*1.0
    dN_k = np.gradient( N, axis = 1 )
    dN_phi = np.gradient( N, axis = 0 )
    m_k=k/N*dN_k/dk
    m_phi = 1/N*dN_phi/dphi

    # this is based on Rascle2014, eq. 3
    shp = k.shape
    Tux = np.zeros( (shp[ 0 ], shp[ 1 ] ) )
    Tvx = np.zeros( (shp[ 0 ], shp[ 1 ] ) )
    Tuy = np.zeros( (shp[ 0 ], shp[ 1 ] ) )
    Tvy = np.zeros( (shp[ 0 ], shp[ 1 ] ) )
    # compute T for kx,ky
    I = k > k_lim
    if mtf_type == 'full':
        Tux[ I ] = tau[ I ] * N[I] * ( np.cos(phi[I])**2 * m_k[I] - np.cos(phi[I])*np.sin(phi[I])*m_phi[I] )
        Tvx[ I ] = tau[ I ] * N[I] * ( np.cos(phi[I])*np.sin(phi[I]) * m_k[I] + np.cos(phi[I])**2*m_phi[I] )
        Tuy[ I ] = tau[ I ] * N[I] * ( np.cos(phi[I])*np.sin(phi[I]) * m_k[I] - np.sin(phi[I])**2*m_phi[I] )
        Tvy[ I ] = tau[ I ] * N[I] * ( np.sin(phi[I])**2 * m_k[I] + np.cos(phi[I])*np.sin(phi[I])*m_phi[I] )
    else:
        Tux[I] = tau[I] * N[I] * (np.cos(phi[I]) ** 2 * m_k[I] )
        Tvx[I] = tau[I] * N[I] * (np.cos(phi[I]) * np.sin(phi[I]) * m_k[I] )
        Tuy[I] = tau[I] * N[I] * (np.cos(phi[I]) * np.sin(phi[I]) * m_k[I] )
        Tvy[I] = tau[I] * N[I] * (np.sin(phi[I]) ** 2 * m_k[I] )

    # for the x-y axis
    # FIXME: check if this is okay
    Tux[ np.logical_or(np.isinf(np.absolute(Tux)), np.isnan(Tux)) ] = 0
    Tvx[ np.logical_or(np.isinf(np.absolute(Tvx)), np.isnan(Tvx)) ] = 0
    Tuy[ np.logical_or(np.isinf(np.absolute(Tuy)), np.isnan(Tuy)) ] = 0
    Tvy[ np.logical_or(np.isinf(np.absolute(Tvy)), np.isnan(Tvy)) ] = 0

    # in this form it gives the impulse response of the wave action
    # they have to be multiplied by dudx, dvdx, dudy, dvdy to get the local anomaly N'
    return Tux, Tvx, Tuy, Tvy
```

</details>
