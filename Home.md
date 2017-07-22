Xiaomi Mi Smart Home
====================

Xiaomi Mi Smart Home ~= Aqara ~= Lumi (Lumi appears to be a hub/gateway codename, Aqara appears to be a marketing name for some "embedded" devices like light switches).

For almost any tool below, Hub/Gateway should be of version 2 (with Internet radio support).

"Multiple gateways are not supported, however the Smart Socket/Plug acts as a wireless repeater so you can use these to extend network range." (According to Domoticz wiki below.)

Code
----

* [Python bindings for the Xiaomi Mi Home zigbee hub and associated devices](https://github.com/jon1012/mihome)
* [PowerShell module to interact with developer-unlocked Xiaomi Mi Smart Home devices](https://github.com/TDabasinskas/Xiaomi)
* [HomeBridge plugin for Aqara gateway and devices](https://github.com/snOOrz/homebridge-aqara)

* [Homey (https://www.athom.com/) app for Xiaomi Mi Robot Vacuum Cleaner](https://github.com/jghaanstra/com.robot.xiaomi-mi)
* [Python library & console tool for controlling Xiaomi Vacuum cleaner robot](https://github.com/rytilahti/python-mirobo) - Also seems to know about other Mi devices: https://github.com/rytilahti/python-mirobo/blob/master/mirobo/protocol.py#L18 
* [ioBroker plugin for Xiaomi vacuum cleaner](https://github.com/ioBroker/ioBroker.mihome-vacuum)
* [Samsung SmartThings plugin for Xiaomi Mi Home devices](https://github.com/a4refillpad/Xiaomi)

* [Node package for Xiaomi Mi Flora Plant Sensor](https://github.com/demirhanaydin/node-mi-flora)

Docs/Blogs/Forums
----------

* [Xiaomi Smart-Home Hub protocol and interface (to MQTT)](https://notes.jmsinfor.com/blog/post/admin/Xiaomi-Hub)
* [Lumi Gateway Local API](https://github.com/louisZL/lumi-gateway-local-api) - Chinese, rendered on https://louiszl.gitbooks.io/lumi-gateway-local-api/content/ , [google translate](https://translate.google.com/translate?sl=zh-CN&tl=en&js=y&prev=_t&ie=UTF-8&u=https%3A%2F%2Flouiszl.gitbooks.io%2Flumi-gateway-local-api%2Fcontent%2Fdevice_read_write.html&edit-text=)
* http://drops.xmd5.com/static/drops/tips-10450.html - "Protocol description ?"
* https://github.com/DameMirai/DameStudy/wiki/Xiaomi-socket-protocol-finding-%5Bfailed-now...%5D
* https://community.smartthings.com/t/release-xiaomi-sensors-and-button-beta/77576?source_topic_id=31948 - Using with Samsung SmartThings
* http://802154.blogspot.com.tr/ - Teardowns and Zigbee-level hacking
* https://www.youtube.com/watch?v=nTo3qi_hsuw - Hub teardown video

* [Domoticz - Xiaomi Gateway (Aqara)](https://www.domoticz.com/wiki/Xiaomi_Gateway_(Aqara))

* [Zigbee-level Hacking](http://faire-ca-soi-meme.fr) (in Frech)
  * [Zigbee master key guessing](http://faire-ca-soi-meme.fr/hack/2017/04/24/hack-xiaomi-mi-smarthome-decouverte-de-clef/)
  * [Zigbee battery voltage encoding](http://faire-ca-soi-meme.fr/hack/2017/06/30/xiaomi-mi-gestion-tensions-de-piles/)
  * See also Teardowns section below

Teardowns
---------

* https://www.youtube.com/watch?v=n-oDjSixRN4 - Gateway teardown, connecting UART for log (in Russian). So, gateway is not Linux based, but MCU-based system built on FreeRTOS.
* [Temperature/humidity sensor teardown, connecting UART and reprogramming](http://faire-ca-soi-meme.fr/domotique/2017/02/27/hack-xiaomi-mi-smart-temperature-and-humidity-sensor/)
* [PIR sensor teardown, reprogramming into sniffer](http://faire-ca-soi-meme.fr/domotique/2017/03/13/hack-xiaomi-mi-smarthome-zigbee-sniffer/)

Hardware
--------

Zigbee: All devices appear to use Jennic (now part of NXP) JN5169. Architecture: Beyondsemi-hacked OpenRISC, 512KB flash, 32KB RAM. Unlike classical Jennic chips like JN5139, JN5148 which used external serial flash for bootloading into large (96-128KB) RAM, new JN5169 has on-chip XIP flash and smaller RAM. http://www.nxp.com/documents/data_sheet/JN5169.pdf

Programming pads/UART are known (see Teardowns section).

Sniffing 802.15.4/ZigBee traffic
--------------------------------

CC2531 USB Sniffer. Either TI proprietary GUI sniffer (Windows), or https://github.com/mitshell/CC2531 kinda works (to work more reliably, should listen one/few channels instead of all). More in Github search: https://github.com/search?utf8=%E2%9C%93&q=cc2531&type=
