## Description of K-2 recorder

[[/images/k2-arc-assembly-a.jpg|Recorder opened up]]

[[/images/k2-arc-assembly2-a.jpg|Showing batteries]]

The above images show the recorder ready to be deployed (but for
micro SD card).  The battery holder takes 3 alkaline "C" cells.

The recorder is to be deployed with the microphone pointing
downwards, i.e. upside down with respect to the photos above.
This is to prevent rain from entering the microphone sound port.

In order to mount the recorder I suggest fashioning a strap of
some kind to fasten the recorder to the fencepost or tree etc.
This would be the most secure method of attachment.

The recorder has 4 blind holes in its bottom:

[[/images/k2-arc-assembly-bottom-a.jpg|Recorder bottom]]

... that can be used to attach a mounting plate, which itself is
then screwed to the tree/fencepost.  I don't recommend this,
because it depends on the strength of the ABS plastic (which is
not substantial).  However if you do this, take care not to
drive the screws deeper than the depth of the holes (5mm).

### Finding your way around the K-2 electronics

[[/images/k2-arc-overall-a.jpg|Recorder electronics]]

### Serial adapter and cable
The serial connection lets you set the date and time on the recorder
if necessary, before deploying it.  It also lets you view the boot
messages in order to diagnose problems should they arise.  The
cable is removed prior to deployment.

### External RTC
The microcontroller's internal real time clock (RTC) takes its time
from the external RTC upon startup, if it is attached (as it is,
shown above).  Otherwise the microcontroller will wait for you
to set the date and time over the serial connection.

After startup, the external RTC may be removed (and used on
another recorder).  The internal RTC will maintain time as long
as the recorder is powered on.

### Microphone

[[/images/k2-arc-detail-mic2-a.jpg|I2S microphone]]

A MEMS I2S digital microphone is used (an INMP441).

[[/images/k2-arc-detail-mic-hdr2-a.jpg|I2S microphone header]]

The microphone is plugged into this header, which is the left
channel.  The right channel (the similar header to the right
inthe photo) is not used in this implementation.

[[/images/k2-arc-detail-mic-hdr-a.jpg|I2S microphone header]]

Another view showing the correct microphone wiring.

All wiring connectors carry a white paint mark showing
the correct orientation.

## Setting up the serial connection.

You'll need 2 pieces of software installed on your computer in
order for it to make a serial connection and talk to the
recorder.

### Install USB serial adapter driver (CH340)
The first is a driver for your computer, which allows it to
recorgnise the CH340 USB adapter.  If you plug in the USB adapter,
and your computer recognises it and assigns it a serial port (check
under Device Manager or the equivalent), you already have the driver
installed.  This will likely be the case if you're running Linux
(Ubuntu etc).  Otherwise, Sparkfun have a neat video showing how to

<a href="http://www.youtube.com/watch?feature=player_embedded&v=MM9Fj6bwHLk
" target="_blank"><img src="http://img.youtube.com/vi/MM9Fj6bwHLk/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10"
/>install the driver</a>

(Thanks, Sparkfun!).

### Install Putty or similar
The second software is a terminal emulator.  This allows you to
send and receive data via the serial port (that was set up by
the driver above).  We'll use it to talk to the recorder, and to
view the recorder's output messages.

You can use
[Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
for this, although
other options exist for Mac and Linux users.  Most Windows users
will want the 64-bit version.

Putty can be used for a number of different types of
connections, here we are only concerned with *serial*
connections (and not ssh which is the default or telnet or rlogin or...).
This video shows 

<a href="http://www.youtube.com/watch?feature=player_embedded&v=Bi-152zjIqc&t=2m14s
" target="_blank"><img src="http://img.youtube.com/vi/Bi-152zjIqc/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10"
/>how to use putty</a>

which you can stop at 3:15 (Thanks Lewis!).  You'll want to set
the *Speed (baud)* to 57600 and *Flow control* to None, and use the com 
port you found above as the *Serial line to connect to*. The *Data
bits* entry should be 8, *Stop bits* should be 1, and *Parity* should
be None.

### Testing the serial connection
With all the above done, connect up the serial line to the
recorder.  Note the correct header and orientation:

[[/images/k2-arc-detail-rtc-a.jpg|Serial header]]

Then with putty already running, power on the recorder (best if
the SD card is NOT inserted).  You should see the recorder's 4-second
countdown, after which you can power it off again.  You're now ready
for the next step.

This video
<a href="https://youtu.be/cTTnPkXUFbU" target="_blank"><img
src="http://img.youtube.com/vi/cTTnPkXUFbU/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180"
border="10"/></a> shows how to configure Putty to make the
serial connection, and the boot messages as the recorder boots
up and makes a recording.

## Updating the firmware on the recorder

This is achieved over the serial connection (previously described),
but you will also need programming software on your computer
to upload the new firmware.

If you are running Windows, download and install
[FLASHER-STM32](https://www.st.com/en/development-tools/flasher-stm32.html)
from the microcontroller manufacturer (registration may
be needed).  The specific microcontroller model number is `STM32F401`.
`FLASHER-STM32` uses the
same USB-serial adapter (CH340 or equivalent) you use to talk to
the recorder, so you don't need to buy extra hardware.

This [video](https://www.youtube.com/watch?v=VDNJUsWvI0o)
(thanks Raul!) is a quick demo on using `FLASHER-STM32`.

If you are running Linux (Ubuntu etc.), then download and build
[stm32flash](https://github.com/stm32duino/stm32flash/tree/master).
You can use this command to upload the firmware:
```
$ stm32flash -w firmware.bin /dev/ttyUSB0
```
to upload `firmware.bin` via serial port `/dev/ttyUSB0`.

### Getting into boot mode
Whether using `stm32flash` or `FLASHER-STM32` the microcontroller must
be booted into the correct mode to accept the new firmware image.
This is done by pressing and holding down the reset and boot0
buttons, then powering on the board if it is not already on, /then/
releasing the reset button (labelled NRST) first, followed by the
boot0 button.  And then the programming sofware can be executed.
You'll need to exit `putty` beforehand (if it was running).

[[/images/k2-arc-detail-rtc-a.jpg|Serial header]]

