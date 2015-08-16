## Introduction

The aero-dev is a virtual machine (VM) used for developing software on the AB. It is preconfigured with the necessary packages to help kick start your development.

## Requirements

- Virtual Box
- Virtual Box Extension Pack


## Included in the Aero-dev VM

- Eclipse C/C# Edition
 - CDT 
 - GNU ARM Plugins
- [QST Link](http://vedder.se/wp-content/uploads/2012/07/qstlink2.zip)
- Packages
 - Open JDK 
 - Git
 - [GCC ARM Toolchain](https://launchpad.net/~terry.guo/+archive/ubuntu/gcc-arm-embedded) (gcc-arm-none-eabi)

## Credentials

Username: aero
Password: boulangerie 

## Mirrors
[Mirror 1](https://copy.com/Jc4WdaeA82mQmx9y)

## Flashing onto the board
Open terminal

`sudo ./toolchain/st-link/st-util`

Open new tab

cd to project folder where .elf binary is (make sure to rebuild it after code changes!)
`arm-none-eabi-gdb BINARYNAME.elf`

In the gdb console set the target
`tar ext :4242`

Load the binary and run

`load`  
 
`run`          
Yes to restart the program from the start
`y`  

## Permissions Issue with running stlink-util not as root
If you run into the following error when executing st-link from Eclipse:   
`aero@aero-dev:/usr/local/bin/toolchain/stlink$ st-util`   
`2015-08-06T23:08:16 WARN src/stlink-usb.c: Error -3 (Permission denied) opening ST-Link/V2 device 002:003`   

Then chmod 777 the device that the error message relates too (in this case 002 003)
`sudo chmod 777 /dev/bus/usb/002/003`   

After that st-util should work without running as root. This will only last until the next boot.


## References

Guides used to help configure VM

http://vedder.se/2012/07/get-started-with-stm32f4-on-ubuntu-linux/

http://www.carminenoviello.com/en/2014/12/28/setting-gcceclipse-toolchain-stm32nucleo-part-1/

http://www.carminenoviello.com/en/2015/06/22/running-freertos-stm32nucleo-free-gcceclipse-toolchain/

https://www.youtube.com/watch?v=HKX12hJApZM

https://github.com/libopencm3/libopencm3-examples

http://gpio.kaltpost.de/?page_id=148#Installing_the_Binary

https://pixhawk.org/dev/nuttx/building_and_flashing_console

http://embeddedprogrammer.blogspot.co.uk/2012/09/stm32f4discovery-development-with-gcc.html


## New VM Image
These notes are purely to document the process that was followed to build configure the VM image.

`sudo apt-get update` 
`sudo apt-get install default-jdk git`     
`sudo apt-get install xorg-video-abi-15 xserver-xorg-core`    
`sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11`  
`cd ~`  
`mkdir toolchain`  
`cd toolchain`  
`wget http://www.mirrorservice.org/sites/download.eclipse.org/eclipseMirror/technology/epp/downloads/release/mars/R/eclipse-cpp-mars-R-linux-gtk.tar.gz`  
`sudo tar xvf eclipse-cpp-mars-R-linux-gtk.tar.gz`  
`sudo rm eclipse-cpp-mars-R-linux-gtk.tar.gz`  
`sudo nano /usr/share/applications/eclipse-mars.desktop`  
`
[Desktop Entry]
Encoding=UTF-8
Exec=/home/aero/toolchain/eclipse/eclipse
Icon=/home/aero/toolchain/eclipse/icon.xpm
Type=Application
Terminal=false
Comment=Eclipse Integrated Development Environment
Name=Eclipse Luna
GenericName=eclipse-4.5
StartupNotify=false
Categories=Development;IDE;Java;
`   
`sudo add-apt-repository ppa:terry.guo/gcc-arm-embedded`
`sudo apt-get update`
`sudo apt-get install gcc-arm-none-eabi`
`sudo apt-get install build-essential git flex bison libgmp3-dev libmpfr-dev libncurses5-dev libmpc-dev autoconf texinfo libtool libftdi-dev libusb-1.0-0-dev zlib1g zlib1g-dev python-yaml`  
`git clone git://openocd.git.sourceforge.net/gitroot/openocd/openocd`  
`cd openocd`   
`./bootstrap`   
`./configure --enable-maintainer-mode --disable-option-checking --disable-werror --prefix=${PREFIX} --enable-dummy --enable-usb_blaster_libftdi --enable-ep93xx --enable-at91rm9200 --enable-presto_libftdi --enable-usbprog --enable-jlink --enable-vsllink --enable-rlink --enable-stlink --enable-arm-jtag-ew`  
`make`   
`sudo make install`  
`cd ..`  
`wget http://vedder.se/wp-content/uploads/2012/07/qstlink2.zip`  
`UN ZIP and change into folder!`  
`qmake-qt4`  
`make`  
`sudo make install`  
`sudo reload udev`  