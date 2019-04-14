## How to Make The Interview Armour Heart Rate Monitor

One can do as we have done and use a raw chip and bare electronics or can buy a 'plug and play' ready made chip/ breakout board.
There are a variety of ways to create a heart rate monitor, the one here is a suggestion but it must be noted that using a different sensor would require different code. 

Ideally this would have been configured into a PCB design, however time constraints prevented this from being the case, however this should not stop someone from doing this.

## Required Parts

* TSL2561 (we used the 'T' configuration)
* A mount adapter board (SOT23 Surface mount TO DIP ADAPTER) - converts the surface mount chip to through-hole
* IR LED
* Red LED
* 10Ω Resistor
* 100Ω  Resistor
* Wires
* Breadboard 


## How to Construct
_This step will be difficult if you do not have a microscope at your soldering station (if not impossible)_

* Solder the TSL2561 chip onto the  mounting board 
* Mark the location of the 'square' connecting pin - this is the Vin and the other pins can be referenced from here

<center><img src = "https://raw.githubusercontent.com/naflaherty/Interview_Armour/master/construction/images/sensor.jpeg" alt = "finished" width="400" align="sensor"/></center>

* Cut a breadboard to an appropriate size
* Solder a power line (this will take the 3.3V out from one of the RaspberryPi pins)
* Connect in parallel:
 
 The TSL2561

 A 10Ω resistor and the IR LED

 A 100Ω resistor and the red LED

* Make sure that the LEDs are lower that the chip and are tilted slightly towards it - this will help increase the signal
* Ensure that all of these share the same ground 
* Solder a wire to the SDA and SCL on the TSL2561

_**The chosen location of your heart rate monitor should be considered - ours is the finger and so the wires to connect to the RaspberryPi need to be long enough to reach the backpack**_

It is also possible to use some of the spare neoprene from the backpack to make a housing to prevent background light (although the sensor filters out 50Hz) and hold the sensor close to the finger.

<center><img src = "https://raw.githubusercontent.com/naflaherty/Interview_Armour/master/construction/images/HR1.jpg" alt = "HR Sensor" width="300" /></center>
<center><img src = "https://raw.githubusercontent.com/naflaherty/Interview_Armour/master/construction/images/HR2.jpg" alt = "HR Sensor" width="300" /></center>
<center><img src = "https://raw.githubusercontent.com/naflaherty/Interview_Armour/master/construction/images/HR3.JPG" alt = "HR Sensor" width="300" /></center>



