## ThinkPad-Classic-Keyboard-USB-Adapter ##

The new iteration of keyboard adapter.

This one are compatible with the x6x x20x xx10 xx20 xx30 series keyboards. Maybe it compatible with the X40 T60 and other series, it depends on the Power and GND pins. You can use the xx10/20/30 keyboard LEDs. And it have a large number of additional GPIO PINS, what you can use them for whatever you want.


- [Link to schematics;](https://github.com/bulat-chu/ThinkPad-Classic-Keyboard-USB-Adapter/blob/main/Schematics-And-PCB/Schematics.pdf)
- [Link to the ZMK-firmware files;](https://github.com/bulat-chu/zmk-thinkpad-keyboard-rp2350b)
- [Link to PCB files;](https://github.com/bulat-chu/ThinkPad-Classic-Keyboard-USB-Adapter/blob/main/Schematics-And-PCB/Gerber_files.zip)
- [Link to the 3D model](https://github.com/bulat-chu/ThinkPad-Classic-Keyboard-USB-Adapter).

### **GPIO pin mapping**

| GPIO      | Signal / Function | Notes                               |
| --------- | ----------------- | ----------------------------------- |
| GPIO0     | TP4-DATA-3V3      | TrackPoint data                     |
| GPIO1     | TP4-CLK-3V3       | TrackPoint clock                    |
| GPIO2     | TP4-RESET-3V3     | TrackPoint reset                    |
| GPIO3     | LED-VOL-MUTE      | via 100Ω resistor (R5)              |
| GPIO4     | LED-CAPS-LOCK     | via 100Ω resistor (R8)              |
| GPIO5     | LED-MIC-MUTE-RP   |                                     |
| GPIO6     | PWRSWITCH         | Read the info below                 |
| GPIO7     | SENSE7            |                                     |
| GPIO8     | SENSE6            |                                     |
| GPIO9     | SENSE1            |                                     |
| GPIO10    | DRV13             |                                     |
| GPIO11    | DRV15             |                                     |
| GPIO12    | DRV12             |                                     |
| GPIO13    | DRV14             |                                     |
| GPIO14    | DRV11             |                                     |
| GPIO15    | DRV0              |                                     |
| GPIO16    | DRV9              |                                     |
| GPIO17    | DRV1              |                                     |
| GPIO18    | DRV10             |                                     |
| GPIO19    | DRV2              |                                     |
| GPIO20    | DRV7              |                                     |
| GPIO21    | DRV3              |                                     |
| GPIO22    | DRV6              |                                     |
| GPIO23    | DRV8              |                                     |
| GPIO24    | DRV5              |                                     |
| GPIO25    | DRV4              |                                     |
| GPIO26    | SENSE4            |                                     |
| GPIO27    | SENSE2            |                                     |
| GPIO28    | SENSE3            |                                     |
| GPIO29    | SENSE0            |                                     |
| GPIO30    | SENSE5            |                                     |
| GPIO31    | HOTKEY            |                                     |
| GPIO32    | Power LED         | Used as Power-LED in stock firmware (connect to the "pwr led" pin) |
| GPIO33–47 | Free GPIOs        | Available for user applications     |


- **GPIO6:** Low - active. High - inactive. Solder R25 if you using keyboard standalone and want working POWER key (works only for shutting down beacause of USB protocol). If you want external POWER key processing (in laptops) connect laptop wires to the "pwr sw" and don't solder R25.       


Known issues:
- In the first iteration one pin of the R10 was +3V3 instead of GND. Just be careful. On the new iteration it will be right (GND).
<img width="1129" height="744" alt="image_2026-12-14_15-32-19" src="https://github.com/user-attachments/assets/74347a3a-f26c-4752-a5f3-f9001dd8184a" />

- - -

