# Creating the Starting Image with Raspberry Pi OS

1. Download and install the Raspberry Pi Imager from here: https://www.raspberrypi.org/software/
1. Run the Imager software and choose the Raspberry Pi OS LITE OS.
1. You will need at least a 128GB microSD card if you plan to install most of the Khan Academy Videos from Kolibri.

After you have finished downloading and imaging the new card, you can put it into the MicroSD card in the Raspberry Pi.

Now, connect the Raspberry Pi to your local area network (LAN) by plugging an ethernet cable into the RJ45 port in the back of the Raspberry Pi and the other end into your network switch.

Connect the Raspberry Pi to a monitor, as well as a keyboard, the power adapter and then power it on.

Log in using the default username of pi and password raspberry
Once successfully logged in, type `sudo passwd`
and set the root user password to `root`
Now log out, and log back in as root.

## Bootstrapping

Type the following commands to install the basic software that will be needed for everything else:

```
curl -O https://raw.githubusercontent.com/smile-pi/smile-pi/master/bootstrap.sh
chmod +x bootstrap.sh
sudo sh bootstrap.sh
```

You will see a lot of text scroll by, and then the Raspberry Pi will reboot.
Once it reboots, log in using the `pi` user.

You'll need to configure ssh access and change the keyboard type and locale. You do this through Raspi-Config.
```
sudo raspi-config
```

Note: Also set the WLAN Country by going to Localisation Options -> WLAN Country and choosing US.

At this point, it may be easier to access the Pi over ssh so that you can copy-paste things from your main computer.
To find your Pi's IP address, while logged in to your Raspberry Pi,, type ip addr and look for the inet line under the eth0 details.

The on your computer, using your terminal or Putty, connect via ssh to that IP address. On Mac, open Terminal and type

```
ssh pi@xxx.xxx.xxx.xxx
```

where the xxx.xxx.xxx.xxx is the IP address you discovered above.  It will prompt you for the password and then you'll be in.

## Basic Setup & SMILE
Now let's get SMILE, Wikipedia and Kolibri up-and-running.  We've brought the scripts over from the Git repo during the bootstrap, so we can run the basic_setup.sh script.

From the command line prompt type:

```
sh ~/smile-pi/setup_scripts/basic_setup.sh
sh ~/smile-pi/setup_scripts/couchdb_setup.sh
sh ~/smile-pi/setup_scripts/update_smile.sh
```

A lot of text will scroll by, and when it finishes, SMILE will be installed on your SMILE-pi!

## Kolibri

Next we're going to setup our other main software on the SMILE-pi, Kolibri.
From the command line:

```
sh ~/smile-pi/setup_scripts/kolibri_setup.sh
```

After it has downloaded and installed the software, a configuration wizard will appear to walk you through the rest of the setup process:

## Wikipedia (Kiwix) Setup

First, setup the Kiwix Server. This is the software that runs behind the scenes to access Wikipedia content offline.

```
sh setup_scripts/kiwix_server_setup.sh
```

Now, install the actual content. Install each language separately. If you don't need to include a language, just skip the step. It will automatically add each one to the library screen that the user sees. The following are around 2-3GB each, so it may take a little while to download.

### English

```
sh ~/smile-pi/setup_scripts/kiwix_simple_en.sh
```

### Español

```
sh ~/smile-pi/setup_scripts/kiwix_espanol.sh
```

## WiFi Access Point Setup

```
sh ~/smile-pi/setup_scripts/access_point_setup.sh
```

Now you can join the `SMILE_XXXX` (where XXXX is the last four characters of your Raspberry Pi's MAC address) WiFi network.  You will need to keep the Raspberry Pi connected to the internet (via the ethernet cable) for the remainder of the setup, however, so that the device can access the rest of the setup software.

## Checkpoint

Before we go too much further, we'll establish this as a bare-bones SMILE-pi image, so we'll add a nice homepage for when users connect to the device and access the device's IP address from their browser (192.168.12.1)

```
sh ~/smile-pi/setup_scripts/basic_portal_setup.sh
```

**Congratulations! You now have a basic functioning SMILE-pi Image!**
You can download a compressed copy of this image here: https://www.dropbox.com/s/d94p52l4cuzijki/smile-pi-minimal.img.gz?dl=0
It is still a 1.27GB file, that once downloaded, you can expand to fit the size of your SD card you plan to use with your SMILE-pi.
p.s. one quick note: Kolibri will still need initial setup through the web interface before it's ready to go.