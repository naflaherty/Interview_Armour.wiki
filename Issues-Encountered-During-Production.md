#Issues Encountered During Production 

During analysis of the output from the light sensor, a number of issues were discovered.

The raw signal output by the sensor is a voltage which is converted using code from the manufacturer, Texas Instruments, to convert the voltage to a lux value.

From plotting both the raw output and the lux values in Matlab, it was clear that the heart rate that was expected to be present in the signal could not be seen.

A number of methods were used in the attempt to overcome this;
new sensors were tried (a newer version of the luminosity sensor - TSL2591 and a MAX30100 pulse rate monitor)
various filters were applied:
* DC component removal
* IIR filter
* median filtering
* moving average filtering


