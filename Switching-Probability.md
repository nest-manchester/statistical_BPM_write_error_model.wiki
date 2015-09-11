#Switching Probability#

In order to investigate the writing of data to islands the model must find the probability of writing, or failing to write, to those islands. This process, the reversal of magnetisation, must be dependant on statistically varied geometries and magnetic properties as well as on random thermal activation. Therefore a large ensemble of non-interacting islands at the same temperature and external field must be considered. The model follows the method proposed by Brown [1].

The starting point will be that for uniaxial anisotropy there are two magnetisation orientations possible, and for a number of single domain islands the time dependence of their magnetisation orientation in one direction is given by:

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq48937.png)

For a large number of islands the equation can be transformed into a probability of the island failing to switch by dividing by the total number of islands.

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq88333.png)

Where ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq98800.png) is the probability of the orientation being in the ‘1’ direction. Integrating by the integrating factor method the above equation becomes;

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq06907.png)

Where v = v12 + v21, which is the total transition rate and the probability p1(0) is the
probability of state 1 at t = 0. The transition rates are given by;

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq45081.png)
![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq82347.png)

The shallower energy minimum is taken to be orientation 1 and the deeper minimum to be orientation 2. In a viable magnetic recording system the energy barrier between orientation 2 and orientation 1 will be large (≈ 60kBT ) and ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq30873.png) is extremely small. This allows us to simplify the above equation by ignoring the second term and making v ≈ v12 The switching probability can therefore be given by;

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq69328.png)

The transition rate, v, depends on the energy barrier between orientations, which depends on the position of the head relative to the island the head field averaged over the island volume. Any head field distribution can be used here, provided that is averaged over the volume of the island.

##Switching Probability including island variations#

In a real sample of bit patterned media there will be islands with variations of shape, size, relative position and magnetic properties. These variations are inherent in the fabrication methods of islands and while they may be reduced, they cannot be completed removed. It has been previously shown that these variations are critical to creation of write-in errors in Bit Patterned Media recording [2][3][4]. Therefore it is necessary to include a case where the switching probability calculation can include variations, as in its present form it allows for only an identical set of islands.

The switching probability equation can be adapted to include a probability distribution function (pdf) of island variations. Expressed with island variations it becomes;

pswitch var(t) = R p(a)pswitch(a,t) da R p(a) da = 1 − R p(a)p1(a,t) da R p(a) da

Where pswitch_var is the probability of island switching, including island variations described by a probability distribution function, p(a), where a is the parameter that is being varied.

Here a Gaussian distribution of island parameters is assumed. The integral of a Gaussian distribution is given by the er f function, thus the above equation becomes:

pswitch var(σ,t) = 1 −Rx∞ =0 exp−(x2 − σ1 2)2exp− Rtt0=0 v(x,t0) dt0 dx σ√2π2 1 + erfσ√ 1 2

Where x the normalised parameter with a mean of 1, σ is the standard deviation of x and erf is the error function. For parameters with a zero or negative mean, such as position jitter, then;

pswitch var(σ,t) = 1 − Rx∞ =0 exp−(x2 − σx ¯ 2)2exp− Rtt0=0 v(x,t0) dt0 dx σ√2π

Where x_Bar is the expected or average value of the parameter of the island.


***

###References#