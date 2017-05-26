BDHI_PSE is a BDHI (Brownian Hydrodynamics) submodule[3]. Source is at Integrator/BDHI/BDHI_PSE.cuh

As this is a BDHI module. BDHI_PSE computes the terms M·F and B·dW in the differential equation:   
dR = K·R·dt + M·F·dt + sqrt(2Tdt)· B·dW  

The mobility, M, is computed according to the Rotne-Prager-Yamakawa (RPY) tensor.                                                                                                                                  
                                                                                                                                                                                                                    
The computation uses periodic boundary conditions (PBC) and partitions the RPY tensor in two, positively defined contributions [1], so that:                                                                                                                              
      M = Mr + Mw                                                                                                                                                                                                   
       Mr - A real space short range contribution.                                                                                                                                                                  
       Mw - A wave space long range contribution.                                                                                                                                                                   
                                                                                                                                                                                                                    
  Such as:                                                                                                                                                                                                          
     M·F = Mr·F + Mw·F                                                                                                                                                                                              
     B·dW = sqrt(Mr)·dWr + sqrt(Mw)·dWw                                                                                                                                                                             
### Short Range                                                                                                                       
                                                                                                                                                                                                                    
                                                                                                                                                                                                                    
  Mr·F: The short range contribution of M·F is computed using a neighbour list (this is like a sparse matrix-vector product in which each element is computed on the fly), see PSE_ns::RPYNearTransverser.          
        The RPY near part function (see Apendix 1 in [1]) is precomputed and stored in texture memory,                                                                                                              
        see PSE_ns::RPYPSE_nearTextures.                                                                                                                                                                            
                                                                                                                                                                                                                    
  sqrt(Mr)·dW: The near part stochastic contribution is computed using the Lanczos algorithm (see misc/LanczosAlgorithm.cuh), the function that computes M·v is provided via a functor called PSE_ns::Dotctor, the \
logic of M·v itself is the same as in M·F (see PSE_ns::RPYNearTransverser) and is computed with the same neighbour list.                                                                                            
                                                                                                                                                                                                                    
### Far range                                                                                                              
                                                                                                                                                                                                                    
                                                                                                                                                                                                                    
                                                                                                                                                                                                                    
  Mw·F:  Mw·F = σ·St·FFTi·B·FFTf·S · F. The long range wave space part.                                                                                                                                             
         -σ: The volume of a grid cell                                                                                                                                                                              
         -S: An operator that spreads each element of a vector to a regular grid using a gaussian kernel.                                                                                                           
         -FFT: Fast fourier transform operator.                                                                                                                                                                     
         -B: A fourier scaling factor in wave space to transform forces to velocities, see eq.9 in [1].                                                                                                             
                                                                                                                                                                                                                    
        Related functions:                                                                                                                                                                                          
        FFT: cufftExecR2C (forward), cufftC2R(inverse)                                                                                                                                                              
        S: PSE_ns::particles2Grid (S), PSE_ns::grid2Particles (σ·St)                                                                                                                                                
        B: PSE_ns::fillFourierScalingFactor, PSE_ns::forceFourier2vel                                                                                                                                               
                                                                                                                                                                                                                    
  sqrt(Mw)·dWw: The far range stochastic contribution is computed in fourier space along M·F as:                                                                                                                    
               Mw·F + sqrt(Mw)·dWw = σ·St·FFTi·B·FFTf·S·F+ √σ·St·FFTi·√B·dWw =                                                                                                                                      
                            = σ·St·FFTi( B·FFTf·S·F + 1/√σ·√B·dWw)                                                                                                                                                  
                Only one St·FFTi is needed, the stochastic term is added as a velocity in fourier space.                dWw is a gaussian random vector of complex numbers, special care must be taken to ensure th\
e correct conjugacy properties needed for the FFT. See PSE_ns::fourierBrownianNoise                                                                                                                                 
                                                                                                                                                                                                                    
Therefore, in the case of Mdot_far, for computing M·F, Bw·dWw is also summed.                                                                                                                                       
                                                                                                                                                                                                                    
computeBdW computes only the real space stochastic contribution.                                                                                                                                                    
                                                                                                                                                                                                                    
References:                                                                                                                                                                                                         
                                                                                                                                                                                                                    
[1]  Rapid Sampling of Stochastic Displacements in Brownian Dynamics Simulations                                                                                                                                    
           -  https://arxiv.org/pdf/1611.09322.pdf                                                                                                                                                                  
[2]  Spectral accuracy in fast Ewald-based methods for particle simulations


[3] https://github.com/RaulPPelaez/UAMMD/wiki/Brownian-Hydrodynamics