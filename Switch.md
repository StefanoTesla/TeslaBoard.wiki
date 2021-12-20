# Introduction to Ascom Switch

Ascom switch is used in obsevatory, and olso in mobile station, for turn on/off some devices, think about dew heater, flat box, or any thing you want, 
If your software support Ascom Switch you can olso read the state of an input, to be sure if do some action or not, if you want to build a flatbox, this board can help you using Ascom Switch as pwm output, only in the last time Ascom introduced CoverCalibration object, but the majority parts of software use Flat Field as Ascom Switch or in each two ways, so for the moment, CoverCalibration Device is not managed from this board.


In this current version [1.2.3]:

- Digital I/O is fully supported without any problems
- For PWM output please read this guide to configure it.

Analogic I/O can be supported writing some code but ESP32 has a non linear reading/writing analog sampling, so for the moment I don't think to use and try this "feature", but if you are good with C++ and arduino platform you can do it without any problems.


## How Setup Ascom Switch

In the `header.h` file you can find `#define _MAX_SWTICH_ID_ 6` where 6 are the Ascom Switch you will use.
At the state of art, if you need more than 6 pin, you need to operate olso in the switch.html page code, or just ask me.

Moving to `switchhandler.h` you will find an initial configuration and now we will go inside the code:

Switchs has this options:

-  `pin` -> Choose the GPIO where switch is plugged on!
-  `minValue` -> Min Value the switch can have (default is 0 and is set to 0 if Switch is Output)
-  `maxValue` -> Max Value the switch can have (default is 1 and is forced to 1 if Switch is Output)
-  `CanSet` -> Default: true, if true is output or pwm, if false is an input
-  `Step` -> Choose the step for change the value of Switch (default 1 and forced to 1 if is output)
-  `analog` -> Default is false, if true this switch is PWM
-  `pwmChannel` -> Default -1, the value can be 0..15 according to esp32 pwm channels


Raccomandation: if your `_MAX_SWTICH_ID_` is 6 you will have 6 switch to use, this will create an array and the array will start from 0 to 5, in the software you will have:

Switch[0], Switch[1], Switch[2], Switch[3], Switch[4], Switch[5].


***
 

### How set an Output Switch

For setting up an Ascom Switch as output, you just need to put this code

`  Switch[x].pin = y;`

Where:

- x is the switch name start from 0 to _MAX_SWTICH_ID_ - 1
- y is the GPIO where you will plug the output in according to your board pinout

Use a relay board due to avoid to damage the esp32 gpio!
***

### How set an Input Switch

For setting up an Ascom Switch as input, you just need to use the CanSet option and put to false

`Switch[x].pin = y;`

`Switch[x].CanSet = false;`

Where:

- x is the switch name start from 0 to _MAX_SWTICH_ID_ - 1
- y is the GPIO where you will plug the output

**WARNING: ESP32 accept 3.3V max in input! use a Clean Contact to prevent a damage**
**WARNING: The input will be setted as normal input witouth any pullup/pulldown internal resistor!**

***
### How set a PWM Output Switch

For setting up an Ascom Switch as PWM output, you just need to put this code

`  Switch[x].pin = y;`

`  Switch[x].analog = true;`

Where:

- x is the switch name start from 0 to _MAX_SWTICH_ID_ - 1
- y is the GPIO where you will plug the output in according to your board pinout


If you want you can add the "step" adding:

`  Switch[x].step = z;`

This data don't have any kind of check, so if you put a number higer than maximum value you risk to can't operate with the switch, in normal pwm output maximum in 1023, so you can put step 100, if you wanto to scale your output in 10 steps, or 10 for divide it in 100 step.
If you plan to use the output for a Flat Field maybe is better to keep the step to 1 so, your software can get the most accurate value for a prefect flat field.

Firmware will apply automatically a different PWM channel to each pin, but remind:

- all ESP32 (except some gpio) can all be PWM output, but esp32 have a maximum of 16 pwm channles.

For the moment all the pwm are with a 5kHz frequency with a resolution of 10bit, in total you will have a range from 0 to 1023.
***


### How change Switch name and description

You can easily do it from web browser, accessing to the web browser with the IP board, From the top header go to the Switch page, at the bottom of the page there's a buttom "Switch Setting" click there and you will be redirected to a page where you will have input field.
Change name and description, and click the save buttom.

This data will be stored in a setup.txt file on the esp32 flash, yo will never lost data until you wil flash the data partition on your esp32, if you plain that you can recover the file simply via http://ipaddres/setup.txt