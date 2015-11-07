# **NodeMCU API Instruction** #
Note: this is partial documentation and applies to the dev branch ONLY.

### This document, at the moment, describes SNTP, RTCTIME, RTCMEM and RTCFIFO modules in dev branch, and is originally available at https://github.com/DiUS/nodemcu-firmware/wiki.

As more modules are documented, their documentation will also be copied here, but always check the original place to be sure.

##INDEX
 - [Original SNTP and RTC docs](https://github.com/DiUS/nodemcu-firmware/wiki)
 - [SNTP module](#sntp-module)
 - [RTCTIME module](#rtctime-module)
 - [RTCMEM module](#rtcmem-module)
 - [RTCFIFO module](#rtcfifo-module)
 - [TSL2561 module](#tsl2561-module)
 - [UCG module](#ucg-module)
 - [enduser_setup module](#enduser_setup-module)

##sntp module
 - [sntp.sync()](#sntpsync)

The SNTP module implements a Simple Network Time Procotol client. This includes support for the "anycast" NTP mode where, if supported by the NTP server(s) in your network, it is not necessary to even know the IP address of the NTP server.

When compiled together with the rtctime module it also offers seamless integration with it, potentially reducing the process of obtaining NTP synchronization to a simple `sntp.sync()` call without any arguments.

####See also
  - [rtctime module](#rtctime-module)

### sntp.sync()
####Description
Attempts to obtain time synchronization.

####Syntax
sntp.sync([server_ip], [callback], [errcallback])

####Parameters
If the `server_ip` argument is non-nil, that server is used. If nil, then the last contacted server is used. This ties in with the NTP anycast mode, where the first responding server is remembered for future synchronization requests. The easiest way to use anycast is to always pass nil for the server argument.

If the `callback` argument is provided it will be invoked on a successful synchronization, with three parameters: seconds, microseconds, and server. Note that when the rtctime module is available, there is no need to explicitly call `rtctime.set()` - this module takes care of doing so internally automatically, for best accuracy.

On failure, the `errcallback` will be invoked, if provided. The sntp module automatically performs a number of retries before giving up and reporting the error. This callback receives no parameters.

####Returns
 - nothing

####Example
```lua
-- Best effort, use the last known NTP server (or the NTP "anycast" address 224.0.1.1 initially)
sntp.sync()

-- Sync time with 192.168.0.1 and print the result, or that it failed
sntp.sync('192.168.0.1',
  function(sec,usec,server)
    print('sync', sec, usec, server)
  end,
  function()
   print('failed!')
  end
)
```

**-**[Back to Index](#index)

###rtctime module
 - [rtctime.set()](#rtctimeset)
 - [rtctime.get()](#rtctimeget)
 - [rtctime.dsleep()](#rtctimedsleep)
 - [rtctime.dsleep_aligned()](#rtctimedsleepaligned)

The rtctime module provides advanced timekeeping support for NodeMCU, including keeping time across deep sleep cycles (provided rtctime.dsleep() is used instead of node.dsleep()). This can be used to significantly extend battery life on battery powered sensor nodes, as it is no longer necessary to fire up the RF module each wake-up in order to obtain an accurate timestamp.

This module is intended for use together with NTP (Network Time Protocol) for keeping highly accurate real time at all times. Timestamps are available with microsecond precision, based on the Unix Epoch (1970/01/01 00:00:00).

Time keeping on the ESP8266 is technically quite challenging. Despite being named RTC, the RTC is not really a Real Time Clock in the normal sense of the word. While it does keep a counter ticking while the module is sleeping, the accuracy with which it does so is *highly* dependent on the temperature of the chip. Said temperature changes significantly between when the chip is running and when it is sleeping, meaning that any calibration performed while the chip is active becomes useless mere moments after the chip has gone to sleep. As such, calibration values need to be deduced across sleep cycles in order to enable accurate time keeping. This is one of the things this module does.

Further complicating the matter of time keeping is that the ESP8266 operates on three different clock frequencies - 52MHz right at boot, 80MHz during regular operation, and 160MHz if boosted. This module goes to considerable length to take all of this into account to properly keep the time.

To enable this module, it needs to be given a reference time at least once (via `rtctime.set()`). For best accuracy it is recommended to provide a reference time twice, with the second time being after a deep sleep.

Note that while the rtctime module can keep time across deep sleeps, it *will* lose the time if the module is unexpectedly reset.

**Important:** This module uses RTC memory slots 0-9, inclusive. As soon as `rtctime.set()` (or `sntp.sync()`) has been called these RTC memory slots will be used.

####See also
  - [rtcmem module](#rtcmem-module)
  - [sntp module](#sntp-module)

**-**[Back to Index](#index)

## rtctime.set()

####Syntax
rtctime.set(seconds, microseconds)

####Parameters
- seconds and microseconds in Unix epoch

####Description
Sets the rtctime to a given timestamp in the Unix epoch (i.e. seconds from midnight 1970/01/01). If the module is not already keeping time, it starts now. If the module was already keeping time, it uses this time to help adjust its internal calibration values. Care is taken that timestamps returned from `rtctime.get()` *never go backwards*. If necessary, time is slewed and gradually allowed to catch up.

It is highly recommended that the timestamp is obtained via NTP, GPS, or other highly accurate time source.

Values very close to the epoch are not supported. This is a side effect of keeping the memory requirements as low as possible. Considering that it's no longer 1970, this is not considered a problem.

####Returns
- nothing

####Example
```lua
rtctime.set(1436430589, 0) -- Set time to 2015 July 9, 18:29:49
```
####See also
  - [sntp.sync()](#sntpsync)

**-**[Back to Index](#index)

## rtctime.get()
####Description
Returns the current time. If current time is not available, zero is returned.

####Parameters
- none

####Returns
- two values that represent seconds and microseconds since the start of Unix epoch

####Example
```lua
sec, usec = rtctime.get()
```

**-**[Back to Index](#index)

## rtctime.dsleep()
####Description
Puts the ESP8266 into deep sleep mode, like `node.dsleep()`. It differs from `node.dsleep()` in the following ways:
  - Time is kept across the deep sleep. i.e. `rtctime.get()` will keep working (provided time was available before the sleep)
  - This call never returns. The module is put to sleep immediately. This is both to support accurate time keeping and to reduce power consumption.
  - The time slept will generally be considerably more accurate than with `node.dsleep()`.
  - A sleep time of zero does not mean indefinite sleep, it is interpreted as a zero length sleep instead.

####Syntax
rtctime.dsleep(microseconds [, option])

####Parameters
- sleep time in microseconds
- type of sleep, like for node.dsleep()

####Returns
- nothing

####Example
```lua
rtctime.dsleep(60*1000000) -- sleep for a minute
rtctime.dsleep(5000000, 4) -- sleep for 5 seconds, do not start RF on wakeup
```

**-**[Back to Index](#index)

## rtctime.dsleep_aligned()
####Description
For applications where it is necessary to take samples with high regularity, this function is useful. It provides an easy way to implement a "wake up on the next 5-minute boundary" scheme, without having to explicitly take into account how long the module has been active for etc before going back to sleep.

####Syntax
rtctime.dsleep_aligned(aligned_us, minsleep_us [, option])

####Parameters
- `aligned_us` parameter specifies the boundary interval in microseconds.
- `minsleep_us` parameter is a minimum time that will be slept, if necessary skipping an interval. This is intended for sensors where a sample reading is started before putting the ESP8266 to sleep, and then fetched upon wake-up. Here `minsleep_us` should be the minimum time required for the sensor to take the sample.
- as with `node.dsleep()`, the `option` sets the sleep option, if specified.

####Returns
- nothing

####Example
```lua
rtctime.dsleep_aligned(5*1000000, 3*1000000) -- sleep at least 3 seconds, then wake up on the next 5-second boundary
```

**-**[Back to Index](#index)

###rtcmem module
 - [rtcmem.read32()](#rtcmemread32)
 - [rtcmem.write32()](#rtcmemwrite32)

The RTC in the ESP8266 contains memory registers which survive a deep sleep, making them highly useful for keeping state across sleep cycles. Some of this memory is reserved for system use, but 128 slots (each 32bit wide) are available for application use. This module provides read and write access to these.

Due to the very limited amount of memory available, there is no mechanism for arbitrating use of particular
slots. It is up to the end user to be aware of which memory is used for what, and avoid conflicts. Note that some Lua modules lay claim to certain slots.

####See also
  - [rtctime module](#rtctime-module)
  - [rtcfifo module](#rtcfifo-module)

## rtcmem.read32()
####Description
Reads `num` 32bit values from the RTC user memory, starting at index `idx` (zero-based). If `num` is not specified, a value of 1 is assumed.

####Syntax
rtcmem.read32(idx [,num])

####Parameters
- idx, index from which to start reading
- num, number of 32bit elements to read

####Returns
If `idx` is outside the valid range [0,127] this function returns nothing.
If `num` results in overstepping the end of available memory, the function only returns the data from the valid slots.

####Example
```lua
val = rtcmem.read32(0) -- Read the value in slot 0
val1, val2 = rtcmem.read32(42, 2) -- Read the values in slots 42 and 43
```

**-**[Back to Index](#index)

## rtcmem.write32()
####Description
Writes one or more values to RTC user memory, starting at index `idx`.
Writing to indices outside the valid range [0,127] has no effect.

####Syntax
rtcmem.write32(idx, val [, val2, ...] )

####Parameters
- idx, starting user memory position
- val[...], values to be written

####Example
```lua
rtcmem.read32(0, 53) -- Store the value 53 in slot 0
rtcmem.read32(42, 2, 5, 7) -- Store the values 2, 5 and 7 into slots 42, 43 and 44, respectively.
```

**-**[Back to Index](#index)

###rtcfifo module
 - [rtcfifo.prepare()](#rtcfifoprepare)
 - [rtcfifo.ready()](#rtcfifoready)
 - [rtcfifo.put()](#rtcfifoput)
 - [rtcfifo.peek()](#rtcfifopeek)
 - [rtcfifo.pop()](#rtcfifopop)
 - [rtcfifo.drop()](#rtcfifodrop)
 - [rtcfifo.count()](#rtcfifocount)
 - [rtcfifo.dsleep_until_sample()](#rtcfifodsleep_until_sample)

The rtcfifo module implements a first-in,first-out storage intended for sensor readings. As the name suggests, it is backed by the RTC user memory and as such survives deep sleep cycles. Conceptually it can be thought of as a cyclic array of { timestamp, name, value } tuples. Internally it uses a space-optimized storage format to allow the greatest number of samples to be kept. This comes with several trade-offs, and as such is not a one-solution-fits-all. Notably:
  - Timestamps are stored with second-precision.
  - Sample frequency must be at least once every 8.5 minutes. This is a side-effect of delta-compression being used for the time stamps.
  - Values are limited to 16 bits of precision, but have a separate field for storing an E<sup>-n</sup> multiplier. This allows for high fidelity even when working with very small values. The effective range is thus 1E<sup>-7</sup> to 65535.
  - Sensor names are limited to a maximum of 4 characters.

**Important:** This module uses two sets of RTC memory slots, 10-20 for its control block, and a variable number of slots for samples and sensor names. By default these span 32-127, but this is configurable. Slots are claimed when `rtcfifo.prepare()` is called.

####See also
  - [rtcmem module](#rtcmem-module)
  - [rtctime module](#rtctime-module)

## rtcfifo.prepare()
####Description
Initializes the rtcfifo module for use. It takes an optional configuration table as an argument. 

####Syntax
rtcfifo.prepare([table])

####Parameters
- table with key=value pairs

The following items may be configured:
  - `interval_us`: If wanting to make use of the `rtcfifo.sleep_until_sample()` function, this field sets the sample interval (in microseconds) to use. It is effectively the first argument of `rtctime.dsleep_aligned()`.
  - `sensor_count`: Specifies the number of different sensors to allocate name space for. This directly corresponds to a number of slots reserved for names in the variable block. The default value is 5, minimum is 1, and maximum is 16.
  - `storage_begin`: Specifies the first RTC user memory slot to use for the variable block. Default is 32. Only takes effect if `storage_end` is also specified.
  - `storage_end`: Specified the end of the RTC user memory slots. This slot number will *not* be touched. Default is 128. Only takes effect if `storage_begin` is also specified.

Calling `rtcfifo.prepare()` unconditionally re-initializes the storage - any samples stored are discarded. 

####Returns
- nothing

####See also
  - [rtcfifo.ready()](#rtcfifoready)

####Example
```lua
rtcfifo.prepare() -- Initialize with default values
rtcfifo.prepare({storage_begin=21, storage_end=128}) -- Use RTC slots 19 and up for variable storage
```

**-**[Back to Index](#index)

## rtcfifo.ready()
####Description
Checks if rtcfifo is prepared.

####Syntax
rtcfifo.ready()

####Parameters
- none

####Returns
Returns non-zero if the rtcfifo has been prepared and is ready for use, zero if not.

####Example
```lua
if not rtcfifo.ready() then -- Prepare the rtcfifo if not already done
  rtcfifo.prepare()
end
```

**-**[Back to Index](#index)

## rtcfifo.put()
####Description
Puts a sample into the rtcfifo.

####Syntax
rtcfifo.put(timestamp, value, neg_e, name)

####Parameters
- timestamp
- sample value
- sample name

The timestamp would typically come from `rtctime.get()`. The effective value stored is `valueE<sup>neg_e</sup>`. Only the first four (ASCII) characters of `name` are used.

Note that if the timestamp delta is too large compared to the previous sample stored, the rtcfifo evicts all earlier samples to store this one. Likewise, if `name` would mean there are more than the `sensor_count` (as specified to `rtcfifo.prepare()`) names in use, the rtcfifo evicts all earlier samples.

If the rtcfifo has not been prepared, this function does nothing.

####Returns
- nothing

####Example
```lua
local sample = ... -- Obtain a sample value from somewhere
rtcfifo.put(rtctime.get(), sample, 0, "foo") -- Store sample with no scaling, under the name "foo"
```

**-**[Back to Index](#index)

## rtcfifo.peek()
####Description
Reads a sample from the rtcfifo.

####Syntax
rtcfifo.peek([offset])

####Parameters
An offset into the rtcfifo may be specified, but by default it reads the first sample (offset 0).

####Returns
- sample from rtcfifo

If no sample is available (at the specified offset), nothing is returned.
The values returned match the input arguments used to `rtcfifo.put()`.

####Example
```lua
local timestamp, value, neg_e, name = rtcfifo.peek()
```

**-**[Back to Index](#index)

## rtcfifo.pop()
####Description
Reads the first sample from the rtcfifo, and removes it from there.

####Syntax
rtcfifo.pop()

####Parameters
- none

####Returns
- first sample from the rtcfifo

If the rtcfifo is empty, nothing is returned.
The values returned match the input arguments used to `rtcfifo.put()`.

####Example
```lua
local timestamp, value, neg_e, name = rtcfifo.pop()
```

**-**[Back to Index](#index)

## rtcfifo.drop()
####Description
Discards samples from the rtcfifo.

####Syntax
rtcfifo.drop(num)

####Parameters
- number of samples to discard

 If `num` is greater or equal to the number of samples currently stored, the rtcfifo will be empty on return.

####Returns
- nothing

####Example
```lua
rtcfifo.drop(2) -- Discard the first two samples in the rtcfifo, if present
```

**-**[Back to Index](#index)

## rtcfifo.count()
####Description
Returns the number of samples currently stored in the rtcfifo.

####Syntax
rtcfifo.count()

####Parameters
- none

####Returns
- nothing

####Example
```lua
while rtcfifo.count() > 0 do
  local timestamp, value, neg_e, name = rtcfifo.pop()
  -- do something with the sample, e.g. upload to somewhere
end
```

**-**[Back to Index](#index)

## rtcfifo.dsleep_until_sample()
####Description
When the rtcfifo module is compiled in together with the rtctime module, this convenience function is available. It allows for some measure of separation of concerns, enabling writing of modularized Lua code where a sensor reading abstraction may not need to be aware of the sample frequency (which is largely a policy decision, rather than an intrinsic of the sensor). Use of this function is effectively equivalent to `rtctime.dsleep_aligned(interval_us, minsleep_us)` where `interval_us` is what was given to `rtcfifo.prepare()`.

####Syntax
rtcfifo.dsleep_until_sample(minsleep_us)

####Parameters
- time to deep sleep in microseconds, or zero if you want to wait undetermined time, until the next sampling cycle is started

####Returns
- nothing

####Example
```lua
rtcfifo.dsleep_until_sample(0) -- deep sleep until it's time to take the next sample
```
####See also
  - [rtctime.dsleep_aligned()](#rtctimedsleepaligned)

**-**[Back to Index](#index)


## tsl2561 module
 - [tsl2561.init()](#tsl2561init)
 - [tsl2561.settiming()](#tsl2561settiming)
 - [tsl2561.getlux()](#tsl2561getlux)
 - [tsl2561.getrawchannels()](#tsl2561getrawchannels)

## tsl2561.init()
#### Description
Initializes the device on pins sdapin&sclpin. Optionally also configures the devices address and package. (Default: address pin floating (0x39) and FN package)
#### Syntax
tsl2561.init(sdapin, sclpin)
tsl2561.init(sdapin, sclpin, address)
tsl2561.init(sdapin, sclpin, address, package)
#### Parameters
 - sdapin: Pin number of the device's I2C sda connection
 - sclpin: Pin number of the device's I2C scl connection
 - (optional) address: Address of the device on the I2C bus
  * tsl2561.ADDRESS_GND
  * tsl2561.ADDRESS_FLOAT (default)
  * tsl2561.ADDRESS_VDD
 - (optional) package: Device's package type (slight difference in lux calculation)
  * tsl2561.PACKAGE_CS
  * tsl2561.PACKAGE_T_FN_CL (default)

#### Return
status: value indicating success or failure as explained below
 - 0: tsl2561.TSL2561_OK
 - 1: tsl2561.TSL2561_ERROR_I2CINIT: Can't initialize I2C bus
 - 2: tsl2561.TSL2561_ERROR_I2CBUSY: I2C bus busy
 - 3: tsl2561.TSL2561_ERROR_NOINIT: Initialize I2C bus before calling function
 - 4: tsl2561.TSL2561_ERROR_LAST

#### Example
``` lua
status = tsl2561.init(5,6,tsl2561.ADDRESS_FLOAT, tsl2561.PACKAGE_T_FN_CL)
if (status == 0) then
  lux = tsl2561.getlux()
  print("Illuminance: "..lux.." lx") 
end
```

**-**[Back to Index](#index)

## tsl2561.settiming()
#### Description
Sets the integration time and gain settings of the device. When init() is called, these values default to 402ms and no gain.
#### Syntax
tsl2561.settiming(integration, gain)
#### Parameters
 - integration: Sets the device's integration period. Valid options:
  * tsl2561.INTEGRATIONTIME_13MS
  * tsl2561.INTEGRATIONTIME_101MS
  * tsl2561.INTEGRATIONTIME_402MS (default)
 - gain: Sets the device's gain. Valid options:
  * tsl2561.GAIN_1X (default)
  * tsl2561.GAIN_16X

#### Return
status: value indicating success or failure as explained below
 - 0: tsl2561.TSL2561_OK
 - 1: tsl2561.TSL2561_ERROR_I2CINIT: Can't initialize I2C bus
 - 2: tsl2561.TSL2561_ERROR_I2CBUSY: I2C bus busy
 - 3: tsl2561.TSL2561_ERROR_NOINIT: Initialize I2C bus before calling function
 - 4: tsl2561.TSL2561_ERROR_LAST

#### Example
``` lua
status = tsl2561.init(5,6,tsl2561.ADDRESS_FLOAT, tsl2561.PACKAGE_T_FN_CL)
if (status == 0) then
  status = tsl2561.settiming(tsl2561.INTEGRATIONTIME_101MS, tsl2561.GAIN_16X)
end
if (status == 0) then
  lux = tsl2561.getlux()
  print("Illuminance: "..lux.." lx") 
end
```

**-**[Back to Index](#index)

## tsl2561.getlux()
#### Description
Reads sensor values from the device and returns calculated lux value.
#### Syntax
tsl2561.getlux()
#### Parameters
nil
#### Return
- lux: The calculated illuminance in lux (lx).
- status: value indicating success or failure as explained below
  * 0: tsl2561.TSL2561_OK
  * 1: tsl2561.TSL2561_ERROR_I2CINIT: Can't initialize I2C bus
  * 2: tsl2561.TSL2561_ERROR_I2CBUSY: I2C bus busy
  * 3: tsl2561.TSL2561_ERROR_NOINIT: Initialize I2C bus before calling function
  * 4: tsl2561.TSL2561_ERROR_LAST

#### Example
``` lua
status = tsl2561.init(5,6,tsl2561.ADDRESS_FLOAT, tsl2561.PACKAGE_T_FN_CL)

if (status == 0) then
  lux = tsl2561.getlux()
  print("Illuminance: "..lux.." lx") 
end
```

**-**[Back to Index](#index)

## tsl2561.getrawchannels()
#### Description
Reads the device's 2 sensors and returns their values.
#### Syntax
tsl2561.getrawchannels()
#### Parameters
nil
#### Return
- ch0: Value of the broad spectrum sensor
- ch1: Value of the IR sensor
- status: value indicating success or failure as explained below
  * 0: tsl2561.TSL2561_OK
  * 1: tsl2561.TSL2561_ERROR_I2CINIT: Can't initialize I2C bus
  * 2: tsl2561.TSL2561_ERROR_I2CBUSY: I2C bus busy
  * 3: tsl2561.TSL2561_ERROR_NOINIT: Initialize I2C bus before calling function
  * 4: tsl2561.TSL2561_ERROR_LAST

#### Example
``` lua
status = tsl2561.init(5,6,tsl2561.ADDRESS_FLOAT, tsl2561.PACKAGE_T_FN_CL)

if (status == 0) then
  ch0, ch1 = tsl2561.getrawchannels()
  print("Raw values: "..ch0,ch1)
  lux = tsl2561.getlux()
  print("Illuminance: "..lux.." lx") 
end
```
**-**[Back to Index](#index)

## ucg module

### Display Drivers
 - [ili9163_18x128x128_hw_spi()](#ucg_hw_spi)
 - [ili9341_18x240x320_hw_spi()](#ucg_hw_spi)
 - [pcf8833_16x132x132_hw_spi()](#ucg_hw_spi)
 - [seps225_16x128x128_univision_hw_spi()](#ucg_hw_spi)
 - [ssd1351_18x128x128_hw_spi()](#ucg_hw_spi)
 - [ssd1351_18x128x128_ft_hw_spi()](#ucg_hw_spi)
 - [ssd1331_18x96x64_univision_hw_spi()](#ucg_hw_spi)
 - [st7735_18x128x160_hw_spi()](#ucg_hw_spi)

## ucg.disp sub-module
 - [ucg.disp:begin()](https://github.com/olikraus/ucglib/wiki/reference#begin)
 - [ucg.disp:clearScreen()](https://github.com/olikraus/ucglib/wiki/reference#clearscreen)
 - [ucg.disp:draw90Line()](https://github.com/olikraus/ucglib/wiki/reference#draw90line)
 - [ucg.disp:drawBox()](https://github.com/olikraus/ucglib/wiki/reference#drawbox)
 - [ucg.disp:drawCircle()](https://github.com/olikraus/ucglib/wiki/reference#drawcircle)
 - [ucg.disp:drawDisc()](https://github.com/olikraus/ucglib/wiki/reference#drawdisc)
 - [ucg.disp:drawFrame()](https://github.com/olikraus/ucglib/wiki/reference#drawframe)
 - [ucg.disp:drawGlyph()](https://github.com/olikraus/ucglib/wiki/reference#drawglyph)
 - [ucg.disp:drawGradientBox()](https://github.com/olikraus/ucglib/wiki/reference#drawgradientbox)
 - [ucg.disp:drawGradientLine()](https://github.com/olikraus/ucglib/wiki/reference#drawgradientline)
 - [ucg.disp:drawHLine()](https://github.com/olikraus/ucglib/wiki/reference#drawhline)
 - [ucg.disp:drawLine()](https://github.com/olikraus/ucglib/wiki/reference#drawline)
 - [ucg.disp:drawPixel()](https://github.com/olikraus/ucglib/wiki/reference#drawpixel)
 - [ucg.disp:drawRBox()](https://github.com/olikraus/ucglib/wiki/reference#drawrbox)
 - [ucg.disp:drawRFrame()](https://github.com/olikraus/ucglib/wiki/reference#drawrframe)
 - [ucg.disp:drawString()](https://github.com/olikraus/ucglib/wiki/reference#drawstring)
 - [ucg.disp:drawTetragon()](https://github.com/olikraus/ucglib/wiki/reference#drawtetragon)
 - [ucg.disp:drawTriangle()](https://github.com/olikraus/ucglib/wiki/reference#drawrtiangle)
 - [ucg.disp:drawVLine()](https://github.com/olikraus/ucglib/wiki/reference#drawvline)
 - [ucg.disp:getFontAscent()](https://github.com/olikraus/ucglib/wiki/reference#getfontascent)
 - [ucg.disp:getFontDescent()](https://github.com/olikraus/ucglib/wiki/reference#getfontdescent)
 - [ucg.disp:getHeight()](https://github.com/olikraus/ucglib/wiki/reference#getheight)
 - [ucg.disp:getStrWidth()](https://github.com/olikraus/ucglib/wiki/reference#getstrwidth)
 - [ucg.disp:getWidth()](https://github.com/olikraus/ucglib/wiki/reference#getwidth)
 - [ucg.disp:print()](https://github.com/olikraus/ucglib/wiki/reference#print)
 - [ucg.disp:setClipRange()](https://github.com/olikraus/ucglib/wiki/reference#setcliprange)
 - [ucg.disp:setColor()](https://github.com/olikraus/ucglib/wiki/reference#setcolor)
 - [ucg.disp:setFont()](https://github.com/olikraus/ucglib/wiki/reference#setfont)
 - [ucg.disp:setFontMode()](https://github.com/olikraus/ucglib/wiki/reference#setfontmode)
 - [ucg.disp:setFontPosBaseline()](https://github.com/olikraus/ucglib/wiki/reference#setfontposbaseline)
 - [ucg.disp:setFontPosBottom()](https://github.com/olikraus/ucglib/wiki/reference#setfontposbottom)
 - [ucg.disp:setFontPosCenter()](https://github.com/olikraus/ucglib/wiki/reference#setfontposcenter)
 - [ucg.disp:setFontPosTop()](https://github.com/olikraus/ucglib/wiki/reference#setfontpostop)
 - [ucg.disp:setMaxClipRange()](https://github.com/olikraus/ucglib/wiki/reference#setmaxcliprange)
 - [ucg.disp:setPrintDir()](https://github.com/olikraus/ucglib/wiki/reference#setprintdir)
 - [ucg.disp:setPrintPos()](https://github.com/olikraus/ucglib/wiki/reference#setprintpos)
 - [ucg.disp:setRotate90()](https://github.com/olikraus/ucglib/wiki/reference#setrotate90)
 - [ucg.disp:setRotate180()](https://github.com/olikraus/ucglib/wiki/reference#setrotate180)
 - [ucg.disp:setRotate270()](https://github.com/olikraus/ucglib/wiki/reference#setrotate270)
 - [ucg.disp:setScale2x2()](https://github.com/olikraus/ucglib/wiki/reference#setscale2x2)
 - [ucg.disp:undoClipRange()](https://github.com/olikraus/ucglib/wiki/reference#undocliprange)
 - [ucg.disp:undoRotate()](https://github.com/olikraus/ucglib/wiki/reference#undorotate)
 - [ucg.disp:undoScale()](https://github.com/olikraus/ucglib/wiki/reference#undoscale)

## ucg.*_hw_spi()

## Constants
ucg.FONT_MODE_TRANSPARENT, ucg.FONT_MODE_SOLID, ucg.DRAW_UPPER_RIGHT,
ucg.DRAW_UPPER_LEFT, ucg.DRAW_LOWER_RIGHT, ucg.DRAW_LOWER_LEFT, ucg.DRAW_ALL

ucg.font_7x13B_tr, ...

#### Description
Initializes a display via Hardware SPI.

#### Syntax
ucg.st7735_18x128x160_hw_spi(cs, dc, res)

#### Parameters
cs: GPIO pin for /CS.<br />
dc: GPIO pin for DC.<br />
res: GPIO pin for /RES (optional).

#### Returns
ucg display.

#### Example
```lua
spi.setup(1, spi.MASTER, spi.CPOL_LOW, spi.CPHA_LOW, spi.DATABITS_8, 0)

cs  = 8 -- GPIO15, pull-down 10k to GND
dc  = 4 -- GPIO2
res = 0 -- GPIO16, RES is optional YMMV
disp = ucg.st7735_18x128x160_hw_spi(cs, dc, res)
```



##enduser_setup module
This module provides simple way of configuring esp8266 chips without using a serial interface or pre-programming wifi credentials onto the esp.

![](https://github.com/robertfoss/esp8266_nodemcu_wifi_setup/blob/images/screenshot.png?raw=true)

After running enduser_setup.start() a portal like the above can be accessed through a wireless network called SetupGadget_XXXXXX. The portal is used to submit the credentials for the wifi of the enduser.
After an IP address successfully has been obtained this module will stop as if enduser_setup.stop() had been called.

### enduser_setup.start()
#####Description
Start the captive portal.

#####Syntax
enduser_setup([onConfigured()], [onError(err_num, string)], [onDebug(string)])

#####Parameters
 - `onConfigured()`, this callback will be fired when an IP-address has been obtained, just before the enduser_setop module will terminate itself.
 - `onError()`, this callback will be fired if an error is encountered. err_num is a number describing the error, and string is a string containing a description of the error.
 - `onDebug()`, this callback is disabled in the default build of the enduser_setup module. It is intended to be used to find internal issues in the module. string is a string containing a description of what is going on.

#####Returns
 - `nil`

#####Example
   
```lua
enduser_setup.start(
  function()
    print("Connected to wifi as:" .. wifi.sta.getip())
  end,
  function(err, str)
    print("enduser_setup: Err #" .. err .. ": " .. str)
  end
);
```

### enduser_setup.stop()
#####Description
Stop the captive portal.

#####Syntax
enduser_setup.stop()

#####Parameters
 - `nil`

#####Returns
 - `nil`

#####Example
   
```lua
enduser_setup.stop();
```

**-**[Back to Index](#index)
