# Install
## OS Install
### Create OS Image SD Card
1. Prepare SD Card 
(https://www.raspberrypi.org/downloads/)
 * 8GB -> Do officail site way (Install from NOOBS)
 * 4GB -> Download [RASPBIAN STRETCH LITE] (=2GB)
   1. SD Format by some kind of formatter
   2. Burn Downloaded .img file by some tool (like balenaEtcher)

* anyway, empty [ssh] file in SDCard boot drive  needed to use ssh

### Initial Setting
```
pi@raspberrypi:~ $ sudo raspi-config
```

configure Setting like ...
* wi-fi (wi-fi adaptor needed & be aware of supportted bandwidth 2.4G/5G)
* Keyboad Layout
(ex. Generic　105-key(Intl) PC -> Other -> Japanese -> Japanese - Japanese(OADG 109A) -> The default for the keyboard layout -> No compose key)

* static IP
Edit [/etc/dhcpcd.conf] file to connecting network.
add bottom of file.

```
interface wlan0
static ip_address=192.168.0.51/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```



# GPIO
## Layout
|    |PIN No.  | |PIN No.|    |
|----|----     |-|----   |----|
|3.3V|1 (*1)   | |2      |5V|
|GPIO 2 (*2)|3 | |4      |5V|
|GPIO 3 (*2)|5 | |6      |GND|
|GPIO 4 |7     | |8      |GPIO 14|
|GND    |9     | |10     |GPIO 15|
|GPIO 17|11    | |12     |GPIO 18|
|GPIO 27|13    | |14     |GND|
|GPIO 22|15    | |16     |GPIO 23|
|3.3V   |17    | |18     |GPIO 24|
|GPIO 10|19    | |20     |GND|
|GPIO 9 |21    | |22     |GPIO 25|
|GPIO 11|23    | |24     |GPIO 8|
|GND    |25    | |26     |GPIO 7|
|ID_SD(*3)|27  | |28     |ID_SC|
|GPIO 5 |29    | |30     |GND|
|GPIO 6 |31    | |32     |GPIO 12|
|GPIO 13|33    | |34     |GND|
|GPIO 19|35    | |36     |GPIO 16|
|GPIO 26|37    | |38     |GPIO 20|
|GND    |39    | |40     |GPIO 21|

* *1 Solder (reverse side) is square
* *2 GPIO with Resist
* *3 I2C EEPROM

### Output Limit
* Max 16mA per GPIO 1pin
* Amount 50mA on All out GPIO pins

### Input Limit
* range 0V - 3.3V
  * 0V - 0.8V -> read 0V
  * 0.8V - 1.3V -> unknown
  * 1.3V - 3.3V -> read 3.3V
