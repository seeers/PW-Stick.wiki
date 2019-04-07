# Desktop version
## Electronic part list
* [Arduino Leonardo](https://www.aliexpress.com/item/New-Pro-Micro-for-arduino-ATmega32U4-5V-16MHz-Module-with-2-row-pin-header-For-Leonardo/32880882596.html?spm=a2g0s.9042311.0.0.27424c4dXND98S)
* [WS2812 Led strip](https://www.aliexpress.com/item/DC5V-WS2812B-30-60-144-leds-m-Smartled-pixel-RGB-individually-addressable-led-strip-light-Black/32849686500.html?spm=2114.search0104.3.8.6b502d97iDTUiP&ws_ab_test=searchweb0_0,searchweb201602_10_10065_10068_319_10892_317_10696_10084_453_454_10083_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_54,ppcSwitch_0&algo_expid=69e5fe0e-6a43-4353-aa22-e3a14a89b3a9-1&algo_pvid=69e5fe0e-6a43-4353-aa22-e3a14a89b3a9) *(I'm using 30 Leds / m)*
* [MPR121 Capacitive keypad](https://www.aliexpress.com/item/MPR121-Capacitive-Touch-Keypad-Shield-module-sensitive-key-keyboard-3-3V-Logic-For-arduno/32950081581.html?spm=a2g0s.9042311.0.0.27424c4dZykAWp)
* [Piezo buzzer](https://www.aliexpress.com/item/10-Pcs-Piezoelectric-Piezo-Ceramic-Wafer-Plate-Dia-15mm-For-Buzzer-Loudspeaker/32873079977.html?spm=2114.search0104.3.8.70c66501opCzcR&ws_ab_test=searchweb0_0,searchweb201602_10_10065_10068_319_10892_317_10696_10084_453_454_10083_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_54,ppcSwitch_0&algo_expid=dd66110f-0c97-41c7-b6dc-5998ee3c6682-1&algo_pvid=dd66110f-0c97-41c7-b6dc-5998ee3c6682)

Total cost with shipping is less than 10€.

## 3D printed case
You'll find all STL file in the ``Desktop_version/3D_model`` folder in the repo.

# Assembly
### Wiring keypad
|MPR121|Arduino|
|:------:|:-------:|
|5V|VCC|
|GND|GND|
|SDA|2|
|SCL|3|
|IRQ|Not connected|

### Wiring LED
|LED strip|Arduino|
|:------:|:-------:|
|5V|VCC|
|GND|GND|
|DIN *(marked with >)*|5|

### Piezo buzzer
Just wire it on Aruino pins 9 & 10.

# Flash code
I've made a [dedicated page](flash_desktop) for this step.

# Pictures
![Inside 1](Desktop_version/Pictures/pw-desktop-inside-1.JPG)
![Inside 1](Desktop_version/Pictures/pw-desktop-inside-2.JPG)

*Note: LEDs are fixed with hot glue*