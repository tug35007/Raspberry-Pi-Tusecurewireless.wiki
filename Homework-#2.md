# Project Objective:
For this project our objective was to set up the Raspberry Pi to be connected to Temple's secure wireless network. We expected this to be more difficult than connecting to an average home network because of the security measures Temple has put in place. 

# Components needed:
Serial to USB cable
The assembled Raspberry Pi
SD card
Headphone or Speaker

# Software & download link:
Windows XP or Mac OS PL2303 drivers  https://www.adafruit.com/product/954
OpenSSL  https://slproweb.com/products/Win32OpenSSL.html
Libconv   http://gnuwin32.sourceforge.net/packages/libiconv.htm

# Set up Procedure:
Setting up tusecurewireless for your raspberry Pi:

‐The first step is go to www.adafriut.com/product/954,

‐download driver, which is called MacOS PL2303 drivers.

‐Then, click on the black apple, so you can check your Mac machine system that makes sure you

have 10.9 to 10.11.

‐Once you click on this file that in your folder, you will see the PKG file, and double click this file.

‐The next step is you need to do administration password allow the system to install the software

and do the installation that you have to restart the machine.

‐After that, it shows that registering updated components that take a little while. For check whether

your driver is installed correctly, you can plug the USB driver into the port on your Mac machine

and you can click the black apple and then click on about this Mac.

‐Next, click the system report, and click the USB on the hardware section. You will see a category of

USB 2.0, which means you have successfully installed the drivers for USB to serial cable.

The next thing you need to do is to make sure you do the connection correctly: that red wire

connect the first peg, black wire connect with the third peg, white wire connect with the fourth

peg, and green wire connect with the fifth peg. After this is set up, connect your raspberry pi to

your computer.



## 1.	 Startup Raspberry Pi by using putty
### a.	You must connect through the serial port
i.	You can find your comp port by right clicking on the start menu and then Device Manager. Your speed will be 115200.
## 2.	Login by using the username: pi and the password: raspberry
## 3.	To see the list of available networks type:
### a.	iwlist wlan0 scan
i.	The Wi-Fi name will be listed after ESSID:
## 4.	Type the following code
### a.	sudo nano /etc/wpa_supplicant/wpa_supplicant.conf 
### b.	Here you will be able to put in the information for TU securewireless
iconv –t UTF‐16LE | openssl md4”, and hit on return.
## 5.	The following information should be changed
### a.	ssid= “tusecurewireless”
### b.	identity= “Your AccessNet Username”
### c.	password= “Your private password”
## 6.	Press Ctrl-X to save and exit

## 7.	To test type:  sudo reboot and then you will be prompted to login again, lastly type: ifconfig

### a.	If it’s working properly, your wlan0 adapter will show a valid IP address

# Summary and FAQ

The instructions given will give you the basic information to correctly assemble the Raspberry Pi. If all the instructions were followed correctly your Pi now has the capability to have information inputted on it while connceting to the internet. 

Questions:
Can I have my raspberry pi connected to more than one network?

Answer:
Yes, your raspberry pi can add networks to it. This can be done in the same process as above.

