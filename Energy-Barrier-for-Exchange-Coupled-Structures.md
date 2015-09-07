#Energy Barrier for Exchange Coupled Structures#  
Calculates the energy barrier of a double layer island using the method of calculation given in (Kalezhi et al,2012). Energy of coupled composite islands in an applied magnetic field are calculated here using a two-spin approximation that assumes that the hard and soft layers of the islands are uniformly magnetised and that the change in magnetisation angle occurs at the interface.
For a single layer the energy barrier can be expressed as:

$$E = K V \sin^2(\theta_h) - \mu_0 M V\cos(\theta - \theta_H)$$

For two layers the total energy assuming in-plane rotation of the field is expressed as:

$$E = K_h V_h\sin^2(\theta_h) + K_s V_s\sin^2(\theta_s) - JA\cos(\theta_s - \theta_h) - \mu_0 M_h V_h\cos(\theta_h - \theta_H)$$

$$-\mu_0 M_s V_s\cos(\theta_s - \theta_H)- \mu_0\frac{M_s V_s M_h V_h}{4\pi d^3}[2 S_2\cos(\theta_s)cos(\theta_h) - S_1\cos(\theta_s)cos(\theta_h)]$$

Where $$K$ is the total anisotropy of the material (including shape and crystalline). $$V$ is the layer volume, $$t$ is the thickness of the material $$A$ is the cross-sectional area, $$d$ is the spacing between the centres of soft and hard layers, $$M$ is the saturation magnetisation. $$\theta_h$ and $$\theta_s$ are the polar angles of the magnetisation in the hard and soft layers respectively. $$\theta_H$ is the applied field polar angle, $$H$ is the magnitude of the applied field, $$J$ is the interlayer exchange coupling constant.The subscripts $$_s$ and $$_h$ denote the soft and hard layers. $$S_1$ and $$S_2$ represent factors that depend on the relative position and shape of the layers and are calculated elsewhere.

The energy barrier is calculated here for given values of the applied field in the hard and soft layers, hp_h_vec and hp_s_vec. Applied field values for a given head position can be calculated from scaledbarrier.m that will generate hp_h_vec and hp_s_vec from an imported field of head field values and associated field angles; theta_H_s_vec and theta_H_s_vec. Alternatively these values can be input directly as an array. 

To simplify the equation, the terms used for magnetostatic interaction between layers.

$$ H_{dip} = M_s V_s /(4\pi d^3 H_{k,h})$$

Where $$M_s$ is the saturation magnetisation for soft layer, similarly $$M_h$ is the saturation magnetisation for the hard layer. $$V_s$ is the volume of soft layer and $$d$ is the spacing between the centres of the layers

$$H_{k,h} = 2K_h/(\mu_0 M_h) + M_h(N_{xx,h} \cos(\phi_H)^2 + N_{yy,h}\sin(\phi_H)^2 - N_{zz,h})$$

Where $$N_{xx,h}$ ,  $$N_{yy,h}$ and $$N_{zz,h}$ are demagnetisation factors that can be calculated from the function demagfactors.m from the island properties

$$ k = (K_s V_s)/(K_h V_h)$$

$$ m = (M_s V_s)/(M_h V_h) $$


The energy minima are calculated as:

$$  E' = \frac{1}{2}\sin^2\theta_h + \frac{K_s V_s}{K_h V_h}\sin^2\theta_s - H_h\cos(\theta_h - \theta_H) - \frac{M_sV_s}{M_h V_h}H_s\cos(\theta_s - \theta_H) - J_{exch}\cos(\theta_s - \theta_h) - \frac{M_s V_s}{4\pi d^3 H_{k,h}} (2 S_2\cos(\theta_s)\cos(\theta_h) - S_1\sin(\theta_s)sin(\theta_h))$$
 

The saddle point is calculated as:
 
$$  E'(x) = \sin\theta_h\cos\theta_h +  H_h\sin(\theta_h - \theta_H) - J_{exch}\sin(\theta_s- \theta_h) + \frac{M_s V_s}{4\pi d ^3 H_{k,h}}(2 S_2\cos\theta_s\sin\theta_h+ S_1\sin\theta_s\cos\theta_h)$$

$$ E'(y) =  \frac{K_s V_s}{K_h V_h}\sin\theta_s\cos\theta_s + \frac{M_s V_s}{M_h V_h}H_s\sin(\theta_s - \theta_H) + J_{exch}\sin(\theta_s-\theta_h) + H_{dip}(2 S_2\sin\theta_s\cos\theta_h+ S_1\cos\theta_s\sin\theta_h)$$ 

 
  
 
