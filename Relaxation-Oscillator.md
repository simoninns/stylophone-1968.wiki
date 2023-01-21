## Overview

To understand the relaxation oscillator and its characteristics we must look at the parts of the oscillator in more detail. The PUT (Programmable Uni-junction Transistor) is ‘programmed’ by the voltage present on the gate (G). The gate voltage is supplied by a classic resistor voltage divider; however the voltage divider also contains a potentiometer which allows the programming to be changed (in this case the programming defines the overall tuning of the Stylophone).

Since the original PUT component isn't marked in the 1968 Stylophone, we can use the datasheet of a very common PUT (the 2N6027) and model the function of the oscillator to ensure it matches with the measured output of the original circuit.  Keep in mind that this modelling does not take into account the RC oscillator used to generate the vibrato.

The following oscilloscope trace shows a typical output from the PUT (from TP1 on the schematic):

![](assets/re/stylo_put_20us.png)

___PUT output on TP1 at 20us/div___

![](assets/re/stylo_put_2ms.png)

___PUT output on TP1 at 2ms/div___

Note that R21 (on the lower-side of the keyboard) is just to ensure the direction of flow, otherwise the stylus would short to GND when connected to the very last note.  The value of R21 is therefore not critical (and the original documentation states it can be from 100K to 470K with 390K preferred).

## Programming the PUT

The PUT output is controlled by a combination of inputs on the PUT's Anode and Gate.  The Anode is connected to the Stylophone's 'keyboard' and the Gate is connected to the overall tuning circuit (controlled by a potentiometer).

The PUT only allows power to flow between the Anode and Cathode if the Anode voltage exceeds the gate voltage (for the 2N6027, the A has to exceed G by 0.35V) and the charging and discharging of the capacitor(s) on the Anode is what causes the oscillation to take place.

### Gate value (eta)

To calculate the given frequency of the relaxation oscillator we must first calculate η (eta) which is the intrinsic stand-off ratio of the PUT. Eta is given by the formula: η = Z2 / (Z1 + Z2). 

Connected to the gate is a classic voltage divider configuration with R22 on the high-side and R23, R34 and VR2 on the low-side of the divider.

Z1 is given by R22 (1800 ohms) and Z2 is variable due to the potentiometer's 3Kohm resistance range.

In this configuration the Z2 resistance can be varied between 1662.22 and 2946.66 ohms.  This is calculated using Ohm's law where:

```
Z2 = 1/(1/(R34 + VR2)+1/R23)
```

Since Z2 is variable this gives a possible eta range of 0.48 to 0.62.

### Anode value

The Anode value is the combination of R and C from the keyboard.  Since the stylus can connect between any of the 20 possible points in the resistor modules, the R is set by the combination of R32, R33 and the modules.

R32 and R33 are in parallel, so the combined resistance is given by R = 1/R32 + 1/R33, so if R32=13Kohms and R33=390Kohms the overall resistance is 12.58 Ohms.

The resistance of the modules is from 21KOhms to 89.98KOhms.  This provides the following possible range of R:

min = 12.58 + 21 = 33.58 KOhms
max = 12.58 + 89.98 = 102.56 KOhms

The value of C is easier to calculate as it is simply the sum of C1 and C1A (for standard tuning this is 100nF).

### Frequency output

The frequency of the relaxation oscillator is given by the following formula where R and C are from the anode calculations above and eta is from the gate calculations above:

```
Frequency = 1 / (R x C x ln(1/(1 – η)))
```

So if we choose our lowest and highest value for η of 0.48 to 0.62 and we take the value of C from the circuit diagram (100nF) we can calculate the frequency range of the standard Stylophone from the resistor values across the keypad. From the circuit diagram we can see that the minimum possible value for R is 33.581K and the maximum is 102.081K.

This gives minimum and maximum frequency ranges of:

```
Fmin = 1 / (102.56K x 100nF x ln(1/(1- 0.48))) = 149.06 Hz
Fmax = 1 / (33.58K x 100nF x ln(1/(1- 0.48))) = 455.26 Hz
Fmin = 1 / (102.56K x 100nF x ln(1/(1- 0.62))) = 100.56 Hz
Fmax = 1 / (33.58K x 100nF x ln(1/(1- 0.62))) = 307.11 Hz
```

The ‘standard’ Stylophone tuning supports A2 to E4 or 110Hz to 329.628Hz and the calculation shows a possible range of 100Hz to 455Hz so the modelling fits the observed circuit behavior closely (of course, in a real-world circuit there are tolerances and other issues which will effect this).

## Further details

In the project git repo there is a more detailed calculator that predicts the frequency of each note of the Stylophone's keyboard.  This is a spreadsheet in open-document format:

TBA - Link to calculator spreadsheet
