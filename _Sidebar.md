## 索引
[Change Log](#change_log)<br />
[新版GPIO索引](#new_gpio_map)<br />
[旧版GPIO索引](#old_gpio_map)<br />
### node 模块
 - [node.restart()](#noderestart)
 - [node.dsleep()](#nodedsleep)
 - [node.info()](#nodeinfo)
 - [node.chipid()](#nodechipid)
 - [node.flashid()](#nodeflashid)
 - [node.heap()](#nodeheap)
 - [node.key()](#nodekey) --deprecated
 - [node.led()](#nodeled) --deprecated
 - [node.input()](#nodeinput)
 - [node.output()](#nodeoutput)
 - [node.readvdd33()](#nodereadvdd33) --deprecated, moved to adc.readvdd33()
 - [node.compile()](#nodecompile)
 - [node.setcpufreq()](#nodesetcpufreq)
 - [node.restore()](#noderestore) --Added on 07/04/2015

### file 模块
 - [file.remove()](#fileremove)
 - [file.open()](#fileopen)
 - [file.close()](#fileclose)
 - [file.readline()](#filereadline)
 - [file.writeline()](#filewriteline)
 - [file.read()](#fileread)
 - [file.write()](#filewrite)
 - [file.flush()](#fileflush)
 - [file.seek()](#fileseek)
 - [file.list()](#filelist)
 - [file.format()](#fileformat)
 - [file.rename()](#filerename)
 - [file.fsinfo()](#filefsinfo)

### wifi 模块
 - [wifi.setmode()](#wifisetmodemode)
 - [wifi.getmode()](#wifigetmodemode)
 - [wifi.getchannel()](#wifigetchannel) --Added on 06/16/2015
 - [wifi.setphymode()](#wifisetphymode) --Added on 06/16/2015
 - [wifi.getphymode()](#wifigetphymode) --Added on 06/16/2015
 - [wifi.startsmart()](#wifistartsmart)
 - [wifi.stopsmart()](#wifistopsmart)
 - [wifi.sleeptype()](#wifisleeptype)

### wifi.sta 子模块
 - [wifi.sta.getconfig()](#wifistagetconfig) --Added on 06/16/2015
 - [wifi.sta.config()](#wifistaconfig) --Updated on 06/16/2015
 - [wifi.sta.connect()](#wifistaconnect)
 - [wifi.sta.disconnect()](#wifistadisconnect)
 - [wifi.sta.autoconnect()](#wifistaautoconnect)
 - [wifi.sta.getip()](#wifistagetip)
 - [wifi.sta.setip()](#wifistasetip)
 - [wifi.sta.getmac()](#wifistagetmac) --Updated on 06/16/2015
 - [wifi.sta.setmac()](#wifistasetmac) --Updated on 06/16/2015
 - [wifi.sta.getap()](#wifistagetap) --Updated on 06/16/2015
 - [wifi.sta.status()](#wifistastatus)
 - [wifi.sta.getbroadcast()](#wifistagetbroadcast)
 
### wifi.ap 子模块
 - [wifi.ap.config()](#wifiapconfig)
 - [wifi.ap.getip()](#wifiapgetip)
 - [wifi.ap.setip()](#wifiapsetip)
 - [wifi.ap.getmac()](#wifiapgetmac)
 - [wifi.ap.setmac()](#wifiapsetmac) --Updated on 06/16/2015
 - [wifi.ap.getbroadcast()](#wifiapgetbroadcast)

### timer 模块
 - [tmr.delay()](#tmrdelay)
 - [tmr.now()](#tmrnow)
 - [tmr.alarm()](#tmralarm)
 - [tmr.stop()](#tmrstop)
 - [tmr.wdclr()](#tmrwdclr)
 - [tmr.time()](#tmrtime)

### gpio 模块
 - [gpio.mode()](#gpiomode)
 - [gpio.read()](#gpioread)
 - [gpio.write()](#gpiowrite)
 - [gpio.trig()](#gpiotrig)

### pwm 模块
- [pwm.setup()](#pwmsetup)
- [pwm.close()](#pwmclose)
- [pwm.start()](#pwmstart)
- [pwm.stop()](#pwmstop)
- [pwm.setclock()](#pwmsetclock)
- [pwm.getclock()](#pwmgetclock)
- [pwm.setduty()](#pwmsetduty)
- [pwm.getduty()](#pwmgetduty)

### net 模块
 - [net.createServer()](#netcreateserver)
 - [net.createConnection()](#netcreateconnection)

### net.server 子模块
 - [net.server:listen()](#netserverlisten)
 - [net.server:close()](#netserverclose)

### net.socket 子模块
 - [net.socket:connect()](#netsocketconnect)
 - [net.socket:send()](#netsocketsend)
 - [net.socket:on()](#netsocketon)
 - [net.socket:close()](#netsocketclose)
 - [net.socket:dns()](#netsocketdns)

### i2c 模块
 - [i2c.setup()](#i2csetup)
 - [i2c.start()](#i2cstart)
 - [i2c.stop()](#i2cstop)
 - [i2c.address()](#i2caddress)
 - [i2c.write()](#i2cwrite)
 - [i2c.read()](#i2cread)

### adc 模块
 - [adc.read()](#adcread)
 - [adc.readvdd33()](#adcreadvdd33)

### uart 模块
 - [uart.setup()](#uartsetup)
 - [uart.on()](#uarton)
 - [uart.write()](#uartwrite)

### 1-wire 模块
 - [ow.setup()](#owsetup)
 - [ow.reset()](#owreset)
 - [ow.skip()](#owskip)
 - [ow.select()](#owselect)
 - [ow.write()](#owwrite)
 - [ow.write_bytes()](#owwritebytes)
 - [ow.read()](#owread)
 - [ow.read_bytes()](#owreadbytes)
 - [ow.depower()](#owdepower)
 - [ow.reset_search()](#owresetsearch)
 - [ow.target_search()](#owtargetsearch)
 - [ow.search()](#owsearch)
 - [ow.crc8()](#owcrc8)
 - [ow.check_crc16()](#owcheckcrc16)
 - [ow.crc16()](#owcrc16)

### bit 模块
 - [bit.bnot()](#bitbnot)
 - [bit.band()](#bitband)
 - [bit.bor()](#bitbor)
 - [bit.bxor()](#bitbxor)
 - [bit.lshift()](#bitlshift)
 - [bit.rshift()](#bitrshift)
 - [bit.arshift()](#bitarshift)
 - [bit.bit()](#bitbit)
 - [bit.set()](#bitset)
 - [bit.clear()](#bitclear)
 - [bit.isset()](#bitisset)
 - [bit.isclear()](#bitisclear)

### spi 模块
 - [spi.setup()](#spisetup)
 - [spi.send()](#spisend)
 - [spi.recv()](#spirecv)

### mqtt 模块
 - [mqtt.Client()](#mqttclient)

### mqtt.client 子模块
 - [mqtt.client:lwt()](#mqttclientlwt)
 - [mqtt.client:connect()](#mqttclientconnect)
 - [mqtt.client:close()](#mqttclientclose)
 - [mqtt.client:publish()](#mqttclientpublish)
 - [mqtt.client:subscribe()](#mqttclientsubscribe)
 - [mqtt.client:on()](#mqttclienton)

### WS2812 模块
 - [ws2812.writergb()](#ws2812_writergb)

### cjson 模块
 - [cjson.encode()](#cjson_encode)
 - [cjson.decode()](#cjson_decode)

### crypto 模块
  - [crypto.hash()](#crypto_hash)
  - [crypto.hmac()](#crypto_hmac)
  - [crypto.mask()](#crypto_mask)
  - [crypto.toHex()](#crypto_tohex)
  - [crypto.toBase64()](#crypto_tobase64)

### u8g 模块
- [u8g.ssd1306_128x64_i2c()](#u8g_ssd1306_128x64_i2c)
- [u8g.ssd1306_128x64_spi()](#u8g_ssd1306_128x64_spi)
- [u8g.pcd8544_84x48()](#u8g.pcd8544_84x48)

### u8g.disp 子模块
- [u8g.disp:begin()](https://code.google.com/p/u8glib/wiki/userreference#begin)
- [u8g.disp:drawBitmap()](#u8gdisp_drawBitmap)
- [u8g.disp:drawBox()](https://code.google.com/p/u8glib/wiki/userreference#drawBox)
- [u8g.disp:drawCircle()](https://code.google.com/p/u8glib/wiki/userreference#drawCircle)
- [u8g.disp:drawDisc()](https://code.google.com/p/u8glib/wiki/userreference#drawDisc)
- [u8g.disp:drawEllipse()](https://code.google.com/p/u8glib/wiki/userreference#drawEllipse)
- [u8g.disp:drawFilledEllipse()](https://code.google.com/p/u8glib/wiki/userreference#drawFilledEllipse)
- [u8g.disp:drawFrame()](https://code.google.com/p/u8glib/wiki/userreference#drawFrame)
- [u8g.disp:drawHLine()](https://code.google.com/p/u8glib/wiki/userreference#drawHLine)
- [u8g.disp:drawLine()](https://code.google.com/p/u8glib/wiki/userreference#drawLine)
- [u8g.disp:drawPixel()](https://code.google.com/p/u8glib/wiki/userreference#drawPixel)
- [u8g.disp:drawRBox()](https://code.google.com/p/u8glib/wiki/userreference#drawRBox)
- [u8g.disp:drawRFrame()](https://code.google.com/p/u8glib/wiki/userreference#drawRFrame)
- [u8g.disp:drawStr()](https://code.google.com/p/u8glib/wiki/userreference#drawStr)
- [u8g.disp:drawStr90()](https://code.google.com/p/u8glib/wiki/userreference#drawStr90)
- [u8g.disp:drawStr180()](https://code.google.com/p/u8glib/wiki/userreference#drawStr180)
- [u8g.disp:drawStr270()](https://code.google.com/p/u8glib/wiki/userreference#drawStr270)
- [u8g.disp:drawTriangle()](https://code.google.com/p/u8glib/wiki/userreference#drawTriangle)
- [u8g.disp:drawVLine()](https://code.google.com/p/u8glib/wiki/userreference#drawVLine)
- [u8g.disp:drawXBM()](#u8gdisp_drawXBM)
- [u8g.disp:firstPage()](https://code.google.com/p/u8glib/wiki/userreference#firstPage)
- [u8g.disp:getColorIndex()](https://code.google.com/p/u8glib/wiki/userreference#getColorIndex)
- [u8g.disp:getFontAscent()](https://code.google.com/p/u8glib/wiki/userreference#getFontAscent)
- [u8g.disp:getFontDescent()](https://code.google.com/p/u8glib/wiki/userreference#getFontDescent)
- [u8g.disp:getFontLineSpacing()](https://code.google.com/p/u8glib/wiki/userreference#getFontLineSpacing)
- [u8g.disp:getHeight()](https://code.google.com/p/u8glib/wiki/userreference#getHeight)
- [u8g.disp:getMode()](https://code.google.com/p/u8glib/wiki/userreference#getMode)
- [u8g.disp:getWidth()](https://code.google.com/p/u8glib/wiki/userreference#getWidth)
- [u8g.disp:getStrWidth()](https://code.google.com/p/u8glib/wiki/userreference#getStrWidth)
- [u8g.disp:nextPage()](https://code.google.com/p/u8glib/wiki/userreference#nextPage)
- [u8g.disp:setColorIndex()](https://code.google.com/p/u8glib/wiki/userreference#setColorIndex)
- [u8g.disp:setDefaultBackgroundColor()](https://code.google.com/p/u8glib/wiki/userreference#setDefaultBackgroundColor)
- [u8g.disp:setDefaultForegroundColor()](https://code.google.com/p/u8glib/wiki/userreference#setDefaultForegroundColor)
- [u8g.disp:setFont()](#u8gdisp_setFont)
- [u8g.disp:setFontLineSpacingFactor()](https://code.google.com/p/u8glib/wiki/userreference#setFontLineSpacingFactor)
- [u8g.disp:setFontPosBaseline()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosBaseline)
- [u8g.disp:setFontPosBottom()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosBottom)
- [u8g.disp:setFontPosCenter()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosCenter)
- [u8g.disp:setFontPosTop()](https://code.google.com/p/u8glib/wiki/userreference#setFontPosTop)
- [u8g.disp:setFontRefHeightAll()](https://code.google.com/p/u8glib/wiki/userreference#setFontRefHeightAll)
- [u8g.disp:setFontRefHeightExtendedText()](https://code.google.com/p/u8glib/wiki/userreference#setFontRefHeightExtendedText)
- [u8g.disp:setFontRefHeightText()](https://code.google.com/p/u8glib/wiki/userreference#setFontRefHeightText)
- [u8g.disp:setRot90()](https://code.google.com/p/u8glib/wiki/userreference#setRot90)
- [u8g.disp:setRot180()](https://code.google.com/p/u8glib/wiki/userreference#setRot180)
- [u8g.disp:setRot270()](https://code.google.com/p/u8glib/wiki/userreference#setRot270)
- [u8g.disp:setScale2x2()](https://code.google.com/p/u8glib/wiki/userreference#setScale2x2)
- [u8g.disp:sleepOn()](https://code.google.com/p/u8glib/wiki/userreference#sleepOn)
- [u8g.disp:sleepOff()](https://code.google.com/p/u8glib/wiki/userreference#sleepOff)
- [u8g.disp:undoRotation()](https://code.google.com/p/u8glib/wiki/userreference#undoRotation)
- [u8g.disp:undoScale()](https://code.google.com/p/u8glib/wiki/userreference#undoScale)

### dht 模块
 - [dht.read()](#dhtread)
 - [dht.read11()](#dhtread11)
 - [dht.readxx()](#dhtreadxx)