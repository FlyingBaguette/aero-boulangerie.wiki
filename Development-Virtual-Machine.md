## Introduction

The aero-dev is a virtual machine (VM) used for developing software on the AB. It is preconfigured with the necessary packages to help kick start your development.

## Requirements

- Virtual Box
- Virtual Box Extension Pack


## Included in the Aero-dev VM

- Eclipse C/C# Edition
 - CDT 
 - GNU ARM Plugins
- [ST Link](https://github.com/texane/stlink)
- Packages
 - Open JDK 
 - Git
 - [GCC ARM Toolchain](https://launchpad.net/~terry.guo/+archive/ubuntu/gcc-arm-embedded) (gcc-arm-none-eabi)

## Credentials

Username: aero
Password: boulangerie 

## Mirrors
[Mirror 1](https://copy.com/qlJGygSdlHhoGncb)


## References

Guides used to help configure VM

http://vedder.se/2012/07/get-started-with-stm32f4-on-ubuntu-linux/

http://www.carminenoviello.com/en/2014/12/28/setting-gcceclipse-toolchain-stm32nucleo-part-1/

https://www.youtube.com/watch?v=HKX12hJApZM

## New VM Image
These notes are purely to document the process that was followed to build configure the VM image.

`sudo apt-get update` 
`sudo apt-get install default-jdk`     
`sudo apt-get install xorg-video-abi-15 xserver-xorg-core`    
`sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11`  
`cd ~`  
`sudo wget http://archive.eclipse.org/technology/epp/downloads/release/helios/SR2/eclipse-cpp-helios-SR2-linux-gtk.tar.gz`  
`sudo tar xvf eclipse-cpp-helios-SR2-linux-gtk.tar.gz`  
`sudo rm eclipse-cpp-helios-SR2-linux-gtk.tar.gz`  
`sudo nano /usr/share/applications/eclipse-mars.desktop`  
`
[Desktop Entry]
Encoding=UTF-8
Exec=/home/aero/eclipse/eclipse
Icon=/home/aero/eclipse/icon.xpm
Type=Application
Terminal=false
Comment=Eclipse Integrated Development Environment
Name=Eclipse Luna
GenericName=eclipse-4.5
StartupNotify=false
Categories=Development;IDE;Java;
`   
