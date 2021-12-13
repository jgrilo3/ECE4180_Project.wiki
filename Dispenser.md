## <div align="center">
Welcome To The Dispenser Section Of The Thomas The Drank Engine Project!

<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Dispenser/Media/Dispenser_pic.png" width="500"/>
</div>

## Description
This is a drink dispenser designed to hold multiple drinks with two selections and drop one when the train is close enough with a pending order. The dispenser is composed of an mbed, a Bluetooth LE module, an LCD, Sonar, and 2 solenoids with their driving MOSFETs.

## Mechanical Design: Design and Assembly

The dispenser has 3 legs, cut with an angle, so that the dispenser is slightly tilted. It has currently 2 rows for a choice of 2 different drinks.The top is made to hold the electronics as well as the solenoid placement to hold the cans. 

## <div align="center">

![](https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Dispenser/Media/dispenser_cad.PNG)

</div>

The dispenser was built by hand following the drawings t=of the dispenser CAD. Small changes to note: we changed the tilt of the dispenser slope as 45 degrees was too strong. The tilt is now 15 degrees. the dispenser was assembled by using wood glue. The electronics were glued using hot glue. The solenoids were tapped down to the correct height. The sonar is placed on the bottom of the dispenser, on the back leg of the dispenser. 
 
## Components
For components we used the following, however anything with similar specifications should work:
* [Adafruit Bluefruit LE UART Friend](https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend)
* [mbed - LPC1768](https://www.sparkfun.com/products/9564)
* [uLCD-144-G2 GFX](https://www.sparkfun.com/products/11377)
* [MOSFET boards](https://www.sparkfun.com/products/12959)
* [HC-SR04 Ultrasonic Sonar Distance Sensor](https://www.adafruit.com/product/3942)
* [Solenoid - 36v](https://www.sparkfun.com/products/10391)

## Wiring
The dispenser was designed based on the schematics and tables below. The Bluetooth and LCD modules attache to a Mbed serial RX/TX pins and the sonar system uses trigger and echo signals for train detection. With each of the three subsystems, there are two battery packs to connect to. 

<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Dispenser/Media/4180%20block%20diagram.png" height="500">
</div>

### Bluetooth
<div align="center">
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/Bluetooth.PNG" height="500">  
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Train/Images/BluetoothTable.PNG" height="200">
</div>

### Sonar
<div align="center">
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Dispenser/Media/sonar_table.png" height="200"> 
</div>

### LCD 
<div align="center">
<img src="https://github.com/jgrilo3/ECE4180_Project/blob/ECE4180_Project/Dispenser/Media/lcdtable.png" height="200"> 
</div>


## Code  
All code for the dispenser can be found in the repository, and can be imported to the [Mbed Online Compiler](https://os.mbed.com/accounts/login/). The easiest approach is downloading the zip file that contains all the libraries and driver code necessary to run the project.

_main.cpp_ (driver code for dispenser) 
```c++
#include "mbed.h"
#include "uLCD_4DGL.h"

Serial pc(USBTX, USBRX);
Serial dev(p28,p27);
DigitalOut led1(LED1);
DigitalOut led2(LED2);
DigitalOut led3(LED3);
DigitalOut led4(LED4);
DigitalOut sol1(p7);
DigitalOut sol2(p8);
uLCD_4DGL uLCD(p9, p10, p11);
DigitalOut trigger(p5);
DigitalIn echo(p6);
Timer sonar;

int main() {
    dev.baud(9600);
    int distance = 0;
    int correction = 0;
    
    uLCD.filled_circle(120, 6, 4, 0x333333);
    uLCD.text_width(3);
    uLCD.text_height(3);
    uLCD.text_mode(TRANSPARENT);
    uLCD.color(0xF40009);
    uLCD.locate(1,1);
    uLCD.printf("Coke");
    uLCD.locate(0,3);
    uLCD.color(0x008B47);
    uLCD.printf("Sprite");

    while(1) {
        while(dev.readable()) {
            int letter = dev.getc();
            if ((char) letter == 'c') {
                if ((char) dev.getc() == 'o') {
                    if ((char) dev.getc() == 'k') {
                        if ((char) dev.getc() == 'e') {
                            if ((char) dev.getc() == '\n'){
                                uLCD.filled_circle(10, 65, 3, 0x000000);
                                uLCD.filled_circle(10, 18, 3, 0xF40009);
                                sonar.reset();
                                sonar.start();
                                while (echo==2) {};
                                sonar.stop();
                                correction = sonar.read_us();
//                                printf("Approximate software overhead timer delay is %d uS\n\r",correction);
                                int i = 0;
                                while(1) {
                                    trigger = 1;
                                    sonar.reset();
                                    wait_us(10.0);
                                    trigger = 0;
                                    while (echo==0) {};
                                    sonar.start();
                                    while (echo==1) {};
                                    sonar.stop();
                                    distance = (sonar.read_us()-correction)/58;
                                    pc.printf(" %d cm \n\r",distance);
                                    if (distance < 25 && distance > 10) {
                                        uLCD.filled_circle(120, 6, 4, 0x00FF00);
                                        i++;
                                        if (i > 20){
                                            break;
                                        }
                                    } else {
                                        i = 0;
                                        uLCD.filled_circle(120, 6, 4, 0x333333);
                                    }
                                    wait(0.2);
                                }
                                uLCD.filled_rectangle(0, 13, 127, 55, 0xF40009);
                                uLCD.locate(1,1);
                                uLCD.color(0xFFFFFF);
                                uLCD.text_mode(TRANSPARENT);
                                uLCD.printf("Coke");
                                sol1 = 1;
                                led1 = 1;
                                wait(0.25);
                                sol1 = 0;
                                led1 = 0;
                                uLCD.locate(1,1);
                                uLCD.filled_rectangle(0, 13, 127, 55, 0x000000);
                                uLCD.color(0x880000);
                                uLCD.printf("Coke");
                                uLCD.filled_circle(120, 6, 4, 0x333333);
                            }
                        }
                    }
                }
            }
            if ((char) letter == 's') {
                if ((char) dev.getc() == 'p') {
                    if ((char) dev.getc() == 'r') {
                        if ((char) dev.getc() == 'i') {
                            if ((char) dev.getc() == 't') {
                                if ((char) dev.getc() == 'e') {
                                    if ((char) dev.getc() == '\n'){
                                        uLCD.filled_circle(10, 18, 3, 0x000000);
                                        uLCD.filled_circle(10, 65, 3, 0x008B47);
                                        sonar.reset();
                                        sonar.start();
                                        while (echo==2) {};
                                        sonar.stop();
                                        correction = sonar.read_us();
                                        int i = 0;
//                                        printf("Approximate software overhead timer delay is %d uS\n\r",correction);
                                        while(1) {
                                            trigger = 1;
                                            sonar.reset();
                                            wait_us(10.0);
                                            trigger = 0;
                                            while (echo==0) {};
                                            sonar.start();
                                            while (echo==1) {};
                                            sonar.stop();
                                            distance = (sonar.read_us()-correction)/58;
                                            pc.printf(" %d cm \n\r",distance);
                                            if (distance < 25 && distance > 10) {
                                                i++;
                                                uLCD.filled_circle(120, 6, 4, 0x00FF00);
                                                if (i > 20){
                                                    break;
                                                }
                                            } else {
                                                i = 0;
                                                uLCD.filled_circle(120, 6, 4, 0x333333);
                                            }
                                            wait(0.2);
                                        }
                                        uLCD.filled_rectangle(0, 60, 127, 105, 0x008B47);
                                        uLCD.locate(0,3);
                                        uLCD.color(0xFFFFFF);
                                        uLCD.text_mode(TRANSPARENT);
                                        uLCD.printf("Sprite");
                                        sol2 = 1;
                                        led2 = 1;
                                        wait(0.25);
                                        sol2 = 0;
                                        led2 = 0;
                                        uLCD.locate(0,3);
                                        uLCD.filled_rectangle(0, 55, 127, 105, 0x000000);
                                        uLCD.color(0x005514);
                                        uLCD.printf("Sprite");
                                        uLCD.filled_circle(120, 6, 4, 0x333333);
                                    }
                                }
                            }
                        }
                    }
                }
            }    
        }
    }
}


```


## Dispenser Improvements 
- Adding more rows or stacking rows for a larger selection of drinks
- Extending each row vertically to allow for more of a single drink 
- Improved stand (currently using breadboards to support the front legs)
- Stronger/better dropping mechanism (the current solenoids are a little finicky)
- better attachments for solenoids (currently taped down)
- make laser cuttable files to allow for better precision in the construction of the device
- fix weight issue on the back leg (It needs more weight)




