# LogViewer

![image](https://user-images.githubusercontent.com/7026911/193412100-5cdb3b51-1e33-4eaa-94cd-6ca07aede43b.gif)

![image](https://user-images.githubusercontent.com/7026911/193409739-346562ec-468c-431b-8e8c-8d23222de9a7.png)
![image](https://user-images.githubusercontent.com/7026911/193409795-38f96602-be4c-4395-95a3-c46852767fae.png)


***
# Manual
### Description
The LogViewer read and present up to 4 columns from a specific log files that already written by the radio to /LOGS folder on the sd-card

### Note
* Original Author: Herman Kruisman (RealTadango) (original version: https://raw.githubusercontent.com/RealTadango/FrSky/master/OpenTX/LView/LView.lua)
* Current Author: Offer Shmuely
* Date: 2022

### Installing
* copy file: /SCRIPTS/TOOLS/LogViewer.lua
* copy dir (dir with **all** files): /SCRIPTS/TOOLS/LogViewer

***

### Selecting log files
Note:

This logviewer show only log with data, usable data, there is no point to show a graph of straight lines.
<br>
To that it use the following techniques:

* ignore short log file (less than 60 second)
* ignore log file that all the telemetry was without any change, 
* when showing the graph itself, ignoring specific sensors/switches that did not changed their value during the flight



![image](https://user-images.githubusercontent.com/7026911/193409667-75e314ab-06cb-4136-a18f-88647755c755.png)

### Filtering by model or date
![image](https://user-images.githubusercontent.com/7026911/193409686-4fff1c25-229a-419e-8a2a-e64e703a4fc2.png)


### Selecting sensors
![image](https://user-images.githubusercontent.com/7026911/193409707-1020eebe-f2af-4d83-b0a9-a138aad4aca3.png)

### Analyzing log file full data 
![image](https://user-images.githubusercontent.com/7026911/193409719-bd1b2f27-ad19-452b-b042-bba85822a5c1.png)




### Controlling the graph
* Zoom - Elevator (Right Stick up/down) 
* Scroll right left - Aileron (Right Stick right/left) 
* Move cursor - Ruder (Left Stick right/left) 

![image](https://user-images.githubusercontent.com/7026911/193409739-346562ec-468c-431b-8e8c-8d23222de9a7.png)