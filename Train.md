## <div align="center">
Welcome To The Train Section Of The Thomas The Drank Engine Project!

![](https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/Train.png)
</div>



## Description
The train portion of Thomas the Drank Engine provides a means of transportation from the drink dispenser to the person who ordered it. The train uses Mbed RTOS to control the Bluetooth driving (Adafruit Bluetooth app) and the forward crash prevention. To control movement the Mbed contains 2 battery packs, a dual H-bridge, two dc motors, and a Bluetooth module. The forward crash prevention consists of the lidar thread to prevent movement forward when the train approaches something but allows the user to move in other directions. With both systems running, the train is capable of transporting multiple drinks in a timely manner.

## <div align="center">
![](https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/4180%20Train%20Block%20Diagram.jpg)
</div>

## Mechanical Design : Design & Assembly
The train mechanical files are in the train folder in the GitHub repository. The zip file has SolidWorks parts and the STL files. 

<div align="center">

![](https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/full_assembly_train_pict.png)

The train is composed of two main parts described below: The locomotive and the wagon.
</div>

###### Locomotive

<div align="center">

![](https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/locomotive_cad.PNG)
</div>

The locomotive holds the electronics responsible to make the train work. The hole in the front of the locomotive is for the sonar. Inside the locomotive, there are holes to stack up the batteries (2x AA Battery holder shown below) and a hole for the breadboard on the bottom. The batteries are stacked up on top of the breadboard. On the bottom of the breadboard, we added a cart-wheel for ease of driving. On the sides of the locomotive, we added two switches, for each battery source. Finally in the back of the locomotive, we added 2 holes to link the locomotive with the wagon. The only electronics the locomotive does not have are the motors for wheels, both located on the wagon.
It is important to note that the locomotive and wagon are connected with no degree of freedom on purpose as the wagon has the driving wheels for the train. 

###### Wagon

The wagon's main purpose is to hold the drinks that are distributed by the dispenser. The wagon can hold up to 3 drinks.

<div align="center"> 

![](https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/wagon_cad.PNG)

</div>

The wagon is 2 parts, left and right, glued together with superglue. On the bottom, a line helps with motor alignment. the wheels are on each side of the wagon. there is an attachment in the front of the wagon to attach with the train. 


