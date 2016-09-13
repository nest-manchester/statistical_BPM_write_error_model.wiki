# Energy Barrier for Single Layer Structures#

The energy barrier of a single layer island is calculated using the method given by Kalezhi et al[1]. The applied field and field angle must be known and the model assumes that the island is uniformly magnetised and that the change in magnetisation angle occurs at the interface.

For a single layer the energy can be expressed as:

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq79217.png)

Where ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq79247.png) is the total anisotropy of the material (including shape and crystalline). ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq05444.png)is the layer volume, ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq80523.png) is the saturation magnetisation, ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_eq18343.png) is the polar angles of the magnetisation, ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq59033.png) is the applied field polar angle and ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq93640.png) is the magnitude of the applied field.

The energy can be expressed in reduced units as:

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_eq61887.png)

Where E_reduced = Energy/(mu_0 M_s V H_K^{eff}), h = H/H_K^{eff} is the reduced applied field, ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_eq18343.png) is the magnetisation angle and ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq59033.png) is the field angle. The energy barrier can be obtained from the critical points, which are obtained by differentiating E_{reduced} with respect to ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_eq18343.png) and setting to
zero. 

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_eq96396.png)

The energy barrier can be numerically approximated by 

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_eq00902.png)

Where ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq05444.png) is the volume, ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq80523.png) is the saturation magnetisation, H_a is the anisotropy field, ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq87656.png) is the reduced applied field, ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq59033.png) is the applied field angle and 


![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_eq43340.png)

which is the normalised switching field. In reduced units the energy barrier is given here as:

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_eq11867.png)

The energy barrier is thoroughly derived by Kalezhi et al. [p. 106-113,2] and is given here as:

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_eq86034.png)
![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_eq0800.png)

where

$$ s_1 = \sqrt{h^2\sin\theta_H + t - \frac{2(h^2-1)}{3}} $$

$$ t = v^{1/3} + w^{1/3} $$

$$ v = \left[h^2\sin\theta_H\cos\theta_H + \sqrt{[h^2\sin\theta_H\cos\theta_H]^2 + [(h^2 - 1)/3]^2}\right]^2$$

$$ w = \left[h^2\sin\theta_H\cos\theta_H - \sqrt{[h^2\sin\theta_H\cos\theta_H]^2 + [(h^2 - 1)/3]^2}\right]^2$$

***

###References#

