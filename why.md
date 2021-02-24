## Why another ARU?

- The ultimate goal of K-2 is to be a networked acoustic detection
  node.  However this shares many similarities with regular
  autonomous recording units, so that became a convenient way
  point.
- I'm trying out a different assembly/distribution system in which
  the end user has greater control.  Economies of scale are easy
  to understand and apply, but for small quantities, this approach
  can leave individuals and small outfits underserved if it means
  having to wait for production to ramp up.  However if parts
  and modules are made available, users can assemble their
  own recorder, and customise it along the way.  I am betting that
  conservationists, being pretty handy folk, will have no
  trouble with this.
- Flexibility.  K-2 can record in stereo or mono up to 48kHz.
  It can also take a GPS module for timing and positioning.
  When multiple such units are deployed, call localisation can be
  computed based on time and direction of arrival (of the sound
  source).

At the present stage of development, the board can function as a
regular ARU as seen on the [[Home]] page.  GPS timing will come
online early March 2021.  After that, a primitive classifer will be
added, so that only sounds that might be of interest are recorded.
The last stage is radio networking to provide real time notification
of events of interest.  Your interest will help to determine the
ETA on these last 2 stages.  Please contact me htarold@gmail.com if
you think we can work together or if you have ideas.

## Bill of Materials
This list will eventually be fleshed out and detailed more
completely.  At the moment the intent of this list is to provide
an idea of what-all you will need to put together a K-2
recorder, and the effort involved.  See also the [[Home]] page
for a current example.

Assembling some of these parts (like connectors) will require simple
soldering (but no SMD work).  Other parts are
electronic modules that are connected with standard purchased
jumper cables.
The enclosure will require mechanical work, such as drilling and
fitting parts.

Parts listed may change, alternatives are possible and prices are
only representative.  Listed links do not imply vendor approval,
and do not indicate required quantity.

### Parts for a basic recorder

1. K-2 board, partially assembled (all SMD components) (~USD25)
1. [1x40 male header strip for K-2 board](https://www.aliexpress.com/item/32651418137.html)
1. [2x40 male header strip for K-2 board (I2S mics)](https://www.aliexpress.com/item/32856568534.html)
1. [1x20 female header strip for K-2 board](https://www.aliexpress.com/item/32664089632.html)
1. [STM32F411 or 401 "Black Pill" stamp module](https://www.aliexpress.com/item/4000068998794.html)
1. [DS3231 Real time clock module (optional)](https://www.aliexpress.com/item/32926218803.html)
1. [Weatherproof enclosure](https://www.aliexpress.com/item/1005001451074177.html)
1. [Battery holder (3 cell AA/C/D alkaline)](https://www.aliexpress.com/item/4000084103647.html)
1. [JST cable for battery holder](https://www.aliexpress.com/item/32981048162.html)
1. JST board male connector for battery (and electret mic) (as above)
1. [CH340 USB-serial adapter for (re)programming the K-2](https://www.aliexpress.com/item/1005001621818602.html)
1. [Long Dupont cables (female-to-female) for serial adapter](https://www.aliexpress.com/item/32761431389.html)
1. [Dupont connector hoods for serial cable, 1x4 way](https://www.aliexpress.com/item/33035707563.html)
1. [Dupont connector hoods for serial cable, 1x6 way](https://www.aliexpress.com/item/33035707563.html)
1. Micro SD card, SDHC or SDXC (8G to 128G)
1. Paint marker pen to clearly mark cable polarity
1. Misc M2 standoffs, screws, nuts

### Microphone (digital, I2S)
You can choose to use digital/I2S mic(s) or electret mics or both in the
same deployment.  Digital mics are manufactured to a specified
sensitivity, so they are useful for such work as population
density.

1. [Digital microphone module](https://www.aliexpress.com/item/4000045517597.html)
1. [Jumper cables (male-to-female) to connect I2S microphones, 20cm](https://www.aliexpress.com/item/4000578173872.html)
1. [Dupont connector hoods for I2S jumper cables, 2x3 way](https://www.aliexpress.com/item/4001129779315.html)
1. Wind screen

### Electret microphone
Electrets are cheap and robust.  However the analogue signal path
is more prone to distortion and noise, and is digitised to
12 bits.  Electrets are suitable for detection/classification
work.  Only a single channel is provided.

1. [Electret microphone element](https://www.aliexpress.com/item/32829367220.html)
1. [JST cable for electret mic](https://www.aliexpress.com/item/32981048162.html)
1. [Cable gland](https://www.aliexpress.com/item/32866576645.html)
1. Wind screen

### Piezo pickup
Basically, a hydrophone.  This takes the place of the electret on
the board, and uses largely the same signal path and preamp so it
will have much the same pros and cons.  A few solder jumpers will
need to be set on the board to select this option.  Unfortunately I
don't have a hydrophone nor the facilities to test one.

### Optional weather module, for environmental parameters:
1. [BME280 weather module](https://www.aliexpress.com/item/32809267220.html)
1. [Jumper cables (female-to-female) for BME280 10cm](https://www.aliexpress.com/item/4000578173872.html)
1. [Dupont connector hoods for BME280, 1x5 way](https://www.aliexpress.com/item/33035707563.html)

### Optional GPS module for timing, positioning:
1. [GPS receiver module](https://www.aliexpress.com/item/32809267220.html)
1. [GPS antenna](https://www.aliexpress.com/item/33028578875.html)
1. [Jumper cables (female-to-female) for GPS](https://www.aliexpress.com/item/4000578173872.html)
1. [Dupont connector hoods for GPS, 1x6 way](https://www.aliexpress.com/item/33035707563.html)


## Assembly
More detailed assembly instructions will be added.  They will be
similar to the instructions on the [[Home]] page.
