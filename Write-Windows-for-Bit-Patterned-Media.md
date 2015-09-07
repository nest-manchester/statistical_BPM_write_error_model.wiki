#Write-Windows for Bit Patterned Media#

The principle issue that arises when attempting to write data to Bit Patterned Media (BPM) islands is that the write head switching position must be synchronised with the island that the system has targeted to write. That necessitates a write-window to be calculated, which determines the range of positions that are available for a head to switching to correctly write the target island and achieve a given error rate. Accurately predicting the write-window is critical for developing a BPM system [1][2].

In the model developed by Kalezhi et al. [3] two islands are considered. These are the target island, which the system intends to write, and the previously written island. As an attempt is made to write to the target island the previously written island has a chance of being overwritten. There is also the chance that the target island may not be switched. To calculate the write-window the probability of island switching can be
used.

Before the calculation a maximum Bit Error Rate (BER) at which the system will function is required. This value can then be used to find the start and end points of the write-window. The start of the write-window is given by finding the point where the probability of switching the previously written island is equal to the specified BER. The end of the write-window is given by position where the probability of writing the target island falls to 1 − BER. This gives the range of positions within which the head must switch in order to write a target island for a specific BER. 

To calculate the write-window when there is a variation in the island parameters the same method can be used. The effect of variation in island parameters has been studied using this model by Kalezhi et al.[4]. It is worth noting that although the switching probability is a function of time after the head is switched on, and the head has moved beyond the target island, the switching probability is assumed to be constant.


***

###References#