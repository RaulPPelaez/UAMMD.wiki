See Integrator/BDHI/BDHI_Cholesky.cuh  

BDHI::Cholesky is a Brownian Dynamics with Hydrodynamic Interactions method. It is used with BDHI::EulerMaruyama [1]. 

Computes and stores the full Mobility matrix as a 3N x 3N dense matrix using the Rotne-Prager-Yamakawa tensor.

M·F is computed with cublas gemv (a dense Matrix vector product, taking into account that it is a symmetric matrix)  
B is computed with the cholesky factorization of M using cuSolver's potrf. Then B·dW is another Matrix vector product, taking into account that B is a triangular matrix.  

The noise dW is computed with cuRAND.  

The div(M) term is computed as an NBody force between all pairs of particles using the analytical derivative of the Rotne-Prager-Yamakawa tensor.



***   
### References  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/BDHI-EulerMaruyama  
