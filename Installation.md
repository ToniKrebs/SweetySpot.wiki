# ****Hardware****

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=25KAZC6FRFGD2)

**BD FACS Jazz cell sorter**

The Jazz cell sorter doesn't need an extra hardware installation because there is a built-in streaming server, which is streaming the camera video and the server is accessible.


**BD Influx cell sorter**

To use SweetySpot with the BD Influx cell sorter, you need to install a simple capture card on your PC,
inside of the PC (PC with the BD Sortware Software) are free PCI and PCIe slots for the capture card. Just plug in the capture card and install the driver. You also need a BNC cable to connect the capture card with the break-off camera out slot and may also a BNC to s-video or BNC to cinch adapter, this depends on your capture card because most cards don't have a BNC input connection for cameras today.


![Hardware for BD Influx cell sorter](https://github.com/ToniKrebs/Media/blob/master/influx%20sweetyspot%20hardware-2.png)

1.install the capture card on a free PCI or PCIe slot in your PC

2.connect one end of the BNC cable to one input port of the capture card 

3.connect the other end of the BNC cable to the output port of the camera monitor rack, behind this rack are input and output ports for the camera signal.

![](https://github.com/ToniKrebs/Media/blob/master/monitor%20camera%20front.PNG)![](https://github.com/ToniKrebs/Media/blob/master/back%20monitor%20rack%20camera.png)


note:

All you need you can find on Amazon. Unfortunately the 5$ USB-Video crappers aren't working with the OpenCV library for capturing.


## ****Software****

-installation is very easy, for the moment the source code is not available but maybe in the future

1. downloading the SweetySpot folder

2. generally that’s it. In this folder you find a SweetySpot alpha.exe file, just double click and the program will execute without any installation

3.to make it more easy you can make a short cut/link to this file on the desktop. Right-click on the file SweetySpot alpha.exe, click on short cut and move it to the deskop or connect it to the taskbar etc.

 ***note***: all files, resources and dependencies are in this folder. This makes SweetySpot independent from what you have installed on your machine so keep the SweetySpot alpha.exe file and all resource in this folder or the program won’t execute properly. You see, no installation is required. Check from time to time this website or follow me for new information and program updates on twitter.

4.have fun 
