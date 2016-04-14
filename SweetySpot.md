SweetySpot

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=25KAZC6FRFGD2)

Since years, BD Influx users are jealously watching the user friendly BD Aria Diva Software with Sweet Spot software. Now my new software development for droplet-based cell sorters closes the gap because it can do the same as Sweet Spot but is now available for the BD Influx and BD FACS Jazz. In theory it could be used for every droplet-based cell sorter with a camera watching the break-off point and an accessible communication protocol. My software observes and automatically readjusts the break-off point by setting new values for the amplitude.








![](https://github.com/ToniKrebs/Media/blob/master/sspot.ico)


benefits at a glance
-	written completely in python for maximum flexibility and fast update release
-	the key functions like image processing and calculation are in C with python bindings for maximum performance
-	works out of the box (possible in one folder or one file), meaning no software installation
-	works on all operating systems (Windows, Mac and Linux), currently for Windows avaiable
-	completely independent from the company operating software (for example the BD Sortware Software for the BD Influx)
-	keeps the break off point stable, protects your sample and collection tubes
-	no need for the operator to sit in front of the machine during long sorts

**Don’t forget,” In theory it could be used for every droplet-based cell sorter, not just the BD influx.”**



![](https://github.com/ToniKrebs/Media/blob/master/picture%20102.png)

**How it works**

A camera is used to observe the break off point. The images are captured as a so called array. (above picture from left first image). In the next step, the array image is transformed to an 8-bit greyscale image. The standard camera on the machine has a resolution about 640x480 pixels, so we have 307 200 pixels. Each pixel is represented in our greyscale image by an integer value in the range of 0 to 255 (8-bit deep greyscale image 28=256 possible values, but we use only values between 0 to 255). Now we set a threshold to our grey image, so that we can more easily calculate where the break off point is. The library I use for thresholding has different methods and types for setting a threshold. To get the best result and an almost noise free image, I use adaptive thresholding but I implemented every type of the thresholding method so that the user can decide what is the best for his needs. You can see the threshold image in the picture above (from left the second image). Thereby the values in the range of 0 to 255 are replaced with almost two possible values around 0 (black) and around 255 (white). In the picture above (from left picture 3 and 4), I extracted the pixel intensity values from our threshold image and exported them to Microsoft Excel (picture 3) to make it more clear. Picture 4 shows a cut-out of the excel sheet after all values close to zero were marked black (picture 4). With the pixel intensity values of 0 and 255 from the threshold image it is easier to calculate where the break off point is. With my own search algorithmic with simple math, I can calculate the stream position and the gap between the stream position and the first satellite drop, which are the necessary values to keep the break-off point stable. You can see the final processed image in the picture above from left, image 5. These two parameters are calculated for every camera frame (around 25-30 frames per second).
