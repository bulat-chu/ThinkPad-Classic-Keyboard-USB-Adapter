## ThinkPad-Classic-Keyboard-USB-Adapter ##

The new iteration of keyboard adapter.

This one are compatible with the x6x x20x xx10 xx20 xx30 series keyboards. Maybe it compatible with the X40 T60 and other series, it depends on the Power and GND pins. You can use the xx10/20/30 keyboard LEDs. And it have a large number of additional GPIO PINS, what you can use them for whatever you want.

All LEDs are working, but the VOL-MUTE and MIC-MUTE LEDs need to be configured on the host (PC). <br>See the firmware page for more details.

<img width="540" src="https://github.com/user-attachments/assets/bfc4de68-c821-460d-8845-02e49b92aa02" />

<img width="540" src="https://github.com/user-attachments/assets/a88093a1-8d4d-4fca-bf39-91856d0593d1" />

<img width="540" src="https://github.com/user-attachments/assets/51d8bca7-7f8d-48f9-ba10-60f3cf53ab94" />

<img width="540" src="https://github.com/user-attachments/assets/f816628d-a9cc-43b4-a009-06eb995f9dda" />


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
| GPIO3     | LED-VOL-MUTE      | Via a 100Ω resistor (R5)            |
| GPIO4     | LED-CAPS-LOCK     | Via a 100Ω resistor (R8)            |
| GPIO5     | LED-MIC-MUTE-RP   | See notes below                     |
| GPIO6     | PWRSWITCH         | See notes below                     |
| GPIO7     | SENSE7            | Row 7                               |
| GPIO8     | SENSE6            | Row 6                               |
| GPIO9     | SENSE1            | Row 1                               |
| GPIO10    | DRV13             | Column 13                           |
| GPIO11    | DRV15             | Column 15                           |
| GPIO12    | DRV12             | Column 12                           |
| GPIO13    | DRV14             | Column 14                           |
| GPIO14    | DRV11             | Column 11                           |
| GPIO15    | DRV0              | Column 0                            |
| GPIO16    | DRV9              | Column 9                            |
| GPIO17    | DRV1              | Column 1                            |
| GPIO18    | DRV10             | Column 10                           |
| GPIO19    | DRV2              | Column 2                            |
| GPIO20    | DRV7              | Column 7                            |
| GPIO21    | DRV3              | Column 3                            |
| GPIO22    | DRV6              | Column 6                            |
| GPIO23    | DRV8              | Column 8                            |
| GPIO24    | DRV5              | Column 5                            |
| GPIO25    | DRV4              | Column 4                            |
| GPIO26    | SENSE4            | Row 4                               |
| GPIO27    | SENSE2            | Row 2                               |
| GPIO28    | SENSE3            | Row 3                               |
| GPIO29    | SENSE0            | Row 0                               |
| GPIO30    | SENSE5            | Row 5                               |
| GPIO31    | HOTKEY            | Fn key                              |
| GPIO32    | Power LED         | Used as the Power LED in the stock firmware. You can onnect to the "pwr led" pin. |
| GPIO33–47 | Free GPIOs        | Available for user applications     |

- **GPIO6:**  For the X60/X200 series, Pin 36 is used as GND for the HOTKEY (Fn) signal. (Solder R18 and desolder R19.)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For the X220 series, Pin 36 is used for the LED-MIC-MUTE signal. (Desolder R18 and solder R19.)
 
- **GPIO6:** Low - active. High - inactive. <br>Solder R25 if you using keyboard standalone and want working POWER key (works only for shutting down beacause of USB protocol). <br>If you want external POWER key processing (in laptops) connect laptop wires to the "pwr sw" and don't solder R25.       




**Known issues:**
- In the first revision, one of the R10 pins was connected to +3.3V instead of GND. <br>Please keep this in mind when assembling the board. <br>This will be corrected in the next revision.
<img width="1129" height="744" alt="image_2026-12-14_15-32-19" src="https://github.com/user-attachments/assets/74347a3a-f26c-4752-a5f3-f9001dd8184a" />

- - -

