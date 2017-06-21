# Designs
Information on the design of the aircraft will be linked here.

## Documentation
### Mechanical Design Documents



### Software Design Documents
[Software Requirement Spec](https://github.com/FlyingBaguette/aero-boulangerie/blob/master/docs/requirement-specs/Software-requirements-specification.md)
### Hardware Design Documents
[Hardware Requirement Spec](https://github.com/FlyingBaguette/aero-boulangerie/blob/master/docs/requirement-specs/hardware-requirement-specs.md)

### Ideas Phase

#### Tech Ideas
This section is a rough collection of options we have for the design of the AB, along with comments on the pros and cons of this.

Processor choices
* Arduino Zero - <http://www.arduino.cc/en/Main/ArduinoBoardZero>
  * Price: unknown at present
  * ARM Core M0+ core
  * 32 Bit CPU with 48MHz clock speed.

* ARM M4 Development Kit - <http://www.st.com/web/en/catalog/mmc/FM141/SC1169/SS1577/LN1877/PF260049><http://www.farnell.com/datasheets/1880977.pdf> <https://youtu.be/g3p6iX_RpEc>
 - Very handy doc showing pin layout, dimensions, setup etc. <http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/DM00105823.pdf>
 - Tutorial on how to setup Eclipse with this dev kit - <http://www.carminenoviello.com/en/2014/12/28/setting-gcceclipse-toolchain-stm32nucleo-part-1/>

* ARM M4 - <http://www.farnell.com/datasheets/1869644.pdf>
  * Price ~£7
  * Current draw in the datasheet quotes 10uA/MHz, running at the max 100MHz would be 10mA without considering power saving techniques available.
  *  Sleeping current draw 12uA - 42uA, depending on what level of shutdown configured.
  *  Datasheet - <http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/DM00115249.pdf> 

Software
* Sensors connected on I2C, need to get some idea on speed vs data required vs amount of I2C devices.
* Motor control on PWM pins
* RTOS vs Super-loop, i'd imagine the former would be better but could do a half house and use timer based interrupts during a Super-loop.

Electronics
* 3.3 volt electronics system, approx 12 volt for motors/batteries.
* 3x Gyros and accelerometers?: Allows a single fail/dodgy sensor on each and can continue to work well. Could be used to reduce noise too. We should research any blog posts into the performance so we don't "buy cheap buy twice".
 *  MPU-9250 Breakout board containing gyro + accelerometer + compass (Chosen for V0.1 [Datasheet](https://moderndevice.com/wp-content/uploads/2014/09/PS-MPU-9250A-01.pdf))
 *  MPU-9150 Breakout board containing gyro + accelerometer + compass http://www.hobbytronics.co.uk/datasheets/PS-MPU-9150A.pdf
  *  MPU-6050 Breakout board, can cost as low as £3! gyro + accelerometer and can be setup to communicate to a compass/magnometer for you! http://playground.arduino.cc/Main/MPU-6050
  *  STMicroelectronics LSM9DS0 Accelerometer, Gyroscope & Magnetometer, 3-axis, 0 → 400 kHz I2C, SPI - http://uk.rs-online.com/web/p/accelerometer-ics/8399480/
* Radio communications
  *  ZULU-868 <http://cpc.farnell.com/rf-solutions/zulu-868/rf-transceiver-module-868mhz-2km/dp/RF00391>
* LED: To have normal aircraft style navigation lights (e.g. green and red ones). Also helps with which way is pointing forward!
* GPS and electronic compass for flight planning.
* Batteries: 11.1v 2500mah high output batteries. 3 cell.
* 4x motors: 880kv rated (not Kilovolts so no idea what the kv stands for). Calculated approx 5.5kg of lift power
  * Control : DSpix ~ 50p,  ESC (eletronic speed contollers) ~ £20 - 40 depending on spec
* 4x servos/motors: to rotate main motor angle of attack.
  * Example servo I found at work, very powerful but high current consumpsion! <http://www.amazon.co.uk/Neewer%C2%AE-Power-1501MG-17kg-cm-High-Torque/dp/B00EDGYVT8>
* GPS: Spoke to my collegue at work and this is the best GPS around for under £300 and only costs 30! Google Ultimate GPS Breakout – 66 Chan w/10hz Updates Genuin Adafruits.

Mechanical
* Body shape: capital I/H shape as discussed.
* Wings: 4 of them! (not made of bread)
* 4x Propellers: 1 foot 2 blade
* Tiltrotor sketch (Chosen design)![alt text](http://i.imgur.com/yAlfD3J.png "Tiltrotor")
* Tiltwing sketch: ![alt text](http://i.imgur.com/VGyTaRm.png?1 "Tiltwing") 
* GF - Had thought about this in the past but was not sure how the aero would react with both the motor and wing moving.

#### Feature ideas
* Parachute module: incase of power failure/motor damage/propeller damage.
* Camera, Regular and maybe even a thermal one in the very far future to help with S&R
* 3G/4G module for remote coms? 2.4GHZ for local coms? other options e.g. wifi for quick upload of flight data and local coms etc? 
* SD-card style ~~black~~bread box! for you know... bread related data logging!