## Components
For components we used the following, however you can use any you see fit:
* [Adafruit Bluefruit LE UART Friend](https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend)
* [Dual H-Bridges](https://www.pololu.com/product/713)
* [mbed - LPC1768](https://www.sparkfun.com/products/9564)
* [VL53L0X Lidar](https://www.adafruit.com/product/3317)
* [DC Motor x2](https://www.adafruit.com/product/3777?gclid=Cj0KCQiA2NaNBhDvARIsAEw55hjCqCBeKw6UU3dyguNBwELdqmWm6wfVoEP2BE5cVQVWTcyWBTnuRPQaAlXVEALw_wcB)
* [AA Battery Holder x2](https://www.amazon.com/LAMPVPATH-Battery-Holder-Leads-Wires/dp/B07T7MTRZX/ref=asc_df_B07T7MTRZX/?tag=hyprod-20&linkCode=df0&hvadid=385184478202&hvpos=&hvnetw=g&hvrand=15782274252684929964&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010937&hvtargid=pla-833432280659&psc=1&tag=&ref=&adgrpid=77282054623&hvpone=&hvptwo=&hvadid=385184478202&hvpos=&hvnetw=g&hvrand=15782274252684929964&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010937&hvtargid=pla-833432280659)

## Wiring
The train was built using the three schematics/tables below. The Bluetooth system attaches to an Mbed serial RX/TX pins for Bluetooth driving, the lidar system attaches to an I2C interface for crash prevention, and the motor driver attaches to various PWM and digital pins from the Mbed for motor control. With each of the three subsystems, there are two battery packs to connect to. One battery pack powers the Bluetooth, lidar, and Mbed, while the other supplies power to the DC motors. You can add more battery packs, but it is recommended that you give the DC motors their own because they draw more current which could cause devices being powered by the same battery pack to receive insufficient power.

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


## Code  
All code for the train can be found in the repository, simply import this project to the [Mbed Online Compiler](https://os.mbed.com/accounts/login/). The easiest approach is downloading the zip file that contains all the libraries and driver code necessary to run the project.

_main.cpp_ (driver code for train) 
```c++
#include "mbed.h"
#include "Motor.h"
#include "rtos.h"
#include "XNucleo53L0A1.h"
#include <stdio.h>
#define VL53L0_I2C_SDA   p28
#define VL53L0_I2C_SCL   p27
#define action pair<int,float>
#include <vector>
#include <utility>
 
 
using namespace std;

vector<action> previousMoves;

 
 //lidar pins
Serial pc(USBTX,USBRX);
DigitalOut shdn(p26);
DigitalOut myled(LED1);
DigitalOut myled2(LED2);
DigitalOut myled3(LED3);
DigitalOut myled4(p9);
Ticker objectDetect;
Timer _time;

//motor speeds
double leftSpeed = 0;
double rightSpeed = 0;

//return home feature
bool returnHome = false;


static XNucleo53L0A1 *board=NULL;

//motor pins
Motor m_left(p22, p23, p24); // pwm, fwd, rev
Motor m_right(p25, p29, p11); // pwm, fwd, rev

//bluetooth pins
Serial blue(p13,p14);

//create threads
Thread wheelsThread;
Thread lidarThread;

int lidarDistance = 500; 
bool noMove = false;
bool running = false;

void lidar(void)
{
    int status;
    uint32_t distance;
    DevI2C *device_i2c = new DevI2C(VL53L0_I2C_SDA, VL53L0_I2C_SCL);
    /* creates the 53L0A1 expansion board singleton obj */
    board = XNucleo53L0A1::instance(device_i2c, A2, D8, D2);
    shdn = 0; //must reset sensor for an mbed reset to work
    wait(0.1);
    shdn = 1;
    wait(0.1);
    /* init the 53L0A1 board with default values */
    status = board->init_board();
    while (status) {
        myled = 1;
        pc.printf("Failed to init board! \r\n");
        status = board->init_board();
    }
    //loop taking and printing distance
    while (1) {
        myled2 = 1;
        wait(.1);
        myled2 = 0;
        status = board->sensor_centre->get_distance(&distance);
        lidarDistance = distance;
        if (lidarDistance < 10)
        {
            lidarDistance = 500;   
        }
        if (status == VL53L0X_ERROR_NONE) {
            //pc.printf("D=%ld mm\r\n", distance);
            pc.printf("D=%ld\r\n", lidarDistance);
        }
        Thread::wait(10);
    }
    
}

//wheels thread that uses bluetooth switch statements to control an RC car
void wheels(void)
{    
    char bnum=0;
    char bhit=0;
    while(1) {
        if (blue.getc()=='!') {
            if (blue.getc()=='B') { //button data packet
                bnum = blue.getc(); //button number
                bhit = blue.getc(); //1=hit, 0=release
                switch (bnum) {
                    case '1': //1 button tiggers go home 
                        returnHome = true;
                        while(previousMoves.size() > 0)
                        {
                            action currentAction = previousMoves.back();
                            printf("\r\naction: %d, duration: %f\r\n",previousMoves.back().first,previousMoves.back().second);
                            previousMoves.pop_back();
                            wait(1.5);
                            switch (currentAction.first) {
                                case 0: //go forward
                                    m_left.speed(1);
                                    m_right.speed(1);
                                    wait(currentAction.second);
                                    m_left.speed(0);
                                    m_right.speed(0);
                                    break;
                                case 1: //go back
                                    m_left.speed(-1);
                                    m_right.speed(-1);
                                    wait(currentAction.second);
                                    m_left.speed(0);
                                    m_right.speed(0);    
                                    break;
                                case 2: //turn right
                                    m_left.speed(1);
                                    m_right.speed(-1);
                                    wait(currentAction.second);
                                    m_left.speed(0);
                                    m_right.speed(0);
                                case 3: //turn left
                                    m_left.speed(-1);
                                    m_right.speed(1);
                                    wait(currentAction.second);
                                    m_left.speed(0);
                                    m_right.speed(0);
                            }
                        }
                        returnHome = false;
                        break;
                            
                    case '5': //button 5 up arrow go forward
                        if (bhit=='1') {
                            if (!noMove) {
                                _time.reset();
                                _time.start();
                                leftSpeed = 1;
                                rightSpeed = 1;
                                m_right.speed(rightSpeed);
                                m_left.speed(leftSpeed);
                            }
                        } else {                               
                            pc.printf("stopping\r\n");
                            _time.stop();
                            float moveTime = _time.read();
                            printf("\r\n,time: %f\r\n", moveTime);
                            previousMoves.push_back(make_pair<int, float>(1, moveTime));
                            _time.reset(); 
                            
                            leftSpeed = 0;
                            rightSpeed = 0;
                            m_right.speed(rightSpeed);
                            m_left.speed(leftSpeed);
                            //add release code here
                        }
                        break;
                    case '6': //button 6 down arrow go backward
                        if (bhit=='1') {
                            pc.printf("starting\r\n");
                            _time.start();
                            running = true;
                            
                            leftSpeed = -1;
                            rightSpeed = -1;
                            m_right.speed(rightSpeed);
                            m_left.speed(leftSpeed);
                        } else {
                            
                            pc.printf("stopping\r\n");
                            _time.stop();
                            float moveTime = _time.read();
                            printf("\r\n,time: %f\r\n", moveTime);
                            previousMoves.push_back(make_pair<int, float>(0, moveTime));
                            _time.reset(); 
                            
                            
                            leftSpeed = 0;
                            rightSpeed = 0;
                            m_right.speed(rightSpeed);
                            m_left.speed(leftSpeed);
                            //add release code here
                        }
                        break;
                        
                    case '7': //button 7 left arrow cart goes left
                        if (bhit=='1') {
                            _time.start();
                            leftSpeed = -1;
                            rightSpeed = 1;
                            m_right.speed(rightSpeed);
                            m_left.speed(leftSpeed);
                            //add hit code here
                        } else {
                            pc.printf("stopping\r\n");
                            _time.stop();
                            float moveTime = _time.read();
                            printf("\r\n,time: %f\r\n", moveTime);
                            previousMoves.push_back(make_pair<int, float>(2, moveTime));
                            _time.reset(); 
                            
                            
                            leftSpeed = 0;
                            rightSpeed = 0;
                            m_right.speed(rightSpeed);
                            m_left.speed(leftSpeed);
                        }
                        break;
                    case '8': //button 8 right arrow turns car right
                        if (bhit=='1') {
                            _time.reset();
                            _time.start();
                            
                            leftSpeed = 1;
                            rightSpeed = -1;
                            m_right.speed(rightSpeed);
                            m_left.speed(leftSpeed);
                        } else {
                            pc.printf("stopping\r\n");
                            _time.stop();
                            float moveTime = _time.read();
                            printf("\r\n,time: %f\r\n", moveTime);
                            previousMoves.push_back(make_pair<int, float>(3, moveTime));
                            _time.reset(); 
                            
                            leftSpeed = 0;
                            rightSpeed = 0;
                            m_right.speed(rightSpeed);
                            m_left.speed(leftSpeed);
                            //add release code here
                        }
                        break;
                    default:
                        break;
                }
            }
        }
        Thread::wait(10); 
    }  
}


//Timer attached to check if car too close to something
void detectObject(void) {
    if (lidarDistance < 200) 
    {
        if (!noMove) {
            leftSpeed = 0;
            rightSpeed = 0;
            m_right.speed(rightSpeed);
            m_left.speed(leftSpeed);
            noMove = true;
        }    
    }
    else
    {
        noMove = false;
    }
}

//main thread that starts the RC car
int main() {
    objectDetect.attach(&detectObject, 0.001);
    wheelsThread.start(wheels);
    lidarThread.start(lidar);
}

```


## Train Improvements 
- Individual battery holders (currently glued)
- screwing train bottom 
- screw bottom wheel (currently glued) 
- connect cart with a stronger hitch connection (currently glued)
- motor holes so motors are perfectly aligned (allows for go home feature to return the cart to start point)
- less infill on train/cart for less weight
- stronger motors to move large drink load




