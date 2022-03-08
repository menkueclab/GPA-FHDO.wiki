## Table of contents
[General Overview](#General-Overview)  
[Function Overview](#Function-Overview)  
[Connections](#Connections)  
[Controlling the DAC and ADC via SPI](#Controlling-the-DAC-and-ADC-via-SPI)  
[Choosing the optimal power supply](#Choosing-the-Optimal-Power-Supply)  
[Automatic calibration using the Arduino code](#Automatic-calibration-using-the-Arduino-code)  
[Measured Performance](#Measured-Performance)  
[Maximum Ratings](#Maximum-Ratings)  
[Parts list](#Parts-list-for-version-1.3)  
[Assembly Instructions](#Assembly-Instructions)  

# General Overview
This Gradient Power Amplifier (GPA) has 4 channels, of which each can drive a current of +- 10 A. The current is controlled via an SPI interface. The GPA has a build in current sensor for each channel that is also controlled via SPI. The information from the current sensor can be used for automatic calibration of the GPA. The GPA can easily be connected to a red pitaya that runs the [OCRA](https://openmri.github.io/ocra/) MRI software. The version of OCRA that is compatible with this GPA can be found [here](https://github.com/vnegnev/marcos_extras/wiki).
The power output stage of this design is based on a [GPA](https://tabletop.martinos.org/index.php/Hardware:GPA) designed by Jason Stockmann and Nicolas Arango. 

![image1](https://github.com/menkueclab/GPA-FHDO/blob/master/documentation/GPA%20PCB%201.2.jpg?raw=true)


# Function Overview
The 16-bit DAC80504 DAC controls a differential push-pull Howland current source. The Howland current source uses a 200 milliohms shunt resistor, which is also used to measure the current. The voltage across the shunt resistor is amplified by an INA149 OP amp, which is connected to a 2.5V offset voltage, to enable measuring bidirectional currents. The output of the INA149 is connected to an ADS8684 DAC.
The calibration is performed by setting the DAC to evenly distributed values over the whole range. The output current is then measured for each of these values. To output a user specific current, first order interpolation from the recorded values is done, to obtain the DAC value for the specific current.

# Connections

## Connecting the PCB to the power supply
There are onboard voltage regulators for +12V and +5V. The only devices that use the input supply voltage (VCC) directly are the OPA549 power op amps. They have single supply maximum rating of 60 V. 
For most applications a VCC of 15 V is enough. However, if faster rise times are necessary or if the coils have a very high resistance, higher voltages might be necessary. It should be noted that a higher supply voltage causes higher heat losses in the power OP amps.

## Connecting the PCB to the via SPI to the microcontroller
The GPA has a galvanically isolated SPI interface using the ISO7641 from Analog Devices to prevent any ground loops. The ISO7641 has separate power pins for both sides and can operate from 2.7, 3.3 and 5 V logic levels. The maximum supply voltage is 6 V. The maximum SPI speed is 150 Mbps, however the DAC80504 supports a maximum SPI clock of 50 MHz and the ADS8684 supports a maximum SPI clock of 16 MHz.
The connector for the SPI is a standard RJ45 connector. The pinout is:

| Pin        | Color           | Function  |
| 1      | white/orange | GND |
| 2      | orange |  VDD |
| 3 | white/green |    GND |
| 4 | blue | MCLK |
| 5 | white/blue | GND |
| 6 | green | MO |
| 7 | white/brown | _MSS |
| 8 | brown | MI |

The abbreviations are: MI (master in), MO (master out), MCLK (master clock), _MSS (chip select).
_MSS low activates the DAC, _MSS high activates the ADC.
We have designed an Arduino shield to allow connecting the Arduino to the GPA via a standard network cable.

![image2](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/arduino%20shield.jpg)

## Connecting the PCB to the gradient coils (or dummy loads)
The coils or dummy loads should be connected to the GPA with at least AWG 16 wire.

# Controlling the DAC and ADC via SPI
Arduino sample code in C++ is provided, which can do simple tasks like performing a calibration, doing a ramp for linearity measurements or setting the output current to a specific value.
We have tested the code on an Arduino MEGA. The program is controlled via Terminal with 115200 baud. The commands are as follows:

| command | description |
| ------------- |:-------------|
| f | searches the DAC value that corresponds to 0 A current on the active channel. Always run this command before doing a calibration. |
| g | perform calibration on gain factors on the active channel. |
| r | run a ramp on the active channel. The ramp min (rampMinAmp) and max (rampMaxAmp) current need to be set in the source code. If the ramp is going over high currents (i.e. > 3A), a duty cycle can be switched on, to prevent OP amp overheating. The sleep time after each output can be defined in the source code (rampCyclePause). |
| i | sets output current for the active channel to 0 A and goes into idle mode. |
| d | reads current amplitude for the active channel and outputs it to terminal. |
| q | outputs configuration on terminal. |
| p | outputs current pulses for rise time measurements on the active channel. The high (pulseHighAmp) and low (pulseHighAmp) value of the pulse can be defined in the source code. The on time is 1/100 of a 100 ms cycle. |
| c[x] |	changes active channel to ‘x’. x can be a number between 1 and 4. Example “c4” sets active channel to 4. |
| s[x] |	sets the output current of the active channel to x. x can be only a single digit signed integer number. Example “s-2” sets the active channel current to -2 A. |

# Adapting the resistor and capacitor values
The push power op amp is connected in the following fashion:
![](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/power%20stage.png)
 
Capacitor values C44 and C43 need to be adjusted to the inductance of the gradient coils used. For the test setup we used a load with 10 uH inductance and 500 milliohms resistance. The SPICE simulation indicated that a capacitor value of 1 nF is stable with enough margin. The simulated rise-time was about 35 us. 

![](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/spice%20simulation%20schematic.png)
![image3](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/spice%20simulation%20result%2010uH%20500mO.png)

The Resistors R41 and R44 can be changed to adapt the current range of the GPA. 

Assuming 3.3 kOhms for R41 and R44, the theoretical DAC voltage [V] to current [A] ratio is -10/13.3 * 5. The factor -10/13.3 comes from the resistors at the OP amp, the factor 5 from the 200 mOhms shunt resistor. There is also a 2.5 V offset voltage on the OP amp input. So the total formula is current = (Vin - 2.5 V)*3.75 A/V. If we assume that the DAC can drive the voltage from 0 V to 5 V, the current range would be -9.375 A to +9.375 A. Since DAC linearity decreases as the output approaches VDD and GND, it is recommended to only use a voltage range from 0.1 V to 4.9 V.
Because of component tolerances, these values are never exact. The next paragraph shows how to use calibration to compensate these inaccuracies. 

**For the tests below, 10 kOhms was used for R41 and R44, which results in a maximum current of 6.25 A.**

# Choosing the Optimal Power Supply  
The voltage of the power supply should be selected to be good compromise between heat dissipation on the one side and rise time and maximum reachable current on the other side.  
Below are some example calculations given that can be adapted to your concrete situation.  

## Necessary Voltage for a certain Coil Current  
The voltage drop across the coil can be easily calculated using Ohm's law. However, since the OPA549 need around 5 V head room to VCC and GND, another 10 V should be added to the required voltage. SPICE simulations have shown, that 5 V headroom is not always sufficient to reach maximum current, therefore another 5 V should be added as head room marging.  
Example: R_coil = 500 mOhms, I_max = 10 A   =>  U_vcc = U_coil + U_head_room + U_head_room_margin = 5 V + 10 V + 5 V = 20 V.  

## Heat Dissipation 
The heat dissipation is closely related to the U_vss voltage. Since the OPA549 are resistive regulators, the entire voltage drop that is necessary to regulate the current will generate heat P_diss = U_opa * I.  
Let us examine one scenario with I = 1 A and another scenario with I = 10  A. The supply voltage is 20 V in both cases.  

If I = 1 A, the voltage drop across the coil is U_coil = 1 A * 0.5 Ohms = 0.5 V. Let us assume the push pull configuration of OPA549 positions the coil potential in the middle between U_vcc and GND. The voltage drop across every OPA549 would then be (20 - 1) / 2 = 9.5 V, which causes a heat dissipation of 9.5 * 1 = 9.5 W.  

If I = 10 A, the voltage drop across the coil is U_coil = 10 A * 0.5 Ohms = 5 V. Let us assume the push pull configuration of OPA549 positions the coil potential in the middle between U_vcc and GND. The voltage drop across every OPA549 would then be (20 - 5) / 2 = 7.5 V, which causes a heat dissipation of 7.5 * 10 = 75 W.



# Automatic calibration using the Arduino code
1. Connect the GPA to power supply, Arduino and gradient coil (or dummy load)
2. Programm the Arduino with the supplied testcode using the Arduino software environmet (https://www.arduino.cc/)
3. Open a terminal programm (i.e. putty) and connect to the COM-Port of the Arduino with 115200 baud
4. press 'q' to get an info
5. press 'f' to find the DAC values for zero amp current
6. press 'g' to perform the calibration

## Details about the calibration procedure
Calibration is based on measuring the ratio of DAC value to output current for different points. The measurement points are evenly distributed over the whole DAC input range (0x0000 - 0xFFFF). The default setting in the testcode uses 33 measurement points (0x0000, 0x0500, 0x1000, ...). The measured ratios are stored in the eeprom of the Arduino. However it is recommended to repeat the calibration after every power on, since it is dependent on temperature and gradient coil.
If the GPA is set to a specific output voltage, first order lagrangian polynomials are used for interpolation (linear interpolation). Second order interpolation would probably further improve linearity - however since linearity is already very good, this has not been implemented yet. 

The 33-point calibration for one channel takes currently 3.3 ms, because there is a 100 us delay for current settling before reading the current from the ADC. A 4-channel calibration therefore takes around 13 ms. Since the calibration is super fast, it can be easily repeated withing imaging sequences to compensate temperature dependant nonlinearities and offsets. 

Theoretically the DAC value 0x8000 should correspond to 0 A output current. However, due to tolerances of the used compents, this is not 100 % true. There is a routine in the testcode (command 'f') that finds the DAC value that corresponds to 0 A output current. This value will be used in the calibration instead of the 0x8000 base point. The rational behind this is, that the gpa should output as little as possible current if its set to 0 A.

# Measured Performance
| Parameter | Value  |         
| :------------- |:-------------|
|Rise-Time | 32 microseconds |
| Linearity (+-2A) | INL 12 LSB which equals about 4.5 mA (= 0.075%) |
| Linearity (+-6A) | INL 30 LSB which equals about 11.5 mA (= 0.192%) |
| Ripple | none |
| Temperature offset error | max. 1 % |
  
## Measurement Conditions
Coils used were the top and bottom x-gradients of the tabletop MRI plus their corresponding shields. The coils can be found here. 
The total inductance of this coils were 10 uH, the resistance was 50 milliohms.
The supply voltage was 15 V, the power supply used was a Rohde and Schwarz HMP4040.
A current step from 0 to 2 A was applied via an appropriate SPI command to the DAC.
The Rise-Time and Ripple was measured across the shunt-resistor on the PCB. 
![image7](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/rise%20time.jpg)
The test configuration used 1 nF capacitors (C43 and C44), which is very conservative for the 10 uH load and results in a big stability marging. Faster rise times are with 0.1 nF capacitors easily possible. Since 30 us rise times are fast enough for most applications, 1 nF was chosen as standard configuration.

## Temperature Stability Analysis
Temperature stability analysis was performed by setting the output current to 2 A and then recording the measured current until the power OP amp goes into overtemperature shutdown. According to the OPA 549 datasheet, the shutdown happens when a junction temperature of 160 °C is reached and end when a temperature of 140 °C is reached. With only small heatsinks installed and starting from room temperature, it took about 7 seconds until overtemp shutdown happened. The analysis and image generation was done using [this](https://github.com/menkueclab/GPA-FHDO/blob/master/analyze_temperature_stability.m) Matlab script. The input file for this Matlab script is the log of the terminal output. All other lines than the ones from the 'read' command need to be deleted manually. The log file should look like this:  
```
0x90fb  1.9982696 
0x90fa  1.9978774 
0x90fd  1.9990504 
0x90fb  1.9982696 
0x90fb  1.9982696 
0x90fd  1.9990504 
```

This graph shows the recorded current values including the shutdown phase
![](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/temperature_stability_test.jpg) 

This graph shows the recorded current values without the power down phase. We can observe, that the error over a temperature range from 20 °C to 160 °C is about 1 %.
![](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/temperature_stability_test_without_overtemp.jpg)

## Linearity Analysis

Linearity was evaluated by reading current values from the ADC via SPI while applying a ramp on the DAC (see ramp function in the supplied Arduino sample code). The analysis and image generation was done using [this](https://github.com/menkueclab/GPA-FHDO/blob/master/analyze_linearity.m) Matlab script. The input file for this Matlab script is the log of the terminal output. All other lines than the ones from the 'read' command need to be deleted manually. The log file should look like this:
```
0xa7ea  0.0000000 0x90d6  1.9838154
0xa7eb  0.0000000 0x90d8  1.9845963
0xa7ec  0.0000000 0x90da  1.9853783
0xa7ed  0.0000000 0x90da  1.9853783
0xa7ee  0.0000000 0x90db  1.9857693
0xa7ef  0.0000000 0x90da  1.9853783
0xa7f0  0.0000000 0x90db  1.9857693
0xa7f1  0.0000000 0x90db  1.9857693
0xa7f2  0.0000000 0x90de  1.9869399
```

INL was calculated from the current of DAC value plots by drawing a straight line from the minimum current to the maximum current point and then taking the difference between the straigt line and measured data.

![image4](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/INL%20LSB%202A.jpg)
![image5](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/INL%20LSB%206A.jpg)
![image6](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/line%202A.jpg)
![](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/line%20zoom%202A.jpg)
![image7](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/line%206A.jpg)
![](https://raw.githubusercontent.com/menkueclab/GPA-FHDO/master/documentation/line%20zoom%206A.jpg)

Calibration was performed over 33 points using first order lagrangian polynomials (linear interpolation). Using second order lagrangian polynomials would probably further improve linearity.


# Maximum ratings
| value | minimum | maximum |
| ------------- |:-------------| :-------------|
| VCC | 12 V | 25 V |
| Single Gradient Current | - 10 A | 10 A |
| Total Current | 0.2 A| 40 A |
| SPI supply voltage | 2.7 V | 6 V |
| SPI clock frequency | 100 kHz | 16 MHz |

# Parts list for version 1.3
Instead of the DAC80504RTER, the DAC80508RTER can also be used.
The rest same as Version 1.2.

# Parts list for version 1.2
| quantity | part type | manufacturer part name | digikey part id |
| ------------- |:-------------| :-------------| :-------------|
| 1 | 4-channel 16-bit DAC | DAC80504RTER | 296-51043-1-ND |
| 1 | 4-channel 16-bit ADC | ADS8684IDBTR | 296-39875-1-ND |
| 1 | SPI isolator | Analog Devices ADUM4150BRIZ | ADUM4150BRIZ-ND |
| 1 | LDO 5V TO220 | L7805CV | 497-1443-5-ND |
| 1 | LDO 12V SOIC12 | L78L12ABD-TR | 497-7767-1-ND |
| 4 | Heat sink | Aavid 530102B00150G | HS343-ND |
| 4 | Heat sink clip | Aavid 115000F00000G | 115000F00000G-ND |
| 4 | Coil connector | Molex 0026013115 | WM13112-ND |
| 4 | Coil connector plug | Molex 0039012040 | WM3701-ND |
| 1 | Power supply connector | Molex 0039301102 | WM21367-ND |
| 1 | Power supply connector plug | Molex 0039012100 | WM3704-ND |
| 16 | Contact pins | Molex 0039000047| WM2503-ND |
| 2 | RJ45 connector | 54602-908LF| 609-1046-ND |
| 4 | Shunt resistor | PWR163S-25-R200FE | PWR163S-25-R200FECT-ND |
| 8 | Power OP amp | TI OPA549T | OPA549T-ND |
| 1 | 2.5V reference | TI REF5025AIDR | 296-39165-1-ND |
| 4 | Differential OP amp | TI INA149AIDR | 296-30028-2-ND |
| 1 | Inverter | MC74HC1G04DTT1G | MC74HC1G04DTT1GOSCT-ND |
| 3 | Elko | UCD1V101MCL6GS | 493-6420-1-ND |
| 4 | Tantal Elko | T495C226K025ATE275| 399-18831-1-ND |
| 50 | Capacitor 10 uF | GRM21BR6YA106ME43L| 490-10515-1-ND |
| 4 | Hex standoff | Hex standoff M4 Nylon 12mm | 36-25522-ND |
| 4 | Hex nut | Hexagon nut M4 Nylon | 732-12638-ND |

Alternatives
| quantity | part type | manufacturer part name | digikey part id |
| ------------- |:-------------| :-------------| :-------------|
| 1 | Power supply connector | Molex 0039300100 | WM21355-ND |
| 4 | Coil connector | Molex 0039300040| WM21352-ND |
| 4 | Coil connector plug | 0039012045 | WM23701-ND |
| 16 | Contact pins | 0457503111 | WM3281CT-ND |

All other components are standard types.

# Assembly Instructions
1. Assemble the 5 V and 12 V LDOs plus their passive components first and test the result. The device should draw less than 100 mA.  
2. Assemble the 2.5 V reference voltage. There should be 2.5 V on pin 3 of the SV2 connector.  
3. Assemble the SPI opto-isolator and its passive components. Connect a SPI master to the device and check if the signals go through the opto-isolator.
4. Assemble the DAC and its passive components. It can be done with solderpaste and hot air. There should be 2.5 V on pin 1 of the SV2 connector. Connect an Arduino running the supplied test code to the device. Select channel 1 by typin "c1" in the terminal. Set the output current to 0 A by typing "s0" in the terminal. There should be 2.5 V SV1 pin 8. Repeat the test for the other channels.
5. Assemble the ADC and its passive components. The result can be tested with an Arduino running the supplied test code. Type "c1" in the terminal to select channel 1. Type in "d" in the terminal to enter read mode. The ADC value for channel 1 will be continously output on the terminal. Connect a know voltage to the input of ADC channel 1, for example the 2.5 V reference voltage. The ADC code should be approximately 0x8000.
6. Assemble the power output stages and run the calibration procedure.
