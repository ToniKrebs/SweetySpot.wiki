![](https://github.com/ToniKrebs/Media/blob/master/main%20project%20overview-2.png)


[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=25KAZC6FRFGD2)

**How to bring the Influx closer to state of the art?**

Generally, the fluidics system of almost all Cell-Sorters can be operated through software. Unfortunately, with Influx it isn’t possible. I did a little hardware modification to make it possible on our influx one. I installed a simple relay, connected it to the fluidic operating circuits of the influx and to a network (allows also connecting through Ethernet, w-lan, microcontroller, computer etc.). Now we have an influx with a software which observes the break off point and automatically readjusts it by setting new values if the break-off point changes and with the hardware modification, we can additionally operate the fluidic system with SweetySpot. With the access to the fluidic system of the Influx it was also possible to program a “secure mode” in SweetySpot. My software is recognizing a partial or full nozzle clock and tries to protect your sample and collection tubes. It automatically stops the fluidic main stream of the machine and changes the position of the WDU (robotic arm with holder of the collecting tubes) to avoid contamination of your collection tubes. At the same time, it stops the sample run to avoid losing any microliter of your sample. At the last step it could send an email or give a sms or a call to inform the operator that something went wrong. The future plan is it to change two magnetic valves on the Influx, so that I can program an automatic fluidics system, such as automatic start-up, automatic debubbling, automatic washing steps and so on. But don’t be afraid. Everything on the influx will stay original and untouched. For downgrading just disconnect the two tubing’s and reconnect them to the originally installed valve.   

**Explanation**

SweetySpot is checking the break of point and you can control with a little hardware upgrade the fluidic system to.
I like touchscreen's and install one with a raspberry pi, programm a little software "Fluy" to operate the fludic system of the influx with a touchscreen. Summary, I can control the fluidic of the Influx with the touchscrenn, SweetySpot or any other divice because I programm a litle server running on the Raspberry PI.

The Raspberry PI is controlling a kind of microcontroller, a Arduino Uno. My little c programm or so called "sketch" is running continuios on the Arduino. The sketch is doing the same like the controller inside the influx , switching to magnetic valves but know accessible and I can programm my own automatic startup,shutdown,debubble or what ever make sence.


**Don’t forget,” In theory SweetySpot could be used for every droplet-based cell sorter, not just the BD influx.”**