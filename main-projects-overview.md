![](https://github.com/ToniKrebs/Media/blob/master/main%20project%20overview-2.png)


[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=25KAZC6FRFGD2)



**Explanation**

SweetySpot observes the break off point and automatically readjusts it by setting new values for the amplitude.You can also control with a little hardware upgrade the fluidic system of the influx to.
I like touchscreen's and install one with a raspberry pi, programm a little software "Fluy" to operate the fludic system of the influx with a touchscreen. Summary, I can control the fluidic of the Influx with the touchscrenn, SweetySpot or any other divice because I programm a litle server running on the Raspberry PI.

The Raspberry PI is controlling a kind of microcontroller, a Arduino Uno. My little c programm or so called "sketch" is running continuios on the Arduino. The sketch is doing the same like the controller inside the influx , switching to magnetic valves but know accessible and I can programm my own automatic startup,shutdown,debubble or what ever I want.
Everything on the influx will stay original and untouched. For downgrading just disconnect the two tubing’s and reconnect them to the originally installed valve.

With the access to the fluidic system of the Influx it was also possible to program a “secure mode” in SweetySpot. My software is recognizing a partial or full nozzle clock and tries to protect your sample and collection tubes. It automatically stops the fluidic main stream of the machine and changes the position of the WDU (robotic arm with holder of the collecting tubes) to avoid contamination of your collection tubes. At the same time, it stops the sample run to avoid losing any microliter of your sample. At the last step it could send an email or give a sms or a call to inform the operator that something went wrong.   



**Don’t forget,” In theory SweetySpot could be used for every droplet-based cell sorter, not just the BD influx.”**