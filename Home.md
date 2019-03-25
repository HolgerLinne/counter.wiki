## Deadtime considerations
With the type of counter, we are using, the total deadtime is the deadtime of the slowest component in the data chain. In the literature you may find the statement, that all deadtimes sum up to the total deadtime. I don’t see a reason for that. And our measurements of deadtime seem to support this.
Our current assumption is: the slowest component is the photomultiplier (PMT).

The PMT head’s data processing electronics is built by only 3 integrated chips.  First by the discriminator connected directly to the PMT. This is followed by a D-Flipflop used as a 1-bit counter and a LVDS line-driver to put the digitized signal on a network cable. The normally inserted preamplifier between PMT and discriminator is left off. Its function is taken by the discriminator directly. (And I don’t know, if this is true.)

With the previous generation of MPI’s counter measured deadtimes of the PMTs used at the MPI are in the range of 3.2ns to 5ns depending on the generation of PMT. 
The big surprise: the latest PMTs are the slowest.

### Data flow in the Photo-Multiplier-Head electronics:

![PMTHead1.png](https://github.com/HolgerLinne/counter/wiki/PMTHead1.png)

* **Discriminator** (ADCMP562 - this is a high speed PECL comparator with programmable hysteresis. Its datasheet can be found on the [WEB page of  Analog Devices](https://www.analog.com/media/en/technical-documentation/data-sheets/ADCMP561_562.pdf).)  
The timing parameters limiting the count rate are 700ps minimum pulse width and a maximum toggle rate of 800MHz at an output swing > 50%. This effectively limits the maximum count rate to 800Mcount/sec.

* **1-bit counter** (MC100LVEL51, a 3.3V ECL Differential Clock D Flip‐Flop. The datasheet is found at [ON Semiconductor’s WEB page](https://www.onsemi.com/pub/Collateral/MC100LVEL51-D.PDF)).  
Here the limiting parameter is the maximum toggle frequency of 2.8GHz. This is much higher than the 800MHz limit raising from the discriminator. 

* **differential line driver** (SN65LVDS100, a single bit LVDS line driver. The datasheet is located at [TI's WEB page](https://www.ti.com/lit/ds/symlink/sn65lvds100.pdf)).  
According to the datasheet the maximum data rate is 2Gbps which relates to 4Gcount/sec because of the 1-bit counter in front of this driver.

 
### Cable connection to the counter:
CAT7 - 8 lines twisted pair network cable with RJ45 plugs. CAT7 cables are certified for speeds up to 600MHz which in our case compares to 1.2Gcount/sec because of the 1-bit counter in the PMT head. Actually, this speed is reduced to 500MHz (1Gcount/sec) because of the use of RJ45 plugs. CAT6 cables are certified only for up to 250MHz! Another choice would be CAT6e. These cables are also certified for up to 500MHz. The main difference to CAT7 (with respect to our use) is the less excessive shielding.
Some information on the CAT definitions can be found on the WEB pages ['Demystifying Ethernet Types'](https://planetechusa.com/blog/ethernet-different-ethernet-categories-cat3-vs-cat5e-vs-cat6-vs-cat6a-vs-cat7-vs-cat8/) and ['Unterschied-zwischen-cat-5-cat-6-und-cat-7-einfach-erklaert'](https://www.giga.de/extra/netzwerk/specials/unterschied-zwischen-cat-5-cat-6-und-cat-7-einfach-erklaert/). The second page unfortunately is in German, but the used numbers are international, and the presentation is more compact.


### Data sequence in the Counters:
The counters are completely realized in an SOC (System On Chip) of the Zynq-7000 family from Xilinx. Zynq-7000 devices are equipped with dual-core ARM Cortex-A9 processors integrated with 28nm Artix-7 or Kintex®-7 based programmable logic. The device used in this project is the Xilinx XC7Z020CLG400-1. The technical description of this chip can be found in its [datasheet on the WEB (https://www.xilinx.com/support/documentation/data_sheets/ds187-XC7Z010-XC7Z020-Data-Sheet.pdf). The logic of the counters is realized using the FPGA of the chip in a way that it builds a constant delay in the processing queue. So, the maximum continuous count rate for each channel is determined by the minimum switching time of the I/O ports and the speed of the connection of the network cable to the FPGA. The use of RJ45 plugs again limits the speed to 500MHz. The minimum speed of the copper traces is 1.9GHz. The minimum switching time of the I/O ports when operated in 2.5Volt LVDS – mode is 1.688ns. This compares to a maximum count rate of approximately 560Mcount/sec (here again the factor of 2 applies because of the 1-bit counter in the PMT head).

## Expected power consumption. 
The expected power dissipation of the PMT head is approximated by 15mW for the Hamamatsu PMT, 250mW for the digitization, 100mW for the 1-bit counter and 150mW for the differential line driver. This results in a total dissipation of approximately 515mW. Adding to this there are high losses in the power conditioning because of the use of linear regulators. So, an estimated total of 1,5W for each PMT head seems to be a save and realistic estimation.
The 8-channel counter board can be estimated to use approximately 8W for the MicroZed – board mounted there and 2W for the carrier board electronics as well as the losses in the (switching) power supplies. So, a first guess will be 10W, a better value can be measured in the future, when the final full featured logic is placed in the FPGA. A save estimate of the total power seems to be 15W.  
In total, the complete counter board including 8 connected and operating PMT heads can be estimated with 27W from the 12V power input.

## RF/EMI considerations.
We (someone) has to care about at least the EU regulations to certify the electronics for a CE label. Or maybe certification by the VDE. This is worldwide accepted and replaces all other markings. Maybe a certification for aerospace operation is additionally needed (for the MULTIPLY – version).

## Future work.
Currently only the PMT heads are realized and in operation. So only for these electronics I can give meaningful suggestions for improvement.

### Identities#
The complexity of the whole system makes it necessary to install an automatic logging system in the software to be able to identify the used hardware and software for every measurement that is made with this system.  
In this automatic logging system, the electronics will identify itself by reporting a prescribed identity code. This report will be used to construct a ‘housekeeping’ log. So, it will be possible to query the hardware state of the system for every measurement. This identity code has to be stored to the PIC-processor’s EEPROM memory manually during installation. Another (better) solution would be an external identity chip glued to the PCB (even better: integrate the ID chip into the electronics). The use of the ‘DALLAS 1-wire-protocol’ (the name may have changed over time) is proposed. Consider using an iButton  soldered or glued to the PCB. A possible chip to use for both solutions is the DS2502-E48 from Maxim. Since the PMT in its round tube and the electronics can be changed separately, it would be beneficial to glue another ID chip to the PMT. The connector between the 2 housings (Harting SubD+Coax) still has free pins (Pin 4, 9, 10) to accomplish this task.

### Noisy (control) voltages
To provide the control voltage for amplification to the PMT and the offset voltage to the discriminator currently resistor dividers with a programmable variable resistor are used. This leads to very high (white?) noise with very high frequencies on these power lines. The while this is hopefully not critical for the control voltage – the PMT is seen as a low pass filter with an unknown cutoff frequency – the noise can be problematic on the discriminator input.
I think of 2 solutions for both power lines.
1.	Put a low pass filter into these lines. The upper frequency of this filter should be in kHz range or even lower.
2.	Replace the voltage dividers by a DAC with a high resolution.  This would allow a much finer control of these voltages than the 8 bit digital resistors currently in use.
3.	Combine the upper two points. That seems be the ‘cleanest’ solution.
