= Hardware =

* raspberry pi
* arduino w/ ethernet sheild
* PiTFT display
* Sensor Stick
* MOD-1016 Lightning Sensor board
* 3D-printed cup/vane anemometer (with LED and photo-transistor detectors)

== sensor stick ==

[http://embeddedday.com/projects/sensor-stick/ sensor stick overview] ([attachment:SensorStick.pdf ​sensor stick schematic])

[http://www.raspberrypi-spy.co.uk/2012/06/simple-guide-to-the-rpi-gpio-header-and-pins/ Simple Guide to the RPi GPIO Header and Pins]

GPIO pin diagram: ([attachment:Raspberry-Pi-GPIO-Layout-Model-B-Plus-rotated-2700x900.png​] large graphic)

BMP085: pressure and temperature ([attachment:BMP085_DataSheet_Rev.1.0_01July2008.pdf datasheet])

SHT10: humidity and temperature ([attachment:Sensirion_Humidity_SHT1x_Datasheet_V5.pdf datasheet])

MPU6050: another source of temperature, since we don't care about motion ([attachment:PS-MPU-6000A-00v3.4.pdf datasheet], [attachment:RM-MPU-6000A-00v4.2.pdf register map])

Probably don't want to depend on the MPU6050 for temperature though, since the datasheet doesn't even mention a max error in accuracy unlike datasheets for the other two sensors.

The connection diagram below is partly snipped from the large GPIO diagram above (so if you want to know what all the pins are, look there).

RPi <=> [http://embeddedday.com/projects/sensor-stick/ SensorStick] connections:

[[Image(rpi-sensorstick-connect.png​)]]

== Cup and Vane Anemometer ==

3D-printed parts from thingiverse with LED/Photodiode detectors.

Anemometer Vane ([attachment:anemometer_vane.pdf datasheet])  http://www.thingiverse.com/thing:42858

[[./VaneElectronics|Vane assembly instructions]]

Anemometer Cups ([attachment:anemometer_cups.pdf datasheet])  http://www.thingiverse.com/thing:41367

[[./CupElectronics|Cup assembly instructions]]

Seems like both anemometer pieces use the same electronic parts for the detectors (one for rotational speed and one for direction).  We need one complete set (cups and vane) operational for the demo, then complete the other one when we get back (and return one set to Chris at Parts Oven).

[[./MergedBom|merged BOM for vane and cups]] (not counting plastics or Arduino)

The author apparently uses an analog-to-USB interface called Yocto Knob (http://www.yoctopuce.com/EN/products/usb-sensors/yocto-knob) so we should be able to use Arduino analog I/O pins directly. 

Suggested interfaces for sending wind data from Arduino to RPi:
* use Arduino built into [http://www.udoo.org/ Udoo] and use ethernet between Linux side of Udoo and the RPi
* use Arduino Uno with ethernet shield, or use Arduino over USB to RPi, using it as [http://playground.arduino.cc/Interfacing/LinuxTTY USB serial connection]

== Lightning Sensor ==

The AS3935 Franklin Lightning Sensor IC and associated components is on the MOD-1016 v6 breakout board.  Software exists for Arduino which implements the majority of the (I2C/SMBus) communication interface, and to a lesser extent for generic Linux in Python (see the VCT github repos for local forks).  I've added some features to the Python code and made a logging/monitoring script, but there are still more features to go...

The main potential issue is calibration and "tuning" (the latter is mostly screening out spurious strikes).  The "optimal" calibration value for each board is printed on the bag, however, I'm not sure if the bags got switched during soldering/testing.  I've done a little experimenting with my two boards, since I was getting weird results at first.  After making some code changes and enabling "reset" before calibration I get much better results with either of the values for my boards (3 and 5) with a few false positives when not setting a minimum value (these mostly get filtered out when min_strikes is set to 5).

Read about an example implementation on coffeewithrobots: http://coffeewithrobots.com/detecting-lightning-with-a-raspberry-pi/

AS3935: Franklin Lightning Sensor IC ([attachment:AS3935.pdf datasheet])

MOD-1016: doc for breakout board with lightning sensor components ([attachment:MOD-1016_hw_v4_doc_v2.pdf datasheet])

Just as with the other basic sensor data, we need to define some formats for lightning, etc (both binary and ASCII).  BUFR and GRIB are a bit heavy, as are HDF, NetCDF, etc, so for now I will vote WXM format for binary (as used in MARSS), along with WOCSS input and METAR for ASCII surface observations, and UALF for lightning text format.

RPi <=> MOD-1016 connections:

[[Image(rpi-mod-1016v6-connect.png)]]

= Software =

* data acquisition
* data processing
* local display
* [[./WebDisplay|web display]]

== Data acquisition ==

The BMP085 pressure/temp sensor is a good place to begin. It looks like a fairly typical I2C device, but does require ability to do repeated start. Apparently the Raspberry Pi I2C controller does not [http://raspberrypi.stackexchange.com/questions/7138/mma8452-i2c-module implement repeated start] so this may require either a patch to the driver adding a software workaround or possibly just switching to i2c-gpio driver (bit-bang instead of using the controller). Probably i2c-gpio is the easiest way to go, unless recent BCM2835 I2C drivers already have a software fix for this issue.

The SHT10 humidity sensor turns out not to be an I2C device at all, but rather using a [[./SHT10xProtocol|custom 2-wire protocol]] that violates the I2C standard. For instance, the "transmission start" sequence includes changing the data line while the clock line is high, which signals a "stop" bit for I2C! This can't be done with an I2C driver -- could be done with sysfs control of individual lines after unloading i2c-gpio driver. 

SHT10 sensor does have a [http://lxr.free-electrons.com/source/drivers/hwmon/sht15.c driver in mainline kernels], which can be used for reference. This driver conveniently exports the measurements to sysfs files. The catch is that the driver claims the 2 gpio lines connected to the sensor when the device gets succesfully probed, e.g.

{{{
  ret = devm_gpio_request(&pdev->dev, data->pdata->gpio_data,
                                 "SHT15 data");
}}}
http://lxr.free-electrons.com/source/drivers/hwmon/sht15.c#L997

and the pins are not released until the driver is detached from the sensor. That's probably fine for most boards with an SHT1x sensor, but on the sensor stick those same pins are dual-purposed as SDA and SCL for the I2C sensors. While sht15 driver claims the pins, they're not available for any I2C driver, so the other sensors are inaccessible. In theory, one could keep take turns loading and unloading sht15 and i2c drivers, but that's a little dicey -- tens of thousands of load/unload cycles is not a normal use case for modules, so eventually you might hit an oops.

'''Plan A (in progress by Jesse Lang)'''

Probably [https://www.kernel.org/doc/Documentation/gpio/sysfs.txt direct GPIO access via sysfs] is our best bet for interleaved reads of BMP085 and SHT10. This is rather unfortunate, having to ignore the existing bmp085 and sh15 kernel drivers and re-implement them in userspace, but falling back to the lowest common denominator of direct control of the pins does solve the gpio resource contention problem. On the plus side, doing a [http://en.wikipedia.org/wiki/Bit-bang bit-banging] version of both I2C and SHT1x serial protocols will surely be a thorough education in how 2-wire buses work!

'''Plan B (hack for !WxFest 2015)'''

We have modified the "https://github.com/VCTLabs/RPi.GPIO" which actually grabs control of the subject pins, and should release them when done with them.  It previously was resetting them all to "input" when the cleanup function was invoked.  Our version now saves the the original pin function settings, and restores them upon cleanup.  The result of this is that the I2C driver can work after the RPiGPIO cleanup has been called.  Previously obtaining the data from the SHT10 sensor put I2C into an unusable state where the I2C controller was no longer controlling its pins. User code will be responsible for taking turns between raw GPIO access of sht10 and I2C accesses to other sensors (including Rpi.GPIO cleanup inbetween).

[[./RasperryPiGPIO|Working notes from implementing Plan B]]
== Test Kernels ==

* linux-raspberrypi-3.16.5+ : ([attachment:rpi-kernel-3.16.5.tar.xz​ kernel image]) ([attachment:modules-3.16.5+.tar.xz modules and firmware])

Test kernel built from upstream rpi-3.16.y branch.  Save your old kernel image and module symbols as a backup, then copy the new files to your /boot partition.  Unpack the modules tarball to "/" and test it.  This one has the BMP and SHT modules enabled, along with a bunch of other sensor modules (one kind of close to the MPU6050 but probably not compatible) but as yet no PiTFT drivers.

== Other ==
[http://boards.straightdope.com/sdmb/archive/index.php/t-313597.html Good discussion on DC motors and undervoltage, potential damage, etc]