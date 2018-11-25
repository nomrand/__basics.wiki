# Install
## OS Install
### Create OS Image SD Card
1. Prepare SD Card 
(https://www.raspberrypi.org/downloads/)
 * 8GB=>Go officail site Way(Install from NOOBS)
 * 4GB=>Download [RASPBIAN STRETCH LITE] (=2GB)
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



# Limits
## GPIO
### Output
* Max 16mA per GPIO 1pin
* Amount 50mA on All out GPIO pins

### Input
* range 0V - 3.3V
  * 0V - 0.8V -> read 0V
  * 0.8V - 1.3V -> unknown
  * 1.3V - 3.3V -> read 3.3V
