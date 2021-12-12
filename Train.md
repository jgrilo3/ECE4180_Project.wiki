## <div align="center">
Welcome To The Train Section Of The Thomas The Drank Engine Project!

![](https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/Train.png)
</div>



## Description
The train portion of Thomas the Drank Engine provides a means of transportation from the drink dispenser to the person who ordered it. The train uses mbed RTOS to control the Bluetooth driving (Adafruit Bluetooth app) and the forward crash prevention. To control movement the mbed contains 2 battery packs, a dual H-bridge, two dc motors, and a Bluetooth module. The forward crash prevention consists of the lidar thread to prevent movement forward when the train approaches something but allows the user to move in other directions. With both systems running, the train is capable of transporting multiple drinks in a timely manner.

## Mechanical Design Section
###### Design and Assembly
Talk about train design, say where are files n the github 

2 parts of train: train with electronic, cart with motors 
Assemble with glue, 2 switch on side for on off
cute picture of train here 


Now mention beer cart, how to assemble (super glue baby)
cute pictures 
How put them together (here glue but screws and nuts wold be perfect)
picture junction?

## Components
For components we used the following, however you can use any you see fit:
* [Adafruit Bluefruit LE UART Friend](https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend)
* [Dual H-Bridges](https://www.pololu.com/product/713)
* [mbed - LPC1768](https://www.sparkfun.com/products/9564)
* [VL53L0X Lidar](https://www.adafruit.com/product/3317)
* [DC Motor x2](https://www.adafruit.com/product/3777?gclid=Cj0KCQiA2NaNBhDvARIsAEw55hjCqCBeKw6UU3dyguNBwELdqmWm6wfVoEP2BE5cVQVWTcyWBTnuRPQaAlXVEALw_wcB)
* [AA Battery Holder x2](https://www.amazon.com/LAMPVPATH-Battery-Holder-Leads-Wires/dp/B07T7MTRZX/ref=asc_df_B07T7MTRZX/?tag=hyprod-20&linkCode=df0&hvadid=385184478202&hvpos=&hvnetw=g&hvrand=15782274252684929964&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010937&hvtargid=pla-833432280659&psc=1&tag=&ref=&adgrpid=77282054623&hvpone=&hvptwo=&hvadid=385184478202&hvpos=&hvnetw=g&hvrand=15782274252684929964&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010937&hvtargid=pla-833432280659)

## Wiring
### Bluetooth
<div align="center">
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/Bluetooth.PNG" width="700" height="500">  
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/BluetoothTable.PNG" width="500" height="200">
</div>


### Dual H-Bridge Driver
<div align="center">
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/MotorDriver.PNG" width="750" height="500">  
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/MotorDriverTable.PNG" width="550" height="270">
</div>


### Lidar
<div align="center">
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/Lidar.PNG" width="750" height="500">
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/LidarTable.PNG" width="650" height="200">
</div>



## Train Improvements 
- Individual battery holders (currently glued)
- screwing train bottom 
- screw bottom wheel 
- assemble cart with a stronger connection for the train (screws again?)
- motor holes so motors are perfectly aligned
- less infill on cart/ better motors as slight heavy 




