**SweetySpot alpha version**

- Automatically adjusts the amplitude
- If the stream value changed too much (the break-off point jumping up and down) SweetySpot will pause the sort. To be able to turn off the stream or to stop the sample run, a hardware upgrade is necessary.

- You don't have access to the source code but you have full acces to the GUI (Graphical User Interface). If you are familiar with Kivy (framework I use for the GUI), you can add your own buttons or make your own GUI. The complete structure of the GUI is in the SweetySpot_alpha.kv file.

**Not working:**

I realised there is a different behaviour of the program when you run it with the .exe file option. The access to the capture card settings is not working. Also to exit only the camera window isn't possible in the .exe file. If you want to exit, you need to close the whole program.

Maybe the source code will be avaible in the future and I show you how you can directly run the source
code with the python interpreter. But for this you need to install some dependencies. If I directly run the source code I don't have any problems with access to the capture card or stopping the capturing and close the camera window.