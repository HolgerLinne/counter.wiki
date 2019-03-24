## Deadtime considerations

With the type of counter, we are using, the total deadtime is the deadtime of the slowest component in the data chain. In the literature you may find the statement, that all deadtimes sum up to the total deadtime. I don’t see a reason for that. And our measurements of deadtime seem to support this.
Our current assumption is: the slowest component is the photomultiplier (PMT).

The PMT head’s data processing electronics is built by only 3 integrated chips.  First by the discriminator connected directly to the PMT. This is followed by a D-Flipflop used as a 1-bit counter and a LVDS line-driver to put the digitized signal on a network cable. The normally inserted preamplifier between PMT and discriminator is left off. Its function is taken by the discriminator directly. (And I don’t know, if this is true.)

With the previous generation of MPI’s counter measured deadtimes of the PMTs used at the MPI are in the range of 3.2 ns to 5 ns depending on the generation of PMT. 
The big surprise: the latest PMTs are the slowest.

### Data flow in the Photo-Multiplier-Head electronics:
* **Discriminator** (ADCMP562 - this is a high speed PECL comparator with programmable hysteresis. Its datasheet can be found on the [WEB page of  Analog Devices](https://www.analog.com/media/en/technical-documentation/data-sheets/ADCMP561_562.pdf).) The timing parameters limiting the count rate are 700 ps minimum pulse width and a maximum toggle rate of 800 MHz at an output swing > 50%. This effectively limits the maximum count rate to 800 Mcount/sec.

* **1-bit counter** (MC100LVEL51, a 3.3V ECL Differential Clock D Flip‐Flop. The datasheet is found at [ON Semiconductor’s WEB page](https://www.onsemi.com/pub/Collateral/MC100LVEL51-D.PDF)). Here the limiting parameter is the maximum toggle frequency of 2.8GHz. This is much higher than the 800 MHz limit from the discriminator. 

* **differential line driver** (SN65LVDS100, a single bit LVDS line driver. The datasheet is located at [TI's WEB page](https://www.ti.com/lit/ds/symlink/sn65lvds100.pdf)). 
According to the datasheet the maximum data rate is 2 Gbps which relates to 4Gcount/sec because of the 1-bit counter in front. 

