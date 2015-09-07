# Write Model of BPM Write Errors ##
This model calculates write error in single layer and Exchange Coupled Composite (ECC) Bit Patterned Media (BPM) islands. It calculates energy barriers from an analytic expression as a function of an applied field and field angle. The calculated energy barrier is used to calculate a probability of the island switching, which is used to determine the available write-window of the system and thus the write error. The various functions of the model have been separated into usable components and examples of their usage have also been given.     

The model was developed by Kalezhi et al.[1][2][3]. It avoids the approximations of head fields and island parameter distributions and does not require time intensive micromagnetic simulations over large island populations. This wiki will present the major points of this model, along with examples of use.

* The model assumes an islands is moving under a head at given velocity, at each point the head field distribution is known and the energy barrier of the island as it passes under the head can be calculated.

* The model assumes, for single layer islands, that for each island there are two possible stable states. The energy of each state and the energy barrier that must be overcome for a transition between states must be calculated.

* At each point the island has a probability of switching, which can be calculated for each head switching position.

* Exchange Coupled Composite islands present a more complex case as the calculation of energy barriers as there are two magnetic layers that interact and effective head fields becomes dependent on anisotropy. Therefore these must be calculated differently than in a single layer island case.


***


###References#

[1] J. Kalezhi, B. D Belle, and J. J Miles. Dependence of Write-Window on Write Error Rates in Bit Patterned Media. Magnetics, IEEE Transactions on, 46(10):3752–3759, 2010.

[2] J. Kalezhi, J.J. Miles, and B.D. Belle. Dependence of Switching Fields on Island Shape in Bit Patterned Media. Magnetics, IEEE Transactions on, 45(10):3531– 3534, 2009.

[3] J. Kalezhi, S. J. Greaves, Y. Kanai, M. E. Schabes, M. Grobis, and J. J. Miles. A statistical model of write-errors in bit patterned media. Journal of Applied Physics, 111(5):053926, 2012.