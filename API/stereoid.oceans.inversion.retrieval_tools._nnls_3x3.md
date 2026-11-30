[API](API) / [stereoid.oceans.inversion.retrieval_tools](stereoid.oceans.inversion.retrieval_tools)

*function* · **Workflows:** Inversion

```python
def _nnls_3x3(matrix, values)
```

Defined in [`stereoid/oceans/inversion/retrieval_tools.py`, line 1049](https://github.com/open-dramas/stereoid/blob/master/stereoid/oceans/inversion/retrieval_tools.py#L1049)

Solve independent 3-by-3 least-squares systems with x &gt;= 1e-4. This thing prevents the NRCS decomposition from coming up with negative solutions

## Call path

Shortest route from the workflow entry point to this function.

- **Inversion:** [`run_inversion`](stereoid.oceans.run_scenario.run_inversion) → [`retrieve_wind`](stereoid.oceans.inversion.retrieval_tools.retrieve_wind) → [`retrieval_3`](stereoid.oceans.inversion.retrieval_tools.retrieval_3) → [`pol_decomposition_nrcs`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs) → [`_nnls_3x3`](stereoid.oceans.inversion.retrieval_tools._nnls_3x3)

## Called by

- [`stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs`](stereoid.oceans.inversion.retrieval_tools.pol_decomposition_nrcs) — Decompose companion NRCS into Bragg, scalar and cross-polar components.

<details><summary>Show source</summary>

```python
def _nnls_3x3(matrix, values):
    """Solve independent 3-by-3 least-squares systems with x >= 1e-4.
    This thing prevents the NRCS decomposition from coming up with negative solutions
    """
    minimum = 1e-4 #-40 dB
    matrix = np.asarray(matrix)
    values = np.asarray(values)
    original_shape = np.broadcast_shapes(matrix.shape[:-2], values.shape[:-1])
    matrix = np.broadcast_to(matrix, original_shape + (3, 3)).reshape(-1, 3, 3)
    values = np.broadcast_to(values, original_shape + (3,)).reshape(-1, 3)
    minimum_solution = np.full_like(values, minimum, dtype=np.result_type(matrix, values, float))
    shifted_values = values - np.einsum('nij,nj->ni', matrix, minimum_solution)
    solution = np.zeros_like(values, dtype=np.result_type(matrix, values, float))
    best_residual = np.full(values.shape[0], np.inf, dtype=solution.dtype)

    for active in ((), (0,), (1,), (2,), (0, 1), (0, 2), (1, 2), (0, 1, 2)):
        candidate = np.zeros_like(solution)
        if active:
            columns = np.array(active)
            active_matrix = matrix[:, :, columns]
            gram = np.einsum('nki,nkj->nij', active_matrix, active_matrix)
            rhs = np.einsum('nki,nk->ni', active_matrix, shifted_values)
            if len(active) == 1:
                active_solution = rhs / gram[:, 0, 0, None]
            else:
                active_solution = np.linalg.solve(gram, rhs[..., None])[..., 0]
            feasible = np.all(active_solution >= 0, axis=1)
            candidate[:, columns] = np.maximum(active_solution, 0.0)
        else:
            feasible = np.ones(values.shape[0], dtype=bool)

        candidate += minimum_solution
        residual = np.sum((np.einsum('nij,nj->ni', matrix, candidate) - values) ** 2, axis=1)
        update = feasible & (residual < best_residual)
        solution[update] = candidate[update]
        best_residual[update] = residual[update]

    invalid = ~np.isfinite(best_residual)
    solution[invalid] = np.nan
    return solution.reshape(original_shape + (3,))
```

</details>
