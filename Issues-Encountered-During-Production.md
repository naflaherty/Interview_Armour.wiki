<img src = "https://raw.githubusercontent.com/naflaherty/Interview_Armour/master/combined.jpg">

# Issues Encountered During Production 

During analysis of the output from the light sensor, a number of issues were discovered.

The raw signal output by the sensor is a voltage which is converted using code from the manufacturer, Texas Instruments, to a lux value.

From plotting both the raw output and the lux values in Matlab, it was clear that the heart rate that was expected to be present in the signal could not be seen.

<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/raw_voltage_plot.jpg" alt = "raw voltage signal">

A number of methods were used in the attempt to overcome this, including trying alternative sensors (a newer version of the luminosity sensor - TSL2591 and a MAX30100 pulse rate monitor) and various filters were applied to the raw and lux signals:
* median filtering
* moving average filtering
* DC component removal
* IIR filter

The output of the median and moving average filtering are shown below. Unfortunately, the peaks do not correspond to the heart rate which was measured using an Apple iWatch and was approximately 73 beats per minute.

<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/peak_median_filt.jpg" alt ="median filtered peaks" width="400" height="233"> <img src = "https://github.com/naflaherty/Interview_Armour/blob/master/mov_ave_filt.jpg" alt = "moving average filtered" width="400" height="233">
 
DC Component removal was applied to the raw voltage signal to remove any DC offset to allow more accurate counting of the heart rate peaks. 

<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/DC%20Corrected%20Plot.jpg" alt = "DC corrected signal" width="600" height="433">

Clearly, the heart rate cannot be seen in this signal. An infinite impulse response filter was applied to the output from the DC component removal signal. The intention of the IIR filter is to remove any random spikes in the signal that could be caused by the user inadvertently moving their finger while on the sensor. It was hoped by removing these peaks the heart rate signal would be seen. The output from this filtering step can be seen below:

<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/final_filtered.jpg" alt = "final filtered signal">

An algorithm was used to count the number of peaks present in the raw and filtered signals:

<img src = "https://github.com/naflaherty/Interview_Armour/blob/master/peak_comparison.jpg" alt = "peak comparison">

From analysis of this plot, the filtering did not produce the characteristic heart rate signal. This could be due to the signal being overwhelmed by the signal to noise ratio or the heart rate not being detected.



