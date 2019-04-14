<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/combined.jpg" alt = "combined logo" align="middle">

# What Electronics Have Been Used?
Here is a list of the electronics used for this project:

1 x Raspberry Pi 3 <br/>
1 x TSL2561 <br/>
1 x Red LED <br/>
1 x IR LED <br/>
1 x 9V Battery <br/>
10 x 3V DC Disk Motors <br/>
1 x LM317T Voltage Regulator <br/>
3 x BC546 Bipolar Switching Transistors <br/>
1 x Omron Switch <br/>
2 x 100nF Capacitors <br/>
And Resistors of the following values in Ohms: <br/>
1 x 10 <br/>
1 x 100 <br/>
1 x 160 <br/>
1 x 240 <br/>
4 x 1k <br/>
4 x 10k <br/>

Interview Armour functions by measuring the heart rate of the user and then based on the value of the heart rate decides whether to turn on the motors in the backpack. The motors are grouped into three banks. Since the Raspberry Pi can only supply 60mA of current an additional analogue circuit is required in order to power the motors from an external battery as well as turn on each bank of motors individually. The circuit diagram can be seen below with capacitance values given in Farads and resistance values given in Ohms.     

![](https://github.com/naflaherty/Interview_Armour/blob/master/Circuit%20Diagram_3.1.png)

A variable voltage regulator, the LM317T, was used and the resistance values, R1 and R2, were chosen in order to create a stable 3V rail since the DC motors used are rated at 3V. The equation determining the resistance values is given below.

_V = 1.25(1 + R2/R1)_

V is the output voltage of the LM317T and R1 and R2 are the same resistors seen in the circuit diagram. 

The capacitors, C1 and C2, were chosen as 100nF is the standard decoupling capacitors in order to reduce noise from a power supply. 

The bipolar switching transistor, the BC546, was chosen in order to allow current to flow through the motors and power them from the external battery when a voltage from a GPIO pin is provided. If no voltage is provided from a GPIO pin then no current is allowed to flow and as such the motors stay turned off. Each bank of motors has a separate BC546 and is controlled by a separate GPIO pin allowing the banks to be turned on independently.

The Omron switch is used as an interrupt to turn on the the light sensor, the TSL2561, as well as the two LEDs. The TSL2561 will be discussed in more detail in a different section.

A PCB was created in order to house the electronics with reduced noise when compared to simply using a breadboard. The PCB schematics as well as a picture of the physical PCB is provided below.

![](https://github.com/naflaherty/Interview_Armour/blob/master/PCB_3.1.png) 

![](https://github.com/naflaherty/Interview_Armour/blob/master/PCB_Picture.jpg)



       