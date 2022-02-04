!The basic goal of this electronic device is to create a low fixed current, AC square wave with modulatable frequency and measure the voltage difference between the current electrodes. 

![](https://github.com/mdanderson03/Felxi-TEER/blob/a8180ff10d59176509fcf7b020c0db10973afe2a/pic%20block%20diagram%202_4_22.png)

Looking at the block diagram we can see that An Arduino was used as the microcontroller for the device. A AD9388 breakout board generates a square wave timing wave that goes between V and 0 volts. An H-Bridge made from single throw dual throw (SPDT) switches allows it to be made into an AC wave at the same freq, but between +-V Volts. A constant current chip forces the current in that AC wave to be locked into a small value (20uA). The voltage difference over the cells then goes into a high input impedance diff amp. Since the incoming signal is +-V_diff, it would generate an AC output which is then hard to read off. So inside that block are two more SPDT switches to flip what input what end goes to so that the high V is always in the same input which effectively makes the diff amp output a DC signal. This signal then goes into a 16bit ADC which can be read off onto the Arduino. 

Lets take a look at the overall schematic

![](https://github.com/mdanderson03/Felxi-TEER/blob/416ecc3d9fdce202fd235cda846522de871f1a1b/Schematic_Flexi-TEER_2022-02-04.png)



