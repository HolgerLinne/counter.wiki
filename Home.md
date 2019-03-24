## Deadtime considerations
With the type of counter, we are using, the total deadtime is the deadtime of the slowest component in the data chain. In the literature you may find the statement, that all deadtimes sum up to the total deadtime. I don’t see a reason for that. And our measurements of deadtime seem to support this.
Our current assumption is: the slowest component is the photomultiplier (PMT).

The PMT head’s data processing electronics is built by only 3 integrated chips.  First by the discriminator connected directly to the PMT. This is followed by a D-Flipflop used as a 1-bit counter and a LVDS line-driver to put the digitized signal on a network cable. The normally inserted preamplifier between PMT and discriminator is left off. Its function is taken by the discriminator directly. (And I don’t know, if this is true.)

With the previous generation of MPI’s counter measured deadtimes of the PMTs used at the MPI are in the range of 3.2 ns to 5 ns depending on the generation of PMT. 
The big surprise: the latest PMTs are the slowest.
