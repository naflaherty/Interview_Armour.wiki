<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/combined.jpg" alt = "combined logo" align="middle">

#Final Code Description

The final version of the code used for Interview Armour can be seen in the flowchart below:

<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/Code_flowchart.jpg" alt = "program flowchart" align = "center">

The program takes 10 readings from the luminosity sensor over 10 seconds. These are then filtered to remove any noise created by the DC component of the signal. This is a simple infinite impulse response filter that will remove any DC bias. A tutorial on this can be seen <a href = "http://sam-koblenski.blogspot.com/2015/11/everyday-dsp-for-programmers-dc-and.html"> here </a>here. A second filter is then applied to remove any impulse noise that could be present.

The number of peaks in the 10 second samples are then counted; the peaks correspond to the heart beats. If the number of heart beats falls into specific thresholds, the vibration motors are either switched on or off.