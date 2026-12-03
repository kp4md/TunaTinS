# **TunaTinS_v2.3.5 Arduino Si5351 VFO with Iambic Keyer, Semi Break-in, 0.1 ppm Frequency Calibration & Receiver Local Oscillator (02 DEC 2026)**

## **TunaTinS_v2.3.5 Arduino Si5351 VFO Sketch is a minor release that adds one menu action:**
Two quick taps to the encoder pushbutton toggles the sidetone on or off.

**Arduino Nano Compiler Report**

    Sketch uses 29214 bytes (95%) of program storage space. Maximum is 30720 bytes.
    Global variables use 678 bytes (33%) of dynamic memory, leaving 1370 bytes for local variables. Maximum is 2048 bytes.

**Full Changelog**: https://github.com/kp4md/TunaTinS/compare/v2.3.4...2.3.5

**[Download TunaTinS_v2.3.5.ino](https://github.com/kp4md/TunaTinS/releases/download/2.3.5/TunaTinS_2.3.5.ino)**


# **TunaTinS_v2.3.4 Arduino Si5351 VFO with Iambic Keyer, Semi Break-in, 0.1 ppm Frequency Calibration & Receiver Local Oscillator (30 NOV 2026)**

## **TunaTinS_v2.3.4 is an incremental release of the Tuna Tin S VFO/Low Power (QRP) HF transmitter Arduino Nano sketch incorporating the following changes since v2.3.3:**

1. **The OLED now confirms each duration encoder press with a plain language message:**   

    **A quick tap to the encoder (<0.5s)** displays "Digit Adjust" or "Digit Select".  
    **A Medium Press (0.5-1.5s)** displays "Iambic Keyer" or "Straight Key".  
    **A Long Press (1.5-3s)** displays "Calibration On" or "Calibration Aborted".  
    **A Very Long Press (>3s)** displays "Calibration Saved" or "Defaults Saved".
    
3. **Receiver Local Oscillator:**  In addition to the Si5351 synthesizer CLK1 output providing the transmitter frequency, the user may optionally program a separate CLK0 output to serve as a tracking fixed-frequency offset local oscillator for a companion superheterodyne or direct conversion receiver.  The Arduino Nano enables the CLK0 output during reception and disables it during transmission.  

To enable the local oscillator and set the offset frequency edit lines 87 and 88 in the sketch.

    // Optional receiver local oscillator on Si5351 CLK0
    const bool lo_enable = false; // Set true to enable Receiver Local Oscillator signal from Si5351 CLK0
    const long if_hz = -700L;     // "RIT" or Receiver IF offset in Hz; positive or negative. E.g.-700L gives a 700 Hz tone when tuned to the high side of a CW signal on a Direct Conversion Receiver

To enable Receiver Local Oscillator signal from Si5351 CLK0 change Line 87 to:

    const bool lo_enable = true; 

Change the value of if_hz in Line 88 to set the Local Oscillator offset frequency.  

    const long if_hz = -700L;    

Negative values set the offset below the transmitter frequency and vice versa.  The number should be a whole number in Hz immediately followed by the "L;"  E.g. const long if_hz = -700L; gives a received CW signal a 700 Hz tone when listening to the high side of the operating frequency on a Direct Conversion Receiver, and const long if_hz = 10700000L; gives a Local Oscillator signal 10.7 MHz above the transmitter frequency.

If necessary to change the CLK0 Local Oscillator signal level, uncomment and edit the Si5351 drive level in Line 479.  The permissible arguments are: **SI5351_DRIVE_2MA** (default), **SI5351_DRIVE_4MA**, **SI5351_DRIVE_6MA**, and **SI5351_DRIVE_8MA**.

    // si5351.drive_strength(SI5351_CLK0, SI5351_DRIVE_8MA);  // uncomment and adjust if need to raise Receiver Local Oscillator level

**Arduino Nano IDE Compiler Report:**

    Sketch uses 28868 bytes (93%) of program storage space. Maximum is 30720 bytes.
    Global variables use 673 bytes (32%) of dynamic memory, leaving 1375 bytes for local variables. Maximum is 2048 bytes.

**Full Changelog**: https://github.com/kp4md/TunaTinS/compare/v2.3.3...v2.3.4

---

# TunaTinS_v2.3.3 Arduino Si5351 VFO with Iambic Keyer, Semi Break-in and 0.1 ppm Frequency Calibration (27 NOV 2026)

## **TunaTinS_v2.3.3 is an incremental release of the Tuna Tin S VFO/Low Power (QRP) HF transmitter Arduino Nano sketch incorporating the following changes since v2.3.2:**

1. **Semi Break-in Mode** automatically switches the antenna relay from an external receiver to the transmitter upon tapping the telegraph key in either iambic keyer or straight key modes,  The transmitter output is enabled 15 ms after relay activation to prevent hot switching.  The antenna relay remains connected to the transmitter for a duration of 15000/wpm ms after each element to prevent relay chattering between elements.  In Straight Key Mode, the WPM keyer speed control serves to adjust the semi break-in relay hang time.

| Keyer Speed WPM | Relay Hang Time (ms) |
| --- | --- |
| 8 | 1875 |
| 10 | 1500 |
| 15 | 1000 |
| 18 |  833 |
| 20 | 750 |
| 30 | 500 |
| 40 | 375 |

2. **MOX Operation**  The Arduino Nano pin D8 serves as a input to sense the activation of the antenna relay by an external switch, also known as "MOX" operation.  Arduino pin D8 is configured as an active-LOW input. The OLED reports "TX" for transmit when either the internal relay is active or the external MOX input is active.

3. **Hardware Modification**  The Semi Break-In function requires the addition of a suitable logic-level N-channel MOSFET such as a BS170 as a low-side switch for the antenna relay coil, a flyback diode across the relay coil, with its cathode toward the positive coil supply, and a gate pulldown resistor (typically 100 kΩ) so the relay remains off while the Arduino is resetting or starting up.

<img width="1570" height="857" alt="RelayMOSFET" src="https://github.com/user-attachments/assets/33c10ce8-04a6-4f97-8ebb-342378029688" />
<img width="736" height="412" alt="BS170" src="https://github.com/user-attachments/assets/a9855c78-2052-4fc4-b1cd-a82d0130f324" />

## [Try the Wokwi Simulator](https://wokwi.com/projects/481905694755284993)
[<img width="1920" height="1080" alt="TunaTinSv2 3 3_Wokwi" src="https://github.com/user-attachments/assets/60a57eb9-6aac-4a36-a44f-ffda1ee740cc" />](https://wokwi.com/projects/481905694755284993)

**Required Libraries**
Use the Arduino IDE Library Manager to install the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) in the Arduino IDE before compiling this sketch.

**Arduino IDE Compiler Report for the Arduino Nano:**
Sketch uses 28482 bytes (92%) of program storage space. Maximum is 30720 bytes.
Global variables use 667 bytes (32%) of dynamic memory, leaving 1381 bytes for local variables. Maximum is 2048 bytes.



## [**Click here for the Full User Instruction Manual in the Wiki**](https://github.com/kp4md/TunaTinS/wiki)

**Full Changelog**: https://github.com/kp4md/TunaTinS/compare/v2.3.2...v2.3.3

---

# Arduino Nano Si5351 VFO Sketch TunaTinS_v2.3.2 with Iambic Keyer and 0.1 ppm Frequency Calibration (26 NOV 2026)

## [TunaTinS_v2.3.2](https://github.com/kp4md/TunaTinS/releases/tag/v2.3.2) is an incremental release of the Tuna Tin S VFO/Low Power (QRP) HF transmitter Arduino Nano sketch incorporating the following changes since v2.3.1:

1. **Corrects a bug** introduced in v2.3.0 that failed to apply and store the calculated ppb frequency calibration correction factor to non-volatile EEPROM memory upon exiting from the calibration routine;
2. Restores the prior frequency calibration correction factor and the OLED displays a new **"Calibration Aborted!"** message if exiting the calibration routine without storing a new value. Previously, the calibration correction factor and its EEPROM value were left at zero ppb upon exiting the calibration routine that way;
3. The OLED display explicitly shows a corresponding **"Saved Calibration!"** or a **"Saved Default Freq!"** message to confirm either of those operations;
4. The sketch is further optimized to increase the size of free SRAM and Flash memory to facilitate future development.

## Arduino IDE Compiler Report for the Arduino Nano:
Sketch uses 28238 bytes (91%) of program storage space. Maximum is 30720 bytes.
Global variables use 660 bytes (32%) of dynamic memory, leaving 1388 bytes for local variables. Maximum is 2048 bytes.

**Full Changelog: [v2.3.0...v2.3.2](https://github.com/kp4md/TunaTinS/compare/v2.3.0...v2.3.2)**

## [Download TunaTinS_v2.3.2 Arduino Nano Sketch](https://github.com/kp4md/TunaTinS/releases/tag/v2.3.2)
## [Click here for the Full User Instruction Manual in the Wiki](https://github.com/kp4md/TunaTinS/wiki)

## Required Libraries 
Use the Arduino IDE Library Manager to install the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) in the Arduino IDE before compiling this sketch. The Upload Procedure for the libraries and sketch is posted [in the Wiki](https://github.com/kp4md/TunaTinS/wiki/Arduino-Upload-Procedure)

## Arduino Nano sketch for for Si5351 VFO and Bob Fontana AK3Y's Tuna Tin S QRPp CW Transmitter 

This Arduino Nano Si5351 VFO code designed for the Tuna Tin S, a low power amateur radio radiotelegraphy (CW) transmitter designed by Bob Fontana, AK3Y, can also be used for a general purpose variable frequency oscillator.
The full circuit description and construction details are published in December 2020 QST Journal with an update in the September 2022 issue https://www.arrl.org/qst . 

The Tuna Tin S transmitter is comprised of two circuits: [See Hardware Diagrams](https://github.com/kp4md/TunaTinS/wiki/Hardware-Diagrams)
1. an Arduino Nano microcontroller, an EC11 (KY-040) rotary encoder with push-button, an Si5351 frequency synthesizer module, a 128x64 pixel OLED digital frequency readout; and,
2. an IRF510 MOSFET RF power amplifier with a 7 MHz Class E output filter network.  The typical power output is 0.5 watts.  A distinct output filter is required for operation on each frequency band. 
The NMØS Class E filter design tool is available at [Class E Design Spreadsheet](https://4sqrp.com/resource/classie/classie.html) or [this spreadsheet](https://docs.google.com/spreadsheets/d/1SyXx_rcVZvYHGLNGJtvW9o1FNvxYuF-3/).

## Original Arduino Nano Sketch
The original Arduino sketch code set up the Si5351 module for operation within one frequency band. 
An encoder switch allowed selection of frequency and tuning steps within that one band. 
The author's original Arduino sketch codes are accessible to ARRL members in the https://www.arrl.org/qst-in-depth archive for the December 2020 issue of the QST journal. 
This updated Arduino sketch is based on Fontana's original code with and incorporates the enhancements from previous versions.

---

# Arduino Nano Si5351 VFO Sketch TunaTinS_v2.3.1 with Iambic Keyer and 0.1 ppm Frequency Calibration (15 DEC 2025)

This updated Arduino sketch is based on Fontana's original code with the enhancements enumerated below.
The original sketch required installation of the Adafruit SSD1306 (Adafruit_SSD1306.h) and the Adafruit Si5351 (Adafruit_SI5351.h) Libraries into the Arduino IDE for compilation. 

## Required Libraries 
Use the Arduino IDE Library Manager to install the [Adafruit SSD_1306 library](https://github.com/adafruit/Adafruit_SSD1306) and NT7S's [Etherkit Si5351 library](https://github.com/etherkit/Si5351Arduino) before compiling this sketch. The Upload Procedure for the libraries and sketch is posted [in the Wiki](https://github.com/kp4md/TunaTinS/wiki/Arduino-Upload-Procedure)

## TunaTinS_v2.3.1 Update Features:

**TunaTinS v2.3.1 is a significantly innovative update for Arduino Nano VFO sketches.**

Variations in the Si5351's quartz crystal tolerance can typically cause an output frequency error of up to 1 or 2 kHz at HF frequencies. Other published Arduino VFO sketches describe a frequency calibration procedure that requires measuring the difference of the Si5351 quartz crystal or output frequency and its programmed frequency and [manually calculating the correction factor](https://lloydm.net/Demos/Si5351.html); 

> **_Correction Factor (PPB) = (Measured Frequency - Programmed Frequency)/Programmed Frequency x 1,000,000,000_**

or uploading [a separate Si5351 calibration sketch](https://github.com/etherkit/Si5351Arduino/tree/master/examples/si5351_calibration) that determines the correction factor using keyboard input to tune the Si5351 until its output matches a reference frequency.  In either case, the procedure usually requires the inconvenience of loading another sketch into the Arduino IDE, manually editing the correction factor, recompiling, and uploading the VFO code into the Arduino, all of which can introduce errors.   

The better practice described here eliminates those extra tasks and increases user convenience by incorporating the frequency calibration calculations and storage into the main VFO sketch with the addition of: a few variables; several lines of code; and storing the ppb correction factor in non-volatile EEPROM memory.  The user can now calibrate the Si5351 frequency to 0.1 ppm using the rotary encoder and a receiver tuned to WWV or other accurate 10 MHz frequency standard or a frequency counter and save it to non-volatile memory with a button push. This code update is deeply optimized for memory size and execution speed and is significantly improved.

After calibration, your Si5351 VFO frequency will be accurate to within 0.1 ppm, e.g., within 1 Hz at 10 MHz, and can also serve as a secondary frequency standard over its entire 4 kHz to 255 MHz range.  Variations in ambient temperature can also cause [a frequency drift of about 1-2 Hz](https://www.qsl.net/zl1bpu/DOCS/The%20Denwood%20Matchbox%20Oven%203.pdf) at HF frequencies.

## Sidetone Hardware

Firmware v2.3.0 added an audible sidetone output from Arduino Nano pin D9.  
This 9055 passive electromagnetic buzzer is connected to pin D9 through a 220 ohm series resistor and a parallel flyback diode.  
This type of passive buzzer renders a maximum volume around 2,700 Hz ± 300 Hz.
<img width="1408" height="768" alt="TunaTinSSidetone" src="https://github.com/user-attachments/assets/7aa7ff9c-06c9-4df5-83b5-869debbc88e3" />

## Overview:

The Tuna Tin S v2.3.3 is a compact, Arduino-based QRP telegraphy transmitter with:
1. Si5351 frequency synthesizer.
2. OLED display (128×64, SSD1306).
3. EC11 (KY-040) rotary encoder with push-button.
4. TR switch input to select Semi break-in or MOX operation.
5. Straight key or iambic keyer adjustable from 8 wpm to 40 wpm.
6. 700 Hz sidetone available from Arduino Nano pin D9.
7. Starting with version 2.3.1 the 60 meter band can be accessed as either five discrete channels or the WRC-15 5351.5 - 5366.5 kHz band.
8. Each power up restores the default QRP CW calling frequencies to all amateur radio frequency bands.
9. In addition to controlling the Tuna Tin S transmitter frequencies, the Si5351 can serve as a low-level signal source continuously variable from 4 kHz through 225 MHz with 0.1 ppm frequency accuracy.
10. The frequency calibration mode can achieve 0.1 ppm accuracy over the frequency range. The user may store the calibration factor in non-volatile EEPROM memory that is restored upon power up.
11. The user may define and store a default startup frequency, band, and keyer speed in non-volatile EEPROM memory that are restored upon power up.

## Notes

1. NT7S’s Etherkit Si5351 library replaces the Adafruit Si5351 library from the original sketch.  This Etherkit Si5351 library automates the PLL setup and offers continuous RF spectrum coverage from 4 kHz through 225 MHz.
2. The Si5351 synthesizer covers all 15 amateur radio frequency bands with presets for QRP calling frequencies from 137 kHz (2200m) through 222 MHz (1.25m).  
3. The encoder serves multiple functions:   **Rotation** → adjusts a frequency digit or step size.   **A quick tap (<0.5s)** → alternates the encoder between digit select and digit adjust modes.   **A medium press (0.5-1.5s)** → toggles between straight key and iambic keyer modes.   **Press, hold and rotate** → adjusts Keyer speed between 8 and 40 words per minute in Iambic Keyer Mode, adjusts the semi break-in relay hang time in Straight Keyer Mode.   **A long press (1.5-3s)** → toggles between normal operating mode and calibration mode.   **A very long press (>3s)** → saves the displayed frequency as a new user-defined startup frequency (in normal mode) or saves the displayed ppb crystal correction factor (in calibration node) into non-volatile EEPROM.
4. The tuning steps are now: Band change, 1 MHz, 100 kHz, 10 kHz, 1 kHz, 100 Hz, 10 Hz and 1 Hz, in either direction.  The 60m band tuning steps through the USA's five discrete 5 MHz channels.
5. The integrated frequency calibration function permits setting the crystal correction factor to 0.1 ppm and saves it into non-volatile EEPROM.

# v2.3.1 Normal Frequency Digit Adjust Encoder Mode Display
![IMG_6380](https://github.com/kp4md/TunaTinS/blob/main/IMG_6420.JPG)

# v2.3.1 60m Channel Mode Display
![IMG_6381](https://github.com/kp4md/TunaTinS/blob/main/IMG_6417.JPG)

# v2.3.0 Calibration Mode Display
![IMG_6385](https://github.com/user-attachments/assets/850a116f-f182-494f-a300-6aad101853b3)

## Video Demonstration of Arduino Nano Sketch v2.3.0
[![Tuna Tin S Arduino Sketch v2.3.0 Demo](https://img.youtube.com/vi/lrAfUIrIkaY/0.jpg)](https://www.youtube.com/watch?v=lrAfUIrIkaY)

Please contact our team via https://groups.io/g/DIYRadio or mailto://contact@n6na.org if you wish to:
1. Report a bug
2. Discuss the current state of the code
3. Submit a fix
4. Propose new features

Thank you!
