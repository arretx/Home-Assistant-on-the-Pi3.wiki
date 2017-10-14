This document outlines my first experience with a Raspberry Pi 3 from unboxing to installation to configuration and implementation of Home Assistant.  I began this project with zero experience with the Pi, and a very limited understanding of Home Assistant.

### Environment

- MacBook Air 13" Early 2014 running OSX Sierra 10.12.6
- Raspberry Pi 3 Model B
- 32 GB SD card  
- ASUS HDMI display
- Logitech USB Mouse
- Logitech USB Keyboard
- Apple Airport

### Activity Log

## Raspberry Pi 3

#### 10/05/2017

- Unboxed the [Raspberry Pi 3 Kit](https://www.amazon.com/gp/product/B01C6Q2GSY/ref=oh_aui_detailpage_o02_s01?ie=UTF8&psc=1) purchased through Amazon.com by [CanaKit](www.canakit.com)  
- Activated Canakit warranty [Canakit Warranty](www.canakit.com/warranty)
- Downloaded the most recent [CanaKit Quick-Start PDF Guide](https://www.canakit.com/quick-start/pi)
- Mounted the PI to the bottom of the case.
- Attached the included heat sinks to the CPU and on-board memory chip.
- Assembled the rest of the case.
- Installed the MicroSD card.
- Connected the HDMI cable to the Pi and the display.
- Connected provided power supply to the power strip, then to the Pi.
- Noticed the mouse light was on, but failed to see anything on the screen.  Monitor input selection was incorrect.

**Time: 10:50PM**

- Corrected input selection and the NOOBS v2.1 Nov 24 2016 screen was waiting for me.
- Researched current NOOBS version to actually be 2.4.4
- Began installation of NOOBS v2.1 as instructed.

**Time: 11:02PM**

- Software installation complete.  Not too bad.  12 minutes.  Now we dive in.
- Connected to local WIFI network.
- Set the Pi's configuration settings including Locale, TimeZone, etc.
- Rebooted.
- Opened Terminal to check the release date of Raspbian  ```$ cat /etc/os-release```
- Executed ```$ df -h``` to determine how much space was available on the MicroSD card.

**Time: 11:17PM**

- I am making an assumption that I should probably make sure everything is up to date.  

**Update Instructions Referenced here:**  
<https://www.raspberrypi.org/documentation/raspbian/updating.md>  

- Executed ```$ sudo apt-get update``` which apparently is what you do to update your system's package list.  New terminology to me.  

**Time: 11:34PM**

- Update completed.
- Moments later, the screen went blank.  It may be because there was no input as a mouse wiggle fixed it.
- Executed ```sudo apt-get dist-upgrade```
- Was prompted with disk size information and confirmation to continue.

**Time: 11:44PM**

- Proceeded with upgrade.

**Time: 12:50AM**

- Upgrade is still running.

**Time: 2:03AM**

#### 10/06/2017

- It appears as though the packages had all been downloaded in 2 Hours 23 Minutes and 23 seconds.  I had already fallen asleep by this point.  

**Time: 10:12AM**

- A prompt to continue was waiting for me, so I continued.

**Time: 10:24AM**

- Upgrade process completed.  Total time, not including sleeping, 2 Hours, 35 Minutes.

## Home Assistant Installation

- After a bit of confusion and reading up on installing, I executed ```$ pip3 install homeassistant``` and was met with some sort of Exception error.
- [This page](https://home-assistant.io/docs/installation/virtualenv/) explains that a virtual environment is preferred.  So I am following the instructions here.
- Executed ```$ sudo apt-get install python3-pip python3-dev```
- The packages are already installed on the Pi at this point, so that did nothing.
- As suggested after running the previous command, certain packages are no longer needed.
- Executed ```$ sudo apt-get autoremove```
- Executed ```$ sudo pip3 install --upgrade virtualenv``` which completed in a few seconds.
- Created new user ```sudo adduser --system homeassistant```
- Created new group ```sudo addgroup homeassistant```
- Executed ```$ sudo usermod -G dialout -a homeassistant``` as recommended in the event that I use a Z-Wave controller.
- Created a new folder ```sudo mkdir /srv/homeassistant```
- Gave ownership of the new folder to the user created above. ```sudo chown homeassistant:homeassistant /srv/homeassistant```
- Became the user.  ```sudo su -s /bin/bash homeassistant
- Created a virtual environment for Home Assistant.  ```virtualenv -p python3 /srv/homeassistant```  
- Activated the virtual environment. ```source /srv/homeassistant/bin/activate```.  The command prompt is now prefixed with ```(homeassistant) homeassistant@raspberrypi:/home/pi$```
- 2nd Attempt at installing Home Assistant.  1st attempt in virtual environment.  ```pip3 install --upgrade homeassistant```
- Installation completed in approximately 2 minutes with no exception errors.
- Executed ```hass```.  

> "Hello and welcome to Home Assistant"

It appears we have success, but some processes are still running.  The first message I saw after running HASS was a notification that configuration was not found, but immediately saw that it was creating the configuration, and then it continued to run.

**Time: 11:51AM**

- Set the time zone on the Pi correctly as it was not set.
- Executed `$ reboot` for the first time.  Pi is sitting at a screen showing plymouth-reboot.service and a cursor blinking in the top left.
- Reboot appears complete in a matter of about 60 seconds.  

> "Your Raspbian system has been upgraded to the latest version.  to ensure compatibility with the new version, some configuration files have been overwritten - if you had customised your system, some of your changes may have been lost.  Your original configuration files have been backed up and put in the directory /home/pi/oldconffiles"

So...that's a whole lot of new information.

### Attempting to figure out how to connect to the Pi from my MacBook Air.

- Time is now reporting correctly.
- Opened Terminal from the Raspberry Pi Desktop GUI
- Executed `$ sudo raspi-config`
- Changed password.
- Ran Update from config screen.  SSH is missing from the Advanced option as suggested [here](https://computers.tutsplus.com/tutorials/take-control-of-your-raspberry-pi-using-your-mac-pc-ipad-or-phone--mac-54603)
- Enabled SSH from Interfacing Options menu.
- Ran ifconfig to determine the IP address of my Pi on my Wireless interface (wlan0)
- Purchased [Remoter](https://remoterlabs.com/) on the Apple App Store for $10.99 to have a tool to remote into the Pi via SSH.

**Time: 12:46PM**

- Stopped the process here for other important things.

**FULL STOP HERE***

After various attempts to connect to the Raspberry Pi 3 via Remoter on my MacBook using SSH, I gave up because I couldn't get the password correct despite having set it on the Pi multiple times.  I tried making sure the keyboard was set to the right type also, as that was one of the problems I found people had, since the copy of Rasbpian that comes on the MicroSD card is configured for the UK keyboard.

# 2nd attempt, Using the Hassbian package instead

This time I'm following the instructions on [this](https://home-assistant.io/docs/installation/hassbian/installation/) page from start to finish.

## Let's get started

**Time: 5:58PM 10/06/2017**

- Downloaded the latest Hassbian image as of this date and time (https://github.com/home-assistant/pi-gen/releases/download/1.3/image_2017-09-13-Hassbian.zip)

- Downloaded and installed Etcher for MacOS.
- I am nowhere near my router, so connecting via RJ45 is not possible without moving a ton of crap around, so I'll be following the WIFI instructions on [this](https://home-assistant.io/docs/installation/hassbian/installation/) page.
- Used Etcher to flash the MicroSD card with the latest Hassbian image. Approximately 5-6 minutes.
- Re-installed MicroSD card in Pi and fired it up.  It appears to be running an installation script.
- Prompted with the following, `hassbian login:` which was unexpected based upon the installation page.
- Oops.  I skipped a step.  The wireless network section of [this](https://home-assistant.io/docs/installation/hassbian/installation/) page was clear about editing the wpa_supplicant.conf file BEFORE firing up the Pi.
- Used Etcher _again_ to create the image.

**Time 6:41PM**

- Configured wireless file in boot on MicroSD card.
- Fired up the Pi again.  Presented again with a `hassbian login:` prompt.
- Logged into the system using the default user name "pi" and the default password "raspberry"
- pi@hassbian: ~ $ is my current prompt.

**Time 6:50PM**

#### 10/08/2017

After struggling to figure out how to access the virtual environment folders from my MacBook, I was given this piece of information:

`sudo smbpasswd -a pi`

This apparently added the PI user the the smb permissions?  Not sure.

# Notes and Observations

- The kit comes with a 32 GB micro SD card with NOOBS pre-installed.
- The Raspberry Pi 3 box contains the MicroSD card, the PI, and documentation.  That documentation is simply a regulatory compliance and safety guide.  Nothing more.
- There are two heat sinks provided in the kit.  They each match the size of the CPU and another smaller chip near the USB ports, but I have yet to locate any documentation on them.  [YouTube](www.youtube.com) is your best friend.
- Make sure you remember to select the correct input on your display if you aren't already operating the display with an HDMI signal, or you'll think it's not working.
- If you've never touched Linux, or controlled a computer from a command line, you are in for a learning curve.  I'm on it right now.  Installing new software in Terminal offers no progress indicators, so you'll have to just trust that something's actually happening.  It took a few minutes before ```$ sudo apt-get update``` actually started to do anything.
- Upon running ```$ sudo apt-get dist-upgrade``` there was a note that indicated a list of packages were automatically installed and are no longer required, Use ```apt-get autoremove``` to remove them.  I have no idea if I'm supposed to do this or not.
- It seems to take a really long time for the Pi to connect to mirrordirector.raspbian.org.
- I won't elaborate on the meaning of RTFM, but it's absolutely important.
- The command prompt in linux is prefixed by the current user.  At first, the user is ```pi@raspberrypi:~ $``` which appears to be the root user.
