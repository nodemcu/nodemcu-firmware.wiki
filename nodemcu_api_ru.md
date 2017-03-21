# **Описание NodeMCU API** #
Перевод 4refr0nt [esp8266.ru](http://esp8266.ru)<br />
[Обсуждение перевода](http://esp8266.ru/forum/threads/russkij-perevod-nodemcu-api.138/)<br />
###Версия перевода 
09.03.2015<br />
###Последняя правка 21.03.2017 by Pavlines

###TODO

Перевод команд onewire, bit и spi<br />

###NodeMCU version 0.9.5 build 2015-02-13


##INDEX
 - [Change Log](https://github.com/nodemcu/nodemcu-firmware/wiki)
 - [New GPIO Map](#new_gpio_map)
 - [Old GPIO Map](#old_gpio_map)

###Команды node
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
 - [node.readvdd33()](#nodereadvdd33)
 - [node.compile()](#nodecompile)

###Файловая система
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

###wifi
 - [wifi.setmode(mode)](#wifisetmode)
 - [wifi.getmode(mode)](#wifigetmode)
 - [wifi.startsmart()](#wifistartsmart)
 - [wifi.stopsmart()](#wifistopsmart)
 - [wifi.sleeptype()](#wifisleeptype)

###wifi.sta клиент
 - [wifi.sta.config()](#wifistaconfig)
 - [wifi.sta.connect()](#wifistaconnect)
 - [wifi.sta.disconnect()](#wifistadisconnect)
 - [wifi.sta.autoconnect()](#wifistaautoconnect)
 - [wifi.sta.getip()](#wifistagetip)
 - [wifi.sta.setip()](#wifistasetip)
 - [wifi.sta.getmac()](#wifistagetmac)
 - [wifi.sta.setmac()](#wifistasetmac)
 - [wifi.sta.getap()](#wifistagetap)
 - [wifi.sta.status()](#wifistastatus)
 - [wifi.sta.getbroadcast()](#wifistagetbroadcast)
 
###wifi.ap точка доступа
 - [wifi.ap.config()](#wifiapconfig)
 - [wifi.ap.getip()](#wifiapgetip)
 - [wifi.ap.setip()](#wifiapsetip)
 - [wifi.ap.getmac()](#wifiapgetmac)
 - [wifi.ap.setmac()](#wifiapsetmac)
 - [wifi.ap.getbroadcast()](#wifiapgetbroadcast)

###timer 
 - [tmr.delay()](#tmrdelay)
 - [tmr.now()](#tmrnow)
 - [tmr.alarm()](#tmralarm)
 - [tmr.stop()](#tmrstop)
 - [tmr.wdclr()](#tmrwdclr)
 - [tmr.time()](#tmrtime)

###gpio
 - [gpio.mode()](#gpiomode)
 - [gpio.read()](#gpioread)
 - [gpio.write()](#gpiowrite)
 - [gpio.trig()](#gpiotrig)

###dht
 - [dht.read()](#dhtread)
 - [dht.read11()](#dhtread11)
 - [dht.readxx()](#dhtreadxx)

###pwm ШИМ
- [pwm.setup()](#pwmsetup)
- [pwm.close()](#pwmclose)
- [pwm.start()](#pwmstart)
- [pwm.stop()](#pwmstop)
- [pwm.setclock()](#pwmsetclock)
- [pwm.getclock()](#pwmgetclock)
- [pwm.setduty()](#pwmsetduty)
- [pwm.getduty()](#pwmgetduty)

###net module
 - [net.createServer()](#netcreateserver)
 - [net.createConnection()](#netcreateconnection)

###net.server sub-module
 - [net.server:listen()](#netserverlisten)
 - [net.server:close()](#netserverclose)

###net.socket sub-module
 - [net.socket:connect()](#netsocketconnect)
 - [net.socket:send()](#netsocketsend)
 - [net.socket:on()](#netsocketon)
 - [net.socket:close()](#netsocketclose)
 - [net.socket:dns()](#netsocketdns)

###i2c module
 - [i2c.setup()](#i2csetup)
 - [i2c.start()](#i2cstart)
 - [i2c.stop()](#i2cstop)
 - [i2c.address()](#i2caddress)
 - [i2c.write()](#i2cwrite)
 - [i2c.read()](#i2cread)

###adc module
 - [adc.read()](#adcread)

###uart module
 - [uart.setup()](#uartsetup)
 - [uart.on()](#uarton)
 - [uart.write()](#uartwrite)

###1-wire module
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

###bit module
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
###spi module
 - [spi.setup()](#spisetup)
 - [spi.send()](#spisend)
 - [spi.recv()](#spirecv)
###mqtt module
 - [mqtt.Client()](#mqttclient)

###mqtt.client sub-module
 - [mqtt.client:lwt()](#mqttclientlwt)
 - [mqtt.client:connect()](#mqttclientconnect)
 - [mqtt.client:close()](#mqttclientclose)
 - [mqtt.client:publish()](#mqttclientpublish)
 - [mqtt.client:subscribe()](#mqttclientsubscribe)
 - [mqtt.client:on()](#mqttclienton)

**-**[Содержание](#index)

##Новая таблица GPIO (начиная с версии 20141219 и более поздние)

##new_gpio_map

| IO индекс| ESP8266 пин | IO индекс| ESP8266 пин |
|---------:|:------------|---------:|:------------|
|    0 [*] | GPIO16      |        7 | GPIO13      |       
|        1 | GPIO5       |        8 | GPIO15      |
|        2 | GPIO4       |        9 | GPIO3       |
|        3 | GPIO0       |       10 | GPIO1       |
|        4 | GPIO2       |       11 | GPIO9       |
|        5 | GPIO14      |       12 | GPIO10      |
|        6 | GPIO12      |          |             |


** [*] D0(GPIO16) может быть использован только как gpio чтение/запись. Нет поддержки прерываний. Нет pwm/i2c/ow **

**-**[Содержание](#index)

##Старая таблица GPIO (до версии 20141212)

##old_gpio_map

| IO индекс| ESP8266 пин | IO индекс| ESP8266 пин |
|---------:|:------------|---------:|:------------|
|        0 | GPIO12      |        6 | GPIO9       |
|        1 | GPIO13      |        7 | GPIO10      |
|        2 | GPIO14      |        8 | GPIO0       |
|        3 | GPIO15      |        9 | GPIO2       |
|        4 | GPIO3       |       10 | GPIO4       |
|        5 | GPIO1       |       11 | GPIO5       |
  
**-**[Содержание](#index)

#Как прошить NodeMCU
###Адрес

nodemcu_512k.bin: 0x00000<br />
Используйте NodeMCU flash tool:<br />
[nodemcu-flasher](https://github.com/nodemcu/nodemcu-flasher)
или любую другую программу

#node
## node.restart()
####Описание<br />
Перезагрузка устройства

####Синтаксис<br />
`node.restart()`

####Параметры
 <br /> `nil`

####Возвращаемые значения
 <br /> `nil`

####Пример
   
```
    lua
    node.restart();
```

####Смотри также
 - [Содержание](#index)


## node.dsleep()
####Описание<br />
Переход в режим глубокого сна, просыпается по таймауту

####Синтаксис <br />
`node.dsleep(us, option)`

**Примечание:** Эта функция может быть использована только тогда, когда esp8266 PIN32(RST) и PIN8(XPD_DCDC aka GPIO16) соединены вместе.

####Параметры<br />
 - `us`: number(Integer) или nil, время в микросекундах. Если us = 0, то засыпает "навсегда". Если us = nil, время сна не будет установлено.

 - `option`: number(Integer) or nil. Если option = nil, будет установлено предыдущее значение по умолчанию.

####Возвращает<br />
- `nil`

####Пример<br />

```
    lua
    --do nothing
    node.dsleep()
    --sleep μs
    node.dsleep(1000000)
    --set sleep option, then sleep μs
    node.dsleep(1000000, 4)
    --set sleep option only
    node.dsleep(nil,4)
```

####Смотри также
**-** [Содержание](#index)


## node.info()
####Описание<br />
Возвращает версию NodeMCU, chipid, flashid, размер flash, режим flash, скорость flash.

####Синтаксис<br />
`node.info()`

####Параметры<br />
 - `nil`

####Возвращает<br />
 - `majorVer` (number)
 - `minorVer` (number)
 - `devVer` (number)
 - `chipid` (number)
 - `flashid` (number)
 - `flashsize` (number)
 - `flashmode` (number)
 - `flashspeed` (number)

####Пример

```
    majorVer, minorVer, devVer, chipid, flashid, flashsize, flashmode, flashspeed = node.info();
    print("NodeMCU "..majorVer.."."..minorVer.."."..devVer)
```

####Смотри также
**-** [Содержание](#index)


## node.chipid()
####Описание<br />
Возвращает chip ID

####Синтаксис<br />
`node.chipid()`

####Параметры<br />
- `nil`

####Возвращает
number:chip ID

####Пример

```
    id = node.chipid();
```

####Смотри также
**-** [Содержание](#index)


## node.flashid()
####Описание<br />
Возвращает flashid ID

####Синтаксис<br />
`node.flashid()`

####Параметры
- `nil`

####Возвращает<br />
`number:flash ID`

####Пример

```
    flashid = node.flashid();
```

####Смотри также
**-** [Содержание](#index)


## node.heap()
####Описание<br />
Возвращает размер свободной памяти в байтах

####Синтаксис<br />
`node.heap()`

####Параметры
- `nil`

####Возвращает<br />
number: размер свободной памяти в байтах

####Пример

```
    heap_size = node.heap();
```

####Смотри также
**-** [Содержание](#index)


## node.key()
####Описание<br />
Задает функцию, вызываемую при нажатии ключа, ключ подключен к GPIO16.

####Синтаксис<br />
`node.key(type, function())`

####Параметры<br />
- type: тип нажатия, строка "long" или "short". long: нажать и удерживать более 3 сек, short: короткое нажатие(менее 3 сек)<br />
- function(): пользовательская функция, которая будет выполнена при нажатии ключа. Если nil, отменяет вызов функции по нажатию.<br />
- Действие по умолчанию: long: изменяет частоту мерцания светодиода,  short: сброс чипа

####Возвращаемые значения<br />
`nil`

####Пример    
```lua
    node.key("long", function() print('hello world') end)
```

####Смотрите также
**-** [node.led](#nodeled)

**-** [Содержание](#index)


## node.led()
####Описание<br />
Задает время включения/выключения светодиода, подключенного к GPIO16, аналогично node.key()

####Синтаксис<br />
`node.led(low, high)`

####Параметры<br />
- Low: время нахождения светодиода в ВЫКЛЮЧЕННОМ состоянии, При low=0 светодио включен всегда. Время задается в миллисекундах, разрешение: 80~100мс<br />
- High: время нахождения светодиода в ВКЛЮЧЕННОМ состоянии. Время задается в миллисекундах, разрешение: 80~100мс

####Возвращаемые значения<br />
`nil`

####Пример

```lua
    -- светодиод включен постоянно
    node.led(0);
```

####Смотрите также
**-** [node.key](#nodekey)

**-** [Содержание](#index)


## node.input()
####Описание<br />
Принимает строку и передает ее на выполнение в Lua интепретатор.<br />
Аналогично pcall(loadstring(str)), но поддерживает значения, состоящие из нескольких строк.

####Синтаксис<br />
`node.input(str)`

####Параметры<br />
- str: Lua порция, чанк (chunk)

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- never use node.input() in console. no effect.
    sk:on("receive", function(conn, payload) node.input(payload) end)
```

####Смотрите также
**-**   []()

**-** [Содержание](#index)


## node.output()
####Описание<br />
Прямой вывод из lua интерпретатора в функцию

####Синтаксис<br />
`node.output(function(str), serial_debug)`

####Параметры<br />
- function(str): функция, принимающая str (может передать данные в сокет).<br />
- serial_debug: 1 вывод также в последовательный порт. 0: без вывода в последовательный порт

####Возвращаемые значения<br />
`nil`

####Пример

```
    function tonet(str)
      sk:send(str)
      -- print(str) WRONG!!! never ever print something in this function
      -- because this will cause a recursive function call!!!
    end
    node.ouput(tonet, 1)  -- serial also get the lua output.
```

```lua
    -- a simple telnet server
    s=net.createServer(net.TCP) 
    s:listen(2323,function(c) 
       con_std = c `
       function s_output(str) 
          if(con_std~=nil) 
             then con_std:send(str) 
          end 
       end 
       node.output(s_output, 0)   -- re-direct output to function s_ouput.
       c:on("receive",function(c,l) 
          node.input(l)           -- works like pcall(loadstring(l)) but support multiple separate line
       end) 
       c:on("disconnection",function(c) 
          con_std = nil 
          node.output(nil)        -- un-regist the redirect output function, output goes to serial
       end) 
    end)
```

####Смотрите также
**-**   []()

**-** [Содержание](#index)


## node.readvdd33()
####Описание<br />
Считывает значение напряжения на пине vdd33

####Синтаксис<br />
`node.readvdd33()`

####Параметры<br />
нет
####Возвращаемые значения<br />
mV

####Пример

```
    print(node.readvdd33())
```
output
>3345

```lua
    v = node.readvdd33() / 1000
    print(v)
    v=nil
```
output
>3.315

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## node.compile()
####Описание<br />
Компилирует lua текстовый файл в бинарный lua файл и сохраняет его с расширением .lc

####Синтаксис<br />
`node.compile("file.lua")`

####Параметры<br />
- lua текстовый файл с расширением ".lua"
####Возвращаемые значения<br />
`nil`

####Пример

```
  file.open("hello.lua","w+")
  file.writeline([[print("hello nodemcu")]])
  file.writeline([[print(node.heap())]])
  file.close()

  node.compile("hello.lua")
  dofile("hello.lua")
  dofile("hello.lc")
```

####Смотрите также
**-**   []()

**-** [Содержание](#index)


#file module
## file.remove()
####Описание<br />
Удаляет файл из файловой системы

####Синтаксис<br />
`file.remove(filename)`

####Параметры<br />
- filename: имя файла для удаления

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- remove "foo.lua" from file system.
    file.remove("foo.lua")
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.close()](#file_close)

**-** [Содержание](#index)


## file.open()
####Описание<br />
Открывает файл для чтения/записи

####Синтаксис<br />
`file.open(filename, mode)`

####Параметры<br />
- filename: имя файла, папки/каталоги не поддерживаются<br />
- режим:<br />
   "r": чтение (по умолчанию)<br />
   "w": запись<br />
   "a": добавление<br />
   "r+": обновление, все предыдущие данные сохраняются<br />
   "w+": обновление, все предыдущие данные удаляются<br />
   "a+": добавление c обновлением, предыдущие данные сохраняются, запись доступна только в конец файла

####Возвращаемые значения<br />
nil: файл не существует или не может быть открыт<br />
true: успешное открытие файла

####Пример

```
    -- open 'init.lua', print the first line.
    file.open("init.lua", "r")
    print(file.readline())
    file.close()
```

####Смотрите также
**-**   [file.close()](#file_close)<br />
**-**   [file.readline()](#file_readline)

**-** [Содержание](#index)


## file.close()
####Описание<br />
Закрывает открытый ранее файл

####Синтаксис<br />
`file.close()`

####Параметры<br />
`nil`

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- open 'init.lua', print the first line.
    file.open("init.lua", "r")
    print(file.readline())
   file.close()
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.readline()](#file_readline)

**-** [Содержание](#index)


## file.readline()
####Описание<br />
Считывает одну строку из ранее открытого файла

####Синтаксис<br />
`file.readline()`

####Параметры<br />
`nil`

####Возвращаемые значения<br />
Содержимое файла, строка за строкой, включая символ конца строки EOL('\n')<br />
Возвращает nil при достижении конца файла (EOF).

####Пример

```
    -- print the first line of 'init.lua'
    file.open("init.lua", "r")
    print(file.readline())
    file.close()
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.close()](#file_close)

**-** [Содержание](#index)


## file.writeline()
####Описание<br />
Записывает строку в ранее открытый файл добавляя в ее конец символ конца строки '\n'.

####Синтаксис<br />
`file.writeline(string)`

####Параметры<br />
- string: строка для записи в файл

####Возвращаемые значения<br />
true: успех<br />
nil: ошибка

####Пример

```
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.writeline('foo bar')
    file.close()
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.write()](#file_write)

**-** [Содержание](#index)


## file.read()
####Описание<br />
Чтение содержимого ранее открытого файла

####Синтаксис<br />
`file.read()`

####Параметры<br />
Если параметры не указаны, то возвращает все содержимое файла
Если указано целое число n, то происходит чтение только n байт из файла, или меньше, если обнаружен конец файла EOF
Если указана строка "q", то происходит чтение из файла до тех пор, пока не встретится 'q' или обнаружен конец файла EOF

####Возвращаемые значения<br />
Содержимое файла в виде строки<br />
Возвращает nil если обнаружен конец файла EOF

####Пример

```
    -- print the first line of 'init.lua'
    file.open("init.lua", "r")
    print(file.read('\r'))
    file.close()

    -- print the first 5 byte of 'init.lua'
    file.open("init.lua", "r")
    print(file.read(5))
    file.close()
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.close()](#file_close)

**-** [Содержание](#index)


## file.write()
####Описание<br />
Запись в файл

####Синтаксис<br />
`file.write(string)`

####Параметры<br />
- string: содержимое для записи в файл

####Возвращаемые значения<br />
true: успех<br />
nil: ошибка

####Пример

```
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.write('foo bar')
    file.close()
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.writeline()](#file_writeline)

**-** [Содержание](#index)


## file.flush()
####Описание<br />
Сохраняет все данные, записанные в файл

####Синтаксис<br />
`file.flush()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.write('foo bar')
    file.flush()
    file.close()
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.writeline()](#file_writeline)

**-** [Содержание](#index)


## file.seek()
####Описание<br />
Управляет позицией указателя в файле, отсчет идет от начала файла, к позиции со смещением плюс база, задаваемая строкой whence.

####Синтаксис<br />
`file.seek(whence, offset)`

####Параметры<br />
- `whence:<br />
    "set": базовая позиция 0 (начало файла);<br />
    "cur": считать базовой текущую позицию;(по умолчанию)<br />
    "end": базовая позиция конец файла EOF;<br />
- offset: смещение, по умолчанию 0

####Возвращаемые значения<br />
успех: возвращает позицию в файле после выполнения операции<br />
ошибка: возвращает nil

####Пример

```
    -- open 'init.lua' in 'a+' mode
    file.open("init.lua", "a+")
    -- write 'foo bar' to the end of the file
    file.write('foo bar')
    file.flush()
    file.seek("set")
    print(file.readline())
    file.close()
```

####Смотрите также
**-**   [file.open()](#file_open)<br />
**-**   [file.writeline()](#file_writeline)

**-** [Содержание](#index)


## file.list()
####Описание<br />
Список всех файлов

####Синтаксис<br />
`file.list()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
таблица lua со структурой {file name: file size}

####Пример

```
    l = file.list();
    for k,v in pairs(l) do
      print("name:"..k..", size:"..v)
    end
```

####Смотрите также
**-**   [file.remove()](#file_remove)

**-** [Содержание](#index)


## file.format()
####Описание<br />
Форматирование файловой системы

####Синтаксис<br />
`file.format()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil`

####Пример

```
    file.format()
```

####Смотрите также
**-**   [file.remove()](#file_remove)

**-** [Содержание](#index)

## file.rename()
####Описание<br />
Переименование файла. **Примечание:** если файл был открыт ранее, то происходит закрытие файла

####Синтаксис<br />
`file.rename(oldname, newname)`

####Параметры<br />
- oldname: старое имя файла, директории/папки/каталоги не поддерживаются<br />
- newname: новое имя файла, директории/папки/каталоги не поддерживаются<br />

####Возвращаемые значения<br />
false: ошибка<br />
true: успех

####Пример

```
    -- rename file 'temp.lua' to 'init.lua'.
    file.rename("temp.lua","init.lua")
```

####Смотрите также
**-**   [file.close()](#file_close)<br />

**-** [Содержание](#index)


#wifi
##Константы<br />
`wifi.STATION, wifi.SOFTAP, wifi.STATIONAP`


## wifi.setmode()
####Описание<br />
Устанавливает режим wifi клиента и/или точки доступа (mode)

####Синтаксис<br />
`wifi.setmode(mode)`

####Параметры<br />
- mode: одна из констант: wifi.STATION, wifi.SOFTAP or wifi.STATIONAP

####Возвращаемые значения<br />
Текущий режим после выполнения команды

####Пример

```
    wifi.setmode(wifi.STATION)
```

####Смотрите также
**-**   [wifi.getmode()](#wifi_getmode)


**-** [Содержание](#index)


## wifi.getmode()
####Описание<br />
Позволяет получить текущий режим wifi.

####Синтаксис<br />
`wifi.getmode()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
wifi режим

####Пример

```
    print(wifi.getmode())
```

####Смотрите также
**-**   [wifi.setmode()](#wifi_setmode)


**-** [Содержание](#index)


## wifi.startsmart()
####Описание<br />
Запускает процесс автоконфигурации, если успешно, то устанавливает ssid и пароль

####Синтаксис<br />
`wifi.startsmart(channel, function succeed_callback())`

####Параметры<br />

- channel: 1~13, стартовый канал для поиска, если nil, то 6 по умолчанию.  20 сек на каждый канал.<br />
- succeed_callback: функция, которая вызывается после успешного выполнения команды и подключения к точке доступа

####Возвращаемые значения<br />
`nil`

####Пример

```lua
    wifi.startsmart(6, function() end)
```

####Смотрите также
**-**   [wifi.stopsmart()](#wifi_stopsmart)


**-** [Содержание](#index)


## wifi.stopsmart()
####Описание<br />
Остановка процесса автоконфигурации

####Синтаксис<br />
`wifi.stopsmart()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil`

####Пример

```
    wifi.stopsmart()
```

####Смотрите также
**-**   [wifi.startsmart()](#wifi_startsmart)

**-** [Содержание](#index)


## wifi.sleeptype()
####Описание<br />
Задает режим сна для wifi модема

####Синтаксис<br />
`type_actual = wifi.sleeptype(type_need)`

####Параметры<br />
- type_need:<br />
- wifi.NONE_SLEEP, wifi.LIGHT_SLEEP, wifi.MODEM_SLEEP

####Возвращаемые значения<br />
type_actual:<br />
wifi.NONE_SLEEP, wifi.LIGHT_SLEEP, wifi.MODEM_SLEEP

####Пример

```
    realtype = wifi.sleeptype(wifi.MODEM_SLEEP)
```

####Смотрите также
**-**   [node.dsleep()](#node_dsleep)

**-** [Содержание](#index)


#wifi.sta module


## wifi.sta.config()
####Описание<br />
Задает ssid и пароль роутера, к которому подключаемся в режиме wifi клиента

####Синтаксис<br />
`wifi.sta.config(ssid, password)`

####Параметры<br />
- ssid: строка длинной менее 32 байт.<br />
- password: строка длинной менее 64 байт.

####Возвращаемые значения<br />
`nil`

####Пример

```
    wifi.sta.config("myssid","mypassword")
```

####Смотрите также
**-**   [wifi.sta.connect()](#wifi_sta_connect)<br />
**-**   [wifi.sta.disconnect()](#wifi_sta_disconnect)


**-** [Содержание](#index)


## wifi.sta.connect()
####Описание<br />
`Подключается к wifi точке доступа (режим wifi клиента)

####Синтаксис<br />
`wifi.sta.connect()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil`

####Пример

```
    wifi.sta.connect()
```

####Смотрите также
**-**   [wifi.sta.disconnect()](#wifi_sta_disconnect)<br />
**-**   [wifi.sta.config()](#wifi_sta_config)


**-** [Содержание](#index)


## wifi.sta.disconnect()
####Описание<br />
Отключается от wifi точки доступа (режим wifi клиента)

####Синтаксис<br />
`wifi.sta.disconnect()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil`

####Пример

```
    wifi.sta.disconnect()
```

####Смотрите также
**-**   [wifi.sta.config()](#wifi_sta_config)<br />
**-**   [wifi.sta.connect()](#wifi_sta_connect)


**-** [Содержание](#index)


## wifi.sta.autoconnect()
####Описание<br />
Задает автоподключение к wifi точке доступа (режим wifi клиента)
auto connect to AP in station mode.

####Синтаксис<br />
`wifi.sta.autoconnect(auto)`

####Параметры<br />
- auto: 0 отключить автоподключение. 1 включить автоподключение

####Возвращаемые значения<br />
`nil`

####Пример

```
    wifi.sta.autoconnect()
```

####Смотрите также
**-**   [wifi.sta.config()](#wifi_sta_config)<br />
**-**   [wifi.sta.connect()](#wifi_sta_connect)<br />
**-**   [wifi.sta.disconnect()](#wifi_sta_disconnect)`

**-** [Содержание](#index)

## wifi.sta.getip()
####Описание<br />
Позволяет получить ip адрес, маску, шлюз по умолчанию (режим wifi клиента)

####Синтаксис<br />
`wifi.sta.getip()`

####Параметры<br />
- `nil`


####Возвращаемые значения<br />
ip адрес, маска, шлюз (строка, например:"192.168.0.111")<br />
nil если ip = "0.0.0.0".

####Пример

```
    -- print current ip, netmask, gateway
    print(wifi.sta.getip())
    -- 192.168.0.111  255.255.255.0  192.168.0.1
    ip = wifi.sta.getip()
    print(ip)
    -- 192.168.0.111
    ip, nm = wifi.sta.getip()
    print(nm)
    -- 255.255.255.0

```
####Смотрите также
**-**   [wifi.sta.getmac()](#wifi_sta_getmac)

**-** [Содержание](#index)

## wifi.sta.setip()
####Описание<br />
Задает статический ip адрес, маску и шлюз по умолчанию (режим wifi клиента)

####Синтаксис<br />
`wifi.sta.setip(cfg)`

####Параметры<br />
- cfg: таблица, содержащая ip, маску и шлюз<br />
```
{
  "ip":"192.168.0.111",
  "netmask":"255.255.255.0",
  "gateway":"192.168.0.1"
}
```

####Возвращаемые значения<br />
true если успешно<br />
false если ошибка

####Пример

```
  cfg =
  {
    "ip":"192.168.0.111",
    "netmask":"255.255.255.0",
    "gateway":"192.168.0.1"
  }
  wifi.sta.setip(cfg)

```

####Смотрите также
**-**   [wifi.sta.setmac()](#wifi_sta_setmac)

**-** [Содержание](#index)


## wifi.sta.getmac()
####Описание<br />
Позволяет получить MAC адрес (режим wifi клиента)

####Синтаксис<br />
`wifi.sta.getmac()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
mac адрес как строка, например:"18-33-44-FE-55-BB"

####Пример

```
    -- print current mac address
    print(wifi.sta.getmac())
```

####Смотрите также
**-**   [wifi.sta.getip()](#wifi_sta_getip)

**-** [Содержание](#index)


## wifi.sta.setmac()
####Описание<br />
Позволяет задать MAC адрес (режим wifi клиента)

####Синтаксис<br />
`wifi.sta.setmac(mac)`

####Параметры<br />
- mac адрес как строка байт, например:"\024\024\024\024\024\024"

####Возвращаемые значения<br />
true успех, false если ошибка

####Пример
```
    print(wifi.sta.setmac("\024\024\024\024\024\024"))
```

####Смотрите также
**-**   [wifi.sta.setip()](#wifi_sta_setip)

**-** [Содержание](#index)


## wifi.sta.getap()
####Описание<br />
Сканирует wifi сеть и передает список доступных точек доступа lua таблицей в функцию

####Синтаксис<br />
`wifi.sta.getap(function(table))`

####Параметры<br />
- function(table): функция, которая вызывается по окончании сканирования сети<br />
эта функция получает таблицу, с ключевым полем ssid, другие значения: authmode,rssi,bssid,channel


####Возвращаемые значения<br />
`nil`

####Пример

```
    -- print ap list
    function listap(t)
      for k,v in pairs(t) do
        print(k.." : "..v)
      end
    end
    wifi.sta.getap(listap)
```

####Смотрите также
**-**   [wifi.sta.getip()](#wifi_sta_getip)

**-** [Содержание](#index)


## wifi.sta.status()
####Описание<br />
Позволяет получить текущий статус

####Синтаксис<br />
`wifi.sta.status()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`
number： 0~5
0: STATION_IDLE,
1: STATION_CONNECTING,
2: STATION_WRONG_PASSWORD,
3: STATION_NO_AP_FOUND,
4: STATION_CONNECT_FAIL,
5: STATION_GOT_IP.`

####Смотрите также
**-**   []()

**-** [Содержание](#index)


## wifi.sta.getbroadcast()
####Описание<br />
Позволяет получить broadcast адрес подсети

####Синтаксис<br />
`wifi.sta.getbroadcast()`

####Параметры<br />
- `nil`


####Возвращаемые значения<br />
getbroadcast address строка, например:"192.168.0.255"<br />
возвращает nil если ip = "0.0.0.0".

####Пример

```
   `bc = wifi.sta.getbroadcast()
    print(bc)
    -- 192.168.0.255

```

####Смотрите также
**-**   [wifi.sta.getip()](#wifi_sta_getip)


**-** [Содержание](#index)


#wifi.ap


## wifi.ap.config()
####Описание<br />
Задает ssid и пароль сети в режиме точки доступа

####Синтаксис<br />
`wifi.ap.config(cfg)`

####Параметры<br />
- cfg: lua таблица параметров

####Пример:

```
     cfg={}
     cfg.ssid="myssid"
     cfg.pwd="mypwd"
     wifi.ap.config(cfg)
```

####Возвращаемые значения<br />
`nil`

####Смотрите также
**-**    []()

**-** [Содержание](#index)


## wifi.ap.getip()
####Описание<br />
Позволяет получить ip адрес, маску и шлюз по умолчанию в режиме точки доступа

####Синтаксис<br />
`wifi.ap.getip()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
ip, netmask, gateway address строка, например:"192.168.0.111"<br />
возвращает nil если ip = "0.0.0.0".

####Пример

```
    -- print current ip, netmask, gateway
    print(wifi.ap.getip())
    -- 192.168.4.1  255.255.255.0  192.168.4.1
    ip = wifi.ap.getip()
    print(ip)
    -- 192.168.4.1
    ip, nm = wifi.ap.getip()
    print(nm)
    -- 255.255.255.0
```

####Смотрите также
**-**   [wifi.ap.getmac()](#wifi_ap_getmac)


**-** [Содержание](#index)


## wifi.ap.setip()
####Описание<br />
Устанавливает ip адрес, маску, шлюз по умолчанию для точки доступа

####Синтаксис<br />
`wifi.ap.setip(cfg)`

####Параметры<br />
- cfg: lua таблица параметров<br />
```
{
  "ip":"192.168.1.1",
  "netmask":"255.255.255.0",
  "gateway":"192.168.1.1"
}
```

####Возвращаемые значения<br />
true успех, false если ошибка

####Пример

```
  cfg =
  {
    "ip":"192.168.1.1",
    "netmask":"255.255.255.0",
    "gateway":"192.168.1.1"
  }
 wifi.ap.setip(cfg)

```

####Смотрите также
**-**   [wifi.ap.setmac()](#wifi_ap_setmac)

**-** [Содержание](#index)


## wifi.ap.getmac()
####Описание<br />
Позволяет получить MAC адрес в режиме точки доступа

####Синтаксис<br />
`wifi.ap.getmac()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
mac адрес как строка, например:"1A-33-44-FE-55-BB"

####Пример
```    wifi.ap.getmac()
```

####Смотрите также
**-**   [wifi.ap.getip()](#wifi_ap_getip)

**-** [Содержание](#index)


## wifi.ap.setmac()
####Описание<br />
Позволяет задать MAC адрес в режиме точки доступа

####Синтаксис<br />
`wifi.ap.setmac(mac)`

####Параметры<br />
- mac адрес, строка байт, например:"\024\024\024\024\024\024"

####Возвращаемые значения<br />
true если успех, false если ошибка

####Пример
```lua
    print(wifi.ap.setmac("\024\024\024\024\024\024"))
```

####Смотрите также
**-**   [wifi.ap.setip()](#wifi_ap_setip)

**-** [Содержание](#index)


## wifi.ap.getbroadcast()
####Описание<br />
Позволяет получить broadcast адрес в режиме точки доступа

####Синтаксис<br />
`wifi.ap.getbroadcast()`

####Параметры<br />
- `nil`


####Возвращаемые значения<br />
broadcast адрес как строка, например:"192.168.0.255"<br />
возвращает nil если ip = "0.0.0.0".

####Пример

```lua
    bc = wifi.ap.getbroadcast()
    print(bc)
    -- 192.168.0.255

```

####Смотрите также
**-**   [wifi.ap.getip()](#wifi_ap_getip)


**-** [Содержание](#index)

#timer


## tmr.delay()
####Описание<br />
Задержка в микросекундах

####Синтаксис<br />
`tmr.delay(us)`

####Параметры<br />
- us: задержка в микросекундах

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- delay 100us
    tmr.delay(100)
```

####Смотрите также
**-**   [tmr.now()](#tmrnow)

**-** [Содержание](#index)

## tmr.now()
####Описание<br />
возвращает текущее значение счетчика времени: uint31, в микросекундах

####Синтаксис<br />
`tmr.now()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
uint31: значение в микросекундах

####Пример

```
    -- print current value of counter
    print(tmr.now())
```

####Смотрите также
**-**   [tmr.delay()](#tmrdelay)

**-** [Содержание](#index)


## tmr.alarm()
####Описание<br />
Задает выполнение функции по расписанию

####Синтаксис<br />
`tmr.alarm(id, interval, repeat, function do())`

####Параметры<br />
- id: 0~6, идентификатор события<br />
- Interval: время в микросекундах<br />
- repeat: 0 - однократное выполнение, 1 - многократное выполнение<br />
- function do(): выполняемая функция

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- print "hello world" every 1000ms
    tmr.alarm(0, 1000, 1, function() print("hello world") end )
```

####Смотрите также
**-**   [tmr.now()](#tmrnow)


**-** [Содержание](#index)


## tmr.stop()
####Описание<br />
Отмена выполнения функции по расписанию<br />

####Синтаксис<br />
`tmr.stop(id)`

####Параметры<br />
- id: 0~6, идентификатор события

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- print "hello world" every 1000ms
    tmr.alarm(1, 1000, 1, function() print("hello world") end )

    -- something else

    -- stop alarm
    tmr.stop(1)
```

####Смотрите также
**-**   [tmr.now()](#tmrnow)


**-** [Содержание](#index)

## tmr.wdclr()
####Описание<br />
Сброс системного сторожевого таймера<br />

####Синтаксис<br />
`tmr.wdclr()`

####Параметры<br />
- `nil.`

####Возвращаемые значения<br />
`nil`

####Пример
```
    for i=1,10000 do 
      print(i)
      tmr.wdclr()   -- should call tmr.wdclr() in a long loop to avoid hardware reset caused by watchdog.
    end 
```
####Смотрите также
**-**   [tmr.delay()](#tmrdelay)

**-** [Содержание](#index)

## tmr.time()
####Описание<br />
Возвращает значение часов реального времени с момента запуска чипа в секундах, uint31 <br />

####Синтаксис<br />
`tmr.time()`

####Параметры<br />
- `nil.`

####Возвращаемые значения<br />
number - значение в секундах

####Пример

####Смотрите также
**-**   [tmr.now()](#tmrnow)

**-** [Содержание](#index)


#GPIO module
##CONSTANT<br />
gpio.OUTPUT, gpio.INPUT, gpio.INT, gpio.HIGH, gpio.LOW


## gpio.mode()
####Описание<br />
Переключение GPIO на вход/выход, управление внутренним подтягивающим резистором

####Синтаксис<br />
`gpio.mode(pin, mode, pullup)`

####Параметры<br />
- pin: 0~12, IO индекс из таблицы в начале этого руководства<br />
- mode: gpio.OUTPUT или gpio.INPUT, или gpio.INT(interrupt mode)<br />
- pullup: gpio.PULLUP or gpio.FLOAT, default: gpio.FLOAT.

####Возвращаемые значения<br />
`nil`

####Пример

```
    -- set gpio 0 as output.
    gpio.mode(0, gpio.OUTPUT)

```

####Смотрите также
**-**   [gpio.read()](#gpioread)


**-** [Содержание](#index)


## gpio.read()
####Описание<br />
Чтение состояния GPIO

####Синтаксис<br />
`gpio.read(pin)`

####Параметры<br />
- pin: 0~12, IO индекс из таблицы в начале этого руководства

####Возвращаемые значения<br />
number:0 - низкий уровень, 1 - высокий

####Пример
```
    -- read value of gpio 0.
    gpio.read(0)
```

####Смотрите также
**-**   [gpio.mode()](#gpiomode)

**-** [Содержание](#index)


## gpio.write()
####Описание<br />
Установка состояния GPIO

####Синтаксис<br />
`gpio.write(pin)`

####Параметры<br />
- pin: 0~12, IO индекс из таблицы в начале этого руководства<br />
- level: gpio.HIGH or gpio.LOW

####Возвращаемые значения<br />
`nil`

####Пример
```
    -- set pin index 1 to GPIO mode, and set the pin to high.
    pin=1`
    gpio.mode(pin, gpio.OUTPUT)
    gpio.write(pin, gpio.HIGH)
```

####Смотрите также
**-**   [gpio.mode()](#gpiomode)<br />
**-**   [gpio.read()](#gpioread)


**-** [Содержание](#index)

## gpio.trig()
####Описание<br />
Назначение функции, выполняемой при изменении состояния GPIO

####Синтаксис<br />
`gpio.trig(pin, type, function(level))`

####Параметры<br />
- pin: **1~12**, IO индекс из таблицы в начале этого руководства, пин D0 не поддерживает прерывания<br />
- type: "up", "down", "both", "low", "high", соответственно передний фронт, задний фронт, оба, низкий уровень, высокий уровень<br />
- function(level): вызываемой функции передается состояние GPIO как параметр.

####Возвращаемые значения<br />
`nil`

####Пример
```
    -- use pin 0 as the input pulse width counter
    pulse1 = 0
    du = 0
    gpio.mode(1,gpio.INT)
    function pin1cb(level)
     du = tmr.now() – pulse1
     print(du)
     pulse1 = tmr.now()
     if level == 1 then gpio.trig(1, "down") else gpio.trig(1, "up") end
    end
    gpio.trig(1, "down",pin1cb)

```

####Смотрите также
**-**   [gpio.mode()](#gpiomode)<br />
**-**   [gpio.write()](#gpiowrite)

**-** [Содержание](#index)

**#DHT module**

Константы для различных функций.<br />
`dht.OK`, `dht.ERROR_CHECKSUM`, `dht.ERROR_TIMEOUT` представляют потенциальные значения для чтения статуса DHT 

**## dht.read()**<br />
**####Описание**<br />
Чтение всех видов датчиков DHT, включая комбинированные датчики температуры DHT11, 21, 22, 33, 44.

**####Синтаксис**<br />
`dht.read(pin)`

**####Параметры**<br />
- `pin` номер контакта датчика DHT (не может быть 0), введите число

**####Возвращаемые значения**<br />
`status` согласно определенным Константам<br />
`temp` температура(см. Примечание ниже)<br />
`humi` влажность(см. Примечание ниже)<br />
`temp_dec` десятичная часть температуры<br />
`humi_dec` десятичная часть влажности<br />

`**Внимание**` <br />
Если используется прошивка с плавающей запятой, то `temp` и `humi` являются числами с плавающей запятой. В целочисленной прошивке окончательные значения должны быть получены конкатенацией `temp` и `temp_dec` / `humi` и `hum_dec`.

**####Пример**
```
pin = 5
status, temp, humi, temp_dec, humi_dec = dht.read(pin)
if status == dht.OK then
    -- для целочисленной прошивки используйте этот пример
    print(string.format("DHT Temperature:%d.%03d;Humidity:%d.%03d\r\n",
          math.floor(temp),
          temp_dec,
          math.floor(humi),
          humi_dec
    ))
-----------------------------------------------------------------------
    -- для FLOAT прошивки. используйте этот пример
    print("DHT Temperature:"..temp..";".."Humidity:"..humi)

elseif status == dht.ERROR_CHECKSUM then
    print( "DHT Checksum error." )
elseif status == dht.ERROR_TIMEOUT then
    print( "DHT timed out." )
end
```

**## dht.read11()**<br />
**####Описание**<br />
Считывание с комбинированного датчика температуры/влажности DHT11

**####Синтаксис**<br />
`dht.read11(pin)`

**####Параметры**<br />
- `pin` номер контакта для сенсора DHT11(не может быть 0), введите номер

**####Возвращаемые значения**<br />
`status` согласно определенным Константам<br />
`temp` температура(см. Примечание ниже)<br />
`humi` влажность(см. Примечание ниже)<br />
`temp_dec` десятичная часть температуры<br />
`humi_dec` десятичная часть влажности<br />

`**Внимание**` <br />
Если используется прошивка с плавающей запятой, то `temp` и `humi` являются числами с плавающей запятой. В целочисленной прошивке окончательные значения должны быть получены конкатенацией `temp` и `temp_dec` / `humi` и `hum_dec`.

**####Смотрите также**
**-**   [dht.read()](#dhtread)

**## dht.readxx()**<br />
**####Описание**<br />
Чтение всех видов датчиков DHT

**####Синтаксис**<br />
`dht.readxx(pin)`

**####Параметры**<br />
- `pin` номер контакта для сенсора DHT11(не может быть 0), введите номер

**####Возвращаемые значения**<br />
`status` согласно определенным Константам<br />
`temp` температура(см. Примечание ниже)<br />
`humi` влажность(см. Примечание ниже)<br />
`temp_dec` десятичная часть температуры<br />
`humi_dec` десятичная часть влажности<br />

`**Внимание**` <br />
Если используется прошивка с плавающей запятой, то `temp` и `humi` являются числами с плавающей запятой. В целочисленной прошивке окончательные значения должны быть получены конкатенацией `temp` и `temp_dec` / `humi` и `hum_dec`.

**####Смотрите также**
**-**   [dht.read()](#dhtread)<br /><br />


#PWM module

## pwm.setup()
####Описание<br />
Задает ШИМ на GPIO. Только 3 пина могут находится в состоянии ШИМ`

####Синтаксис<br />
`pwm.setup(pin, clock, duty)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства<br />
- clock: 1~1000, частота ШИМ<br />
- duty: 0~1023, ШИМ коэффициент заполнения, максимально 1023(10бит)

####Возвращаемые значения<br />
`nil`

####Пример
```
    -- set pin index 1 as pwm output, frequency is 100Hz, duty cycle is half.
    pwm.setup(1, 100, 512)
```

####Смотрите также
**-**   [pwm.start()](#pwmstart)

**-** [Содержание](#index)

## pwm.close()
####Описание<br />
Отключение режима ШИМ для GPIO

####Синтаксис<br />
`pwm.close(pin)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства

####Возвращаемые значения
`nil`

####Пример
```
    pwm.close(1)
```

####Смотрите также
**-**   [pwm.start()](#pwmstart)

**-** [Содержание](#index)

## pwm.start()
####Описание<br />
Включение режима ШИМ для GPIO

####Синтаксис<br />
`pwm.start(pin)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства

####Возвращаемые значения<br />
`nil`

####Пример
```
    pwm.start(1)
```

####Смотрите также
**-**   [pwm.stop()](#pwmstop)

**-** [Содержание](#index)

## pwm.stop()
####Описание<br />
Приостановка ШИМ для GPIO

####Синтаксис<br />
`pwm.stop(pin)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства

####Возвращаемые значения<br />
`nil`

####Пример
```
    pwm.stop(1)
```

####Смотрите также
**-**   [pwm.start()](#pwmstart)

**-** [Содержание](#index)

## pwm.setclock()
####Описание<br />
Задание частоты ШИМ<br />
**-Примечание:** Доступна только одна частота для чипа, при изменении на одном из пинов происходит синхронное изменение и на остальных

####Синтаксис<br />
`pwm.setclock(pin, clock)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства<br />
- clock: 1~1000, частота ШИМ

####Возвращаемые значения<br />
`nil`

####Пример
```
    pwm.setclock(1, 100)
```

####Смотрите также
**-**   [pwm.getclock()](#pwmgetclock)


**-** [Содержание](#index)


## pwm.getclock()
####Описание<br />
Получение текущей частоты ШИМ

####Синтаксис<br />
`pwm.getclock(pin)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства`

####Возвращаемые значения<br />
number: частота ШИМ

####Пример
```    print(pwm.getclock(1))
```

####Смотрите также
**-**   [pwm.setclock()](#pwmsetclock)

**-** [Содержание](#index)

## pwm.setduty()
####Описание<br />
Установка ШИМ коэффициента заполнения (duty cycle) для GPIO

####Синтаксис<br />
`pwm.setduty(pin, duty)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства<br />
- duty: 0~1023, ШИМ коэффициента заполнения (duty cycle), максимально 1023(10bit).

####Возвращаемые значения<br />
`nil`

####Пример
```    pwm.setduty(1, 512)
```

####Смотрите также
**-**   [pwm.getduty()](#pwmgetduty)

**-** [Содержание](#index)

## pwm.getduty()
####Описание<br />
Получение ШИМ коэффициента заполнения (duty cycle) для GPIO

####Синтаксис<br />
`pwm.getduty(pin)`

####Параметры<br />
- pin: 1~12, IO индекс из таблицы в начале этого руководства

####Возвращаемые значения<br />
number: ШИМ коэффициента заполнения, максимально 1023.

####Пример
```
    -- D1 is connected to green led
    -- D2 is connected to blue led
    -- D3 is connected to red led
    pwm.setup(1,500,512)
    pwm.setup(2,500,512)
    pwm.setup(3,500,512)
    pwm.start(1)
    pwm.start(2)
    pwm.start(3)
    function led(r,g,b)
      pwm.setduty(1,g)
      pwm.setduty(2,b)
      pwm.setduty(3,r)
    end
    led(512,0,0) --  set led to red
    led(0,0,512) -- set led to blue.
```

####Смотрите также
**-**   [pwm.setduty()](#pwmsetduty)

**-** [Содержание](#index)

#net
##Константы
`net.TCP, net.UDP`


## net.createServer()
####Описание<br />
Запускает TCP сервер

####Синтаксис<br />
`net.createServer(type, timeout)`

####Параметры<br />
- type: net.TCP or net.UDP<br />
- timeout: для TCP сервера, таймаут 1~28800 сек для отключения неактивных клиентов

####Возвращаемые значения<br />
ссылка на net.server sub module

####Пример
```
    net.createServer(net.TCP, 30) -- 30s timeout
```

####Смотрите также
**-** [net.createConnection()](#netcreateconnection)

**-** [Содержание](#index)

## net.createConnection()
####Описание<br />
Запускает TCP клиент

####Синтаксис<br />
`net.createConnection(type, secure)`

####Параметры<br />
- type: net.TCP or net.UDP<br />
- secure: 1 or 0, 1 для ssl соединения, 0 для обычного

####Возвращаемые значения<br />
ссылка на net.socket sub module

####Пример
```
    net.createConnection(net.UDP, 0)
```

####Смотрите также
**-** [net.createServer()](#netcreateserver)

**-** [Содержание](#index)

#net.server module

## net.server:listen()
####Описание<br />
Задает порт и адрес для входящих подключений на TCP сервере

####Синтаксис<br />
`net.server.listen(port,[ip],function(net.socket))`

####Параметры<br />
= port: порт<br />
- ip:ip адрес, как строка (необязательный параметр)<br />
- function(net.socket): функция, получающая как параметр сокет при успешном соединении

####Возвращаемые значения<br />
`nil`

####Пример
```
    -- create a server
    sv=net.createServer(net.TCP, 30)    -- 30s time out for a inactive client
    -- server listen on 80, if data received, print data to console, and send "hello world" to remote.
    sv:listen(80,function(c)
      c:on("receive", function(c, pl) print(pl) end)
      c:send("hello world")
      end)
```

####Смотрите также
**-**   [net.createServer()](#netcreateserver)


**-** [Содержание](#index)


## net.server:close()
####Описание<br />
Остановка TCP сервера

####Синтаксис<br />
`net.server.close()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil`

####Пример
```
    -- create a server
    sv=net.createServer(net.TCP, 30)
    -- close server
    sv:close()
```

####Смотрите также
**-**   [net.createServer()](#netcreateserver)

**-** [Содержание](#index)


#net.socket module
## net.socket:connect()
####Описание<br />
Установка соединения с удаленным хостом

####Синтаксис<br />
`connect(port, ip/domain)`

####Параметры<br />
- port: номер порта<br />
- ip: ip адрес или доменное имя удаленного хоста

####Возвращаемые значения<br />
`nil`

####Смотрите также

**-** [net.socket:on()](#netsocketon)
**-** [Содержание](#index)

## net.socket:send()
####Описание<br />
Отправка данных в сокет удаленному хосту

####Синтаксис<br />
`send(string, function(sent))`

####Параметры<br />
- string: данные для отправки<br />
- function(sent): вызываемая функция 

####Возвращаемые значения<br />
`nil`

####Пример
```
   srv = net.createServer(net.TCP)

   function receiver(sck, data)
     local response = {}

     -- если вы отправляете HTML-код по HTTP, вам понадобится нечто подобное 
     -- local response = {"HTTP/1.0 200 OK\r\nServer: NodeMCU on ESP8266\r\nContent-Type: text/html\r\n\r\n"}

     response[#response + 1] = "lots of data"
     response[#response + 1] = "even more data"
     response[#response + 1] = "e.g. content read from a file"

     -- отправляет и удаляет первый элемент из таблицы ответов
     local function send(localSocket)
        if #response > 0 then
           localSocket:send(table.remove(response, 1))
        else
           localSocket:close()
           response = nil
        end
     end
     -- снова вызывает функцию send () после отправки первого фрагмента данных
     sck:on("sent", send)
     send(sck)
   end

   srv:listen(80, function(conn)
     conn:on("receive", receiver)
   end)
```

####Смотрите также
**-**   [net.socket:on()](#netsocketon)


**-** [Содержание](#index)


<a id="nk_on"></a>


## net.socket:on()
####Описание<br />
Назначение функции для выполнения по событию

####Синтаксис<br />
`on(event, function cb())`

####Параметры<br />
- `event`: событие, одно из: "connection", "reconnection", "disconnection", "receive", "sent"<br />
- function cb(net.socket, [string])`: функция, первый параметр - сокет<br />
Если событие "receive",  вторым параметром функция получает строку данных, полученных через сокет

####Возвращаемые значения<br />
`nil`

####Пример
```
    sk=net.createConnection(net.TCP, 0)
    sk:on("receive", function(sck, c) print(c) end )
    sk:connect(80,"192.168.0.66")
    sk:send("GET / HTTP/1.1\r\nHost: 192.168.0.66\r\nConnection: keep-alive\r\nAccept: */*\r\n\r\n")
```

####Смотрите также
**-**   [net.createServer()](#netcreateserver)

**-** [Содержание](#index)

<a id="nk_close"></a>


## net.socket:close()
####Описание<br />
Закрытие сокета

####Синтаксис<br />
`close()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil`

####Смотрите также
**-**   [net.createServer()](#netcreateserver)

**-** [Содержание](#index)

## net.socket:dns()
####Описание<br />
Получение IP адреса хоста по доменному имени

####Синтаксис<br />
`dns(domain, function(net.socket, ip))`

####Параметры<br />
- domain: доменное имя, например "www.esp8266.ru"<br />
- function (net.socket, ip): вызываемая функция. Первый параметр сокет, второй IP адрес, как строка

####Возвращаемые значения<br />
`nil`

####Пример
```
    sk=net.createConnection(net.TCP, 0)
    sk:dns("www.nodemcu.com",function(conn,ip) print(ip) end)
    sk = nil
```
####Смотрите также
**-**   [net.createServer()](#netcreateserver)

**-** [Содержание](#index)

#i2c module
##Константы<br />
i2c.SLOW,  i2c.TRANSMITTER, i2c. RECEIVER.  FAST（400k） в настоящее время не поддерживается


## i2c.setup()
####Описание<br />
Инициализация i2c.

####Синтаксис<br />
`i2c.setup(id, pinSDA, pinSCL, speed)`

####Параметры<br />
- id = 0<br />
- pinSDA: 1~12, IO index<br />
- pinSCL: 1~12, IO index<br />
- speed:  i2c.SLOW

####Возвращаемые значения<br />
speed: установленная скорость.

####Смотрите также
**-**   [i2c.read()](#i2cread)


**-** [Содержание](#index)


## i2c.start()
####Описание<br />
Старт i2c 

####Синтаксис<br />
`i2c.start(id)`

####Параметры<br />
- `id = 0`

####Возвращаемые значения<br />
`nil`

####Смотрите также
**-**   [i2c.read()](#i2cread)

**-** [Содержание](#index)

## i2c.stop()
####Описание<br />
Остановка i2c

####Синтаксис<br />
`i2c.stop(id)`

####Параметры<br />
- `id = 0`

####Возвращаемые значения
`nil`

####Смотрите также
**-**   [i2c.read()](#i2cread)

**-** [Содержание](#index)

## i2c.address()
####Описание<br />
Установка i2c адреса и направления

####Синтаксис<br />
`i2c.address(id, device_addr, direction)`

####Параметры<br />
- id=0<br />
- device_addr: адрес устройства<br />
- direction: i2c.TRANSMITTER для передачи , i2c.RECEIVER лоя приема

####Возвращаемые значения<br />
true: ответ получен<br />
false: ответ не получен

####Смотрите также
**-**   [i2c.read()](#i2cread)

**-** [Содержание](#index)

## i2c.write()
####Описание<br />
Передача данных по to i2c, данные могут состоять из нескольких чисел, строк или таблицы lua

####Синтаксис<br />
`i2c.write(id, data1, data2,...)`

####Параметры<br />
- id=0<br />
- data: данные могут состоять из нескольких чисел, строк или таблицы lua

####Возвращаемые значения<br />
number: количество переданных байт

####Пример
```    i2c.write(0, "hello", "world")
```

####Смотрите также
**-**   [i2c.read()](#i2cread)

**-** [Содержание](#index)

## i2c.read()
####Описание<br />
Чтение данных по i2c 

####Синтаксис<br />
`i2c.read(id, len)`

####Параметры<br />
- id=0<br />
- len: длинна данных

####Возвращаемые значения<br />
string:data received.

####Пример
```
    id=0
    sda=1
    scl=2

    -- initialize i2c, set pin1 as sda, set pin2 as scl
    i2c.setup(id,sda,scl,i2c.SLOW)

    -- user defined function: read from reg_addr content of dev_addr
    function read_reg(dev_addr, reg_addr)
      i2c.start(id)
      i2c.address(id, dev_addr ,i2c.TRANSMITTER)
      i2c.write(id,reg_addr)
      i2c.stop(id)
      i2c.start(id)
      i2c.address(id, dev_addr,i2c.RECEIVER)
      c=i2c.read(id,1)
      i2c.stop(id)
      return c
    end

    -- get content of register 0xAA of device 0x77
    reg = read_reg(0x77, 0xAA)
    print(string.byte(reg))

```

####Смотрите также
**-**   [i2c.write()](#i2cwrite)

**-** [Содержание](#index)

#adc АЦП
##Константы<br />
нет

## adc.read()
####Описание<br />
Чтение данных АЦП по id, esp8266 имеет только один АЦП 10bit adc, id=0, pin TOUT

####Синтаксис<br />
`adc.read(id)`

####Параметры<br />
- `id = 0`

####Возвращаемые значения<br />
значение АЦП

####Смотрите также
**-**   []()

**-** [Содержание](#index)

#uart

##Константы<br />
нет


## uart.setup()
####Описание<br />
Устанавливает параметры последовательного порта: скорость, биты данных, четности, стоп-бит и эхо.

####Синтаксис<br />
`uart.setup( id, baud, databits, parity, stopbits, echo )`

####Параметры<br />
- id = 0, поддерживается только один последжовательный порт.<br />
- baud = 300, 600, 1200, 2400, 4800, 9600, 19200, 38400, 57600, 74880, 115200, 230400, 256000, 260800, 921600, 1843200, 3686400 .<br />
- databits = 5, 6, 7, 8. <br />
- parity = 0(none).<br />
- stopbits = 1(1 stopbit), 2(2 stopbit).<br />
- echo = 0

####Возвращаемые значения<br />
`baud.`

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## uart.on()
####Описание<br />
Позволяет задать функцию, вызываемую по событиям последовательного порта

####Синтаксис<br />
`uart.on(method, [number/end_char], [function], [run_input])`

####Параметры<br />
- method = "data", событие: получение данных<br />
- number/end_char: размер буфера приема n<255, функция будет вызвана, когда будет получено n байт <br />
Если n=0, функция будет вызываться после получения каждого байта<br />`
Если задан не числовой параметр, а симовол  "c", функция будет вызвана, когда будет получен символ "c", или когда будет получено max n=255 байт<br />
- function: вызываемая функция, которой передаются принятые данные в качестве параметра, при получении данных (наступлении события "data"): function(data) end<br />
- run_input: 0 или 1, 0: данные не будут переданы lua интерпретатору, можно использовать для приема бинарных данных<br />
1: данные передаются на выполнение lua интерпретатору.

####Возвращаемые значения<br />
`nil`

####Пример
```
    -- when 4 chars is received.
    uart.on("data", 4, 
      function(data)
        print("receive from uart:", data)
        if data=="quit" then 
          uart.on("data") 
        end        
    end, 0)
    -- when '\r' is received.
    uart.on("data", "\r", 
      function(data)
        print("receive from uart:", data)
        if data=="quit\r" then 
          uart.on("data") 
        end        
    end, 0)
```

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## uart.write()
####Описание<br />
Передача строк(и) в последовательный порт

####Синтаксис<br />
`uart.write( id, string1, string2... )`

####Параметры<br />
- id = 0, поддерживается только один последовательный порт<br />
- string1..n: строка для передачи

####Возвращаемые значения<br />
`nil`

####Смотрите также
**-**   []()

**-** [Содержание](#index)

#onewire 

##Константы<br />
`none`

## ow.setup()
####Описание<br />
set a pin in onewire mode.<br />

####Синтаксис<br />
`ow.setup(pin)`

####Параметры<br />
- pin: 1~12, IO index<br />

####Возвращаемые значения<br />
`nil`

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.reset()
####Описание<br />
Perform a 1-Wire reset cycle. <br />

####Синтаксис<br />
`ow.reset(pin)`

####Параметры<br />
- pin: 1~12, IO index<br />

####Возвращаемые значения<br />
number: Returns 1 if a device responds with a presence pulse.  Returns 0 if there is no device or the bus is shorted or otherwise held low for more than 250uS

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.skip()
####Описание<br />
Issue a 1-Wire rom skip command, to address all on bus. <br />

####Синтаксис<br />
`ow.skip(pin)`

####Параметры<br />
- pin: 1~12, IO index<br />

####Возвращаемые значения<br />
`nil`

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.select()
####Описание<br />
Issue a 1-Wire rom select command, make sure you do the ow.reset(pin) first. <br />

####Синтаксис<br />
`ow.select(pin, rom)`

####Параметры<br />
- pin: 1~12, IO index<br />
- rom: string value, len 8, rom code of the salve device

####Возвращаемые значения<br />
`nil`

####Пример
```
-- 18b20 Example
pin = 9
ow.setup(pin)
count = 0
repeat
  count = count + 1
  addr = ow.reset_search(pin)
  addr = ow.search(pin)
  tmr.wdclr()
until((addr ~= nil) or (count > 100))
if (addr == nil) then
  print("No more addresses.")
else
  print(addr:byte(1,8))
  crc = ow.crc8(string.sub(addr,1,7))
  if (crc == addr:byte(8)) then
    if ((addr:byte(1) == 0x10) or (addr:byte(1) == 0x28)) then
      print("Device is a DS18S20 family device.")
        repeat
          ow.reset(pin)
          ow.select(pin, addr)
          ow.write(pin, 0x44, 1)
          tmr.delay(1000000)
          present = ow.reset(pin)
          ow.select(pin, addr)
          ow.write(pin,0xBE,1)
          print("P="..present)  
          data = nil
          data = string.char(ow.read(pin))
          for i = 1, 8 do
            data = data .. string.char(ow.read(pin))
          end
          print(data:byte(1,9))
          crc = ow.crc8(string.sub(data,1,8))
          print("CRC="..crc)
          if (crc == data:byte(9)) then
             t = (data:byte(1) + data:byte(2) * 256) * 625
             t1 = t / 10000
             t2 = t % 10000
             print("Temperature="..t1.."."..t2.."Centigrade")
          end                   `
          tmr.wdclr()
        until false
    else
      print("Device family is not recognized.")
    end
  else
    print("CRC is not valid!")
  end
end
```

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.write()
####Описание<br />
Write a byte. If 'power' is 1 then the wire is held high at the end for parasitically powered devices. You are responsible for eventually depowering it by calling depower() or doing another read or write. <br />

####Синтаксис<br />
`ow.write(pin, v, power)`

####Параметры<br />
- pin:  1~12, IO index <br />
- v:  byte to be written to salve device <br />
- power:  1 for wire being held high for parasitically powered devices.

####Возвращаемые значения<br />
`nil`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.write_bytes()
####Описание<br />
Write multi bytes. If 'power' is 1 then the wire is held high at the end for parasitically powered devices. You are responsible for eventually depowering it by calling depower() or doing another read or write. <br />

####Синтаксис<br />
`ow.write_bytes(pin, buf, power)`

####Параметры<br />
- pin:  1~12, IO index <br />
- buf:  string to be written to salve device <br />
- power:  1 for wire being held high for parasitically powered devices.

####Возвращаемые значения<br />
`nil`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.read()
####Описание<br />
read a byte. 

####Синтаксис<br />
`ow.read(pin)`

####Параметры<br />
- pin:  1~12, IO index <br />

####Возвращаемые значения<br />
byte read from slave device.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.read_bytes()
####Описание<br />
read multi bytes. 

####Синтаксис<br />
`ow.read_bytes(pin, size)`

####Параметры<br />
- pin:  1~12, IO index <br />
- size:  number of bytes to be read from slave device.<br />

####Возвращаемые значения<br />
string: bytes read from slave device.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.depower()
####Описание<br />
Stop forcing power onto the bus. You only need to do this if you used the 'power' flag to ow.write() or used a ow.write_bytes() and aren't about to do another read or write.<br />

####Синтаксис<br />
`ow.depower(pin)`

####Параметры<br />
- pin:  1~12, IO index <br />

####Пример

####Возвращаемые значения<br />
`nil`

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.reset_search()
####Описание<br />
Очистка состояния поиска.<br />

####Синтаксис<br />
`ow.reset_search(pin)`

####Параметры<br />
- pin:  1~12, IO index <br />

####Возвращаемые значения<br />
`nil`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.target_search()
####Описание<br />
Setup the search to find the device type 'family_code' on the next call to ow.search() if it is present.<br />

####Синтаксис<br />
`ow.target_search(pin, family_code)`

####Параметры<br />
- pin:  1~12, IO index <br />
- family_code:  byte for family code.

####Возвращаемые значения<br />
`nil`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.search()
####Описание<br />
Look for the next device. <br />

####Синтаксис<br />
`ow.search(pin)`

####Параметры<br />
- pin:  1~12, IO index <br />

####Возвращаемые значения<br />
if succeed return a string length of 8, which contain the rom code of slave device. <br />
if failed in searching next device return nil.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.crc8()
####Описание<br />
Compute a Dallas Semiconductor 8 bit CRC, these are used in the ROM and scratchpad registers. <br />

####Синтаксис<br />
`ow.crc8(buf)`

####Параметры<br />
- buf: string value, data to be calculated check sum in string. <br />

####Возвращаемые значения<br />
crc result in byte.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.check_crc16()
####Описание<br />
Compute the 1-Wire CRC16 and compare it against the received CRC. <br />

####Синтаксис<br />
`ow.check_crc16(buf, inverted_crc0, inverted_crc1, crc)`

####Параметры<br />
- buf: string value, data to be calculated check sum in string. <br />
- inverted_crc0:  LSB of received CRC. <br />
- inverted_crc1:  MSB of received CRC. <br />
- crc:  crc starting value (optional)

####Возвращаемые значения<br />
bool: true, if the CRC matches; false for dismatches.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## ow.crc16()
####Описание<br />
Compute a Dallas Semiconductor 16 bit CRC.  This is required to check the integrity of data received from many 1-Wire devices.  Note that the CRC computed here is **not** what you'll get from the 1-Wire network, for two reasons:<br />
    1) The CRC is transmitted bitwise inverted.<br />
    2) Depending on the endian-ness of your processor, the binary representation of the two-byte return value may have a different byte order than the two bytes you get from 1-Wire. <br />

####Синтаксис<br />
`ow.crc16(buf, crc)`

####Параметры<br />
- buf:  string value, data to be calculated check sum in string. <br />
- crc:  crc starting value (optional)

####Возвращаемые значения<br />
return The CRC16, as defined by Dallas Semiconductor.

####Пример
####Смотрите также
**-**   []()

**-** [Содержание](#index)

#bit module

##CONSTANT
`none`

## bit.bnot()
####Описание<br />
Bitwise negation, equivalent to ~value in C.<br />

####Синтаксис<br />
`bit.bnot(value)`

####Параметры<br />
- value: the number to negate.

####Возвращаемые значения<br />
number: the bitwise negated value of the number.

####Пример
####Смотрите также
**-**   []()
**-** [Содержание](#index)

## bit.band()
####Описание<br />
Bitwise AND, equivalent to val1 & val2 & ... & valn in C.<br />

####Синтаксис<br />
`bit.band(val1, val2, ... valn)`

####Параметры<br />
- val1: first AND argument.<br />
- val2: second AND argument.<br />
- valn: nth AND argument.

####Возвращаемые значения<br />
number: the bitwise AND of all the arguments.

####Пример
####Смотрите также
**-**   []()
**-** [Содержание](#index)

## bit.bor()
####Описание<br />
Bitwise OR, equivalent to val1 | val2 | ... | valn in C.<br />

####Синтаксис<br />
`bit.bor(val1, val2, ... valn)`

####Параметры<br />
- val1: first OR argument.<br />
- val2: second OR argument.<br />
- valn: nth OR argument.

####Возвращаемые значения<br />
number: the bitwise OR of all the arguments.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.bxor()
####Описание<br />
Bitwise XOR, equivalent to val1 ^ val2 ^ ... ^ valn in C.<br />

####Синтаксис<br />
`bit.bxor(val1, val2, ... valn)`

####Параметры<br />
- val1: first XOR argument.<br />
- val2: second XOR argument.<br />
- valn: nth XOR argument.

####Возвращаемые значения<br />
number: the bitwise XOR of all the arguments.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.lshift()
####Описание<br />
Сдвиг числа в лево, эквивалентно value << shift в C.<br />

####Синтаксис<br />
`bit.lshift(value, shift)`

####Параметры<br />
- value: значение для сдвига.<br />
- shift: позицыя для сдвига.

####Возвращаемые значения
number: число сдвинутое влево

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.rshift()
####Описание<br />
Logical right shift a number, equivalent to ( unsigned )value >> shift in C.<br />

####Синтаксис<br />
`bit.rshift(value, shift)`

####Параметры<br />
- value: the value to shift.<br />
- shift: positions to shift.

####Возвращаемые значения<br />
number: the number shifted right (logically).

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.arshift()
####Описание<br />
Arithmetic right shift a number equivalent to value >> shift in C.<br />

####Синтаксис<br />
`bit.arshift(value, shift)`

####Параметры<br />
- value: the value to shift.<br />
- shift: positions to shift.

####Возвращаемые значения<br />
number: the number shifted right (arithmetically).

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.bit()
####Описание<br />
Generate a number with a 1 bit (used for mask generation). Equivalent to 1 << position in C.<br />

####Синтаксис<br />
`bit.bit(position)`

####Параметры<br />
- position: position of the bit that will be set to 1.

####Возвращаемые значения<br />
number: a number with only one 1 bit at position (the rest are set to 0).

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.set()
####Описание<br />
Set bits in a number.<br />

####Синтаксис<br />
`bit.set(value, pos1, pos2, ..., posn)`

####Параметры<br />
- value: the base number.<br />
- pos1: position of the first bit to set.<br />
- pos2: position of the second bit to set.<br />
- posn: position of the nth bit to set.

####Возвращаемые значения<br />
number: the number with the bit(s) set in the given position(s).

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.clear()
####Описание<br />
Clear bits in a number.<br />

####Синтаксис<br />
`bit.clear(value, pos1, pos2, ..., posn)`

####Параметры<br />
- value: the base number.<br />
- pos1: position of the first bit to clear.<br />
- pos2: position of the second bit to clear.<br />
- posn: position of thet nth bit to clear.

####Возвращаемые значения<br />
number: the number with the bit(s) cleared in the given position(s).

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.isset()
####Описание<br />
Test if a given bit is set.<br />

####Синтаксис<br />
`bit.isset(value, position)`

####Параметры<br />
- value: the value to test.<br />
- position: bit position to test.

####Возвращаемые значения<br />
boolean: true if the bit at the given position is 1, false otherwise.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## bit.isclear()
####Описание<br />
Test if a given bit is cleared.<br />

####Синтаксис<br />
`bit.isclear(value, position)`

####Параметры<br />
- value: the value to test.<br />
- position: bit position to test.

####Возвращаемые значения<br />
boolean: true if the bit at the given position is 0, false othewise.

####Пример

####Смотрите также
**-**   []()
**-** [Содержание](#index)

#spi module
##CONSTANT<br />
`MASTER, SLAVE, CPHA_LOW, CPHA_HIGH, CPOL_LOW, CPOL_HIGH, DATABITS_8, DATABITS_16`

## spi.setup()
####Описание<br />
setup spi configuration.<br />

####Синтаксис<br />
`spi.setup( id, mode, cpol, cpha, databits, clock )`

####Параметры<br />
- id: spi id number.<br />
- mode: MASTER or SLAVE(not supported yet).<br />
- cpol: CPOL_LOW or CPOL_HIGH, clock polarity.<br />
- cpha: CPHA_HIGH or CPHA_LOW, clock phase.<br />
- databits: DATABITS_8 or DATABITS_16.<br />
- clock: spi clock (not supported yet).

####Возвращаемые значения<br />
`number: 1.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## spi.send()
####Описание<br />
send data to spi.<br />

####Синтаксис<br />
`wrote = spi.send( id, data1, [data2], ..., [datan] )`

####Параметры<br />
- id: spi id number.<br />
- data: data can be either a string, a table or an 8-bit number

####Возвращаемые значения<br />
number: bytes writen count.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## spi.recv()
####Описание<br />
Прием данных по spi.<br />

####Синтаксис<br />
`read = spi.recv( id, size )`

####Параметры<br />
- id: spi id number.<br />
- size: data size want to read.

####Возвращаемые значения<br />
string: string bytes read from spi.

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

#mqtt module
##CONSTANT

## mqtt.Client()
####Описание<br />
Create a MQTT client.
The client adheres to version 3.1.1 of the MQTT protocol, make sure that your broker supports and is correctly configured for version 3.1.1 of the MQTT protocol. The client is incompatible with brokers running version 3.1 of the MQTT protocol.

####Синтаксис<br />
`mqtt.Client(clientid, keepalive, user, pass)`

####Параметры<br />
- clientid: the client id.<br />
- keepalive: keepalive second, a number.<br />
- user: user name, a string.<br />
- pass: user password, a string.

####Возвращаемые значения<br />
mqtt client.

####Пример

```
-- init mqtt client with keepalive timer 120sec
m = mqtt.Client("clientid", 120, "user", "password")

-- setup Last Will and Testament (optional)
-- Broker will publish a message with qos = 0, retain = 0, data = "offline" 
-- to topic "/lwt" if client don't send keepalive packet
m:lwt("/lwt", "offline", 0, 0)

m:on("connect", function(con) print ("connected") end)
m:on("offline", function(con) print ("offline") end)

-- on publish message receive event
m:on("message", function(conn, topic, data) 
  print(topic .. ":" ) 
  if data ~= nil then
    print(data)
  end
end)

-- for secure: m:connect("192.168.11.118", 1880, 1)
m:connect("192.168.11.118", 1880, 0, function(conn) print("connected") end)

-- subscribe topic with qos = 0
m:subscribe("/topic",0, function(conn) print("subscribe success") end)

-- publish a message with data = hello, QoS = 0, retain = 0
m:publish("/topic","hello",0,0, function(conn) print("sent") end)

m:close();
-- you can call m:connect again
```

####Смотрите также
**-**   []()

**-** [Содержание](#index)

#mqtt client module

## mqtt.client:lwt()
####Описание<br />
setup Last Will and Testament (optional)<br />
Broker will publish a message with qos = 0, retain = 0, data = "offline" <br />
to topic "/lwt" if client don't send keepalive packet.`

####Синтаксис<br />
`mqtt:lwt(topic, message, qos, retain)`

####Параметры<br />
- topic: the topic to publish to, String.<br />
- message: the message to publish, Buffer or String.<br />
- qos: qos level, default 0.<br />
- retain: retain flag, default 0.

####Возвращаемые значения<br />
`nil.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## mqtt.client:connect()
####Описание<br />
Connects to the broker specified by the given host, port, and secure options

####Синтаксис<br />
`mqtt:connect( host, port, secure, function(client) )`

####Параметры<br />
- host: host domain or ip, string.<br />
- port: number, broker port.<br />
- secure: 0 or 1, default 0.<br />
- function(client): when connected, call this function.

####Возвращаемые значения<br />
`nil.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## mqtt.client:close()
####Описание<br />
close connection to the broker.

####Синтаксис<br />
`mqtt:close()`

####Параметры<br />
- `nil`

####Возвращаемые значения<br />
`nil.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## mqtt.client:publish()
####Описание<br />
Publish a message

####Синтаксис<br />
`mqtt:publish( topic, payload, qos, retain, function(client) )`

####Параметры<br />
- topic: the topic to publish to, string<br />
- message: the message to publish, string<br />
- qos: qos level, default 0<br />
- retain: retain flag, default 0<br />
- function(client): callback fired when PUBACK received.<br />

####Возвращаемые значения<br />
`nil.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)


## mqtt.client:subscribe()
####Описание<br />
Subscribe to a topic or topics

####Синтаксис<br />
`mqtt:subscribe(topic, qos, function(client, topic, message))`

####Параметры<br />
- topic: a string topic to subscribe to<br />
- qos: qos subscription level, default 0<br />
- function(client, topic, message): callback fired when message received.<br />

####Возвращаемые значения<br />
`nil.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)

## mqtt.client:on()
####Описание<br />
register callback function to event.

####Синтаксис<br />
`mqtt:on(event, function(client, [topic], [message]))`

####Параметры<br />
- event: string, which can be: "connect", "message", "offline"<br />
- function cb(client, [topic], [message]): callback function. The first param is the client.<br />
  If event is "message",  the 2nd and 3rd param are received topic and message in string.

####Возвращаемые значения<br />
`nil.`

####Пример

####Смотрите также
**-**   []()

**-** [Содержание](#index)