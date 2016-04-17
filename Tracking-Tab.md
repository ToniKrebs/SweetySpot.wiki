**Tracking Tab**

In the tracking tab you adjust different values that have a high influence on the calculation of the gap and stream value.

**(1) start point value:**

Sometimes you see on the top of the threshold image white pixel lines, the calculation doesn’t work then. To defined the start point of the calculation I implemented an extra value, the start point value. A value of ten means, from top of the image, the tenth horizontal pixel line will be used as the first pixel line for calculation.

**(2) frames median value:**

If you have dark camera images because of light conditions, it will produce more noise in the threshold image and the calculated gap/stream value will be jumping up and down. To solve this problem and make the stream and gap value stable, I just calculated the median from a specific number of gap and stream values and this number of gap and stream values you can adjust with this frames median value. From every frame this two values are calculated. We can also say number of gap and stream values are the same as number of camera frames.
The camera on the influx has a frame rate about 25-30 frames /second. If you set the frames median value to 30, 30 gap/stream values will be used to calculate the median gap/stream value. That also means, that roughly every second the user gap/stream value and the calculated gap/stream value will be compared.

**(3) gap value range:**

The gap value can vary in a certain range which can be defined by the user. If the gap value range is set to 2 for instance, the calculated gap value can be in a range from +/- 2 of the user defined gap value. If the calculated gap value is out of this range, the software will automatically adjust the amplitude until the gap value falls again within the defined range.

**(4) Amplitude+-:**

To bring the calculated gap value back to the user gap value, the software will step by step change the amplitude value of the machine. You define how big this change will be, normally +/- 0.1 is enough.

![](https://github.com/ToniKrebs/Media/blob/master/Sweetytab%20image/trackingtabphoto.PNG)