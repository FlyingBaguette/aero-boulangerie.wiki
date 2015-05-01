# Designs
Information on the design of the aircraft will be linked here.

##Documentation
### Mechanical Design Documents

### Software Design Documents

### Hardware Design Documents


### Ideas Phase

#### Tech Ideas

Processor choices
* Arduino Pro - <https://www.sparkfun.com/products/10914>
* ARM M4 Development Kit - <http://www.farnell.com/datasheets/1880977.pdf>
* ARM M4 - <http://www.farnell.com/datasheets/1869644.pdf>

Software
* Sensors connected on I2C
* Motor control on PWM pins
* RTOS vs Super-loop

Electronics
* 3.3 volt electronics system, approx 12 volt for motors/batteries.
* 3x Gyros and accelerometers?: Allows a single fail/dodgy sensor on each and can continue to work well. Could be used to reduce noise too.
* Batteries: 11.1v 2500mah high output batteries. 3 cell.
* 4x motors: 880kv rated (not killer volts so no idea what the kv stands for). Calculated approx 5.5kg of lift power
* 4x servos/motors: to rotate main motor angle of attack.

Mechanical
* Body shape: capital I/H shape as discussed.
* Wings: 4 of them! (not made of bread)
* 4x Propellers: 1 foot 2 blade
* [Tiltwing sketch](http://i.imgur.com/VGyTaRm.png?1)

#### Feature ideas
* Parachute module: incase of power failure/motor damage/propeller damage.
* Camera, Regular and maybe even a thermal one in the very far future to help with S&R
* SD-card style ~~black~~bread box! for you know... bread related data logging!