The model is made up of a number of functions and their use and place within the code can be described by the flowchat below. 

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/flowchat_model_1.jpg)

***

`headfield_gen`

Generates the volume averaged head field data for each island shape (truncated elliptic cone, cylinder and prism) and type (single layer or ECC) available to the model. The input is assumed to be a .hed file, which the head field in x,y and z can be extracted from. However the x,y and z head field can be used directly for volume averaging if available. 

Fields are in A/m and all values used are in SI unless otherwise stated.  The default size of head field used is 601 by 601 nm in steps of 1 nm. 

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/headfield_gen)

***

`S_factors`

When the islands are ECC the magnetostatic interaction between the layers is included by the term in the energy equation. 

-μ_0  (M_(s,s) M_(s,h) V_h)/(4πd^3 ) [2S_2  cos⁡〖θ_s  cos⁡〖θ_h 〗-S_1  sin⁡〖θ_s 〗  sin⁡〖θ_h 〗 〗 ]

Where M_(s,s) is the saturation magnetisation for the soft layer, M_(s,h) is the saturation magnetisation for the hard layer. V is the volume of each layer, where h or s denote hard and soft layers. μ_0 is permeability of free space, d is the spacing between the two layers and θ_h and θ_s are the field angle in the hard and soft layer. The two factors, S_1 and S_2, are calculated from a Fourier space integral that depend on the relative shape and position of the layers, the function s_factors calculates these.

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/S_factors)

***

`demagfactors`

This function calculates demagnetising factors for truncated elliptic cones, elliptic cylinders and prisms. All units are assumed to be in SI units, and dimensions are specified in nm. The magnetisation in all the geometries here are assumed to be uniform. The method of calculating the demagnetising factors are given in Kalezhi et al. [ref].

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/demagfactors)

***

`main_switching_probability`

Main method that states all the values to be used for the island and head field and generates a sorted output of switching probability and position. 


[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/main_switching_probability)

***

`adaptive_step`

Finds the switching probability and the ideal next time step size to find the next value for the switching probability. Ideally this skips some areas and focuses on areas of interest. If the islands have variations, this function integrates over the probability density function of the variation (e.g. a Gaussian distribution of position) multiplied by the switching probability, see Kalezhi et al [ref], for calculating switching probability when subject to variations.   

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/adaptive_step)

***

`p_switch`

Gets the energy barrier for either an ECC or single layer islands and finds the switching probability. The switching probability is given by:

p_switch=1-p_1 (t)=1-e^((∫_(t^'=0)^t▒v(t^' )dt') )

In the variation case the switching probability is given by: 

p_switch=1-(∫▒〖p(a) p_1 (a,t)da〗)/(∫▒p(a)da)

This is derived initially from the case when there is uniaxial anisotropy (two possible magnetisation orientations).

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/p_switch)


***

`head_pos_sl`

This function finds the head field and head field angle values for a 'real head' at a particular point over an island over a time period given by 'tiny' time steps with a larger time period. Both of these time steps are used to determine the position of the head and the angle of the field at that point. The energy barrier at this position can then be calculated from this information. 


[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/head_pos_sl)

***

`head_pos_ecc`

Effectively the same function as `head_pos_sl`, but now finds the head field and head field angle values for both hard and soft layers of the island at a particularly position. This is then used to calculate energy barrier at the given position.  

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/head_pos_ecc)

***

`vol_av_field_interp`

Extracts the volume averaged head field, in x,y and z, and interpolates for the current head position. This function works for both single layer and ECC islands. 

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/vol_av_field_interp)

***

`energybarrier_sl`

Calculates the energy barrier of a single layer island using the method given by Kalezhi et al. [ref]. The islands are assumed to be uniformly magnetised and switch coherently. 

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/energybarrier_sl)

***

`energybarrier_ecc`

Calculates the energy barrier of an exchange coupled composite (ECC) island using the method of calculation given in Kalezhi et al. [ref]. Energy of coupled composite islands in an applied magnetic field are calculated here using a two-spin approximation that assumes that the hard and soft layers of the islands are uniformly magnetised and that the change in magnetisation angle occurs at the interface.

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/energybarrier_ecc)

***

`write_window`

[see more...](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/write_window)
