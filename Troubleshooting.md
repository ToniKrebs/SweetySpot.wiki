**No camera capturing**	

-   make sure no other program is blocking the capture card 

-   check and/or install the driver for the capture card

-   test the camera signal with another program like VLC media player or ISpy to check that the capturing of the   camera is working, don’t forget to close the program to unblock the capture card later

**OpenCV error**

(OpenCV Error: Assertion failed (scn == 3 || scn == 4) in cv::cvtColor, file ..\..\..\opencv-2.4.12\modules\imgproc\src\color.cpp, line 3739)	

-   load one of the configuration files, just lower the constant-c slider value and press again the tracking button repeat this until it is working

-   sometimes during the first capturing, the program can crash because of an OpenCV error, I tried to solve the problem and normally everything worked but if you have a real problem ask me for the source code and I will send you the source code with install instruction


-   the problem will be solved with future updates  
