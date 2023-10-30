Revamped list of accessories that work with the Jetson Nano and/or OrangePi 5+ boards, mainly for use with the Belabox system at [https://belabox.net/](https://belabox.net/). This page is a revamped and more concise version of [this](https://github.com/BELABOX/tutorial/wiki/Peripherals%2C-accessories-and-power-banks).

**Make sure you hyperlink ANY accessories that you add.**

**Don't add any devices which are not plug-and-play.**

Boards
-----------

| Board | Notes | Extra Notes |
|------------|-------|-----------|
| [Jetson Nano 2GB](https://www.amazon.com/Developer-Without-Learning-Development-Platform/dp/B0BYJMHMRB) (preferred over the 4GB board) | Tried and true. Where it all began. | Recommend buying a UPS [here](https://geekworm.com/products/t201), [this](https://www.imrbatteries.com/imren-18650-3500mah-battery/) battery, and [this](https://www.amazon.com/gp/product/B003MQO96U) cable to power the UPS, to prevent any possible voltage issues. |
| [Jetson Nano 4GB](https://www.amazon.com/Jetson-Development-Official-Robotics-Yahboom/dp/B0BNQDV3FR) | Tried and true. Where it all began. | Recommend buying a UPS [here](https://geekworm.com/products/t201), [this](https://www.imrbatteries.com/imren-18650-3500mah-battery/) battery, and [this](https://www.amazon.com/gp/product/B003MQO96U) cable to power the UPS, to prevent any possible voltage issues. |
| [Orange Pi 5 Plus](https://www.amazon.com/gp/product/B0C9LHGCLZ) | A new, tested board. | Starting to be used by many. Rockchip RK3588 chipset. |

Power banks
-----------

| Power bank | Notes | Tested by |
|------------|-------|-----------|
| [Anker Portable Charger 26800mAh](https://www.amazon.com/Anker-PowerCore-Portable-Double-Speed-Recharging/dp/B01JIWQPMW) | Note by BVK2 7/13/22: Both ports charge at 5V/3A. 3 USB-A output ports. | ANHstradamus & BVK2 |
| [Anker PowerCore+ 26800 PD 45W](https://www.amazon.com/Anker-PowerCore-Portable-Capacity-PowerPort/dp/B01K6TA748) | Max output 2.4A per USB-A port, max total output 3A | Marlow & BVK2 |
| [Krisdonia NJF-5X 50000mAh Laptop Power Bank](https://www.amazon.com/dp/B074N1B15F) | 5/9/12/16/19/20V. Max output 5V/3A per port, all ports can be used. Outputs: USB-C, 2x USB-A, DC-out - Input: DC-in. | BVK2 / The Crane Couple |


Power Cables
--------------------------------

| Power cable | Connector types | Notes | Tested by |
|-------------|-----------------|-------|-----------|
| [Anker USB C Cable, PowerLine+ USB-C to USB 3.0 cable 3FT](https://www.amazon.com/gp/product/B01GN0M6NE) | USB-A to USB-C  | Nano 2GB / OP5+. | BVK2 |
| [iSOUL USB C Cable [15cm]](https://www.amazon.co.uk/gp/product/B083TYKKFN/) | USB-A to USB-C | About 0.1V less voltage drop compared to the GoPro cable under heavier load | rationalirl |
| GoPro Genuine cable | USB-A to USB-C | About 55 cm long. Ships with GoPro cameras and battery chargers, but it doesn't seem to be sold officially on its own. Solid choice for powering a 2GB Jetson Nano from an USB-A port. Update: newer GoPro products may be shipping with different, thinner gauge cables which are unsuitable for powering a Jetson Nano. The good model has a blue plastic insert in the connector, the bad one has a white one. | rationalirl |

Capture Card
-------------

| Capture card | Notes | Tested by |
|--------------|-------|-----------|
| [CamLink 4K](https://www.amazon.com/Elgato-Cam-Link-Broadcast-Camcorder/dp/B07K3FN5MR) (not needed for OP5+ board) | **Currently the only officially supported capture card.** Uncompressed video up to 1080p60 or 4k30 | rationalirl, monkeybananas, BVK2, and mostly everyone else |

Modems
------

| Modems | Notes | Tested by |
|--------|-------|-----------|
| [Inseego 8800L](https://www.amazon.com/Verizon-Wireless-Jetpack-Advanced-Included/dp/B07QQZSGMZ) | If using USB, go to Preferences (via web UI) and set "USB mode when connected to a computer" to "Internet access via USB and Wi-Fi" and uncheck "Prompt on USB connection" otherwise it will ask every time you boot. | Replaisment |
| [Inseego M2100](https://www.amazon.com/Inseego-Verizon-Wideband-Network-Connects/dp/B096L6P74R) | If using USB, go to Preferences (via web UI) and set "USB mode when connected to a computer" to "Internet access via USB and Wi-Fi" and uncheck "Prompt on USB connection" otherwise it will ask every time you boot. | Replaisment |
| [Netgear AC797](https://www.amazon.com/NETGEAR-AC797-100NAS-Download-Anywhere-Unlocked/dp/B0866TKPMS) | Used over USB | special programs |
| [Orbic Myra 5G Phone](https://www.visible.com/shop/smartphones/orbic-myra-5g-uw) | Tested in the U.S. on Visible. Tethered via USB. WiFi and Ethernet work fine. Does get pretty hot, though. | BVK2 |
| [Google Pixel 3a/3a XL/4a/4a 5G](https://store.google.com/category/phones) (USB tethering) | Tested in the US on AT&T Prepaid, Visible. Tethered via USB. WiFi and Ethernet probably work fine. Software modifications of varying complexity might be required depending on the cell carrier and plan. Possible overheating. | monkeybananas |
| [iPhone](https://www.apple.com/iphone/) (USB tethering - iOS 13.3 & iOS 14.3, iOS 16+) | Note by BVK2 1/25/23: As of iOS 16+, tethering is fine again. | specialprograms |
| [TP-Link M7350](https://www.amazon.com/TP-LINK-M7350-Hotspot-m%C3%B3vel-802-11n/dp/B01EK8CVHW) | USB tethering works fine. Battery must be left in. It does detect heat but doesn't usually give me issues. / KK - Use 2 connected with USB in UK and work well, agree with heat but I took the back panels off and it helps disperse heat. Can also connect to other devices over wifi at same time, like phones. | spiderfaced & KeiraKATANA |
| [Huawei E5573C](https://www.amazon.com/Huawei-E5573Cs-509-Unlocked-Globally-Including/dp/B078WDD36Y) | MiFi - Micro-USB - works well on both Wifi and USB | TicanUK |
| [Huawei E5785-320](https://www.amazon.com/E5785-320-DIGITEL-Venezuela-Globally-Original/dp/B094NHZ83W) | Works well over USB. DJI Osmo 3 also works well over 5GHz Wi-Fi. | Murrito |


Routers 
------
| Device | Notes | Tested by |
|--------|-------|-----------|
| [GL.iNet Puli (GL-XE300)](https://www.amazon.com/GL-XE300-Industrial-T-Mobile-Supported-EC25-AFFA/dp/B08PYQL3V2) | Up to 4G LTE, works well with RJ45 connection. Also supports Wi-Fi, but Wi-Fi issue with the GL-MT300N-V2 not tested (My nano has no Wi-Fi module). Wi-Fi seems stable on mobile phone. Has built-in 5,000 mAH battery and charges by USB-C. Take note of radio module when purchasing! | TANKER_06 |

Wi-Fi Adapters & USB Dongles
-------
| Device | Notes | Platform | Tested by |
|--------|-------|----------|-----------|
| [LINCUKOO mini 802.11AC](http://en.techinfodepot.shoutwiki.com/wiki/Haoliyuan_LINCUKOO) | Included with one variant of the NVIDIA Jetson 2GB kit. I've used it extensively in client mode with good reliability. Supports AP mode, but I haven't tested it much. Note that there seems to be a driver bug preventing more than one of this model to be used at the same time, if multiple dongles are plugged in, usually only one of them will actually be able to transfer data. | Nano, OP5+ | rationalirl, BVK2, Marlow |
| [EDIMax 7811Un v1](https://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/in/wireless_adapters_n150/ew-7811un/) | Works out of the box, can be configured in AP mode if needed | Nano, OP5+ | baldpope |
| [EDIMax 7811Un v**2**](https://www.amazon.com/dp/B08F2ZNC6J) | Works out-of-the-box. Using 2GB Nano. NOTE 3/8/23: After a week of using this, for some reason, when connected to my phone hotspot, it randomly goes out a lot more than I would like and will be extremely low bitrate, so you have to disconnect the WiFi by going to the WiFi section in BelaUI and tapping on the yellow icon, then re-connect to it. | Jetson Nano | BVK2 |
| [EDIMax 7811UAC AC600](https://www.amazon.de/gp/product/B00JML3S66/ref=ppx_yo_dt_b_asin_title_o04_s05?ie=UTF8&th=1) | Works out of the box, can be configured in AP mode if needed. Comes with high-gain antenna and extra cable to mount it further away from electronics | Jetson Nano | sir-electric |
| [Comfast MT7612U 1200M](https://www.aliexpress.com/item/1005003478339597.html) | MT7612U chipset, USB 3.0, Works out of the box. Comes with built in high-gain antenna | RK3588 | TobbyTravel |
| [Orange Pi 5 Plus Wi-Fi6 + BT5.2 Module](https://www.aliexpress.com/item/1005005721340841.html) | RTL8852BE chipset. Works out of the box, but shows up as two interfaces. Comes with external high-gain antennas. | RK3588 | TobbyTravel |


Powered USB Hubs
------
| Device | Notes | Tested by |
|--------|-------|-----------|
| [iDsonix USB 3.0 Hub, 4-Port 5V / 2A Powered](https://www.amazon.com/gp/product/B08JGPZZJ3/) | 4 connections, works well using the RTMP pipeline, and 500mW modems. Note by MeatSnack, "Will not power Elgato 4k camlink." | Jaystreazy, MeatSnack, Marlow, monkeybananas, BVK2 |
| [iDsonix USB 3.0 Hub, 7-Port 5V / 3A Powered](https://www.amazon.com/iDsonix-Powered-HighSpeed-Transmission-Splitter/dp/B08HSY4FDG) | Tested with Jetson Nano 2gb and 4gb with 4 modems and 2 wifi dongles. | TicanUK |
| [UGREEN USB HUB 3.0 Hub, 4-port 5v Powered](https://www.aliexpress.com/item/1005001643154381.html) | Tested with OP5+ running 2x phones. 25cm cable.   USB-C power input| TobbyTravel |

USB Ethernet Dongles
------
| Device | Notes | Tested by |
|--------|-------|-----------|
| [Anker PowerExpand USB 3.0](https://www.amazon.com/gp/product/B08CB1QNLT) | These exist with 2 different chipsets. Both variations tested and working | Marlow |
| [uni USB to Ethernet Adapter with 3-port USB 3.0 hub](https://www.amazon.com/gp/product/B0871ZHCKK) | Tested with Jetson Nano 2GB and 4GB with and without a WiFi dongle in it. | Marlow |

HDMI/Camera Power Cables
------
| Cable | Notes | Camera | Tested by |
|-------|-------|--------|-----------|
| [JSAUX Micro USB Cable Android Charger, (2-Pack 6.6FT)](https://www.amazon.com/gp/product/B07H91JTCD) | 1/25/23: Been using for a good 7 months now and things have been fine. | Sony HDR-AS300 | BVK2 |
| [JSAUX 4K Micro HDMI to HDMI Cable 6.6 FT, Micro HDMI to Standard HDMI](https://www.amazon.com/gp/product/B08F4WCHJZ) | 1/25/23: Been using for a good 6 months now and things have been fine. | Sony HDR-AS300 | BVK2 |
| [Delock High Speed HDMI Cable - HDMI Micro D Male 3D 4 K 2 m Slim Premium](https://www.amazon.com/-/en/gp/product/B01D63L4UC/ref=ox_sc_saved_title_1?smid=A719XTCRRGM00&psc=1) | Works like a charm, lightweight. | Sony HDR-AS300 | FakeStreamer_ |