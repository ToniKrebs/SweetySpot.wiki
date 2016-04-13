**Tracking Tab**

In the tracking tab you adjust different values that have a high influence for the calculation of the gap and stream value.

**(1) start point value:**

Sometimes you see on the top of the threshold image white pixel lines, the calculation doesn’t work when. To defined the start point of the calculation I implement an extra value the start point value. A value from ten means, from top of the image, the tenth horizontal pixel line will use as the first pixel line for calculation.

**(2) frames median value:**

If you have dark camera images because of light conditions, it will produce more noise in the threshold image and the calculated gap/stream value will be jumping up and down. To solve this problem and make the stream and gap value stable, I just calculating the median from a specific number of gap and stream values and this number of gap and stream values can you adjust with this value. From every frame this two values are calculating. We can also say number of gap and stream values are the same as number of camera frames.
The camera on the influx has a frame rate about 25-30 frames /second. If you set the frames median value to 30, 30 gap/stream values will be use two calculating the median gap/stream value. Means also around every second the user gap/stream value and the calculated gap/stream value will be compared.

**(3) gap value range:**

Defines the range the calculated gap value can be without changing the amplitude automatically.
The range is the user gap input value +/- the gap value range, if the calculated gap value (live value) is out of those range the software will try to bring the calculated value back, falling in this range.

**(4) Amplitude+-:**

To bring the calculated gap value back to the user gap value, the software will change the amplitude value of the machine. You define how big this value will be, normally +/- 0.1 is enough.

![](https://github.com/ToniKrebs/Media/blob/master/Sweetytab%20image/trackingtabphoto.PNG)