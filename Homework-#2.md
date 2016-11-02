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
## 5.	The following information should be changed
### a.	ssid= “tusecurewireless”
### b.	identity= “Your AccessNet Username”
### c.	password= “Your private password”
## 6.	Press Ctrl-X to save and exit

## 7.	To test type:  sudo reboot and then you will be prompted to login again, lastly type: ifconfig

### a.	If it’s working properly, your wlan0 adapter will show a valid IP address

# Summary and FAQ

The instructions given will give you the basic information to correctly assemble the Raspberry Pi. If all the instructions were followed correctly your Pi now has the capability to have information inputted on it. According enter correct instructions can let your Pi can make sound and answer your questions.

Questions:
Why the Raspberry can get correct answers?

