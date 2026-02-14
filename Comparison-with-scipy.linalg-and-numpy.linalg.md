## Basics

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| inv | inv | inv |
| solve | solve | solve |
| solve_banded | | solve_banded |
| solveh_banded | | solveh_banded |
| solve_circulant | | |
| solve_triangular | | solve_triangular |
| solve_toeplitz | | |
| matmul_toeplitz | | |
| det | det | det |
| norm | norm | norm |
| lstsq | lstsq | lstsq |
| pinv | pinv | pinv |
| pinvh | | |
| kron (will be removed on v1.17.0) | (numpy.kron) | (Numo::NArray.kron) |
| khatri_rao | | |
| orthogonal_procrustes | | orthogonal_procrustes |
| matrix_balance | | matrix_balance |
| subspace_angles | | |
| bandwidth | | |
| issymmetric | | |
| ishermitian | | |

## Eigenvalue Problems

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| eig | eig | eig |
| eigvals | eigvals | eigvals |
| eigh | eigh | eigh |
| eigvalsh | eigvalsh | eigvalsh |
| eig_banded | | eig_banded |
| eigvals_banded | | eigvals_banded |
| eigh_tridiagonal | | eigh_tridiagonal |
| eigvalsh_tridiagonal | | eigvalsh_tridiagonal |

## Decompositions

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| lu | | lu |
| lu_factor | | lu_fact |
| lu_solve | | lu_solv |
| svd | svd | svd |
| svdvals | svdvals | svdvals |
| diagsvd | | diagsvd |
| orth | | orth |
| null_space | | null_space |
| ldl | | ldl |
| cholesky | cholesky | cholesky |
| cholesky_banded | | cholesky_banded |
| cho_factor | | cho_fact |
| cho_solve | | cho_solve |
| cho_solve_banded | | cho_solve_banded |
| polar | | polar |
| qr | qr | qr |
| qr_multiply | | |
| qr_update | | |
| qr_delete | | |
| qr_insert | | |
| rq | | rq |
| qz | | qz |
| ordqz | | |
| schur | | schur |
| rsf2csf | | |
| hessenberg | | hessenberg |
| cdf2rdf | | |
| cossin | | |

## Matrix Functions

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| expm | | expm |
| logm | | logm |
| cosm | | cosm |
| sinm | | sinm |
| tanm | | tanm |
| coshm | | coshm |
| sinhm | | sinhm |
| tanhm | | tanhm |
| signm | | signm |
| sqrtm | | sqrtm |
| funm | | |
| expm_frechet | | |
| expm_cond | | |
| fractional_matrix_power | | |

## Matrix Equation Solvers

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| solve_sylvester | | |
| solve_continuous_are | | |
| solve_discrete_are | | |
| solve_continuous_lyapunov | | |
| solve_discrete_lyapunov | | |

## Sketches and Random Projections

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| clarkson_woodruff_transform | | |

## Special Matrices

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| block_diag | | |
| circulant | | |
| companion | | |
| convolution_matrix | | |
| dft | | |
| fiedler | | |
| fiedler_companion | | |
| hadamard | | |
| hankel | | |
| helmert | | |
| hilbert | | |
| invhilbert | | |
| leslie | | |
| pascal | | |
| invpascal | | |
| toeplitz | | |

## Others

| scipy.linalg | numpy.linalg | numo-linalg-alt |
| ---------- | ---------- | ---------- |
| | | dot |
| | | cho_inv |
| | | lu_inv |
| | multi_dot | |
| | vec_dot | |
| | matmul | matmul |
| | tensordot | |
| | matrix_power | matrix_power |
| | cross | |
| | outer | |
| | matrix_norm | |
| | vector_norm | |
| | cond | cond |
| | matrix_rank | matrix_rank |
| | slogdet | slogdet |
| | trace | |
| | tensorsolve | |
| | tensorinv | |
| | diagonal | |
| | matrix_transpose | |
