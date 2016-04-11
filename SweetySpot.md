SweetySpot

Since years, BD Influx users are jealously watching the user friendly BD Aria Diva Software with Sweet Spot software. Now my new software development for droplet-based cell sorters closes the gap because it can do the same as Sweet Spot but is now available for the BD Influx and BD FACS Jazz. In theory it could be used for every droplet-based cell sorter with a camera watching the break-off point and an accessible communication protocol. My software observes and automatically readjusts the break-off point by setting new values for the amplitude. Droplet based cell sorters work with liquid which is pressed through a nozzle with a specific diameter.The pressed stream is broken up into single drops. This break-off point is very important and has to be stable through the whole time of sorting. Before sorting this break-off point has to be defined and the cell sorter calibrated. The operator has to calculate the time a particle needs from the measurement point to this break-off point, the so-called drop delay. Obviously this point needs to be stable during the sort because it defines which drop with your particle inside will be deflected and collected in a tube. But only if the drop delay was calculated correctly. Otherwise the charged drop is empty or a particle is inside you don’t want to be sorted.









![](https://github.com/ToniKrebs/Media/blob/master/sspot.ico)


benefits at a glance
-	written completely in python for maximum flexibility and fast update release
-	the key functions like image processing and calculation are in C with python bindings for maximum performance
-	works out of the box (possible in one folder or one file), meaning no software installation
-	works on all operating systems (Windows, Mac and Linux), currently for Windows avaiable
-	completely independent from the company operating software (for example the BD Sortware Software for the BD Influx)
-	keeps the break off point stable, protects your sample and collection tubes
-	no need for the operator to sit in front of the machine during long sorts
