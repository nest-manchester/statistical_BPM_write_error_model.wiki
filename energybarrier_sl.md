# Energy Barrier Function for Single Layer 

This section explains in detail the function `energybarrier_sl`. Examples for using this function are available [here](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/Examples-for-demagnetising-factors#energy-barriers-including-demagnetising-factors). 

The function needs inputs for field applied to the island, an associated field angle, an anisotropy, a saturation magnetisation and a volume. The outputs are the energy barriers are the two energy barriers that can be 'jumped' in either direction, see [Energy Barriers for Single Layer Structures](https://github.com/jetalbot/statistical_BPM_write_error_model/wiki/Energy-Barrier-for-Single-Layer-Structures#energy-barrier-for-single-layer-structures).

    function [energy_barrier1, energy_barrier2] = energybarrier_sl(appliedfield, theta_H, k, ms, vol)

Where `appliedfield` is the magntitude of the field being applied to the island, `theta_H` is the angle between the field in the x and y directions, `k` is the anisotropy of the island, `ms` is the saturation magnetisation and `vol` is the volume of the island. The actual calculation for energy barrier is carried out in reduced units. The applied field must therefore be reduced, first the anisotropy field is calculated. 

    hk = 2*k/(muo*ms);

Which can then be used to reduce the applied field:

    h_reduced = appliedfield./hk;

The function assumes that the array for the applied field is the same size as the array for field angle. The function loops through both at the same time. 

    for j=1:length(h_reduced)

Within the loop itself `h_reduced(j) = h` and `theta_H(j) = theta`. In the loop we check if the values are indeterminate, _i.e._ if the applied field in x, y and z directions are equal to zero then the polar and azimuthual angles are indeterminate and the effective field becomes indeterminate too. 

       if isnan(h) || isnan(theta)
        disp('indeterminate')
        barrier1(j) = 0.5;
        barrier2(j) = 0.5;

If the applied field `h` and the field angle `theta` are not numbers, the first and second barrier, `barrier1` and `barrier2` are set to 0.5. 

Next check if the maxima and minima are degenerate, _i.e._ if the sine of the field angle is zero and the applied field is zero. If maxima and minima are degenerate `barrier1` and `barrier2` are calculated from the applied field, `h`.

        elseif sin(theta)==0 || sign(h)==0 
            disp('maxima and minima are degenerate ')

If the applied field is greater than the switching field and the applied field is equal to zero, the barriers are calculated as:

            if abs(h) <= sField(theta) || sign(h)==0
                barrier1(j) = ((1 + h).^2)/2;
                barrier2(j) = ((1 - h).^2)/2;

Otherwise

            else
                barrier1(j) = 2.*abs(h);
                barrier2(j) = 2.*abs(h);
            end

If the barrier is neither indeterminate and the maxima and minima are not degenerate then the energy barrier can be calculated.  

 

