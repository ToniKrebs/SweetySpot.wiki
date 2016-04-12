
***
Welcome to the SweetySpot wiki!

***

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=25KAZC6FRFGD2)

Quick Starter Guide  

1.	double click on the SweetySpot alpha exe file ,the program will execute 

2.	In the action bar click on config button and load a preconfigured setting file 70 or 100, also located in the SweetySpot folder, of course you can load your own file

3.	In the main tab click on tracking 

   Note: The library I use for capturing is OpenCV, sometimes for the first capturing it is necessary to click more   than    one time the tracking button, if this is not working go to the threshold tab and lower the c-constant slider  value,it will work.You should see a second window, showing you the captured camera image with the threshold

4.	Next step is to adjust the threshold, switch to the threshold tab and play with the c-constant value and with the block size slider, as long as you think you have a clear nice threshold image 

5.	The calculation of the gap and stream value happens between the two lines, so we have to adjust this to lines in the stream tab so that the stream is between this two lines 

6.	In the main tab you can see the calculated gap and stream value, for different nozzles it gives different values 70 nozzle is a gap value around 7-9 perfect

7.	If you think you have stable values and set the machine correct up, just put the live values in the text input field its done, to start the observation of the break-off point click the start observe button

![maintab](https://github.com/ToniKrebs/Media/blob/master/main%20tab.png)
#