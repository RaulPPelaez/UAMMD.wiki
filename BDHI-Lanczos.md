This BDHI method solves the terms M·F and B·dW in a Brownian Hydrodynamics simulation. See BDHI[1] for more details.

Lanczos solves M·F as a matrix free matrix-vector multiplication, applying the RPY tensor to each pair of particles.

The sqrt of the mobility tensor, specifically the product sqrt(M)·dW is computed using a krylov subspace decomposition[2].

---  
References:  
[1]  https://github.com/RaulPPelaez/UAMMD/wiki/BDHI-EulerMaruyama  
[2]  The Journal of Chemical Physics 140, 184903 (2014); doi: 10.1063/1.4873999    

